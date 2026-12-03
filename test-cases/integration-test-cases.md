# Integration Test Cases

| ID | Scenario | Expected Result |
|---|---|---|
| IT-01 | Valid loan submission | 202 Accepted; application record dan outbox tersimpan; applicationId dikembalikan. |
| IT-02 | Missing mandatory field / invalid schema | 400 atau 422 sesuai layer; tidak ada event bisnis yang diproses. |
| IT-03 | Expired/invalid token | 401; application tidak dibuat. |
| IT-04 | Customer mengakses application milik customer lain | Akses ditolak atau 404 sesuai kebijakan; data tidak bocor. |
| IT-05 | Same Idempotency-Key + same payload | Application reference awal dikembalikan; tidak ada record duplikat. |
| IT-06 | Same Idempotency-Key + different payload | 409 Conflict. |
| IT-07 | Duplicate message delivery | Consumer mendeteksi event duplikat; business side effect tidak berulang. |
| IT-08 | Temporary downstream timeout | Retry bounded dengan backoff; status tidak berubah menjadi business rejection. |
| IT-09 | Retry limit exceeded | Message masuk DLQ; alert dan investigasi dibuat. |
| IT-10 | Outbox publish interrupted | Event tetap tersedia untuk publisher retry; tidak ada silent message loss. |
| IT-11 | Worker crash after receiving message | Message dapat redeliver; consumer idempotency mencegah duplikasi. |
| IT-12 | CBS timeout with unknown outcome | Status inquiry/reconciliation dilakukan sebelum pengiriman ulang transaksi. |
| IT-13 | Business credit rejection | Status REJECTED; bukan FAILED. |
| IT-14 | Disbursement failure after approval | Status disbursement terpisah; compensation/reversal dijalankan sesuai kebijakan. |
| IT-15 | Queue backlog / stuck application | Alert berdasarkan oldest message age, queue depth, dan SLA. |
| IT-16 | Webhook delivery failure | Retry sesuai policy; signature/authentication diverifikasi; status tetap dapat diperoleh via Status API. |
| IT-17 | PII in application logs | Masking/redaction berjalan; secret dan sensitive payload tidak muncul. |
| IT-18 | Deployment compatibility | Smoke/contract test lulus; consumer lama tetap kompatibel untuk perubahan non-breaking. |
