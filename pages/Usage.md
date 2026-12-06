### 目录
* [核心概念](#key-concepts)
* [快速上手](#getting-started)
  * [给自己授予 LuckPerms 的完整权限](#granting-full-access-to-luckperms)
  * [创建第一个权限组](#creating-the-first-group)
  * [把用户加入权限组](#adding-a-user-to-a-group)
  * [让一个权限组继承另一个权限组](#making-a-group-inherit-another-group)
  * [移除父权限组](#removing-parent-groups)
  * [查找权限](#finding-permissions)
  * [网页版编辑器](#web-editor)

如果你已经了解 LuckPerms 是什么、能做什么，可以直接跳到 [命令用法与权限](Command-Usage) 部分，那里更像是一份速查手册。

否则就接着往下读吧！先来梳理几个核心概念……

# <span id="key-concepts">核心概念</span>

### 权限
在你的服务器上，存在着各种各样的**功能、命令和特性**。其中一部分是服务端自带的，另一部分由"插件"或"模组"提供。这些操作中的大多数**都关联着一个权限**，这样你就能控制谁能使用某个功能或命令。

**一个权限就是一个字符串**（一串字母/数字），并用英文句点分隔成若干段。例如 `minecraft.command.ban` 就是 Minecraft 的 /ban 命令对应的权限。

用来表示某个权限的字符串，有时也被称为"权限节点"，或者简称"节点"。

权限节点可以有**三种取值**：`true`、`false` 和 `undefined`。

- `true` 表示玩家**拥有该权限**，与之对应的条件会被赋予该玩家。
- `false` 表示玩家**不拥有该权限**，与之对应的条件会被**拒绝**给该玩家。
- `undefined` 表示该权限在 LuckPerms 中**没有被显式设置**。这**通常**意味着它等同于 `false`。极少数情况下，插件会让 `undefined` 的权限默认为 `true`，这时你就需要**显式地把它设为 `false`**。

### 权限组
与其给每个用户单独分配权限，我们可以使用**权限组的集合**，然后**把整个组分配给用户**。

举个例子：在我的 "admin" 组里，我可以加入使用 /ban 和 /unban 命令的权限，然后把用户分配到 admin 组。这样一来，这些用户就会获得 "admin" 里的所有权限，再加上他们自身拥有的权限。

### 继承
用户和权限组之间可以**互相继承权限**。例如，默认情况下所有用户都会从 "**default**" 组继承权限。你可以为自己的服务器设计自己的权限组和继承关系，搭建出属于你自己的体系。

举个例子：我可能有 3 个组 —— "default"、"moderator" 和 "admin"。我希望 moderator 从 default 继承权限，admin 从 moderator 继承权限。

<p>
  <img src="../img/usage-inheritance-1.png" height="800"/>
</p>

在上面的例子中，用户 "Bob" 从 "admin" 组继承，而 admin 又从 "moderator" 继承，以此类推。在 LuckPerms 里，当一个用户/权限组从另一个组继承时，我们称那个组为它的"**父**"权限组。

### 情境
在 LuckPerms 里你会经常遇到"情境"（context）这个词。

**情境**最基本的意思就是**某个东西生效的具体环境**。比如说，情境可以让你只把权限授予在特定服务器、特定世界、特定游戏模式等条件下生效的用户或权限组。

情境是这个插件非常基础的一部分，我们专门为它准备了[一个 Wiki 页面](Context)来说明用法。 :)

# <span id="getting-started">快速上手</span>

如果你还没装好 LuckPerms，请先看[安装指南](Installation)。

然后，在继续之前请务必阅读[选择存储类型](Storage-types)那一节。虽然这些选项以后还能改，但一开始就选对会省事很多。

## <span id="granting-full-access-to-luckperms">给自己授予 LuckPerms 的完整权限</span>

你要做的第一件事，是给自己授予这个插件的完整访问权限。LuckPerms 刚装好时，**没有任何人**能使用任何 LP 命令。

做法是：登录你的服务器，然后打开服务端控制台。

接着输入 `lp user <你的用户名> permission set luckperms.* true`。（别担心，这条命令的用法稍后会解释）

结果大致如下：

![](../img/usage-1.png)

> 如果你跑的是"内置服务端"（服务端运行在游戏客户端里），可能没有控制台可用，这没关系！你应当已经自动拥有所有权限了。

按上面的操作，实际上是给这个用户授予了 `luckperms.*` 权限。你会注意到权限字符串末尾有个 `*` 字符，这叫作**通配符**，它让用户获得所有以 "luckperms" 开头的权限。

做到这一步之后，你既可以在游戏里继续配置，也可以继续在控制台里敲命令。

## <span id="creating-the-first-group">创建第一个权限组</span>

你可以用 `creategroup` 命令创建新的权限组。我们来建一个叫 admin 的组，然后给它加一条权限。

先执行 `lp creategroup admin`，这会创建一个名为 "admin" 的空权限组。

![](../img/usage-2.png)

接下来给 admin 组添加权限。修改权限组的命令是 `lp group <组名>`。直接运行它，它会把所有子命令列给你看。

![](../img/usage-3.png)

因为我们要添加权限，所以需要的是 "permission" 子命令，它用来修改该组持有的权限。同样地，运行 `lp group admin permission` 会列出可用的子命令。

![](../img/usage-4.png)

这里又出现了一堆命令。第一个还是 "info"，作为 "permission" 的子命令，它返回该组拥有的权限信息。下一个则是 "set" 命令。

还记得吗，我们刚才就是用它在用户身上设置了 "luckperms.*" 权限，用法是一样的。

不带任何参数直接运行，会返回它的用法说明。例如：

![](../img/usage-5.png)

比如说，我想让 admin 组获得 `minecraft.command.ban` 的权限，就可以直接执行：

```
lp group admin permission set minecraft.command.ban true
```

![](../img/usage-6.png)

这条命令把 `minecraft.command.ban` 权限赋予了 `admin`。末尾的 `true` 是我们给这个权限赋的值。权限可以设为 `true` 或 `false`：设为 true 表示授予该用户或权限组访问权，设为 false 则表示否定它（即明确不给他们访问权）。

如果之后我决定不再让 admin 拥有这个权限，用 unset 命令把它移除即可：`lp group admin permission unset minecraft.command.ban`。

![](../img/usage-7.png)

> `minecraft.command.ban` 只是一个例子。如果你用的是别的平台（比如不是 Minecraft 服务器），ban 命令对应的权限会不一样，但概念是相同的！

## <span id="adding-a-user-to-a-group">把用户加入权限组</span>

把用户加入权限组要用 "parent" 命令。（也就是把命令里的 "permission" 换成 "parent"）

例如，要把我自己加入 admin 组，我会执行 `lp user Luck parent add admin`。

![](../img/usage-8.png)

这条命令把用户 `Luck` 加入了 `admin` 组。这样 admin 拥有的任何权限，我都能通过继承获得。

## <span id="making-a-group-inherit-another-group">让一个权限组继承另一个权限组</span>

和用户一样，权限组之间也可以互相继承。

举例来说，假设有如下配置（权限名是虚构的，仅作示例）：

| Admin       | Mod          | Default     |
|-------------|--------------|-------------|
| example.ban | example.mute | example.fly |
|             |              | example.say |

我希望 `admin` 组里的用户也能拥有 `mod` 和 `default` 的权限，同时也希望 `mod` 组里的用户能拥有 `default` 的权限。

要做到这点，把权限组之间设成互相继承即可。

命令 `lp group admin parent add mod` 会让 admin 继承 moderator 的所有权限。然后用同样的方式对 mod 操作：`lp group mod parent add default`。

![](../img/usage-9.png)

继承是**递归**的：虽然 admin 只直接继承了 mod，但 mod 又继承了 default。因此 admin 既拥有 mod 里的权限，**也**拥有 default 里的权限。

<p>
  <img src="../img/usage-inheritance-1.png" height="800"/>
</p>

## <span id="removing-parent-groups">移除父权限组</span>

移除父权限组用的是一条惊人地相似的命令。

要把我自己从 admin 里移出，执行 `lp user Luck parent remove admin` 即可。

![](../img/usage-10.png)

## <span id="finding-permissions">查找权限</span>

到目前为止我们用的都是编造出来的示例权限。但在你的服务器上，你需要用的是真正对应某个功能或能力的权限，比如某条命令。

找出这些权限有几种办法：

* 查看你的**服务端软件文档**
* 查看你其他插件/模组的**文档**
* 使用 **[`/lp verbose`](Verbose)** 命令！
* 使用**自动补全**（在命令里或网页版编辑器里）
    * 注意：自动补全列表**并不完整**！它只包含 LuckPerms 自服务器启动以来"见过"的权限。如果某个权限没被列出来，你依然可以使用它。

### verbose 命令

[verbose](Verbose) 命令可以让你（作为服主）**实时**监视正在发生的权限检查！这是查找权限最可靠的方式（也是搞清楚"为什么权限不生效"的最佳手段）。

最简单的用法：

* 运行 `/lp verbose record <测试用户>`，其中 `<测试用户>` 是将会执行命令的那个玩家
* 让这个测试用户去执行那条命令
* 运行 `/lp verbose paste` 关闭 verbose 模式，并生成一份"被检查过的权限"报告
* 查看输出，看看具体检查了哪些权限

示例：

![](../img/whyluckperms-2.png)

你也可以用 `/lp verbose on <测试用户>` 直接把输出打印到聊天框/控制台，用完之后再用 `/lp verbose off` 关掉。

更高级的用法详见 verbose 的 [Wiki 页面](Verbose)。

## <span id="web-editor">网页版编辑器</span>

觉得敲命令太麻烦了？LuckPerms 提供了一个相当好用的在线[网页版编辑器](Web-Editor)，可以在交互式网页里轻松地修改你的权限配置。

只要运行 `/lp editor`，打开给出的链接即可。

![](../img/whyluckperms-1.png)

更多信息请看[这个 Wiki 页面](Web-Editor)。
