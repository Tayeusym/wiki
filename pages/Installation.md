## 第一步：下载 LuckPerms 的 jar 文件

首先要做的就是下载 LuckPerms。你随时可以在我们的[下载页](https://luckperms.net/download)找到我们支持的各平台最新版本。

点击链接下载，然后把文件保存到一个方便取用的地方。

* 如果你开的是 **非模组服**（Minecraft: Java 版），推荐使用 [Paper](https://papermc.io/) 作为服务端。
* 如果你开的是 **模组服**（Minecraft: Java 版），推荐使用 [Fabric](https://fabricmc.net/) 或 [NeoForge](https://neoforged.net/) 作为服务端。
* 如果你开的是 Minecraft: 基岩版服务器，推荐使用 [Nukkit](https://cloudburstmc.org/) 作为服务端。
* 如果你用代理端把多个 Minecraft 服务器连起来，推荐使用 [Velocity](https://velocitypowered.com/) 或 [Waterfall](https://papermc.io/downloads#Waterfall)（BungeeCord）作为代理端。
* 如果你开的是 Hytale 服务器 —— 目前你没什么可选的！原版服务端就行！

如果你还没找到地方托管服务器，可以看看我们的合作伙伴 [BisectHosting](https://bisecthosting.com/luck)，他们给 LuckPerms 用户提供所有游戏服务器套餐的 25% 折扣。

## 第二步：把 LuckPerms 的 jar 放进服务端的 `plugins` 或 `mods` 文件夹

接下来要把 LuckPerms 装到服务端上。请确认你已经选对并装好了服务端 jar，并且服务端至少成功启动过一次（这样才能确保必要的文件夹已经生成）。

打开你面板的"文件管理"，进入 `plugins` 文件夹（Bukkit、Paper 等）或 `mods` 文件夹（Forge、Fabric、Sponge 或 Hytale）。

![](../img/installation-1.png)

进入 plugins 或 mods 文件夹后，点击上传，在弹出的对话框里选择第一步下载的 LuckPerms jar，然后点击"上传"。

![](../img/installation-2.png)

如果你之前装过旧版本的 LuckPerms，记得把原有的 jar 文件删掉。

## 第三步：完全重启服务端

到服务端控制台，点击"重启"，或者输入 `stop`。

![](../img/installation-3.png)

服务端重新启动后，LuckPerms 会自动启用并生成默认配置文件。请留意控制台，确认 LuckPerms 正常启动并启用。

![](../img/installation-4.png)

至此 LuckPerms 就装好了，你可以立刻开始使用！关于下一步该做什么，请继续阅读 Wiki 的[快速上手](Usage)部分。

## 第四步：配置 LuckPerms

想调整 LuckPerms，改它的配置文件即可。

回到"文件管理"，打开 `plugins`/`mods` 文件夹，或者 `config` 文件夹（Sponge、Fabric 或 Forge）。然后进入里面的 `LuckPerms` 文件夹。

![](../img/installation-5.png)

你会看到好几个文件，其中重要的是：

* `config.yml` 或 `luckperms.conf` —— 这是 LuckPerms 的配置文件。
* `luckperms-h2-v2.mv.db` —— 这是 LuckPerms 用来存储权限数据的数据库文件（**千万别删！**）

点击 `config.yml` 或 `luckperms.conf` 就可以查看/编辑它们。

## 第五步（可选）：改用 MySQL 数据库或 .yml 文件存储数据

默认情况下，LuckPerms 会把所有数据存在一个名为 "H2" 的文件型数据库里。这很不错，因为它高效，而且不需要任何额外配置步骤就能直接用上 LuckPerms。

不过，如果你希望 LuckPerms 的数据以**可读、可直接编辑的 .yml 文件**形式存储：打开 `config.yml`/`luckperms.conf`，拉到 "Storage Settings" 部分，把 `storage-method` 设为 `yaml`，然后重启服务端。

如果你在一个群组里运行多台服务器（或者将来打算这么做），那就需要配置一个远程数据库（比如 **MySQL**）来给 LuckPerms 存数据。

大多数服务器主机商都免费提供数据库！找到"数据库"菜单，点击"创建数据库"。如果让你选类型，选 "MySQL"，然后起一个合理的名字。

![](../img/installation-6.png)

数据库创建完成后，你应当能看到以下信息：主机名、数据库名、用户名和密码。

![](../img/installation-7.png)

记下这些信息（或者复制一个标签页留着），然后回到文件管理里的 LuckPerms `config.yml`/`luckperms.conf` 并打开它。

拉到 "Storage Settings" 部分，把 `storage-method` 设为 `mysql`，然后在 `data:` 部分填写你的数据库信息。

![](../img/installation-8.png)

点击保存，然后重启服务端。

之后你可以在控制台确认 MySQL 是否配置正确。如果看到 `Loading storage provider... [MYSQL]` 且后面没有报错，说明一切正常！

![](../img/installation-9.png)

记住：群组里的**每一台**服务器都需要完成这些步骤。

## 常见问题
### LuckPerms 该装在哪里？
* 如果你运行的是群组服，那么凡是需要用到 LuckPerms 的服务器，都要把 LuckPerms 装进它的插件文件夹。
* 如果你还想用 LuckPerms 在 Velocity/BungeeCord 代理端上处理权限，还需要把 LuckPerms-Velocity.jar 或 LuckPerms-Bungee.jar 放进代理端的插件文件夹。
* 如果你**只**装在代理端，它不会影响任何后端服务器上插件做的权限检查。想要那部分功能，就必须在后端服务器上也装。

### 我能只装在代理端吗？
* Velocity/BungeeCord 上的权限系统与后端服务器上的权限系统是**完全独立**的。
* 你**可以**只装在代理端，但后端 Bukkit/Sponge 插件或 Fabric/Forge 模组发起的权限检查，就不会由 LuckPerms 处理了。

## 环境要求
LuckPerms 有一些环境要求，**绝大多数**服务器本来就已经满足了。

* 需要 Java 11 或更高版本
* 服务器第一次加载 LuckPerms 时需要能访问互联网

---
### Java 11
服务端必须运行在 **Java 11** 或更高版本上。LuckPerms 不支持更低版本的 Java。

某些平台 / Minecraft 版本甚至要求更高版本的 Java（例如 Java 21），LuckPerms 同样支持。

---
### 网络连接
LuckPerms 会用到若干[外部库](External-connections)，其中一部分会在[运行时自动下载](External-connections#downloading-libraries)。

如果你的服务器没有网络连接，可以先在一台**有网**的机器上装一次 LP，然后把 `/LuckPerms/libs/` 目录里的内容复制到你的服务器上。

## 兼容性
下面列出一些已知的兼容性问题。这些情况都不在我们控制范围内 —— 在 LuckPerms 本身里我们也没法解决。🙁

其中一部分兼容性问题在较新的服务端版本中已经修复，但修复不会回溯到旧版本。

### 其他权限插件
要让 LuckPerms 完全正常工作、接管所有权限检查，它必须是你服务器上**唯一**的权限插件（除非你是想自动迁移数据）！

---
### 较旧的 Minecraft 版本
LuckPerms 的主发布版不兼容低于 1.8.8 的 Minecraft: Java 版。

适用于 1.7.10 的 Bukkit 版 LuckPerms 可以在我们的[下载页](https://luckperms.net/download/)找到。
