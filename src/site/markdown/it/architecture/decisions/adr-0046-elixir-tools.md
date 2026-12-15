# Architecture Decision Record (ADR)

ADR-0046: Elixir libraries and tools Ultra-light Architecture Decision Record (ADR)

## 1. Status:

**Draft**

## 2. Context

List the preferred and secondary Elixir/BEAM platform tools and libraries, for services that may be exposed directly
to a public network (no reverse proxy assumed) and for the libraries they are built from.

## 3. Decision

| Layer / Area                       | Proven & Hardened Choice (Public Edge)                               | Alternative in Parentheses & Why / Public-Network Caveat                                                                                                | Why It Matters on Public Exposure                                                                                                                    |
|------------------------------------|----------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Build & Packaging**              | `mix` + `mix release`                                                | (`mix` + Docker / `systemd` hardening)                                                                                                                  | Self-contained OTP release with BEAM/ERTS; pair with non-root user and OS sandboxing (`systemd` / container limits) when exposed directly.           |
| **HTTP Server & TLS**              | `Plug.Cowboy` (with HTTPS/SSL options)                               | (`Bandit` — newer pure-BEAM HTTP/1.1 & HTTP/2 server; verify TLS/ALPN and timeout settings under public load)                                           | Cowboy/Ranch has years of production and protocol-edge mileage; TLS 1.2/1.3, cert paths, and timeouts must be tightly configured at the edge.        |
| **Routing & REST**                 | `Plug.Router`                                                        | (`Phoenix.Router` — full web framework; smaller surface area in `Plug.Router` makes per-route auth/guards easier to audit)                              | Keeps REST pipelines explicit and minimal so fewer layers sit between untrusted public requests and handlers.                                        |
| **Security Headers & Body Limits** | `Plug` (custom security headers + `Plug.Parsers` `:length` limit)    | (`Corsica` — only add if cross-origin browser access is explicitly required; keep origin allowlists strict)                                             | Sets HSTS, `X-Content-Type-Options`, and `X-Frame-Options` directly and caps body size to prevent oversized payload memory spikes.                   |
| **JSON Processing**                | Elixir `JSON` (stdlib, Elixir 1.18+ over OTP 27+ `:json`)            | (`Jason` — battle-tested library; only where a dependency already requires it or a feature missing from `JSON` is needed)                               | No extra dependency; never convert arbitrary user input into atoms (no `keys: :atoms`), which are not garbage-collected on BEAM.                     |
| **Data Validation**                | `Ecto.Changeset` (schemaless / embedded)                             | (`Norm` — spec/generative style; less ubiquitous for standard API validation than `Ecto.Changeset`)                                                     | Strictly casts and validates types, required fields, and constraints before untrusted data hits business logic or DB queries.                        |
| **GraphQL**                        | `Absinthe` (`absinthe` + `absinthe_plug`)                            | (`Absinthe.Phoenix` — useful if using Phoenix/channels; still requires query depth/complexity limits and introspection care)                            | Mature BEAM GraphQL stack; enforce query depth/complexity caps and disable or restrict introspection in production.                                  |
| **Server-side HTML**               | EEx (stdlib) + an auto-escaping engine (`SetmyInfo.Boot.Html`)       | (`phoenix_html` / HEEx — the same escaping, but part of Phoenix's view layer; only by changing this ADR)                                                | Every `<%= %>` is escaped, so input cannot become markup (XSS); a strict Content-Security-Policy on every page.                                      |
| **Static Files**                   | `Plug.Static` with an `only:` allowlist                              | (a reverse proxy such as `nginx` serving the files — better for many or large assets)                                                                   | Only listed paths are served, under the same security headers and a strict Content-Security-Policy.                                                  |
| **Lifecycle Management**           | OTP `Application` + `Supervisor`                                     | (`DynamicSupervisor` + `Registry` — great for dynamic per-client/worker processes; bound process counts to prevent DoS)                                 | Isolates crashes per process so a single bad request or worker failure cannot take down the whole node.                                              |
| **Configuration & Profiles**       | `config/runtime.exs` + environment variables                         | (external secret files / Vault injection — avoid baking secrets or environment-specific paths into release artifacts)                                   | Loads TLS certs, ports, bind addresses, and pool limits at runtime rather than hardcoding them at compile time.                                      |
| **CLI Arguments**                  | `OptionParser`                                                       | (`Mix.Task` — mainly for dev/build/ops workflows; `OptionParser` works cleanly inside standalone release scripts/entrypoints)                           | Predictable standard-library flag parsing for administrative entrypoints and operational maintenance commands.                                       |
| **Database Access**                | `Ecto.Repo`                                                          | (direct `Postgrex` / `Exqlite` — lower-level driver access; `Ecto.Repo` gives clean parameterized queries and transactions)                             | Prevents SQL injection via parameterized queries and explicit transactions; never expose the database port publicly.                                 |
| **Connection Pooling**             | `DBConnection` (`Ecto.Repo` pool)                                    | (`NimblePool` — general-purpose BEAM pooling; `DBConnection` is standard and battle-tested for DB pools)                                                | Caps concurrent DB connections (`:pool_size`) so public traffic bursts queue cleanly or fail fast instead of saturating DB threads.                  |
| **Schema Migrations**              | `Ecto.Migrator`                                                      | (external migration runner / pre-start script — running migrations in a controlled step avoids race conditions on multi-instance starts)                | Applies versioned schema changes deterministically rather than on incoming public HTTP traffic.                                                      |
| **Target Databases**               | PostgreSQL (`postgrex`)                                              | (SQLite `ecto_sqlite3` — solid for single-node/lighter setups with WAL mode, though less suited to heavy concurrent writes from public traffic)         | PostgreSQL handles concurrent connections, locking, and transactional workloads much more reliably under public load.                                |
| **Secondary Formats**              | `yaml_elixir`                                                        | (small custom parser for `.properties` — avoids extra dependencies for simple `key=value` files; validate parsed structure strictly)                    | Handles external YAML/config inputs cleanly while keeping untrusted format parsing isolated and bounded.                                             |
| **Rate Limiting**                  | `ETS` (`:write_concurrency`) + OS firewall (`nftables`)              | (`Hammer` / `PlugAttack` — higher-level rate-limiting abstractions; useful if you want prebuilt strategies, though `ETS` + firewall gives full control) | Essential defense in depth without a reverse proxy: firewall blocks excess connections early, while app-level limits return `429 Too Many Requests`. |
| **Password Hashing & KDF**         | `argon2_elixir` (Argon2id, all parameters passed explicitly)         | (`pbkdf2_elixir` — pure Elixir, no NIF, so no C toolchain and no arch-bound package; much weaker against GPU/ASIC guessing)                             | Memory-hard hashing keeps offline guessing expensive after a database leak; a NIF ties packages to the CPU architecture and the OTP major version.   |
| **Symmetric Encryption**           | OTP `:crypto` AES-256-GCM (`crypto_one_time_aead`)                   | (`:crypto` ChaCha20-Poly1305 — equally an AEAD, faster without AES-NI; never ECB/CBC or any mode without authentication)                                | Authenticated encryption detects tampering; fresh random 96-bit nonce per encryption, AAD binds a record to its owner and purpose.                   |
| **JWT (JWS Signatures)**           | OTP `:crypto` + `:public_key` (`SetmyInfo.Cryptography.Jws`, `jwt` app; HS/RS/ES 256-512, EdDSA) | (`joken` on `jose` — the mature, most-used Elixir JWT library, the counterpart of auth0 `java-jwt` under java-jwt-models; may replace the signing layer under the same `jwt` models, API and tests) | `alg` fixed by the service, never taken from the header and never `none`; HMAC secrets at least the hash size, RSA ≥ 2048 bits; `exp` required, 1 s leeway. |
| **Secure Randomness**              | `:crypto.strong_rand_bytes/1`                                        | (`:rand` — never for keys, salts, nonces or tokens: it is not cryptographically secure)                                                                 | Keys, salts, nonces and session tokens must be unpredictable to an attacker.                                                                         |
| **External Processes**             | `Port` with `:spawn_executable` / `System.cmd/3` (argument list)     | (`:os.cmd/1` — passes a string through the shell; never with any user-supplied part)                                                                    | No shell means no command injection; mandatory timeouts and killing the whole process group stop hung or runaway children.                           |
| **Static Checks & Formatting**     | `mix format` + `credo` + `dialyxir`                                  | (`mix compile --warnings-as-errors` alone — catches less; project formatter plugins allowed)                                                            | One enforced style and type/consistency checks keep reviewed code small and readable.                                                                |
| **Security Checks**                | `sobelow` + `mix_audit` (`mix deps.audit`)                           | (`mix hex.audit` — retired packages only, no CVE database)                                                                                              | Finds insecure patterns and dependencies with known CVEs; may report only in CI, but findings are reviewed before every release.                     |
| **Testing & Reports**              | ExUnit (tiers by tags, ADR-0031) + `excoveralls` + `junit_formatter` | (`mix test --cover` — built-in coverage without reports for CI)                                                                                         | Tiered tests against the release artifact, coverage and JUnit reports for CI.                                                                        |
| **Documentation & SBOM**           | `ex_doc` + `sbom` (CycloneDX)                                        | (README only — not enough for published libraries)                                                                                                      | Published API docs; the SBOM lists every shipped dependency for supply-chain and vulnerability tracking.                                             |
| **Library Publishing**             | Hex (`mix hex.publish`), libraries only                              | (private Hex organization or git dependencies — for internal-only libraries)                                                                            | Libraries are versioned and published; services are not published to Hex but packaged and deployed (RPM / release).                                  |

### Notes

* The alternative in parentheses is allowed when its caveat is handled; anything not in this table needs a new row
  first.
* `Phoenix` is not used: `Plug` + `Plug.Router` is the web stack. Choose Phoenix only by changing this ADR.
* Configuration: `config/runtime.exs` + environment variables for BEAM/OTP and endpoint settings (ports, bind address,
  TLS, pool sizes); the Spring Boot style YAML layers of `setmy.info-elixir` commons (`yaml_elixir`) for application
  settings.
* HTTP edge rules, valid from the first endpoint: security headers on every response, `Plug.Parsers` with an explicit
  `:length`, Cowboy timeouts and connection limits, TLS 1.2/1.3 only when exposed.
* A self-contained `mix release` is preferred; installing compiled apps on a shared `/opt/erlang` and `/opt/elixir`
  under hardened `systemd` units is the accepted alternative.

## 4. Rationale (Justification):

A minimal and auditable stack: few layers between untrusted public input and the handlers, mostly the standard library
and OTP, and only widely used libraries with a long production history. Every dependency is a supply-chain and
upgrade cost, so a stdlib choice is preferred whenever it is equally safe (`JSON`, `OptionParser`, `:crypto`).
The BEAM process model (supervision, isolation) gives fault tolerance without extra frameworks.

## 5. Consequences, Impacts & Follow-up Actions

* New Elixir projects use the preferred choices; an alternative is chosen deliberately and its reason written down.
* No Phoenix: web services are built on `Plug.Cowboy` + `Plug.Router`, and need their own security headers, body limits
  and timeouts, which a framework would otherwise give.
* `argon2_elixir` is a NIF: CI agents need `gcc` and `make`, and packages containing it are architecture-specific and
  bound to the OTP major version of the build.
* Security checks (`sobelow`, `mix_audit`) run in every CI build; whether they fail the build is decided per project.
* Reference implementation: `setmy.info-elixir` (commons, cryptography, executor, formatter libraries and demo
  services).

https://adr.github.io/

[Architecture](../index.md)
