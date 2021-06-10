# How to apply for Velocity
Since Velocity has exposed a API to append classes to the classpath, we don't need to have our own ClassLoader, and the setup is simple

### velocity/build.gradle
```diff
 plugins {
     id 'java'
     id 'com.github.johnrengelman.shadow' version '7.0.0'
+    id 'dev.vankka.dependencydownload.plugin' version 'VERSION'
 }


 repositories {
     mavenCentral()
     maven {
         name = 'velocitypowered-repo'
         url = 'https://repo.velocitypowered.com/releases/'
     }
     maven {
         name = 'minecraft-libraries'
         url = 'https://libraries.minecraft.net/'
     }
     maven {
         name = 'spongepowered-repo'
         url = 'https://repo.spongepowered.org/maven'
     }
 }

 dependencies {
     compileOnly 'com.velocitypowered:velocity-api:1.1.0'
     annotationProcessor 'com.velocitypowered:velocity-api:1.1.0'

+    implementation 'dev.vankka.MinecraftDependencyDownload:velocity:VERSION'
 }

 jar {
+    dependsOn generateRuntimeDownloadResourceForRuntimeDownload
     finalizedBy shadowJar
 }
```

### velocity/src/main/java/com/example/velocity/VelocityPlugin.java
```java
package com.example.velocity;

import com.google.inject.Inject;
import com.velocitypowered.api.event.proxy.ProxyInitializeEvent;
import com.velocitypowered.api.event.Subscribe;
import com.velocitypowered.api.plugin.Plugin;
import com.velocitypowered.api.proxy.ProxyServer;
import dev.vankka.dependencydownload.DependencyManager;
import dev.vankka.dependencydownload.repository.StandardRepository;
import dev.vankka.mcruntimedependencydownload.velocity.classpath.VelocityClasspathAppender;
import org.json.JSONObject;
import org.slf4j.Logger;

import java.io.File;
import java.util.Collections;
import java.util.concurrent.Executor;
import java.util.concurrent.Executors;

@Plugin(
        id = "example-plugin",
        name = "ExamplePlugin",
        version = "1.0.0"
)
public class MDDTestVelocity {

    @Inject
    private Logger logger;

    @Inject
    private ProxyServer proxyServer;

    @Subscribe
    public void onProxyInitialization(ProxyInitializeEvent event) {
        try {
            DependencyManager manager =  new DependencyManager(new File("cache").toPath());
            manager.loadFromResource(getClass().getClassLoader().getResource("runtimeDownloadOnly.txt"));

            Executor executor = Executors.newCachedThreadPool();
            manager.downloadAll(executor, Collections.singletonList(new StandardRepository("https://repo1.maven.org/maven2"))).join();
            manager.relocateAll(executor).join();
            manager.loadAll(executor, new VelocityClasspathAppender(this, proxyServer)).join();
        } catch (Throwable t) {
            logger.error("Failed to load dependencies");
            t.printStackTrace();
        }
    }
}
```