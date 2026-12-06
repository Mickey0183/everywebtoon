# MVP
- Reader: home, catalog, vertical reader.
- Creator: verified account, pen name, work metadata, rights attestation, upload to private quarantine storage.
- Moderation: scan each image and OCR text; fail closed on outages; first three episodes require human review. Reject adult content, exploitation and rights violations. Approved revision only can publish. Reports, appeals and audit logs required.
- Preview is static and uses sample data. No real upload, authentication, or moderation. Production requires server-side authorization, private storage, rate limits, validated scan results, admin access control and policy review.
- Next phase: Next.js, database, auth and signed uploads. No paid resources provisioned.
