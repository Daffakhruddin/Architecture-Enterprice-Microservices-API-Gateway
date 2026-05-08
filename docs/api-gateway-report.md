# Laporan API Gateway (esa-loan-microservices)

Dokumen ini merangkum fungsi API Gateway yang **sudah tersedia** di repo, yang **belum tersedia**, serta menunjukkan **lokasi implementasi** dan **cuplikan kode** untuk kebutuhan laporan.

> Service API Gateway berada di: `services/api-gateway`.

---

## 1) Fungsi API Gateway yang tersedia vs belum

### A. Yang sudah tersedia (terimplementasi)

#### 1. Health check agregat (Loan Core multi-instance + Audit)
- Endpoint publik: `GET /health`
- Fungsi:
  - Mengecek semua instance Loan Core pada `GET /loans/health`.
  - Mengecek Audit pada `GET /health`.
  - Mengembalikan status agregat.
- Implementasi:
  - File: `services/api-gateway/src/main.ts`
  - Bagian: *HEALTH CHECK (MULTI INSTANCE)*

Cuplikan kode:
```ts
app.get('/health', async (_req, res) => {
  try {
    const loanChecks = await Promise.all(
      LOAN_CORE_SERVERS.map(url =>
        axios.get(url + '/loans/health', { timeout: 2000 })
          .then(r => ({ url, status: r.data }))
          .catch(() => ({ url, status: 'down' }))
      )
    );

    const audit = await axios
      .get(AUDIT_URL + '/health', { timeout: 2000 })
      .catch(() => null);

    res.json({
      status: 'ok',
      loanInstances: loanChecks,
      audit: audit?.data || 'unavailable'
    });

  } catch (err) {
    res.status(500).json({ status: 'error', error: String(err) });
  }
});
```

#### 2. Forwarding / reverse proxy untuk pengajuan pinjaman (Loan Apply)
- Endpoint publik: `POST /api/loans/apply`
- Fungsi:
  - Meneruskan request apply ke Loan Core `POST /loans/apply`.
  - Menggunakan load balancing sederhana (round-robin) ke beberapa instance Loan Core.
  - Return response dari Loan Core.
- Implementasi:
  - File: `services/api-gateway/src/main.ts`
  - Bagian: *LOAN APPLY (WITH LOAD BALANCING)*

Cuplikan kode:
```ts
app.post('/api/loans/apply', async (req: Request, res: Response) => {
  const payload = req.body;
  const target = getLoanService();

  try {
    log('Forwarding loan request', { target });

    const r = await axios.post(
      target + '/loans/apply',
      payload,
      { timeout: 60000 }
    );

    res.json(r.data);

  } catch (err: any) {
    log('Loan service error', { target, error: err?.toString() });

    res.status(500).json({
      error: err?.toString(),
      target,
      details: err?.response?.data || null
    });
  }
});
```

#### 3. Forwarding untuk membaca audit log
- Endpoint publik: `GET /api/audit/:id`
- Fungsi:
  - Mengambil audit log dari Audit service endpoint `GET /audit/:id`.
  - Jika upstream 404 maka gateway mengembalikan 404.
- Implementasi:
  - File: `services/api-gateway/src/main.ts`
  - Bagian: *AUDIT SERVICE (NO LB)*

Cuplikan kode:
```ts
app.get('/api/audit/:id', async (req, res) => {
  const id = req.params.id;

  try {
    const r = await axios.get(
      `${AUDIT_URL}/audit/${encodeURIComponent(id)}`,
      { timeout: 5000 }
    );

    res.json(r.data);

  } catch (err: any) {
    if (err.response?.status === 404) {
      return res.status(404).json({ error: 'not found' });
    }

    res.status(500).json({ error: String(err) });
  }
});
```

#### 4. Load balancing sederhana untuk Loan Core
- Fungsi:
  - Memilih target Loan Core dari env `LOAN_CORE_SERVERS` secara bergiliran.
- Implementasi:
  - File: `services/api-gateway/src/main.ts`
  - Bagian: *LOAD BALANCER (ROUND ROBIN)*

Cuplikan kode:
```ts
let loanIndex = 0;

function getLoanService() {
  const url = LOAN_CORE_SERVERS[loanIndex];
  loanIndex = (loanIndex + 1) % LOAN_CORE_SERVERS.length;
  return url;
}
```

