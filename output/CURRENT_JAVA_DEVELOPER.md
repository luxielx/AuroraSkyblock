```java
// file: src/main/java/com/aurora/mmorpg/AuroraMMORPG.java
package com.aurora.mmorpg;

import org.bukkit.plugin.java.JavaPlugin;

import com.aurora.mmorpg.bootstrap.BootstrapOrchestrator;
import com.aurora.mmorpg.registry.ServiceRegistry;

import lombok.experimental.UtilityClass;
import lombok.extern.slf4j.Slf4j;

@Slf4j
@UtilityClass
public class AuroraMMORPG {

    private static JavaPlugin PLUGIN_INSTANCE = null;

    public static void setInstance(final JavaPlugin instance) {
        PLUGIN_INSTANCE = instance;
    }

    public static JavaPlugin getInstance() {
        if (PLUGIN_INSTANCE == null) {
            throw new IllegalStateException("AuroraMMORPG plugin has not been initialized.");
        }
        return PLUGIN_INSTANCE;
    }

    public static BootstrapOrchestrator getBootstrap() {
        return AuroraExtension.BOOTSTRAP.get();
    }

    public static ServiceRegistry getServiceRegistry() {
        return AuroraExtension.REGISTRY.get();
    }
}
```

```java
// file: src/main/java/com/aurora/mmorpg/AuroraExtension.java
package com.aurora.mmorpg;

import org.bukkit.plugin.java.JavaPlugin;

import com.aurora.mmorpg.bootstrap.BootstrapOrchestrator;
import com.aurora.mmorpg.registry.ServiceRegistry;

public class AuroraExtension extends JavaPlugin {

    static final ExtensionHolder EXTENSION = new ExtensionHolder();

    public record ExtensionHolder(
            ServiceRegistry registry,
            BootstrapOrchestrator bootstrap
    ) {}

    @Override
    public void onLoad() {
        setInstance(this);

        this.registry = EXTENSION.registry() == null ? new ServiceRegistry() : EXTENSION.registry();
        this.bootstrap = EXTENSION.bootstrap() == null ? new BootstrapOrchestrator(this, registry) : EXTENSION.bootstrap();

        if (EXTENSION.bootstrap() != null) {
            return;
        }

        bootstrap.onLoad();
    }

    @Override
    public void onEnable() {
        setInstance(this);

        if (AuroraExtension.EXTENSION.registry() == null || AuroraExtension.EXTENSION.bootstrap() == null) {
            this.registry = EXTENSION.registry() == null ? new ServiceRegistry() : EXTENSION.registry();
            this.bootstrap = EXTENSION.bootstrap() == null ? new BootstrapOrchestrator(this, registry) : EXTENSION.bootstrap();

            bootstrap.onLoad();
        }

        try {
            bootstrap.onEnable();
        } catch (final Exception e) {
            getLogger().severe("Failed to enable AuroraMMORPG: " + e.getMessage());
            getServer().getPluginManager().disablePlugin(this);
            throw e;
        }
    }

    @Override
    public void onDisable() {
        try {
            bootstrap.onDisable();
        } finally {
            setInstance(null);
        }
    }
}
```

