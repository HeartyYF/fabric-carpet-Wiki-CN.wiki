# Carpet 配置

## 默认禁用一切
默认地，Carpet 端和原版行为完全一致。你存储的游戏数据也绝不会被魔改得无法被原版辨别。这使得地毯成为了对于那些只想要某个特性（比如启用单玩家睡眠）的玩家来说的绝妙解决方案。最棒的是，如果你不再需要某个特性了，可以在任何时候回到原版客户端。

## 在游戏中探索 Carpet 的特性
需要 op 权限才能接触到所有 /carpet 指令。有了权限之后，输入 /carpet 开始使用。你可以在聊天历史中点击那些有颜色的文本以探索不同的分类，特性，设置，等等。在默认情况下，修改地毯的设置不会保存，下次重启或关闭服务端时就会丢失。

## TPS，生物容量和默认游戏监视器
Carpet 最受欢迎的特性之一就是在玩家界面（Tab）查看 TPS（Ticks per Second，平均每秒刻数），MSPT（Milliseconds per Tick，平均每刻毫秒）和生物容量。下面这张图解释了不同生物容量的显示：

![mobcaps](https://i.imgur.com/n6VZUic.jpg)

有两个不同的指令启用这些特性：

	/log tps
	/log mobcaps

如果想要永久化这些显示，你需要使用 defaultLoggers 指令：

	/carpet defaultLoggers tps
	/carpet defaultLoggers mobcaps
	/carpet defaultLoggers mobcaps,tps

你也可以通过直接修改配置文件来永久启用这些显示。

## 永久设置某个值
如果你想永久修改某个设置，只需要在修改设置的时候点击第二个“永久更改”链接，之后按 Enter 确认。也可以直接编辑位于你 Minecraft 世界目录中的 carpet.conf 文件

也可以通过 /carpet setDefault rule value 命令修改。

![永久修改](https://i.imgur.com/z7QnIjb.jpg)

## 通过锁定配置文件限制地毯功能
在配置文件的顶部“锁定”世界，可以阻止别人修改地毯的配置值以及使用它的功能。你可以只启用你希望玩家能够使用的功能。



## Carpet 配置文件 (carpet.conf)
所有永久修改都储存在位于你世界目录下的 carpet.conf 文件中。

### 示例 carpet.conf
	defaultLoggers mobcaps,tps
	fastRedstoneDust true
	onePlayerSleeping true
	combineXPOrbs true
	leadFix true
	antiCheatDisabled true
	persistentParrots true
	xpNoCooldown true
	ctrlQCraftingFix true
	hopperCounters true
	lagFreeSpawning true
