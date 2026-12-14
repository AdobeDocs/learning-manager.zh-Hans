---
title: Adobe Learning Manager徽章API — 开发人员指南
description: 显示学习者成就并将获得的徽章连接到您的学习体验。
product: Adobe Learning Manager
api_version: primeapi/v2
api_tag: badge
endpoint_count: 5
http_methods:
  - GET
source-git-commit: fd7dd17f95d1d3f3483c6d25455e1a6f60909474
workflow-type: tm+mt
source-wordcount: '11148'
ht-degree: 1%
---

# Adobe Learning Manager徽章API

**区域请求URL：**&#x200B;本指南中的请求示例使用美国地区。 确认您帐户的区域，并使用相应的区域请求URL。 这些示例是在美国地区账户中测试的，没有在其他地区单独测试。

**适用于本指南中每个操作的响应和限制**

- **格式错误。** API错误响应包含HTTP状态、英文版`title`以及包含详细信息的`source.info`消息。 仅针对“对象不存在”错误返回`code`字段。 状态与`title`匹配。
- **意外失败。** 意外的服务器端失败返回标题为`Generic Error. Check your input.`的HTTP 400
- **访问令牌被拒绝。** 具有无效、过期或作用域不足访问令牌的请求在达到API之前被具有HTTP 401和标题`Execution Error`的授权服务拒绝。
- **请求过多。** API引用中显示的请求速率是信息标签。 强制执行率由Adobe Learning Manager配置，并且可能因帐户、应用程序或用户而异。 没有自身速率的操作可以为每个用户和HTTP方法共享一个请求预算。 超过该限制的请求被拒绝，HTTP 429和正文`{"message":"429 Too many requests"}`不遵循上述错误格式。 响应包括`Retry-After` （等待的秒数）、`x-rate-limit` （配置的速率）和`x-burst` （配置的突发）。 等待`Retry-After`，然后使用较低的并发性更慢地重试。

**本指南中使用的错误名称。** 本指南使用大写错误名称时，请在响应中查找匹配的`title`。 一些错误没有英文文本，并且返回大写名称本身作为标题（例如`FORBIDDEN`）。

| 本指南中使用的名称 | `title`在响应中 |
| --- | --- |
| `UNAUTHORIZED_ACCESS` | `Unauthorized Access` (HTTP 401) |
| `USER_MISMATCH` | `User mismatch` |
| `OBJECT_DOESNT_EXIST` | `Object doesn't exist` （也作为`code`返回） |
| `PAGE_LIMIT_OVER_MAX` | `Page limit exceeded` |
| `INCORRECT_FIELD_VALUE` | `Incorrect field value` |
| `FIELD_TYPE_INCORRECT` | `Field Type incorrect` |
| `BAD_REQUEST` | `Bad request. Check url, params and headers` |
| `ERROR_INTERNAL`, `ERROR_OTHER` | `An internal error occurred` |
| `MODEL_PATH_DOESNT_EXIST` | `Model path doesn't exist` |
| `TOO_LONG_MODEL_PATH` | `Model path too long` |

将学习者取得的成就融入到您创建的体验中。 Adobe Learning Manager徽章API可帮助您显示徽章收藏集、显示已获得的凭据并将成就信息连接到学习门户、Talent平台或报告工具。

使用本指南可了解徽章设置、选择正确的学习者或管理员API、阅读与`include`相关的信息以及解决常见问题。 本指南中的五个端点可检索徽章信息；徽章的创建和配置是在Adobe Learning Manager中进行管理的。

**开始之前：**&#x200B;注册您的应用程序，获取具有所需权限的访问令牌，并将此API主机用于您的帐户区域。

