# ARCHITECTURE.md

## 1. JAVA PACKAGE STRUCTURE
```text
com.aurora.mmorpg/
├── bootstrap/              # Lifecycle orchestrator, async thread pools, plugin initialization sequence
├── core/                   # Sealed base contracts, exception hierarchy, Java 21 utility wrappers
├── registry/               # ServiceRegistry, ModuleManager, dependency injection wiring
├── persistence/            # HikariCP config provider, DAO interfaces, PDC NamespacedKey factories
├── data/                   # Immutable records, enums, DTOs for relational mapping & runtime state
├── services/               # Business logic managers (PlayerService, ClassService, CurrencyService)
├── networking/             # Async packet dispatchers, chat filter pipelines