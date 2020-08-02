解释地毯中的命令。在这里列出了所有命令和它们的功能。

# 命令

## 地毯总设置命令（需要默认的 OP 权限）

### 用法：/carpet

在聊天中显示目前的地毯版本、列出分类

### 用法：/carpet list defaults

列出 carpet.conf 中储存的该世界默认配置

### 用法：/carpet list

列出所有地毯规则

### 用法：carpet list [tag]

列出所有有指定 tag 的地毯规则

### 用法：/carpet removeDefault [rule]

删除指定的该世界地毯规则，并恢复为全局默认值

### 用法：/carpet setDefault [rule]

将指定地毯规则的默认配置设置为给定值

### 用法：/carpet [rule] [value]

将指定的地毯规则设置为给定值。会在重启或关闭后恢复为 carpet.conf 中的默认配置


## 灵魂出窍模式

### 用法：/c

将玩家设置为灵魂出窍模式（有夜视和潮涌能量的旁观模式），c is for "camera"

### 用法：/s

将玩家设置回生存模式（会去掉夜视和潮涌能量），s is for "survival"

## 距离测量

### 用法：/distance from [coordinate] to [coordinate]?

返回两指定坐标之间的球面距离、柱面距离和曼哈顿距离。如果 `to` 未指定，则使用当前执行者的位置

### 用法：/distance from [coordinate]?

存储玩家的初始位置。如果不指定坐标，则使用当前执行者的位置。

### 用法：/distance to [coordinate]?

假定已经用 `to` 命令存储了初始位置，输出至目标位置的距离。如果不指定坐标，则使用当前执行者的位置。

## 绘图

### 用法：/draw sphere [center] [radius] [block]

用指定的方块以指定的圆心绘制指定半径的球体

### 用法：/draw sphere [center] [radius] [block] replace [block/tag]

用指定的方块以指定的圆心绘制指定半径的球体，但只替换掉具有指定 tag 的方块

## 信息

### 用法：/info block [coordinate]

获取指定坐标的方块信息

### 用法：/info entity [selector]

获取指定选择器的实体信息

### 用法：/info block [coordinate] grep

获取指定坐标的方块特定信息，由表达式指定

### 用法：/info entity [selector] grep

获取指定选择器的实体特定信息，由表达式指定

## 日志

### 用法：/log

在聊天中列出所有日志选项

### 用法：/log clear

取消订阅所有日志

### 用法：/log counter [color]

订阅指定颜色的计数器日志，显示在玩家列表中（默认为 Tab）

### 用法：/log counter clear

取消订阅计数器日志

### 用法：/log fallingBlocks [brief/full]

wiki 不全，请帮助扩充。

### 用法：/log fallingBlocks clear

取消订阅 fallingBlocks 日志

### 用法：/log mobcaps [dimension/dynamic]

订阅指定维度的生物容量日志，若选择 dynamic 则是无论何时所处的维度。显示在玩家列表中（默认为 Tab）

### 用法：/log mobcaps clear

取消订阅生物容量日志

### 用法：/log packets

订阅网络数据包日志，在玩家列表（默认为 Tab）中显示收发包情况

### 用法：/log packets clear

取消订阅网络数据包

### 用法：/log pathfinding [2/5/10]

wiki 不全，请帮助扩充。

### 用法：/log pathfinding clear

取消订阅寻路日志

### 用法：/log projectiles [brief/full]

wiki 不全，请帮助扩充。

### 用法：/log projectiles clear

取消订阅投射物日志

### 用法：/log tnt [brief/full]

TNT 爆炸时告诉你何时何地何人、原因方式结果

### 用法：/log tnt clear

取消订阅 TNT 日志

### 用法：/log tps

订阅 TPS 日志，在玩家列表中（默认为 Tab）显示 TPS 和 MSPT 信息。你问这俩是啥？回去看主页。

## 周边信息 不，我们不卖周边

### 用法：/perimeterinfo coordinate

返回以指定坐标为中心、128 格为半径的潜在生成空间

### 用法：/perimeterinfo coordinate [mob]

返回以指定坐标为中心、128 格为半径的、指定生物的潜在生成空间

## Ping

### 用法：/ping

返回玩家到服务器的延迟

## 假人（这部分是译者加的）

### 用法：/player [name] spawn

生成一个指定名字的假人

### 用法：/player [name] kill

消灭指定名字的假人