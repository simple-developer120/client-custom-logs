Client Custom Logs

A lightweight Minecraft Fabric mod that provides a custom log format for your mod's messages while preserving Minecraft's familiar log output format.

![Preview](./image/image.jpg)

Features

- Custom log formatting for your mod.
- Custom-formatted messages in the Minecraft console.
- Custom-formatted messages in the in-game log console.
- Keeps regular Minecraft and other mod messages in their original format.
- Supports custom log levels such as "INFO", "WARN", and "ERROR".
- Uses Log4j2 configuration loaded from the mod's resources.
- Provides a simple API for writing custom-formatted log messages.
- Designed for Minecraft Fabric mods.

How It Works

The mod creates a dedicated Log4j2 logger using your mod ID.

Example:
```java
public static final String MOD_ID = "yourid";
public static final Logger LOGGER = LogManager.getLogger(MOD_ID);
```
You can then write log messages using:
```java
LOGGER.info("Loading Mod...");
LOGGER.warn("This is a warning.");
LOGGER.error("Something went wrong.");
```
Custom messages are displayed using the following format:
```log
[15:20:10] [Custom Format/INFO]: Loading Mod...
[15:20:11] [Custom Format/WARN]: This is a warning.
[15:20:12] [Custom Format/ERROR]: Something went wrong.
```
Meanwhile, regular Minecraft and other mod messages retain their usual format:
```log
[15:20:10] [Render thread/INFO]: Minecraft message
```
How Log4j2 Is Configured

The mod loads its custom Log4j2 configuration from:

src/main/resources/logs/log4j2.xml

During initialization, the mod searches the classpath for "log4j2.xml" and applies it through Log4j2's "LoggerContext".

The configuration defines separate appenders for regular Minecraft logs and custom mod logs.

Logger Configuration

The custom logger is defined as:
```xml
<Logger name="yourid" level="info" additivity="false">
    <AppenderRef ref="youridConsole"/>
    <AppenderRef ref="youridGuiConsole"/>
    <AppenderRef ref="youridFile"/>
</Logger>
```
The "additivity="false"" setting prevents custom log messages from propagating to the root logger.

This helps prevent the same message from being printed again through the root logger's appenders.

Custom Log Appenders

The custom logger uses three appenders:

1. Console Appender

Displays custom-formatted messages in the console:
```xml
<Console name="youridConsole" target="SYSTEM_OUT">
    <PatternLayout pattern="[%d{HH:mm:ss}] [Custom Format/%level]: %msg{nolookups}%n"/>
</Console>
```
2. In-Game Console Appender

Displays custom-formatted messages in the Minecraft in-game log console:
```xml
<Queue name="youridGuiConsole">
    <PatternLayout pattern="[%d{HH:mm:ss}] [Custom Format/%level]: %msg{nolookups}%n"/>
</Queue>
```
3. File Appender

Writes custom-formatted messages to the configured log file:
```xml
<RollingRandomAccessFile
    name="youridFile"
    fileName="logs/latest.log"
    filePattern="logs/%d{yyyy-MM-dd}-%i.log.gz">

    <PatternLayout pattern="[%d{HH:mm:ss}] [Custom Format/%level]: %msg{nolookups}%n"/>

    <Policies>
        <TimeBasedTriggeringPolicy/>
        <OnStartupTriggeringPolicy/>
    </Policies>
</RollingRandomAccessFile>
```
Important: In this example, both the regular Minecraft file appender and the custom file appender point to "logs/latest.log". They use different layouts but share the same destination. This configuration has been tested in the project, but using multiple file appenders for the same file may cause conflicts in other environments.

Example Output

Custom log messages:
```log
[15:20:09] [Custom Format/INFO]: Loading Mod...
[15:20:10] [Custom Format/INFO]: Mod Loaded successfully!
```
Regular Minecraft messages:
```log
[15:20:10] [Render thread/INFO]: Minecraft message
```
Usage

Create a logger in your mod's main class.

Example file:

"src/main/java/com/mymod/MyMod.java"
```java
package com.mymod;

import net.fabricmc.api.ClientModInitializer;
import net.minecraft.util.Identifier;
import org.apache.logging.log4j.LogManager;
import org.apache.logging.log4j.Logger;
import org.apache.logging.log4j.core.LoggerContext;

public class MyMod implements ClientModInitializer {

    public static final String MOD_ID = "mymod";
    public static final Logger LOGGER = LogManager.getLogger(MOD_ID);

    public static Identifier id(String path) {
        return new Identifier(MOD_ID, path);
    }

    @Override
    public void onInitializeClient() {
        format();
    }

    public void format() {
        try {
            var configUrl = getClass().getResource("/logs/log4j2.xml");

            if (configUrl != null) {
                LoggerContext context =
                    (LoggerContext) LogManager.getContext(false);

                context.setConfigLocation(configUrl.toURI());
                context.reconfigure();

                LOGGER.info("Loading...");
            } else {
                LOGGER.warn("[MyMod] Could not find log4j2.xml in mod resources.");
            }

        } catch (Exception e) {
            LOGGER.warn(
                "[MyMod] Failed to load log4j2.xml: {}",
                e.getMessage()
            );
            e.printStackTrace();
        }

        LOGGER.info("Hello from my mod!");
    }
}
```
Place your custom Log4j2 configuration at:

"src/main/resources/logs/log4j2.xml"

Remember to use the same mod ID in both the Java logger and the XML configuration.

Requirements

- Minecraft Java Edition.
- Fabric Loader.
- Fabric API.
- A Java version compatible with your Minecraft version.

Project Structure
```txt
src/
└── main/
    ├── java/
    │   └── Initlogs.java
    │
    └── resources/
        └── logs/
            └── log4j2.xml
```
Why Use Client Custom Logs?

Minecraft's default logging system is useful for general game and mod messages. However, when developing larger mods, the console can become crowded with messages from different sources.

Client Custom Logs makes your own mod messages easier to identify by giving them a dedicated format:
```txt
[Custom Format/INFO]
[Custom Format/WARN]
[Custom Format/ERROR]
```
This is especially useful for debugging, development, and monitoring your mod's activity.

License

This project is provided as an open-source example for Minecraft Fabric mod development.

You are free to modify and adapt the implementation for your own Fabric projects.
