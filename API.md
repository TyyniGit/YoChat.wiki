# YoChat Developer API Wiki

Yes! This free plugin also has a comprehensive API! Here you'll learn how to integrate YoChat into your own plugins with detailed examples and explanations.

The API is powerful but straightforward. You'll need basic Java and Minecraft plugin knowledge to use it effectively.

Note that plugins using the YoChat API should not use it immediately in ```onEnable()``` if they do not load after the worlds.
To achieve loading after worlds, put this in your ```plugin.yml```:
```yaml
load: POSTWORLD
```

---

## Table of Contents

1. [Dependency Setup](#dependency-setup)
2. [Getting Started](#getting-started)
3. [Chat Channels](#chat-channels)
4. [Message Formatting & Parsing](#message-formatting--parsing)
5. [Mute Management](#mute-management)
6. [Prefix & Suffix Management](#prefix--suffix-management)
7. [Chat Pipeline](#chat-pipeline)
8. [Events](#events)
9. [Code Examples](#code-examples)

---

## Dependency Setup

### Maven Configuration

Add the JitPack repository to your `pom.xml`:

```xml
<repositories>
    <repository>
        <id>jitpack.io</id>
        <url>https://jitpack.io</url>
    </repository>
</repositories>
```

Then add the YoChat dependency:

```xml
<dependency>
    <groupId>com.github.TyyniGit</groupId>
    <artifactId>YoChat</artifactId>
    <version>v1.2.2</version>
    <scope>provided</scope>
</dependency>
```

### Gradle Configuration

If you're using Gradle, add the JitPack repository:

```gradle
repositories {
    maven { url 'https://jitpack.io' }
}
```

And the dependency:

```gradle
dependencies {
    compileOnly 'com.github.TyyniGit:YoChat:v1.2.2'
}
```

### Plugin Dependency

In your `plugin.yml`, soft-depend on YoChat:

```yml
name: YourPlugin
version: 1.0.0
main: com.example.YourPlugin
softdepend: [ YoChat ]
```

This ensures your plugin loads after YoChat if it's installed, but doesn't require it.

---

## Getting Started

### Accessing the API

YoChat exposes its functionality through the **`YoChatAPI`** class, which serves as the main entry point for all operations. There are two ways to use the API:

#### Method 1: Direct Static Methods

Use static methods directly from `YoChatAPI`:

```java
import me.tyyni.yoChat.yoChatAPI.YoChatAPI;
import me.tyyni.yoChat.yoChatPlugin.objects.ChatChannel;
import java.util.Collection;

Collection<ChatChannel> channels = YoChatAPI.getChannels();
```

#### Method 2: Get the Main Plugin Instance

For more complex operations, get the main YoChat plugin instance:

```java
import me.tyyni.yoChat.yoChatAPI.YoChatAPI;
import me.tyyni.yoChat.yoChatPlugin.YoChat;

YoChat yoChat = YoChatAPI.getPlugin();
yoChat.getPrefixManager().setPrefix(player, "<red>Example</red>");
```

### Null Safety

Always check if the plugin is enabled before using the API. YoChat can be installed but disabled in the config:

```java
if (Bukkit.getPluginManager().isPluginEnabled("YoChat")) {
    YoChatAPI.sendGlobalMessage(message, sender);
} else {
    Bukkit.getLogger().warning("YoChat is not enabled!");
}
```

---

## Chat Channels

Chat channels allow you to create isolated chat areas with specific visibility and formatting rules.

### Creating Channels

Create a new chat channel with specific properties:

```java
import me.tyyni.yoChat.yoChatAPI.YoChatAPI;
import me.tyyni.yoChat.yoChatPlugin.objects.ChatChannel;
import java.util.Set;

// Create a radius-based channel (50 blocks, unrestricted worlds)
ChatChannel localChat = YoChatAPI.createChannel(
    "local",      // Channel name
    50,           // Radius in blocks
    false,        // Don't require strict world matching
    null          // Allow in all worlds
);

// Create a global channel (radius <= 0 means global)
ChatChannel globalChat = YoChatAPI.createChannel(
    "global",
    0,            // 0 or negative = global chat
    false,
    null
);

// Create a world-restricted channel
Set<String> allowedWorlds = Set.of("world", "world_nether");
ChatChannel worldChat = YoChatAPI.createChannel(
    "world_chat",
    0,            // Global within allowed worlds
    true,         // Strict world matching
    allowedWorlds
);

// Create a permission-gated local channel
ChatChannel localChat = YoChatAPI.createChannel(
    "staff_local",
    100,
    false,
    null
);

localChat.setPermission("yochat.stafflocal"); // Players need this permission to join
```

### Registering Channels

After creating a channel, register it so it can be used:

```java
YoChatAPI.registerChannel(localChat);
YoChatAPI.registerChannel(globalChat);
```

### Retrieving Channels

Get a specific channel by name:

```java
ChatChannel channel = YoChatAPI.getChannel("local");
if (channel != null) {
    System.out.println("Channel found: " + channel.getName());
}
```

Get all registered channels:

```java
Collection<ChatChannel> allChannels = YoChatAPI.getChannels();
for (ChatChannel ch : allChannels) {
    System.out.println("Channel: " + ch.getName() + ", Radius: " + ch.getRadius());
}
```

### Player Channel Management

Retrieve a player's current channel:

```java
ChatChannel playerChannel = YoChatAPI.getChannelByPlayer(player);
if (playerChannel != null) {
    player.sendMessage("You are in: " + playerChannel.getName());
}
```

Move a player to a different channel:

```java
ChatChannel newChannel = YoChatAPI.getChannel("global");
if (newChannel != null && newChannel.canJoin(player)) {
    YoChatAPI.joinChannel(player, newChannel);
    player.sendMessage("Joined channel: " + newChannel.getName());
} else {
    player.sendMessage("Cannot join that channel!");
}
```

### Channel Properties

After getting a channel, you can inspect and modify its properties:

```java
ChatChannel channel = YoChatAPI.getChannel("local");

// Get properties
int radius = channel.getRadius();
String permission = channel.getPermission();
boolean strictWorld = channel.isStrictWorld();
Set<String> worlds = channel.getWorlds();

// Modify properties
channel.setRadius(75);
channel.setPermission("yochat.localchat");
channel.setFormat("<green>[LOCAL]</green> <gray>%s:</gray> %s"); // Custom format

// Manage worlds
channel.addWorld("world_the_end");
channel.removeWorld("world_nether");
channel.hasWorld("world"); // Check if world is in the channel
```

### Sending Messages to Channels

Send a formatted message to a specific channel:

```java
import net.kyori.adventure.text.Component;

ChatChannel channel = YoChatAPI.getChannel("local");
Component message = Component.text("Hello from the local chat!");

YoChatAPI.sendToChannel(channel, player, message);
```

### Managing Channel Members

Get all players in a channel:

```java
ChatChannel channel = YoChatAPI.getChannel("local");
Set<Player> members = channel.getMembers();
System.out.println("Members in " + channel.getName() + ": " + members.size());
```

Check if a player is in a channel:

```java
if (channel.isMember(player)) {
    System.out.println(player.getName() + " is in this channel");
}
```

Manually manage members:

```java
channel.addMember(player);
channel.removeMember(player);
```

### Deleting Channels

Remove a channel by name:

```java
YoChatAPI.deleteChannel("local");
```

---

## Message Formatting & Parsing

YoChat handles message parsing with MiniMessage support, legacy `&` color codes, and customizable formatting.

### Parsing Messages

Parse a player-provided message with their permissions:

```java
import net.kyori.adventure.text.Component;

String input = "<red>Hello</red> <blue>World</blue>";
Component parsed = YoChatAPI.parseMessage(player, input);
player.sendMessage(parsed);
```

Parse an admin message with full formatting support:

```java
String adminInput = "<gradient:red:blue>Gradient Text</gradient>";
Component adminParsed = YoChatAPI.parseAdminMessage(adminInput);
Bukkit.broadcast(adminParsed);
```

### Formatting Messages

Format a global chat message:

```java
Component rawMessage = Component.text("Hello everyone!");
Component formatted = YoChatAPI.formatMessage(player, rawMessage);
YoChatAPI.sendGlobalMessage(formatted, player);
```

Format a channel-specific message:

```java
ChatChannel channel = YoChatAPI.getChannel("local");
Component formatted = YoChatAPI.formatChannelMessage(channel, player, rawMessage);
YoChatAPI.sendToChannel(channel, player, formatted);
```

### MiniMessage Support

YoChat uses Adventure's MiniMessage format. Common tags include:

```
<color>Text</color>                    // Named colors: red, blue, green, etc.

<#RRGGBB>Text</#RRGGBB>               // Hex colors

<bold>Bold</bold>

<italic>Italic</italic>

<underlined>Underlined</underlined>

<strikethrough>Strikethrough</strikethrough>

<obfuscated>Obfuscated</obfuscated>

<gradient:color1:color2>Gradient</gradient>

<rainbow>Rainbow text</rainbow>

<hover:show_text:'<red>Hover text</red>'>Hover me</hover>

<click:open_url:'https://example.com'>Click me</click>
```

Legacy `&` color codes also work:

```
&c = Red

&a = Green

&b = Blue

&l = Bold

&n = Underline

&m = Strikethrough
```

---

## Mute Management

YoChat provides a complete system for muting players with temporary and permanent options.

### Adding Mutes

Create a muted player entry:

```java
import me.tyyni.yoChat.yoChatPlugin.objects.MutedPlayer;
import java.util.UUID;

// Get UUID (online or offline player)
UUID playerUUID = player.getUniqueId();

UUID playerUUID = player.getUniqueId();
long duration = -1; // Forever
long whenStarted = System.currentTimeMillis();
String reason = "Inappropriate language";
String punisher = "Admin";

// Create a muted player entry
MutedPlayer muted = new MutedPlayer(playerUUID, duration, whenStarted, reason, punisher);

// Add to mute list
YoChatAPI.addMutedPlayer(muted);
```

### Temporary Mutes

Create a temporary mute that expires after a set duration:

```java
long muteEndTime = System.currentTimeMillis() + (60 * 60 * 1000); // 1 hour from now

MutedPlayer tempMute = new MutedPlayer(playerUUID, muteEndTime, whenStarted, reason, punisher);

YoChatAPI.addMutedPlayer(tempMute);
```

### Checking Mute Status

Check if a player is muted:

```java
if (YoChatAPI.isMuted(player)) {
    player.sendMessage("You are muted!");
}

// Check by UUID
if (YoChatAPI.isMuted(player.getUniqueId())) {
    System.out.println("Player is muted");
}
```

### Retrieving Muted Players

Get a specific muted player:

```java
MutedPlayer muted = YoChatAPI.getMutedPlayer(player.getUniqueId());
if (muted != null) {
    System.out.println("Mute reason: " + muted.getReason());
}
```

Get all muted players:

```java
Collection<MutedPlayer> allMuted = YoChatAPI.getMutedPlayers();
for (MutedPlayer m : allMuted) {
    System.out.println("Muted: " + m.getUuid());
}
```

Get muted player names:

```java
List<String> mutedNames = YoChatAPI.getMutedPlayerNames();
System.out.println("Muted players: " + mutedNames);
```

### Removing Mutes

Remove a mute by object:

```java
MutedPlayer muted = YoChatAPI.getMutedPlayer(player.getUniqueId());
if (muted != null) {
    YoChatAPI.removeMutedPlayer(muted);
    player.sendMessage("You have been unmuted!");
}
```

Remove a mute by UUID:

```java
YoChatAPI.removeMutedPlayer(player.getUniqueId());
```

---

## Prefix & Suffix Management

Customize player display names in chat with prefixes and suffixes.

### Setting Prefixes

Set a custom prefix for a player:

```java
import org.bukkit.OfflinePlayer;

// For online player
YoChatAPI.setPrefix(player, "<red>[VIP]</red>");

// For offline player
OfflinePlayer offlinePlayer = Bukkit.getOfflinePlayer("PlayerName");
YoChatAPI.setPrefix(offlinePlayer, "<blue>[Mod]</blue>");

// Clear prefix (set to null or empty string)
YoChatAPI.setPrefix(player, null);
YoChatAPI.setPrefix(player, "");
```

### Getting Prefixes

Retrieve a player's current prefix:

```java
String prefix = YoChatAPI.getPrefix(player);
if (!prefix.isEmpty()) {
    System.out.println("Player prefix: " + prefix);
}
```

### Setting Suffixes

Set a custom suffix for a player:

```java
YoChatAPI.setSuffix(player, "<gray>[Admin]</gray>");

// Clear suffix
YoChatAPI.setSuffix(player, null);
```

### Getting Suffixes

Retrieve a player's current suffix:

```java
String suffix = YoChatAPI.getSuffix(player);
if (!suffix.isEmpty()) {
    System.out.println("Player suffix: " + suffix);
}
```

---

## Chat Pipeline

The chat pipeline is YoChat's message processing system. You can hook into various stages to modify, filter, or intercept messages.

### Pipeline Stages

The pipeline consists of 7 stages executed in order:

1. **PRE** - Validation and early cancellation (mute checks, etc.)
2. **PROCESS** - Raw message mutation, filtering and transformations
3. **PLACEHOLDER** - Placeholder resolution (PlaceholderAPI, etc.)
4. **CHANNEL** - Channel selection and routing decisions
5. **VIEWERS** - Viewer selection and recipient filtering
6. **FORMAT** - Final message formatting and component creation
7. **POST** - Post-processing effects (mentions, sounds, etc.)

### Creating a Pipeline Step

Implement the `ChatPipelineStep` interface:

```java
import me.tyyni.yoChat.yoChatAPI.chatPipeline.ChatPipelineStep;
import me.tyyni.yoChat.yoChatAPI.chatPipeline.ChatContext;

public class MyCustomStep implements ChatPipelineStep {
    
    @Override
    public int getPriority() {
        // Higher priority = executes earlier. Default is 0
        return 0;
    }
    
    @Override
    public void process(ChatContext context) {
        // Don't process if already cancelled
        if (context.isCancelled()) {
            return;
        }
        
        // Get message data
        String message = context.getProcessedMessage();
        Player sender = context.getSender();
        
        // Modify the message
        if (message.contains("{my_custom_placeholder}")) {
            context.setProcessedMessage(message.replace("{my_custom_placeholder}", "replacement_value"));
        }
        
        // Or cancel the message entirely
        if (shouldBlock(sender, message)) {
            context.setCancelled(true);
        }
    }
    
    private boolean shouldBlock(Player sender, String message) {
        // Your logic here
        return false;
    }
}
```

### Registering Pipeline Steps

Register a step to a specific stage:

```java
ChatPipelineStep step = new MyCustomStep();

// Register with default priority
YoChatAPI.registerStep(Stage.PROCESS, step);

// Register with explicit priority
YoChatAPI.registerStep(Stage.POST, step, 10);
```

### Unregistering Steps

Remove a step from all stages:

```java
YoChatAPI.unregisterStep(step);
```

Remove a step from a specific stage:

```java
YoChatAPI.unregisterStep(step, Stage.POST);
```

### Managing All Pipeline Steps

Clear all steps from a specific stage:

```java
YoChatAPI.clearPipelineSteps(Stage.PROCESS);
```

Clear all steps from every stage:

```java
YoChatAPI.clearAllPipelineSteps();
```

Get all registered steps for a stage:

```java
List<ChatPipelineManager.RegisteredPipelineStep> steps = YoChatAPI.getRegisteredPipelineSteps(Stage.POST);
for (var step : steps) {
    System.out.println("Priority: " + step.priority());
}
```

Get all registered steps across all stages:

```java
Collection<ChatPipelineManager.RegisteredPipelineStep> allSteps = YoChatAPI.getAllRegisteredPipelineSteps();
System.out.println("Total pipeline steps: " + allSteps.size());
```

### Executing the Pipeline

Execute a single stage manually:

```java
import me.tyyni.yoChat.yoChatAPI.chatPipeline.ChatContext;
import me.tyyni.yoChat.yoChatAPI.chatPipeline.Stage;
import net.kyori.adventure.text.Component;

ChatContext context = new ChatContext();
context.setSender(player);
context.setRawMessage("Hello world");
context.setProcessedMessage("Hello world");
context.setComponent(Component.text("Hello world"));

// Execute just the FORMAT stage
YoChatAPI.executePipeline(Stage.FORMAT, context);
```

Execute the full pipeline:

```java
YoChatAPI.executePipeline(context);
```

---

## Events

YoChat fires several events that you can listen to with Bukkit's event system.

### YoChatMessageEvent

Fired after the pipeline produces a message but before final send handling. This is asynchronous and may be cancelled.

```java
import org.bukkit.event.EventHandler;
import org.bukkit.event.Listener;
import me.tyyni.yoChat.yoChatAPI.events.YoChatMessageEvent;
import net.kyori.adventure.text.Component;

public class MyListener implements Listener {
    
    @EventHandler
    public void onYoChatMessage(YoChatMessageEvent event) {
        Player sender = event.getSender();
        Component message = event.getMessage();
        ChatChannel channel = event.getChannel();
        
        // Inspect or modify the message
        System.out.println(sender.getName() + " sent: " + message);
        
        // Modify the message
        Component newMessage = Component.text("Modified: ").append(message);
        event.setMessage(newMessage);
        
        // Cancel the message entirely
        // event.setCancelled(true);
    }
}
```

### YoChatSendEvent

Fired right before YoChat sends the message for final delivery. This is asynchronous and may be cancelled.

```java
@EventHandler
public void onYoChatSend(YoChatSendEvent event) {
    Player sender = event.getSender();
    Component message = event.getMessage();
    
    // Last chance to modify before sending
    System.out.println("About to send message from " + sender.getName());
    
    // Cancel to prevent delivery
    if (shouldBlock(sender)) {
        event.setCancelled(true);
    }
}
```

### YoChatChannelJoinEvent

Fired before a player joins a channel. Can be cancelled to prevent the join.

```java
@EventHandler
public void onChannelJoin(YoChatChannelJoinEvent event) {
    Player player = event.getPlayer();
    ChatChannel channel = event.getChannel();
    
    // Check and allow/deny join
    if (!player.hasPermission("yochat.channels." + channel.getName())) {
        event.setCancelled(true);
        player.sendMessage("You don't have permission for that channel!");
    }
}
```

### YoChatChannelLeaveEvent

Fired when a player leaves a channel.

```java
import me.tyyni.yoChat.yoChatAPI.events.YoChatChannelLeaveEvent;

@EventHandler
public void onChannelLeave(YoChatChannelLeaveEvent event) {
    Player player = event.getPlayer();
    ChatChannel channel = event.getChannel();
    
    System.out.println(player.getName() + " left " + channel.getName());
}
```

### Registering Event Listeners

In your plugin's `onEnable()`:

```java
@Override
public void onEnable() {
    getServer().getPluginManager().registerEvents(new MyListener(), this);
}
```

---

## Code Examples

### Example 1: Creating a VIP Channel with Permissions

```java
import me.tyyni.yoChat.yoChatAPI.YoChatAPI;
import me.tyyni.yoChat.yoChatPlugin.objects.ChatChannel;
import org.bukkit.entity.Player;

public class VIPChannelManager {
    
    public void setupVIPChannel() {
        // Create VIP channel (100 block radius, all worlds)
        ChatChannel vipChat = YoChatAPI.createChannel("vip", 100, false, null);
        
        // Set permission requirement
        vipChat.setPermission("vip.chat");
        
        // Set custom format
        vipChat.setFormat("<gradient:gold:yellow>[VIP]</gradient> <gray>%s:</gray> %s");
        
        // Register the channel
        YoChatAPI.registerChannel(vipChat);
    }
    
    public void joinVIPChat(Player player) {
        ChatChannel vipChat = YoChatAPI.getChannel("vip");
        
        if (vipChat == null) {
            player.sendMessage("VIP chat not available!");
            return;
        }
        
        if (!vipChat.canJoin(player)) {
            player.sendMessage("You don't have permission to join VIP chat!");
            return;
        }
        
        YoChatAPI.joinChannel(player, vipChat);
        player.sendMessage("Welcome to VIP chat!");
    }
}
```

### Example 2: Creating a Custom Placeholder Pipeline Step

```java
import me.tyyni.yoChat.yoChatAPI.chatPipeline.ChatPipelineStep;
import me.tyyni.yoChat.yoChatAPI.chatPipeline.ChatContext;
import me.tyyni.yoChat.yoChatAPI.YoChatAPI;
import me.tyyni.yoChat.yoChatAPI.chatPipeline.Stage;
import java.util.Set;

public class WordFilterStep implements ChatPipelineStep {
    
    private final Map<String, String> replacements = Map.of(
            "{placeholder1}", "replacement1",
            "{placeholder2}", "replacement2",
            "{placeholder3}", "replacement3"
    );
    
    @Override
    public int getPriority() {
        return 1;
    }

    @Override
    public void process(ChatContext context) {
        if (context.isCancelled()) return;

        String processed = context.getProcessedMessage();

        for (Map.Entry<String, String> entry : replacements.entrySet()) {
            if (processed.contains(entry.getKey())) {
                processed = processed.replace(entry.getKey(), entry.getValue());
            }
        }

        context.setProcessedMessage(processed);
    }
    
    public static void register() {
        YoChatAPI.registerStep(Stage.PLACEHOLDER, new WordFilterStep());
    }
}
```

### Example 3: Muting a Player with Reason

```java
package me.tyyni.yoChatHookExampleProject;

import me.tyyni.yoChat.yoChatAPI.YoChatAPI;
import me.tyyni.yoChat.yoChatPlugin.objects.MutedPlayer;
import org.bukkit.entity.Player;

import java.util.UUID;

public class MuteCommand {
    public void mutePlayerTemporarily(Player target, long durationMillis, String reason) {
        UUID uuid = target.getUniqueId();

        MutedPlayer mute = new MutedPlayer(uuid,
                durationMillis,
                System.currentTimeMillis(),
                reason,
                "Console"
        );

        YoChatAPI.addMutedPlayer(mute);
        target.sendMessage("You have been muted for: " + reason + " for " + (durationMillis / 1000) + " seconds.");
    }

    public void permanentlyMute(Player target, String reason) {
        UUID uuid = target.getUniqueId();
        MutedPlayer mute = new MutedPlayer(uuid,
                -1, // Use -1 or any negative value to indicate a permanent mute
                System.currentTimeMillis(),
                reason,
                "Console"
        );

        YoChatAPI.addMutedPlayer(mute);
        target.sendMessage("You have been permanently muted for: " + reason);
    }
}

```

### Example 4: Setting Custom Prefix Based on Permission

```java
import me.tyyni.yoChat.yoChatAPI.YoChatAPI;
import org.bukkit.entity.Player;

public class PrefixManager {
    
    public void updatePlayerPrefix(Player player) {
        if (player.hasPermission("rank.admin")) {
            YoChatAPI.setPrefix(player, "<red>[ADMIN]</red>");
        } else if (player.hasPermission("rank.mod")) {
            YoChatAPI.setPrefix(player, "<yellow>[MOD]</yellow>");
        } else if (player.hasPermission("rank.vip")) {
            YoChatAPI.setPrefix(player, "<gold>[VIP]</gold>");
        } else {
            YoChatAPI.setPrefix(player, ""); // Clear prefix for regular players
        }
    }
}
```

### Example 5: Listening to Chat Events for Logging

```java
import org.bukkit.event.EventHandler;
import org.bukkit.event.Listener;
import me.tyyni.yoChat.yoChatAPI.events.YoChatMessageEvent;
import me.tyyni.yoChat.yoChatAPI.events.YoChatChannelJoinEvent;
import me.tyyni.yoChat.yoChatAPI.events.YoChatChannelLeaveEvent;
import java.io.FileWriter;
import java.io.IOException;
import java.time.LocalDateTime;

public class ChatLogger implements Listener {
    
    private final String logFile = "plugins/YourPlugin/chat.log";
    
    @EventHandler
    public void onMessage(YoChatMessageEvent event) {
        String channelName = event.getChannel() != null ? 
            event.getChannel().getName() : "GLOBAL";
        String log = String.format("[%s] %s in %s: %s",
            LocalDateTime.now(),
            event.getSender().getName(),
            channelName,
            event.getMessage().toString()
        );
        writeLog(log);
    }
    
    @EventHandler
    public void onChannelJoin(YoChatChannelJoinEvent event) {
        String log = String.format("[%s] %s joined channel %s",
            LocalDateTime.now(),
            event.getPlayer().getName(),
            event.getChannel().getName()
        );
        writeLog(log);
    }
    
    @EventHandler
    public void onChannelLeave(YoChatChannelLeaveEvent event) {
        String log = String.format("[%s] %s left channel %s",
            LocalDateTime.now(),
            event.getPlayer().getName(),
            event.getChannel().getName()
        );
        writeLog(log);
    }
    
    private void writeLog(String message) {
        try (FileWriter fw = new FileWriter(logFile, true)) {
            fw.write(message + "\n");
        } catch (IOException e) {
            logger.severe("Failed to write to chat log: " + e.getMessage());
        }
    }
}
```

---

## Tips & Best Practices

- **Always check if YoChat is enabled** before using the API
- **Use soft-depend** in your plugin.yml, not hard-depend
- **Handle null returns** when looking up channels or muted players
- **Prioritize your pipeline steps** carefully to avoid conflicts with other plugins
- **Use event handlers** for reactive logic rather than polling
- **Cache channels** if you access them frequently to avoid repeated lookups
- **Be mindful of async events** - YoChatMessageEvent and YoChatSendEvent are asynchronous
- **Test with PlaceholderAPI** if you're using placeholders in your formats

---

## Need Help?

Refer to the YoChat documentation or source code for additional details. The API is fully Javadoc-annotated for IDE support.
