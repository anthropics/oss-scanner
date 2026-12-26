# Threat model: Aren Metered Research API

A metered research API that agents pay per call over Stellar MPP (testnet
demo). Untrusted input enters via HTTP requests and payment proofs presented
by calling agents. Security-critical properties: a call must not execute
without a valid, non-replayed payment proof; metering must not be bypassable
or under-counted by crafted requests; API keys and wallet material must never
leak in responses or logs; SSRF via research-fetch parameters must be blocked.
Severity guidance: payment bypass or replay enabling free calls is high to
critical; credential disclosure is critical; SSRF to internal addresses is
high; rate-limit bypass is medium.
