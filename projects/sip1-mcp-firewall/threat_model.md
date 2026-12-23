# Threat Model: sip1-mcp-firewall

## Project Overview
SHULIAK SIP-1 (@shuliak-corp/sip1-mcp v3.1.0) is a
local, zero-egress JSON-RPC 2.0 STDIO security
firewall and format-preserving pseudonymizer for
Model Context Protocol (MCP) AI agents. It is pure
Node.js >=20 ESM with 0 runtime dependencies and 0
outbound network sockets.

## Attack Surface and Untrusted Inputs
- JSON-RPC 2.0 STDIO frames over stdin and wrapped
  downstream MCP server pipes (--wrap <cmd>),
  including malformed JSON, duplicate keys,
  prototype pollution, and hidden Unicode Plane-14,
  BiDi, or ANSI escape smuggling.
- MCP tool definitions and arguments inspected by
  RFC 8785 JCS schema pinning and Stage 2 AST
  blast-radius guard (SQL, shell, paths, SSRF).
- Untrusted documents (.docx, .xlsx, .pdf, HL7,
  FHIR) parsed in RAM by sip_read_protected_file
  and restored by sip_save_restored_document.
- Offline Ed25519 license tokens (SIP_LICENSE_KEY)
  and workspace MCP configs scanned by audit/shield.

## Security Goals and Severity
- Critical/High: RCE, command injection, or path
  traversal escaping workspace boundaries when
  wrapping MCP servers, auditing configs, or
  parsing/restoring documents.
- Critical/High: Zero-egress bypass causing any
  unintended outbound network traffic (DNS/TCP/UDP)
  from untrusted input.
- Critical/High: Cryptographic or policy bypass in
  Ed25519 verification, NIST SP 800-38G Rev. 1 FF1
  pseudonymization, RFC 8785 JCS tool pinning, or
  Stage 2 AST SQL/shell quarantine.
- Medium: DoS (ReDoS, unbounded memory, XML/zip
  bombs on document parsing, crash on malformed
  JSON-RPC), or symlink/TOCTOU races during shield
  or atomic document restore.

## Out of Scope
- Attacks requiring prior local root or arbitrary
  code execution on the host workstation.
- Direct remote OAuth HTTP MCP servers not bridged
  through local stdio.
- Physical side-channel attacks.

## Build and Offline Testing
The Dockerfile uses Node.js 22 with zero external
npm installs. Verify offline inside /src with:
  node --check src/cli.mjs
  npm test
All 251 tests run offline via built-in node --test.
