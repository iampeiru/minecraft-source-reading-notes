# 自net.minecraft向下
我们打开名为`Gradle: net.minecraft:minecraft-common-9a7fd27717:26.1`的外部库，这就是minecraft的源代码了。

在这个fabric项目中，minecraft源码以外部库的形式存在。

打开它可以看到：
```
minecraft-common-9a7fd27717-26.1.jar
├─ assets/
├─ math/
├─ data/
├─ META-INF/
├─ minecraft/
├─ flightrecorder-config.jfc
└─ version.json
```
我们逐个来解释吧owo

## MC源码目录结构
刚刚所见的这个树状的结构，是 JAR 文件内部的虚拟目录结构，在 IDEA 中，当你展开一个 JAR 时，它会把这个压缩包内的目录树像文件夹一样展示出来，方便你浏览。

各个文件夹的作用如下：
>### minecraft
>这之中存放着minecraft所有的java类文件，包含字节码和源代码，可以称得上是MC**最重要的部分**
>
>### assets （资产）
>这里存放着游戏资源文件（默认的纹理、语言文件、模型定义等）。
> 
>虽然正式运行时资源会从独立资源包加载，但这个 JAR 里也会包含一份默认资源。
> 
>### data （数据）
>这是游戏内默认的数据文件，诸如战利品表，配方，进度的JSON文件会储存在这里。
>
> ### META-INF
> 这是java JAR的标准目录。，里面通常包含 MANIFEST.MF（清单文件，记录版本、入口等），有时还有签名信息。
> 
> ### math （数学）
> 相关的一些数学工具类或者快速数学表之类
> 
> ### 单独的文件们
> `flightrecorder-config.jfc`: Java Flight Recorder 的配置文件，用于性能诊断。
> 
> `version.json`: 描述这个 JAR 对应游戏版本的信息（如版本号、组件名称等）。

接下来，我们打开`net.minecraft`开看看这之中都有什么
```
minecraft
├─advancements      （成就）
├─commands          （命令）
├─core              （核心）
├─data              （数据）
├─gametest          （游戏测试）
├─gizmos            （小部件）
├─locale            （本地化语言资源）
├─nbt               （NBT数据格式）
├─network           （网络）
├─recipebook        （配方书）
├─references        （引用）
├─resources         （资源加载）
├─server            （服务端逻辑）
├─sounds            （声音）
├─stats             （统计）
├─tags              （标签）
├─util              （通用工具）
├─world             （世界核心）

tips：再往下就是顶层类了
这些顶层类大多是全局工具或基础设施，我们暂时不深入，知道它们存在即可。

├─CharPredicate 
├─ChatFormatting                    （聊天格式代码）
├─CrashReport                       （崩溃报告生成）
├─CrashReportCategory               （崩溃报告分类）
├─CrashReportDetail
├─DefaultUncaughtExceptionHandler
├─DefaultUncaughtExceptionHandlerWithName
├─DetectedVersion
├─IdentifierException
├─Optionull
├─package-info
├─ReportedException
├─ReportType
├─SharedConstants                   （全局常量）
├─SuppressForbidden
├─SystemReport                      （系统信息报告）
├─TracingExecutor
└─WorldVersion                      （世界版本信息）
```

了解了这些，我们就可以准备开始探索MC类的重要的继承关系了~
不过在此之前，可以先说一下：


## 何为继承？
继承简单的理解，就是儿子（子类）继承父亲（父类）的东西。

举个例子，所有生物都有 **血量、位置、移动** 这些共同的特点，如果说我每次写一个生物，比如（鸡、僵尸、猪），我都需要重新写一遍血量、位置、移动的代码，未免太麻烦了。
所以 Java 允许你写一个“生物”类（比如 `LivingEntity`），里面写好血量、位置、移动。
然后你写“玩家”类时，只要写 :
```java
class Player extends LivingEntity
```
玩家就自动拥有了血量、位置、移动，不需要再重复写。

下面就是minecraft中这样的一个例子

- `Entity` 是最老的祖先（所有实体都有位置、旋转等）。

- `LivingEntity` 继承 `Entity`，所以它有 `Entity` 的一切，还额外加了 `health`、`hurt` 等。

- `Player` 继承 `LivingEntity`，所以它有前两者的所有东西，还加了背包、饥饿值等。
