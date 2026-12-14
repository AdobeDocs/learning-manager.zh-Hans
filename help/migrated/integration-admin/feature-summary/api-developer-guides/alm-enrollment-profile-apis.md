---
title: Adobe Learning Manager注册配置文件API — 开发人员指南
description: 创建外部注册配置文件，登记外部学习者并在配置文件之间移动学习者。
product: Adobe Learning Manager
api_version: primeapi/v2
api_tag: enrollment profile
guide_version: v3
endpoint_count: 7
http_methods:
  - GET
  - POST
  - PATCH
source-git-commit: 3c82d70e8e5056291636b22f0f03fc926236caca
workflow-type: tm+mt
source-wordcount: '12353'
ht-degree: 4%
---

# Adobe Learning Manager注册配置文件API

**区域请求URL：**&#x200B;本指南中的请求示例使用美国地区。 确认您帐户的区域，并使用相应的区域请求URL。 这些示例是在美国地区账户中测试的，没有在其他地区单独测试。

**适用于本指南中每个操作的响应和限制**

- **格式错误。** API错误响应包含HTTP状态、英文版`title`以及包含详细信息的`source.info`消息。 仅针对“对象不存在”错误返回`code`字段。 状态与`title`匹配。
- **意外失败。** 意外的服务器端失败返回标题为`Generic Error. Check your input.`的HTTP 400
- **访问令牌被拒绝。** 具有无效、过期或作用域不足访问令牌的请求在达到API之前被具有HTTP 401和标题`Execution Error`的授权服务拒绝。
- **请求过多。** API引用中显示的请求速率是信息标签。 强制执行率由Adobe Learning Manager配置，并且可能因帐户、应用程序或用户而异。 没有自身速率的操作可以为每个用户和HTTP方法共享一个请求预算。 超过该限制的请求被拒绝，HTTP 429和正文`{"message":"429 Too many requests"}`不遵循上述错误格式。 响应包括`Retry-After` （等待的秒数）、`x-rate-limit` （配置的速率）和`x-burst` （配置的突发）。 等待`Retry-After`，然后使用较低的并发性更慢地重试。

将客户、合作伙伴、供应商和其他外部学习者与Adobe Learning Manager关联。 注册配置文件API可帮助您创建外部注册配置文件、管理其设置、添加学习者以及在配置文件之间移动学习者。

本指南涵盖&#x200B;**注册配置文件** API系列中的七个操作。 所有七个都需要管理员上下文OAuth令牌。 它们管理外部注册，而非注册课程或学习路径。

**开始之前：**&#x200B;使用测试帐户和批准的测试标识进行更改。 个人资料设置可能会影响注册、学习者状态、经理分配以及通知。 在PATCH前读取当前设置，并在每次更改后读取结果。