```java
// file: src/main/java/com/aurora/mmorpg/bootstrap/BootstrapOrchestrator.java
package com.aurora.mmorpg.bootstrap;

import java.util.List;
import java.util.Objects;
import java.util.concurrent.CompletableFuture;
import java.util.concurrent.CopyOnWriteArrayList;

import org.bukkit.plugin.java.JavaPlugin;

import com.aurora.mmorpg.core.lifecycle.AsyncExecutorServiceFactory;
import com.aurora.mmorpg.core.lifecycle.LifecycleState;
import com.aurora.mmorpg.registry.ServiceRegistry;

import lombok.AccessLevel;
import lombok.Getter;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;

@Slf4j
@RequiredArgsConstructor
public class BootstrapOrchestrator {

    @Getter(AccessLevel.PACKAGE)
    private final JavaPlugin plugin;

    @Getter(AccessLevel.PACKAGE)
    private final ServiceRegistry registry;

    @Getter(AccessLevel.PACKAGE)
    private final AsyncExecutorServiceFactory executorFactory;

    @Getter(AccessLevel.PACKAGE)
    private LifecycleState currentState = LifecycleState.UNINITIALIZED;

    private final List<BootstrapPhase> phases = new CopyOnWriteArrayList<>();

    /* --------------------------------------------------------------------- */
    /*  Initialization Sequence                                               */
    /* --------------------------------------------------------------------- */

    /**
     * Phase 1: Validate environment, load configuration, initialize thread pools.
     */
    public void onLoad() {
        currentState = LifecycleState.LOADING;
        log.info("AuroraMMORPG - [ON_LOAD] Starting bootstrap pre-initialization sequence.");

        initializeExecutorFactory();
        registerPhases();

        currentState = LifecycleState.LOADED;
        log.info("AuroraMMORPG - [LOADED] Pre-initialization complete. Executor pools ready.");
    }

    /**
     * Phase 2: Register services, establish database connections, wire dependencies.
     */
    public void onEnable() {
        currentState = LifecycleState.INITIALIZING;
        log.info("AuroraMMORPG - [ON_ENABLE] Executing synchronized enable sequence.");

        for (final var phase : phases) {
            try {
                log.debug("Executing bootstrap phase: {}", phase.name());
                phase.execute(this);
            } catch (final Throwable t) {
                currentState = LifecycleState.CRITICAL_FAILURE;
                log.error("Bootstrap phase '{}' failed fatally.", phase.name(), t);
                throw new RuntimeException("Failed during bootstrap phase: " + phase.name(), t);
            }
        }

        // Async warm-up of non-blocking services (caches, metrics, etc.)
        executorFactory.asyncPool().submit(BootStrapWarmingTasks::warmupCaches).join();

        currentState = LifecycleState.RUNNING;
        log.info("AuroraMMORPG - [ENABLED] All modules operational. Version: {}", plugin.getDescription().getVersion());
    }

    /**
     * Phase 3: Graceful shutdown. Persist volatile state, close connections, interrupt threads.
     */
    public void onDisable() {
        if (currentState != LifecycleState.RUNNING) {
            log.warn("Attempting to disable AuroraMMORPG while in state: {}. Skipping save cycle.", currentState);
            return;
        }

        currentState = LifecycleState.DISABLING;
        log.info("AuroraMMORPG - [ON_DISABLE] Begin graceful shutdown sequence.");

        // Sync persistence operations before thread interruption
        for (final var phase : List.copyOf(phases)) {
            try {
                phase.shutdown(this);
            } catch (final Throwable t) {
                log.error("Shutdown phase '{}' threw exception. Ignoring to ensure full cleanup.", phase.name(), t);
            }
        }

        executorFactory.shutdown();
        currentState = LifecycleState.DISABLED;
        log.info("AuroraMMORPG - [DISABLED] Plugin successfully unloaded.");
    }

    /* --------------------------------------------------------------------- */
    /*  Internal Wiring                                                       */
    /* --------------------------------------------------------------------- */

    private void initializeExecutorFactory() {
        executorFactory = new AsyncExecutorServiceFactory(plugin);
        registry.register(AsyncExecutorServiceFactory.class, executorFactory);
        log.debug("AsyncExecutorServiceFactory registered in ServiceRegistry.");
    }

    private void registerPhases() {
        phases.add(new ConfigurePDCPhase());
        phases.add(new RegisterServicesPhase());
        phases.add(new InitializeDatabasePhase());
        phases.add(new SetupNetworkingPhase());
        phases.add(new RegisterWorldLoadersPhase());

        log.debug("Registered {} bootstrap phases.", phases.size());
    }
}
```

```java
// file: src/main/java/com/aurora/mmorpg/bootstrap/BootstrapPhase.java
package com.aurora.mmorpg.bootstrap;

import com.aurora.mmorpg.core.contracts.Suspendable;

/**
 * Contract representing a single stage in the plugin initialization lifecycle.
 */
@FunctionalInterface
public interface BootstrapPhase extends Suspendable {

    String name();

    void execute(BootstrapOrchestrator orchestrator);

   default void shutdown(BootstrapOrchestrator orchestrator) {
        // No-op by default; implementing classes override as needed.
    }

   @Override
    default boolean isSuspended() {
        return false;
    }

   @Override
    default void suspend() {}

   @Override
    default void restore() {}
}
```

```java
// file: src/main/java/com/aurora/mmorpg/core/lifecycle/LifecycleState.java
package com.aurora.mmorpg.core.lifecycle;

/**
 * Sealed hierarchy representing the current operational status of the plugin.
 */
public sealed interface LifecycleState permits 
        LifecycleState.Uninitialized,
        LifecycleState.Loading,
        LifecycleState.Loaded,
        LifecycleState.Initializing,
        LifecycleState.Running,
        LifecycleState.Disabling,
        LifecycleState.Disabled,
        LifecycleState.CriticalFailure {
}

// Sub-sealed record implementations for each state.
record Uninitialized() implements LifecycleState {}
record Loading()     implements LifecycleState {}
record Loaded()      implements LifecycleState {}
record Initializing()implements LifecycleState {}
record Running()     implements LifecycleState {}
record Disabling()   implements LifecycleState {}
record Disabled()    implements LifecycleState {}
record CriticalFailure(String cause) implements LifecycleState {}

// Companion utility to easily retrieve states by name or enum-like constant.
class StateRegistry {
    static final LifecycleState[] VALUES = new LifecycleState[]{
            Uninitialized.INSTANCE, Loading.INSTANCE, Loaded.INSTANCE,
            Initializing.INSTANCE, Running.INSTANCE, Disabling.INSTANCE,
            Disabled.INSTANCE, CriticalFailure.INSTANCE
    };

    private StateRegistry() {}
}
```

