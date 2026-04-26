# SRS GUI

[中文](README.zh-CN.md)

A Bukkit GUI framework for building inventory-based user interfaces in Minecraft plugins. Part of [The SRS Project](https://github.com/TheSRSProject).

## Features

- Abstract base classes for plugin GUIs with built-in lifecycle management
- Paged GUI support with automatic page navigation
- Player selector GUI with select/deselect all, max selection limit, and submit/cancel flow
- Button system with click callbacks and slot blocking
- Built-in i18n support via per-player server-side translation
- Fluent `ItemBuilder` for constructing `ItemStack`s
- Automatic event dispatching and cleanup on plugin disable
- Paper and Spigot compatibility

## Requirements

- Java 17+
- Paper API 1.20.1+ (or compatible Spigot fork)

## Installation

Add the JitPack repository and dependency to your `build.gradle`:

```groovy
repositories {
    maven { url 'https://jitpack.io/' }
}

dependencies {
    implementation 'com.github.TheSRSProject:gui:TAG'
}
```

Replace `TAG` with a commit hash or release tag.

## Usage

### Basic GUI

Extend `AbstractPluginGUI` and implement `drawImmediatelyImpl()`:

```java
public class MyGUI extends AbstractPluginGUI {
    public MyGUI(Plugin plugin, UUID viewer) {
        super(plugin, Component.text("My GUI"), viewer);
    }

    @Override
    protected void drawImmediatelyImpl() {
        drawFrame();
        GUIButtonHelper helper = getButtonHelper();
        ItemStack button = new ItemBuilder(Material.DIAMOND)
                .setDisplayName("Click me")
                .build();
        helper.setButton(22, button, (clicker, clickType) -> {
            clicker.sendMessage("Clicked!");
            return GUIClickResult.CANCEL_CLICK;
        });
    }
}
```

Then show it to a player:

```java
new MyGUI(plugin, player.getUniqueId()).show();
```

### Paged GUI

Extend `AbstractPagedGUI` for content that spans multiple pages:

```java
public class MyPagedGUI extends AbstractPagedGUI {
    public MyPagedGUI(Plugin plugin, UUID viewer) {
        super(plugin, Component.text("Paged GUI"), viewer);
    }

    @Override
    public OptionalInt getMaxPage() {
        return OptionalInt.of(5);
    }

    @Override
    protected void drawImmediatelyImpl(int page) {
        drawFrame();
        drawButtons(); // draws page navigation buttons
        // draw page-specific content here
    }
}
```

### Player Selector GUI

Extend `AbstractPlayersSelectorGUI` for selecting online players:

```java
public class MyPlayerSelector extends AbstractPlayersSelectorGUI {
    public MyPlayerSelector(Plugin plugin, UUID viewer) {
        super(plugin, Component.text("Select Players"), viewer);
    }

    @Override
    protected OptionalInt getMaxSelectablePlayers() {
        return OptionalInt.empty(); // no limit
    }

    @Override
    protected boolean onSubmit(Player submitter, Set<UUID> selectedPlayers) {
        // handle selection
        return true; // return true to close the GUI
    }

    @Override
    protected void afterCancel(Player canceller) {
        // handle cancellation
    }
}
```

## License

[MIT](LICENSE)