[打开您的帐户区域的Swagger API引用](#test-in-the-swagger-api-reference)。

## 目录

1. [范围和资源图](#scope-and-resource-map)
2. [快速参考和角色列表](#quick-reference-and-role-matrix)
3. [管理员和集成设置依赖项](#admin-and-integration-setup-dependencies)
4. [身份验证、区域、隐私和写入安全](#authentication-regions-privacy-and-write-safety)
5. [请求、分页、排序和限制](#requests-pagination-sorting-and-limits)
6. [资源字段和标识符引用](#resource-fields-and-identifier-reference)
7. [终结点1：GET/externalProfiles](#endpoint-1)
8. [终结点2：POST/externalProfiles](#endpoint-2)
9. [终结点3： /externalProfiles/{id}GET](#endpoint-3)
10. [终结点4：PATCH/externalProfiles/{id}](#endpoint-4)
11. [终结点5： /externalProfiles/{id}/usersGET](#endpoint-5)
12. [终结点6：POST/externalProfiles/{id}/users](#endpoint-6)
13. [终结点7：POST/externalProfiles/{id}/users/{userId}](#endpoint-7)
14. [相关资源并包括演练](#related-resources-and-include-walkthrough)
15. [排除错误](#troubleshoot-errors)
16. [重要使用说明](#important-usage-notes)
17. [构建常见工作流程](#build-common-workflows)
18. [准备启动](#prepare-for-launch)
19. [常见问题解答](#faq)
20. [其他资源](#additional-resources)

## 范围和资源图

外部注册个人资料汇集了外部受众的注册链接、个人资料管理器、名额分配、到期和注册设置。 一个配置文件可以为多个学习者服务。 创建配置文件并不会创建学习者或分配学习内容。

| 资源或概念 | 含义 | 重要区别 |
| --- | --- | --- |
| 外部注册个人资料 | 此系列返回的`externalProfile`资源 | 不是`user`的`profile`职务属性 |
| 外部学习者 | 与外部注册个人资料关联的ALM `user` | 不是匿名访客，也不是课程注册资源 |
| 配置文件管理器 | 存在相应用户时，配置文件管理器电子邮件标识的学习者 | 创建配置文件用户时不发送经理覆盖 |
| 注册URL | 为配置文件生成的`url` | 敏感注册材料；不是OAuth访问令牌 |
| 访问密钥 | 生成的与注册URL一起使用的`accessKey` | 不是配置文件ID；无法通过配置文件PATCH进行旋转 |
| 名额限制 | `seatLimit`设置的配置文件分配 | 没有课程实例名额限制 |
| 注册计数 | 与配置文件关联的活动用户数 | 不计入课程注册数或每个用户状态 |
| 已启用 | 控制个人资料可用性并参与学习者激活/暂停 | 与暂停新注册不同 |
| 已暂停 | 停止通过该配置文件进行新注册 | 不执行`enabled`的配置文件范围的激活/挂起操作 |
| 到期日 | 配置文件到期日期 | 过期配置文件处理可以禁用配置文件并挂起其用户 |

### 此系列的界限

这七个操作不提供配置文件删除、配置文件路径下的单会员GET、批量用户移动、密码管理、登录API、电子邮件验证完成或课程注册管理。 对于这些任务，请使用受支持的Admin UI或单独记录的API系列。 不要从UI操作推断公共端点。

## 快速参考和角色列表

本指南中的路径相对于您的区域主机，后跟`/primeapi/v2`。 名称和值区分大小写。 OAuth范围是应用程序授权，而不只是用户可在ALM界面中选择的角色。

| # | 操作 | 学习者上下文 | 管理员OAuth授予 | 成功响应 |
| --- | --- | --- | --- | --- |
| 1 | `GET /externalProfiles` | 不支持 | `admin:read` | `200`；`externalProfile`的`data`数组 |
| 2 | `POST /externalProfiles` | 不支持 | `admin:write` | `200`；一个`externalProfile` |
| 3 | `GET /externalProfiles/{id}` | 不支持 | `admin:read` | `200`；一个`externalProfile` |
| 4 | `PATCH /externalProfiles/{id}` | 不支持 | `admin:write` | `200`；一个`externalProfile` |
| 5 | `GET /externalProfiles/{id}/users` | 不支持 | `admin:read` | `200`；`user`的`data`数组 |
| 6 | `POST /externalProfiles/{id}/users` | 不支持 | `admin:write` | `200`；一个`user` |
| 7 | `POST /externalProfiles/{id}/users/{userId}` | 不支持 | `admin:write` | `201`；无响应正文 |

学习者API引用可以在不公开这些操作的情况下显示`externalProfile`模型。 模型定义无权调用终结点。 作者、经理或集成管理员UI访问本身无法替代所需的管理员上下文令牌和OAuth授予。 管理员访问不是学习者API的通用超集，请遵循每个API系列自己的权限规则。

对于这七个操作，未列出特定于数值端点的管理员请求速率。 不应用用户API系列或学习者端点的税率。 保持请求并发有界，并遵循[请求、分页、排序和限制](#requests-pagination-sorting-and-limits)部分中的响应处理指导。

## 管理员和集成设置依赖项

### 准备集成

1. 集成管理员在&#x200B;**应用程序**&#x200B;中注册应用程序并选择所需的管理员读/写权限。 获取目标帐户的管理员上下文令牌。
2. 管理员确认帐户区域、外部受众和预期的个人资料经理电子邮件。 发送学习者通知前，请使用批准的测试电子邮件地址。
3. 在&#x200B;**管理员>用户>外部**&#x200B;中，检查现有配置文件、其状态、到期、注册设置和&#x200B;**已用名额**。 重复使用现有的相应配置文件，而不是创建重复的名称。
4. 确认帐户是否需要用户唯一标识符。 同意哪个身份系统提供该值，以及启用哪些外部学习者活动字段。
5. 分别决定是否应启用该配置文件、是否应暂停注册、是否需要电子邮件验证以及可以注册哪些电子邮件域。
6. 在任何配置文件PATCH之前记录当前图像URL和不活动设置。 忽略这些设置可以清除这些设置。

### 在管理员UI中创建或检查配置文件

管理员可以打开&#x200B;**“用户”>“外部”>“添加”**，以创建外部注册个人资料。 配置文件设置包括&#x200B;**配置文件名称**、**经理电子邮件**、**名额限制**&#x200B;和&#x200B;**到期**。 图像选项和&#x200B;**高级设置**&#x200B;提供配置文件图像、登录要求、允许的域和电子邮件验证设置。

“外部用户”页面还提供状态控制、注册URL和&#x200B;**操作>暂停/继续**。 选择&#x200B;**个已用名额**&#x200B;来检查学习者。 若要在用户界面中移动选定的学习者，请使用&#x200B;**操作>更改配置文件**。

### 配置到API的依赖关系映射

| 所有者和设置 | API影响 | 集成指南 |
| --- | --- | --- |
| 集成管理员：应用程序权限和令牌 | 控制授权的API访问 | 选择所需的OAuth授权；更改引用角色选择器不会更改令牌 |
| 管理员：配置文件启用状态 | 创建用户会拒绝已禁用的配置文件；更改状态可以激活或挂起配置文件用户 | 在更改`enabled`之前查看学习者影响 |
| 管理员：暂停/继续 | 创建用户时拒绝已暂停的配置文件 | 使用`paused`管理新注册，而不是替代启用状态决定 |
| 管理员：名额分配 | 影响新用户并移入配置文件 | Inspect **使用的坐席**，并了解第5部分中的不同计数规则 |
| 管理员：配置文件到期 | 影响注册和过期配置文件生命周期处理 | 仅延长此日期不会重新激活暂停的用户 |
| 管理员：经理电子邮件和会员资格 | 影响报告关系；经理变更需要合格的现有配置文件成员 | 在更改`managerEmail`之前检查成员列表 |
| 管理员：允许的域 | 限制新用户的电子邮件域 | 使用确切的批准域值，如`@example.com` |
| 管理员：电子邮件验证 | 影响验证令牌和学习者通知 | 创建用户并不证明学习者已验证电子邮件地址 |
| 管理员：不活动设置 | 控制自动删除非活动外部学习者的操作；请参阅第6部分中的警告 | 更新其他设置时保留当前`loginRequired`值。 除非删除非活动学习者已获批准，否则请勿设置值 |
| 管理员：个人资料图像 | 省略的PATCH图像值可以删除现有图像 | 在必须保留图像时保留当前`imageUrl` |
| 管理员：帐户UUID和活动字段配置 | 影响所需的唯一标识符和接受的外部用户字段 | 不要假定一个帐户的身份设置适用于另一个帐户 |
| 管理员：游戏设置 | 用户档案参与也取决于帐户配置 | 此资源上的`gamificationEnabled`是配置文件设置，不是绕过帐户配置的方法 |

作者没有外部个人资料设置，并且无法通过创作控件更正OAuth授权、令牌或JSON格式错误。 配置文件管理和内容创作是独立的任务。

## 身份验证、区域、隐私和写入安全

使用分配给您的ALM帐户的主机进行授权和API请求。 请勿选择其他区域来解决授权或数据可见性问题。

### Swagger API参考中的测试

| 帐户区域 | Swagger API参考 | API主机 |
| --- | --- | --- |
| 美国 | [打开美国Swagger API引用](https://learningmanager.adobe.com/docs/primeapi/v2/) | `https://learningmanager.adobe.com` |
| 欧盟 | [打开EU Swagger API引用](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | `https://learningmanagereu.adobe.com` |
| 亚太地区 | [打开APAC Swagger API引用](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | `https://learningmanagerapac.adobe.com` |
| 法国 | [打开France Swagger API引用](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | `https://learningmanagerfr.adobe.com` |

1. 打开您帐户所在地区的参考。 在&#x200B;**选择角色**&#x200B;中，为本指南中的七个操作选择&#x200B;**管理员**。 选择“**学习者**”后，这些操作不适用于学习者令牌。
2. 选择&#x200B;**授权**&#x200B;并使用匹配的帐户和批准的应用程序权限。 保持令牌和应用程序机密的私密性。
3. 展开&#x200B;**注册配置文件**，打开操作，然后输入路径和查询值。 对于JSON主体操作，在替换虚拟值之后，在其端点部分中使用单独的请求主体示例。
4. 选择&#x200B;**试用！** 发送请求。 Inspect **请求URL**、生成的&#x200B;**卷边**&#x200B;值、HTTP状态和响应正文。 “滚动”值由参考线显示；本指南不需要复制或运行它。
5. 确认区域主机和预期帐户。 在共享请求或响应之前，将访问令牌、个人信息、注册访问密钥和注册URL标记为密文。

**试用！ 发送真实请求。** 使用测试帐户进行创建、配置文件更改、用户创建和移动。 以下示例使用虚拟ID、电子邮件和唯一标识符。 使用帐户中的批准值替换它们；示例值并不确定请求会成功。 响应示例是简短插图，而不是帐户导出或保证显示每个可选属性。

### 标头

```http
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

对于三个JSON正文编写，还使用：

```http
Content-Type: application/vnd.api+json;charset=UTF-8
```

user-movePOST有&#x200B;**个正文**。 不要将其必需的`targetEPId`查询参数替换为JSON属性。

### 隐私和最低权限

- 将管理员令牌保留在受信任的后端。 请勿公开允许浏览器在您的管理员凭据下提交任意配置文件或用户ID的转发终结点。
- 配置文件管理器电子邮件、成员列表、活动字段、元数据和报告关系可以包含个人或组织信息。 仅检索并保留您的应用程序需要的内容。
- 将`accessKey`和生成的`url`视为注册材料。 仅与预期受众共享有效的注册URL；请勿将其放在公共日志或分析中。
- 注册URL无权调用管理API。 共享注册链接时，请勿附加持有者令牌。
- 使用为预期帐户返回的配置文件和用户ID。 请勿尝试使用此工作流在帐户之间移动用户。

### 安全处理写操作

在更新或移动目标之前先阅读目标。 将预期更改和原始设置保留在集成的操作记录中。 这些请求不提供记录的防止重复密钥。

在拒绝另一个提供的PATCH字段之前，配置文件管理器更改可以完成。 外部用户创建还包括后续更新。 发生错误、超时或响应中断后，请在决定是否重试之前读取配置文件或用户状态。 不要认为响应失败意味着没有发生更改。

对于没有正文的`201`移动响应，不要尝试将空字符串解析为JSON。 通过单独的读取确认结果。

## 请求、分页、排序和限制

### 请求格式

| 操作 | 请求格式 | 重要规则 |
| --- | --- | --- |
| `POST /externalProfiles` | `data.type`和`data.attributes` | 类型`externalProfile`；四个必需属性 |
| `PATCH /externalProfiles/{id}` | `data.id`、`data.type`和`data.attributes` | 正文ID必须标识与路径相同的配置文件；保留不得清除的设置 |
| `POST /externalProfiles/{id}/users` | `data.type`和`data.attributes` | 类型`user`；需要姓名和电子邮件；无`data.id`或经理替代 |
| `POST /externalProfiles/{id}/users/{userId}` | 路径和查询参数 | 需要`targetEPId`；**没有正文** |
| 此处所有GET操作 | 路径和支持的查询参数 | 无请求正文 |

完全按照写入示例中所示使用外部`data`对象。 响应字段清单不是可写字段列表。 不要将完整的GET响应、生成的注册URL、访问密钥、计数或关系复制到创建请求中。

### 分页和排序

此系列中仅分页了配置文件列表和配置文件 — 用户列表。

| 参数或行为 | 个人资料列表 | 个人资料 — 用户列表 |
| --- | --- | --- |
| `page[offset]` | 非负整数；默认值`0` | 非负整数；默认值`0` |
| `page[limit]` | 默认`10`；最多`100`个，没有`include` | 默认`10`；最多`100`个，没有`include` |
| `page[cursor]` | 不支持 | 不支持 |
| `ids`批处理筛选器 | 不支持 | 不支持 |
| 请求控制的`sort` | 不支持；按名称升序列出配置文件 | 不支持；不依赖于稳定的成员顺序 |
| `include` | 无相关资源扩展 | 无相关资源扩展 |

从`page[limit]=10`开始。 请使用正页面大小进行扫描。 非空的`include`值将页限制验证降低到`10`，但不在这些端点上启用扩展；将`include`保持为关闭。

对于较大的非包含页面：

```http
GET https://learningmanager.adobe.com/primeapi/v2/externalProfiles?page[offset]=0&page[limit]=100
```

对于下一个偏移页面，请保留帐户、角色、筛选器和页面大小。 希望返回`links.next`时存在。 如果应用程序超前自行，则按请求的页面大小超前，避免重复页面，并按资源类型和ID协调结果。

这些列表不是持久的更改源或稳定的快照。 并发注册、移动、状态更改或排除可以更改扫描。 不要将偏移存储为持久同步检查点。 来自其他ALM端点的游标也不是持久的同步检查点，也不是这些列表的输入。

### 用户状态和名额数

| 值或操作 | 已计数或返回的用户 |
| --- | --- |
| 配置文件`enrollmentCount` | 活跃的个人资料用户 |
| 不含`filter.userStates`的成员列表 | `ACTIVE`、`DELETED`和`SUSPENDED` |
| 具有`filter.userStates=ACTIVE`的成员列表 | 仅限活动用户 |
| 新用户档案容量检查 | 与名额限制相比的有效计数 |
| 移动到目标配置文件 | 目标活动用户和挂起用户使用移动所检查的容量 |

因此，默认成员列表长度不能与`enrollmentCount`或可用移动容量互换。 成员结果中排除已清除的用户，排除可缩短页面。 空列表不能证明提供的配置文件存在。

### 限制和响应处理

| 输入或行为 | 规则 |
| --- | --- |
| 个人资料名称 | 最多`25`个字符；使用有意义的已修剪值 |
| `seatLimit` | 从`1`到`99998`的积分JSON编号 |
| 提供的配置文件到期 | 未来日期严格早于`2032-12-31T18:29:59.999Z` |
| 配置文件和移动目标ID | 从配置文件读取或创建中获取的数字字符串 |
| 成员移动 | 每个请求一个路径用户，而不是阵列或批处理 |
| 没有`include`的页面大小 | 最多`100`；默认`10` |
| 此系列上的嵌套包含 | 不支持；不适用包含深度限额 |
| 特定于终结点的管理率 | 未列出任何数字比率 |

以演示的UTC样式时间戳形式发送日期，例如`2028-12-31T18:29:59.000Z`。 在允许的范围内选择一个将来值，而不是重复使用旧的示例日期。 将数字和布尔值发送为JSON数字和布尔值，而不是引用字符串。

请不要将缺少数字端点速率视为无限制使用。 对于HTTP `429`响应，在提供时遵循`Retry-After`并减少并发性。 在重试之前协调写入结果；仅在操作和失败适合时才使用有界重试。 请在重新提交之前修复输入错误。

## 资源字段和标识符引用

### externalProfile属性

配置文件响应将其标识符和资源类型放在`data.id`和`data.type`中。 以下字段位于`data.attributes`之下。 可选值可能不存在；在确认存储的默认值时，创建响应不会替换后续GET。

| 属性 | JSON类型 | 含义和编写指导 |
| --- | --- | --- |
| `name` | 字符串 | 创建时需要；最多25个字符；可以更新 |
| `managerEmail` | 字符串 | 创建时需要使用该选项；以后更改时需要已启用配置文件中符合条件的现有活动成员 |
| `seatLimit` | 整数 | 创建时需要此项；允许的值`1`到`99998`；可以更新 |
| `expiry` | 字符串时间戳 | 创建时需要此项；提供的新值必须是将来的值，并且低于上限 |
| `enabled` | 布尔值 | 新配置文件在省略时默认为`true`；更改它可能会影响成员状态 |
| `paused` | 布尔值 | 新配置文件不会暂停；更改是在创建后通过PATCH进行的，而不是依赖创建值 |
| `allowedDomains` | 字符串数组 | 已批准的电子邮件后缀，如`@example.com`。 当电子邮件地址以列出的任何值结尾时，将接受该地址；比较区分大小写。 始终包含前导的`@`： `example.com`等值也接受`user@notexample.com`，`@example.com`不接受子域（如`user@mail.example.com`）。 空数组将删除域限制 |
| `verifyEmail` | 布尔值 | 新配置文件的默认值为`false`；为true时启用电子邮件验证工作流程 |
| `gamificationEnabled` | 布尔值 | 新配置文件的默认值为`false`；配置文件参与与帐户配置一起使用 |
| `loginRequired` | 整数 | 自动删除期（天）；存储的范围是0到65535。 它仅适用于大于0的情况，省略的值意味着没有限制。 请参阅下面的警告。 在PATCH中将其省略将清除当前设置 |
| `imageUrl` | 字符串URL | 配置文件图像引用；在PATCH中忽略它可删除当前图像 |
| `enrollmentCount` | 整数 | 活动用户计数；创建和PATCH配置文件时忽略提供的值 |
| `accessKey` | 字符串 | 生成的注册访问密钥；无法通过PATCH进行更改 |
| `url` | 字符串URL | 已生成注册URL；请使用返回的值，而不是构建一个 |

>[!WARNING]
>
>`loginRequired`控制自动删除。**启用个人资料并且`loginRequired`大于0时，计划的过程会删除个人资料的活动外部学习者，这些学习者没有其他角色，并且其上次记录的登录时间比该时间更长。 仅当管理员已批准删除非活动学习者时才设置`loginRequired`。 当您不想自动删除时，请省略该项，且不要从示例或其他配置文件复制值。

配置文件资源没有要扩展的关系。 使用`data.type = externalProfile`；不要添加`attributes.type`作为注册设置或替代资源鉴别器。

### 配置文件PATCH保留规则

| 字段 | PATCH中省略时 | 有意更改 |
| --- | --- | --- |
| `name`, `managerEmail`, `expiry` | 保留当前值；空字符串也保留它 | 提供新值并满足其验证规则 |
| `seatLimit` | 保留当前值 | 提供允许的整数 |
| `accessKey` | 保留当前值；保留空字符串 | 不支持旋转；拒绝提供的其他非空密钥 |
| `allowedDomains` | 当前列表已保留 | 提供替换列表；`[]`删除限制 |
| `enabled`, `paused`, `verifyEmail`, `gamificationEnabled` | 保留当前值 | 有意提供`true`或`false` |
| `imageUrl` | 可删除当前图像 | 如果必须保留图像，请复制当前URL |
| `loginRequired` | 当前非活动设置已被清除 | 复制当前日期值（如果必须保留） |
| `enrollmentCount` | 不是可写设置 | 不要发送 |

>[!IMPORTANT]
>
>首先阅读配置文件。 在更新不相关的字段时，保留当前图像URL和不活动期间。 保持相同的字段名称不会使每个被省略的字段的行为与普通的部分更新相似。

### 用户响应字段

成员列表和创建响应返回`user`，而不是`externalProfile`，而不是配置文件 — 用户复合资源。 `data`是一个成员列表的数组，以及一个用于创建用户的对象。

| 属性或关系 | JSON类型 | 含义 |
| --- | --- | --- |
| `attributes.name`, `attributes.email` | 字符串 | 学习者身份和显示姓名 |
| `attributes.userUniqueId` | 字符串 | 帐户定义的唯一标识值；不是`data.id` |
| `attributes.userType`, `attributes.state` | 字符串 | 用户填充和当前用户状态；使用`EXTERNAL`和`ACTIVE`创建输入 |
| `attributes.profile` | 字符串 | 用户配置文件/职务值；不是外部配置文件ID |
| `attributes.avatarUrl`, `attributes.bio` | 字符串 | 头像参考和传记 |
| `attributes.uiLocale`, `attributes.contentLocale`, `attributes.timeZoneCode` | 字符串 | 用户显示、内容语言和时区首选项 |
| `attributes.fields`, `attributes.metadata` | 对象 | 已配置活动字段和用户元数据 |
| `attributes.roles` | 字符串数组 | 用户角色标签；不是OAuth授权 |
| `attributes.lastLoginDate` | 时间戳字符串 | 返回时记录的登录日期 |
| `attributes.pointsEarned`, `attributes.pointsRedeemed` | 整数 | 返回游戏点数值 |
| `attributes.gamificationEnabled` | 布尔值 | 返回用户游戏值 |
| `attributes.enrollOnClick` | 布尔值 | 用户注册首选项 |
| `attributes.preferredResolution` | 字符串 | 用户解析首选项 |
| `attributes.binUserId` | 字符串 | 返回二进制用户标识符；不是数字路径用户ID |
| `relationships.account.data` | 资源标识符对象 | 与`type=account`及其`id`的帐户链接 |
| `relationships.manager.data` | 资源标识符对象 | 返回与`type=user`及其`id`的管理器链接 |

这是响应字段清单，不允许在用户创建期间提交所有这些值。 在[终结点6](#endpoint-6)中使用记录的创建输入，并将单独记录的用户API用于其他用户管理任务。

### 从何处获取每个标识符

| 本指南中使用的值 | 从何处获取 | 使用方式 |
| --- | --- | --- |
| 源配置文件ID，如`22001` | `GET /externalProfiles` ->每个`data[].id`或`POST /externalProfiles` -> `data.id` | 成员调用的配置文件详细信息/PATCH路径和源配置文件 |
| 目标配置文件ID，如`22002` | 相同的配置文件列表或目标配置文件的创建响应；请向`GET /externalProfiles/{id}`确认 | 移动的`targetEPId`查询值 |
| 成员用户ID，如`74002` | `GET /externalProfiles/{id}/users` ->每个`data[].id`或成员创建 — > `data.id` | `{userId}`移动路径和`GET /users/{id}`查找 |
| Profile-manager用户ID，如`74001` | 配置文件的用户列表或授权用户响应的`relationships.manager.data.id` | 单独的用户查找；标识正确的经理电子邮件，而不是创建覆盖 |
| 帐户ID，如`1001` | 授权用户响应 — > `relationships.account.data.id` | 匹配包含的帐户资源；它不是这七个端点的输入参数 |
| 现有`userUniqueId` | 已授权`GET /users/{id}` -> `data.attributes.userUniqueId` | 身份协调；从不将其替换为数字`data.id` |
| 新学习者的`userUniqueId` | 负责新学习者已批准唯一值的身份系统 | 在目标帐户需要它时提供；新用户没有要查找的现有ALM用户ID |
| 经理的更改电子邮件 | 现有活动成员的返回`attributes.email`；如果需要，请使用授权的`GET /users/{id}` | 仅在检查成员资格和配置文件状态后提供`managerEmail` |

存储ID与返回的字符串完全相同。 不要从注册URL派生用户ID、从电子邮件构造ID、拆分不相关的资源ID或将访问密钥与配置文件ID混淆。 这些操作不使用课程、学习路径、认证、模块或课程注册ID。

## 端点1

**GET/externalProfiles**

列出经过身份验证的管理员帐户的外部注册配置文件。 在更改之前，使用此操作可发现配置文件ID并检查注册设置。

| 访问或行为 | 值 |
| --- | --- |
| 学习者上下文 | 不支持 |
| 管理员OAuth授予 | `admin:read` |
| 端点特定速率 | 未列出数字管理费率 |
| 请求正文 | 无 |
| 成功 | `200`；`externalProfile`资源的`data`数组 |
| 分页 | 偏移；默认偏移`0`，限制`10` |
| 排序 | 配置文件名称升序；不支持的`sort`查询参数 |
| 包括 | 无相关资源扩展 |

### 参数

| 参数 | 位置 | 必填项 | 默认和接受的输入 |
| --- | --- | --- | --- |
| `page[offset]` | 查询 | 否 | `0`；非负整数 |
| `page[limit]` | 查询 | 否 | `10`；使用正值（最多为`100`，不含`include`） |

不需要帐户ID参数：经过身份验证的上下文确定帐户。 此操作中不存在受支持的`ids`、`page[cursor]`、name-search或请求控制的排序输入。

### 请求不包含

```http
GET https://learningmanager.adobe.com/primeapi/v2/externalProfiles?page[offset]=0&page[limit]=10
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### 缩写响应

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/externalProfiles?page[offset]=0&page[limit]=10"
  },
  "data": [
    {
      "id": "22001",
      "type": "externalProfile",
      "attributes": {
        "name": "Partner Academy",
        "managerEmail": "casey.chen@example.com",
        "seatLimit": 50,
        "enrollmentCount": 0,
        "expiry": "2028-12-31T18:29:59.000Z",
        "enabled": false,
        "paused": false,
        "allowedDomains": ["@example.com"],
        "verifyEmail": true,
        "gamificationEnabled": false
      }
    }
  ]
}
```

复制`data[].id`，以便稍后读取、PATCH、成员列表或源/目标移动配置文件。 将`enrollmentCount`读取为活动用户计数，而不是所有状态成员导出的大小。 即使此示例中省略了任何返回的访问密钥和注册URL，仍将其视为敏感访问密钥。

### 分页、错误和警告

返回后按照`links.next`进行操作，同时保持相同的请求上下文。 空的帐户配置文件列表是有效结果。 不要使用页序或偏移作为同步检查点。

负偏移量、无效的数目格式和过多的页面限制会产生输入错误；超过接受的上限的页面会产生标题为`Page limit exceeded`的`400`。 未经授权的角色生成标题为`Unauthorized Access`的`401`。 使用[错误疑难解答](#troubleshoot-errors)部分可以按顺序执行解决方案步骤。

如果缺少预期的配置文件，请首先确认帐户和令牌上下文，然后要求管理员检查&#x200B;**用户>外部**。 更改为学习者令牌或添加`include=users`不会将配置文件列表设置为学习者或成员列表API。

## 端点2

**POST/externalProfiles**

创建外部注册个人资料并获取其个人资料ID和生成的注册URL。 这不会创建经理作为用户或注册任何人加入学习内容。

| 访问或行为 | 值 |
| --- | --- |
| 学习者上下文 | 不支持 |
| 管理员OAuth授予 | `admin:write` |
| 端点特定速率 | 未列出数字管理费率 |
| 请求正文 | 具有外部`data`的必需JSON对象 |
| 成功 | `200`；一个`externalProfile`资源 |
| 分页，排序，包括 | 不适用；没有相关资源扩展 |

### 要替换的先决条件和值

1. 集成管理员向`admin:write`提供批准的管理员上下文令牌。
2. 管理员检查&#x200B;**“用户”>“外部”**&#x200B;中是否有具有预期名称的现有配置文件，并查看请求的席位分配。 帐户中的配置文件名称必须不同。
3. 选择经审批的经理电子邮件和域设置。 在创建用户档案时，经理电子邮件不必标识已创建的学习者；创建此用户档案不会创建该学习者。
4. 将示例名称、电子邮件、域、有效期、名额计数和可选设置替换为预期的测试值。 名称必须适合25个字符，并且到期日期必须在支持的范围内。
5. 此示例显式创建了一个&#x200B;**禁用的**&#x200B;配置文件，以便在启用它之前可以检查其设置。 如果忽略`enabled`，则新配置文件默认为`true`。

### 请求字段

| 字段 | 必填项 | 输入规则 |
| --- | --- | --- |
| `data.type` | 是 | 文字`externalProfile` |
| `data.attributes.name` | 是 | 非空字符串，最多25个字符 |
| `data.attributes.managerEmail` | 是 | 有效的电子邮件字符串 |
| `data.attributes.expiry` | 是 | 未来时间戳严格在`2032-12-31T18:29:59.999Z`之前 |
| `data.attributes.seatLimit` | 是 | 从`1`到`99998`的积分JSON编号 |
| `data.attributes.enabled` | 否 | 布尔值；默认`true` |
| `data.attributes.allowedDomains` | 否 | 已批准的域后缀字符串数组；不存在/空表示没有域限制 |
| `data.attributes.verifyEmail` | 否 | 布尔值；默认`false` |
| `data.attributes.gamificationEnabled` | 否 | 布尔值；默认`false` |
| `data.attributes.loginRequired` | 否 | 自动删除期（天）；请参阅第6部分中的警告。 除非想要自动删除，否则请省略 |
| `data.attributes.imageUrl` | 否 | 现有的已批准个人资料 — 图像参考（使用时）；不是图像上传 |

不要将`data.id`、`enrollmentCount`、`accessKey`或`url`作为创建设置发送。 配置文件不会暂停；创建后，根据需要在PATCH中应用暂停。

### 方法和路径

```http
POST https://learningmanager.adobe.com/primeapi/v2/externalProfiles
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

### json请求正文

```json
{
  "data": {
    "type": "externalProfile",
    "attributes": {
      "name": "Partner Academy",
      "managerEmail": "casey.chen@example.com",
      "expiry": "2028-12-31T18:29:59.000Z",
      "seatLimit": 50,
      "enabled": false,
      "allowedDomains": ["@example.com"],
      "verifyEmail": true,
      "gamificationEnabled": false
    }
  }
}
```

### 缩写响应

下面的键和URL是故意不可用的示例值。 仅在批准的注册工作流中使用实际返回值。

```json
{
  "data": {
    "id": "22001",
    "type": "externalProfile",
    "attributes": {
      "name": "Partner Academy",
      "managerEmail": "casey.chen@example.com",
      "expiry": "2028-12-31T18:29:59.000Z",
      "seatLimit": 50,
      "enabled": false,
      "accessKey": "example-access-key-not-valid",
      "url": "https://learningmanager.adobe.com/eplogin?groupid=22001&accesskey=example-access-key-not-valid"
    }
  }
}
```

### 确认结果

1. 记录返回的`data.id`；不要从名称或注册URL计算它。
2. 使用该ID和`admin:read`令牌调用`GET /externalProfiles/{id}`。 确认姓名、经理电子邮件、到期、席位、启用状态、域列表、验证设置和不活动期。
3. 在&#x200B;**管理员>用户>外部**&#x200B;中，检查新配置文件及其设置。 在有意更改启用状态之前，该示例将一直保持禁用状态。
4. 仅在准备好注册时，才可通过支持的PATCH或管理员UI启用它。 请先检查返回的/当前的URL，然后再将其与批准的受众共享。

### 错误和注意事项

缺少必需的属性生成标题为`Field Missing`的`400`；详细信息标识缺少的字段。 无效的属性类型生成`Field Type incorrect`。 姓名/电子邮件/日期验证、配置文件名称重复以及帐户席位分配检查可以拒绝请求。 与简单地接受任何正数相比，整数席位的范围更窄。

分析请求字段后，将通过名称、经理电子邮件、到期日和名额限制来验证提供的四个值。 修复所有必需值；不要使应用程序依赖于多个缺失字段错误的顺序。 请参阅[错误疑难解答](#troubleshoot-errors)部分。

启用配置文件可以触发通知配置文件管理器。 如果响应被中断，请在创建另一个记录之前读取配置文件列表并匹配所需的记录。 在超时后不要自动重播配置文件创建。

## 端点3

**GET/externalProfiles/{id}**

检索一个外部注册配置文件的设置。 在PATCH之前、共享注册URL之前和选择移动目标之前使用此调用。

| 访问或行为 | 值 |
| --- | --- |
| 学习者上下文 | 不支持 |
| 管理员OAuth授予 | `admin:read` |
| 端点特定速率 | 未列出数字管理费率 |
| 请求正文 | 无 |
| 成功 | `200`；一个`externalProfile`资源 |
| 分页，排序，包括 | 不适用；没有相关资源扩展 |

### 参数

| 参数 | 位置 | 必填项 | 输入和源 |
| --- | --- | --- | --- |
| `id` | 路径 | 是 | `GET /externalProfiles` -> `data[].id`或配置文件创建日期 — > `data.id`中的数值配置文件ID |

### 请求不包含

```http
GET https://learningmanager.adobe.com/primeapi/v2/externalProfiles/22001
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### 缩写响应

```json
{
  "data": {
    "id": "22001",
    "type": "externalProfile",
    "attributes": {
      "name": "Partner Academy",
      "managerEmail": "casey.chen@example.com",
      "seatLimit": 50,
      "enrollmentCount": 0,
      "expiry": "2028-12-31T18:29:59.000Z",
      "enabled": false,
      "paused": false,
      "allowedDomains": ["@example.com"],
      "verifyEmail": true,
      "gamificationEnabled": false
    }
  }
}
```

### 如何使用结果

读取`data.attributes`，而不是`data.relationships.manager`或通用`model`键。 配置文件管理器由电子邮件属性表示；成员列表是一个单独的终结点。

在PATCH之前保留当前图像URL（如果存在）和当前`loginRequired`值。 Inspect `enabled`、`paused`和`expiry`分别：启用的值不会取消暂停或过期的注册日期。

### 错误和注意事项

非数字配置文件ID生成标题为`Incorrect field value`的`400`。 不存在的数字ID （例如`GET /externalProfiles/{id}`上的）生成具有泛型标题`An internal error occurred`的HTTP `404`；没有专用的未找到标题。 未经授权的角色生成标题为`Unauthorized Access`的`401`。 如果无法检索提供的ID，请使用帐户的配置文件列表重新发现配置文件，并让管理员检查&#x200B;**“用户”>“外部”**。

来自`GET /externalProfiles/{id}/users`的空响应不会替换此存在/设置检查。 可以在缩短的响应中忽略可选属性和链接；不要从`managerEmail`推断出经理用户ID或从不相关的用户头像推断出图像设置。

## 端点4

**PATCH/externalProfiles/{id}**

更新配置文件的注册设置，包括其启用/暂停状态、名额、到期、允许的域、验证、不活动设置、图像引用或符合条件的配置文件管理器。

| 访问或行为 | 值 |
| --- | --- |
| 学习者上下文 | 不支持 |
| 管理员OAuth授予 | `admin:write` |
| 端点特定速率 | 未列出数字管理费率 |
| 请求正文 | 具有`data.id`、`data.type`和预期属性的必需JSON对象 |
| 成功 | `200`；一个`externalProfile`资源 |
| 分页，排序，包括 | 不适用；没有相关资源扩展 |

**在PATCH之前读取：**&#x200B;忽略`imageUrl`可以删除现有图像，包括其存储的图像资源。 省略`loginRequired`将清除非活动设置。 在必须保留当前值时将当前值复制到请求中。 其他字段在[配置文件PATCH保留规则](#profile-patch-preservation-rules)部分中具有单独的保留规则。

### 参数和身体标识符

| 参数或字段 | 位置 | 必填项 | 输入和源 |
| --- | --- | --- | --- |
| `id` | 路径 | 是 | 配置文件列表或创建响应中的数字配置文件ID |
| `data.id` | JSON身体 | 是 | 与路径相同的配置文件ID，作为字符串 |
| `data.type` | JSON身体 | 是 | 文字`externalProfile` |
| `data.attributes` | JSON身体 | 是，表示设置发生更改 | 预期设置，必要时保留图像/非活动状态值 |

此JSON正文没有仅查询替换。 使用第6节中允许的属性和字段特定规则，而不是复制整个GET响应。

### 要替换的先决条件和值

1. 获取`admin:write`进行更改，获取`admin:read`进行前/后检查。
2. 读取`GET /externalProfiles/22001`，将`22001`替换为预期测试配置文件返回的ID。 保留当前设置并与管理员一起查看影响。
3. 此第一个正文针对在终结点2 **中创建的**&#x200B;无映像测试配置文件，该测试配置文件没有非活动时间段。 它会重命名并启用该配置文件。 正文忽略`loginRequired`，因此对于此配置文件，自动删除处于关闭状态。
4. 对于任何其他配置文件，请慎重地替换名称和设置。 如果它有图像，请添加`imageUrl`及其确切的当前返回URL以保留它。 如果它有一个非活动期间，请添加具有确切当前值的`loginRequired`以保留它；省略它可清除该期间。
5. 启用或禁用现有的已填充个人资料可以更改学习者状态。 在更改`enabled`之前，请管理员审阅&#x200B;**“用户”>“外部”>“已使用的名额”**。

### 方法和路径

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/externalProfiles/22001
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

### json请求正文

```json
{
  "data": {
    "id": "22001",
    "type": "externalProfile",
    "attributes": {
      "name": "Partner Academy East",
      "enabled": true
    }
  }
}
```

### 缩写响应

```json
{
  "data": {
    "id": "22001",
    "type": "externalProfile",
    "attributes": {
      "name": "Partner Academy East",
      "managerEmail": "casey.chen@example.com",
      "seatLimit": 50,
      "expiry": "2028-12-31T18:29:59.000Z",
      "enabled": true
    }
  }
}
```

更新响应可以忽略未提供的属性，即使存储的设置保持不变。 再次阅读配置文件以确认所有设置，包括图像、域限制、验证、暂停状态和当前活动用户计数。

### 更改配置文件管理器

如果启用了配置文件，并且建议的经理是该配置文件的现有活动成员，则支持经理电子邮件更改。 新的任意电子邮件是不够的。

1. 使用`GET /externalProfiles/22001/users?filter.userStates=ACTIVE`标识建议的经理。 如有必要，请使用返回的用户ID从授权的`GET /users/{id}`获取电子邮件。
2. 通过&#x200B;**“用户”>“外部”>“使用的名额”**&#x200B;中的“管理员”，确认目标个人资料和符合条件的学习者。 请使用无需引入报告周期的经帐户批准的更改。
3. 下一篇文章再次假定测试配置文件没有图像且没有非活动期。 将虚拟电子邮件替换为现有活动成员的实际电子邮件。 如果配置文件具有非活动期间，请添加`loginRequired`及其确切的当前值；省略它可清除期间。

方法和路径： `PATCH https://learningmanager.adobe.com/primeapi/v2/externalProfiles/22001`。 所需的OAuth授权： `admin:write`；保留上面显示的JSON标头。

```json
{
  "data": {
    "id": "22001",
    "type": "externalProfile",
    "attributes": {
      "managerEmail": "morgan.patel@example.com"
    }
  }
}
```

然后，GET配置文件以确认`managerEmail`。 通过授权用户API查找读取受影响的用户以确认报告关系，并让管理员检查成员详细信息。

**重要提示：**&#x200B;经理更改可以在以后的访问密钥、名称、到期或名额验证失败之前生效。 在可行的情况下，将经理更改与不相关的更改分开。 更新任何失败或中断的管理器后，重新读取配置文件再重试。

### 确认结果

1. 将相同的配置文件IDGET为`admin:read`，并将每个预期设置与之前的状态进行比较。
2. 确认您打算保留的设置仍然存在，特别是`imageUrl`和`loginRequired`。
3. 对于已启用状态的更改，请管理员检查配置文件中的学习者状态。 对于经理变更，请检查经理电子邮件和受影响的报告关系。
4. 在向受众开放注册之前，根据需要查看当前的注册URL和通知。

### 错误、验证顺序和警告

路径必须是数字，正文ID必须标识同一配置文件，并且任何提供的名称、经理电子邮件、有效期限或名额值都必须满足其验证规则。 提供的非空`accessKey`必须等于现有项；省略或空的值将保留它。 此操作无法旋转密钥。 将`enrollmentCount`作为写入设置忽略。

在分析和匹配配置文件后，经理验证/更改发生在访问密钥、名称、到期和名额限制验证之前。 因此，不能将以后的输入错误视为管理器更改的回滚。

常用`400`详细信息包括`Incorrect id supplied in the body`、`accessKey can not be updated`和`Given Email does not belong to a valid user for the given external profile`。 禁用的配置文件、无效的经理成员资格或报告周期条件可以拒绝经理变更。 使用[错误故障诊断](#troubleshoot-errors)部分可了解特定于错误的步骤和所有权。

使用`paused`进行暂停/继续注册设置。 延长有效期限本身不会重新激活停课学习者；单独查看已启用状态和会员结果。 重命名已填充的配置文件也会影响其链接的配置文件/组信息，因此请与管理员协调更改。

## 端点5

**GET/externalProfiles/{id}/users**

列出与一个外部注册个人资料关联的用户。 将返回的用户ID用于授权用户详细信息读取或移动到另一个配置文件。 此端点列出平台用户，而不是其课程注册。

| 访问或行为 | 值 |
| --- | --- |
| 学习者上下文 | 不受支持，包括外部学习者请求自己的个人资料 |
| 管理员OAuth授予 | `admin:read` |
| 端点特定速率 | 未列出数字管理费率 |
| 请求正文 | 无 |
| 成功 | `200`；`user`资源的`data`数组 |
| 分页 | 偏移；默认偏移`0`，限制`10` |
| 排序 | 没有支持的`sort`查询参数；不依赖于稳定的成员顺序 |
| 包括 | 无相关资源扩展 |

### 参数

| 参数 | 位置 | 必填项 | 默认和输入 |
| --- | --- | --- | --- |
| `id` | 路径 | 是 | 配置文件列表或创建响应中的配置文件ID |
| `page[offset]` | 查询 | 否 | `0`；非负整数 |
| `page[limit]` | 查询 | 否 | `10`；使用正值（最多为`100`，不含`include`） |
| `filter.userStates` | 查询 | 否 | 用逗号分隔`ACTIVE`、`DELETED`、`SUSPENDED`；省略这三个选项时，将全部选中 |

使用准确的大写状态值。 不要假定默认值为仅限活动用户。 不支持`ids`筛选器或光标输入。

### 不含包含或状态过滤器的清理请求

```http
GET https://learningmanager.adobe.com/primeapi/v2/externalProfiles/22001/users?page[offset]=0&page[limit]=10
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

此呼叫可以返回活动、已删除和暂停的用户。

### 仅活动请求

```http
GET https://learningmanager.adobe.com/primeapi/v2/externalProfiles/22001/users?filter.userStates=ACTIVE&page[offset]=0&page[limit]=10
Authorization: Bearer <admin-read-token>
```

### 活动用户和挂起用户

```http
GET https://learningmanager.adobe.com/primeapi/v2/externalProfiles/22001/users?filter.userStates=ACTIVE,SUSPENDED&page[offset]=0&page[limit]=10
Authorization: Bearer <admin-read-token>
```

### 缩写响应

此示例中的管理器链接假定相应的profile-manager用户已存在。

```json
{
  "data": [
    {
      "id": "74002",
      "type": "user",
      "attributes": {
        "name": "Jordan Lee",
        "email": "jordan.lee@example.com",
        "userType": "External",
        "state": "ACTIVE"
      },
      "relationships": {
        "account": {
          "data": {"id": "1001", "type": "account"}
        },
        "manager": {
          "data": {"id": "74001", "type": "user"}
        }
      }
    }
  ]
}
```

将每个`data[].id`读取为ALM用户ID。 `relationships.manager.data`只是链接，不是管理器的完整记录。 要检索相关信息，请使用[相关资源中显示的授权用户API查找，并包括演练](#related-resources-and-include-walkthrough)部分；将`include=manager`添加到此个人资料 — 成员端点不会扩展它。

### 分页、错误和警告

在整个扫描过程中保留`filter.userStates`和页面大小。 如果存在，请遵循后续链接，并防止出现重复的页面。 清除用户排除可以缩短页面，并发成员资格更改可以改变结果。 将重要的成员资格检查与新的配置文件/用户读取进行协调，而不是将偏移扫描视为不可变的快照。

没有匹配成员资格的数字配置文件ID可以返回：

```json
{
  "data": []
}
```

这不能证明配置文件ID有效。 与`GET /externalProfiles/{id}`单独确认配置文件。

不正确的状态值生成标题为`Field Type incorrect`的`400`。 负偏移、数字格式错误和过大的页限制也是输入错误。 非数字配置文件ID生成`Incorrect field value`；未经授权的角色生成标题为`Unauthorized Access`的`401`。 请参阅[错误疑难解答](#troubleshoot-errors)部分。

如果意外出现学习者缺勤，请检查所选状态、每个相关页面以及要使用的配置文件。 管理员应检查&#x200B;**“用户”>“外部”>“使用的坐席”**。 不要将配置文件的仅活动`enrollmentCount`视为所有状态列表的预期大小。

## 端点6

**POST/externalProfiles/{id}/users**

在现有外部注册个人资料中创建新的外部学习者。 这不是用于通过ID附加现有用户或转换内部用户的终结点。 符合条件时，可将现有外部学习者移动到Endpoint 7。

| 访问或行为 | 值 |
| --- | --- |
| 学习者上下文 | 不支持 |
| 管理员OAuth授予 | `admin:write` |
| 端点特定速率 | 未列出数字管理费率 |
| 请求正文 | 具有外部`data`和类型`user`的必需JSON对象 |
| 成功 | `200`；一个`user`资源及其ID |
| 分页，排序，包括 | 不适用；没有相关资源扩展 |

### 要替换的先决条件和值

1. 获取`admin:write`进行创建，获取`admin:read`进行确认读取。
2. 从`GET /externalProfiles`或配置文件创建获取配置文件ID，然后GET该配置文件。 它必须处于启用状态、未暂停状态、未过期状态，并且只能容纳新的活跃学习者。
3. 管理员检查&#x200B;**“用户”>“外部”**、**“使用的名额”**、允许的域和验证设置。 确认帐户可用于创建用户。
4. 使用尚未在帐户中注册的新批准电子邮件地址。 在将电子邮件冲突视为新的注册问题之前，请检查现有的内部、外部和已删除用户记录。
5. 确认帐户的唯一标识符要求。 仅在帐户不需要`userUniqueId`时使用最小正文；否则请使用下面的唯一标识符变体。
6. 将`22001`、示例名称、电子邮件和任何提供的唯一标识符替换为批准的测试值。 该名称已裁切，不能为空或仅为空格。

配置文件决定经理工作流程。 使用经理电子邮件创建配置文件不会创建该经理的用户记录。 对于已填充的经理关系，请首先确保目标经理的用户存在于该配置文件中。

### 参数和正文字段

| 参数或字段 | 位置 | 必填项 | 输入规则 |
| --- | --- | --- | --- |
| `id` | 路径 | 是 | 配置文件读取或创建中的现有数值配置文件ID |
| `data.type` | JSON身体 | 是 | 文字`user` |
| `data.attributes.name` | JSON身体 | 是 | 非空白的学习者姓名 |
| `data.attributes.email` | JSON身体 | 是 | 有效、未使用、已批准的电子邮件地址 |
| `data.attributes.userType` | JSON身体 | 否 | 如果提供，则确切为`EXTERNAL`；省略时默认为`EXTERNAL` |
| `data.attributes.state` | JSON身体 | 否 | 如果提供，则确切为`ACTIVE`；省略时默认为`ACTIVE` |
| `data.attributes.userUniqueId` | JSON身体 | 条件 | 在帐户需要时才需要；使用批准的唯一标识值 |

不要发送`data.id`、`attributes.manager`或经理关系覆盖。 请勿将角色、进度、点数或其他响应字段作为假定可写集复制到请求中。 这些示例有意使用记录的注册输入。

### 方法和路径

```http
POST https://learningmanager.adobe.com/primeapi/v2/externalProfiles/22001/users
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

### 最小JSON正文

当帐户不需要单独的用户唯一标识符时，请使用此表单。

```json
{
  "data": {
    "type": "user",
    "attributes": {
      "name": "Jordan Lee",
      "email": "jordan.lee@example.com",
      "userType": "EXTERNAL",
      "state": "ACTIVE"
    }
  }
}
```

### 需要用户唯一标识符时的JSON正文

方法和路径仍为`POST https://learningmanager.adobe.com/primeapi/v2/externalProfiles/22001/users`，具有`admin:write`和相同的JSON标头。 将虚拟标识符替换为学习者身份系统拥有的唯一值。 这是用于同一创建的替代正文，而不是在最小正文之后发送的第二个请求。

```json
{
  "data": {
    "type": "user",
    "attributes": {
      "name": "Jordan Lee",
      "email": "jordan.lee@example.com",
      "userType": "EXTERNAL",
      "state": "ACTIVE",
      "userUniqueId": "11111111-2222-4333-8444-555555555555"
    }
  }
}
```

如果帐户的唯一标识符功能处于关闭状态，则会将提供的`userUniqueId`作为创建输入忽略。 无需发送即可启用该帐户功能。 该功能处于打开状态时，必须更正缺失、空白或重复的值，才能成功创建。

### 缩写响应

此示例假定经理的用户`74001`已存在于配置文件中。 读取实际返回的ID；请勿重复使用这些虚拟ID。

```json
{
  "data": {
    "id": "74002",
    "type": "user",
    "attributes": {
      "name": "Jordan Lee",
      "email": "jordan.lee@example.com",
      "userType": "External",
      "state": "ACTIVE"
    },
    "relationships": {
      "account": {
        "data": {"id": "1001", "type": "account"}
      },
      "manager": {
        "data": {"id": "74001", "type": "user"}
      }
    }
  }
}
```

请求使用大写`EXTERNAL`；返回的显示值可以是`External`。 使用所需的请求值，而不是将显示值复制回创建主体。

### 确认结果

1. 将返回的`data.id`存储为新的ALM用户ID。 不要用`userUniqueId`替换它。
2. 读取配置文件的成员列表，在检查新的活动成员资格时选择`filter.userStates=ACTIVE`，并查找返回的ID。
3. 对返回的ID使用授权的`GET /users/{id}`检查标识、状态和管理器链接。 如果提供了需要帐户的唯一标识符，请确认其返回值。
4. 管理员检查&#x200B;**“用户”>“外部”>“已使用的坐席”**。 查看已配置的验证/通知工作流程；创建无法证明学习者的电子邮件验证、登录或完成的注册交互。

### 验证顺序和错误

检查请求的必填字段、禁止的用户ID/经理输入、允许的填充/状态、非空白的名称和有效的电子邮件。 然后进行注册检查，检查配置文件存在、帐户可用性、启用状态、暂停状态、容量、到期时间、电子邮件有效性/唯一性、唯一标识符唯一性、允许的域以及帐户所需的唯一标识符。

返回的错误信息示例包括`UserID should not be populated while creating the object.`、`UserType should be EXTERNAL only.`、`UserState should be ACTIVE only.`、`UUID is missing`和`User with this email-id is already registered`。 相同的`email-id provided is invalid`措辞既可以标识不允许的域，也可以标识电子邮件格式问题。 在[排除错误](#troubleshoot-errors)部分中使用有序检查。

创建操作包括用户后续更新。 更新失败后，可能会导致学习者无法创建。 出现超时或错误后，在重试之前检查成员列表和匹配的用户。 请勿仅为了禁止重复电子邮件响应而创建第二个身份或更改现有人员的电子邮件。

## 端点7

**POST/externalProfiles/{id}/users/{userId}**

将现有外部学习者从源外部注册配置文件移至目标帐户中的另一个配置文件。 这不是创建用户、在ALM帐户之间传输标识或移动课程注册记录的请求。

| 访问或行为 | 值 |
| --- | --- |
| 学习者上下文 | 不支持 |
| 管理员OAuth授予 | `admin:write` |
| 端点特定速率 | 未列出数字管理费率 |
| 请求正文 | **无正文** |
| 成功 | `201 Created`；无响应正文 |
| 分页，排序，包括 | 不适用；没有相关资源扩展 |

### 要替换的先决条件和值

1. 从`GET /externalProfiles`获取源和目标配置文件ID。 通过`GET /externalProfiles/{id}`在预期帐户中确认每个帐户。
2. 从源配置文件的成员列表中获取学习者的用户ID，而不是从猜测的ID、电子邮件或用户职务/配置文件值中获取。
3. 确认学习者属于源配置文件，而不是其配置文件管理器。 源配置文件标识和目标配置文件ID必须不同。
4. 管理员在&#x200B;**“用户”>“外部”>“已用名额”**&#x200B;中查看目标配置文件的名额分配和活动/挂起用户。 活动目标用户和已挂起目标用户都计算移动所检查的容量。
5. 查看目标启用状态和预期的管理员/配置文件更改。 移至禁用的配置文件后，会将移动的学习者设置为`SUSPENDED`；启用的目标会将学习者设置为`ACTIVE`。
6. 将源`22001`、用户`74002`和目标`22002`替换为返回的ID。 每个请求使用一个学习者。

### 参数

| 参数 | 位置 | 必填项 | 输入和源 |
| --- | --- | --- | --- |
| `id` | 路径 | 是 | 配置文件列表或创建响应中的源配置文件ID |
| `userId` | 路径 | 是 | 来自该源配置文件的成员列表或用户的创建响应的数字ALM用户ID |
| `targetEPId` | 查询 | 是 | 与配置文件列表或目标创建响应不同的目标配置文件ID |

### 请求：无正文

```http
POST https://learningmanager.adobe.com/primeapi/v2/externalProfiles/22001/users/74002?targetEPId=22002
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
```

不发送JSON正文、`userIds`数组或替换`targetEPId`属性。 目标属于查询字符串。

### 成功响应

```http
HTTP/1.1 201 Created
```

没有要分析的响应资源。 客户端必须处理此空成功，且没有JSON分析错误。

### 确认结果

1. 使用预期的用户状态和所有相关页面阅读源成员列表和目标成员列表。 确认返回的用户ID不再是源的成员，并存在于目标中。
2. 使用已授权的`GET /users/74002`替换虚拟ID以检查学习者状态和经理链接。
3. 让管理员确认通过&#x200B;**“用户”>“外部”>“已使用的坐席”**&#x200B;为目标配置文件移动。
4. 查看通知和任何报告/配置文件/组更改。 用户的`profile`属性不是成员ID，可以保留独立编辑的职务值；不要单独使用该字符串作为移动证明。

### 错误和注意事项

缺少`targetEPId`会产生标题为`Missing Parameter`的`400`。 源/目标值相等生成标题为`Incorrect field value`、详细名称为`External profile ids can't be same.`的`400`。 非数字源/目标值会产生输入错误；格式不正确的用户ID可能产生常规输入错误响应。

源配置文件之外的用户、缺少的配置文件、源配置文件管理器或目标容量不足都可以拒绝移动。 有关相应的检查和所有者，请参阅[错误故障诊断](#troubleshoot-errors)部分。

移动不是无害的目录标签更新：学习者状态、报告关系、默认配置文件/组值和通知可以更改。 如果响应中断，请在再次发送移动之前检查会员资格和用户。

## 相关资源并包括演练

### 包括按操作和角色提供的支持

七个注册配置文件操作不展开`include`。 外部个人资料没有要扩展的关系。 具有用户链接的成员响应不添加对成员终结点或其创建操作的支持。

| 操作 | 学习者上下文 | 管理员包括支持 | 获取相关信息的支持方式 |
| --- | --- | --- | --- |
| `GET /externalProfiles` | 不支持 | 无扩展 | 读取配置文件属性；为用户使用单独的成员终结点 |
| `POST /externalProfiles` | 不支持 | 无扩展 | 读回返回的配置文件ID |
| `GET /externalProfiles/{id}` | 不支持 | 无扩展 | 读取配置文件设置并使用单独的成员/用户API读取 |
| `PATCH /externalProfiles/{id}` | 不支持 | 无扩展 | 单独GET更新的配置文件和受影响的用户 |
| `GET /externalProfiles/{id}/users` | 不支持 | 无扩展 | 在授权用户详细信息请求中使用每个返回的用户ID |
| `POST /externalProfiles/{id}/users` | 不支持 | 无扩展 | 在授权用户详细信息请求中使用返回的`data.id` |
| `POST /externalProfiles/{id}/users/{userId}` | 不支持 | 无扩展；空成功 | 分别阅读会员资格和移动的用户 |

不要将`include=users`、`include=manager`或嵌套配置文件路径附加到这些操作以作为检索复合响应的方式。 API引用中模型的一般存在不会更改端点支持。

### 精确的JSON键

| 信息 | 检查键 |
| --- | --- |
| 有关详细信息/创建/更新响应的主要配置文件 | `data`，带有`data.type = externalProfile` |
| 列表中的配置文件 | `data[]`中的每个对象 |
| 个人资料设置 | `data.attributes`或`data[index].attributes` |
| 配置文件管理员电子邮件 | `data.attributes.managerEmail`；它不是用户标识符关系 |
| 个人资料成员列表中的用户 | `data[]`中的每个对象，包含`type = user` |
| 新创建的学习者 | `data`，带有`data.type = user` |
| 学习者经理标识符 | `data.relationships.manager.data`，或每个列表项上的等效路径 |
| 学习者帐户标识符 | `data.relationships.account.data`，或每个列表项上的等效路径 |
| 支持的用户API提供的扩展资源包括 | 顶级`included[]`，与`type`和`id`匹配 |

链接对象（如`{"type":"user","id":"74001"}`）不是完整的管理器记录。 缺少的链接不是创建链接的权限，并且在这些系列终结点上缺少的`included`数组是正常的。

### 从profile-member调用开始

```http
GET https://learningmanager.adobe.com/primeapi/v2/externalProfiles/22001/users?filter.userStates=ACTIVE&page[limit]=10
Authorization: Bearer <admin-read-token>
```

读取每个成员的`id`。 当存在时，经理链接位于`data[index].relationships.manager.data`、不在`attributes.manager`并且不在通用`model`字段中。

以下扩展示例使用&#x200B;**单独的用户API**，而不是注册配置文件终结点。 他们使用已授权的`admin:read`上下文。 用户详细信息还具有单独授权的学习者读取操作，但其可见性规则无法使配置文件成员端点可供学习者访问。

### 阅读用户，不包含

使用成员列表或创建返回的用户ID：

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/74002
Authorization: Bearer <admin-read-token>
```

```json
{
  "data": {
    "id": "74002",
    "type": "user",
    "attributes": {"name": "Jordan Lee"},
    "relationships": {
      "account": {
        "data": {"id": "1001", "type": "account"}
      },
      "manager": {
        "data": {"id": "74001", "type": "user"}
      }
    }
  }
}
```

此干净响应提供链接，而不是整个管理器的属性。 使用相同的用户/帐户上下文执行下一步。

### 添加一个受支持的用户API关系

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/74002?include=manager
Authorization: Bearer <admin-read-token>
```

```json
{
  "data": {
    "id": "74002",
    "type": "user",
    "attributes": {"name": "Jordan Lee"},
    "relationships": {
      "manager": {
        "data": {"id": "74001", "type": "user"}
      }
    }
  },
  "included": [
    {
      "id": "74001",
      "type": "user",
      "attributes": {
        "name": "Casey Chen",
        "email": "casey.chen@example.com"
      }
    }
  ]
}
```

1. 读取`data.relationships.manager.data.type`和`.id`。
2. 在`included[]`中查找同时具有&#x200B;**&#x200B;** `type = user`和`id = 74001`的对象。 数组位置不是关系。
3. 读取匹配对象的`attributes.name`并允许`attributes.email`。 不要查找链接对象内的管理器属性。
4. 如果完全相关的对象不可用，则以未解析的方式处理链接。 请勿伪造其姓名、电子邮件或帐户会员资格。

### 添加另一个关系或嵌套的用户API路径

要通过该支持端点请求用户的帐户，请执行以下操作：

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/74002?include=manager,account
Authorization: Bearer <admin-read-token>
```

单独解析帐户链接：将`relationships.account.data.type = account`及其返回的ID （如`1001`）与具有该ID、类型为`account`的`included[]`对象匹配。 不要仅按ID匹配，或者期望帐户对象位于管理器对象内。

如果返回的经理本身具有授权经理关系，则可以扩展用户API路径：

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/74002?include=manager,manager.manager
Authorization: Bearer <admin-read-token>
```

第二个经理ID来自第一个经理自己的`relationships.manager.data`；它不是从`74001`中计算的。 所有扩展的资源都保留在平面顶层`included[]`阵列中。 未返回父经理时停止；有效的包含路径不会创建报告关系或覆盖权限。

在路径中使用关系名称：逗号表示另一请求的路径；点表示遵循下一关系。 `data.relationships.manager`、`manager.attributes.name`和`included.manager`是JSON导航表达式，不包括路径。

### 固定资源类型和缺失数据

这些配置文件/成员根没有多态性`model`关系。 `externalProfile`是配置文件类型；成员是`user`；用户的管理器链接是`user`；其帐户链接是`account`。 请勿从其他API系列复制`include=model`、`modelType`或学习对象包含链。

缺勤、空、空链接、未解析的相关资源以及不存在的主对象是不同的情况。 支持用户API的权限和字段可见性仍然适用。 请求相关数据不是公开公开个人数据的授权，也不是电子邮件验证、学习者登录、课程完成或所获成绩的证明。

## 排除错误

### 同时阅读HTTP状态和错误信息

输入验证响应可以使用顶级`status`、`title`和`source.info`，例如：

```json
{
  "status": "BAD_REQUEST",
  "title": "Incorrect field value",
  "source": {
    "info": "seatLimit must be greater than 0"
  }
}
```

此示例的HTTP状态为`400`。 JSON `status`值不能代替检查HTTP状态。 并非每个错误都填充了详细信息`code`或`errorId`；不需要固定的`meta.error`封套或使用内部样式错误名作为通用响应代码。 将令牌、个人数据、注册链接和诊断详细信息保留在共享日志之外。

这些表区分了本地输入错误、注册错误和其他配置文件/移动故障。 业务规则拒绝可以使用`500`或`412`，而不仅仅是`400`。 不要自动重放写入，因为状态看起来像服务器错误。

对于任何失败的写入，首先要确定预期更改是否已发生。 这对于用户创建、配置文件管理器更改和移动尤其重要。

### 请求和授权错误

| HTTP和标题 | 详细信息或条件 | 适用于 | 有序故障排除和所有者 |
| --- | --- | --- | --- |
| `401` / `Unauthorized Access` | 调用方没有所需的管理员上下文 | 所有七个操作 | &#x200B;1. 开发人员：确认帐户区域和令牌上下文。 2.集成管理员：检查&#x200B;**应用程序**&#x200B;和所需的管理员OAuth授权；获取正确的令牌。 3.不要尝试通过作者角色或单独更改&#x200B;**选择角色**&#x200B;来解决此问题。 |
| `400` / `Missing Parameter` | 缺少必需的查询参数`targetEPId` | 移动 | &#x200B;1. 开发人员：使用配置文件列表中的目标ID将`targetEPId`放入查询字符串。 2.删除尝试的JSON正文替代项。 3.管理员/作者UI没有任何更改修正了缺失的查询参数。 |
| `400` / `Data object missing` | 外部`data`对象不存在 | JSON正文写入 | &#x200B;1. 开发人员：使用终结点的完整`data`包装器。 2.保留正确的`data.type`和必需属性。 3.此格式错误不需要管理员/作者UI更改。 |
| `400` / `Field Missing` | 详细信息标识缺少的必填字段，如`name`、`email`、`expiry`、`seatLimit`或PATCH`id` | JSON正文写入 | &#x200B;1. 开发人员：使用此特定操作的必填字段表。 2.添加每个具有正确JSON类型的必填字段。 3.管理员/作者UI的任何更改均不会替换缺失的请求字段。 |
| `400` / `Field Type incorrect` | 属性具有错误的JSON类型 | JSON正文写入 | &#x200B;1. 开发人员：对整数字段使用数字，对Booleans使用true/false。 2.仅在字段表指定数组/对象的位置使用数组/对象。 3.管理员/作者UI的任何更改均无法更正引用的数字或格式错误的字段类型。 |
| `400` / `Field Type incorrect` | 详细信息标识`filter.userStates`及其允许的值 | 成员列表 | &#x200B;1. 开发人员：仅发送大写字母`ACTIVE`、`DELETED`或`SUSPENDED`，根据需要使用逗号分隔。 2.忽略筛选器以请求所有三个状态。 3.管理员：仅使用&#x200B;**“用户”>“外部”>“使用的坐席”**&#x200B;确认预期的学习者状态，而不更改查询语法。 |
| `400` / `Bad request. Check url, params and headers` | 负值分页输入 | 这两个列表 | &#x200B;1. 开发人员：将`page[offset]`设置为零或正整数并使用正扫描页面大小。 2.在扫描时保留相同的过滤器/页面大小。 3.无管理员/作者UI设置会覆盖分页输入验证。 |
| `400` / `Page limit exceeded` | 详细信息是适用的CAP、不含`include`的`100`或含有非空`include`的`10` | 这两个列表 | &#x200B;1. 开发人员：以`page[limit]=10`开头。 2.删除`include`，这将不会展开这些端点。 3.对于不包含列表请求，最多使用`100`；不需要管理员/作者UI覆盖。 |
| `400` / `Incorrect field value` | 提供的配置文件/源/目标ID未通过数字ID检查 | 用户档案详细信息/PATCH/成员呼叫和移动 | &#x200B;1. 开发人员：将该值替换为准确返回的配置文件`data.id`。 2.管理员：如果不正确地选择了ID，则在&#x200B;**用户>外部**&#x200B;中确认要使用的配置文件。 3.不要从名称、访问密钥或用户ID派生它。 |
| `400` / `Invalid format supplied for attributes/body, please check your input payload` | 无法读取JSON正文 | JSON正文写入 | &#x200B;1. 开发人员：检查有效的JSON语法、对象结构和所需的内容类型。 2.使用一个完整的正文示例，而不是将替代文本串联在一起。 3.管理员/作者UI没有任何更改修复了无效的JSON。 |
| `400` / `Unsupported Media Types` | 请求/响应内容类型协商失败 | 具有不兼容标头的请求 | &#x200B;1. 开发人员：使用第4节中的“接受”标题。 2.对于JSON正文写入，也使用演示的内容类型。 3.请勿通过更改帐户或作者设置来修复标题。 |
| `400` / `Method Not Supported` | 请求的路径不支持该方法 | 方法/路径组合不正确 | &#x200B;1. 开发人员：使用七种精确方法/路径组合之一。 2.请勿推断公共DELETE或个人资料 — 用户详细信息GET。 3.管理员：当支持的UI任务超出此API系列时，请使用该任务。 |
| `400` / `Generic Error. Check your input.` | 无效数字转换、错误的正文形状或另一个通用请求失败 | 输入格式不正确的请求 | &#x200B;1. 开发人员：将请求减少到记录的路径/查询/正文形状，并用返回值替换ID。 2.验证数字类型和`data.type`；在重试写入之前读取目标。 3.没有用于修复格式错误的输入的常规管理员/作者UI开关。 |

对于缺失或过期的令牌，集成管理员应使用支持的应用程序/令牌工作流程。 不要假定每个身份验证失败都具有与上述角色检查示例相同的JSON正文。

### 配置文件值验证

这些行包括创建配置文件和PATCH配置文件期间检查的值。 在PATCH中，`name`、`managerEmail`和`expiry`的省略字符串或空字符串保留当前值；下面的空字符串行描述创建，而不是清除这些PATCH字段的方法。 将保留确切的返回消息措辞，包括数字席位消息中的拼写。

| HTTP和标题 | 确切的详细信息或条件 | 有序故障排除和所有者 |
| --- | --- | --- |
| `400` / `Bad request. Check url, params and headers` | `profile name can not be left empty` | &#x200B;1. 开发人员：提供一个有意义的已修剪名称。 2.管理员：在&#x200B;**用户>外部**&#x200B;中确认所需的配置文件名称。 |
| `400` / `Bad request. Check url, params and headers` | `Maximum number of characters allowed in the profile name is 25` | &#x200B;1. 开发人员：将提供的名称缩短为最多25个字符。 2.管理员：在重新提交之前，批准该名称并检查&#x200B;**用户>外部**&#x200B;是否存在副本。 |
| `400` / `Bad request. Check url, params and headers` | `manager email id can not be left empty` | &#x200B;1. 开发人员：提供预期的非空电子邮件。 2.管理员：检查&#x200B;**用户>外部**&#x200B;中的配置文件管理员电子邮件；如需更改，请选择合格的现有活动成员。 |
| `400` / `Bad request. Check url, params and headers` | `Email id provided is not correct` | &#x200B;1. 开发人员：更正电子邮件语法并删除意外的空格。 2.管理员：在配置文件设置中确认要发送给经理的电子邮件；作者无法覆盖电子邮件语法。 |
| `400` / `Incorrect field value` | `Only ISO-8601 date format is allowed e.g. (2032-12-31T18:29:59.999Z)` | &#x200B;1. 开发人员：以演示的时间戳形式（如`2028-12-31T18:29:59.000Z`）发送实际日期。 2.管理员：在外部配置文件设置中批准预期的过期。 |
| `400` / `Bad request. Check url, params and headers` | `Selected Date must be greater than the present date.` | &#x200B;1. 开发人员：将提供的到期日替换为将来值。 2.管理员：在&#x200B;**用户>外部**&#x200B;中查看配置文件的注册窗口。 |
| `400` / `Bad request. Check url, params and headers` | `Selected Date can not be greater than 2032-12-31T18:29:59.999Z` | &#x200B;1. 开发人员：请严格在该时间戳之前选择一个值；平等性也会被拒绝。 2.管理员：在配置文件设置中支持的窗口内批准到期。 |
| `400` / `Incorrect field value` | `seatLimit must be a valid numeber` | &#x200B;1. 开发人员：使用允许范围内的积分JSON编号；负值也将使此检查失败。 2.管理员：在&#x200B;**用户>外部**&#x200B;中确认预期的分配。 |
| `400` / `Incorrect field value` | `seatLimit must be greater than 0` | &#x200B;1. 开发人员：将零替换为从`1`到`99998`的批准值。 2.管理员：查看个人资料名额和&#x200B;**已使用的名额**。 |
| `400` / `Incorrect field value` | `seatLimit must be less than 99999` | &#x200B;1. 开发人员：最多使用`99998`。 2.管理员：在批准更改之前，复查分配和任何帐户级别的能力约束。 |
| `400` / `Bad request. Check url, params and headers` | `id can not be left empty` | &#x200B;1. 开发人员：使用list/create返回的确切非空白配置文件ID。 2.管理员：在&#x200B;**用户>外部**&#x200B;中确认预期记录；请勿替换配置文件名称。 |
| `400` / `Creation failed. Check inputs.` | 创建配置文件时未返回预期的已创建资源 | &#x200B;1. 开发人员：在重放之前，请针对预期名称重新阅读帐户的配置文件列表。 2.管理员：检查&#x200B;**用户>外部**&#x200B;和创建设置。 3.使用密文请求/状态信息升级反复出现的故障。 |

在席位特定的数值检查之前，可以将格式不正确的数值JSON值拒绝为`Field Type incorrect`。 在值检查之前，可以将缺少的必需创建值拒绝为`Field Missing`。 每个无效输入不只依赖一条消息。

### 外部用户创建错误

以下注册消息适用于`POST /externalProfiles/{id}/users`。 请勿将其状态/消息映射不分青红皂白地应用于配置文件PATCH或移动。

| HTTP和标题 | 确切的详细信息或条件 | 有序故障排除和所有者 |
| --- | --- | --- |
| `400` / `Field Unexpected` | `UserID should not be populated while creating the object.` | &#x200B;1. 开发人员：删除`data.id`；此调用将创建新用户。 2.对于现有外部用户，请从源成员列表中获取其ID，并在适当时使用移动工作流程。 3.管理员：在&#x200B;**“用户”>“外部”>“已用名额”**&#x200B;中确认源成员资格。 |
| `400` / `Field Unexpected` | `Manager details should not be populated while creating the object.` | &#x200B;1. 开发人员：删除`attributes.manager`，并且不发送经理关系覆盖。 2.管理员：检查外部个人资料的经理电子邮件和会员资格；如果需要，请使用符合条件的个人资料经理更改工作流程。 |
| `400` / `Incorrect field value` | `UserType should be EXTERNAL only.` | &#x200B;1. 开发人员：使用确切的`EXTERNAL`，或者省略该字段以使用其默认值。 2.管理员：确认这是&#x200B;**用户>外部**&#x200B;下的外部注册任务，不是内部用户创建任务。 |
| `400` / `Incorrect field value` | `UserState should be ACTIVE only.` | &#x200B;1. 开发人员：使用`ACTIVE`或省略状态。 2.管理员：对于其他状态，使用支持的用户生命周期控件；此创建字段不是状态管理旁路。 |
| `400` / `Incorrect field value` | `User name cannot be set to empty or only spaces.` | &#x200B;1. 开发人员：提供批准的非空白学习者姓名。 2.没有管理员/作者UI权限更改会修复空请求值。 |
| `400` / `Incorrect field value` | `Email of the user is invalid.` | &#x200B;1. 开发人员：更正电子邮件语法和意外的空格。 2.管理员：确认预期身份；作者设置无法覆盖电子邮件验证。 |
| `400` / `Incorrect field value` | `User uuid cannot be set to empty or only spaces.` | &#x200B;1. 开发人员和身份所有者：使用预期的非空白唯一值。 2.管理员：在重试之前，确认帐户身份要求以及目标学习者/个人资料。 |
| `400` / `Bad request. Check url, params and headers` | `UUID is missing` | &#x200B;1. 开发人员：使用唯一标识符的正文变体和标识系统的批准值。 2.管理员：确认目标帐户的唯一标识符要求和预期外部个人资料。 3.不要发明数字式ALM用户ID，或禁用身份要求以重复使用示例正文。 |
| `400` / `Bad request. Check url, params and headers` | `User with this email-id is already registered` | &#x200B;1. 开发人员：在相关的授权用户/会员结果中搜索现有身份。 2.管理员：检查&#x200B;**用户>外部**、**用户>内部**&#x200B;和&#x200B;**用户>用户清理**（如果适用）。 3.使用已批准的现有用户、移动或恢复流程；不要自动重命名真实人员的电子邮件。 |
| `400` / `Bad request. Check url, params and headers` | `User is already registered` | &#x200B;1. 开发人员和身份所有者：检查提供的唯一标识符是否已属于某个用户。 2.管理员：检查目标学习者和帐户，而不是创建第二个身份。 3.在重试之前协调以前中断的创建。 |
| `400` / `Bad request. Check url, params and headers` | `email-id provided is invalid` | &#x200B;1. 开发人员：检查电子邮件格式。 2.管理员：检查&#x200B;**用户>外部>配置文件设置>高级设置**&#x200B;和允许的域列表。 3.使用批准的域或有意更正配置文件限制；措辞可能表示语法错误或不允许的域。 |
| `400` / `Bad request. Check url, params and headers` | `External profile id is invalid` | &#x200B;1. 开发人员：使用`GET /externalProfiles`重新发现配置文件并GET返回的ID。 2.管理员：确认目标帐户中&#x200B;**用户>外部**&#x200B;下的配置文件。 |
| `400` / `Bad request. Check url, params and headers` | `Given external profile is disabled` | &#x200B;1. 开发人员：在重新提交之前阅读`enabled`。 2.管理员：在&#x200B;**用户>外部**&#x200B;中检查配置文件状态，仅在获得批准时启用。 3.不要替换用户正文中的`state=ACTIVE`以覆盖已禁用的配置文件。 |
| `400` / `Bad request. Check url, params and headers` | `Given external profile is paused` | &#x200B;1. 开发人员：读取配置文件的暂停状态。 2.管理员：检查&#x200B;**“用户”>“外部”>“操作”>“恢复**”，仅在符合预期的情况下恢复注册。 3.保持启用状态和暂停状态为单独的检查。 |
| `400` / `Bad request. Check url, params and headers` | `External profile is expired` | &#x200B;1. 开发人员：GET配置文件并检查到期和当前状态。 2.管理员：批准&#x200B;**用户>外部**&#x200B;中的任何扩展。 3.单独审查停用/暂停的结果；单独延长日期不会重新激活用户。 |
| `400` / `Bad request. Check url, params and headers` | `Seat limit for the given external profile is exceeded` | &#x200B;1. 开发人员：将活动数量与配置文件名额限制进行比较。 2.管理员：检查&#x200B;**“用户”>“外部”>“使用的坐席”**&#x200B;并批准容量或其他预期配置文件。 3.请勿重复重试创建以争得席位。 |
| `400` / `Bad request. Check url, params and headers` | `Account is locked` | &#x200B;1. 开发人员：确认预期帐户并停止重复创建用户。 2.管理员：确认帐户可用性，并在帐户访问需要帮助时与Adobe支持部门协调。 3.没有作者设置或JSON字段可解锁帐户。 |

电子邮件验证是一个单独的工作流程，不是通过重新提交用户创建来绕过的错误。 需要验证时，管理员应检查配置的设置，学习者应遵循批准的验证通知。

### 配置文件PATCH和移动失败

| HTTP和标题 | 详细信息或条件 | 适用于 | 有序故障排除和所有者 |
| --- | --- | --- | --- |
| `400` / `Bad request. Check url, params and headers` | `Incorrect id supplied in the body` | PATCH | &#x200B;1. 开发人员：使用当前GET结果，使`data.id`等于路径配置文件ID。 2.管理员：在新的写入操作之前，在&#x200B;**“用户”>“外部”**&#x200B;中确认要使用的配置文件。 |
| `400` / `Bad request. Check url, params and headers` | `accessKey can not be updated` | PATCH | &#x200B;1. 开发人员：从更改中删除访问密钥，或者保留确切的当前密钥（如果包含）。 2.管理员：检查现有的注册URL；此操作不提供密钥轮换。 |
| `400` / `Bad request. Check url, params and headers` | `Given Email does not belong to a valid user for the given external profile` | 经理变更 | &#x200B;1. 开发人员：获取该配置文件的活跃成员，并使用目标成员的电子邮件。 2.管理员：通过&#x200B;**用户>外部>已用名额**&#x200B;确认会员资格和配置文件状态。 3.在经理变更时，不要使用新的任意电子邮件。 |
| `400` / `Bad request. Check url, params and headers` | 报告的详细信息可以读取`User with email id morgan.patel@example.com has a cyclic dependency and hence managerEmail can not be updated`；此电子邮件具有说明性 | 经理变更 | &#x200B;1. 开发人员：在请求失败后重新读取配置文件以建立当前管理器。 2.管理员：检查提议的管理人员和报告关系；选择不带周期的有效安排。 3.保留已更正请求上的图像/非活动设置。 |
| `400` / `An internal error occurred` | 相关经理处理期间拒绝经理更改 | 经理变更 | &#x200B;1. 开发人员：请再次GET配置文件，然后重试。 2.管理员：确认已启用该功能，并且提议的经理是活跃成员；在学习者详细信息中检查报告关系。 3.使用已标记为密文的操作信息升级反复出现的故障。 |
| `400` / `Bad request. Check url, params and headers` | `Updation failed` | PATCH | &#x200B;1. 开发人员：读取当前配置文件设置并将它们与预期更改进行比较。 2.管理员：在&#x200B;**用户>外部**&#x200B;中检查同一配置文件和受影响的成员。 3.不要假定经理相关工作已回滚。 |
| `400` / `Incorrect field value` | `External profile ids can't be same.` | 移动 | &#x200B;1. 开发人员：使用配置文件列表中不同的源和目标ID。 2.管理员：在&#x200B;**用户>外部**&#x200B;中确认预期的目标配置文件。 |
| `400` / `Bad request. Check url, params and headers` | 用户不属于提供的源配置文件 | 移动 | &#x200B;1. 开发人员：使用返回的用户ID检查当前源成员列表和目标成员列表。 2.管理员：通过&#x200B;**“用户”>“外部”>“使用的坐席”**&#x200B;确认学习者的当前个人资料。 3.如果之前移动已完成，请勿针对旧源重放该移动。 |
| `412` / `An internal error occurred` | 选定的学习者为源配置文件管理器 | 移动 | &#x200B;1. 开发人员：停止移动，并从配置文件/成员数据中识别当前经理。 2.管理员：如果需要稍后移动，请先使用批准的经理重新分配工作流。 3.在单独进行任何移动之前，请重新检查会员资格和容量。 |
| `500` / `An internal error occurred` | 在创建或更新配置文件时，配置文件名称重复 | 配置文件创建/PATCH | &#x200B;1. 开发人员：重新读取配置文件列表以协调先前的任何尝试。 2.管理员：检查&#x200B;**用户>外部**&#x200B;中的名称，并选择已批准的非重复名称。 3.请勿重复重放与临时错误重试相同的写入。 |
| `500` / `An internal error occurred` | 创建用户档案超出了帐户的名额分配检查 | 创建配置文件 | &#x200B;1. 开发人员：保留预期的分配，并停止自动重试。 2.管理员：复查现有配置文件分配和帐户能力。 3.仅在获得批准的情况下调整或寻求帐户支持；不要猜测支持帐户上限是否更高。 |
| `500` / `An internal error occurred` | 正在进行其他个人资料更新时，将阻止个人资料已启用状态更新 | PATCH | &#x200B;1. 开发人员：GET当前配置文件并协调请求的状态。 2.管理员：检查&#x200B;**用户>外部**&#x200B;中的配置文件和正在进行的活动。 3.仅在解决正在进行的更改并确认预期状态后重试。 |
| `500` / `An internal error occurred` | 目标配置文件的移动容量不足 | 移动 | &#x200B;1. 开发人员：GET目标，并通过成员列表统计其活动用户及挂起用户。 2.管理员：检查目标&#x200B;**已用名额**&#x200B;和名额分配。 3.批准容量或其他目标，然后重新检查源成员资格，然后再重新提交。 |
| `500` / `An internal error occurred` | 移动期间找不到目标配置文件 | 移动 | &#x200B;1. 开发人员：重新发现并GET目标帐户中的两个配置文件ID。 2.管理员：在&#x200B;**“用户”>“外部”**&#x200B;下确认目标。 3.请勿替换其他帐户的配置文件ID，或盲目重试旧目标。 |

一般标题不能确定唯一的原因。 上面的行提供了检查适用操作的条件，而不是仅从其标题诊断每`500`的方法。 在联系支持部门时保留实际的HTTP状态和批准的请求信息。 作者无法覆盖配置文件会员资格、经理限制、帐户容量或OAuth访问权限。

### 验证失败后的结果

| 操作失败或中断 | 有序恢复 |
| --- | --- |
| 创建配置文件 | &#x200B;1. 开发人员：阅读所需记录的配置文件列表。 2.管理员：确认&#x200B;**用户>外部**&#x200B;中的名称/设置。 3.只有在确定尚未创建预期的配置文件之后才重新创建。 |
| 配置文件PATCH | &#x200B;1. 开发人员：GET配置文件并比较预期设置和保留设置。 2.管理员：检查经理和学习者状态效果。 3.仅提交未完成的已批准更改，保留图像/非活动值。 |
| 创建用户 | &#x200B;1. 开发人员：检查配置文件成员和任何匹配的现有用户。 2.管理员：检查外部/内部/已删除用户的记录（如果适用）。 3.继续执行已批准的现有用户流程，而不是自动创建另一个身份。 |
| 用户移动 | &#x200B;1. 开发人员：阅读会员资格和用户。 2.管理员：确认当前个人资料和学习者状态。 3.仅当用户保留在来源中并且仍满足所有移动条件时重试。 |

## 重要使用说明

- **个人资料不是学习者。** 创建学习者将准备注册设置和URL；它不会创建经理作为用户或分配学习内容。
- **已启用和暂停是分开的。** 当省略`enabled`但启动时未暂停时，新配置文件默认为启用。 创建后根据需要在PATCH中暂停。
- **到期可能影响现有用户。** 过期的配置文件处理可以禁用配置文件并挂起其用户。 请勿使用到期作为仅注册影响的承诺。
- **到期延期未重新激活。** 延长日期后，Inspect处于启用状态且用户状态受到影响。
- **PATCH不保留所有省略的字段。** 保留`imageUrl`和`loginRequired`，因为它们必须保留。
- **经理更改可能早于以后的错误。** 在失败的PATCH后重新读取；以后的验证拒绝不会建立回滚。
- **计数有不同的目的。** `enrollmentCount`是活动用户；默认成员资格包括三种状态；移动容量计数为活动用户和挂起用户。
- **空成员列表不是存在性检查。** 通过配置文件的详细信息端点确认该配置文件。
- **使用返回的ID。** 用户的职务/个人资料字符串、UUID、注册密钥和ALM数字用户ID不可互换。
- **此处不提供包含扩展。** 相关用户信息属于单独授权的用户API读取。
- **读/写权限是单独的授权。** 让集成管理员提供确认所需的读取权限，而不仅仅是提交更改所需的写入权限。
- **成功无法证明学习者活动。** 创建用户不会建立已验证的电子邮件、成功登录、课程注册、学习进度或完成。

## 构建常见工作流程

### 准备新的合作伙伴注册配置文件

1. 管理员可批准受众、经理电子邮件、名额分配、注册窗口、允许的域和验证设置。
2. 集成将列出现有配置文件并检查预期的名称。
3. 使用终结点2创建配置文件。 当批准的工作流调用已禁用的设置阶段时，请使用显式`enabled=false`。
4. 存储`data.id`并GET新配置文件。 确认实际的默认值/设置；不依赖仅创建暂停值。
5. 在允许或以其他方式更新配置文件的PATCH中保留当前映像/不活动设置。
6. 管理员确认&#x200B;**用户>外部**&#x200B;设置，并仅与目标受众共享当前返回的注册URL。

### 创建个人资料管理器和其他外部学习者

1. 读取已启用、未暂停、未过期的配置文件及其容量。
2. 如果经理电子邮件在该配置文件中还没有用户，请完成该身份已获批准的注册/用户创建工作流程。 仅创建配置文件不会创建管理器。
3. 对于每个新学习者，请获取批准的身份值和帐户要求的唯一标识符。
4. 提交一个成员创建请求，其类型为`user`，无用户ID，无经理覆盖。
5. 存储返回的ALM `data.id`，确认成员资格和用户状态，并通过授权用户API读取检查管理器链接。
6. 按照配置的验证和通知工作流程进行操作。 请勿重新提交创建来应对不完整的验证交互。

### 将学习者移动到其他合作伙伴配置文件

1. 从帐户的配置文件列表中发现源和目标ID。 GET两个配置文件。
2. 从源成员列表中搜索学习者ID。 确认学习者不是其经理。
3. 根据目标容量查看目标活动会员资格和已挂起会员资格，以及预期的启用状态效果。
4. 发送带有`targetEPId`（无正文）的仅查询移动POST。
5. 接受空`201`响应并验证成员资格和用户的当前状态/报告详细信息。
6. 在响应中断后，请在重试之前执行这些读取。 管理员通过&#x200B;**已用名额**&#x200B;确认最终个人资料。

### 暂停注册而不更改整个配置文件的启用状态

1. GET配置文件并保留其图像URL和不活动期间。
2. 管理员批准在外部注册工作流程中暂停或继续。
3. 将预期的`paused`值与保留的设置PATCH。 请保持`enabled`不变，除非需要单独更改状态。
4. GET配置文件以确认`paused`、`enabled`、图像和不活动设置。

暂停注册与禁用可暂停学习者的已填充个人资料不同。

### 续订即将过期或已过期的配置文件

1. GET配置文件并检查到期、启用状态、图像、不活动设置和活动/挂起的成员。
2. 管理员仅在允许的范围内批准将来的到期日。
3. PATCH批准日期，同时保留必须保留的设置。
4. 再次GET配置文件。 分别查看已启用状态和学习者状态；扩展本身不会重新激活已暂停的用户。
5. 有意做出任何单独的、批准的允许状态更改，然后检查成员结果和通知。

### 更改配置文件管理器

1. 确认个人资料已启用并通过其成员列表发现活跃成员。
2. 从相应的返回用户记录中获取建议经理的电子邮件。
3. 管理员审查成员资格和报告关系。
4. 提交重点经理电子邮件PATCH，并保留映像/不活动设置。
5. GET配置文件和受影响的用户以确认更改。 在出错后执行相同的读取操作，因为管理器工作可以在另一个验证失败之前完成。

### 协调外部配置文件成员资格

1. 开始新配置文件列表扫描以查找所需帐户。 不要将已保存的偏移恢复为持久检查点。
2. 对于每个配置文件ID，使用与报告用途匹配的显式状态选择来扫描成员。
3. 每个配置文件ID应独立于每个成员的用户ID。 按资源类型和ID而不是数组顺序匹配记录。
4. 将仅活动计数与所有状态的成员资格和移动容量计算分开。
5. 使用刷新读取和管理员的&#x200B;**已用名额**&#x200B;视图重新检查已更改或异常记录。 不要将短页或空页解释为通用的删除证明。

## 准备启动

在启用生产写入之前，请向管理员和集成管理员使用此清单。

- [ ]分配的区域用于授权、引用测试和API请求。
- [ ]管理员上下文读写OAuth授权与预期操作相匹配。
- [ ]个学习者令牌未用于这七个管理端点。
- [ ]每个配置文件/用户ID均来自目标帐户支持的响应。
- [ ]示例电子邮件、唯一标识符、ID、日期和设置已替换为批准值。
- [ ]个人资料创建具有适用于工作流的显式启用/验证/域设置。
- [ ]配置文件名称符合25个字符的限制，并避免名称重复。
- [ ]名额限制是从`1`到`99998`的整数，并进行适当的容量检查。
- [ ]到期日期是未来日期，并且严格位于支持的上限之前。
- [ ]PATCH在必须保留图像和不活动设置时保留它们。
- [ ]经理更改使用符合条件的现有活动配置文件成员，并且报告关系已获得批准。
- [ ]用户创建使用帐户所需的标识值，未提供任何ALM用户ID或管理器替代。
- [ ]移动审阅源成员资格、经理限制、目标活动/挂起容量和学习者状态效果。
- [ ]客户端同时处理`200`个资源响应和移动的空`201`响应。
- [ ]分页保留上下文并具有重复页面/终止保护。
- [ ]个失败的写入在重试之前与读取进行协调。
- [ ]管理员令牌、经理/成员数据、访问密钥、注册URL和诊断详细信息都受到保护。
- [ ]测试帐户工作流已在生产使用前执行了预期的设置和确认步骤。

## 常见问题解答

**外部学习者能否为其自己的个人资料调用这些API？**
数字 所有七项操作都需要获得相应的管理员上下文OAuth授权。 学习者模型列表未授予端点访问权限。

**创建配置文件是否会创建学习者或将任何人注册到课程中？**
数字 它会创建注册设置和生成的URL。 单独创建/注册学习者。 学习内容注册是不同的API工作流程。

**必须为外部用户创建提供userType？**
如果此终结点上省略，则默认为`EXTERNAL`。 如果提供，请使用准确的`EXTERNAL`。 该指南明确说明了如何让目标人口变得清晰。 `ACTIVE`是唯一受支持的创建状态。

**能否使用现有用户ID或电子邮件创建用户？**
不为此创建操作提供ALM用户ID。 现有电子邮件/唯一标识必须与已批准的现有用户工作流程保持一致。 对于其他个人资料中符合条件的外部用户，请使用移动操作，而不是创建重复标识。

**是否可以更改managerEmail？**
是，对于已启用的配置文件和同一配置文件中符合条件的现有有效成员，需遵守有效的报告关系。 失败后重新读取，因为与管理器相关的更改可能会发生在以后的验证错误之前。

**为什么小PATCH会移除图像或不活动要求？**
如果忽略这些设置，则不会自动保留它们。 首先读取配置文件，并在必须保留当前`imageUrl`和`loginRequired`值时提供它们。

**延长有效期是否会重新激活学习者？**
而不是它本身。 分别查看已启用状态和学习者状态，并有意做出任何批准的与重新激活相关的更改。

**为什么enrollmentCount与成员列表或移动容量不同？**
配置文件计数为活动用户。 成员列表默认为活动、已删除和已挂起用户。 移动的目标容量检查将计算活动用户与挂起用户的数量。

**我可以在配置文件端点上使用include=users或include=manager吗？**
这七项业务没有提供相关的资源扩展。 单独列出成员，然后使用授权的用户详细信息请求进行支持的经理/帐户扩展。

**能否在移动路径中使用userUniqueId作为userId？**
数字 使用为该用户返回的ALM数字字符串`data.id`。 帐户定义的唯一标识值是不同的字段。

**空201移动响应是否属于分析问题？**
数字 这是此移动操作的预期成功形状。 不要将其解析为JSON；通过源/目标成员读取和用户查找确认结果。

**注册访问密钥是否可以通过PATCH进行旋转？**
数字 已拒绝其他提供的`accessKey`。 使用当前生成的注册URL和支持的管理注册工作流程；不要将输入密钥视为新生成的值。

**空成员列表是否证明配置文件有效且为空？**
数字 没有匹配成员资格的数字配置文件ID可能会生成空列表。 通过配置文件详细信息端点确认存在和设置。

## 其他资源

- [Adobe Learning Manager开发人员手册](https://experienceleague.adobe.com/zh-hans/docs/learning-manager/using/integration/developer-manual)
- [添加和管理用户，包括外部注册配置文件](https://experienceleague.adobe.com/zh-hans/docs/learning-manager/using/admin/user-management/add-users-user-groups)
- [解决外部用户注册冲突](https://experienceleague.adobe.com/zh-hans/docs/learning-manager/using/knowledge-base/register-issue-external-user)
- [选择您所在地区的Swagger API参考并测试操作](#test-in-the-swagger-api-reference)

对配置文件和成员资格任务使用管理员的外部用户设置，对OAuth授权和令牌使用集成管理员的应用程序设置。 对于其他用户管理操作，请使用单独的用户API引用；不要假定这些配置文件端点继承其参数或权限。
