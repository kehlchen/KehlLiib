

# KehlLib

<p align="center">
  <img src="https://raw.githubusercontent.com/kehlchen/KehlLiib/refs/heads/master/banner.png" alt="KehlLib Banner" width="100%">
</p>

**A modular development framework for Paper and Purpur plugins.**

KehlLib provides reusable APIs and infrastructure for Minecraft server developers. Instead of rebuilding lifecycle management, scheduling, persistence, commands, GUIs, and integrations in every plugin, you can build on a shared and modular foundation.

The project is split into a public API, a Paper implementation, a standalone plugin, and optional integration modules.

**Requirements:** Java 25 · Paper/Purpur · Minecraft 26.3 API

## Features

| Area | What KehlLib provides |
|---|---|
| **Lifecycle & services** | Lifecycle modules, service registry, resource management, internal event bus |
| **Scheduling** | Sync/async tasks and entity-/location-bound scheduling APIs |
| **Player systems** | UUID-based player services, profiles, preferences, AFK and playtime abstractions |
| **Commands & permissions** | Fluent command builder, typed arguments, cooldowns, tab completion |
| **Items & GUIs** | Item builders, custom item identifiers, inventory definitions and managed GUI sessions |
| **Configuration** | YAML, JSON, TOML and properties configuration, serialization and localization |
| **Persistence** | SQLite, MySQL, MariaDB and PostgreSQL, storage providers, repositories and migrations |
| **Caching** | Bounded thread-safe caches with TTL, eviction policies and asynchronous loading |
| **World & gameplay** | World, chunk, block, location, entity, region, particle and effect services |
| **Networking** | HTTP client, WebSockets, webhooks and plugin messaging |
| **Integrations** | Optional Redis, Vault, BungeeCord and Velocity modules |
| **Advanced systems** | Packet abstractions, virtual entities, holograms, profiling, metrics and diagnostics |

Features are separated into modules where appropriate, so projects can depend on the parts they actually use.

## Modules

| Module | Artifact | Description |
|---|---|---|
| `api` | `kehllib-api` | Public interfaces, contracts and data types |
| `core` | `kehllib-core` | Paper implementations and shared infrastructure |
| `plugin` | `kehllib` | Standalone Paper/Purpur plugin |
| `example-plugin` | — | Minimal example plugin |
| `integration-redis` | `kehllib-integration-redis` | Lettuce-based Redis integration |
| `integration-vault` | `kehllib-integration-vault` | Vault economy adapter |
| `integration-bungee` | `kehllib-integration-bungee` | Paper-side BungeeCord integration |
| `integration-velocity` | `kehllib-integration-velocity` | Separate Velocity proxy module |

All artifacts use the group `dev.kehlchen` and the current project version `1.0`.

## Getting started

### Add KehlLib to Gradle

For a plugin that embeds the core implementation:

```kotlin
repositories {
    mavenCentral()
    maven("https://repo.papermc.io/repository/maven-public/")
}

dependencies {
    implementation("dev.kehlchen:kehllib-core:1.0")
    compileOnly("io.papermc.paper:paper-api:26.3.build.+")
}
```

If your server uses the standalone KehlLib plugin, depend on its API and declare KehlLib as a plugin dependency instead of bundling another core runtime:

```kotlin
dependencies {
    implementation("dev.kehlchen:kehllib-api:1.0")
    compileOnly("dev.kehlchen:kehllib:1.0")
}
```

Add only the optional integration artifacts your project needs. See the [installation guide](docs/getting-started/installation.md) for setup details.

### Use the API

Services are accessed through the runtime service registry:

```java
Scheduler scheduler = runtime.services().getRequired(Scheduler.class);

scheduler.runSyncLater(plugin, Duration.ofSeconds(5), () ->
    Bukkit.broadcast(Component.text("Ready"))
);
```

For entity and location operations, use the ownership-aware APIs:

```java
scheduler.runForEntity(plugin, player, () ->
    player.getInventory().addItem(item)
);
```

The scheduler selects the appropriate implementation for the runtime. On Folia, world and entity work must use the corresponding region- or entity-bound APIs.

More examples are available in the [usage documentation](docs/examples/usage.md).

## Architecture

KehlLib follows a modular architecture:

- **API** defines the public contracts that plugins consume.
- **Core** contains the Paper-oriented implementations and shared infrastructure.
- **Plugin** packages the API and core as a standalone server plugin and registers the services.
- **Integrations** keep optional platform and provider dependencies separate.

The runtime manages lifecycle modules, services and registered resources. Resources such as databases, caches and network connections can be closed deterministically during shutdown.

Read the [architecture overview](docs/fundamentals/architecture.md) for more detail.

## Compatibility and limitations

KehlLib targets the Paper API for Minecraft 26.3 and is intended for Paper and Purpur environments.

Some features require additional setup or runtime-specific implementations:

- Packet interception and virtual entity packet delivery require an optional packet backend.
- The Velocity integration is a separate proxy plugin; it is not installed as a Paper plugin.
- Folia support is API- and operation-specific. Do not assume every integration or subsystem is Folia-compatible.
- Redis, Vault, proxy integrations and real server behavior must be validated in their target environments.

See [platform compatibility](docs/compatibility/platforms.md) and the relevant integration guides before deploying.

## Build from source

```bash
git clone https://github.com/kehlchen/KehlLiib.git
cd KehlLiib

./gradlew build
```

On Windows, use `gradlew.bat build`.

Useful tasks:

```bash
./gradlew test
./gradlew :plugin:build
./gradlew publishToMavenLocal
```

The project uses Gradle Kotlin DSL and a Java 25 toolchain.

## Documentation

- [Documentation index](docs/README.md)
- [Installation](docs/getting-started/installation.md)
- [Architecture](docs/fundamentals/architecture.md)
- [Lifecycle and services](docs/fundamentals/lifecycle-services.md)
- [Runtime APIs](docs/api/runtime.md)
- [Developer APIs](docs/api/developer.md)
- [Persistence and storage](docs/api/persistence.md)
- [World and gameplay](docs/api/world-gameplay.md)
- [Networking and integrations](docs/api/networking-integrations.md)
- [Compatibility and threading](docs/compatibility/platforms.md)
- [Examples](docs/examples/usage.md)
- [Troubleshooting](docs/troubleshooting.md)

---

**KehlLib** · Built for developers who want a reusable foundation for their Minecraft plugins.

