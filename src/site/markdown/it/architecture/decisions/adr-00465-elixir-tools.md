# Architecture Decision Record (ADR)

ADR-0045: Elixir libraries and tools Ultra-light Architecture Decision Record (ADR)

## 1. Status:

**Draft**

## 2. Context

Make list of prferred and secondary Elixir/BEAM platform tools and libraries.

## 3. Decision

| Layer / Area                       | Proven & Hardened Choice (Public Edge)                            | Alternative in Parentheses & Why / Public-Network Caveat                                                                                                | Why It Matters on Public Exposure                                                                                                                    |
|------------------------------------|-------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Build & Packaging**              | `mix` + `mix release`                                             | (`mix` + Docker / `systemd` hardening)                                                                                                                  | Self-contained OTP release with BEAM/ERTS; pair with non-root user and OS sandboxing (`systemd` / container limits) when exposed directly.           |
| **HTTP Server & TLS**              | `Plug.Cowboy` (with HTTPS/SSL options)                            | (`Bandit` — newer pure-BEAM HTTP/1.1 & HTTP/2 server; verify TLS/ALPN and timeout settings under public load)                                           | Cowboy/Ranch has years of production and protocol-edge mileage; TLS 1.2/1.3, cert paths, and timeouts must be tightly configured at the edge.        |
| **Routing & REST**                 | `Plug.Router`                                                     | (`Phoenix.Router` — full web framework; smaller surface area in `Plug.Router` makes per-route auth/guards easier to audit)                              | Keeps REST pipelines explicit and minimal so fewer layers sit between untrusted public requests and handlers.                                        |
| **Security Headers & Body Limits** | `Plug` (custom security headers + `Plug.Parsers` `:length` limit) | (`Corsica` — only add if cross-origin browser access is explicitly required; keep origin allowlists strict)                                             | Sets HSTS, `X-Content-Type-Options`, and `X-Frame-Options` directly and caps body size to prevent oversized payload memory spikes.                   |
| **JSON Processing**                | `Jason`                                                           | (`Erlang :json` — built-in OTP JSON module in newer releases; avoid dynamic atom creation from untrusted keys)                                          | Battle-tested JSON encoding/decoding; never convert arbitrary user input into atoms, which are not garbage-collected on BEAM.                        |
| **Data Validation**                | `Ecto.Changeset` (schemaless / embedded)                          | (`Norm` — spec/generative style; less ubiquitous for standard API validation than `Ecto.Changeset`)                                                     | Strictly casts and validates types, required fields, and constraints before untrusted data hits business logic or DB queries.                        |
| **GraphQL**                        | `Absinthe` (`absinthe` + `absinthe_plug`)                         | (`Absinthe.Phoenix` — useful if using Phoenix/channels; still requires query depth/complexity limits and introspection care)                            | Mature BEAM GraphQL stack; enforce query depth/complexity caps and disable or restrict introspection in production.                                  |
| **Lifecycle Management**           | OTP `Application` + `Supervisor`                                  | (`DynamicSupervisor` + `Registry` — great for dynamic per-client/worker processes; bound process counts to prevent DoS)                                 | Isolates crashes per process so a single bad request or worker failure cannot take down the whole node.                                              |
| **Configuration & Profiles**       | `config/runtime.exs` + environment variables                      | (external secret files / Vault injection — avoid baking secrets or environment-specific paths into release artifacts)                                   | Loads TLS certs, ports, bind addresses, and pool limits at runtime rather than hardcoding them at compile time.                                      |
| **CLI Arguments**                  | `OptionParser`                                                    | (`Mix.Task` — mainly for dev/build/ops workflows; `OptionParser` works cleanly inside standalone release scripts/entrypoints)                           | Predictable standard-library flag parsing for administrative entrypoints and operational maintenance commands.                                       |
| **Database Access**                | `Ecto.Repo`                                                       | (direct `Postgrex` / `Exqlite` — lower-level driver access; `Ecto.Repo` gives clean parameterized queries and transactions)                             | Prevents SQL injection via parameterized queries and explicit transactions; never expose the database port publicly.                                 |
| **Connection Pooling**             | `DBConnection` (`Ecto.Repo` pool)                                 | (`NimblePool` — general-purpose BEAM pooling; `DBConnection` is standard and battle-tested for DB pools)                                                | Caps concurrent DB connections (`:pool_size`) so public traffic bursts queue cleanly or fail fast instead of saturating DB threads.                  |
| **Schema Migrations**              | `Ecto.Migrator`                                                   | (external migration runner / pre-start script — running migrations in a controlled step avoids race conditions on multi-instance starts)                | Applies versioned schema changes deterministically rather than on incoming public HTTP traffic.                                                      |
| **Target Databases**               | PostgreSQL (`postgrex`)                                           | (SQLite `ecto_sqlite3` — solid for single-node/lighter setups with WAL mode, though less suited to heavy concurrent writes from public traffic)         | PostgreSQL handles concurrent connections, locking, and transactional workloads much more reliably under public load.                                |
| **Secondary Formats**              | `yaml_elixir`                                                     | (small custom parser for `.properties` — avoids extra dependencies for simple `key=value` files; validate parsed structure strictly)                    | Handles external YAML/config inputs cleanly while keeping untrusted format parsing isolated and bounded.                                             |
| **Rate Limiting**                  | `ETS` (`:write_concurrency`) + OS firewall (`nftables`)           | (`Hammer` / `PlugAttack` — higher-level rate-limiting abstractions; useful if you want prebuilt strategies, though `ETS` + firewall gives full control) | Essential defense in depth without a reverse proxy: firewall blocks excess connections early, while app-level limits return `429 Too Many Requests`. |

### Notes

* ...

## 4. Rationale (Justification):

...

## 5. Consequences, Impacts & Follow-up Actions

* ...

https://adr.github.io/

[Architecture](../index.md)
