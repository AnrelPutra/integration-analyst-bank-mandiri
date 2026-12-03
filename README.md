# Integration Analyst – Technical Assessment

Repository ini berisi hasil pengerjaan Technical Assessment untuk posisi **Integration Analyst** (konteks assessment Bank Mandiri melalui proses rekrutmen Indocyber).

## Isi Repository

```text
.
├── README.md
├── docs/
│   └── Assessment_Integration_Analyst.docx
├── diagrams/
│   ├── logical-architecture.png
│   ├── sequence-async-loan-application.png
│   └── disbursement-lifecycle.png
├── openapi/
│   └── loan-integration-api.yaml
└── test-cases/
    └── integration-test-cases.md
```

## Ringkasan

Assessment membahas rancangan integrasi digital lending dengan pendekatan hybrid synchronous–asynchronous, mencakup:

- Logical integration architecture dan pemisahan tanggung jawab antarkomponen.
- Loan origination, status inquiry, dan disbursement flow.
- API contract menggunakan OpenAPI 3.1.
- Security model, authentication, request signing, dan idempotency.
- Asynchronous processing menggunakan message broker, Transactional Outbox, dan idempotent consumer.
- Error handling, retry, dead-letter queue (DLQ), status inquiry, serta reconciliation.
- Integration test scenarios dan transaction lifecycle.

## Artefak Utama

- **Dokumen assessment:** `docs/Assessment_Integration_Analyst.docx`
- **OpenAPI contract:** `openapi/loan-integration-api.yaml`
- **Diagram:** direktori `diagrams/`
- **Test cases:** `test-cases/integration-test-cases.md`

## Catatan

Dokumen, endpoint, domain, nama komponen, status, dan contoh contract merupakan **proposed reference design** untuk keperluan assessment. Hal tersebut bukan klaim mengenai arsitektur atau implementasi aktual Bank Mandiri. Detail implementasi perlu dikonfirmasi dengan API Owner, Product, Risk, Security, Operations, dan pemilik sistem terkait.

Repository ini tidak menyertakan credential, access token, private key, certificate, data nasabah, atau informasi rahasia.

## Author

Anrel Putra