[打开您的帐户区域的Swagger API引用](#test-in-the-swagger-api-reference)。

## 目录

1. [什么是徽章功能，由谁设置](#what-is-the-badges-feature-and-who-sets-it-up)
2. [学习者可以在其中查看UI徽章](#where-do-the-learners-see-badges-on-the-ui)
3. [徽章API系列：概述](#the-badge-api-family-overview)
4. [每个端点使用的通用约定](#common-conventions-used-by-every-endpoint)
5. [参考：对象字段表](#reference-object-field-tables)
6. [端点1：GET/徽章](#endpoint-1-get-badges)
7. [终结点2： /badges/{id}GET](#get-badges)
8. [终结点3：GET/users/{userId}/userBadges](#get-user-badges)
9. [终结点4：GET/users/{userId}/userBadges/{id}](#get-users-userbadges)
10. [终结点5：GET/users/{userId}/learningObjects/{loId}/userBadges](#get-users-learning-objects)
11. [为什么徽章没有POST/PATCH](#why-there-is-no-postpatch-for-badges)
12. [管理范围与学习者范围：实际区别](#admin-scope-vs-learner-scope-whats-actually-different)
13. [重要使用说明](#important-usage-notes)
14. [比较UI和API结果](#compare-the-ui-and-api-results)
15. [构建徽章体验](#build-badge-experiences)
16. [将徽章与学习数据关联](#connect-badges-with-learning-data)
17. [解决常见问题](#resolve-common-issues)
18. [常见问题解答](#faq)

有关准确的JSON密钥和清理调用扩展步骤，请参阅[使用include检索相关信息](#use-include-to-retrieve-related-information)。

## 快速参考

| # | 方法 | 路径 | 资源 | 目的 | 学习者令牌 | 管理员令牌 | `include` | `ids` | 分页 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | GET | `https://learningmanager.adobe.com/primeapi/v2/badges` | `badge` | 列出徽章目录 | ✅ | ✅ | ❌ | ✅ （最多10个） | 偏移 |
| 2 | GET | `https://learningmanager.adobe.com/primeapi/v2/badges/{id}` | `badge` | 获取一个徽章定义 | ✅ | ✅ | ❌ | — | — |
| 3 | GET | `https://learningmanager.adobe.com/primeapi/v2/users/{userId}/userBadges` | `userBadge` | 列出用户的徽章记录（存在`dateAchieved`时获得） | 仅✅自己 | ✅任何用户 | ✅ | ✅ （最多10个） | 学习者：偏移；管理员：光标 |
| 4 | GET | `https://learningmanager.adobe.com/primeapi/v2/users/{userId}/userBadges/{id}` | `userBadge` | 获取一个徽章记录（存在`dateAchieved`时获得） | 仅✅自己 | ✅任何用户 | ✅ | — | — |
| 5 | GET | `https://learningmanager.adobe.com/primeapi/v2/users/{userId}/learningObjects/{loId}/userBadges` | `userBadge` | 一个用户和一个学习对象的徽章记录（存在`dateAchieved`时获得） | ❌ | ✅任何用户 | ✅ | ❌ | 管理员：光标 |

**密钥限制：**&#x200B;默认页面大小&#x200B;**10** （未使用`include`时，某些列表最多接受100页；任何具有`include`的请求限制为10页） · `ids`最大&#x200B;**10** ·每个`include`路径最大&#x200B;**7**&#x200B;个点分隔段·验证和一些丢失记录错误返回&#x200B;**HTTP 400**；API角色失败返回&#x200B;**HTTP 401**，其他状态可能发生并检查状态可用的错误字段。

## 什么是徽章功能，由谁设置？

Adobe Learning Manager (ALM)中的&#x200B;**徽章**&#x200B;是一种小型、可共享的数字凭据（图标加名称），旨在向学习者授予成就认可。 徽章和证书是ALM的&#x200B;**成就**&#x200B;之一。

徽章定义由&#x200B;**管理员**&#x200B;配置 — 学习者不得配置，也不得通过此公共API配置。

### 管理员工作流程

1. **创建徽章。**
在管理员UI中，从左侧窗格打开&#x200B;**徽章**，并通过为徽章命名和上传图像来创建徽章。 此时，徽章作为独立对象存在于帐户的徽章目录中 — 它尚未附加到任何内容。 有关支持的图像格式和大小，请参阅Adobe Learning Manager帮助。

2. **将徽章附加到学习者可以实现的内容。** 徽章仅在链接到以下选项之一后才有意义：

   | 附加目标 | 配置位置 |
   | --- | --- |
   | **课程** | 课程实例上的&#x200B;**徽章**&#x200B;设置（例如，默认实例） |
   | **学习计划** | 编辑学习计划实例时的徽章设置 |
   | **认证** | 认证的成就设置以及证书设置 |
   | **技能级别** | 技能中的每级别（请参阅下文） |

   **技能级别：** ALM的技能功能允许管理员定义一项技能的多个熟练程度级别（例如，级别1、级别2和级别3或您自己的级别名称）。 每个级别可以附加不同的徽章，以便学习者在技能提升时可以明显跨越“徽章梯子”。

3. **停用（或复原）徽章。**
徽章的生命周期状态为&#x200B;**活动**、**已弃用**&#x200B;或&#x200B;**已删除**。 停用徽章：
   - **不**&#x200B;删除它；
   - 旨在阻止其附加到新课程、计划、认证或技能级别；
   - 学习者仍会通过API将其返回给学习者（学习者API调用会返回“活动”和“已弃用”徽章）。

   在您自己的帐户中确认退休对学习者已持有的徽章有何影响，然后再在工作流程中使用该徽章。

### 如何授予徽章

**自动**&#x200B;授予徽章。 当学习者满足基本成就（完成课程、计划或认证，或达到技能级别）时，ALM会为该学习者创建一个&#x200B;**用户徽章**&#x200B;记录。 学习者通知取决于您帐户的通知设置。 本指南不介绍用于手动颁发徽章的API操作。

### 外部徽章

徽章模型包含`externalBadgeId`和`externalBadgeProvider`两个字段，用于将ALM徽章链接到外部徽章颁发服务中的徽章模板。 当徽章连接到该服务时，会设置这些标记。 在当前实现中，这个链接是通过Credly连接器做出来的。 学习者将获得的徽章共享到Badgr backpack是一项单独的功能，不会设置这些字段。

- **Badgr共享（一个单独的功能；未反映在这些字段中）。** Badgr是第三方Open Badges平台，属于Instructure。 管理员可以在&#x200B;**“设置”>“常规”>“Badgr集成”**&#x200B;下启用集成。 然后，学习者使用&#x200B;**配置Badgr**&#x200B;将其ALM配置文件链接到个人Badgr帐户。 Badgr集成在FedRAMP帐户中不可用。
- 已获得的ALM徽章可共享到该外部Badgr“backpack”，以便在ALM外部显示和验证这些徽章。
- 这是核心功能上方的可选图层。 它&#x200B;**不**&#x200B;更改徽章在ALM中的获取方式 — 仅更改徽章在其他位置可以显示的位置。
- 本指南不包括Badgr连接本身的API；它是在ALM和Badgr用户界面中配置和使用的。
- `externalBadgeId`和`externalBadgeProvider`在API响应中可以为空，包括在启用Badgr共享时，因为Badgr共享没有设置它们。 将它们视为可选。

### 游戏是独立的

游戏点数和排行榜是一项相关但独立的功能。 用户的`gamificationEnabled`标志控制是否向他们显示点数/排行榜。 它对徽章没有&#x200B;**任何效果** — 对于游戏（点数）关闭的用户，徽章仍然显示。

## 学习者在哪里可以看到UI上的徽章？

### 学习者徽章视图

学习者可以在学习者门户的&#x200B;**我的成就**&#x200B;区域中查看其徽章。 确切的布局（显示哪些徽章以及如何将其分组）会因帐户和Adobe Learning Manager版本而异，因此请对照您自己的门户进行比较，而不是依赖固定布局。

- 学习者尚未获得的徽章显示为灰色，因此学习者可以看到有哪些可用的徽章。
- 学习者可以下载已获取的徽章：单独下载，同时以zip文件（**下载所有徽章**）或徽章记录PDF（**下载所有徽章记录**）的形式下载。
- 徽章图像下载包含符合“开放徽章”标准的徽章元数据。 Adobe Learning Manager帮助声明它不支持将开放徽章作为一种功能，因此将下载的图像视为包含元数据的可共享图片，而不是经过验证的开放徽章凭据。

### 其他表面

- **个人资料/主页横幅：**&#x200B;较小的徽章图标可能会显示在学习者的点数总数和技能级别指示器旁边。 即使禁用游戏的点数/排行榜部分，也会持续显示这些内容。
- **通知：**&#x200B;在颁发或更新徽章时，可通知学习者，具体取决于帐户的通知设置。

## 徽章API系列：概述

跨两种资源类型的五个&#x200B;**只读**&#x200B;端点：

| # | 方法和路径 | 资源 | 目的 | 谁可以称之为 |
| --- | --- | --- | --- | --- |
| 1 | `GET /badges` | `badge` | 列出帐户徽章目录中定义的每个徽章 | 管理员和学习者 |
| 2 | `GET /badges/{id}` | `badge` | 获取一个特定徽章定义的完整详细信息 | 管理员和学习者 |
| 3 | `GET /users/{userId}/userBadges` | `userBadge` | 列出特定用户实际获得的所有徽章 | 管理员（任何用户）和学习者（仅自己） |
| 4 | `GET /users/{userId}/userBadges/{id}` | `userBadge` | 获取一个特定已获得徽章记录的详细信息 | 管理员（任何用户）和学习者（仅自己） |
| 5 | `GET /users/{userId}/learningObjects/{loId}/userBadges` | `userBadge` | 列出特定用户因某项特定课程/学习计划/认证而获得的徽章 | 仅限管理员 |

### `badge`与`userBadge`

| | `badge` | `userBadge` |
| --- | --- | --- |
| **表示** | *定义* — 名称、图稿、生命周期状态 — 独立于任何人 | 特定学习者在特定日期通过特定课程/计划/认证/技能级别获得徽章的&#x200B;*事实* |
| **形状** | 平面对象（`id`、`name`、图像、`state`、外部提供程序字段） | 具有关系的对象 |
| **关系** | 无 | `badge`（定义）、`learner`（用户）、`model`（通过它获得的课程/计划/认证或技能级别） |

### Swagger API参考中的测试

打开托管Adobe Learning Manager帐户的地区的参考。 使用同一区域主机处理授权和API请求。 如果您不确定要使用哪个区域，请让您的管理员确认您帐户的登录区域。

| 帐户区域 | Swagger API参考 | API主机 |
| --- | --- | --- |
| 美国 | [打开美国Swagger API引用](https://learningmanager.adobe.com/docs/primeapi/v2/) | `https://learningmanager.adobe.com` |
| 欧盟 | [打开EU Swagger API引用](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | `https://learningmanagereu.adobe.com` |
| 亚太地区 | [打开APAC Swagger API引用](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | `https://learningmanagerapac.adobe.com` |
| 法国 | [打开France Swagger API引用](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | `https://learningmanagerfr.adobe.com` |

1. 在&#x200B;**选择角色**&#x200B;中，根据为终结点指定的选择&#x200B;**学习者**&#x200B;或&#x200B;**管理员**。 选择&#x200B;**授权**&#x200B;并登录到匹配的帐户。 在API引用中选择一个角色将更改显示的端点；它不会向您的应用程序授予附加权限。
2. 展开&#x200B;**徽章**&#x200B;并打开要测试的终结点。 输入所需的路径和查询值。
3. 选择&#x200B;**试用！** 发送请求。 您可以尝试适用于您的角色和帐户的端点。 在同一页面上检查&#x200B;**请求URL**、生成的&#x200B;**卷边**&#x200B;值以及响应状态和正文。 确认请求URL使用您帐户的地区主机。
4. 在共享任何访问令牌和个人数据之前，请将其从请求URL、滚动值或响应中删除。

本指南中的所有五个徽章端点均为`GET`请求。 仅输入路径和查询值；不发送请求正文。

## 每个端点使用的通用约定

### 媒体类型

所有请求和响应都使用JSON:API-style内容类型：

```text
application/vnd.api+json;charset=UTF-8
```

- “获取列表”响应返回多个记录；“获取一个”响应返回单个记录。
- 使用`include`，响应还会返回您请求的相关记录。

### 身份验证和范围

- 每个调用都需要有效的&#x200B;**OAuth持有者令牌**。
- 应用程序权限和令牌的登录用户决定哪些操作可用。 使用端点所需的学习者或管理员权限。
- 端点1-4需要学习者上下文中的`learner:read`或管理员上下文中的`admin:read`。 **终结点5需要`admin:read`，且对学习者不可用。**

### 速率限制

以下值是API参考中显示的比率。 它们是信息标签，而不是强制限制；请参阅本指南顶部有关请求限制的注释。

| 操作 | API参考中显示的学习者比率 | API参考中显示的管理员费率 |
| --- | --- | --- |
| `GET /badges` | 每分钟15个请求 | 未在API参考中发布 |
| `GET /badges/{id}` | 每分钟20个请求 | 未在API参考中发布 |
| `GET /users/{userId}/userBadges` | 每分钟21个请求 | 未在API参考中发布 |
| `GET /users/{userId}/userBadges/{id}` | 每分钟15个请求 | 未在API参考中发布 |
| `GET /users/{userId}/learningObjects/{loId}/userBadges` | 不可用 | 未在API参考中发布 |

按照本指南顶部所述将请求放在这些值以下并处理HTTP 429。

### 分页

| 参数 | 默认 | 备注 |
| --- | --- | --- |
| `page[offset]` | `0` | 徽章目录列表和学习者用户徽章列表。 管理员userBadges列表忽略它并使用`page[cursor]` |
| `page[limit]` | `10` | 使用10表示便携行为。 如果未使用`include`，某些列表最多可以接受100个；使用`include`，最大值为10。 在依赖较大页面之前，请在帐户上测试这些页面 |
| `page[cursor]` | — | 管理员userBadges列出端点（3和5）。 学习者端点3使用偏移。 继续使用返回的光标和相同的用户、筛选器和排序。 非数字光标将被视为列表的开始 |

仅使用返回的`page[cursor]`以继续具有相同请求上下文的当前请求序列。 它不是保证的稳定快照、保存位置供以后同步或更改馈送。 记录可以在页面时更改，因此请删除重复内容并重新检查结果；请参阅[警告9](#important-usage-notes)。 最后一页可以为空，即使是在整页之后。

### 排序

| 资源 | 排序字段 | 允许的值 | 默认 |
| --- | --- | --- | --- |
| `badge`个列表 | `name` | `name`, `-name` | `name` （升序） |
| `userBadge`个列表 | `dateAchieved` | `dateAchieved`, `-dateAchieved` | `dateAchieved` （升序 — **最早的在前**） |

> 大多数“近期成就”UI需要`sort=-dateAchieved`。

### 按ID (`ids`)筛选

- `GET /badges`和`GET /users/{userId}/userBadges`上支持。
- 在一次调用中获取已知批次的记录。
- 每次调用&#x200B;**最多10个ID**，计为逗号分隔值（再次计为重复ID）。 这是单独的批处理上限：较大的不包含页不会在一个批处理中授权更多ID。
- 提供`ids`时，不应用分页参数。
- 在`GET /users/{userId}/userBadges`，使用在URL中为用户返回的奖励ID。 学习者请求和普通管理员批处理请求会拒绝属于具有`INCORRECT_FIELD_VALUE`的另一用户的ID；管理员访问权限无权混合来自不同目标用户的奖励。

### `include`：钻取到关系中

- `userBadge`终结点上仅支持&#x200B;**&#x200B;**（平面`badge`资源没有要包含的内容）。
- 可以传递多个路径，用逗号分隔： `include=badge,learner,model`
- **每个单独的点状路径** （例如，`model.skill.levels`）最多可以有&#x200B;**7个点分隔段**。 端点适用于每个路径，而不适用于合并的`include`值。
- 从实际关系图形中选择路径。 有用的链可以超过三个段，例如`model.skill.levels.badge`或`model.skills.skillLevel.skill`；七段端点不是保证支持所有可能的链。 请参阅[使用include检索相关信息](#use-include-to-retrieve-related-information)。
- 与真实关系不匹配的任何路径都是&#x200B;**被彻底拒绝** — 检查拼写和大小写。

### 使用include来检索相关信息

>[!NOTE]
>
>示例使用示例ID和缩短的响应。 将ID替换为帐户中的值。 可用字段和相关信息取决于呼叫者的权限和帐户设置。

#### 添加包含之前要读取的JSON键

| 问题 | 单一资源响应 | 列表响应 |
| --- | --- | --- |
| 主要资源在哪里？ | **数据** | **data\[]**； data\[0]中的每个条目只是一个示例，而不是整个结果 |
| 这是什么资源？ | **data.type** | **data\[index].type** |
| 它的ID在哪里？ | **data.id** | **data\[index].id** |
| 普通字段值在哪里？ | **data.attribute** | **数据\[索引].特性** |
| 关系之间的联系在哪里？ | `data.relationships.<relationship>.data` | `data[index].relationships.<relationship>.data` |
| 哪些地方完全包括相关资源？ | 顶级&#x200B;**包含\[]** | 相同的顶级&#x200B;**包含\[]**，由所有主记录共享 |
| 徽章奖的收入模型提示在哪里？ | **data.attributes.modelType** | **data\[index].attributes.modelType** |
| 它的确切收益模型标识符在哪里？ | 返回时&#x200B;**data.relationship.model.data** | 返回时&#x200B;**data\[index].relationship.model.data** |

**模型不是通用JSON密钥。** 在徽章端点上，它仅是`userBadge`上的关系。

关系的数据可以是&#x200B;**{type，id}**&#x200B;对象、此类对象的数组或null/空。 type/id链接对象不是完全相关的对象。 返回时，通过匹配included中的&#x200B;**类型和id**&#x200B;找到其完整属性，而不是使用included\[0]。

#### 从干净的电话开始，然后有意扩展

1. 在不包含&#x200B;**的情况下调用支持的终结点**，并确认角色/帐户、主要数据类型、所需的属性以及实际返回的任何关系链接。
2. 如果所需关系不存在，不要立即得出不存在相关记录的结论。 某些默认/部分响应忽略链接。 在&#x200B;**相同角色**&#x200B;下Inspect引用中的资源模型，并确认终结点发布的包含。
3. 请求一个有效的关系名称，例如userBadge上的include=model。 保持现有过滤器、排序、页面大小和角色不变。 如果没有查询参数，请使用&#x200B;**？include=...**；如果查询字符串已存在，请使用&#x200B;**\&amp;include=...**。
4. 读取主要资源的`relationships.<name>.data`。 通过对&#x200B;**(type，id)**&#x200B;解析所包含的平面数组的每个链接，然后读取匹配资源的属性。
5. Inspect匹配资源自己的关系或其字段列表。 使用点和&#x200B;**下一个关系名称**&#x200B;扩展原始包含路径，而不是其类型、ID或属性名称。
6. 仅对您实际需要的信息重复此操作。 包括路径深度上限为七段；语法有效的路径仍然不会覆盖权限、不可用数据、端点限制或功能配置。

这些示例会明确列出父路径和较深的路径，以提高可读性。 不要依赖包含的假定顺序。 较深的复合响应保持&#x200B;**在包括的最高级别平坦**；ALM不必将完整的技能对象嵌套在完整的skillLevel对象中。

#### 路径语法：仅关系名称

| 包含值 | 解释 |
| --- | --- |
| **徽章，型号** | 来自主userBadge的两个同级关系 |
| **model.skill** | 遵循模型，然后遵循所包含的skillLevel的技能关系 |
| **data.relationships.model** | 错误： JSON响应容器键不包含 — 路径段 |
| **model.attributes.name** | 错误： name是在解析相关对象后要读取的属性 |
| **included.model** | 错误：包含的是响应容器，而不是关系 |
| **model.skillLevel** | 不是选择模型类型的方法；请使用实际返回的资源类型及其关系列表 |

逗号是指“也包括这个分隔的路径”。 点意味着“沿着这条关系链继续”。 **modelType**&#x200B;字符串是有关模型资源形状的提示；它本身不是关系或包含段。

#### 添加includes而不更改请求

添加`include`时保留原始筛选器、排序和页面大小。 更改包含路径时从第一页开始，并在阅读其余页面时保持相同的路径。

#### 缺少数据且不支持包含

- 干净响应上未包含正常键。 在干净的回应中，不存在任何关系联系，这并非一种普遍的“无关系”保证。
- 如果关系显式为null/空，则在此上下文中可能没有关联的记录。 如果存在有效链接但其完整对象缺失，请将其处理为未解析，而不是假定其属性存在。
- 加载一个包含的资源时失败，并不总是生成错误响应；`included`可以是部分响应。 在依赖结果之前，将`data`中的每个链接与`included`进行比较。
- 具有关系的模型本身无法证明&#x200B;**此终结点/角色**&#x200B;支持的包含。 首先检查端点参数表。
- 不要通过多元化类型或拆分ID来构建后续端点。 仅对返回的资源系列和允许的角色或支持的相关链接使用单独记录的详细信息API。 在将持有者令牌发送到返回的URL之前，请强制执行已批准的原点和授权策略。
- 无效关系名称会生成MODEL\_PATH\_DOESNT\_EXIST；过深的路径会生成TOO\_LONG\_MODEL\_PATH。 其他端点限制可能会因BAD\_REQUEST而失败。 Inspect实际错误字段，而不是假设每个响应都具有平面错误属性。
- Include将允许的较大页减少为正常的10记录上限。 从page\[limit]=10开始并保留正常分页；包括相关集合不证明返回的每个相关记录都没有其自身的限制。
- 这些是只读形式的演练，不是已完成学习的证明、已获得的凭据、当前资格或公开公开数据的权限。

#### 徽章端点包含支持映射

| 操作 | 包括已发布的对象 | 第一次扩展/更深的路径 | 从结果读取 |
| --- | --- | --- | --- |
| GET/徽章 | 这两个角色都不是 | 无：徽章定义没有关系 | data\[].attributes.name/imageUrl/state |
| GET/badges/{id} | 这两个角色都不是 | 无 | data.attributes.name/imageUrl/state |
| /users/{userId}/userBadgesGET | 学习者自己；管理员 | 徽章，型号；然后是适合型号的路径 | 每个数据\[].relationship.model.data；解析在included |
| /users/{userId}/userBadges/{id}GET | 学习者自己；管理员 | 徽章，型号；然后是适合型号的路径 | data.relationship.model.data；解析包含在 |
| GET/users/{userId}/learningObjects/{loId}/userBadges | 仅限管理员 | 徽章，模型；学习对象模型路径 | 每个奖项的模型链接；而不是仅配置的徽章 |

无法展开clean /badges或/badges/{id}调用，以显示谁获得了徽章：在这些操作中没有反向关系或包含参数。 对奖励数据使用允许的每用户userBadge操作。 不要在徽章定义调用中构造include=users或include=userBadges。

#### 徽章示例A：清理细节调用，不包含

使用为授权帐户返回的用户ID和奖励ID。 下一个示例显示达到技能级别获得的徽章。 某些响应会忽略关系详细信息，直到您请求为止。

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userBadges/48213_1065991_COMPETENCY_279445_1
```

```json
{
  "data": {
    "id": "48213_1065991_COMPETENCY_279445_1",
    "type": "userBadge",
    "attributes": {
      "dateAchieved": "2026-06-02T10:15:00.000Z",
      "modelType": "skillLevel"
    }
  }
}
```

读取&#x200B;**data.type = userBadge**&#x200B;和&#x200B;**data.attributes.modelType = skillLevel**。 这将告诉您预期的收益模型系列，但上面的响应包含&#x200B;**无模型标识符**。 请勿从奖励ID中提取奖励金额。 userBadge字段列表显示model为关系，因此下一个支持的步骤为include=model。

#### 徽章示例B：询问型号

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userBadges/48213_1065991_COMPETENCY_279445_1?include=model
```

```json
{
  "data": {
    "id": "48213_1065991_COMPETENCY_279445_1",
    "type": "userBadge",
    "attributes": {
      "dateAchieved": "2026-06-02T10:15:00.000Z",
      "modelType": "skillLevel"
    },
    "relationships": {
      "model": {
        "data": {
          "id": "279445_1",
          "type": "skillLevel"
        }
      }
    }
  },
  "included": [
    {
      "id": "279445_1",
      "type": "skillLevel",
      "attributes": {
        "name": "Beginner",
        "level": "1"
      }
    }
  ]
}
```

1. 读取&#x200B;**data.relationship.model.data**：{type： skillLevel，id： 279445_1}。
2. 在&#x200B;**included\[]**&#x200B;中查找类型是skillLevel、id是279445_1的条目。
3. 读取该项的&#x200B;**attributes.name** （初级）和&#x200B;**attributes.level** (“1”)。
4. skillLevel模型具有&#x200B;**技能**&#x200B;关系。 如果这种缩短型回复中没有这种链接，请在技能级别引用中确认；不应仅通过省略的链接得出技能没有父级的结论。

**不**&#x200B;读取data.attributes.model.name、included.model或data.relationship.model.attributes.name。 链接和完全相关的资源是单独的JSON结构。

#### 徽章示例C：钻取到父技能及其级别

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userBadges/48213_1065991_COMPETENCY_279445_1?include=badge,model,model.skill,model.skill.levels
```

```json
{
  "data": {
    "id": "48213_1065991_COMPETENCY_279445_1",
    "type": "userBadge",
    "attributes": {
      "dateAchieved": "2026-06-02T10:15:00.000Z",
      "modelType": "skillLevel"
    },
    "relationships": {
      "badge": {
        "data": {
          "id": "1065991",
          "type": "badge"
        }
      },
      "model": {
        "data": {
          "id": "279445_1",
          "type": "skillLevel"
        }
      }
    }
  },
  "included": [
    {
      "id": "1065991",
      "type": "badge",
      "attributes": {
        "name": "Cloud Security Fundamentals"
      }
    },
    {
      "id": "279445_1",
      "type": "skillLevel",
      "attributes": {
        "name": "Beginner",
        "level": "1"
      },
      "relationships": {
        "skill": {
          "data": {
            "id": "279445",
            "type": "skill"
          }
        }
      }
    },
    {
      "id": "279445",
      "type": "skill",
      "attributes": {
        "name": "Cloud Security"
      },
      "relationships": {
        "levels": {
          "data": [
            {
              "id": "279445_1",
              "type": "skillLevel"
            },
            {
              "id": "279445_2",
              "type": "skillLevel"
            }
          ]
        }
      }
    },
    {
      "id": "279445_2",
      "type": "skillLevel",
      "attributes": {
        "name": "Advanced",
        "level": "2"
      }
    }
  ]
}
```

完整的对象是&#x200B;**包含[]**&#x200B;中的所有同级。 按以下方式遍历：

| 步骤 | 要读取的链接键 | 在数据/包括的内容中匹配 | 然后您可以读取的值 |
| --- | --- | --- | --- |
| 授予已配置徽章 | data.relationships.badge.data | 徽章，1065991 | attributes.name |
| 已获得级别奖励 | data.relationship.model.data | skillLevel， 279445_1 | attributes.name / level |
| 与家长技能相比已习得的级别 | matched skillLevel.relationship.skill.data | 技能，279445 | attributes.name |
| 将父技能提升到相应级别 | matched skill.relationship.levels.data[] | 按类型/ID列出的每个skillLevel | 每个级别的attributes.name / level |

主要模型和技能的某个级别属于同一skillLevel 279445_1。 它在此示例中包含一次出现；绝不要假定每个关系实例都有一个包含对象，或采用特定的数组顺序。

支持的另一关系路径为&#x200B;**model.skill.levels.badge**（四个片段），用于请求在技能级别配置的徽章。 某些级别没有已配置的徽章；这不会创建徽章或证明徽章已获得。 根据需要保留父路径以获得清晰的复合响应。

#### 徽章示例D：当模型是学习对象时

如果&#x200B;**attributes.modelType = learningObject**，并且返回的模型链接类型为learningObject，请先解析该对象并检查&#x200B;**attributes.loType**。 课程、学习计划和认证会共享learningObject资源类型。 他们没有skillLevel这种独特的技能关系。

| 预期模型 | 有效的后续路径 | 不是一回事 |
| --- | --- | --- |
| 技能级别 | model.skill； model.skill.levels； model.skill.levels.badge | modelType不是关系段 |
| learningObject | model.skills； model.skills.skillLevel； model.skills.skillLevel.skill | model.skill不是学习对象的技能标记集合 |

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userBadges/48213_1067320_COURSE_3750881_4186917?include=badge,model
```

使用第一个请求来标识奖励的链接记录。 对于通过课程、学习计划或认证获得的徽章，在请求下方的学习对象关系之前，请使用该奖励返回的ID。

```text
include=badge,model,model.skills,model.skills.skillLevel,model.skills.skillLevel.skill
```

对于包含的学习对象，显示名称位于&#x200B;**attributes.localizedMetadata\[].name**&#x200B;中，而不是平面的attributes.name。 对于混合奖项列表，请在每个实际模型链接/类型上建立分支；不要假定一个更深层的路径对每个奖项都有意义。 较深路径的图形有效性不能确保为每个记录、功能或角色都填充值。

### “强制”关系/属性

- 标记为&#x200B;**\[强制]**&#x200B;的字段可能仍有空值，或指向调用方无法使用的信息。 在读取相关属性之前，请检查返回的关系和匹配的`included`记录。
- **`badge`和`userBadge`都没有强制字段。**
- 如果`userBadge`的`model`解析为完整的学习对象（课程/计划/认证），则会强制执行&#x200B;*该*&#x200B;对象的几个字段 — 请参阅[学习对象表](#learning-object-key-fields)。

### 错误响应

检查响应状态和随请求返回的错误信息。 错误详细信息可能显示在`code`、`title`、`source.info`或`meta`中；并非每个响应都包含相同的字段。 将消息与下面的步骤配对。

请求验证错误通常使用HTTP 400，而API角色检查使用HTTP 401。 服务故障可能返回其他状态，包括HTTP 503；不要将每5xx分类为仅网关响应。 Inspect显示实际的HTTP状态和可用错误字段。

>[!IMPORTANT]
>
>在重试之前更正可识别的验证失败。 通用HTTP 400本身并不确定原因；检查消息和目标配置，而不是假定每次此类故障都是永久性的。

#### 错误代码引用

当响应中存在以下错误名称时，请使用这些名称。 当同一问题被描述为消息时，这些步骤也适用。

#### 访问令牌或登录问题(`UNAUTHORIZED_ACCESS`， HTTP 401)

1. 检查请求是否包括`Authorization: Bearer <access-token>`以及令牌是否属于正确的区域帐户。 通过受支持的OAuth流程刷新已到期的令牌。
2. 如果令牌的授予权限与终结点所需的角色不匹配，则令牌也会被HTTP 401拒绝。 要求&#x200B;**集成管理员**&#x200B;打开&#x200B;**应用程序**，选择应用程序，并检查其学习者或管理员权限。 请&#x200B;**管理员**&#x200B;确认授权应用程序的人员具有所需的角色和活动帐户。
3. 在重复原始请求之前，使用令牌调用`GET /user`以确认已登录用户。 作者无需更改课程内容即可解决令牌问题。

#### 记录不可用(`OBJECT_DOESNT_EXIST`， HTTP 400)

1. 检查区域主机和帐户，然后从授权列表响应中复制ID。 使用完整的ID和正确的资源类型。 缺失或隐藏的记录返回HTTP 400而不是404。
2. 请&#x200B;**管理员**&#x200B;确认帐户中是否存在该用户或徽章，以及学习者是否具有预期的访问权限。
3. 请&#x200B;**作者**&#x200B;确认已发布与徽章关联的内容，并且目标实例可用。 如果有意删除或停用记录，请使用相应的可用记录，而不是重试同一ID。

#### 用户和记录不匹配（`USER_MISMATCH`、`INCORRECT_FIELD_VALUE`或所有权消息）

1. 使用`GET /user`标识当前调用方。 对于仅学习者自访问，使用该用户ID。 对于管理员请求，确认徽章记录属于URL中的用户。
2. 请&#x200B;**管理员**&#x200B;确认&#x200B;**用户**&#x200B;中的预期学习者以及学习者的成就。 从相应的用户特定读取API复制记录ID，而不是构建它们。
3. 请更正用户/记录对，然后重试。 作者或UI角色更改无法移除学习者令牌的自限限制。

#### 不接受值或数据类型（`FIELD_TYPE_INCORRECT`、`INCORRECT_FIELD_VALUE`或HTTP 400）

1. 检查终结点表中的参数名称、大小写、允许值和格式。 以数字形式发送数字，以字符串形式发送ID。
2. 如果该值来自帐户配置，请让&#x200B;**管理员**&#x200B;确认允许的选项。 如果它涉及课程、模块、技能或实例，请让&#x200B;**作者**&#x200B;检查项目是否按预期配置。
3. 通过相应的读取API检索全新ID，并在更正请求后重试。 请勿更改不相关的帐户设置以进行无效的值传递。

#### 相关信息路径不可用(`MODEL_PATH_DOESNT_EXIST`)

1. 删除`include`并确认基本调用成功。 检查终结点和角色是否支持`include`。
2. 使用Swagger API参考中的响应关系和模型，一次添加一个关系。 仅使用关系名称，而不是`data`、`included`、属性名称或ID。
3. 如果路径有效但相关值为空，请让&#x200B;**作者**&#x200B;检查适用的技能、徽章、实例或内容关联。 请&#x200B;**管理员**&#x200B;检查访问权限。 配置更改不能使不受支持的关系名称有效。

#### 包含路径太长(`TOO_LONG_MODEL_PATH`)

1. 统计每个逗号分隔的包含路径中的点分隔关系名称。 将每个路径保留在七段内。
2. 将长请求拆分为较小的包含和单独支持的详细信息调用。 保持相同的帐户和用户权限。
3. 路径长度不需要更改管理员或作者UI。 如果较短的请求仍然无法检索相关项目，则单独确认访问。

#### 提供的ID过多（`BAD_REQUEST`；消息：一次可以传递的最大ID数为10）

1. 对提交的ID计数，包括重复项。 将每个请求最多保留为10个ID，并使用终结点所需的完全由逗号分隔的格式。
2. 从逗号分隔的查询列表中删除空条目、括号或引号。
3. 将较大的查找拆分为批处理。 没有管理员或作者设置会增加此请求限制。

#### 请求的页面大小太大(`PAGE_LIMIT_OVER_MAX`)

1. 设置`page[limit]=10`并重试。 任何具有`include`的请求限制为每页10条记录。
2. 在阅读后续页面时，请保持相同的角色、筛选器和支持的连续值。 在使用不含`include`的较大页面之前，请检查Swagger API引用。
3. 管理员或作者无需更改任何内容设置。 对于永久性限制或限制，请&#x200B;**集成管理员**&#x200B;检查应用程序流量，并在需要时联系Adobe Learning Manager支持人员。

#### 不接受方法或标头（HTTP 400；也可能出现其他HTTP状态）

HTTP 400可以使用完全相同的标题`Method Not Supported`或`Unsupported Media Types`。 不同的状态本身并不标识返回它的服务。

1. 检查每个徽章请求是否都使用`GET`，以及`Accept`标头是否允许`application/vnd.api+json`。 不要发送请求正文。
2. 根据端点表检查URL，包括用户和记录ID。
3. 不需要更改作者或管理员内容。 请&#x200B;**集成管理员**&#x200B;仅在代理或中间件重写方法或标头时检查它。

#### 请求受到限制(HTTP 429)

1. 暂停请求，并在返回时关注`Retry-After`。 有关适用于每个端点的学习者限制，请参阅[速率限制](#rate-limits)。
2. 请&#x200B;**集成管理员**&#x200B;检查并行作业、重复轮询和使用相同帐户的其他应用程序。 减少并行请求，并在支持的限制内使用分页或批处理。
3. 以有界延迟重试。 作者无需更改学习内容。

#### 无法完成请求（`ERROR_OTHER`、`ERROR_INTERNAL`或HTTP 5xx）

1. 记录响应状态、错误消息和任何请求ID。 在共享诊断之前，请删除令牌、机密、已签名的URL和个人数据。
2. 对于HTTP 5xx响应，请在短暂有限等待后重试。 对于具有一般错误标题的HTTP 400，检查目标和可用信息。 纠正已识别的请求错误；在重复该错误之前调查无法解释的错误。
3. 请&#x200B;**管理员**&#x200B;检查目标记录，并在消息发现内容问题时让&#x200B;**作者**&#x200B;检查相关内容。 如果问题仍然存在，请联系Adobe Learning Manager支持以获得密文请求和响应。

#### 学习已完成，但缺少已获得的徽章

1. 确认学习者和学习对象ID并检查学习者的`userBadges`而非帐户徽章列表。 在逐个学习对象端点（端点5）上，学习对象ID必须包括其类型前缀，如果该学习对象未获得奖励，则学习者将收到HTTP 400错误，而不是空列表。 在其他端点，空白的成功列表表示未返回匹配奖励。
2. 要求&#x200B;**管理员**&#x200B;打开&#x200B;**徽章**&#x200B;并确认徽章，然后检查学习者以及预期的课程或学习计划实例。 确认为正确的实例配置了徽章以及附加徽章的时间。
3. 让&#x200B;**作者**&#x200B;检查课程完成要求或与成就相关的技能级别。 确认学习者的实际完成情况。 学习者完成课程后所附徽章是否授予该学习者取决于您帐户的行为；请向测试学习者确认。 不要通过更改读取请求来创建奖励。

#### 断言URL返回JSON，而不是徽章图像或PDF

1. 使用`assertionUrl`获取奖励信息。 仅将包含徽章的`imageUrl`用于其配置的图稿；它不一定是学习者特定的可下载徽章。
2. 请&#x200B;**管理员**&#x200B;检查学习者体验中的学习者已获得徽章，并使用支持的徽章下载或导出工作流程。 如果使用外部提供程序，请确认连接和共享选项可用。
3. 请勿更改URL扩展名。 无需更改作者内容即可更正JSON-versus-file下载假设。

### 响应示例

使用HTTP状态和响应中的所有详细信息来选择相应的故障排除步骤。 以下示例显示了一个错误响应。 成功响应为空不需要分析为JSON。

```json
{
  "status": "BAD_REQUEST",
  "code": "OBJECT_DOESNT_EXIST",
  "title": "Object doesn't exist",
  "source": {"info": "6210"}
}
```

## 参考：对象字段表

每个字段和五个端点之间关系的共享词汇表。 “端点”部分请参阅此处。

### 徽章：字段

| 字段 | 示例值 | 含义 |
| --- | --- | --- |
| `id` | `6210` | 此徽章定义的唯一标识符 |
| `type` | `badge` | 总是`badge` |
| `name` | `Cloud Security Fundamentals` | 显示名称，显示给管理员和学习者 |
| `imageUrl` | `https://cdn.example.adobelearningmanager.com/badges/6210.png` | 徽章图稿的托管URL |
| `state` | `Active` | 生命周期状态 — `Active` （仍可附加/可获取）、`Retired` （不再新可附加）或`Deleted`。 学习者调用仅返回`Active`和`Retired`徽章；管理员调用可以返回每个状态 |
| `externalBadgeId` | *（空除非链接）* | 已连接的外部徽章服务中的徽章模板ID；仅当徽章链接到该服务时，才存在 |
| `externalBadgeProvider` | *（空除非链接）* | 该徽章所链接到的外部徽章服务的名称（例如，credly）；如果未外部链接，则此项为空。 Badgr共享未设置此字段 |

关系： **无**。 强制字段： **无**。

### 用户徽章：字段

| 字段 | 示例值 | 含义 |
| --- | --- | --- |
| `id` | `48213_1067320_COURSE_3750881_4186917` | 此已获得的徽章记录的唯一标识符。 **复合字符串，不是序号** — 请参见下面的注释 |
| `type` | `userBadge` | 总是`userBadge` |
| `assertionUrl` | `https://cdn.example.adobelearningmanager.com/assertions/48213_1067320_COURSE_3750881_4186917.json` | 描述奖励的开放徽章断言JSON的URL；不是烘焙的徽章图像或PDF下载URL。 访问和独立验证取决于发行商/提供商 |
| `dateAchieved` | `2026-06-02T10:15:00.000Z` | 学习者获得徽章时(ISO 8601、UTC)。 没有此值的记录表示学习者尚未获得的徽章 |
| `expiryDate` | *（未返回值时省略）* | 提供奖励的到期日；没有根据缺少值推断出到期政策 |
| `modelType` | `learningObject` | 徽章的获得方式 — `learningObject`（课程、学习计划或认证）或`skillLevel`（达到技能级别） |

强制字段： **无**。

#### 关于`userBadge` ID格式

ID是多个与下划线连接的段。 两个说明性示例：

| 示例id | 收入来源 |
| --- | --- |
| `48213_1067320_COURSE_3750881_4186917` | 课程 |
| `48213_1065991_COMPETENCY_279445_1` | 技能级别 |

- **第一部分**&#x200B;是学习者的用户ID。
- Partway through是&#x200B;**类型标记** — `COURSE`、`LP` （学习计划）、`CERTIFICATION`或`COMPETENCY` （技能级别） — 比`modelType`粒度更大。
- 其余段为引用编号，其计数和含义因类型而异。

**将整个ID视为字符串。**

- 完全按照返回的结果使用完整ID。 不支持将其各个部分作为为其他请求构建ID的方式。
- 不保证嵌入的引用编号与在其他地方使用的公共ID匹配（例如，在`model`关系中）。
- 格式可能在不通知的情况下更改。

仅将其用于标识和重新请求相同的记录（例如，在`GET /users/{userId}/userBadges/{id}`中）。 请勿通过拆分来为其他API调用提取课程ID、技能ID或徽章ID。

### 用户徽章：关系

| 关系 | 解析为 | 含义 |
| --- | --- | --- |
| `badge` | `badge` | 此奖励引用的徽章定义（名称/图稿） |
| `learner` | `user` | 哪个学习者应得的 |
| `model` | `learningObject` **或** `skillLevel` | 课程/计划/认证或技能级别徽章的获得者。 检查同级`modelType`字段以了解预期会出现哪种形状 |

### 学习者（用户）：密钥字段返回`include=learner`

| 字段 | 示例值 | 含义 |
| --- | --- | --- |
| `id` | `48213` | 用户的唯一标识符 |
| `type` | `user` | 总是`user` |
| `name` | `Jordan Lee` | 显示名称 |
| `email` | `jordan.lee@example.com` | 电子邮件地址 |
| `avatarUrl` | `https://.../avatar.png` | 个人资料图片URL |
| `roles` | `["Learner"]` | 担任的角色 — 管理员、作者、经理、学习者、集成管理员（可能不止一个） |
| `state` | `ACTIVE` | 返回的用户生命周期值；保留其大小写，而不是复制徽章定义状态标签 |
| `userType` | `Internal` | `Internal`或`External` |
| `userUniqueId` | `E1234567` | 组织自己的此人员的唯一ID（例如，员工ID） |
| `pointsEarned` / `pointsRedeemed` | `1200` / `300` | 返回的游戏总数；仅禁用的显示设置无法建立字段不存在 |
| `gamificationEnabled` | `true` | 此用户的点数/排行榜是否已打开 |
| `profile` | `Sales` | 组织配置文件/区段 |
| `bio` | *（自由文本）* | 自写简历（如果已设置） |
| `uiLocale` / `contentLocale` | `en_US` | ALM界面/内容的首选语言 |
| `timeZoneCode` | *（返回的代码）* | 已注册的ALM时区代码来自授权用户响应；不要从显示名称推断其值 |
| `lastLoginDate` | `2026-07-18T09:00:00.000Z` | 上次登录时间 |
| `preferredResolution` | `1080px` | 首选视频播放分辨率 |
| `fields` / `metadata` | *（对象）* | 自定义的帐户定义用户字段/属性 |
| `manager` | *（关系）* → `user` | 此人的经理（如果已分配） |
| `account` | *（关系）* → `account` | 此用户所属的ALM帐户 |

强制字段： **无**。

### 技能：字段

当徽章的`model`在技能级别解析时相关。

| 字段 | 示例值 | 含义 |
| --- | --- | --- |
| `id` | `410` | 技能的独特标识符 |
| `type` | `skill` | 总是`skill` |
| `name` | `Spreadsheet Analysis` | 显示名称 |
| `description` | *（自由文本）* | 管理员创作的描述 |
| `state` | `Active` | `Active`或`Retired` |
| `levels` | *（关系）*→`skillLevel`的列表 | 此技能下定义的每个熟练程度级别 |

### 技能级别：字段

| 字段 | 示例值 | 含义 |
| --- | --- | --- |
| `id` | `410_2` | 技能和级别资源标识符；使用技能API返回的值 |
| `type` | `skillLevel` | 总是`skillLevel` |
| `name` | `Advanced` | 显示名称 |
| `level` | `"2"` | 技能中的字符串值级别标识符 |
| `maxCredits` | `30.0` | 达到此级别的最高积分 |
| `skill` | *（关系）* → `skill` | 家长技能 |
| `badge` | *（关系）* → `badge` | 此级别附带的徽章（如果有） |

### 学习对象技能：字段

课程/计划/认证与其上的技能标签之间的链接。

| 字段 | 示例值 | 含义 |
| --- | --- | --- |
| `id` | `course:77341_410` | 由学习对象技能关系返回的学习对象技能标识符 |
| `type` | `learningObjectSkill` | 总是`learningObjectSkill` |
| `credits` | `10.0` | 此学习对象为技能提供的积分 |
| `learningObjectId` | *（提供字符串时）* | 关联的学习对象标识符；使用返回值而不是创建格式 |
| `skillLevel` | *（关系）* → `skillLevel` | 此学习对象的完成情况计入的技能级别 |

### 学习对象：键字段

课程/学习计划/认证，与徽章的`model`解析为一个相关。 完整的字段列表属于ALM的单独学习对象API文档；最相关的字段有：

| 字段/关系 | 示例值 | 含义 | 强制执行？ |
| --- | --- | --- | --- |
| `id` | `course:77341` | 公共学习对象标识符及其类型前缀 | — |
| `type` | `learningObject` | 总是`learningObject` （特定种类在`loType`中） | — |
| `loType` | `course` | `course`、`learningProgram`、`certification`或`jobAid` | — |
| `imageUrl` | *(URL)* | 缩略图图像 | — |
| `state` | `Published` | `Published`或`Expired` | — |
| `dateCreated` / `datePublished` | *（日期）* | 创建/发布时 | — |
| `duration` | `3600` | 总持续时间（秒）（当前为自学模块的组合持续时间） | — |
| `authorNames` | `["Jane Author"]` | 作者姓名 | — |
| `uniqueId` | *（文本）* | 组织自己的物料参考代码 | — |
| `localizedMetadata` | *（数组，每种语言一个条目）* | 显示名称、描述和概述的实际位置。 **没有平面的`name`字段** — 读取与所需区域设置（或帐户默认值）匹配的条目 | — |
| `catalogs` | `["Onboarding"]` | 此项目所属的目录 | **是** |
| `catalogLabels` | *（数组）* | 自定义目录标签/标签 | **是** |
| `sections` | *（数组，仅限学习计划）* | 组成学习计划的有序部分 | **是** |
| `authors` | *（关系）*→`user`的列表 | 作者 | 否 |
| `skills` | *（关系）*→`learningObjectSkill`的列表 | 在此项目上标记的技能。 对于学习计划或认证，此&#x200B;**已汇总**&#x200B;每个子项的技能 — 无需为每个子学习对象查看 | 否 |
| `instances` | *（关系）*→`learningObjectInstance`的列表 | 此项目的实例（例如，同一课程的不同计划） | **是** |
| `subLOs` | *（关系）*→`learningObject`的列表 | 子项目（例如，学习计划中的课程） | **是** |

>[!NOTE]
>
>loType` can be `工作辅助` elsewhere in the ALM API, but this guide covers badges earned through `课程`, `学习计划`, or `认证` only. The per-learning-object badge endpoint (Endpoint 5) rejects `工作辅助ID。

## 端点1：GET/徽章

| | |
| --- | --- |
| **目的** | 列出帐户徽章目录中的每个徽章（名称、图稿、生命周期状态，而不是徽章的获得者） |
| **URL** | `GET https://learningmanager.adobe.com/primeapi/v2/badges` |
| **谁可以呼叫它** | 学习者和管理令牌 |
| **返回** | [徽章](#badge-fields)记录的列表 |
| **`include`** | 不支持❌（徽章没有关系） |

### 查询参数

| 参数 | 类型 | 必填项 | 默认 | 备注 |
| --- | --- | --- | --- | --- |
| `page[offset]` | 整数 | 否 | `0` | 起始页索引 |
| `page[limit]` | 整数 | 否 | `10` | 默认值10。 此列表可以接受较大的页面（最多100页）；本指南使用10页作为便携方式 |
| `sort` | 字符串 | 否 | `name` | `name`, `-name` |
| `ids` | 阵列 | 否 | — | 逗号分隔的徽章ID； **最大10**。 提供`ids`时未应用分页参数 |

### 示例请求

```http
GET https://learningmanager.adobe.com/primeapi/v2/badges?page[limit]=10&sort=-name
Authorization: Bearer <token>
Accept: application/vnd.api+json;charset=UTF-8
```

### 响应

字段为`id`、`type`、`name`、`imageUrl`、`state`、`externalBadgeId`、`externalBadgeProvider`的徽章记录列表。

### 管理员与学习者

- 两个角色的返回属性&#x200B;**相同**。
- **Learner-context**&#x200B;调用仅返回其`state`为`Active`或`Retired`的徽章。
- **Admin-context**&#x200B;调用&#x200B;**未按状态筛选**，还可以返回`Deleted`徽章。 在您的集成中处理每`state`个值（请参阅[警告4](#important-usage-notes)）。

### 解决请求错误

1. 检查错误详细信息并按照[错误响应](#error-responses)下的匹配步骤进行操作。 确认令牌、区域、用户和记录ID。
2. 要求管理员打开徽章并确认徽章定义及其当前状态。
3. 目录分页、排序或ID格式错误不需要更改作者。

### 可能的错误

`UNAUTHORIZED_ACCESS` （标记错误/缺失）； `BAD_REQUEST` （消息：一次可传递的最大ID数为10） （`ids`中超过10个值）。 请参阅[错误代码引用](#error-code-reference)。

## 端点2：按ID获取徽章 {#get-badges}

**`GET /badges/{id}`**

| | |
| --- | --- |
| **目的** | 单个徽章的完整详细信息 — 名称、图像URL、当前状态 |
| **URL** | `GET https://learningmanager.adobe.com/primeapi/v2/badges/{id}` |
| **谁可以呼叫它** | 学习者和管理令牌 |
| **返回** | 单个[徽章](#badge-fields)记录 |
| **`include`** | 不支持❌ |

### 路径参数

| 参数 | 类型 | 必填项 | 备注 |
| --- | --- | --- | --- |
| `id` | 字符串 | 是 | 徽章的ID |

### 示例请求

```http
GET https://learningmanager.adobe.com/primeapi/v2/badges/6210
Authorization: Bearer <token>
```

### 状态筛选

单记录查找遵循与列表终结点相同的状态规则（请参阅[警告4](#important-usage-notes)）：

- **学习者令牌：**&#x200B;已删除的定义不可用。 与列表终结点不同，此单ID查找在缺少请求的定义或将其过滤掉时返回标题为`Object doesn't exist`的HTTP 400 `OBJECT_DOESNT_EXIST`。
- **管理员令牌：**&#x200B;将在任何`state`中返回徽章。

### 解决请求错误

1. 检查错误详细信息并按照[错误响应](#error-responses)下的匹配步骤进行操作。 确认令牌、区域、用户和记录ID。
2. 要求管理员打开徽章，并确认徽章ID属于此帐户。
3. 使用帐户列表中的徽章ID；用户徽章奖励ID是其他标识符。

### 可能的错误

| 情景 | 错误代码 | HTTP状态 |
| --- | --- | --- |
| 路径中的ID不存在 | `OBJECT_DOESNT_EXIST` | **400**（不是404） |
| 令牌缺失/无效 | `UNAUTHORIZED_ACCESS` | 401 |

## 终结点3：列出用户的徽章记录 {#get-user-badges}

| | |
| --- | --- |
| **目的** | 列出整个帐户中用户的徽章记录（课程、学习计划、认证和技能级别合并在一个列表中）。 已获得的徽章具有`dateAchieved`值。 该列表还可包含用户尚未获取的徽章；请参阅[已获取和尚未获取的记录](#earned-and-not-yet-earned-records) |
| **URL** | `GET https://learningmanager.adobe.com/primeapi/v2/users/{userId}/userBadges` |
| **谁可以呼叫它** | 管理员（任何`userId`）；学习者（仅&#x200B;**拥有`userId`** — 已严格执行） |
| **返回** | [UserBadge](#userbadge-fields)记录的列表 |
| **`include`** | ✅ `badge`、`learner`、`model`（和更深的路径） |

### 路径参数

| 参数 | 类型 | 必填项 | 备注 |
| --- | --- | --- | --- |
| `userId` | 字符串 | 是 | 需要其徽章记录的用户 |

### 应得和尚未应得的记录

仅当`dateAchieved`具有值&#x200B;**时，才将`userBadge`记录视为**。 `userBadges`端点还返回用户尚未获得的徽章的记录。 这些记录恢复为普通记录，没有`dateAchieved`值：

- 附加了徽章的课程或学习计划实例中仍在进行的注册；
- 附加了徽章的技能级别。

仅当您需要已获得的徽章时，请在应用程序中筛选`dateAchieved`。 同样的规则适用于`GET /users/{userId}/userBadges/{id}`和终结点5中的学习对象列表。

### 查询参数

| 参数 | 类型 | 必填项 | 默认 | 备注 |
| --- | --- | --- | --- | --- |
| `include` | 字符串 | 否 | — | 请参阅下面的关系深入分析 |
| `page[offset]` | 整数 | 否 | `0` | 仅限学习者角色：开始索引。 管理员角色会忽略它 |
| `page[limit]` | 整数 | 否 | `10` | 将10与`include`一起使用（使用`include`时的最大值）。 没有`include`，可以接受较大的页面 |
| `page[cursor]` | 字符串 | 否 | — | 仅限管理员角色：继续光标，不是保存位置以供日后同步 |
| `sort` | 字符串 | 否 | `dateAchieved` | `dateAchieved`, `-dateAchieved` |
| `ids` | 阵列 | 否 | — | 特定的userBadge id； **最大10**。 提供`ids`时未应用分页参数 |

### 深钻三层

`model`是&#x200B;**链接的**，因此有用的包含路径依赖于`modelType`。

**安。通过技能级别(`modelType = "skillLevel"`)**&#x200B;获得的收入

```text
include=badge,learner,model,model.skill,model.skill.levels
```

解决：徽章→学习者→该技能级别→其父技能达到的技能级别→该技能下的每个级别（可启用“您处于2级，4级下方”）。

**B。通过课程/学习计划/认证(`modelType = "learningObject"`)获得**

```text
include=badge,learner,model,model.skills,model.skills.skillLevel
```

解决：为学习者→示已完成学习对象→其上标记的技能的徽章→每个技能标记归入的技能级别。

### 示例请求

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userBadges?include=badge,learner,model&sort=-dateAchieved&page[limit]=10
Authorization: Bearer <token>
```

### 响应

UserBadge记录的列表。 使用`include=badge,learner,model`，响应还额外包含完整的徽章、学习者（用户）和模型记录（每个`modelType`为`learningObject`或`skillLevel`），使用[引用：对象字段表](#reference-object-field-tables)部分。

### 管理员与学习者

- 相同的属性形状。
- **学习者令牌：**&#x200B;在路径中仅其自己的用户ID。 任何其他ID都→错误，即使令牌有效。
- **管理员令牌：**&#x200B;请求帐户中的现有用户。 空奖励列表未确定该用户存在；在解释结果之前通过`GET /users/{id}`确认该用户。
- 学习者和普通管理员批处理要求每个提供的奖励ID均属于URL中的用户；不匹配的批处理返回`INCORRECT_FIELD_VALUE`。

### 解决请求错误

1. 检查错误详细信息并按照[错误响应](#error-responses)下的匹配步骤进行操作。 确认令牌、区域、用户和记录ID。
2. 要求管理员确认学习者和徽章。
3. 让作者在奖励缺失时查看预期课程实例或技能级别成就和实际完成情况。

### 可能的错误

`USER_MISMATCH` · `BAD_REQUEST` （消息：一次可传递的最大ID数为10） · `MODEL_PATH_DOESNT_EXIST` / `TOO_LONG_MODEL_PATH` （错误的`include`） · `UNAUTHORIZED_ACCESS`。 请参阅[错误代码引用](#error-code-reference)。

## 终结点4：为用户获取一个徽章记录 {#get-users-userbadges}

| | |
| --- | --- |
| **目的** | 一个特定的收入徽章记录（完整） |
| **URL** | `GET https://learningmanager.adobe.com/primeapi/v2/users/{userId}/userBadges/{id}` |
| **谁可以呼叫它** | 管理员（任何用户）；学习者（仅限自己，作为端点3） |
| **返回** | 单个[UserBadge](#userbadge-fields)记录 |
| **`include`** | ✅ `badge`、`learner`、`model`以及`model`的较深路径（例如，`model.skill`） |
| **分页/排序** | 无（单个记录） |

### 路径参数

| 参数 | 类型 | 必填项 | 备注 |
| --- | --- | --- | --- |
| `userId` | 字符串 | 是 | 拥有此徽章记录的用户 |
| `id` | 字符串 | 是 | 用户徽章记录自己的ID |

### 查询参数

| 参数 | 类型 | 必填项 | 备注 |
| --- | --- | --- | --- |
| `include` | 字符串 | 否 | 与Endpoint 3的三个关系相同，加上`model`的深层路径 |

### 示例请求

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userBadges/48213_1065991_COMPETENCY_279445_1?include=badge,model,model.skill,model.skill.levels
Authorization: Bearer <token>
```

### 响应

单个“用户徽章”记录加上（包括上面）相关徽章、它所获得的技能级别、该级别的父技能以及该项技能下的每个级别。

### 解决请求错误

1. 检查错误详细信息并按照[错误响应](#error-responses)下的匹配步骤进行操作。 确认令牌、区域、用户和记录ID。
2. 让管理员确认奖励是否属于目标学习者。
3. 只有在未能获得预期奖励的情况下，才向作者询问完成学习的情况。

### 可能的错误

| 情景 | 错误代码 | HTTP状态 |
| --- | --- | --- |
| `userId`/`id`组合不存在 | `OBJECT_DOESNT_EXIST` | 400 |
| `id`存在，但不属于路径中的`userId` | `INCORRECT_FIELD_VALUE`或`USER_MISMATCH` | 400 |
| 学习者令牌已用于其他人的`userId` | `USER_MISMATCH` | 400 |
| 令牌缺失/无效 | `UNAUTHORIZED_ACCESS` | 401 |

## 端点5：获取学习对象的徽章记录 {#get-users-learning-objects}

| | |
| --- | --- |
| **目的** | 对于一个用户和一个学习对象（课程、学习计划或认证），则该学习对象的徽章记录。 存在`dateAchieved`时获取记录 |
| **URL** | `GET https://learningmanager.adobe.com/primeapi/v2/users/{userId}/learningObjects/{loId}/userBadges` |
| **谁可以呼叫它** | **仅限管理员** — 无学习者范围；无论`userId`（包括其自身）如何，学习者令牌都会被拒绝 |
| **预期用途** | 管理员/经理报告（“此人是否获得了此课程的徽章？”），而不是学习者自助服务 |
| **返回** | 匹配结果可用时的[UserBadge](#userbadge-fields)记录列表；无匹配记录是错误 |
| **`include`** | ✅与端点3和4的关系相同 |
| **`ids`** | ❌不受支持 — 这是按用户+学习对象划分范围的列表，而不是按ID查找端点 |

### 路径参数

| 参数 | 类型 | 必填项 | 备注 |
| --- | --- | --- | --- |
| `userId` | 字符串 | 是 | 您希望获取其徽章的用户 |
| `loId` | 字符串 | 是 | 学习对象ID **及其类型前缀**： `course:77341`、`learningProgram:<id>`或`certification:<id>`。 使用HTTP 400拒绝不带前缀或`jobAid:` id的ID |

### 查询参数

| 参数 | 类型 | 必填项 | 默认 | 备注 |
| --- | --- | --- | --- | --- |
| `include` | 字符串 | 否 | — | 与端点3和4的关系相同 |
| `page[limit]` | 整数 | 否 | `10` | 将10与`include`一起使用（使用`include`时的最大值）。 没有`include`，可以接受较大的页面 |
| `page[cursor]` | 字符串 | 否 | — | 上一个响应的继续光标 |
| `sort` | 字符串 | 否 | `dateAchieved` | `dateAchieved`, `-dateAchieved` |

### 示例请求

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/learningObjects/course:77341/userBadges?include=badge
Authorization: Bearer <admin-token>
```

### 响应

与指定的用户和学习对象匹配的用户徽章记录。 不要假设一个成功的零记录结果或一个奖励的普遍限制。

**没有与HTTP 400→匹配的记录，不是空列表。** 当用户存在且学习对象ID有效但没有匹配记录时，API返回HTTP 400，并显示消息“给定用户和学习对象组合不存在用户徽章”。 当用户未注册该学习对象时、用户注册的实例未附加徽章时，或者用户已完成学习对象但未获得徽章时，会发生这种情况。 键入的学习对象ID看起来相同，因此请先检查ID格式。

**未完成的注册返回HTTP 200。** 当用户在具有徽章的实例中注册但尚未完成徽章时，API将返回一个没有`dateAchieved`值的记录。 仅在存在`dateAchieved`时将记录视为已获得。

### 解决请求错误

1. 检查错误详细信息并按照[错误响应](#error-responses)下的匹配步骤进行操作。 确认令牌、区域、用户和记录ID，并确认`loId`带有其类型前缀（例如`course:77341`）。
2. 让集成管理员确认管理员的读取权限，让管理员确认学习者和学习对象。
3. 要求作者在没有退回奖励的情况下，检查目标实例所附的徽章以及完成要求。

### 可能的错误

| 情景 | 结果 |
| --- | --- |
| 学习者令牌或无效/过期的管理员令牌 | 请求被拒绝；请参阅[访问令牌或登录问题](#access-token-or-sign-in-problem-unauthorized_access-http-401) |
| `loId`没有类型前缀或`jobAid:` ID | HTTP 400 “对于给定的用户和学习对象组合，不存在用户徽章” |
| 有效学习对象，但用户没有带徽章的匹配注册（未注册、实例上无徽章或已完成且无奖励） | 具有相同消息的HTTP 400 |
| 有效学习对象，用户已注册实例且带有徽章，但未完成 | HTTP 200具有没有`dateAchieved`的记录 |
| 未知`userId` | HTTP 400“userId无效” |
| `userId`与拥有奖励记录的用户不匹配 | `INCORRECT_FIELD_VALUE`或`USER_MISMATCH`，HTTP 400 |

## 为什么徽章没有POST/PATCH

所有五个端点均为&#x200B;**只读(GET)**。 通过此API，没有公开记录的方式可以：

- 创建徽章；
- 更新徽章的名称、图稿或状态；
- 在课程/计划/认证/技能级别附加徽章；
- 手动向学习者颁发徽章。

在&#x200B;**徽章**（管理员UI的左侧窗格）中管理徽章定义，并将徽章附加至相应的课程、学习计划、认证或技能级别设置。 使用五个读取API检索徽章定义和获得的奖项。

因此，不存在请求负载、示例负载JSON以及要记录的强制负载字段。 如果您的集成需要徽章来存在、附加和授予，请先在ALM管理员UI中进行设置。 API的工作仅限于&#x200B;**读回**&#x200B;徽章目录以及每个学习者获得的外部系统（LMS集成、HR系统、自定义门户、报告等）徽章。

## 管理范围与学习者范围：实际区别

徽章API系列&#x200B;**不**&#x200B;按角色改变属性形状 — 学习者和管理员令牌在`badge`和`userBadge`上看到相同的字段。 差异是&#x200B;**您可以请求其数据**&#x200B;以及返回了&#x200B;**哪些徽章状态**。

| 长宽比 | 学习者令牌 | 管理员令牌 |
| --- | --- | --- |
| `GET /badges`, `GET /badges/{id}` | 仅限`Active`和`Retired`徽章 | 每个徽章，包括`Deleted` |
| `GET /users/{userId}/userBadges(/{id})` | 仅当`userId` =调用者自己的ID时 | 帐户中的任何`userId` |
| `GET /users/{userId}/learningObjects/{loId}/userBadges` | 完全无法访问 | 完全访问，任何用户 |
| 在`/badges`中可见的徽章生命周期状态 | 限制为`Active`/`Retired` | 未按状态筛选 |

**实践：**

- **面向学习者的功能**（个人“我的徽章”页面，“共享我的凭据”流）：带有学习者令牌的端点1-4，`userId` =自己。
- **面向管理员/经理的功能**（组织范围的徽章审核、每课程完成+徽章报告、LMS迁移的批量导出）：具有管理令牌的所有五个端点。

## 重要使用说明

1. **“未找到”返回为HTTP 400，而不是404。**
缺少徽章/用户/用户徽章记录通常返回`400 Bad Request`，在API提供时返回`code: "OBJECT_DOESNT_EXIST"`。 Inspect为实际状态且可用`code`、`title`、`source.info`或元数据诊断，而不是假定为平面的`error`字段。 `400`也可能表示输入格式错误或学习者/用户访问不匹配。 `401`表示身份验证或授权失败，包括缺少所需权限的令牌；还可能会出现其他状态，包括服务失败响应；不要仅从状态推断其来源。 请参阅[错误响应](#error-responses)。

2. **停用徽章并不会在API中隐藏它。**
带有`state: "Retired"`的`GET /badges`（管理员和学习者令牌）中仍显示已弃用徽章。 要仅显示当前可授予的徽章，请自行筛选`state == "Active"`。

3. **学习者已获得的徽章不受后期退休的影响。**
如果徽章X在学习者获取之后停用，则其`userBadge`记录会保持正常解析 — 相同的断言URL、相同的图像。 退休仅具有前瞻性；它不会从API中删除已获得的奖项。

4. **徽章状态和看到这些状态的人。**
徽章是`Active`、`Retired`或`Deleted`。 对于&#x200B;**学习者**&#x200B;令牌、`GET /badges`、`ids`筛选器和`GET /badges/{id}`均仅返回`Active`和`Retired`徽章；成功的列表/批处理结果中将忽略`Deleted`徽章，而单ID查找在其请求的定义不可用时返回HTTP 400。 未筛选&#x200B;**管理员**&#x200B;令牌，因此管理集成中的句柄`Deleted`不将“not `Retired`”视为“可以安全视为活动”。

5. **`modelType`只有两个值： `learningObject`或`skillLevel`。**
从不`course`、`certification`或`learningProgram`直接 — 全部三个折叠为`learningObject`。 要了解哪个，`include=model`并读取已解析对象的`loType`。

6. **学习者令牌被锁定为只能使用他们自己的`userId`。**
拒绝任何其他用户ID（即使是一个有效的用户ID），通常使用`USER_MISMATCH`。 这是严格的按请求检查，可阻止一个学习者读取另一个学习者的徽章历史记录。

7. **`/badges`和`/badges/{id}`没有`include`参数。**
只有三个`userBadge`端点支持`include`。 要在`userBadge`旁边获取徽章的名称/图像，请在`userBadge`调用中使用`include=badge`。

8. **每个`include`路径的上限为7个点分隔段。**
该限制适用于每个逗号分隔的路径（例如，`model.skill.levels` = 3个段），而不适用于整个`include`值。 演练包括有用的四段链。 根据实际的模型和端点限制验证每个段；不要仅从最大深度推断有效路径。 加载一个包含的资源时出现问题，可能会使`included`不完整，而不会出现错误，因此将链接与`included`进行比较。

9. **从`page[limit]=10`开始。**
省略`include`后，某些用户徽章列表请求可以接受更大的页面；添加`include`会将页面限制为10。 在增加页面大小之前，请检查Swagger API参考中的端点。 将ID批次保留为10。 对学习者徽章列表使用偏移分页，对管理员徽章列表使用返回的游标；管理员列表忽略`page[offset]`，并将非数字的游标视为列表的开始。 一个整页后面可以是一个空的最后一页。 对于计划同步，请启动新扫描并按`userBadge` ID更新记录。 保存的光标不能保证是以后同步的起点。

10. **`ids`仍然是10的单独批处理上限。**
一次调用中传递25个ID失败；批处理为10个组。

11. **`expiryDate`和`assertionUrl`是可选的。**
将`expiryDate`视为可选的，并且不从缺少的值推断到期策略。 在使用之前检查`assertionUrl`是否存在。

12. **每个操作均发布学习者比率限制。**
对于四个可由学习者访问的操作（请参阅[速率限制](#rate-limits)），API引用列出每分钟15、20、21和15个请求；它不发布管理员角色的限制。 对于循环出现在多个用户上的同步作业，请添加深思熟虑的步调，并将限制响应视为减慢速度的信号，而不是立即重试。 确认您具有ALM支持的帐户的限制 — 阈值可能会更改。

13. **徽章名称未本地化。**
返回单个`name` — 没有按区域设置的数组，这与课程/计划/认证(公开`localizedMetadata`)不同。 在多语言组织中，徽章名称以一种语言（通常是帐户默认语言）返回，而不是按学习者区域设置返回。

14. **每个ALM区域都是一个完全独立的系统。**
商业/美国、欧盟和APAC主机不共享任何数据 — 一个地区的令牌、用户ID或徽章ID在另一个地区没有任何意义。 请随时致电您帐户所在地区的托管商。

15. **终结点5将“无匹配记录”报告为错误。**
与端点3和4不同，请求学习对象没有匹配徽章记录的用户会获得HTTP 400，而不是空列表。 具有徽章的实例上的注册未完成的用户将获得HTTP 200和没有`dateAchieved`的记录（请参阅[终结点5](#get-users-learning-objects)）。

## 比较UI和API结果

| UI行为 | API行为 | 含义 |
| --- | --- | --- |
| 课程或学习计划实例上的&#x200B;**徽章**&#x200B;设置 | 没有等效的布尔值。 已配置的徽章仅在`badge`关系存在（或不存在）于学习对象实例时显示 | 要检查“此实例是否具有徽章”，请检查关系是否得到解决 — 而不是标志 |
| 学习者视图显示&#x200B;**未获取的徽章变暗**（下载已禁用） | `userBadges`可以返回学习者&#x200B;**尚未获得**&#x200B;徽章的记录（具有徽章的实例上的正在进行的注册或具有徽章的技能级别）。 这些记录没有`dateAchieved`值 | 将具有`dateAchieved`的记录视为已获得。 要构建锁定网格，请确定存在哪些徽章且这些徽章附加到学习者已注册或符合条件的内容中，然后将这些徽章与其`userBadges`客户端进行比较 |
| 学习者可以&#x200B;**批量下载**&#x200B;已获得的徽章 | 这五个端点不记录批量烘焙映像或PDF下载操作。 `assertionUrl`标识断言JSON；包含的徽章的`imageUrl`是定义图稿，不一定是学习者特定的烘焙图像 | 枚举`userBadges`以收集奖励元数据/断言。 对烘焙的图像/PDF使用支持的UI下载工作流程或单独记录的导出功能；获取断言JSON不会重现这些下载 |
| 徽章图像已上传到管理员UI | 仅返回一个已解析的`imageUrl` | 您无法推断出最初上传的文件类型 |
| 管理员为&#x200B;**每个级别**&#x200B;配置技能级别的徽章 | `skillLevel`未明确表示“无徽章” — `badge`关系根本无法解析 | 不要仅因为启用了技能就假定每个技能级别都有一个徽章 |

## 构建徽章体验

1. **一个学习者完整徽章电子钱包的每夜HRIS/LMS同步**
   - 终结点： `GET /users/{userId}/userBadges?include=badge&sort=-dateAchieved`
   - 在每次计划运行时启动新的请求序列。 学习者端点3使用已发布的偏移分页；管理员端点3仅在该运行内使用返回的游标，同时保留相同的用户、筛选器和排序。
   - 通过`userBadge` ID添加或更新记录，并删除重复项，然后检查结果是否包含您的集成所需的记录。 先前运行的游标不是保证的增量检查点或更改源；不要保证它只获取新的或更新后的奖励。
   - 将徽章名称+图像+获得日期写入外部Talent/HR系统，无需再次查找徽章详细信息。

2. **Intranet门户的组织范围“成就墙”页面**
   - 终结点： `GET /badges?sort=name&page[limit]=10`，在所有页面上循环。
   - 为提供的每个徽章构建一个静态、可浏览的目录 — 对于按计划刷新的“您可以学到什么”入门页面非常有用。

3. **徽章目录运行状况审核**
   - 终结点： `GET /badges` （管理员），定期提取完整列表。
   - 将徽章标记为`Retired`或`Deleted`状态，以便L&amp;D包含一个运行列表来检查恢复或清理，并进行交叉检查，查看是否有活跃的学习者注册了他们的链接课程/计划。

4. **每个课程完成+徽章管理器报告**
   - 终结点： `GET /users/{userId}/learningObjects/{loId}/userBadges` （管理员），每个直接报告具有其类型前缀的给定课程ID（例如`course:77341`）。
   - 生成“已完成课程”与“已完成并获得徽章”表。 将HTTP 400“无徽章”响应视为“无匹配的徽章记录”，将没有`dateAchieved`的记录视为“进行中，未获得”。 在某些学习者完成后添加的徽章是否授予他们取决于您的帐户行为，因此请与测试学习者确认。

5. **基于同意的“验证此凭据”页面**
   - 授权服务器端查找： `GET /users/{userId}/userBadges/{id}?include=badge,learner`。 `include=learner`在需要获得同意的学习者姓名时检索相关用户；只有`include=badge`无法提供该姓名。
   - 每个ALM调用仍然需要有效的OAuth令牌：学习者令牌仅限该学习者自己的`userId`；任何允许的管理查找使用仅在受信任的后端上保留且作用域适当的令牌。 将持有者令牌和客户端机密添加到公共页面、浏览器代码、URL和日志之外。
   - 对发起共享的人员进行身份验证，并验证其共享该特定奖励的权限。 使用无法猜到的共享引用将每个共享绑定到授权学习者/奖励；请勿公开在管理令牌下接受任意`userId`/badge-id对的无限制代理。
   - 获取学习者明确同意披露的确切信息。 仅返回已批准的显示有效负载，如同意的名称、徽章图稿和成就日期；默认情况下，绝不要转发完整的包含学习者对象或发布电子邮件、自定义字段、内部标识符或可能标识断言URL。 支持共享过期/撤销，并避免在共享撤销后保留公共/缓存数据。
   - 将公共验证页面视为单独授权的应用程序工作流，而不是匿名ALM终结点。 学习者API不得重新用作匿名/共享用户订阅源；请确认预期的外部验证使用方式符合ALM支持的使用和隐私要求。 通过颁发者/提供者支持的验证流程验证颁发者和当前凭据的有效性；仅显示图稿或断言URL不是独立的验证。

## 将徽章与学习数据关联

1. **完整技能掌握页面**
   - 将`GET /users/{userId}/userBadges?include=model,model.skill,model.skill.levels`（当前技能级别的徽章、其技能、该技能的每个级别）与`GET /users/{userId}/userSkills`（当前进度/积分）组合。
   - 支持一页：“您的当前级别、您持有的徽章以及下一级别的外观。”

2. **注册前预览课程徽章，注册后确认**
   - **注册前：**&#x200B;使用课程实例自己的`badge`关系（通过课程/计划详细信息端点，在本指南的范围之外）来显示“完成此学习即可：[徽章名称/图像]”。
   - **完成后：**&#x200B;使用`GET /users/{userId}/learningObjects/{loId}/userBadges`（管理员、经理仪表板；`loId`及其类型前缀）或`GET /users/{userId}/userBadges`（学习者自己的页面）确认奖励。
   - 此两阶段模式（学习 — 对象关系预完成，`userBadges`完成后）是“您将获得此内容”→“您已获得此内容”流的标准。

3. **组织范围的顶部徽章获得者排行榜**
   - 以管理员身份在用户组之间循环`GET /users/{userId}/userBadges`并收集所有不同的徽章ID。
   - 通过`GET /badges?ids=<up to 10 ids>`分批解析名称/图像，而不是对每个徽章进行一次查找 — 将N-call问题减少为少数几个调用。

4. **合并的证书和徽章凭据导出**
   - 对于认证类型的学习对象，将获得的徽章（`userBadges`、`modelType = learningObject`、`model`解析为认证）与认证本身的完成/注册数据（本指南范围之外）配对。
   - 生成一个同时显示完成证书和徽章的PDF或网页，对于合规性/审核包非常有用。

5. **外部验证交接**
   - 提取`GET /users/{userId}/userBadges?include=badge`。
   - 对于包含的任何非Null `externalBadgeProvider`徽章，除了`userBadge`的`assertionUrl`之外，还使用该提供商记录的URL格式，为学习者提供指向外部托管的凭据的链接。 不要从`externalBadgeId`生成提供程序URL，除非该提供程序文档设置了模式。
   - 此路径适用于链接到外部徽章服务的徽章。 学习者共享到Badgr Backpack的徽章没有`externalBadgeProvider`值，因此不要期望它有值。
   - 为学习者提供外部托管的可独立验证的凭据的路径（例如，LinkedIn）。

## 解决常见问题

| 症状 | 可能的原因/操作 |
| --- | --- |
| 正在从预期的&#x200B;**404**&#x200B;处获取&#x200B;**400** | 此API系列常见（[警告1](#important-usage-notes)）。 Inspect实际状态加上可用的`code`、`title`、`source.info`或元数据诊断；不要假定每个响应都具有平坦`error`/`detail`字段 |
| 您确信拒绝了`userId`的学习者令牌 | 您可能传递了不同的用户ID — 学习者令牌在每个`userBadges`端点上都被限制为使用他们自己的ID |
| 即使具有自己的ID，`/users/{userId}/learningObjects/{loId}/userBadges`上的学习者令牌也会失败 | 预期 — 此端点没有学习者范围；使用管理令牌 |
| Endpoint 5返回400“不存在用户徽章……” | 检查`loId`是否具有其类型前缀(`course:`、`learningProgram:`、`certification:`)。 如果格式正确，则用户没有匹配的记录：他们未注册该学习对象，已注册的实例没有徽章，或者他们在完成注册时未获得徽章 |
| `ids`请求失败 | 您传递了超过10个ID |
| `include`失败，出现路径错误 | 检查关系拼写/大小写；确认单个点状路径不超过7段 |
| 已弃用的徽章仍然随处可见 | 预期 — 停用不会将其从`/badges`或获得它的学习者中删除；在`state`客户端进行筛选 |
| 学习者令牌缺少已删除的徽章 | 预期 — 学习者调用仅返回`Active`和`Retired`徽章 |
| 在`userBadges`中显示学习者尚未获得的徽章 | 具有徽章的实例上的注册正在进行中，以及具有徽章的技能级别所必需的。 记录没有`dateAchieved`值。 筛选`dateAchieved`以仅列出已获得的徽章 |
| 已完成的课程/计划/认证未生成`userBadge` | 在管理员UI中确认徽章已附加到该特定实例，以及是在学习者完成课程之前还是之后附加的。 向早期完成者授予奖励取决于您帐户的行为；请向测试学习者确认 |
| 循环中的徽章查找导致吞吐量/限制速度缓慢 | API参考显示为学习者操作每分钟15-21个请求，强制的限制可能会有所不同（请参阅本指南顶部有关请求限制的注释）。 遵循HTTP 429上的`Retry-After`，添加回退和步调，并确认具有ALM支持的帐户的限制 |
| 徽章名称使用错误的语言（多区域设置） | 预期 — 徽章名称是一个非本地化的单个字符串 |
| 请求意外返回“未找到”或为空 | 确认主机（第3部分）和令牌与您的帐户所在区域相匹配 |

## 常见问题解答

**问：我可以通过API创建或更新徽章吗？**
数字 创建、编辑、弃用和附加到课程/计划/认证/技能级别仅限管理员UI。 API是只读的；没有负载格式。

**问：学习者能否通过此API看到其他学习者的徽章？**
不使用学习者范围的令牌 — 仅限每个用户端点上其自己的用户ID。 其他用户的徽章需要管理员范围的令牌。

**问：为什么`GET /badges/{id}`不支持`include`？**
徽章资源没有关系，它是一个平面定义对象。 只有`userBadge`具有关系(`badge`、`learner`、`model`)。

**问： `userBadges`是否仅返回学习者获得的徽章？**
数字 还可以返回学习者尚未获得的徽章记录：具有徽章的实例上的正在进行的注册或具有徽章的技能级别。 这些记录没有`dateAchieved`值。 仅在存在`dateAchieved`时将记录视为已获得。

**问：如何确定通过课程获得相对于技能级别的`userBadge`？**
检查`modelType`： `"learningObject"`涵盖课程、学习计划和认证（使用`include=model`并阅读`loType`来判断哪项）；`"skillLevel"`表示它是通过达到技能熟练程度而获得的。

**问：退休徽章是否会让已经获得徽章的人失去徽章？**
数字 停用仅影响是否可以将其新连接。 现有持有者将保持其不变。

**问：“外部徽章”是什么意思？是否需要任何特殊内容才能通过API阅读？**
它是指与外部徽章颁发服务（当前实现中的“信任连接器”）链接的徽章。 不需要特殊调用：如果徽章是外部链接的，则`externalBadgeId` / `externalBadgeProvider`将填充到同一徽章对象上。 将已获得的徽章共享到Badgr Backpack是一项单独的功能，不会填充这些徽章。

**问：一次通话中最多可以获取多少徽章/userBadges？**
可移植地使用10个页面大小，批量`ids`中最多使用10个值。 某些列表请求最多可接受100条不含`include`的记录；任何含`include`的请求仅限于10条。 验证目标端点上的任何大页面优化，而不是假定它适用于整个系列。

**问：我拿到了401，这与400相比意味着什么？**
401表示身份验证或授权失败（缺少标记、标记无效或标记范围不足）。 缺失记录和无效输入使用400；学习者/用户不匹配也使用400，网关故障可能会使用其他状态。 Inspect实际返回了状态和字段，而不是假定采用平面的`{error, detail}`响应结构或每个错误的代码；请参阅[错误响应](#error-responses)。

**问：我可以直接从API获得学习者尚未获得的徽章的“锁定”列表吗？**
不直接参与。 `userBadges`仅返回已获得的徽章。 识别存在哪些徽章并将其附加到学习者所参与的内容中，然后与其实际的`userBadges`列表进行比较。

**问：能否不先编写代码就尝试这些端点？**
是 — 每个端点在ALM的交互式API参考页（第3节）上的`badge`标记下方，每个区域一个。 在那里进行身份验证，并从您的浏览器发出实时请求。

**问：我的帐户在EU或APAC实例上 — 是否有任何变化？**
数字 在各区域中端点、参数、字段和行为相同。 只有主机和区域参考页会更改。 区域是同一系统的完全独立副本，因此一个系统中的标记和ID在另一个系统中不起作用。
