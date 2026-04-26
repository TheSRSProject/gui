# SRS GUI

[English](README.md)

一个基于 Bukkit 的 GUI 框架，用于在 Minecraft 插件中构建基于物品栏的用户界面。隶属于 [The SRS Project](https://github.com/TheSRSProject)。

## 特性

- 提供插件 GUI 抽象基类，内置生命周期管理
- 分页 GUI 支持，自动处理翻页导航
- 玩家选择器 GUI，支持全选/取消全选、最大选择数量限制、提交/取消流程
- 按钮系统，支持点击回调和槽位锁定
- 内置 i18n 支持，基于玩家语言的服务端翻译
- 流式 `ItemBuilder`，便捷构建 `ItemStack`
- 自动事件分发，插件禁用时自动清理
- 兼容 Paper 和 Spigot

## 环境要求

- Java 17+
- Paper API 1.20.1+（或兼容的 Spigot 分支）

## 安装

在 `build.gradle` 中添加 JitPack 仓库和依赖：

```groovy
repositories {
    maven { url 'https://jitpack.io/' }
}

dependencies {
    implementation 'com.github.TheSRSProject:gui:TAG'
}
```

将 `TAG` 替换为 commit hash 或 release tag。

## 使用方法

### 基础 GUI

继承 `AbstractPluginGUI` 并实现 `drawImmediatelyImpl()`：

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

然后向玩家展示：

```java
new MyGUI(plugin, player.getUniqueId()).show();
```

### 分页 GUI

继承 `AbstractPagedGUI` 以支持跨页内容：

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
        drawButtons(); // 绘制翻页按钮
        // 在此绘制当前页内容
    }
}
```

### 玩家选择器 GUI

继承 `AbstractPlayersSelectorGUI` 以选择在线玩家：

```java
public class MyPlayerSelector extends AbstractPlayersSelectorGUI {
    public MyPlayerSelector(Plugin plugin, UUID viewer) {
        super(plugin, Component.text("Select Players"), viewer);
    }

    @Override
    protected OptionalInt getMaxSelectablePlayers() {
        return OptionalInt.empty(); // 无限制
    }

    @Override
    protected boolean onSubmit(Player submitter, Set<UUID> selectedPlayers) {
        // 处理选择结果
        return true; // 返回 true 关闭 GUI
    }

    @Override
    protected void afterCancel(Player canceller) {
        // 处理取消操作
    }
}
```

## 许可证

[MIT](LICENSE)