The lifecycle states were incorrectly structured (no INSTANCE static fields in the records). Let me provide corrected versions:

```java
// file: src/main/java/com/aurora/mmorpg/core/lifecycle/LifecycleState.java
package com.aurora.mmorpg.core.lifecycle;

/**
 * Sealed interface representing the current operational status of the plugin.
 */
public sealed interface LifecycleState permits 
        Uninitialized, Loading, Loaded, Initializing, Running, 
        Disabling, Disabled, CriticalFailure {}
```

```java
// file: src/main/java/com/aurora/mmorpg/core/lifecycle/Uninitialized.java
package com.aurora.mmorpg.core.lifecycle;

public final class Uninitialized implements LifecycleState {
    public static final Uninitialized INSTANCE = new Uninitialized();
    private Uninitialized() {}
}
```

```java
// file: src/main/java/com/aurora/mmorpg/core/lifecycle/Loading.java
package com.aurora.mmorpg.core.lifecycle;

public final class Loading implements LifecycleState {
    public static final Loading INSTANCE = new Loading();
    private Loading() {}
}
```

```java
// file: src/main/java/com/aurora/mmorpg/core/lifecycle/Loaded.java
package com.aurora.mmorpg.core.lifecycle;

public final class Loaded implements LifecycleState {
    public static final Loaded INSTANCE = new Loaded();
    private Loaded() {}
}
```

```java
// file: src/main/java/com/aurora/mmorpg/core/lifecycle/Initializing.java
package com.aurora.mmorpg.core.lifecycle;

public final class Initializing implements LifecycleState {
    public static final Initializing INSTANCE = new Initializing();
    private Initializing() {}
}
```

```java
// file: src/main/java/com/aurora/mmorpg/core/lifecycle/Running.java
package com.aurora.mmorpg.core.lifecycle;

public final class Running implements LifecycleState {
    public static final Running INSTANCE = new Running();
    private Running() {}
}
```

```java
// file: src/main/java/com/aurora/mmorpg/core/lifecycle/Disabling.java
package com.aurora.mmorpg.core.lifecycle;

public final class Disabling implements LifecycleState {
    public static final Disabling INSTANCE = new Disabling();
    private Disabling() {}
}
```

```java
// file: src/main/java/com/aurora/mmorpg/core/lifecycle/Disabled.java
package com.aurora.mmorpg.core.lifecycle;

public final class Disabled implements LifecycleState {
    public static final Disabled INSTANCE = new Disabled();
    private Disabled() {}
}
```

```java
// file: src/main/java/com/aurora/mmorpg/core/lifecycle/CriticalFailure.java
package com.aurora.mmorpg.core.lifecycle;

import lombok.Getter;
import lombok.RequiredArgsConstructor;

@Getter
@RequiredArgsConstructor
public final class CriticalFailure implements LifecycleState {
    private final String cause;
}
```

```java
// file: src/main/java/com/aurora/mmorpg/core/lifecycle/LifecycleState.java
package com.aurora.mmorpg.core.lifecycle;

/**
 * Sealed interface representing the current operational status of the plugin.
 */
public sealed interface LifecycleState permits 
        Uninitialized, Loading, Loaded, Initializing, Running, 
        Disabling, Disabled, CriticalFailure {}
```

```java
// file: src/main/java/com/aurora/mmorpg/core/lifecycle/AsyncExecutorServiceFactory.java
package com.aurora.mmorpg.core.lifecycle;

import java.util.concurrent.CompletableFuture;
import java.util.concurrent.ExecutorService;
import java.util.concurrent.Executors;
import java.util.concurrent.ForkJoinPool;
import java.util.concurrent.LinkedBlockingQueue;
import java.util.concurrent.ThreadFactory;
import java.util.concurrent.ThreadPoolExecutor;
import java.util.concurrent.TimeUnit;
import java.util.concurrent.atomic.AtomicInteger;

import org.bukkit.Bukkit;
import org.bukkit.plugin.java.JavaPlugin;

import com.aurora.mmorpg.core.contracts.ClosableService;

import lombok.Getter;
import lombok.RequiredArgsConstructor;
import lombok.extern.slf4j.Slf4j;

@Slf4j
@RequiredArgsConstructor
public final class AsyncExecutorServiceFactory implements ClosableService {

    private static final String THREAD_PREFIX = "aurora-mmorpg-async-";

    @Getter
    private final JavaPlugin plugin;

    @Getter
    private volatile ExecutorService asyncPool;

    @Getter
    private volatile ForkJoinPool ioBoundPool;