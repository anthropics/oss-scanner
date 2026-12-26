# Threat model: ProofPay

ProofPay is an escrow service for AI work: client funds are held first and
released only when deliverables pass verification. Untrusted input enters via
HTTP API requests (job creation, deliverable submission, release/refund
requests) and payment-provider webhooks. The security-critical properties are:
funds must never release without verified delivery, webhook signatures must be
validated, one tenant must not access or mutate another tenant's jobs or
funds, and amounts/state transitions must not be forgeable by replay.
Severity guidance: unauthenticated fund release or cross-tenant fund access is
critical; authenticated privilege escalation or webhook forgery is high;
information disclosure of other tenants' job data is medium to high.
