### 这个文件记录了所有的任务信息
这个配置文件中包含若干`[Section]`

`[Section]`必须是您的任务地图名, 如
> [SOV01NMD.MAP]

每个`[Section]`必须包含一个`Side`一个`Name`和一个`Summary`,即
> [SOV01NMD.MAP]
>
> Side=1
>
> Name=`Key`
>
> Summary=`Key`

`Side`决定这个任务的派系(如萌军) 为uint 在官方原版下 0指萌军 1指酥联

`Name`决定显示在任务列表中的任务名称,读取(未定名)的ini文件中名为MISSION的section中的键的值

`Summary`的内容将会显示在简报框中,读取(未定名)的ini文件中名为MISSION的section中的键的值

以下文本将会在`Summary`中替换
* `\[n]`将会被替换成换行符
* `\[t]`将会被替换成制表符
* `\[v]`将会被替换成纵向制表符

以下为可选项且均为bool型
* `Firestorm` 实际作用不明, 欢迎补充
* `SidebarHack` 实际作用不明, 欢迎补充
* `BuildOffAlly` 实际作用不明, 欢迎补充
* `MultiEngineer` 实际作用不明, 欢迎补充
* `MCVRedeploy` 实际作用不明, 欢迎补充
* `FogOfWar` 使用战争迷雾代替黑幕
* `BridgeDestroy` 桥梁不可破坏 实际作用不明, 欢迎补充
* `SkipScoreScreen` 跳过评分屏 实际作用不明, 欢迎补充
* `AttackNeutralUnits` 攻击中立单位 实际作用不明, 欢迎补充