---

### B. Yang belum tersedia (belum ada implementasinya di API Gateway)

Berikut hal-hal yang **tidak ditemukan** di `services/api-gateway/src/main.ts` dan/atau belum didukung oleh service lain sebagai HTTP API:

1. **Routing HTTP untuk service Kafka-only (KYC/Credit/Risk/Blacklist)**
   - Saat ini `kyc`, `credit`, `risk`, `blacklist` tidak membuka HTTP server; hanya Kafka consumer/producer.
   - Lokasi kode (contoh):
     - `services/kyc/src/main.ts`
     - `services/credit/src/main.ts`
     - `services/risk/src/main.ts`
     - `services/blacklist/src/main.ts`

2. **Endpoint “status aplikasi” (mis. `GET /api/loans/:id/status`)**
   - Belum ada endpoint di gateway maupun Loan Core yang expose status aplikasi via HTTP.

3. **Fitur gateway umum (belum ada di kode gateway sekarang)**
   - Authentication/Authorization
   - Rate limiting / throttling
   - Request validation (schema validation)
   - Circuit breaker / retry policy / bulkhead
   - Correlation ID / distributed tracing
   - OpenAPI/Swagger untuk endpoint publik

Catatan: karena tujuan repo ini adalah contoh *event-driven microservices* (Kafka + saga), sebagian fungsi biasanya berjalan lewat event, bukan HTTP.

---

## 2) Fungsi yang ditambahkan (endpoint baru)

Tambahan dilakukan di file yang sama: `services/api-gateway/src/main.ts`.

### A. `GET /api/loans/health` — health khusus Loan Core
- Tujuan:
  - Memberikan health yang fokus ke Loan Core saja (multi-instance), tanpa audit.
- Letak implementasi:
  - File: `services/api-gateway/src/main.ts`
  - Bagian: *LOAN HEALTH (ONLY LOAN-CORE)*

Isi fungsi (kode):
```ts
app.get('/api/loans/health', async (_req, res) => {
  try {
    const loanChecks = await Promise.all(
      LOAN_CORE_SERVERS.map(url =>
        axios.get(url + '/loans/health', { timeout: 2000 })
          .then(r => ({ url, status: r.data }))
          .catch(() => ({ url, status: 'down' }))
      )
    );

    res.json({ status: 'ok', loanInstances: loanChecks });

  } catch (err) {
    res.status(500).json({ status: 'error', error: String(err) });
  }
});
```

### B. `GET /api/audit/health` — health khusus Audit
- Tujuan:
  - Memberikan health yang fokus ke Audit saja.
  - Jika Audit tidak bisa diakses, mengembalikan HTTP `503`.
- Letak implementasi:
  - File: `services/api-gateway/src/main.ts`
  - Bagian: *AUDIT HEALTH (ONLY AUDIT)*

Isi fungsi (kode):
```ts
app.get('/api/audit/health', async (_req, res) => {
  try {
    const r = await axios.get(AUDIT_URL + '/health', { timeout: 2000 });
    res.json(r.data);

  } catch (err: any) {
    res.status(503).json({ status: 'down', error: err?.toString() });
  }
});
```

---

## Referensi upstream yang dipanggil API Gateway

Agar laporan lengkap, berikut endpoint upstream yang saat ini dipanggil oleh gateway:

- Loan Core:
  - `POST /loans/apply` dan `GET /loans/health`
  - Implementasi: `services/loan-core/src/loan/loan.controller.ts`

- Audit:
  - `GET /audit/:id` dan `GET /health`
  - Implementasi: `services/audit/src/main.ts`

---

## Cara uji cepat (opsional untuk laporan)

Jika service berjalan (Docker Compose atau local), contoh tes:

- `curl http://localhost:3000/health`
- `curl http://localhost:3000/api/loans/health`
- `curl http://localhost:3000/api/audit/health`
- `curl -X POST http://localhost:3000/api/loans/apply -H "Content-Type: application/json" -d '{"userId":"good-user","amount":1000,"product":"STD","type":"UNSECURED"}'`
- `curl http://localhost:3000/api/audit/APP001`
