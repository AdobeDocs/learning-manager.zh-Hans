---
title: Adobe Learning Manager Social Learning API — 开发人员指南
description: 利用个人资料、讨论区、帖子、评论和回复构建已登录的社交学习体验。
product: Adobe Learning Manager
api_version: primeapi/v2
guide_version: v4
endpoint_count: 46
api_tags:
  - social profile
  - board
  - post
  - comment
  - reply
http_methods:
  - GET
  - POST
  - PATCH
  - DELETE
source-git-commit: ec9f7b8592f2b85937b45ed504c2c1465c9f8977
workflow-type: tm+mt
source-wordcount: '28038'
ht-degree: 4%
---

# Adobe Learning Manager Social Learning API

**区域请求URL：**&#x200B;本指南中的请求示例使用美国地区。 确认您帐户的区域，并使用相应的区域请求URL。 这些示例是在美国地区账户中测试的，没有在其他地区单独测试。

**适用于本指南中每个操作的响应和限制**

- **格式错误。** API错误响应包含HTTP状态、英文版`title`以及包含详细信息的`source.info`消息。 仅针对“对象不存在”错误返回`code`字段。 状态与`title`匹配。
- **意外失败。** 意外的服务器端失败返回标题为`Generic Error. Check your input.`的HTTP 400
- **访问令牌被拒绝。** 具有无效、过期或作用域不足访问令牌的请求在达到API之前被具有HTTP 401和标题`Execution Error`的授权服务拒绝。
- **请求过多。** API引用中显示的请求速率是信息标签。 强制执行率由Adobe Learning Manager配置，并且可能因帐户、应用程序或用户而异。 没有自身速率的操作可以为每个用户和HTTP方法共享一个请求预算。 超过该限制的请求被拒绝，HTTP 429和正文`{"message":"429 Too many requests"}`不遵循上述错误格式。 响应包括`Retry-After` （等待的秒数）、`x-rate-limit` （配置的速率）和`x-burst` （配置的突发）。 等待`Retry-After`，然后使用较低的并发性更慢地重试。

使用Adobe Learning Manager Social Learning API连接学习者和讨论。 使用社交个人资料、讨论区、帖子、评论和回复来构建已授权、已登录的体验。

本指南涵盖46项操作。 请求ID和值具有说明性：在发送写入操作之前，请用测试帐户中的记录替换它们。 响应JSON的缩写形式为显示相关键，并不保证为每个调用方返回每个属性。

## 目录

1. [范围和资源图](#scope)
2. [操作和角色矩阵](#matrix)
3. [帐户和集成设置](#setup)
4. [身份验证和区域API参考](#authentication)
5. [ID、负载、分页和限制](#conventions)
6. [资源字段引用](#fields)
7. [包括演练](#includes)
- [社交资料](#social-profile)
- [讨论区](#board)
- [帖子](#post)
- [评论](#comment)
- [回复](#reply)
- [排除错误](#errors)
- [工作流程和常见问题解答](#workflows)

<a id="scope"></a>

## 范围和资源图

在已登录的社交学习体验中，使用这些API连接学习者配置文件和讨论。 指南遵循以下顺序： **社交个人资料、讨论区、帖子、评论、回复**。 帖子属于讨论区，评论属于帖子，回复属于评论。 阅读社交个人资料有助于向学习者进行演示，但并非每次书写都必须首先读一次。

| API组 | 操作 | 主要资源 | 典型任务 |
| --- | --- | --- | --- |
| 社交个人资料 | 6 | socialProfile | 阅读活动统计数据并关注人员。 |
| 展示板 | 14 | board， user， searchResult | 发现讨论区、管理支持的讨论区详细信息并在讨论区上下文中查找人物。 |
| 帖子 | 10 | 帖子 | Publish讨论内容、问题和投票。 |
| 评论 | 8 | 评论 | 在允许的情况下，讨论帖子并标记问题答案。 |
| 回复 | 8 | 回复 | 继续评论帖子。 |

46项操作均为学习者上下文API。 管理UI功能不能使它们成为管理员上下文API。 资源类型和参数名称区分大小写。

<a id="matrix"></a>

## 操作和角色矩阵

以下每一行在管理员上下文中均不可用。 速率是每分钟请求数。 一起列出的OAuth授权将一起声明以用于操作。

| # | 操作 | 学习者OAuth授权 | 管理上下文 | 比率 |
| --- | --- | --- | --- | --- |
| 1 | [GET/socialProfiles](#endpoint-1) | `learner:read` | 不可用 | 15 |
| 2 | [GET/socialProfiles/{id}](#endpoint-2) | `learner:read` | 不可用 | 15 |
| 3 | [GET/socialProfiles/{id}/已关注](#endpoint-3) | `learner:read` | 不可用 | 15 |
| 4 | [GET/socialProfiles/{id}/followers](#endpoint-4) | `learner:read` | 不可用 | 15 |
| 5 | [POST/socialProfiles/{id}/followers](#endpoint-5) | `learner:write` | 不可用 | 15 |
| 6 | [DELETE/socialProfiles/{id}/followers](#endpoint-6) | `learner:write` | 不可用 | 15 |
| 7 | [GET/讨论区](#endpoint-7) | `learner:read` | 不可用 | 10 |
| 8 | [GET/boards/{id}](#endpoint-8) | `learner:read` | 不可用 | 15 |
| 9 | [POST/讨论区](#endpoint-9) | `learner:read`, `learner:write` | 不可用 | 15 |
| 10 | [PATCH/boards/{id}](#endpoint-10) | `learner:read`, `learner:write` | 不可用 | 15 |
| 11 | [DELETE/boards/{id}](#endpoint-11) | `learner:write` | 不可用 | 15 |
| 12 | [POST/boards/{id}/favorite](#endpoint-12) | `learner:write` | 不可用 | 15 |
| 13 | [DELETE/boards/{id}/favorite](#endpoint-13) | `learner:write` | 不可用 | 15 |
| 14 | [GET/boards/{id}/moderators](#endpoint-14) | `learner:read` | 不可用 | 15 |
| 15 | [POST/boards/{id}/moderators](#endpoint-15) | `learner:write` | 不可用 | 15 |
| 16 | [GET/boards/{id}/users](#endpoint-16) | `learner:read` | 不可用 | 15 |
| 17 | [POST/boards/{id}/users](#endpoint-17) | `learner:write` | 不可用 | 15 |
| 18 | [POST/boards/{id}/reportAbuse](#endpoint-18) | `learner:write` | 不可用 | 15 |
| 19 | [POST/boards/{id}/views](#endpoint-19) | `learner:write` | 不可用 | 15 |
| 20 | [GET/social/board/{boardId}/user/search](#endpoint-20) | `learner:read` | 不可用 | 15 |
| 21 | [GET/boards/{id}/posts](#endpoint-21) | `learner:read` | 不可用 | 15 |
| 22 | [POST/boards/{id}/posts](#endpoint-22) | `learner:read`, `learner:write` | 不可用 | 15 |
| 23 | [GET/帖子](#endpoint-23) | `learner:read` | 不可用 | 15 |
| 24 | [GET/帖子/{id}](#endpoint-24) | `learner:read` | 不可用 | 15 |
| 25 | [PATCH/posts/{id}](#endpoint-25) | `learner:read`, `learner:write` | 不可用 | 15 |
| 26 | [DELETE/posts/{id}](#endpoint-26) | `learner:read`, `learner:write` | 不可用 | 15 |
| 27 | [POST/posts/{id}/pollvote](#endpoint-27) | `learner:write` | 不可用 | 15 |
| 28 | [POST/posts/{id}/reportAbuse](#endpoint-28) | `learner:read`, `learner:write` | 不可用 | 15 |
| 29 | [POST/posts/{id}/vote](#endpoint-29) | `learner:read`, `learner:write` | 不可用 | 15 |
| 30 | [DELETE/posts/{id}/vote](#endpoint-30) | `learner:read`, `learner:write` | 不可用 | 15 |
| 31 | [GET/posts/{id}/comments](#endpoint-31) | `learner:read` | 不可用 | 15 |
| 32 | [POST/posts/{id}/comments](#endpoint-32) | `learner:read`, `learner:write` | 不可用 | 15 |
| 33 | [GET/comments/{id}](#endpoint-33) | `learner:read` | 不可用 | 15 |
| 34 | [PATCH/comments/{id}](#endpoint-34) | `learner:read`, `learner:write` | 不可用 | 15 |
| 35 | [DELETE/comments/{id}](#endpoint-35) | `learner:read`, `learner:write` | 不可用 | 15 |
| 36 | [POST/comments/{id}/reportAbuse](#endpoint-36) | `learner:read`, `learner:write` | 不可用 | 15 |
| 37 | [POST/comments/{id}/vote](#endpoint-37) | `learner:read`, `learner:write` | 不可用 | 15 |
| 38 | [DELETE/comments/{id}/vote](#endpoint-38) | `learner:read`, `learner:write` | 不可用 | 15 |
| 39 | [GET/comments/{id}/replies](#endpoint-39) | `learner:read` | 不可用 | 15 |
| 40 | [POST/comments/{id}/replies](#endpoint-40) | `learner:read`, `learner:write` | 不可用 | 15 |
| 41 | [GET/replies/{id}](#endpoint-41) | `learner:read` | 不可用 | 15 |
| 42 | [PATCH/replies/{id}](#endpoint-42) | `learner:read`, `learner:write` | 不可用 | 15 |
| 43 | [DELETE/replies/{id}](#endpoint-43) | `learner:read`, `learner:write` | 不可用 | 15 |
| 44 | [POST/replies/{id}/reportAbuse](#endpoint-44) | `learner:read`, `learner:write` | 不可用 | 15 |
| 45 | [POST/replies/{id}/vote](#endpoint-45) | `learner:read`, `learner:write` | 不可用 | 15 |
| 46 | [DELETE/replies/{id}/vote](#endpoint-46) | `learner:read`, `learner:write` | 不可用 | 15 |

### 对象级别权限

上表中的OAuth授权决定应用程序是否可以调用操作。 “社交学习”随后会根据讨论区名称检查已登录的学习者，并对请求命名进行发布、评论或回复。 令牌具有正确权限的学习者仍可拒绝。

当讨论区处于活动状态，且学习者位于其受众中或学习者为私人讨论区成员时，学习者可以看到该讨论区。 特殊用户设置不授予私人讨论区会员资格。

| 对象 | 操作和操作 | 允许访问的人员 | 备注 |
| --- | --- | --- | --- |
| 讨论区 | 创建： [POST/讨论区](#endpoint-9) | 具有讨论区创建权限的学习者 | 帐户在&#x200B;**讨论区创建权限**&#x200B;下设置此权限：所有学习者或批准的学习者组。 创建者是调用方。 |
| 讨论区 | 阅读： [GET/boards](#endpoint-7)，[GET/boards/{id}](#endpoint-8) | 能够看到讨论区的学习者 | 列表仅返回学习者可以查看的讨论区。 |
| 讨论区 | 编辑或删除： [PATCH/boards/{id}](#endpoint-10)，[DELETE/boards/{id}](#endpoint-11) | 讨论区版主 | 普通会员或查看者被拒绝。 |
| 讨论区 | 添加审阅人： [POST/boards/{id}/moderators](#endpoint-15) | 讨论区版主 | |
| 讨论区 | 添加用户： [POST/boards/{id}/users](#endpoint-17) | 私人讨论区讨论区版主 | 公共讨论区和受限讨论区返回HTTP 400。 |
| 讨论区 | 收藏、查看和报告： [POST/boards/{id}/favorite](#endpoint-12)，[DELETE/boards/{id}/favorite](#endpoint-13)，[POST/boards/{id}/views](#endpoint-19)，[POST/boards/{id}/reportAbuse](#endpoint-18) | 能够看到讨论区的学习者 | |
| 帖子 | 阅读： [GET/boards/{id}/posts](#endpoint-21)、[GET/posts](#endpoint-23)、[GET/posts/{id}](#endpoint-24) | 能够看到讨论区的学习者 | 只需阅读一次，即可将有效、草稿或弃用的帖子返回到任何此类学习者。 已删除的帖子返回HTTP 400。 |
| 帖子 | 创建： [POST/boards/{id}/posts](#endpoint-22) | 有权在讨论区中发布的学习者 | 讨论区资源的`postingAllowed`属性提供调用方上下文指示。 所有者始终是调用方。 |
| 帖子 | 编辑内容： [PATCH/posts/{id}](#endpoint-25) | 仅限帖子所有者 | 讨论区版主或管理员遭到拒绝。 |
| 帖子 | 使用其他`isPinned`值更改大头针： [PATCH/posts/{id}](#endpoint-25) | 兼任讨论区版主或管理员的帖子所有者 | 只有大头针会在该请求中更改。 |
| 帖子 | 删除： [DELETE/posts/{id}](#endpoint-26) | 帖子所有者或讨论区版主 | |
| 帖子 | 投票、报告和投票投票：[POST/posts/{id}/vote](#endpoint-29)，[DELETE/posts/{id}/vote](#endpoint-30)，[POST/posts/{id}/reportAbuse](#endpoint-28)，[POST/posts/{id}/pollvote](#endpoint-27) | 能够看到讨论区的学习者 | 投票或报告需要在活跃的董事会上有活跃的职位。 投票表决需要属于该投票的`optionId`。 |
| 评论 | 阅读： [GET/posts/{id}/comments](#endpoint-31)，[GET/comments/{id}](#endpoint-33) | 能够看到讨论区的学习者 | |
| 评论 | 创建： [POST/posts/{id}/comments](#endpoint-32) | 能够看到讨论区的学习者 | 帖子必须处于活动状态。 |
| 评论 | 编辑文本： [PATCH/comments/{id}](#endpoint-34) | 仅限注释所有者 | 版主、管理员和帖子所有者被拒绝进行文本编辑。 |
| 评论 | 用`isCorrectAnswer`标记或取消标记正确答案： [PATCH/comments/{id}](#endpoint-34) | 仅限问题帖子的所有者 | 拒绝未拥有该帖子的评论者。 另一类型的帖子返回HTTP 400 `Post is not of type QUESTION`。 |
| 评论 | 删除： [DELETE/comments/{id}](#endpoint-35) | 评论所有者或讨论区版主 | |
| 评论 | 投票和举报：[POST/comments/{id}/vote](#endpoint-37)，[DELETE/comments/{id}/vote](#endpoint-38)，[POST/comments/{id}/reportAbuse](#endpoint-36) | 能够看到讨论区的学习者 | 评论、其帖子和讨论区必须处于活动状态。 |
| 回复 | 阅读： [GET/comments/{id}/replies](#endpoint-39)，[GET/replies/{id}](#endpoint-41) | 能够看到讨论区的学习者 | |
| 回复 | 创建： [POST/comments/{id}/replies](#endpoint-40) | 能够看到讨论区的学习者 | 注释必须处于活动状态。 |
| 回复 | 编辑： [PATCH/replies/{id}](#endpoint-42) | 仅限回复所有者 | 帖子所有者、评论所有者、版主和管理员均被拒绝。 |
| 回复 | 删除： [DELETE/replies/{id}](#endpoint-43) | 回复所有者或讨论区版主 | |
| 回复 | 投票和报告： [POST/replies/{id}/vote](#endpoint-45)，[DELETE/replies/{id}/vote](#endpoint-46)，[POST/replies/{id}/reportAbuse](#endpoint-44) | 能够看到讨论区的学习者 | 回复内容、其帖子以及讨论区必须处于活动状态。 |

所有权、仲裁人或可见性检查失败将返回标题为`Unauthorized Access`且没有`source.info`的HTTP 401。 缺少对象或非活动对象返回带标题和`source.info`的HTTP 400；请参阅[排除错误](#errors)。 编辑操作仅限所有者，因此内容编辑如果失败，显示为401，则版主或管理员令牌不会修复该问题。

<a id="setup"></a>

## 帐户和集成设置

### 集成管理员

1. 在“集成管理员”应用程序中，使用应用程序操作所需的OAuth授权注册应用程序。
2. 为已登录用户获取单个学习者上下文访问令牌。 将`learner:read`用于每个操作中列出的读取和写入授权。
3. 将应用程序机密和管理凭据保存在受信任的后端。 如果应用程序执行确认GET，`learner:write`操作可能也需要`learner:read`。
4. 在展示配置文件、讨论区或用户数据之前，确认帐户区域和批准的受众。

### 管理员

1. 打开&#x200B;**社交学习>设置**&#x200B;并为预期人群启用社交学习。 对于首次设置，“启用”控件也可以在“活动”页面上使用。
2. 使用适用的用户特征或活动字段配置内部学习者范围。 使用预期外部配置文件配置外部学习者范围。
3. 在学习者创建讨论区之前，检查&#x200B;**讨论区创建权限**。 根据帐户策略选择所有学习者或批准的学习者组。
4. 为支持的监管工作流程选择适用的内容监管模式，并配置技能专家和SME。
5. 仅在需要跨范围参与的情况下配置特殊用户组。 特殊用户设置不是OAuth授予，也不授予私人讨论区会员资格。
6. 确认讨论区使用的技能处于活动状态且属于帐户。

管理员帮助描述相关范围、讨论区创建和特殊用户设置更改的传播周期，最长为60分钟。 请勿将该UI指南用作单个API请求的保证响应或处理时间。

社交学习API调用在验证请求参数之前，请检查帐户和调用方是否已启用社交学习。 如果未启用，则使用HTTP 401和标题`Unauthorized Access`拒绝该调用，不包含`source.info`。 API为每个用户保持启用结果长达30分钟，因此关闭社交学习后，调用可以保持工作长达30分钟。

### 讨论区参与者和作者

在更改讨论区之前，请使用社交学习UI检查选定的讨论区及其当前受众。 私人讨论区用户 — 组共享是一个独立的管理UI工作流程；本指南中的会员机构可识别个人用户。 作者角色本身不会向学习者令牌授予讨论区管理权限，也不会授予编辑他人帖子的权限。

对于问题答案，请将&#x200B;**帖子所有者**&#x200B;与&#x200B;**注释所有者**&#x200B;区分开来。 帖子所有者控制正确答案标记；注释所有者控制注释内容。 讨论区版主或管理员不能替代对内容PATCH操作进行的所有权检查。

<a id="authentication"></a>

## 身份验证、区域和写入安全

这些操作需要登录的学习者和学习者上下文OAuth令牌。 **作用域是OAuth授权，而不是帐户角色。** 授予`admin:read`或`admin:write`权限不是学习者访问权限的超集。 在API引用中选择角色将更改显示的操作，而不是现有令牌的权限。

<a id="api-reference"></a>

### API参考中的测试

| 帐户区域 | Swagger API参考 | API主机 |
| --- | --- | --- |
| 美国 | [打开美国引用](https://learningmanager.adobe.com/docs/primeapi/v2/) | https://learningmanager.adobe.com |
| 欧盟 | [打开欧盟引用](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | https://learningmanagereu.adobe.com |
| 亚太地区 | [打开APAC引用](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | https://learningmanagerapac.adobe.com |
| 法国 | [打开法国引用](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | https://learningmanagerfr.adobe.com |

1. 打开分配给帐户的区域的参考。 使用同一主机进行授权和请求。
2. 在&#x200B;**选择角色**&#x200B;中，选择&#x200B;**学习者**。 选择&#x200B;**“管理员”**&#x200B;不提供此处涉及的社交学习操作。
3. 选择&#x200B;**授权**&#x200B;并为正确的学习者和帐户授权应用程序。
4. 展开API组和操作。 将示例路径ID和查询值替换为测试帐户中的ID。 对于JSON正文写入，请将其单独的JSON示例粘贴到正文字段中。
5. 选择&#x200B;**试用！**。 检查&#x200B;**请求URL**、生成的&#x200B;**卷边**&#x200B;值以及响应状态和正文。
6. 在共享任何输出之前，将访问令牌、个人数据、已签名的媒体URL和应用程序机密标记为密文。

**试用！ 发送真实请求。** 使用测试帐户创建讨论区、更改会员资格、发布帖子、评论、回复、投票和删除。 请勿对学习者作品内容测试破坏性更改。

### 请求标头

```http
Authorization: Bearer <learner-access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

对于带有JSON正文的请求，请同时发送：

```http
Content-Type: application/vnd.api+json;charset=UTF-8
```

以下所有请求路径都以/primeapi/v2开头。 用帐户分配的API主机作为这些应用程序的前缀。 非正文POST和DELETE操作不得重写为未记录的JSON正文请求。

### 隐私和恢复

对每个登录用户使用一个授权学习者上下文。 这些API不是匿名或共享用户的数据馈送。 最小化应用程序中显示的个人资料和提及数据，并且不要将全帐户范围的社交排名转变为不受限制的用户目录。

在写入之前保留预期操作和目标。 超时或出错后，请在重试之前检查当前对象或列表。 特别是，失败的讨论区创建请求可能离开讨论区，而不会出现预期的技能关联。 不要假定回滚、防止重复或仅产生一次结果。

<a id="conventions"></a>

## ID、负载、分页和限制

<a id="ids"></a>

### 获取正确的ID

| ID或值 | 获取 | 将其用于 |
| --- | --- | --- |
| 当前用户ID | `GET /user`: `data.id` | 仅自定社交个人资料呼叫和来电者识别。 |
| 其他用户ID | `GET /users`或`GET /users/{id}`：返回用户`data.id` | 关注目标、讨论区成员资格、版主和支持的用户过滤器。 学习者发现仍受其自身可见性的限制。 |
| 社交个人资料ID | `GET /socialProfiles`： `data[].id`；它等于用户ID | `GET /socialProfiles/{id}`和跟随列表路径。 帐户用户不一定具有社交统计数据记录。 |
| 讨论区ID | `GET /boards`： `data[].id`或`POST /boards`： `data.id` | 讨论区详细信息、成员资格、帖子、收藏夹、报告、视图和讨论区用户搜索。 |
| 帖子ID | `GET /boards/{id}/posts`或`GET /posts`： `data[].id`；创建响应`data.id` | 发布详细信息、评论、投票表决、发布投票和发布报告。 |
| 注释ID | `GET /posts/{id}/comments`： `data[].id`；创建响应`data.id` | 评论详细信息、回复、评论投票和评论报告。 |
| 回复ID | `GET /comments/{id}/replies`： `data[].id`；创建响应`data.id` | 回复详细信息、回复投票和回复报告。 请勿替换注释ID。 |
| 技能定义ID | `GET /skills`或`GET /skills/{id}`：返回的技能`data.id` | 讨论区技能关联和filter.board.skills。 请使用有效的数字技能ID，而不是技能级别ID或复合示例ID。 |
| 投票选项ID | `GET /posts/{id}`：位于`data.attributes.otherData`的JSON字符串中的选项 | `POST /posts/{id}/pollvote`. 使用该轮询实际返回的选项。 |

`GET /user`、/users和/skills是这五个组之外的ID发现API。 学习者上下文中的读取权限为`learner:read`，管理上下文中的读取权限为`admin:read`。 管理员发现调用不会授权社交学习写入。 使用相同的帐户和区域进行发现和后续操作。

将ID保持为与返回完全相同的字符串。 用户、讨论区、帖子、评论和回复ID标识不同的资源，即使这些值看起来很相似。 不要拆分ID、多元化类型以发明终结点，或者将UUID替换为数字ID。 这些示例使用虚拟ID和名称；需要替换它们，并且没有示例ID可以保证成功。

### 有效负载系列

普通资源写入使用具有类型、属性和任何受支持关系的数据对象。 添加讨论区成员资格和版主后，将使用用户标识符的数据数组。 资源的可读字段不能自动写入。

使用最小主体。 不编辑计数、时间戳、计算的投票状态和几个其他响应字段。 即使忽略某个字段，正确的类型仍然很重要。 创建时省略正文ID，且必须与PATCH上的路径匹配。 URI确定子创建的父讨论区、帖子或评论。

### 分页

偏移分页列表从第[页offset]=0开始，通常使用第[页limit]=10。 正常的最大值为10，包括和不包括。 使用正页面大小；零大小页面可能产生不前进的连续页面。

在本指南中，只有讨论区用户搜索使用页面[光标]。 使用返回的链接。同一帐户、学习者、过滤器、包含和订购的下一个延续。 游标不是持久的同步检查点、稳定的快照或精确一次的馈送。 为以后的同步运行启动新的扫描，并防止重复继续操作。

更改列表可能会生成重复、遗漏或部分可用的相关数据。 按类型和ID而不是按数组位置跟踪资源。 短页或缺少关系不是通用的删除信号。

### 查询标识批和费率

已在`GET /boards`、`GET /boards/{id}/posts`、`GET /posts/{id}/comments`和`GET /comments/{id}/replies`发布IDS查询。 发送一份以逗号分隔的列表，最多10个ID。 ID模式可以绕过普通的页面大小处理，但它不会绕过帐户或父路径约束。 10-ID查询上限未定义JSON成员资格正文限制。

`GET /boards`每分钟发布10个请求。 此处的所有其他操作每分钟都会发布15个请求。 保持通话节奏，避免出现突发事件。 使用为该操作列出的比率，而不是从其他API系列复制限制。

### 分页请求和响应示例

#### 偏移示例

请使用特意小的2页大小。 这些虚拟记录显示了在返回整页时偏移连续的工作方式。

```http
GET https://learningmanager.adobe.com/primeapi/v2/boards?page[offset]=0&page[limit]=2&sort=name&filter.state=ACTIVE
```

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/boards?page[offset]=0&page[limit]=2&sort=name&filter.state=ACTIVE",
    "next": "https://learningmanager.adobe.com/primeapi/v2/boards?page[offset]=2&page[limit]=2&sort=name&filter.state=ACTIVE"
  },
  "data": [
    {
      "id": "72101",
      "type": "board",
      "attributes": {
        "name": "API Practice",
        "state": "ACTIVE"
      }
    },
    {
      "id": "72102",
      "type": "board",
      "attributes": {
        "name": "Partner API Practice",
        "state": "ACTIVE"
      }
    }
  ]
}
```

跟随links.next而不更改排序、过滤器、页面大小、帐户或学习者上下文。 显示的URL适用于美国帐户；请使用分配给实际帐户的主机。 防止重复延续，并且不要将偏移列表重复用作持久的增量检查点。

#### 光标示例

对于讨论区用户搜索，开始时不使用光标。 如果响应提供links.next，请遵循返回的URL或针对同一查询上下文重复使用其页[光标]值。

```http
GET https://learningmanager.adobe.com/primeapi/v2/social/board/72101/user/search?query=Casey&page[limit]=10
```

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/social/board/72101/user/search?query=Casey&page[limit]=10",
    "next": "https://learningmanager.adobe.com/primeapi/v2/social/board/72101/user/search?query=Casey&page[limit]=10&page[cursor]=example-returned-cursor"
  },
  "data": [
    {
      "id": "48214",
      "type": "searchResult",
      "attributes": {
        "name": "Casey Chen",
        "modelType": "user"
      },
      "relationships": {
        "model": {
          "data": {
            "id": "48214",
            "type": "user"
          }
        }
      }
    }
  ]
}
```

example-returned-cursor是服务返回的不透明连续性的虚拟替代项，不是粘贴到live请求的有效游标。 不要从用户ID派生游标或对其进行解码以创建同步检查点。 当查询、包含或学习者上下文更改时，开始一个新的搜索序列。

<a id="fields"></a>

## 资源字段和关系引用

列表将数据用作数组；详细信息使用数据对象。 每个顶级资源都有类型和ID。 从属性读取普通值。 关系链接仅包含链接的类型和ID；对完全相关对象使用授权的包含或详细读取。 属性存在可能因调用方上下文和数据可用性而异。

### 社交资料

| 准确的JSON密钥 | 类型 | 使用/写入边界 |
| --- | --- | --- |
| `data.id` | 字符串 | 用户ID。 将`GET /user`、`GET /users`或`GET /socialProfiles`用于相应的ID。 |
| `data.type` | 字符串 | socialProfile。 |
| `data.attributes.postCount` | 整数 | 返回的帖子数；在这些操作中不可写。 |
| `data.attributes.commentCount` | 整数 | 返回的注释计数；不可写。 |
| `data.attributes.followerCount` | 整数 | 返回的跟随计数；跟随/取消跟随是单独的操作。 |
| `data.attributes.socialPoints` | 整数 | 返回社交点数；filter.window不会将此总数转换为仅限窗口使用的总数。 |
| `data.attributes.windowedStats.postCount` | 整数 | 列表选定的allTime/7/14/30窗口的嵌入帖子数。 |
| `data.attributes.user` | 对象 | 嵌入的用户属性，而不是`relationships.user`。 嵌入的对象省略ID；请使用`data.id`。 |

### 讨论区

| 准确的JSON密钥 | 类型 | 使用/写入边界 |
| --- | --- | --- |
| `data.attributes.name` | 字符串 | 创建和PATCH时需要非空名称。 |
| `data.attributes.description` | 字符串 | 简单说明；支持的写入字段。 |
| `data.attributes.richTextdescription` | 字符串 | 准确的已发布拼写。 非空RTF优先于说明写入。 |
| `data.attributes.visibility` | 字符串 | PUBLIC、PRIVATE或RESTRICTED；创建和PATCH所需。 |
| `data.attributes.state` | 字符串 | 读取生命周期状态。 在示例中使用ACTIVE并DELETE删除；不要PATCHDELETED/RETIRED。 |
| `data.attributes.url` | 字符串 | 返回讨论区URL；请勿将其用作ID或OAuth端点。 |
| `data.attributes.activityLevel` | 字符串 | 返回的活动分类，而不是可写的活动分数。 |
| `data.attributes.dateCreated / dateUpdated` | 字符串 | 返回日期信息；不可写的时间戳。 |
| `data.attributes.postCount / viewsCount / userCount` | 整数 | 返回计数器；不是直接编辑。 查看注册是一个单独的操作。 |
| `data.attributes.isFavorite` | 布尔值 | 来电者喜爱的标记；使用喜爱的POST/DELETE而不是PATCH。 |
| `data.attributes.postingAllowed` | 布尔值 | 返回的调用者上下文指示，不是OAuth授予或内容所有者权限。 |
| `data.relationships.createdBy.data` | 标识信息 | type=用户和创建者id。 创建使用调用方；这不是以用户身份创建的控件。 |
| `data.relationships.skills.data[]` | 标识符阵列 | type=具有来自`GET /skills`的技能定义ID的技能。 支持非空技能关联链接。 |

### 帖子

| 准确的JSON密钥 | 类型 | 使用/写入边界 |
| --- | --- | --- |
| `data.attributes.text / richText` | 字符串 | 内容。 以非空richText优先；带有省略文本的帖子PATCH可以清除它。 |
| `data.attributes.postingType` | 字符串 | 为提供的post写入执行DEFAULT 、 QUESTION或POLL。 |
| `data.attributes.state` | 字符串 | 读取生命周期状态；提供的写入后状态接受ACTIVE。 使用DELETE进行删除。 |
| `data.attributes.otherData` | 字符串 | 对于POLL，为包含其options数组的JSON字符串。 不是直接JSON属性数组。 |
| `data.attributes.thumbnailUrl` | 字符串 | 使用时可选键入的缩览图值。 |
| `data.attributes.isPinned` | 字符串 | 字符串形式（如“true”或“false”），而不是JSON布尔值。 |
| `data.attributes.isAnswered` | 布尔值 | 返回的应答标记。 false可以在所有者PATCH上清除它；true不选择回答注释。 |
| `data.attributes.isCurated` | 布尔值 | 返回监管信息（如果存在）；不是直接编辑。 |
| `data.attributes.dateCreated / dateUpdated` | 字符串 | 返回日期；dateUpdated可以包含活动。 无法写入的时间戳。 |
| `data.attributes.upVote / downVote / commentCount / viewsCount` | 整数 | 返回的计数器；使用单独的支持操作。 |
| `data.attributes.myVoteStatus` | 字符串 | 返回的调用方投票信息；不是投票查询值或可写投票命令。 |
| `data.attributes.pollStats` | 字符串 | 返回了存在的轮询统计信息；不可写。 |
| `data.attributes.myPoll.optionId` | 整数 | 嵌入式来电者选择（如果有）；使用pollvote提交实际选项ID。 |
| `data.attributes.myPoll.dateCreated` | 字符串 | 返回选择时间戳；没有公开独立的轮询选择ID。 |
| `data.attributes.resource` | 对象 | 嵌入的资源属性。 它不是`relationships.resource`链接。 |
| `data.relationships.createdBy.data` | 标识信息 | 帖子所有者： type=user和id。 内容PATCH使用该所有者的学习者上下文。 |
| `data.relationships.parent.data` | 标识信息 | type=board和实际的父主板ID。 |
| `data.relationships.userMentions.data[]` | 标识符阵列 | 针对提及返回了用户链接。 未作为这些机构创建/编辑提及的保证转发。 |

### 评论

| 准确的JSON密钥 | 类型 | 使用/写入边界 |
| --- | --- | --- |
| `data.attributes.text / richText` | 字符串 | 注释内容；非空richText优先。 内容编辑需要注释所有者。 |
| `data.attributes.otherData` | 字符串 | 使用时可选的附加数据。 |
| `data.attributes.commentMarker` | 字符串 | 使用内容位置标志符；不是帖子/注释ID。 |
| `data.attributes.isPinned` | 字符串 | 字符串大头针值，不是JSON布尔值。 |
| `data.attributes.isCorrectAnswer` | 布尔值 | 更改需要父QUESTION帖子所有者。 |
| `data.attributes.state` | 字符串 | 返回的生命周期状态；未作为内容写入转换转发。 |
| `data.attributes.dateCreated / dateUpdated` | 字符串 | 返回的时间戳；不可写。 |
| `data.attributes.upVote / downVote / replyCount` | 整数 | 返回计数器；不是直接编辑。 |
| `data.attributes.myVoteStatus` | 字符串 | 返回的调用者投票信息；不是可写投票属性。 |
| `data.attributes.resource` | 对象 | 存在时嵌入的资源属性。 |
| `data.relationships.createdBy.data` | 标识信息 | type=user和注释所有者ID。 |
| `data.relationships.parent.data` | 标识信息 | type=post和父帖子ID。 |
| `data.relationships.userMentions.data[]` | 标识符阵列 | 返回的用户提及链接；本身不授予写入/标记权限。 |

### 回复

| 准确的JSON密钥 | 类型 | 使用/写入边界 |
| --- | --- | --- |
| `data.attributes.text / richText` | 字符串 | 回复内容；非空richText优先。 内容PATCH需要回复所有者。 |
| `data.attributes.otherData` | 字符串 | 使用时可选的附加数据。 |
| `data.attributes.isPinned` | 字符串 | 字符串大头针值，不是JSON布尔值。 |
| `data.attributes.state` | 字符串 | 返回的生命周期状态；未作为内容写入转换转发。 |
| `data.attributes.dateCreated / dateUpdated` | 字符串 | 返回的时间戳；不可写。 |
| `data.attributes.upVote / downVote` | 整数 | 返回计数器；使用投票操作，而不是写入计数器。 |
| `data.attributes.myVoteStatus` | 字符串 | 返回的调用方投票信息；不是输入命令。 |
| `data.attributes.resource` | 对象 | 存在时嵌入的资源属性。 |
| `data.relationships.createdBy.data` | 标识信息 | type=user和回复所有者ID。 |
| `data.relationships.parent.data` | 标识信息 | type=comment和父注释ID。 |
| `data.relationships.userMentions.data[]` | 标识符阵列 | 返回的用户提及链接；不是保证的写入/标记操作。 |

### 嵌入的社会资源和轮询数据

| 准确的JSON密钥 | 类型 | 使用/写入边界 |
| --- | --- | --- |
| `attributes.resource.contentType` | 字符串 | 返回的资源内容类型。 使用预期帐户支持的内容/上传工作流程进行资源写入。 |
| `attributes.resource.data` | 字符串 | 资源数据或URL。 提供的注释/回复创建资源需要非空数据。 |
| `attributes.resource.sourceUrl` | 字符串 | 返回的源URL（如果有）；未作为普通资源创建编辑在这些内容正文中转发。 |
| `attributes.resource.state` | 字符串 | 返回的状态可以描述处理/成功/失败。 它不能保证处理时间。 |
| `attributes.resource.duration` | 整数 | 以秒为单位返回的持续时间；未作为内容正文持续时间编辑转发。 |
| `attributes.resource.id` | 不存在 | 这些嵌入的响应不提供资源ID。 不要从此对象创建资源ID筛选器。 |
| `attributes.myPoll` | 对象 | 嵌入的optionId和dateCreated。 不需要ID/类型包装或`relationships.myPoll`链接。 |

### 用户、技能和技能级别扩展

包含的用户是顶级类型=用户资源，具有自己的ID、属性和允许的关系。 社交个人资料的`attributes.user`是嵌入的attributes对象，而不是顶级包装器。 对等域和自身域可能不同。 使用应用程序所需的名称/头像字段，并且不要仅因为私人用户出现在共享字段列表中而披露这些详细信息。

| 相关资源 | 要读取的字段键 | 关系键 |
| --- | --- | --- |
| 用户 | `attributes.name`， avatarUrl， bio， contentLocale，电子邮件， enrollOnClick，字段， gamificationEnabled， lastLoginDate，元数据， pointsEarned， pointsRedeemed， preferredResolution，配置文件，角色，状态，时区代码， uiLocale， userType， userUniqueId； UUID字段binUserId，返回的位置 | 在允许的情况下，`relationships.account.data`和`relationships.manager.data`。 并非每个对等字段或管理器链接都可用。 |
| 技能 | `attributes.name`，描述，状态 | 类型为skillLevel的`relationships.levels.data[]`及其自己的ID。 |
| 技能级别 | `attributes.name`，级别（字符串），maxCredits（数字），类型（如果存在） | `relationships.skill.data`；返回时为可选的`relationships.badge.data`。 |

在允许的情况下，从返回用户的`relationships.manager.data`或`GET /user?include=manager`获取经理ID，然后使用单独授权的`GET /users/{id}`。 从`GET /user?include=account`获取帐户ID或返回`relationships.account.data`；它不是这些操作中区域主机或正文字段的替代项。 从`GET /skills/{skillId}?include=levels`获取技能级别ID或技能返回的级别链接。 如果使用可选的徽章链接进行显示，请从返回的技能级别`relationships.badge.data`（例如，通过`GET /skills/{skillId}?include=levels`）获取其徽章ID，然后使用单独授权的`GET /badges/{id}`。 请勿将徽章ID替换为讨论区技能定义ID。

### 讨论区用户搜索结果

| 精确键 | 含义 |
| --- | --- |
| `data[].type` / id | 主searchResult资源标识。 |
| `data[].attributes.name`， modelType， modelSubType， state，说明 | 返回的搜索/显示信息已填充。 此讨论区用户搜索不是目录或课程搜索。 |
| `data[].attributes.snippets[].snippet`/代码段类型 | 嵌入的片段文本和匹配字段指示。 片段文本可包括突出显示标记。 |
| `data[].attributes.email` | 未在此操作中填充为顶级学习者搜索结果属性。 片段不是不受限制的电子邮件导出。 |
| `data[].relationships.model.data` | 实际的相关类型/ID。 共享关系是多态的；此操作支持的扩展面向用户。 |
| 已包括[] | 相关完整资源（在请求和可用时）；按类型和ID加入，而不是按搜索结果位置加入。 |

### 报告正文和错误信息

帖子、评论和回复的报告正文使用`data.type`=reportAbuse和`data.attributes.reason`作为字符串。 成功报告不会返回任何报告资源。 董事会报告是一项非机构行动。 对于已处理的请求失败，请读取[错误故障诊断](#errors)中描述的平面状态/标题/源信息，并仅在存在的情况下检查代码/errorId。

可以忽略未知属性，但已识别字段上的错误类型仍然可能会失败。 使用最小端点主体并在每次写入后确认预期值；不要将整个响应粘贴到PATCH中。

<a id="includes"></a>

## 使用include来检索相关信息

### 以不同方式读取链接和嵌入的属性

仅在操作发布和使用它的位置使用“包括”。 清理请求是不带包含查询的请求。 干净的响应仍然可以包含关系链接、嵌入对象或自动包含的提及用户。 以下缩写示例演示了要导航的键；它们不能保证返回每个链接对象或对等项属性。

| 响应位置 | 使用方式 |
| --- | --- |
| 数据或数据[] | 主要资源；同时保留类型和ID。 |
| `data.attributes` | 普通可读属性和嵌入对象。 |
| `data.relationships.<name>.data` | 相关的类型/ID链接。 链接标识符不是完全相关的对象。 |
| 已包括[] | 完全相关资源（如果可用）；按对（类型、id）匹配。 |
| 社交个人资料上的`attributes.user` / windownedStats | 嵌入的属性，而不是`relationships.user`或包含的用户包装。 将配置文件`data.id`用于用户ID。 |
| `attributes.resource`/针对内容的myPoll | 嵌入的值，而不是与单独包含的资源的ID链接。 |
| `meta.errors[]`（如果存在） | 成功的HTTP响应可以包含部分负载信息。 当相关链接无法解析时，也可以将其忽略。 |

在每个步骤中，将链接的&#x200B;**类型和ID一起**&#x200B;与包含的对象进行匹配。 ID单独或数组位置不匹配。 不要通过多元化资源类型来派生跟进URI。 使用本指南中所述的支持的详细信息或ID发现端点。

逗号通常在讨论区读取时请求同级关系路径，如createdBy，skills。 点跟随链，如skills.levels。 **讨论区用户搜索是例外情况：**&#x200B;每个请求使用一个点分隔路径；不要将其模型扩展与逗号合并。

| 示例包括 | 含义 |
| --- | --- |
| createdBy，skills | 讨论区创建者及相关技能。 |
| skills.levels | 依次选择讨论区技能、关联的技能级别。 |
| parent.parent | 评论意见：先是它的帖子，然后是帖子董事会。 对于回复：先发表评论，然后发表评论。 |
| parent.parent.parent | 要获得回复，请发表评论、帖子，然后讨论区。 |
| model.manager | 对于讨论区用户搜索：首先搜索链接用户，然后在允许的情况下搜索该用户的经理。 |
| `data.relationships.parent` | 不正确：响应容器键不包括 — 路径段。 |
| `attributes.resource` | 包含语法不正确： resource是要读取的嵌入属性，而不是要发送的响应路径表达式。 |

添加包含时，保留原始过滤器、顺序和页面大小。 当包含上下文发生更改时，从第一页开始，并在后续操作时保留相同的上下文。 正常页面的最大值仍为10。 对于讨论区用户搜索，每个包含路径最多可以有7个点分隔段。

### 包括按操作和角色提供的支持

| # | 操作 | 学习者包括 | 管理员包含 | 扩展/备用 | Inspect的关键 |
| --- | --- | --- | --- | --- | --- |
| 1 | `GET /socialProfiles` | 未发布/使用 | 不可用 | 从返回的特性中直接读取user和windowsStats。 | `data[].attributes.user` / windowsStats |
| 2 | `GET /socialProfiles/{id}` | 未发布/使用 | 不可用 | 从返回的特性中直接读取user和windowsStats。 | `data.attributes.user` / windowsStats |
| 3 | `GET /socialProfiles/{id}/followed` | 未发布/使用 | 不可用 | 从返回的特性中直接读取user和windowsStats。 | `data[].attributes.user` / windowsStats |
| 4 | `GET /socialProfiles/{id}/followers` | 未发布/使用 | 不可用 | 从返回的特性中直接读取user和windowsStats。 | `data[].attributes.user` / windowsStats |
| 5 | `POST /socialProfiles/{id}/followers` | 未发布/使用 | 不可用 | 从返回的特性中直接读取user和windowsStats。 | 没有返回的资源正文。 |
| 6 | `DELETE /socialProfiles/{id}/followers` | 未发布/使用 | 不可用 | 从返回的特性中直接读取user和windowsStats。 | 没有返回的资源正文。 |
| 7 | `GET /boards` | 已发布 | 不可用 | createdBy；技能；然后是skills.levels | `data[].relationships.createdBy.data` / `relationships.skills.data[]` |
| 8 | `GET /boards/{id}` | 已发布 | 不可用 | createdBy；技能；然后是skills.levels | `data.relationships.createdBy.data` / `relationships.skills.data[]` |
| 9 | `POST /boards` | 未发布/使用 | 不可用 | 此写入内容中不包括任何内容；在适用的情况下使用其确认GET。 | 返回的资源链接不会向此写入操作添加包含查询。 |
| 10 | `PATCH /boards/{id}` | 未发布/使用 | 不可用 | 此写入内容中不包括任何内容；在适用的情况下使用其确认GET。 | 返回的资源链接不会向此写入操作添加包含查询。 |
| 11 | `DELETE /boards/{id}` | 未发布/使用 | 不可用 | 使用清理操作；未提供相关资源扩展。 | 不承诺作出包含响应。 |
| 12 | `POST /boards/{id}/favorite` | 未发布/使用 | 不可用 | 使用清理操作；未提供相关资源扩展。 | 不承诺作出包含响应。 |
| 13 | `DELETE /boards/{id}/favorite` | 未发布/使用 | 不可用 | 使用清理操作；未提供相关资源扩展。 | 不承诺作出包含响应。 |
| 14 | `GET /boards/{id}/moderators` | 已发布 | 不可用 | 帐户；允许的管理者或管理者。manager | `data[].relationships.account.data` / manager.data |
| 15 | `POST /boards/{id}/moderators` | 未发布/使用 | 不可用 | 此写入内容中不包括任何内容；在适用的情况下使用其确认GET。 | 没有返回的资源正文。 |
| 16 | `GET /boards/{id}/users` | 已发布 | 不可用 | 帐户；允许的管理者或管理者。manager | `data[].relationships.account.data` / manager.data |
| 17 | `POST /boards/{id}/users` | 未发布/使用 | 不可用 | 此写入内容中不包括任何内容；在适用的情况下使用其确认GET。 | 没有返回的资源正文。 |
| 18 | `POST /boards/{id}/reportAbuse` | 未发布/使用 | 不可用 | 使用清理操作；未提供相关资源扩展。 | 不承诺作出包含响应。 |
| 19 | `POST /boards/{id}/views` | 已发布但被忽略 | 不可用 | 单独使用`GET /boards/{id}`获取相关讨论区数据。 | 不返回任何正文。 |
| 20 | `GET /social/board/{boardId}/user/search` | 已发布 | 不可用 | 每个调用都有一个路径：模型，在允许的情况下则为model.manager | `data[].relationships.model.data` |
| 21 | `GET /boards/{id}/posts` | 已发布 | 不可用 | parent；createdBy；然后parent.skills或parent.createdBy | `data[].relationships.parent.data` / createdBy.data |
| 22 | `POST /boards/{id}/posts` | 未发布/使用 | 不可用 | 此写入内容中不包括任何内容；在适用的情况下使用其确认GET。 | 返回的资源链接不会向此写入操作添加包含查询。 |
| 23 | `GET /posts` | 已发布 | 不可用 | parent；createdBy；然后parent.skills或parent.createdBy | `data[].relationships.parent.data` / createdBy.data |
| 24 | `GET /posts/{id}` | 已发布 | 不可用 | parent；createdBy；然后parent.skills或parent.createdBy | `data.relationships.parent.data` / createdBy.data |
| 25 | `PATCH /posts/{id}` | 未发布/使用 | 不可用 | 此写入内容中不包括任何内容；在适用的情况下使用其确认GET。 | 返回的资源链接不会向此写入操作添加包含查询。 |
| 26 | `DELETE /posts/{id}` | 未发布/使用 | 不可用 | 使用清理操作；未提供相关资源扩展。 | 不承诺作出包含响应。 |
| 27 | `POST /posts/{id}/pollvote` | 未发布/使用 | 不可用 | 使用清理操作；未提供相关资源扩展。 | 不承诺作出包含响应。 |
| 28 | `POST /posts/{id}/reportAbuse` | 未发布/使用 | 不可用 | 此写入内容中不包括任何内容；在适用的情况下使用其确认GET。 | 没有返回的资源正文。 |
| 29 | `POST /posts/{id}/vote` | 未发布/使用 | 不可用 | 使用清理操作；未提供相关资源扩展。 | 不承诺作出包含响应。 |
| 30 | `DELETE /posts/{id}/vote` | 未发布/使用 | 不可用 | 使用清理操作；未提供相关资源扩展。 | 不承诺作出包含响应。 |
| 31 | `GET /posts/{id}/comments` | 已发布 | 不可用 | parent； createdBy；然后parent.parent | `data[].relationships.parent.data` / createdBy.data |
| 32 | `POST /posts/{id}/comments` | 未发布/使用 | 不可用 | 此写入内容中不包括任何内容；在适用的情况下使用其确认GET。 | 返回的资源链接不会向此写入操作添加包含查询。 |
| 33 | `GET /comments/{id}` | 已发布 | 不可用 | parent； createdBy；然后parent.parent | `data.relationships.parent.data` / createdBy.data |
| 34 | `PATCH /comments/{id}` | 未发布/使用 | 不可用 | 此写入内容中不包括任何内容；在适用的情况下使用其确认GET。 | 返回的资源链接不会向此写入操作添加包含查询。 |
| 35 | `DELETE /comments/{id}` | 未发布/使用 | 不可用 | 使用清理操作；未提供相关资源扩展。 | 不承诺作出包含响应。 |
| 36 | `POST /comments/{id}/reportAbuse` | 未发布/使用 | 不可用 | 此写入内容中不包括任何内容；在适用的情况下使用其确认GET。 | 没有返回的资源正文。 |
| 37 | `POST /comments/{id}/vote` | 未发布/使用 | 不可用 | 使用清理操作；未提供相关资源扩展。 | 不承诺作出包含响应。 |
| 38 | `DELETE /comments/{id}/vote` | 未发布/使用 | 不可用 | 使用清理操作；未提供相关资源扩展。 | 不承诺作出包含响应。 |
| 39 | `GET /comments/{id}/replies` | 已发布 | 不可用 | parent； createdBy；然后parent.parent.parent | `data[].relationships.parent.data` / createdBy.data |
| 40 | `POST /comments/{id}/replies` | 未发布/使用 | 不可用 | 此写入内容中不包括任何内容；在适用的情况下使用其确认GET。 | 返回的资源链接不会向此写入操作添加包含查询。 |
| 41 | `GET /replies/{id}` | 已发布 | 不可用 | parent； createdBy；然后parent.parent.parent | `data.relationships.parent.data` / createdBy.data |
| 42 | `PATCH /replies/{id}` | 未发布/使用 | 不可用 | 此写入内容中不包括任何内容；在适用的情况下使用其确认GET。 | 返回的资源链接不会向此写入操作添加包含查询。 |
| 43 | `DELETE /replies/{id}` | 未发布/使用 | 不可用 | 使用清理操作；未提供相关资源扩展。 | 不承诺作出包含响应。 |
| 44 | `POST /replies/{id}/reportAbuse` | 未发布/使用 | 不可用 | 此写入内容中不包括任何内容；在适用的情况下使用其确认GET。 | 没有返回的资源正文。 |
| 45 | `POST /replies/{id}/vote` | 未发布/使用 | 不可用 | 使用清理操作；未提供相关资源扩展。 | 不承诺作出包含响应。 |
| 46 | `DELETE /replies/{id}/vote` | 未发布/使用 | 不可用 | 使用清理操作；未提供相关资源扩展。 | 不承诺作出包含响应。 |

### 讨论区：创建者、技能和技能级别

使用`learner:read`和`GET /boards`返回的讨论区ID。 讨论区列表的数据[]下显示相同字段。 将每个示例ID替换为测试帐户中的值。

#### 从干净的讨论区通话开始

```http
GET https://learningmanager.adobe.com/primeapi/v2/boards/72101
```

```json
{
  "data": {
    "id": "72101",
    "type": "board",
    "attributes": {
      "name": "API Practice",
      "visibility": "PUBLIC"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "skills": {
        "data": [
          {
            "id": "5107",
            "type": "skill"
          }
        ]
      }
    }
  }
}
```

读取`data.attributes.name`和可用的链接。 `data.relationships.createdBy.data`是用户标识符；`data.relationships.skills.data[]`包含技能标识符。 此示例仅用于链接，不能保证干净的响应从不包含包含的对象。

#### 添加创建者

```http
GET https://learningmanager.adobe.com/primeapi/v2/boards/72101?include=createdBy
```

```json
{
  "data": {
    "id": "72101",
    "type": "board",
    "attributes": {
      "name": "API Practice",
      "visibility": "PUBLIC"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "skills": {
        "data": [
          {
            "id": "5107",
            "type": "skill"
          }
        ]
      }
    }
  },
  "included": [
    {
      "id": "48213",
      "type": "user",
      "attributes": {
        "name": "Jordan Lee",
        "avatarUrl": "https://example.com/avatars/48213.png"
      }
    }
  ]
}
```

跟随type=user/id=48213的createdBy.data，在included中找到该对，并读取匹配用户的`attributes.name`。 不读取位于`relationships.createdBy.data.attributes`的完整用户。

#### 在创作者的旁边添加技能

```http
GET https://learningmanager.adobe.com/primeapi/v2/boards/72101?include=createdBy,skills
```

```json
{
  "data": {
    "id": "72101",
    "type": "board",
    "attributes": {
      "name": "API Practice",
      "visibility": "PUBLIC"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "skills": {
        "data": [
          {
            "id": "5107",
            "type": "skill"
          }
        ]
      }
    }
  },
  "included": [
    {
      "id": "48213",
      "type": "user",
      "attributes": {
        "name": "Jordan Lee",
        "avatarUrl": "https://example.com/avatars/48213.png"
      }
    },
    {
      "id": "5107",
      "type": "skill",
      "attributes": {
        "name": "API Integration",
        "state": "Active"
      },
      "relationships": {
        "levels": {
          "data": [
            {
              "id": "5107_1",
              "type": "skillLevel"
            }
          ]
        }
      }
    }
  ]
}
```

使用type=skill跟踪每个skills.data[]标识符。 读取匹配技能的`attributes.name`/状态及其级别链接。 技能定义ID来自`GET /skills`；技能级别ID来自返回的级别链接或`GET /skills/{skillId}?include=levels`。

#### 从技能继续到级别

```http
GET https://learningmanager.adobe.com/primeapi/v2/boards/72101?include=createdBy,skills.levels
```

```json
{
  "data": {
    "id": "72101",
    "type": "board",
    "attributes": {
      "name": "API Practice",
      "visibility": "PUBLIC"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "skills": {
        "data": [
          {
            "id": "5107",
            "type": "skill"
          }
        ]
      }
    }
  },
  "included": [
    {
      "id": "48213",
      "type": "user",
      "attributes": {
        "name": "Jordan Lee",
        "avatarUrl": "https://example.com/avatars/48213.png"
      }
    },
    {
      "id": "5107",
      "type": "skill",
      "attributes": {
        "name": "API Integration",
        "state": "Active"
      },
      "relationships": {
        "levels": {
          "data": [
            {
              "id": "5107_1",
              "type": "skillLevel"
            }
          ]
        }
      }
    },
    {
      "id": "5107_1",
      "type": "skillLevel",
      "attributes": {
        "name": "Foundation",
        "level": "1",
        "maxCredits": 10
      },
      "relationships": {
        "skill": {
          "data": {
            "id": "5107",
            "type": "skill"
          }
        }
      }
    }
  ]
}
```

首先按类型/ID匹配讨论区 — >技能，然后按照该技能的`relationships.levels.data[]`选择type=skillLevel/id=5107_1。 读取级别。`attributes.level` 以字符串形式表示，以数字形式表示maxCredits。 示例级别ID是说明性返回值；不要从技能ID构建该值。

### 帖子：主董事会和董事会技能

使用来自`GET /boards/{id}/posts`或`GET /posts`的帖子ID。 在展开列表响应时，保留列表的显式排序和状态过滤器。

#### 阅读不包含以下内容的帖子

```http
GET https://learningmanager.adobe.com/primeapi/v2/posts/93101
```

```json
{
  "data": {
    "id": "93101",
    "type": "post",
    "attributes": {
      "text": "Which checks help before posting to a private board?",
      "postingType": "QUESTION"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "72101",
          "type": "board"
        }
      }
    }
  }
}
```

读取`data.type`=post和`data.relationships.parent.data`。 父级具有type=board，而非type=post。 此链接为后续的板读取提供板ID。

#### 解析父讨论区

```http
GET https://learningmanager.adobe.com/primeapi/v2/posts/93101?include=parent
```

```json
{
  "data": {
    "id": "93101",
    "type": "post",
    "attributes": {
      "text": "Which checks help before posting to a private board?",
      "postingType": "QUESTION"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "72101",
          "type": "board"
        }
      }
    }
  },
  "included": [
    {
      "id": "72101",
      "type": "board",
      "attributes": {
        "name": "API Practice",
        "visibility": "PUBLIC"
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "skills": {
          "data": [
            {
              "id": "5107",
              "type": "skill"
            }
          ]
        }
      }
    }
  ]
}
```

在included中匹配parent.data type=board/id=72101。 阅读该讨论区的`attributes.name`及其自己的创建者/技能链接。

#### 延伸至董事会技能

```http
GET https://learningmanager.adobe.com/primeapi/v2/posts/93101?include=parent,parent.skills
```

```json
{
  "data": {
    "id": "93101",
    "type": "post",
    "attributes": {
      "text": "Which checks help before posting to a private board?",
      "postingType": "QUESTION"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "72101",
          "type": "board"
        }
      }
    }
  },
  "included": [
    {
      "id": "72101",
      "type": "board",
      "attributes": {
        "name": "API Practice",
        "visibility": "PUBLIC"
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "skills": {
          "data": [
            {
              "id": "5107",
              "type": "skill"
            }
          ]
        }
      }
    },
    {
      "id": "5107",
      "type": "skill",
      "attributes": {
        "name": "API Integration",
        "state": "Active"
      },
      "relationships": {
        "levels": {
          "data": [
            {
              "id": "5107_1",
              "type": "skillLevel"
            }
          ]
        }
      }
    }
  ]
}
```

第二个路径从讨论区的`relationships.skills.data[]`继续，而不是从帖子的属性继续。 Match type=skill/id=5107 ，并读取其名称。 parent.skills.levels可以继续处理返回的同一技能级别关系（如有）。

### 注释：帖子，然后讨论区

#### 从干净利落的评论开始

```http
GET https://learningmanager.adobe.com/primeapi/v2/comments/112101
```

```json
{
  "data": {
    "id": "112101",
    "type": "comment",
    "attributes": {
      "text": "Check the board audience and permitted access."
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48214",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "93101",
          "type": "post"
        }
      }
    }
  }
}
```

该注释的父链接为type=post/id=93101。 其createdBy链接标识注释所有者，而不是提问帖子所有者。

#### 解决帖子

```http
GET https://learningmanager.adobe.com/primeapi/v2/comments/112101?include=parent
```

```json
{
  "data": {
    "id": "112101",
    "type": "comment",
    "attributes": {
      "text": "Check the board audience and permitted access."
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48214",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "93101",
          "type": "post"
        }
      }
    }
  },
  "included": [
    {
      "id": "93101",
      "type": "post",
      "attributes": {
        "text": "Which checks help before posting to a private board?",
        "postingType": "QUESTION"
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "parent": {
          "data": {
            "id": "72101",
            "type": "board"
          }
        }
      }
    }
  ]
}
```

在包含中查找type=post/id=93101。 阅读postingType以及帖子自己的创建者和父链接。 这些键对单独授权的问答工作流程很有用。

#### 继续进入讨论区

```http
GET https://learningmanager.adobe.com/primeapi/v2/comments/112101?include=parent,parent.parent
```

```json
{
  "data": {
    "id": "112101",
    "type": "comment",
    "attributes": {
      "text": "Check the board audience and permitted access."
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48214",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "93101",
          "type": "post"
        }
      }
    }
  },
  "included": [
    {
      "id": "93101",
      "type": "post",
      "attributes": {
        "text": "Which checks help before posting to a private board?",
        "postingType": "QUESTION"
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "parent": {
          "data": {
            "id": "72101",
            "type": "board"
          }
        }
      }
    },
    {
      "id": "72101",
      "type": "board",
      "attributes": {
        "name": "API Practice",
        "visibility": "PUBLIC"
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "skills": {
          "data": [
            {
              "id": "5107",
              "type": "skill"
            }
          ]
        }
      }
    }
  ]
}
```

将包含的post的`relationships.parent.data`跟到type=board/id=72101。 匹配所包含的对并读取其名称。 请勿将parent.parent视为主要注释上的第二个父属性。

### 回复：评论、帖子和讨论区

#### 从干净的回复开始

```http
GET https://learningmanager.adobe.com/primeapi/v2/replies/121101
```

```json
{
  "data": {
    "id": "121101",
    "type": "reply",
    "attributes": {
      "text": "Use the returned IDs for the same account."
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48215",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "112101",
          "type": "comment"
        }
      }
    }
  }
}
```

回复的父链接为type=comment/id=112101。 它不是帖子或讨论区标识符。

#### 解决评论

```http
GET https://learningmanager.adobe.com/primeapi/v2/replies/121101?include=parent
```

```json
{
  "data": {
    "id": "121101",
    "type": "reply",
    "attributes": {
      "text": "Use the returned IDs for the same account."
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48215",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "112101",
          "type": "comment"
        }
      }
    }
  },
  "included": [
    {
      "id": "112101",
      "type": "comment",
      "attributes": {
        "text": "Check the board audience and permitted access."
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48214",
            "type": "user"
          }
        },
        "parent": {
          "data": {
            "id": "93101",
            "type": "post"
          }
        }
      }
    }
  ]
}
```

匹配包括的父注释。 阅读其文本和自身的帖子链接。 请勿将主要回复ID重用为注释ID。

#### 添加主页帖子

```http
GET https://learningmanager.adobe.com/primeapi/v2/replies/121101?include=parent,parent.parent
```

```json
{
  "data": {
    "id": "121101",
    "type": "reply",
    "attributes": {
      "text": "Use the returned IDs for the same account."
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48215",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "112101",
          "type": "comment"
        }
      }
    }
  },
  "included": [
    {
      "id": "112101",
      "type": "comment",
      "attributes": {
        "text": "Check the board audience and permitted access."
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48214",
            "type": "user"
          }
        },
        "parent": {
          "data": {
            "id": "93101",
            "type": "post"
          }
        }
      }
    },
    {
      "id": "93101",
      "type": "post",
      "attributes": {
        "text": "Which checks help before posting to a private board?",
        "postingType": "QUESTION"
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "parent": {
          "data": {
            "id": "72101",
            "type": "board"
          }
        }
      }
    }
  ]
}
```

将包含注释的parent.data更改为type=post/id=93101。 阅读帖子的文本、postingType和讨论区链接。

#### 继续进入讨论区

```http
GET https://learningmanager.adobe.com/primeapi/v2/replies/121101?include=parent,parent.parent,parent.parent.parent
```

```json
{
  "data": {
    "id": "121101",
    "type": "reply",
    "attributes": {
      "text": "Use the returned IDs for the same account."
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48215",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "112101",
          "type": "comment"
        }
      }
    }
  },
  "included": [
    {
      "id": "112101",
      "type": "comment",
      "attributes": {
        "text": "Check the board audience and permitted access."
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48214",
            "type": "user"
          }
        },
        "parent": {
          "data": {
            "id": "93101",
            "type": "post"
          }
        }
      }
    },
    {
      "id": "93101",
      "type": "post",
      "attributes": {
        "text": "Which checks help before posting to a private board?",
        "postingType": "QUESTION"
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "parent": {
          "data": {
            "id": "72101",
            "type": "board"
          }
        }
      }
    },
    {
      "id": "72101",
      "type": "board",
      "attributes": {
        "name": "API Practice",
        "visibility": "PUBLIC"
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "skills": {
          "data": [
            {
              "id": "5107",
              "type": "skill"
            }
          ]
        }
      }
    }
  ]
}
```

遍历回复 — >注释 — >帖子 — >讨论区，每个步骤的匹配类型和ID。 匹配的资源可以按包括的任何顺序显示。 路径是三个关系段，而不是三个JSON容器名称。

### 讨论区用户和版主列表

这两个名册都读取返回的用户资源，但它们代表不同的成员资格角色。 对include使用用户允许的关系；不请求include=board。 相同的扩展模式适用于/moderators。

#### 阅读完整的用户名册

```http
GET https://learningmanager.adobe.com/primeapi/v2/boards/72102/users?page[offset]=0&page[limit]=10
```

```json
{
  "data": [
    {
      "id": "48214",
      "type": "user",
      "attributes": {
        "name": "Casey Chen",
        "avatarUrl": "https://example.com/avatars/48214.png"
      }
    }
  ]
}
```

读取每个用户`data[].id`和所需的显示属性。 空名册本身并不验证委员会的存在或证明其他参与者的角色不存在。

#### 添加允许的帐户关系

```http
GET https://learningmanager.adobe.com/primeapi/v2/boards/72102/users?page[offset]=0&page[limit]=10&include=account
```

```json
{
  "data": [
    {
      "id": "48214",
      "type": "user",
      "attributes": {
        "name": "Casey Chen",
        "avatarUrl": "https://example.com/avatars/48214.png"
      },
      "relationships": {
        "account": {
          "data": {
            "id": "9011",
            "type": "account"
          }
        }
      }
    }
  ],
  "included": [
    {
      "id": "9011",
      "type": "account",
      "attributes": {
        "name": "Example Learning Account"
      }
    }
  ]
}
```

当帐户关系可用时，在包含中匹配type=account/id=9011。 从返回的用户帐户链接或`GET /user?include=account`获取帐户ID，而不是从社交个人资料嵌入的用户对象获取。 允许的管理器扩展遵循相同的用户链接模式；可能缺少专用对等管理器链。

### 讨论区用户搜索和多态模型

共享的searchResult资源具有多态模型关系。 在选择如何导航包含的对象之前，请先阅读实际的`relationships.model.data.type`/id。 此讨论区用户操作可扩展用户；更改“包括”不是搜索课程、目录或其他型号系列的方法。

#### 从纯粹的讨论区用户搜索开始

```http
GET https://learningmanager.adobe.com/primeapi/v2/social/board/72101/user/search?query=Casey&page[limit]=10
```

```json
{
  "data": [
    {
      "id": "48214",
      "type": "searchResult",
      "attributes": {
        "name": "Casey Chen",
        "modelType": "user"
      },
      "relationships": {
        "model": {
          "data": {
            "id": "48214",
            "type": "user"
          }
        }
      }
    }
  ]
}
```

主要类型为searchResult，而模型链接为type=user。 使用模型链接进行匹配，而不是假定每个主ID都属于任意用户/资源类型。

#### 请求链接用户

```http
GET https://learningmanager.adobe.com/primeapi/v2/social/board/72101/user/search?query=Casey&page[limit]=10&include=model
```

```json
{
  "data": [
    {
      "id": "48214",
      "type": "searchResult",
      "attributes": {
        "name": "Casey Chen",
        "modelType": "user"
      },
      "relationships": {
        "model": {
          "data": {
            "id": "48214",
            "type": "user"
          }
        }
      }
    }
  ],
  "included": [
    {
      "id": "48214",
      "type": "user",
      "attributes": {
        "name": "Casey Chen",
        "avatarUrl": "https://example.com/avatars/48214.png"
      }
    }
  ]
}
```

匹配model.data type=user/id=48214并读取包含的用户的`attributes.name`。 此操作不会填充顶级学习者搜索结果电子邮件属性。

#### 在允许的情况下，扩展为一个经理路径

```http
GET https://learningmanager.adobe.com/primeapi/v2/social/board/72101/user/search?query=Casey&page[limit]=10&include=model.manager
```

```json
{
  "data": [
    {
      "id": "48214",
      "type": "searchResult",
      "attributes": {
        "name": "Casey Chen",
        "modelType": "user"
      },
      "relationships": {
        "model": {
          "data": {
            "id": "48214",
            "type": "user"
          }
        }
      }
    }
  ],
  "included": [
    {
      "id": "48214",
      "type": "user",
      "attributes": {
        "name": "Casey Chen",
        "avatarUrl": "https://example.com/avatars/48214.png"
      },
      "relationships": {
        "manager": {
          "data": {
            "id": "48216",
            "type": "user"
          }
        }
      }
    },
    {
      "id": "48216",
      "type": "user",
      "attributes": {
        "name": "Taylor Morgan",
        "avatarUrl": "https://example.com/avatars/48216.png"
      }
    }
  ]
}
```

如果返回允许的链接，则首先将该用户的`relationships.manager.data`与type=user/id=48216匹配。 管理器ID来自返回的链接或单独授权的用户读取。 这是一个条件形状示例；当没有连接时，不会创建管理器。 使用路径model.manager，而不是include=model，model.manager。

### 无需创建关系即可读取嵌入的内容

```json
{
  "data": {
    "id": "93102",
    "type": "post",
    "attributes": {
      "postingType": "POLL",
      "text": "Which check should be completed first?",
      "otherData": "[{\"id\":1,\"text\":\"Check board visibility\",\"resourceId\":null},{\"id\":2,\"text\":\"Check caller access\",\"resourceId\":null}]",
      "myPoll": {
        "optionId": 2,
        "dateCreated": "2026-10-21T11:00:00.000Z"
      },
      "resource": {
        "contentType": "FILE",
        "data": "https://example.com/social/test-file.pdf",
        "sourceUrl": "https://example.com/social/test-file.pdf",
        "state": "SUCCESS",
        "duration": 0
      }
    }
  }
}
```

在此缩写形状中， myPoll和资源是嵌入的属性。 将myPoll.optionId读取为返回的选择，将resource.data读取为资源值/URL。 这两个对象都没有提供一个ID用作这五个组中的单独资源筛选器。 选项ID来自帖子的otherData字符串表示的选项；请在投票中使用这些实际选项ID之一。 示例URL是虚拟值，而不是已上传的现成资源。

### 处理缺失和部分相关数据

1. 区分缺少的关系键、显式null/空链接、没有完整对象的标识符以及可用的包含对象。 不创建缺少的属性。
2. 如果存在链接，则按类型和ID匹配；如果没有可用的匹配，则保持关系未解析，而不是声明链接对象不存在。
3. 返回时Inspect `meta.errors`，请记住，也可以忽略未解析的链接。 200响应不能证明每个请求的扩展都已完成。
4. 使用正确的授权详细信息端点单独解析必要数据。 请保留相同的帐户/区域，并且不要将持有者令牌发送到未批准的返回来源。
5. 管理员或讨论区参与者：检查UI中的底层对象和受众，看有没有正版访问/数据问题。 集成更正了无效路径；作者无法覆盖对等项可见性或令牌范围。

<a id="social-profile"></a>

## 社交个人资料API

阅读社交统计数据并关注他人。 社交个人资料ID与用户ID相同，但社交个人资料结果取决于可用的社交统计数据。

<a id="endpoint-1"></a>

### 端点1

**GET/socialProfiles**

通过可选的计数后时间窗口，阅读按社交点数或帖子计数排序的社交资料。

**访问和评分**

| 项目 | 要求 |
| --- | --- |
| 学习者上下文 | 可用于`learner:read` |
| 管理上下文 | 不可用。 管理员OAuth授权不授权此操作。 |
| 发布率 | 每分钟15个请求 |

**在呼叫之前**

为目标帐户使用学习者令牌。 将此排名视为帐户范围的社交活动视图，而不是UI范围排行榜的副本或不受限制的目录。

**参数**

| 姓名 | 位置 | 必填项 | 类型/默认 | 使用和ID源 |
| --- | --- | --- | --- | --- |
| 页面[偏移] | 查询 | 否 | 整数；默认值0 | 要跳过的记录数。 请使用非负值。 |
| 第[页限制] | 查询 | 否 | 整数；默认值10 | 正常最大值10，带或不带include。 请使用正页面大小。 |
| 排序 | 查询 | 否 | 字符串；默认 — socialPoints | 允许的值： socialPoints、-socialPoints、postCount、-postCount。 |
| filter.window | 查询 | 否 | 字符串；默认allTime | 允许的值： allTime、7、14、30。 应用于已打开的帖子计数，而不是终生社交点数。 |

**请求**

```http
GET https://learningmanager.adobe.com/primeapi/v2/socialProfiles?page[offset]=0&page[limit]=10&sort=-socialPoints&filter.window=7
```

**请求正文**

**无正文。** 使用显示的路径和查询参数。

**响应**

200没问题。 缩写的响应；可见属性取决于返回的记录。

```json
{
  "data": [
    {
      "id": "48213",
      "type": "socialProfile",
      "attributes": {
        "commentCount": 7,
        "followerCount": 3,
        "postCount": 9,
        "socialPoints": 120,
        "user": {
          "name": "Jordan Lee",
          "avatarUrl": "https://example.com/avatars/48213.png"
        },
        "windowedStats": {
          "postCount": 3
        }
      }
    }
  ]
}
```

**分页、排序和包含**

| 特色 | 支持 |
| --- | --- |
| 分页 | 偏移；默认偏移0和限制10；正常最大值10。 |
| 排序 | 使用四个允许的排序值。 前导减号选择相应的降序。 |
| 学习者包括 | 未发布或未使用。 用户详细信息和windowsStats是嵌入的属性，而不是包含扩展。 |
| 管理员包括 | 不可用；操作在管理员上下文中不可用。 |

**错误和后续步骤**

| HTTP | 响应标题 | 条件/详细信息 | 故障排除 |
| --- | --- | --- | --- |
| 401 | 未经授权的访问 | 检查学习者授权和允许的访问权限。 | [按顺序排列的步骤](#error-auth) |
| 400 | 超出页面限制 | 正常的最大页数是10。 | [按顺序排列的步骤](#error-page) |
| 400 | 请求错误。 检查URL、参数和标题 | 更正负页值和无效查询值。 | [按顺序排列的步骤](#error-format) |
| 400 | 字段类型不正确 | 使用支持的sort and filter.window值。 | [按顺序排列的步骤](#error-query-values) |
| 400 | 不支持的媒体类型 | 更正Accept（接受）和Content-Type（对于JSON写入）。 | [按顺序排列的步骤](#error-media) |

**确认结果**

读取`data[].id`和`data[].attributes`。 用户名位于`attributes.user.name`。 为请求的窗口读取`attributes.windowedStats.postCount`，为返回的社交点读取`attributes.socialPoints`。

**使用说明**

- 不读取`attributes.user.id`：嵌入的用户对象忽略其ID。 配置文件`data.id`是用户ID。
- 该窗口会更改计数后的统计信息，而不是终生社交点数总数。 如果排序或窗口发生变化，请启动新的页面序列。

<a id="endpoint-2"></a>

### 端点2

**GET/socialProfiles/{id}**

读取一个用户的社交统计和嵌入的用户详细信息。

**访问和评分**

| 项目 | 要求 |
| --- | --- |
| 学习者上下文 | 可用于`learner:read` |
| 管理上下文 | 不可用。 管理员OAuth授权不授权此操作。 |
| 发布率 | 每分钟15个请求 |

**在呼叫之前**

从`GET /user`、`GET /users`或配置文件列表中获取用户ID。 仅帐户用户记录并不能保证社交统计数据记录。

**参数**

| 姓名 | 位置 | 必填项 | 类型/默认 | 使用和ID源 |
| --- | --- | --- | --- | --- |
| ID | 路径 | 是 | 字符串 | `GET /user`、`GET /users`或`GET /socialProfiles`的用户ID。 |

**请求**

```http
GET https://learningmanager.adobe.com/primeapi/v2/socialProfiles/48213
```

**请求正文**

**无正文。** 使用显示的路径和查询参数。

**响应**

200正常，带有一个socialProfile资源。 简写的成功形状：

```json
{
  "data": {
    "id": "48213",
    "type": "socialProfile",
    "attributes": {
      "commentCount": 7,
      "followerCount": 3,
      "postCount": 9,
      "socialPoints": 120,
      "user": {
        "name": "Jordan Lee",
        "avatarUrl": "https://example.com/avatars/48213.png"
      },
      "windowedStats": {
        "postCount": 9
      }
    }
  }
}
```

**分页、排序和包含**

| 特色 | 支持 |
| --- | --- |
| 分页 | 不适用。 |
| 排序 | 不适用。 |
| 学习者包括 | 未发布或未使用。 用户详细信息和windowsStats是嵌入的属性，而不是包含扩展。 |
| 管理员包括 | 不可用；操作在管理员上下文中不可用。 |

**错误和后续步骤**

| HTTP | 响应标题 | 条件/详细信息 | 故障排除 |
| --- | --- | --- | --- |
| 401 | 未经授权的访问 | 检查学习者授权和允许的访问权限。 | [按顺序排列的步骤](#error-auth) |
| 400 | 对象不存在 | 请求的社交个人资料结果不可用。 | [按顺序排列的步骤](#error-object) |
| 400 | 一般错误。 检查您的输入。 | 更正格式错误的数字用户ID。 | [按顺序排列的步骤](#error-format) |
| 400 | 不支持的媒体类型 | 更正Accept（接受）和Content-Type（对于JSON写入）。 | [按顺序排列的步骤](#error-media) |

**确认结果**

将`data.id`作为用户ID读取。 阅读`data.attributes`下的统计信息和`data.attributes.user`下的用户详细信息。 无需链接`data.relationships.user`即可读取嵌入用户。

**使用说明**

- 此处未发布filter.window参数；请对选定的后期计数窗口使用列表终结点。
- 此API不可用于编辑帐户用户的姓名、电子邮件或个人简历。

<a id="endpoint-3"></a>

### 端点3

**GET/socialProfiles/{id}/已关注**

列出经过身份验证的学习者所关注的人员。

**访问和评分**

| 项目 | 要求 |
| --- | --- |
| 学习者上下文 | 可用于`learner:read` |
| 管理上下文 | 不可用。 管理员OAuth授权不授权此操作。 |
| 发布率 | 每分钟15个请求 |

**在呼叫之前**

使用相同的学习者令牌调用`GET /user`，并在路径中使用其`data.id`。 此操作是自定的。

**参数**

| 姓名 | 位置 | 必填项 | 类型/默认 | 使用和ID源 |
| --- | --- | --- | --- | --- |
| ID | 路径 | 是 | 字符串 | 需要具有此相同令牌的`GET /user`的当前用户ID。 |
| 页面[偏移] | 查询 | 否 | 整数；默认值0 | 要跳过的记录数。 请使用非负值。 |
| 第[页限制] | 查询 | 否 | 整数；默认值10 | 正常最大值10，带或不带include。 请使用正页面大小。 |
| 排序 | 查询 | 否 | 字符串；默认日期创建 | 允许的值： dateCreated和 — dateCreated。 对跟随关系的创建日期进行排序。 |

**请求**

```http
GET https://learningmanager.adobe.com/primeapi/v2/socialProfiles/48213/followed?page[offset]=0&page[limit]=10&sort=dateCreated
```

**请求正文**

**无正文。** 使用显示的路径和查询参数。

**响应**

使用socialProfile列表可获得200个。 空的数据数组可能表示学习者未关注匹配的人员。

```json
{
  "data": [
    {
      "id": "48214",
      "type": "socialProfile",
      "attributes": {
        "commentCount": 7,
        "followerCount": 5,
        "postCount": 18,
        "socialPoints": 150,
        "user": {
          "name": "Casey Chen",
          "avatarUrl": "https://example.com/avatars/48214.png"
        },
        "windowedStats": {
          "postCount": 18
        }
      }
    }
  ]
}
```

**分页、排序和包含**

| 特色 | 支持 |
| --- | --- |
| 分页 | 偏移；默认值0/10；正常最大值10。 |
| 排序 | dateCreated或 — dateCreated；缺省日期创建。 |
| 学习者包括 | 未发布或未使用。 用户详细信息和windowsStats是嵌入的属性，而不是包含扩展。 |
| 管理员包括 | 不可用；操作在管理员上下文中不可用。 |

**错误和后续步骤**

| HTTP | 响应标题 | 条件/详细信息 | 故障排除 |
| --- | --- | --- | --- |
| 401 | 未经授权的访问 | 检查学习者授权和允许的访问权限。 | [按顺序排列的步骤](#error-auth) |
| 400 | 超出页面限制 | 正常的最大页数是10。 | [按顺序排列的步骤](#error-page) |
| 400 | 请求错误。 检查URL、参数和标题 | 更正负页值和无效查询值。 | [按顺序排列的步骤](#error-format) |
| 400 | 用户不匹配 | 路径变量中的用户与当前用户不匹配 | [按顺序排列的步骤](#error-self) |
| 400 | 字段类型不正确 | 使用支持的排序值。 | [按顺序排列的步骤](#error-query-values) |
| 400 | 不支持的媒体类型 | 更正Accept（接受）和Content-Type（对于JSON写入）。 | [按顺序排列的步骤](#error-media) |

**确认结果**

每个`data[].id`都是调用方关注的用户。 将该ID用于其社交个人资料或单独授权用户阅读。

**使用说明**

- API引用描述可以说明相反的方向。 此路径返回呼叫者所跟随的人员。
- 请勿替换他人的ID，即使此人在UI中可见。

<a id="endpoint-4"></a>

### 端点4

**GET/socialProfiles/{id}/followers**

列出跟踪路径中标识的用户的人员。

**访问和评分**

| 项目 | 要求 |
| --- | --- |
| 学习者上下文 | 可用于`learner:read` |
| 管理上下文 | 不可用。 管理员OAuth授权不授权此操作。 |
| 发布率 | 每分钟15个请求 |

**在呼叫之前**

在同一帐户中使用`GET /users`、`GET /user`或`GET /socialProfiles`返回的目标用户ID。

**参数**

| 姓名 | 位置 | 必填项 | 类型/默认 | 使用和ID源 |
| --- | --- | --- | --- | --- |
| ID | 路径 | 是 | 字符串 | `GET /user`、`GET /users`或`GET /socialProfiles`的用户ID。 |
| 页面[偏移] | 查询 | 否 | 整数；默认值0 | 要跳过的记录数。 请使用非负值。 |
| 第[页限制] | 查询 | 否 | 整数；默认值10 | 正常最大值10，带或不带include。 请使用正页面大小。 |
| 排序 | 查询 | 否 | 字符串；默认日期创建 | 允许的值： dateCreated和 — dateCreated。 对跟随关系的创建日期进行排序。 |

**请求**

```http
GET https://learningmanager.adobe.com/primeapi/v2/socialProfiles/48214/followers?page[offset]=0&page[limit]=10&sort=dateCreated
```

**请求正文**

**无正文。** 使用显示的路径和查询参数。

**响应**

使用socialProfile列表可获得200个。 缩写形状：

```json
{
  "data": [
    {
      "id": "48213",
      "type": "socialProfile",
      "attributes": {
        "commentCount": 7,
        "followerCount": 3,
        "postCount": 9,
        "socialPoints": 120,
        "user": {
          "name": "Jordan Lee",
          "avatarUrl": "https://example.com/avatars/48213.png"
        },
        "windowedStats": {
          "postCount": 3
        }
      }
    }
  ]
}
```

**分页、排序和包含**

| 特色 | 支持 |
| --- | --- |
| 分页 | 偏移；默认值0/10；正常最大值10。 |
| 排序 | dateCreated或 — dateCreated；缺省日期创建。 |
| 学习者包括 | 未发布或未使用。 用户详细信息和windowsStats是嵌入的属性，而不是包含扩展。 |
| 管理员包括 | 不可用；操作在管理员上下文中不可用。 |

**错误和后续步骤**

| HTTP | 响应标题 | 条件/详细信息 | 故障排除 |
| --- | --- | --- | --- |
| 401 | 未经授权的访问 | 检查学习者授权和允许的访问权限。 | [按顺序排列的步骤](#error-auth) |
| 400 | 超出页面限制 | 正常的最大页数是10。 | [按顺序排列的步骤](#error-page) |
| 400 | 请求错误。 检查URL、参数和标题 | 更正负页值和无效查询值。 | [按顺序排列的步骤](#error-format) |
| 400 | 字段类型不正确 | 使用支持的排序值。 | [按顺序排列的步骤](#error-query-values) |
| 400 | 一般错误。 检查您的输入。 | 更正格式错误的数字用户ID。 | [按顺序排列的步骤](#error-format) |
| 400 | 不支持的媒体类型 | 更正Accept（接受）和Content-Type（对于JSON写入）。 | [按顺序排列的步骤](#error-media) |

**确认结果**

每个`data[].id`标识路径用户的关注者。 空列表不能确定帐户用户不存在。

**使用说明**

- API引用描述可以说明相反的方向。 此路径返回目标的关注者，而不是目标的关注者列表。

<a id="endpoint-5"></a>

### 端点5

**POST/socialProfiles/{id}/followers**

关注当前帐户中的活动用户作为经过身份验证的学习者。

**访问和评分**

| 项目 | 要求 |
| --- | --- |
| 学习者上下文 | 可用于`learner:write` |
| 管理上下文 | 不可用。 管理员OAuth授权不授权此操作。 |
| 发布率 | 每分钟15个请求 |

**在呼叫之前**

选择其他测试用户。 从`GET /users`或`GET /users/{id}`获取目标ID并检查预期帐户和活动用户。 确认GET还需要`learner:read`。

**参数**

| 姓名 | 位置 | 必填项 | 类型/默认 | 使用和ID源 |
| --- | --- | --- | --- | --- |
| ID | 路径 | 是 | 字符串 | 要关注的目标用户ID，从`GET /users`或`GET /users/{id}`。 |

**请求**

```http
POST https://learningmanager.adobe.com/primeapi/v2/socialProfiles/48214/followers
```

**请求正文**

**无正文。** 使用显示的路径和查询参数。

**响应**

已创建201，无响应正文。 不应返回个人资料或跟进记录ID。

```http
HTTP/1.1 201 Created
```

**分页、排序和包含**

| 特色 | 支持 |
| --- | --- |
| 分页 | 不适用。 |
| 排序 | 不适用。 |
| 学习者包括 | 未发布或未使用。 用户详细信息和windowsStats是嵌入的属性，而不是包含扩展。 |
| 管理员包括 | 不可用；操作在管理员上下文中不可用。 |

**错误和后续步骤**

| HTTP | 响应标题 | 条件/详细信息 | 故障排除 |
| --- | --- | --- | --- |
| 401 | 未经授权的访问 | 检查学习者授权和允许的访问权限。 | [按顺序排列的步骤](#error-auth) |
| 400 | 对象不存在 | 目标不是此帐户中可用的活动用户。 | [按顺序排列的步骤](#error-object) |
| 400 | 一般错误。 检查您的输入。 | 更正格式错误的目标用户ID。 | [按顺序排列的步骤](#error-format) |
| 400 | 不支持的媒体类型 | 更正Accept（接受）和Content-Type（对于JSON写入）。 | [按顺序排列的步骤](#error-media) |

**确认结果**

使用`learner:read`，使用来自`GET /user`的调用方ID呼叫`GET /socialProfiles/48213/followed`。 按配置文件`data.id`查找后跟目标，根据需要跟踪偏移页。

**使用说明**

- 成功响应为201，而不是API引用的通用200声明。
- 请勿添加未记录的请求正文，或假定重复跟随是幂等重试。 在出现不确定的结果后，请先阅读以下列表。

<a id="endpoint-6"></a>

### 端点6

**DELETE/socialProfiles/{id}/followers**

停止以经过身份验证的学习者身份关注目标用户。

**访问和评分**

| 项目 | 要求 |
| --- | --- |
| 学习者上下文 | 可用于`learner:write` |
| 管理上下文 | 不可用。 管理员OAuth授权不授权此操作。 |
| 发布率 | 每分钟15个请求 |

**在呼叫之前**

请使用目标用户ID，而不是调用方ID或构造的跟随 — 记录ID。 在对帐不确定的先前请求时，请先阅读来电者的以下列表。

**参数**

| 姓名 | 位置 | 必填项 | 类型/默认 | 使用和ID源 |
| --- | --- | --- | --- | --- |
| ID | 路径 | 是 | 字符串 | 要取消关注的目标用户ID，来自`GET /users`或调用方的`GET /socialProfiles/{id}/followed`列表。 |

**请求**

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/socialProfiles/48214/followers
```

**请求正文**

**无正文。** 使用显示的路径和查询参数。

**响应**

204无内容。 没有JSON响应正文。

```http
HTTP/1.1 204 No Content
```

**分页、排序和包含**

| 特色 | 支持 |
| --- | --- |
| 分页 | 不适用。 |
| 排序 | 不适用。 |
| 学习者包括 | 未发布或未使用。 用户详细信息和windowsStats是嵌入的属性，而不是包含扩展。 |
| 管理员包括 | 不可用；操作在管理员上下文中不可用。 |

**错误和后续步骤**

| HTTP | 响应标题 | 条件/详细信息 | 故障排除 |
| --- | --- | --- | --- |
| 401 | 未经授权的访问 | 检查学习者授权和允许的访问权限。 | [按顺序排列的步骤](#error-auth) |
| 400 | 对象不存在 | 目标用户在当前帐户中不可用。 | [按顺序排列的步骤](#error-object) |
| 400 | 一般错误。 检查您的输入。 | 更正目标用户ID或格式错误的请求。 | [按顺序排列的步骤](#error-format) |
| 400 | 不支持的媒体类型 | 更正Accept（接受）和Content-Type（对于JSON写入）。 | [按顺序排列的步骤](#error-media) |

**确认结果**

使用`learner:read`，调用调用方的`GET /socialProfiles/{id}/followed`，并检查目标是否不再位于返回的以下序列中。

**使用说明**

- 成功响应为204，而不是API参考中显示的通用200。
- 不要使用`DELETE /socialProfiles/{id}`；这不是此系列中的操作。

<a id="board"></a>

## 讨论区API

发现讨论区并使用支持的讨论区详细信息、收藏夹、用户成员资格、版主、视图和讨论区用户搜索。 用户和版主列表代表不同的成员资格角色，而不是一个完整的参与者名册。

<a id="endpoint-7"></a>

### 端点7

**GET/讨论区**

使用支持的筛选器和排序，列出在当前帐户和来电者上下文中可见的讨论区。

**访问和评分**

| 项目 | 要求 |
| --- | --- |
| 学习者上下文 | 可用于`learner:read` |
| 管理上下文 | 不可用。 管理员OAuth授权不授权此操作。 |
| 发布率 | 每分钟10个请求 |

**在呼叫之前**

请使用预期的学习者上下文。 在应用这些筛选器之前，请从`GET /user`或`GET /users`获取创建者ID并从`GET /skills`获取技能定义ID。

**参数**

| 姓名 | 位置 | 必填项 | 类型/默认 | 使用和ID源 |
| --- | --- | --- | --- | --- |
| 包括 | 查询 | 否 | 字符串 | 相关路径，如createdBy和skills。 |
| 页面[偏移] | 查询 | 否 | 整数；默认值0 | 要跳过的记录数。 请使用非负值。 |
| 第[页限制] | 查询 | 否 | 整数；默认值10 | 正常最大值10，带或不带include。 请使用正页面大小。 |
| 排序 | 查询 | 否 | 字符串；默认名称 | 允许： name、-name、-dateCreated、-dateUpdated、-relevance、-dateCreated、-dateUpdated、-activityDate、-activityDate。 |
| filter.boardType | 查询 | 否 | 字符串 | 允许：我的讨论区、收藏的讨论区。 忽略普通可见讨论区列表。 |
| ids | 查询 | 否 | 逗号分隔的ID；最多10个 | `GET /boards`返回的讨论区ID；帐户和可见性约束仍然适用。 |
| filter.createdBy | 查询 | 否 | 用户ID字符串 | 创建者ID来自`GET /user`或`GET /users`。 |
| filter.state | 查询 | 否 | 字符串 | 允许：活动、已删除。 故意为活动讨论区视图设置ACTIVE 。 |
| filter.board.skills | 查询 | 否 | 逗号分隔的技能ID | 来自`GET /skills`的活动技能定义ID。 在筛选前验证它们。 |

**请求**

```http
GET https://learningmanager.adobe.com/primeapi/v2/boards?page[offset]=0&page[limit]=10&sort=name&filter.state=ACTIVE
```

**请求正文**

**无正文。** 使用显示的路径和查询参数。

**响应**

200点，附上讨论区列表。 缩写形状：

```json
{
  "data": [
    {
      "id": "72101",
      "type": "board",
      "attributes": {
        "name": "API Practice",
        "description": "Share practical API integration questions.",
        "richTextdescription": "Share practical API integration questions.",
        "visibility": "PUBLIC",
        "state": "ACTIVE",
        "postingAllowed": true,
        "isFavorite": false,
        "postCount": 4,
        "viewsCount": 12,
        "userCount": 3
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "skills": {
          "data": [
            {
              "id": "5107",
              "type": "skill"
            }
          ]
        }
      }
    }
  ]
}
```

**分页、排序和包含**

| 特色 | 支持 |
| --- | --- |
| 分页 | 偏移；默认值0/10；正常端点10。 发布的ID批最多包含10个ID，可以绕过普通分页。 |
| 排序 | 使用列出的排序值；默认名称。 选择activityDate或 — activityDate以进行活动排序。 |
| 学习者包括 | 已发布。 从createdBy或skills开始；合并这些阅读上的同级路径，并扩展skills.levels，以便返回相关的技能级别。 |
| 管理员包括 | 不可用；操作在管理员上下文中不可用。 |

**错误和后续步骤**

| HTTP | 响应标题 | 条件/详细信息 | 故障排除 |
| --- | --- | --- | --- |
| 401 | 未经授权的访问 | 检查学习者授权和允许的访问权限。 | [按顺序排列的步骤](#error-auth) |
| 400 | 超出页面限制 | 正常的最大页数是10。 | [按顺序排列的步骤](#error-page) |
| 400 | 请求错误。 检查URL、参数和标题 | 更正负页值和无效查询值。 | [按顺序排列的步骤](#error-format) |
| 400 | 请求错误。 检查URL、参数和标题 | 超过10个ids查询条目。 | [按顺序排列的步骤](#error-ids) |
| 400 | 字段类型不正确 | 不支持的筛选器或排序值。 | [按顺序排列的步骤](#error-query-values) |
| 400 | 请求错误。 检查URL、参数和标题 | 包含路径无效。 | [按顺序排列的步骤](#error-include) |
| 400 | 不支持的媒体类型 | 更正Accept（接受）和Content-Type（对于JSON写入）。 | [按顺序排列的步骤](#error-media) |

**确认结果**

阅读`data[].id`以了解后续讨论区操作。 在演示操作之前，请检查可见性、状态、postingAllowed和返回的关系。

**使用说明**

- MyBoards包含学习者创建或参与的讨论区以及相关的私人会员资格；FavoriteBoards是快捷键/收藏夹视图。 无限制帐户导出也不是。
- “我的讨论区”和“收藏的讨论区”选择活动讨论区。 将任一类别与filter.state=DELETED组合将产生空结果。
- 如果所有讨论区技能过滤器ID均不存在，则过滤器可能会失效，并返回未过滤的讨论区。 在将其用作受众或内容过滤器之前，请验证技能ID。

<a id="endpoint-8"></a>

### 端点8

**GET/boards/{id}**

阅读所选讨论区及其相关创建者和技能链接。

**访问和评分**

| 项目 | 要求 |
| --- | --- |
| 学习者上下文 | 可用于`learner:read` |
| 管理上下文 | 不可用。 管理员OAuth授权不授权此操作。 |
| 发布率 | 每分钟15个请求 |

**在呼叫之前**

使用返回的讨论区ID，而不是post ID或收藏的快捷键ID。 使用要查看此讨论区的学习者上下文。

**参数**

| 姓名 | 位置 | 必填项 | 类型/默认 | 使用和ID源 |
| --- | --- | --- | --- | --- |
| ID | 路径 | 是 | 字符串 | 讨论区ID `GET /boards`或讨论区创建响应`data.id`。 |
| 包括 | 查询 | 否 | 字符串 | 从createdBy或skills开始；然后使用支持的嵌套关系。 |

**请求**

```http
GET https://learningmanager.adobe.com/primeapi/v2/boards/72101
```

**请求正文**

**无正文。** 使用显示的路径和查询参数。

**响应**

200 OK（含主板资源）。 缩写形状：

```json
{
  "data": {
    "id": "72101",
    "type": "board",
    "attributes": {
      "name": "API Practice",
      "description": "Share practical API integration questions.",
      "richTextdescription": "Share practical API integration questions.",
      "visibility": "PUBLIC",
      "state": "ACTIVE",
      "postingAllowed": true,
      "isFavorite": false,
      "postCount": 4,
      "viewsCount": 12,
      "userCount": 3
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "skills": {
        "data": [
          {
            "id": "5107",
            "type": "skill"
          }
        ]
      }
    }
  }
}
```

**分页、排序和包含**

| 特色 | 支持 |
| --- | --- |
| 分页 | 不适用。 |
| 排序 | 不适用。 |
| 学习者包括 | 已发布。 从createdBy或skills开始；合并这些阅读上的同级路径，并扩展skills.levels，以便返回相关的技能级别。 |
| 管理员包括 | 不可用；操作在管理员上下文中不可用。 |

**错误和后续步骤**

| HTTP | 响应标题 | 条件/详细信息 | 故障排除 |
| --- | --- | --- | --- |
| 401 | 未经授权的访问 | 检查学习者授权和允许的访问权限。 | [按顺序排列的步骤](#error-auth) |
| 401 | 未经授权的访问 | 该呼叫者无法使用讨论区，或者可见的讨论区查找没有匹配项。 | [按顺序排列的步骤](#error-board-missing) |
| 400 | 对象不存在 | 无法返回请求的讨论区结果或相关对象。 | [按顺序排列的步骤](#error-object) |
| 400 | 请求错误。 检查URL、参数和标题 | 包含路径无效。 | [按顺序排列的步骤](#error-include) |
| 400 | 不支持的媒体类型 | 更正Accept（接受）和Content-Type（对于JSON写入）。 | [按顺序排列的步骤](#error-media) |

**确认结果**

将`data.id`作为讨论区ID读取。 将`relationships.createdBy.data`用于创建者链接，将`relationships.skills.data[]`用于技能定义链接。 当请求和可用时，将包含完整的相关对象。

**使用说明**

- 不要将postingAllowed视为OAuth授予或编辑他人内容的权限。
- 私人讨论区访问权限不是通过偏好讨论区创建的。

<a id="endpoint-9"></a>

### 端点9

**POST/讨论区**

创建一个具有名称、受众可见性和技能关联的讨论区。

**访问和评分**

| 项目 | 要求 |
| --- | --- |
| 学习者上下文 | 可用于`learner:read`，`learner:write` |
| 管理上下文 | 不可用。 管理员OAuth授权不授权此操作。 |
| 发布率 | 每分钟15个请求 |

**在呼叫之前**

管理员：启用社交学习，确认呼叫者的讨论区创建权限，并确认活动技能。 开发人员：将技能ID 5107替换为来自`GET /skills`的活动数字技能定义ID。 使用测试帐户，但不提供创建ID。

**参数**

| 姓名 | 位置 | 必填项 | 类型/默认 | 使用和ID源 |
| --- | --- | --- | --- | --- |
| 正文 | 主体 | 是 | JSON数据对象 | type=board；所需的名称、可见性和非空技能链接。 |

**请求**

```http
POST https://learningmanager.adobe.com/primeapi/v2/boards
```

**请求正文**

用test-account值替换示例值。 将此JSON粘贴为单独的请求正文：

```json
{
  "data": {
    "type": "board",
    "attributes": {
      "name": "API Practice",
      "description": "Share practical API integration questions.",
      "visibility": "PUBLIC",
      "state": "ACTIVE"
    },
    "relationships": {
      "skills": {
        "data": [
          {
            "id": "5107",
            "type": "skill"
          }
        ]
      }
    }
  }
}
```

| 正文字段 | 要求 |
| --- | --- |
| `data.type` | 展示板。 |
| `data.id` | 创建时省略。 |
| `data.attributes.name` | 必需；裁切后不为空。 |
| `data.attributes.visibility` | 必需：公共、私有或受限。 |
| `data.relationships.skills.data[]` | 所需的非空技能链接；来自`GET /skills`的ID，类型为=技能。 |
| `data.attributes.description` / richTextdescription | 可选说明。 非空richTextdescription优先；保留其发布名称中的小写d。 |
| `data.attributes.state` | 该示例故意发送ACTIVE。 不要发送“已删除”或“已弃用”。 |
| createdBy /所有者字段 | 调用方用于创建。 请勿使用这些字段作为其他用户创建讨论区。 |

**响应**

200与创建的讨论区相符。 简写的成功形状：

```json
{
  "data": {
    "id": "72101",
    "type": "board",
    "attributes": {
      "name": "API Practice",
      "description": "Share practical API integration questions.",
      "richTextdescription": "Share practical API integration questions.",
      "visibility": "PUBLIC",
      "state": "ACTIVE",
      "postingAllowed": true,
      "isFavorite": false,
      "postCount": 4,
      "viewsCount": 12,
      "userCount": 3
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "skills": {
        "data": [
          {
            "id": "5107",
            "type": "skill"
          }
        ]
      }
    }
  }
}
```

**分页、排序和包含**

| 特色 | 支持 |
| --- | --- |
| 分页 | 不适用。 |
| 排序 | 不适用。 |
| 学习者包括 | 未发布或未使用此操作。 |
| 管理员包括 | 不可用；操作在管理员上下文中不可用。 |

**错误和后续步骤**

| HTTP | 响应标题 | 条件/详细信息 | 故障排除 |
| --- | --- | --- | --- |
| 401 | 未经授权的访问 | 检查学习者授权和允许的访问权限。 | [按顺序排列的步骤](#error-auth) |
| 400 | 字段缺失/字段值不正确/请求错误。 检查URL、参数和标题 | 正确的名称、可见性、正文ID和键入的字段。 | [按顺序排列的步骤](#error-board-body) |
| 400 | 字段类型不正确 | 使用发布的字段类型和关系类型。 | [按顺序排列的步骤](#error-body) |
| 400 | 请求错误。 检查URL、参数和标头/对象不存在 | 创建ID或者缺失、格式错误或不可用的技能ID。 | [按顺序排列的步骤](#error-board-create) |
| 400 | 不支持的媒体类型 | 更正Accept（接受）和Content-Type（对于JSON写入）。 | [按顺序排列的步骤](#error-media) |
| 400 | 为属性/正文提供的格式无效，请检查您的输入负载 | JSON格式不正确或请求正文无法读取。 | [按顺序排列的步骤](#error-json-format) |

**确认结果**

读取返回`data.id`，然后返回`GET /boards/{id}`。 检查名称、可见性、状态和`relationships.skills`。 如果POST失败或超时，请在重试之前检查最近调用者创建的讨论区。

**使用说明**

- 需要名称、可见性和有效的技能关联；引用的仅名称措辞不完整。
- 失败的请求可能会离开没有预期技能关联的讨论区。 检查现有结果并在适当的情况下使用允许的PATCH，而不是盲目地重复POST。
- 请勿在此技能定义链接中使用复合技能级别示例ID。

<a id="endpoint-10"></a>

### 终结点10

**PATCH/boards/{id}**

更新支持的详细信息，并在提供替换讨论区的技能关联列表时。

**访问和评分**

| 项目 | 要求 |
| --- | --- |
| 学习者上下文 | 可用于`learner:read`，`learner:write` |
| 管理上下文 | 不可用。 管理员OAuth授权不授权此操作。 |
| 发布率 | 每分钟15个请求 |

**在呼叫之前**

首先阅读当前讨论区。 在路径和正文中使用其`data.id`；保留非空的名称和预期的可见性。 从`GET /skills`中检索每个替换技能ID。

**参数**

| 姓名 | 位置 | 必填项 | 类型/默认 | 使用和ID源 |
| --- | --- | --- | --- | --- |
| ID | 路径 | 是 | 字符串 | 讨论区ID `GET /boards`或讨论区创建响应`data.id`。 |
| 正文 | 主体 | 是 | JSON数据对象 | type=board；匹配`data.id`；此PATCH需要名称和可见性。 |

**请求**

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/boards/72101
```

**请求正文**

用test-account值替换示例值。 将此JSON粘贴为单独的请求正文：

```json
{
  "data": {
    "id": "72101",
    "type": "board",
    "attributes": {
      "name": "API Practice Updated",
      "visibility": "PUBLIC",
      "description": "Discuss API integration examples and questions."
    },
    "relationships": {
      "skills": {
        "data": [
          {
            "id": "5107",
            "type": "skill"
          },
          {
            "id": "5108",
            "type": "skill"
          }
        ]
      }
    }
  }
}
```

| 正文字段 | 要求 |
| --- | --- |
| `data.id` | 必需，并且必须等于路径中的讨论区ID。 |
| `data.type` | 展示板。 |
| `data.attributes.name` | 需要非空名称；此PATCH不是无名称编辑。 |
| `data.attributes.visibility` | 必需的PUBLIC、PRIVATE或RESTRICTED。 |
| `data.relationships.skills.data[]` | 有效技能定义ID的可选非空替换列表。 忽略关系以保持技能关联不变。 |
| description / richTextdescription | 可选；非空richTextdescription优先。 |
| 或 | 不要写入“已删除”或“已弃用”。 使用DELETE进行删除。 |

**响应**

200与生成的讨论区相符。 缩写形状：

```json
{
  "data": {
    "id": "72101",
    "type": "board",
    "attributes": {
      "name": "API Practice Updated",
      "description": "Discuss API integration examples and questions.",
      "richTextdescription": "Discuss API integration examples and questions.",
      "visibility": "PUBLIC",
      "state": "ACTIVE",
      "postingAllowed": true,
      "isFavorite": false,
      "postCount": 4,
      "viewsCount": 12,
      "userCount": 3
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "skills": {
        "data": [
          {
            "id": "5107",
            "type": "skill"
          },
          {
            "id": "5108",
            "type": "skill"
          }
        ]
      }
    }
  }
}
```

**分页、排序和包含**

| 特色 | 支持 |
| --- | --- |
| 分页 | 不适用。 |
| 排序 | 不适用。 |
| 学习者包括 | 未发布或未使用此操作。 |
| 管理员包括 | 不可用；操作在管理员上下文中不可用。 |

**错误和后续步骤**

| HTTP | 响应标题 | 条件/详细信息 | 故障排除 |
| --- | --- | --- | --- |
| 401 | 未经授权的访问 | 检查学习者授权和允许的访问权限。 | [按顺序排列的步骤](#error-auth) |
| 400 | 字段缺失/字段值不正确/请求错误。 检查URL、参数和标题 | 正确的名称、可见性、正文ID和键入的字段。 | [按顺序排列的步骤](#error-board-body) |
| 400 | 字段类型不正确 | 使用发布的字段类型和关系类型。 | [按顺序排列的步骤](#error-body) |
| 400 | 对象不存在 | 数字技能ID不存在、不活动或不可用。 | [按顺序排列的步骤](#error-object) |
| 400 | 请求错误。 检查URL、参数和标题 | 该讨论区不是用于此编辑的活动讨论区。 | [按顺序排列的步骤](#error-board-missing) |
| 400 | 不支持的媒体类型 | 更正Accept（接受）和Content-Type（对于JSON写入）。 | [按顺序排列的步骤](#error-media) |
| 400 | 为属性/正文提供的格式无效，请检查您的输入负载 | JSON格式不正确或请求正文无法读取。 | [按顺序排列的步骤](#error-json-format) |

**确认结果**

`GET /boards/72101`并按类型和ID比较预期属性和技能链接。 重新读取每个请求的更改；仅200响应不能证明所有提供的字段都已更改。

**使用说明**

- 提供有效的技能链接将替换关联集，而不是简单地附加一个技能。 空技能数据数组将被拒绝；省略操作将保留当前集。
- 非数字技能ID可能会以静默方式跳过关联更新。 验证所有技能ID并验证返回的关联。
- 可读计数器、日期、isFavorite和postingAllowed不是通过此PATCH进行编辑的。

<a id="endpoint-11"></a>

### 终结点11

**DELETE/boards/{id}**

通过支持的删除操作删除所选讨论区。

**访问和评分**

| 项目 | 要求 |
| --- | --- |
| 学习者上下文 | 可用于`learner:write` |
| 管理上下文 | 不可用。 管理员OAuth授权不授权此操作。 |
| 发布率 | 每分钟15个请求 |

**在呼叫之前**

阅读并确认目标主板和测试帐户中预期的破坏性操作。 删除前，请保留返回的讨论区ID和名称。

**参数**

| 姓名 | 位置 | 必填项 | 类型/默认 | 使用和ID源 |
| --- | --- | --- | --- | --- |
| ID | 路径 | 是 | 字符串 | 讨论区ID `GET /boards`或讨论区创建响应`data.id`。 |

**请求**

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/boards/72101
```

**请求正文**

**无正文。** 使用显示的路径和查询参数。

**响应**

204无内容，无讨论区JSON正文。

```http
HTTP/1.1 204 No Content
```

**分页、排序和包含**

| 特色 | 支持 |
| --- | --- |
| 分页 | 不适用。 |
| 排序 | 不适用。 |
| 学习者包括 | 未发布或未使用此操作。 |
| 管理员包括 | 不可用；操作在管理员上下文中不可用。 |

**错误和后续步骤**

| HTTP | 响应标题 | 条件/详细信息 | 故障排除 |
| --- | --- | --- | --- |
| 401 | 未经授权的访问 | 检查学习者授权和允许的访问权限。 | [按顺序排列的步骤](#error-auth) |
| 400 | 对象不存在 | 当前帐户中不存在讨论区ID。 | [按顺序排列的步骤](#error-object) |
| 400 | 删除失败。 检查输入。 | 未找到讨论区：： `<boardId>`，包括已被删除的讨论区。 | [按顺序排列的步骤](#error-delete) |
| 400 | 不支持的媒体类型 | 更正Accept（接受）和Content-Type（对于JSON写入）。 | [按顺序排列的步骤](#error-media) |

**确认结果**

使用单独授权的讨论区详细信息或阅读的讨论区列表来协调其状态。 如果在可见处返回已删除的讨论区，请检查`attributes.state`。 请勿使用不相关的400或401作为成功删除的证据。

**使用说明**

- 不要期望在API引用的通用200响应下显示讨论区响应模型。
- 删除收藏夹是不同的操作，不会删除讨论区。

<a id="endpoint-12"></a>

### 端点12

**POST/boards/{id}/favorite**

将所选讨论区添加到来电者最喜爱的快捷方式。

**访问和评分**

| 项目 | 要求 |
| --- | --- |
| 学习者上下文 | 可用于`learner:write` |
| 管理上下文 | 不可用。 管理员OAuth授权不授权此操作。 |
| 发布率 | 每分钟15个请求 |

**在呼叫之前**

从`GET /boards`获取活动讨论区ID并在路径中使用它。 确认GET需要`learner:read`。

**参数**

| 姓名 | 位置 | 必填项 | 类型/默认 | 使用和ID源 |
| --- | --- | --- | --- | --- |
| ID | 路径 | 是 | 字符串 | 讨论区ID `GET /boards`或讨论区创建响应`data.id`。 |

**请求**

```http
POST https://learningmanager.adobe.com/primeapi/v2/boards/72101/favorite
```

**请求正文**

**无正文。** 使用显示的路径和查询参数。

**响应**

已创建201，无响应正文。

```http
HTTP/1.1 201 Created
```

**分页、排序和包含**

| 特色 | 支持 |
| --- | --- |
| 分页 | 不适用。 |
| 排序 | 不适用。 |
| 学习者包括 | 未发布或未使用此操作。 |
| 管理员包括 | 不可用；操作在管理员上下文中不可用。 |

**错误和后续步骤**

| HTTP | 响应标题 | 条件/详细信息 | 故障排除 |
| --- | --- | --- | --- |
| 401 | 未经授权的访问 | 检查学习者授权和允许的访问权限。 | [按顺序排列的步骤](#error-auth) |
| 400 | 请求错误。 检查URL、参数和标题 | 未找到讨论区：： `<boardId>`；请选择一个活动讨论区。 | [按顺序排列的步骤](#error-board-missing) |
| 400 | 不支持的媒体类型 | 更正Accept（接受）和Content-Type（对于JSON写入）。 | [按顺序排列的步骤](#error-media) |

**确认结果**

使用`learner:read`阅读`GET /boards?filter.boardType=FavoriteBoards`或`GET /boards/{id}`并检查收藏的视图或`attributes.isFavorite`。

**使用说明**

- 这将创建一个收藏夹/快捷键，而不是私人讨论区访问或帖子订阅正文。
- 此操作不返回快捷键ID，删除路径也不需要。

<a id="endpoint-13"></a>

### 端点13

**DELETE/boards/{id}/favorite**

从来电者的常用快捷方式中删除选定讨论区。

**访问和评分**

| 项目 | 要求 |
| --- | --- |
| 学习者上下文 | 可用于`learner:write` |
| 管理上下文 | 不可用。 管理员OAuth授权不授权此操作。 |
| 发布率 | 每分钟15个请求 |

**在呼叫之前**

使用`GET /boards`返回的讨论区ID或其FavoriteBoards视图。 不要构造或传递快捷键ID。

**参数**

| 姓名 | 位置 | 必填项 | 类型/默认 | 使用和ID源 |
| --- | --- | --- | --- | --- |
| ID | 路径 | 是 | 字符串 | 讨论区ID来自`GET /boards`或`GET /boards?filter.boardType=FavoriteBoards`；不是快捷键ID。 |

**请求**

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/boards/72101/favorite
```

**请求正文**

**无正文。** 使用显示的路径和查询参数。

**响应**

已创建201，无响应正文。 此操作确实使用201成功删除。

```http
HTTP/1.1 201 Created
```

**分页、排序和包含**

| 特色 | 支持 |
| --- | --- |
| 分页 | 不适用。 |
| 排序 | 不适用。 |
| 学习者包括 | 未发布或未使用此操作。 |
| 管理员包括 | 不可用；操作在管理员上下文中不可用。 |

**错误和后续步骤**

| HTTP | 响应标题 | 条件/详细信息 | 故障排除 |
| --- | --- | --- | --- |
| 401 | 未经授权的访问 | 检查学习者授权和允许的访问权限。 | [按顺序排列的步骤](#error-auth) |
| 400 | 请求错误。 检查URL、参数和标题 | 未找到讨论区：： `<boardId>`；该操作检查活动讨论区。 | [按顺序排列的步骤](#error-board-missing) |
| 400 | 不支持的媒体类型 | 更正Accept（接受）和Content-Type（对于JSON写入）。 | [按顺序排列的步骤](#error-media) |

**确认结果**

使用`learner:read`阅读FavoriteBoards视图或讨论区详细信息，并检查生成的收藏夹状态。

**使用说明**

- API引用中的参数说明提及了一个快捷键ID；此路径使用讨论区ID。
- 不要将此成功标准化为204，或者期望返回资源。

<a id="endpoint-14"></a>

### 端点14

**GET/boards/{id}/moderators**

列出作为选定讨论区的版主记录的用户。

**访问和评分**

| 项目 | 要求 |
| --- | --- |
| 学习者上下文 | 可用于`learner:read` |
| 管理上下文 | 不可用。 管理员OAuth授权不授权此操作。 |
| 发布率 | 每分钟15个请求 |

**在呼叫之前**

使用来自`GET /boards`的讨论区ID。 当空的版主结果需要解释时，单独检查讨论区。

**参数**

| 姓名 | 位置 | 必填项 | 类型/默认 | 使用和ID源 |
| --- | --- | --- | --- | --- |
| ID | 路径 | 是 | 字符串 | 讨论区ID `GET /boards`或讨论区创建响应`data.id`。 |
| 包括 | 查询 | 否 | 字符串 | 用户关系，例如帐户或允许的管理员。 |
| 页面[偏移] | 查询 | 否 | 整数；默认值0 | 要跳过的记录数。 请使用非负值。 |
| 第[页限制] | 查询 | 否 | 整数；默认值10 | 正常最大值10，带或不带include。 请使用正页面大小。 |

**请求**

```http
GET https://learningmanager.adobe.com/primeapi/v2/boards/72101/moderators?page[offset]=0&page[limit]=10
```

**请求正文**

**无正文。** 使用显示的路径和查询参数。

**响应**

200可以使用用户列表，而不是讨论区资源。 缩写形状：

```json
{
  "data": [
    {
      "id": "48215",
      "type": "user",
      "attributes": {
        "name": "Morgan Rivera",
        "avatarUrl": "https://example.com/avatars/48215.png"
      }
    }
  ]
}
```

**分页、排序和包含**

| 特色 | 支持 |
| --- | --- |
| 分页 | 偏移；默认值0/10；正常端点10。 |
| 排序 | 不适用。 |
| 学习者包括 | 已发布此用户列表读取。 使用帐户或经理以及允许的嵌套用户关系。 这不包括=board。 |
| 管理员包括 | 不可用；操作在管理员上下文中不可用。 |

**错误和后续步骤**

| HTTP | 响应标题 | 条件/详细信息 | 故障排除 |
| --- | --- | --- | --- |
| 401 | 未经授权的访问 | 检查学习者授权和允许的访问权限。 | [按顺序排列的步骤](#error-auth) |
| 400 | 超出页面限制 | 正常的最大页数是10。 | [按顺序排列的步骤](#error-page) |
| 400 | 请求错误。 检查URL、参数和标题 | 更正负页值和无效查询值。 | [按顺序排列的步骤](#error-format) |
| 400 | 不支持的媒体类型 | 更正Accept（接受）和Content-Type（对于JSON写入）。 | [按顺序排列的步骤](#error-media) |

**确认结果**

读取每个用户`data.id`。 此列表是版主名册；使用单独的用户列表作为USER成员资格，创建By链接作为创建者。

**使用说明**

- 如果没有匹配的行（包括不存在的板），板ID可能会出现空的200列表。 它不能验证主板的存在。
- 此名册操作上未发布任何排序参数。
- 无效的`include`值不会在此操作上返回错误。 调用返回的200具有空`data`数组，与没有匹配用户的名册的响应相同。 如果使用`include`的请求返回空列表，请在您确定名册为空之前重复该请求，不使用`include`。

<a id="endpoint-15"></a>

### 端点15

**POST/boards/{id}/moderators**

向选定讨论区提交关于版主的个人用户标识符。

**访问和评分**

| 项目 | 要求 |
| --- | --- |
| 学习者上下文 | 可用于`learner:write` |
| 管理上下文 | 不可用。 管理员OAuth授权不授权此操作。 |
| 发布率 | 每分钟15个请求 |

**在呼叫之前**

使用允许来电者管理的讨论区。 从`GET /boards`获取讨论区ID，并从`GET /users`获取建议的版主ID。 在编写测试帐户之前，确认要在“社交学习”中填写人员和讨论区。

**参数**

| 姓名 | 位置 | 必填项 | 类型/默认 | 使用和ID源 |
| --- | --- | --- | --- | --- |
| ID | 路径 | 是 | 字符串 | 讨论区ID `GET /boards`或讨论区创建响应`data.id`。 |
| 正文 | 主体 | 是 | JSON数据数组 | 每个标识符都使用type=user和一个字符串用户ID。 |

**请求**

```http
POST https://learningmanager.adobe.com/primeapi/v2/boards/72101/moderators
```

**请求正文**

用test-account值替换示例值。 将此JSON粘贴为单独的请求正文：

```json
{
  "data": [
    {
      "type": "user",
      "id": "48215"
    }
  ]
}
```

| 正文字段 | 要求 |
| --- | --- |
| 数据 | 单个用户标识符的数组，而不是板对象。 |
| `data[].type` | 用户。 |
| `data[].id` | 所需的字符串用户ID来自`GET /users`或`GET /users/{id}`。 |

**响应**

204无内容，无响应正文。

```http
HTTP/1.1 204 No Content
```

**分页、排序和包含**

| 特色 | 支持 |
| --- | --- |
| 分页 | 不适用。 |
| 排序 | 不适用。 |
| 学习者包括 | 未发布或未使用此操作。 |
| 管理员包括 | 不可用；操作在管理员上下文中不可用。 |

**错误和后续步骤**

| HTTP | 响应标题 | 条件/详细信息 | 故障排除 |
| --- | --- | --- | --- |
| 401 | 未经授权的访问 | 检查学习者授权和允许的访问权限。 | [按顺序排列的步骤](#error-auth) |
| 400 | 数据对象缺失/字段类型不正确/缺少类型或ID。 检查您的输入。 | 标识符数组正文不正确。 | [按顺序排列的步骤](#error-members) |
| 400 | 不支持的媒体类型 | 更正Accept（接受）和Content-Type（对于JSON写入）。 | [按顺序排列的步骤](#error-media) |
| 400 | 为属性/正文提供的格式无效，请检查您的输入负载 | JSON格式不正确或请求正文无法读取。 | [按顺序排列的步骤](#error-json-format) |

**确认结果**

使用`learner:read`，`GET /boards/72101/moderators`并在审阅人列表中查找提交的用户ID，根据需要跟踪偏移量页。

**使用说明**

- API引用显示板形主体架构和通用200响应；此操作使用用户标识符数组并返回204。
- 空数据数组是no-op，无法证明主板已验证。 使用实际的版主名册进行确认。

<a id="endpoint-16"></a>

### 端点16

**GET/boards/{id}/users**

列出以讨论区的“用户”成员资格角色记录的用户。

**访问和评分**

| 项目 | 要求 |
| --- | --- |
| 学习者上下文 | 可用于`learner:read` |
| 管理上下文 | 不可用。 管理员OAuth授权不授权此操作。 |
| 发布率 | 每分钟15个请求 |

**在呼叫之前**

使用`GET /boards`中的讨论区ID。 对于私人讨论区工作流程，请单独阅读并确认预期的讨论区。

**参数**

| 姓名 | 位置 | 必填项 | 类型/默认 | 使用和ID源 |
| --- | --- | --- | --- | --- |
| ID | 路径 | 是 | 字符串 | 讨论区ID `GET /boards`或讨论区创建响应`data.id`。 |
| 包括 | 查询 | 否 | 字符串 | 用户关系，例如帐户或允许的管理员。 |
| 页面[偏移] | 查询 | 否 | 整数；默认值0 | 要跳过的记录数。 请使用非负值。 |
| 第[页限制] | 查询 | 否 | 整数；默认值10 | 正常最大值10，带或不带include。 请使用正页面大小。 |

**请求**

```http
GET https://learningmanager.adobe.com/primeapi/v2/boards/72102/users?page[offset]=0&page[limit]=10
```

**请求正文**

**无正文。** 使用显示的路径和查询参数。

**响应**

200确认，显示用户列表。 缩写形状：

```json
{
  "data": [
    {
      "id": "48214",
      "type": "user",
      "attributes": {
        "name": "Casey Chen",
        "avatarUrl": "https://example.com/avatars/48214.png"
      }
    }
  ]
}
```

**分页、排序和包含**

| 特色 | 支持 |
| --- | --- |
| 分页 | 偏移；默认值0/10；正常端点10。 |
| 排序 | 不适用。 |
| 学习者包括 | 已发布此用户列表读取。 使用帐户或经理以及允许的嵌套用户关系。 这不包括=board。 |
| 管理员包括 | 不可用；操作在管理员上下文中不可用。 |

**错误和后续步骤**

| HTTP | 响应标题 | 条件/详细信息 | 故障排除 |
| --- | --- | --- | --- |
| 401 | 未经授权的访问 | 检查学习者授权和允许的访问权限。 | [按顺序排列的步骤](#error-auth) |
| 400 | 超出页面限制 | 正常的最大页数是10。 | [按顺序排列的步骤](#error-page) |
| 400 | 请求错误。 检查URL、参数和标题 | 更正负页值和无效查询值。 | [按顺序排列的步骤](#error-format) |
| 400 | 不支持的媒体类型 | 更正Accept（接受）和Content-Type（对于JSON写入）。 | [按顺序排列的步骤](#error-media) |

**确认结果**

将`data[].id`作为用户ID读取。 在确认可能已是版主的人时，请单独检查`GET /boards/{id}/moderators`；这两个列表是不可互换的参与者名册。 仅从用户列表中缺席并不能证明该人员没有讨论区角色。 使用这两个列表的相关页并单独确认讨论区。

**使用说明**

- 此操作不发布排序。
- 无效的`include`值不会在此操作上返回错误。 此调用返回带空`data`数组的200，与没有匹配用户的列表返回相同的响应。 如果使用`include`的请求返回一个空列表，请在您确定该列表为空之前重复该请求（不包含`include`）。
- 空200结果不能证明讨论区存在、可访问或没有其他参与者角色。

<a id="endpoint-17"></a>

### 端点17

**POST/boards/{id}/users**

提交个人用户以成为私人讨论区会员。

**访问和评分**

| 项目 | 要求 |
| --- | --- |
| 学习者上下文 | 可用于`learner:write` |
| 管理上下文 | 不可用。 管理员OAuth授权不授权此操作。 |
| 发布率 | 每分钟15个请求 |

**在呼叫之前**

阅读允许来电者管理的私人讨论区。 将72102替换为其ID，将48214替换为来自`GET /users`的预期帐户用户ID。 使用测试帐户并确认目标受众。 在添加用户之前，检查该讨论区的现有“用户”和“版主”列表，并记录任何现有角色；该请求不能保证进行角色转换操作。

**参数**

| 姓名 | 位置 | 必填项 | 类型/默认 | 使用和ID源 |
| --- | --- | --- | --- | --- |
| ID | 路径 | 是 | 字符串 | 讨论区ID `GET /boards`或讨论区创建响应`data.id`。 |
| 正文 | 主体 | 是 | JSON数据数组 | 单个用户标识符，每个用户都具有type=user和字符串id。 |

**请求**

```http
POST https://learningmanager.adobe.com/primeapi/v2/boards/72102/users
```

**请求正文**

用test-account值替换示例值。 将此JSON粘贴为单独的请求正文：

```json
{
  "data": [
    {
      "type": "user",
      "id": "48214"
    }
  ]
}
```

| 正文字段 | 要求 |
| --- | --- |
| 数据 | 用户标识符数组。 |
| `data[].type` | user，而不是userGroup或board。 |
| `data[].id` | 所需的用户ID来自`GET /users`或`GET /users/{id}`。 |

**响应**

204无内容，无响应正文。

```http
HTTP/1.1 204 No Content
```

**分页、排序和包含**

| 特色 | 支持 |
| --- | --- |
| 分页 | 不适用。 |
| 排序 | 不适用。 |
| 学习者包括 | 未发布或未使用此操作。 |
| 管理员包括 | 不可用；操作在管理员上下文中不可用。 |

**错误和后续步骤**

| HTTP | 响应标题 | 条件/详细信息 | 故障排除 |
| --- | --- | --- | --- |
| 401 | 未经授权的访问 | 检查学习者授权和允许的访问权限。 | [按顺序排列的步骤](#error-auth) |
| 400 | 数据对象缺失/字段类型不正确/缺少类型或ID。 检查您的输入。 | 标识符正文不正确。 | [按顺序排列的步骤](#error-members) |
| 400 | 请求错误。 检查URL、参数和标题 | 公共或受限讨论区可见性阻止此用户添加路径。 | [按顺序排列的步骤](#error-member-visibility) |
| 400 | 对象不存在 | 无法找到此操作所选板。 | [按顺序排列的步骤](#error-board-missing) |
| 400 | 不支持的媒体类型 | 更正Accept（接受）和Content-Type（对于JSON写入）。 | [按顺序排列的步骤](#error-media) |
| 400 | 为属性/正文提供的格式无效，请检查您的输入负载 | JSON格式不正确或请求正文无法读取。 | [按顺序排列的步骤](#error-json-format) |

**确认结果**

1. 使用`learner:read`，阅读`GET /boards/72102/users`并在相关页面上将提交的用户ID与`data[].id`匹配。 此列表包含USER成员资格行。
2. 如果缺少ID或此人可能已是审阅人，请同时阅读`GET /boards/72102/moderators`并匹配相同的用户ID。 即使users-path请求返回HTTP 204，现有版主也只能出现在此列表中。
3. 记录该人员是已被确认为用户成员还是版主。 HTTP 204不证明已创建了新的USER行，也不证明现有版主已转换为常规成员。
4. 在UI中，向授权讨论区所有者或版主确认所选的私人讨论区和目标人员。 不要仅为了使ID显示在USER列表中而降级版主或更改讨论区可见性。

**使用说明**

- 正文是用户标识符数组，尽管存在板形参考架构。
- 这不是私人讨论区用户 — 组共享UI工作流程，不接受userGroup标识符。
- 空数据数组是主板验证之前的204 no-op；不要将其用作访问或存在性测试。

<a id="endpoint-18"></a>

### 端点18

**POST/boards/{id}/reportAbuse**

报告所选讨论区以了解支持的审核工作流程。

**访问和评分**

| 项目 | 要求 |
| --- | --- |
| 学习者上下文 | 可用于`learner:write` |
| 管理上下文 | 不可用。 管理员OAuth授权不授权此操作。 |
| 发布率 | 每分钟15个请求 |

**在呼叫之前**

使用来自`GET /boards`的有效讨论区ID并检查它是否是学习者要报告的讨论区。 请勿发送帖子、评论或回复ID。

**参数**

| 姓名 | 位置 | 必填项 | 类型/默认 | 使用和ID源 |
| --- | --- | --- | --- | --- |
| ID | 路径 | 是 | 字符串 | 讨论区ID `GET /boards`或讨论区创建响应`data.id`。 |

**请求**

```http
POST https://learningmanager.adobe.com/primeapi/v2/boards/72101/reportAbuse
```

**请求正文**

**无正文。** 使用显示的路径和查询参数。

**响应**

已创建201，无响应正文。

```http
HTTP/1.1 201 Created
```

**分页、排序和包含**

| 特色 | 支持 |
| --- | --- |
| 分页 | 不适用。 |
| 排序 | 不适用。 |
| 学习者包括 | 未发布或未使用此操作。 |
| 管理员包括 | 不可用；操作在管理员上下文中不可用。 |

**错误和后续步骤**

| HTTP | 响应标题 | 条件/详细信息 | 故障排除 |
| --- | --- | --- | --- |
| 401 | 未经授权的访问 | 检查学习者授权和允许的访问权限。 | [按顺序排列的步骤](#error-auth) |
| 400 | 请求错误。 检查URL、参数和标题 | 未找到讨论区：： `<boardId>`；讨论区必须处于活动状态才能执行此操作。 | [按顺序排列的步骤](#error-board-missing) |
| 400 | 不支持的媒体类型 | 更正Accept（接受）和Content-Type（对于JSON写入）。 | [按顺序排列的步骤](#error-media) |

**确认结果**

检查201结果中是否有意向的讨论区操作。 此操作不返回报告ID或在这五个组内提供报告状态读取终结点。

**使用说明**

- 没有针对董事会报告发布JSON原因正文。 内容发布/评论/回复报告使用不同的JSON正文操作。
- 请勿仅从此响应添加未记录的报告正文或承诺审阅完成。

<a id="endpoint-19"></a>

### 端点19

**POST/boards/{id}/views**

为所选讨论区注册查看操作。

**访问和评分**

| 项目 | 要求 |
| --- | --- |
| 学习者上下文 | 可用于`learner:write` |
| 管理上下文 | 不可用。 管理员OAuth授权不授权此操作。 |
| 发布率 | 每分钟15个请求 |

**在呼叫之前**

使用返回的讨论区ID以及允许查看的学习者上下文。 为确认而读取的详细信息需要`learner:read`。

**参数**

| 姓名 | 位置 | 必填项 | 类型/默认 | 使用和ID源 |
| --- | --- | --- | --- | --- |
| ID | 路径 | 是 | 字符串 | 讨论区ID `GET /boards`或讨论区创建响应`data.id`。 |
| 包括 | 查询 | 否 | 字符串 | 已发布，但被此非正文响应操作忽略。 省略。 |

**请求**

```http
POST https://learningmanager.adobe.com/primeapi/v2/boards/72101/views
```

**请求正文**

**无正文。** 使用显示的路径和查询参数。

**响应**

200正常，没有响应正文。

```http
HTTP/1.1 200 OK
```

**分页、排序和包含**

| 特色 | 支持 |
| --- | --- |
| 分页 | 不适用。 |
| 排序 | 不适用。 |
| 学习者包括 | 所发布的引用包含，但此操作忽略它并且不返回相关资源主体。 |
| 管理员包括 | 不可用；操作在管理员上下文中不可用。 |

**错误和后续步骤**

| HTTP | 响应标题 | 条件/详细信息 | 故障排除 |
| --- | --- | --- | --- |
| 401 | 未经授权的访问 | 检查学习者授权和允许的访问权限。 | [按顺序排列的步骤](#error-auth) |
| 401 | 未经授权的访问 | 调用此操作的用户看不到讨论区。 | [按顺序排列的步骤](#error-board-missing) |
| 400 | 不支持的媒体类型 | 更正Accept（接受）和Content-Type（对于JSON写入）。 | [按顺序排列的步骤](#error-media) |

**确认结果**

使用`learner:read`读取`GET /boards/72101`并在返回时检查`attributes.viewsCount`。 其他活动也可以更改计数器；计数器不是写入事务标识符。

**使用说明**

- 无体200表示成功，而不是JSON分析失败。
- 请勿使用重复调用作为不确定的写重试策略，或者假定返回板将用include扩展。

<a id="endpoint-20"></a>

### 端点20

**GET/social/board/{boardId}/user/search**

在讨论区上下文中搜索用户结果，包括名称/电子邮件片段匹配。

**访问和评分**

| 项目 | 要求 |
| --- | --- |
| 学习者上下文 | 可用于`learner:read` |
| 管理上下文 | 不可用。 管理员OAuth授权不授权此操作。 |
| 发布率 | 每分钟15个请求 |

**在呼叫之前**

使用来自`GET /boards`的讨论区ID和搜索词搜索目标帐户用户。 对于支持的扩展，一次请求一个模型路径。

**参数**

| 姓名 | 位置 | 必填项 | 类型/默认 | 使用和ID源 |
| --- | --- | --- | --- | --- |
| boardId | 路径 | 是 | 字符串 | 讨论区ID来自`GET /boards`或讨论区创建响应。 |
| 查询 | 查询 | 是 | 字符串 | 搜索词。 此参数表未指定最小字符长度。 |
| 包括 | 查询 | 否 | 字符串 | 一个路径，如model或model.manager；不多于7个点分隔段。 |
| 第[页限制] | 查询 | 否 | 整数；默认值10 | 正常最大值10，带或不带include。 |
| 页面[光标] | 查询 | 否 | 字符串 | 使用在links.next中返回的延续，在同一请求序列中保持不变。 |
| filter.snippetType | 查询 | 否 | 字符串；默认名称，电子邮件 | 用于搜索片段的字段。 使用已发布的默认值，除非帐户工作流程需要另一个受支持的请求。 |

**请求**

```http
GET https://learningmanager.adobe.com/primeapi/v2/social/board/72101/user/search?query=Casey&page[limit]=10
```

**请求正文**

**无正文。** 使用显示的路径和查询参数。

**响应**

使用searchResult资源时200正常。 缩写形状：

```json
{
  "data": [
    {
      "id": "48214",
      "type": "searchResult",
      "attributes": {
        "name": "Casey Chen",
        "snippets": [
          {
            "snippet": "<span>Casey</span> Chen",
            "snippetType": "name"
          }
        ]
      },
      "relationships": {
        "model": {
          "data": {
            "id": "48214",
            "type": "user"
          }
        }
      }
    }
  ]
}
```

**分页、排序和包含**

| 特色 | 支持 |
| --- | --- |
| 分页 | 光标；限制默认值/cap 10。 跟随links.next ，不要从用户ID创建光标。 |
| 排序 | 此操作上未发布任何排序参数。 |
| 学习者包括 | 已发布。 在允许的情况下，使用一个路径（如model），然后对model.manager使用一个单独的请求。 此处逗号组合扩展不是作为常规多路径查询处理的。 |
| 管理员包括 | 不可用；操作在管理员上下文中不可用。 |

**错误和后续步骤**

| HTTP | 响应标题 | 条件/详细信息 | 故障排除 |
| --- | --- | --- | --- |
| 401 | 未经授权的访问 | 检查学习者授权和允许的访问权限。 | [按顺序排列的步骤](#error-auth) |
| 400 | 超出页面限制 | 请使用不大于10的页面限制。 | [按顺序排列的步骤](#error-page) |
| 400 | 模型路径不存在/模型路径太长 | 包含路径不正确或包含七个以上的路径段。 | [按顺序排列的步骤](#error-include) |
| 400 | 缺少参数 | 缺少所需的查询。 | [按顺序排列的步骤](#error-format) |
| 400 | 不支持的媒体类型 | 更正Accept（接受）和Content-Type（对于JSON写入）。 | [按顺序排列的步骤](#error-media) |

**确认结果**

读取`data[].relationships.model.data.type`和ID。 对于此讨论区用户搜索，请解析用户链接，而不是将searchResult ID视为通用用户ID格式。 include=model时，匹配type=user，并且包含链接的id。

**使用说明**

- 共享的searchResult模型具有多态模型关系；此操作的扩展面向用户，而不是来自其他搜索系列的任意课程或目录。
- 片段可以包含高亮标注。 仅渲染预期的安全显示内容。
- 此读取不会创建用户提及或保证通知。

<a id="post"></a>

## Post API

创建和读取讨论区内容、更新拥有的活跃帖子、提交投票选择以及使用单独的投票和报告操作。 帖子ID不是其主板ID，其可读计数器不是可写进度字段。

<a id="endpoint-21"></a>

### 端点21

**GET/boards/{id}/posts**

列出所选讨论区下面的帖子，并根据需要明确状态和日期排序。

**访问和评分**

| 项目 | 要求 |
| --- | --- |
| 学习者上下文 | 可用于`learner:read` |
| 管理上下文 | 不可用。 管理员OAuth授权不授权此操作。 |
| 发布率 | 每分钟15个请求 |

**在呼叫之前**

从`GET /boards`或`GET /boards/{id}`获取讨论区ID。 请使用允许您阅读该讨论区的学习者上下文。

**参数**

| 姓名 | 位置 | 必填项 | 类型/默认 | 使用和ID源 |
| --- | --- | --- | --- | --- |
| ID | 路径 | 是 | 字符串 | 来自`GET /boards`的主板ID；不是帖子ID。 |
| 包括 | 查询 | 否 | 字符串 | 相关帖子路径，如parent和createdBy。 |
| 页面[偏移] | 查询 | 否 | 整数；默认值0 | 要跳过的记录数。 请使用非负值。 |
| 第[页限制] | 查询 | 否 | 整数；默认值10 | 正常最大值10，带或不带include。 请使用正页面大小。 |
| 排序 | 查询 | 否 | 字符串 | 允许： dateCreated、dateUpdated、-dateCreated、-dateUpdated。 发送显式值；请参阅默认顺序注释。 |
| ids | 查询 | 否 | 用逗号分隔的帖子ID；最多10个 | 此讨论区帖子列表的帖子ID或帖子详细信息响应；父约束仍然存在。 |
| filter.state | 查询 | 否 | 字符串 | 允许的筛选器值：“活动”、“已删除”。 为active-post视图显式设置ACTIVE。 |

**请求**

```http
GET https://learningmanager.adobe.com/primeapi/v2/boards/72101/posts?page[offset]=0&page[limit]=10&sort=-dateCreated&filter.state=ACTIVE
```

**请求正文**

**无正文。** 使用显示的路径和查询参数。

**响应**

200 OK with post resources. 缩写形状：

```json
{
  "data": [
    {
      "id": "93101",
      "type": "post",
      "attributes": {
        "text": "Which checks help before posting to a private board?",
        "richText": "Which checks help before posting to a private board?",
        "postingType": "QUESTION",
        "state": "ACTIVE",
        "dateCreated": "2026-10-20T10:00:00.000Z",
        "dateUpdated": "2026-10-21T10:00:00.000Z",
        "commentCount": 2,
        "upVote": 3,
        "downVote": 0,
        "viewsCount": 9,
        "isAnswered": false,
        "isPinned": "false"
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "parent": {
          "data": {
            "id": "72101",
            "type": "board"
          }
        }
      }
    }
  ]
}
```

**分页、排序和包含**

| 特色 | 支持 |
| --- | --- |
| 分页 | 偏移；默认为0/10，正常端点为10。 最多10个ids查询条目。 |
| 排序 | 显式发送四种支持的日期排序之一。 dateUpdated引用最近的活动/更新信息。 |
| 学习者包括 | 已发布。 从parent或createdBy开始；针对讨论区上下文扩展parent.createdBy或parent.skills。 userMentions作为用户链接返回，可以关联包括的用户。 |
| 管理员包括 | 不可用；操作在管理员上下文中不可用。 |

**错误和后续步骤**

| HTTP | 响应标题 | 条件/详细信息 | 故障排除 |
| --- | --- | --- | --- |
| 401 | 未经授权的访问 | 检查学习者授权和允许的访问权限。 | [按顺序排列的步骤](#error-auth) |
| 400 | 超出页面限制 | 正常的最大页数是10。 | [按顺序排列的步骤](#error-page) |
| 400 | 请求错误。 检查URL、参数和标题 | 更正负页值和无效查询值。 | [按顺序排列的步骤](#error-format) |
| 401 | 未经授权的访问 | 呼叫者无法使用父主板。 | [按顺序排列的步骤](#error-post-access) |
| 400 | 请求错误。 检查URL、参数和标题 | 超过10个查询ID条目。 | [按顺序排列的步骤](#error-ids) |
| 400 | 请求错误。 检查URL、参数和标题 | 包含路径无效。 | [按顺序排列的步骤](#error-include) |
| 400 | 字段类型不正确 | 不支持的状态或排序查询值。 | [按顺序排列的步骤](#error-query-values) |
| 400 | 不支持的媒体类型 | 更正Accept（接受）和Content-Type（对于JSON写入）。 | [按顺序排列的步骤](#error-media) |

**确认结果**

将`data[].id`读取为帖子ID。 使用每个帖子的`relationships.parent.data`保留其讨论区上下文；不要从帖子ID重建讨论区ID。

**使用说明**

- 如果忽略排序，则页面选择使用上次更新活动顺序，而返回的页面按创建日期排列。 使用显式排序（如 — dateCreated ）可避免依赖该混合默认值。
- 对预期的活动源使用filter.state=ACTIVE。 缺少状态筛选不是仅活动收藏集的承诺。
- 来自其他主板的帖子不会仅因为出现在ids批处理中而变得可读。

<a id="endpoint-22"></a>

### 端点22

**POST/boards/{id}/posts**

在讨论区中创建一个帖子，作为普通内容、问题或投票。

**访问和评分**

| 项目 | 要求 |
| --- | --- |
| 学习者上下文 | 可用于`learner:read`，`learner:write` |
| 管理上下文 | 不可用。 管理员OAuth授权不授权此操作。 |
| 发布率 | 每分钟15个请求 |

**在呼叫之前**

阅读允许来电者使用的讨论区，并将72101替换为其返回的ID。 在测试帐户中检查社交学习启用、讨论区可见性、发布权限以及预期的监管工作流程。

**参数**

| 姓名 | 位置 | 必填项 | 类型/默认 | 使用和ID源 |
| --- | --- | --- | --- | --- |
| ID | 路径 | 是 | 字符串 | 来自`GET /boards`或`GET /boards/{id}`的主板ID。 |
| 正文 | 主体 | 是 | JSON数据对象 | type=post；预期文本或rtf，以及支持的postingType/state。 |

**请求**

```http
POST https://learningmanager.adobe.com/primeapi/v2/boards/72101/posts
```

**请求正文**

用test-account值替换示例值。 将此JSON粘贴为单独的请求正文：

```json
{
  "data": {
    "type": "post",
    "attributes": {
      "postingType": "QUESTION",
      "state": "ACTIVE",
      "text": "Which checks help before posting to a private board?"
    }
  }
}
```

| 正文字段 | 要求 |
| --- | --- |
| `data.type` | 帖子。 |
| `data.id` | 创建时省略。 |
| `data.attributes.text`/富文本 | 发送预期的内容。 非空RTF优先于文本。 |
| `data.attributes.postingType` | DEFAULT、QUESTION或POLL。 示例故意选择QUESTION。 |
| `data.attributes.state` | 使用ACTIVE （如果提供）。 此处不接受“草稿”、“已弃用”和“已删除”写入值。 |
| `data.attributes.otherData` | POLL所需；包含选项的JSON字符串，而不是属性数组。 |
| parent / createdBy | URI选择讨论区，调用方提供创建上下文。 请勿使用这些字段作为其他学习者发布或发布到其他主页。 |
| userMentions、counters、dates、myPoll、pollStats、myVoteStatus、isCurated | 请勿使用可读字段作为编辑内容。 此写入未转发userMentions链接。 |

**响应**

200与生成的帖子一致。 缩写形状：

```json
{
  "data": {
    "id": "93101",
    "type": "post",
    "attributes": {
      "text": "Which checks help before posting to a private board?",
      "richText": "Which checks help before posting to a private board?",
      "postingType": "QUESTION",
      "state": "ACTIVE",
      "dateCreated": "2026-10-20T10:00:00.000Z",
      "dateUpdated": "2026-10-21T10:00:00.000Z",
      "commentCount": 2,
      "upVote": 3,
      "downVote": 0,
      "viewsCount": 9,
      "isAnswered": false,
      "isPinned": "false"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "72101",
          "type": "board"
        }
      }
    }
  }
}
```

**分页、排序和包含**

| 特色 | 支持 |
| --- | --- |
| 分页 | 不适用。 |
| 排序 | 不适用。 |
| 学习者包括 | 未发布或未使用此操作。 |
| 管理员包括 | 不可用；操作在管理员上下文中不可用。 |

**错误和后续步骤**

| HTTP | 响应标题 | 条件/详细信息 | 故障排除 |
| --- | --- | --- | --- |
| 401 | 未经授权的访问 | 检查学习者授权和允许的访问权限。 | [按顺序排列的步骤](#error-auth) |
| 401 | 未经授权的访问 | 调用方无法使用选定的讨论区。 | [按顺序排列的步骤](#error-post-access) |
| 400 | 请求错误。 检查URL、参数和标题 | 提供了创建ID。 | [按顺序排列的步骤](#error-content-id) |
| 400 | 请求错误。 检查URL、参数和标题 | 提供的状态或postingType无效。 | [按顺序排列的步骤](#error-post-state) |
| 400 | 请求错误。 检查URL、参数和标题 | POLL，不含otherData。 | [按顺序排列的步骤](#error-poll-body) |
| 400 | 字段类型不正确 | 正文字段或关系类型错误。 | [按顺序排列的步骤](#error-body) |
| 403 | BAD_WORD_FOUND | 请求中提供的单词不可接受。 | [按顺序排列的步骤](#error-profanity) |
| 400 | 不支持的媒体类型 | 更正Accept（接受）和Content-Type（对于JSON写入）。 | [按顺序排列的步骤](#error-media) |
| 400 | 为属性/正文提供的格式无效，请检查您的输入负载 | JSON格式不正确或请求正文无法读取。 | [按顺序排列的步骤](#error-json-format) |

**确认结果**

读取返回`data.id`，然后返回`GET /posts/{id}`。 检查文本、postingType、状态、父链接和返回的所有附加资源。 请求ACTIVE不会替换讨论区的帐户和内容设置。

**使用说明**

- 创建操作返回200，并带有帖子，而不是空的201。
- 对于普通文本，对相同的请求形状使用postingType=DEFAULT。 对于问题，请使用QUESTION。 对于意见调查，请使用下面的单独示例。
- 不要承诺设置userMentions链接会创建标记或通知；该链接不是作为此写正文的一部分发送的。

#### 使用相同操作创建轮询

使用相同的`learner:read`和`learner:write`授权和返回的讨论区ID。 这一替代机构取代了上述问题机构。 显示的选项ID是新投票选项中的示例标识符；创建后，读取返回的帖子并使用其实际选项ID进行投票。

```http
POST https://learningmanager.adobe.com/primeapi/v2/boards/72101/posts
```

```json
{
  "data": {
    "type": "post",
    "attributes": {
      "postingType": "POLL",
      "state": "ACTIVE",
      "text": "Which check should be completed first?",
      "otherData": "[{\"id\":1,\"text\":\"Check board visibility\",\"resourceId\":null},{\"id\":2,\"text\":\"Check caller access\",\"resourceId\":null},{\"id\":3,\"text\":\"Check the returned parent ID\",\"resourceId\":null}]"
    }
  }
}
```

此示例将resourceId保留为null，并且不将资源附加到选项。 请勿提供myPoll来创建投票。 在投票前读取`GET /posts/{returnedPostId}`并确认postingType和返回的otherData。

<a id="endpoint-23"></a>

### 端点23

**GET/帖子**

使用选定的讨论区类别、讨论区状态和帖子过滤器读取帖子馈送。

**访问和评分**

| 项目 | 要求 |
| --- | --- |
| 学习者上下文 | 可用于`learner:read` |
| 管理上下文 | 不可用。 管理员OAuth授权不授权此操作。 |
| 发布率 | 每分钟15个请求 |

**在呼叫之前**

使用预期帐户/学习者上下文。 对于可见讨论区的馈送，请明确选择filter.board.category=allBoards。 从`GET /users`或`GET /user`获取排除的创建者ID。

**参数**

| 姓名 | 位置 | 必填项 | 类型/默认 | 使用和ID源 |
| --- | --- | --- | --- | --- |
| 包括 | 查询 | 否 | 字符串 | 相关帖子路径，如parent和createdBy。 |
| 页面[偏移] | 查询 | 否 | 整数；默认值0 | 要跳过的记录数。 请使用非负值。 |
| 第[页限制] | 查询 | 否 | 整数；默认值10 | 正常最大值10，带或不带include。 请使用正页面大小。 |
| 排序 | 查询 | 否 | 字符串；默认 — dateCreated | 允许： dateCreated、dateUpdated、-dateCreated、-dateUpdated、relevance、-relevance。 |
| filter.state | 查询 | 否 | 字符串 | 允许的筛选器值：“活动”、“已删除”。 为active-post视图显式设置ACTIVE。 |
| filter.board.state | 查询 | 否 | 字符串；默认活动 | 允许：活动、已删除。 |
| filter.board.category | 查询 | 否 | 字符串 | 允许：所有讨论区、我的讨论区。 “省略”选择MyBoards分支。 |
| excludepostby | 查询 | 否 | 用户ID字符串 | 应排除其帖子的来自`GET /users`或`GET /user`的创建者ID。 |

**请求**

```http
GET https://learningmanager.adobe.com/primeapi/v2/posts?page[offset]=0&page[limit]=10&sort=-dateCreated&filter.board.state=ACTIVE&filter.board.category=allBoards&filter.state=ACTIVE
```

**请求正文**

**无正文。** 使用显示的路径和查询参数。

**响应**

200正常，带帖子列表。 缩写形状：

```json
{
  "data": [
    {
      "id": "93101",
      "type": "post",
      "attributes": {
        "text": "Which checks help before posting to a private board?",
        "richText": "Which checks help before posting to a private board?",
        "postingType": "QUESTION",
        "state": "ACTIVE",
        "dateCreated": "2026-10-20T10:00:00.000Z",
        "dateUpdated": "2026-10-21T10:00:00.000Z",
        "commentCount": 2,
        "upVote": 3,
        "downVote": 0,
        "viewsCount": 9,
        "isAnswered": false,
        "isPinned": "false"
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "parent": {
          "data": {
            "id": "72101",
            "type": "board"
          }
        }
      }
    }
  ]
}
```

**分页、排序和包含**

| 特色 | 支持 |
| --- | --- |
| 分页 | 偏移；默认值0/10；正常端点10。 未对此源操作发布IDS查询。 |
| 排序 | 支持的日期排序加上相关性和 — relevance；默认创建日期降序。 |
| 学习者包括 | 已发布。 从parent或createdBy开始；针对讨论区上下文扩展parent.createdBy或parent.skills。 userMentions作为用户链接返回，可以关联包括的用户。 |
| 管理员包括 | 不可用；操作在管理员上下文中不可用。 |

**错误和后续步骤**

| HTTP | 响应标题 | 条件/详细信息 | 故障排除 |
| --- | --- | --- | --- |
| 401 | 未经授权的访问 | 检查学习者授权和允许的访问权限。 | [按顺序排列的步骤](#error-auth) |
| 400 | 超出页面限制 | 正常的最大页数是10。 | [按顺序排列的步骤](#error-page) |
| 400 | 请求错误。 检查URL、参数和标题 | 更正负页值和无效查询值。 | [按顺序排列的步骤](#error-format) |
| 400 | 字段类型不正确 | 不支持的筛选器或排序值。 | [按顺序排列的步骤](#error-query-values) |
| 400 | 请求错误。 检查URL、参数和标题 | 包含路径无效。 | [按顺序排列的步骤](#error-include) |
| 400 | 一般错误。 检查您的输入。 | 排除的创建者ID格式不正确。 | [按顺序排列的步骤](#error-format) |
| 400 | 不支持的媒体类型 | 更正Accept（接受）和Content-Type（对于JSON写入）。 | [按顺序排列的步骤](#error-media) |

**确认结果**

读取`data[].id`和每个父主板链接。 在同一帐户上下文中使用返回的帖子ID进行详细信息、评论、投票和报告。

**使用说明**

- 忽略filter.board.category不会请求allBoards馈送。 明确使用该类别。
- 所有讨论区仍然尊重源的调用者/帐户上下文；这不是匿名导出。
- dateUpdated可以反映帖子活动，而不仅仅是文本编辑。

<a id="endpoint-24"></a>

### 端点24

**GET/帖子/{id}**

读取选定的帖子、其内容属性以及相关的父级或创建者信息。

**访问和评分**

| 项目 | 要求 |
| --- | --- |
| 学习者上下文 | 可用于`learner:read` |
| 管理上下文 | 不可用。 管理员OAuth授权不授权此操作。 |
| 发布率 | 每分钟15个请求 |

**在呼叫之前**

从`GET /boards/{id}/posts`、`GET /posts`或其创建响应获取帖子ID。 保留其实际的父讨论区链接以供以后操作。

**参数**

| 姓名 | 位置 | 必填项 | 类型/默认 | 使用和ID源 |
| --- | --- | --- | --- | --- |
| ID | 路径 | 是 | 字符串 | 来自`GET /boards/{id}/posts`、`GET /posts`或帖子创建响应`data.id`的帖子ID。 |
| 包括 | 查询 | 否 | 字符串 | 从parent或createdBy开始，然后添加支持的嵌套路径。 |

**请求**

```http
GET https://learningmanager.adobe.com/primeapi/v2/posts/93101
```

**请求正文**

**无正文。** 使用显示的路径和查询参数。

**响应**

200正常，带有一个帖子资源。 缩写形状：

```json
{
  "data": {
    "id": "93101",
    "type": "post",
    "attributes": {
      "text": "Which checks help before posting to a private board?",
      "richText": "Which checks help before posting to a private board?",
      "postingType": "QUESTION",
      "state": "ACTIVE",
      "dateCreated": "2026-10-20T10:00:00.000Z",
      "dateUpdated": "2026-10-21T10:00:00.000Z",
      "commentCount": 2,
      "upVote": 3,
      "downVote": 0,
      "viewsCount": 9,
      "isAnswered": false,
      "isPinned": "false"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "72101",
          "type": "board"
        }
      }
    }
  }
}
```

**分页、排序和包含**

| 特色 | 支持 |
| --- | --- |
| 分页 | 不适用。 |
| 排序 | 不适用。 |
| 学习者包括 | 已发布。 从parent或createdBy开始；针对讨论区上下文扩展parent.createdBy或parent.skills。 userMentions作为用户链接返回，可以关联包括的用户。 |
| 管理员包括 | 不可用；操作在管理员上下文中不可用。 |

**错误和后续步骤**

| HTTP | 响应标题 | 条件/详细信息 | 故障排除 |
| --- | --- | --- | --- |
| 401 | 未经授权的访问 | 检查学习者授权和允许的访问权限。 | [按顺序排列的步骤](#error-auth) |
| 400 | 请求错误。 检查URL、参数和标题 | 未找到指定资源的帖子。 | [按顺序排列的步骤](#error-post-access) |
| 400 | 对象不存在 | 帖子的主板不可用。 | [按顺序排列的步骤](#error-post-access) |
| 401 | 未经授权的访问 | 呼叫者无法访问该讨论区。 | [按顺序排列的步骤](#error-post-access) |
| 400 | 请求错误。 检查URL、参数和标题 | 包含路径无效。 | [按顺序排列的步骤](#error-include) |
| 400 | 不支持的媒体类型 | 更正Accept（接受）和Content-Type（对于JSON写入）。 | [按顺序排列的步骤](#error-media) |

**确认结果**

读取`attributes.text`/richText、postingType、state和父链接。 对于投票，在使用pollvote之前读取`attributes.otherData`处的JSON字符串以获取实际的选项ID。

**使用说明**

- 在可以访问的地方，此详细路径可以读取处于活动状态、草稿或已弃用的帖子。 这不是已删除的帖子列表路径。
- 资源和myPoll嵌入在属性下；它们不是`relationships.resource`或`relationships.myPoll`链接。
- 提及的用户可在没有显式包含查询的包含中显示。 按类型和ID匹配。

<a id="endpoint-25"></a>

### 端点25

**PATCH/posts/{id}**

更新经过身份验证的学习者所拥有的活动帖子。

**访问和评分**

| 项目 | 要求 |
| --- | --- |
| 学习者上下文 | 可用于`learner:read`，`learner:write` |
| 管理上下文 | 不可用。 管理员OAuth授权不授权此操作。 |
| 发布率 | 每分钟15个请求 |

**在呼叫之前**

GET当前的帖子，并确认来电者是内容所有者。 在路径和正文中使用其`data.id`。 发送所需的全文值，即使在更改其他支持的属性时也是如此。

**参数**

| 姓名 | 位置 | 必填项 | 类型/默认 | 使用和ID源 |
| --- | --- | --- | --- | --- |
| ID | 路径 | 是 | 字符串 | 来自`GET /boards/{id}/posts`、`GET /posts`或帖子创建响应`data.id`的帖子ID。 |
| 正文 | 主体 | 是 | JSON数据对象 | type=post，具有匹配的ID和预期内容。 |

**请求**

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/posts/93101
```

**请求正文**

用test-account值替换示例值。 将此JSON粘贴为单独的请求正文：

```json
{
  "data": {
    "id": "93101",
    "type": "post",
    "attributes": {
      "state": "ACTIVE",
      "text": "Which checks should be completed before posting to a private board?"
    }
  }
}
```

| 正文字段 | 要求 |
| --- | --- |
| `data.id` | 必需，与路径中的帖子ID匹配。 |
| `data.type` | 帖子。 |
| `data.attributes.text`/富文本 | 始终发送预期的内容。 省略的文本成为空字符串；非空的richText优先。 |
| postingType/state | 如果提供，请使用DEFAULT、QUESTION或POLL和ACTIVE。 POLL需要otherData。 |
| isPinned | 字符串，如“true”或“false”，而不是JSON布尔值。 更改大头针需要特殊权限；请参阅下面使用说明中的大头针规则。 |
| isAnswered | false可以清除应答标记。 设置为true时，不会选择注释作为答案；请使用注释PATCHisCorrectAnswer。 |
| myPoll | 已忽略；使用单独的pollvote操作。 |
| userMentions、dates、counters、pollStats、myVoteStatus、isCurated | 通过此PATCH进行的编辑不是普通的。 |

**响应**

200与生成的帖子一致。 缩写形状：

```json
{
  "data": {
    "id": "93101",
    "type": "post",
    "attributes": {
      "text": "Which checks should be completed before posting to a private board?",
      "richText": "Which checks should be completed before posting to a private board?",
      "postingType": "QUESTION",
      "state": "ACTIVE",
      "dateCreated": "2026-10-20T10:00:00.000Z",
      "dateUpdated": "2026-10-21T10:00:00.000Z",
      "commentCount": 2,
      "upVote": 3,
      "downVote": 0,
      "viewsCount": 9,
      "isAnswered": false,
      "isPinned": "false"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "72101",
          "type": "board"
        }
      }
    }
  }
}
```

**分页、排序和包含**

| 特色 | 支持 |
| --- | --- |
| 分页 | 不适用。 |
| 排序 | 不适用。 |
| 学习者包括 | 未发布或未使用此操作。 |
| 管理员包括 | 不可用；操作在管理员上下文中不可用。 |

**错误和后续步骤**

| HTTP | 响应标题 | 条件/详细信息 | 故障排除 |
| --- | --- | --- | --- |
| 401 | 未经授权的访问 | 检查学习者授权和允许的访问权限。 | [按顺序排列的步骤](#error-auth) |
| 401 | 未经授权的访问 | 调用方不是内容所有者或无法访问讨论区。 | [按顺序排列的步骤](#error-auth) |
| 400 | 字段缺失/字段值不正确 | 请求负载中缺少正文ID或ID不匹配。 | [按顺序排列的步骤](#error-content-id) |
| 400 | 请求错误。 检查URL、参数和标题 | 帖子无效/不可用或提供的状态/发布类型无效。 | [按顺序排列的步骤](#error-post-state) |
| 400 | 请求错误。 检查URL、参数和标题 | POLL，不含otherData。 | [按顺序排列的步骤](#error-poll-body) |
| 400 | 字段类型不正确 | 字段类型错误，包括布尔型isPinned。 | [按顺序排列的步骤](#error-body) |
| 403 | BAD_WORD_FOUND | 请求中提供的单词不可接受。 | [按顺序排列的步骤](#error-profanity) |
| 400 | 不支持的媒体类型 | 更正Accept（接受）和Content-Type（对于JSON写入）。 | [按顺序排列的步骤](#error-media) |
| 400 | 为属性/正文提供的格式无效，请检查您的输入负载 | JSON格式不正确或请求正文无法读取。 | [按顺序排列的步骤](#error-json-format) |

**确认结果**

`GET /posts/93101`并比较预期文本、postingType、状态、大头针标记、应答标记和任何请求的资源更改。 检查返回的值，而不是假定每个接受的字段都已更改。

**使用说明**

- 忽略文本不是保留文本更新。 在此PATCH之前阅读并发送预期内容。
- 讨论区版主或管理员不会替换此内容编辑帖子所有者的要求。
- **规则大头针。** 此操作要求调用方为帖子所有者。 若要更改大头针（发送不同于存储值的`isPinned`值），调用方还必须是讨论区的版主或管理员。 当大头针更改时，该请求仅更改大头针：未应用同一请求中的其他属性（包括`text`），并保留存储的值。 在单独的大头针编辑请求中更改内容。 发送未更改的大头针值或省略`isPinned`将被视为普通的内容编辑。 固定一个柱子可松开主板上的其他固定柱。
- 对已有投票的POLL帖子的内容编辑被拒绝，并显示错误。 读取响应`title`和`source.info`。
- 不要通过myPoll编辑选项选择；POST投票使用实际的投票选项ID。

<a id="endpoint-26"></a>

### 端点26

**DELETE/posts/{id}**

通过其支持的删除操作删除帖子。

**访问和评分**

| 项目 | 要求 |
| --- | --- |
| 学习者上下文 | 可用于`learner:read`，`learner:write` |
| 管理上下文 | 不可用。 管理员OAuth授权不授权此操作。 |
| 发布率 | 每分钟15个请求 |

**在呼叫之前**

读取目标帖子并保留其ID、名称/内容和讨论区ID （来自`relationships.parent.data`）。 确认测试帐户中允许的破坏性操作。

**参数**

| 姓名 | 位置 | 必填项 | 类型/默认 | 使用和ID源 |
| --- | --- | --- | --- | --- |
| ID | 路径 | 是 | 字符串 | 来自`GET /boards/{id}/posts`、`GET /posts`或帖子创建响应`data.id`的帖子ID。 |

**请求**

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/posts/93101
```

**请求正文**

**无正文。** 使用显示的路径和查询参数。

**响应**

204无内容，无帖子JSON正文。

```http
HTTP/1.1 204 No Content
```

**分页、排序和包含**

| 特色 | 支持 |
| --- | --- |
| 分页 | 不适用。 |
| 排序 | 不适用。 |
| 学习者包括 | 未发布或未使用此操作。 |
| 管理员包括 | 不可用；操作在管理员上下文中不可用。 |

**错误和后续步骤**

| HTTP | 响应标题 | 条件/详细信息 | 故障排除 |
| --- | --- | --- | --- |
| 401 | 未经授权的访问 | 检查学习者授权和允许的访问权限。 | [按顺序排列的步骤](#error-auth) |
| 400 | 对象不存在 | 此帐户中不存在帖子ID。 | [按顺序排列的步骤](#error-object) |
| 400 | 删除失败。 检查输入。 | 未找到帖子：： `<postId>`，包括已删除的目标。 | [按顺序排列的步骤](#error-delete) |
| 401 | 未经授权的访问 | 所选的主板或操作对调用方不可用。 | [按顺序排列的步骤](#error-post-access) |
| 400 | 不支持的媒体类型 | 更正Accept（接受）和Content-Type（对于JSON写入）。 | [按顺序排列的步骤](#error-media) |

**确认结果**

在允许的情况下，通过保留的父讨论区的帖子列表进行协调，例如`GET /boards/72101/posts?ids=93101&filter.state=DELETED`。 如果删除的记录可见，则Inspect会返回状态。 单独读取的失败详细信息不是删除的证明。

**使用说明**

- 实际成功回复是204，而不是参考的通用200帖子模型。
- 删除帖子与删除来电者的投票或举报帖子不同。

<a id="endpoint-27"></a>

### 端点27

**POST/posts/{id}/pollvote**

提交来电者为投票帖子选择的选项。

**访问和评分**

| 项目 | 要求 |
| --- | --- |
| 学习者上下文 | 可用于`learner:write` |
| 管理上下文 | 不可用。 管理员OAuth授权不授权此操作。 |
| 发布率 | 每分钟15个请求 |

**在呼叫之前**

使用`learner:read`，GET目标帖子，检查postingType=POLL，然后从`attributes.otherData`中读取其选项。 使用针对该投票实际返回的值替换帖子和选项ID。

**参数**

| 姓名 | 位置 | 必填项 | 类型/默认 | 使用和ID源 |
| --- | --- | --- | --- | --- |
| ID | 路径 | 是 | 字符串 | 来自`GET /boards/{id}/posts`、`GET /posts`或帖子创建响应`data.id`的帖子ID。 |
| optionId | 查询 | 是 | 字符串 | 在此轮询的`attributes.otherData`选项数组中返回的选项的ID。 |

**请求**

```http
POST https://learningmanager.adobe.com/primeapi/v2/posts/93102/pollvote?optionId=2
```

**请求正文**

**无正文。** 使用显示的路径和查询参数。

**响应**

200正常，没有响应正文。

```http
HTTP/1.1 200 OK
```

**分页、排序和包含**

| 特色 | 支持 |
| --- | --- |
| 分页 | 不适用。 |
| 排序 | 不适用。 |
| 学习者包括 | 未发布或未使用此操作。 |
| 管理员包括 | 不可用；操作在管理员上下文中不可用。 |

**错误和后续步骤**

| HTTP | 响应标题 | 条件/详细信息 | 故障排除 |
| --- | --- | --- | --- |
| 401 | 未经授权的访问 | 检查学习者授权和允许的访问权限。 | [按顺序排列的步骤](#error-auth) |
| 400 | 对象不存在 | 未找到选定的选项；请重新检查帖子、投票类型和选项。 | [按顺序排列的步骤](#error-poll-option) |
| 400 | 缺少参数 | 缺少必需的optionId。 | [按顺序排列的步骤](#error-format) |
| 400 | 请求错误。 检查URL、参数和标题 | 呼叫者已对此投票投票。 未返回`source.info`。 | [按顺序排列的步骤](#error-format) |
| 401 | 未经授权的访问 | 呼叫者无法使用父主板。 | [按顺序排列的步骤](#error-post-access) |
| 400 | 不支持的媒体类型 | 更正Accept（接受）和Content-Type（对于JSON写入）。 | [按顺序排列的步骤](#error-media) |

**确认结果**

返回`learner:read`、`GET /posts/93102`并检查`attributes.myPoll.optionId`。 投票选项选择和UP/DOWN投票是不同的操作。

**使用说明**

- 没有尸体。 请勿提交myPoll JSON或使用帖子ID作为optionId。
- 使用返回的投票中的选项，而不是其他帖子中的示例选项。
- 提交前检查`attributes.myPoll.optionId`。 已经投票的来电者会收到400的普通标题，没有详细信息，而非“已投票”消息。
- 响应不返回轮询选择资源ID。

<a id="endpoint-28"></a>

### 端点28

**POST/posts/{id}/reportAbuse**

报告具有说明性原因的选定帖子。

**访问和评分**

| 项目 | 要求 |
| --- | --- |
| 学习者上下文 | 可用于`learner:read`，`learner:write` |
| 管理上下文 | 不可用。 管理员OAuth授权不授权此操作。 |
| 发布率 | 每分钟15个请求 |

**在呼叫之前**

GET该帖子，并确认学习者有意报告该特定内容。 使用其返回的帖子ID和明确的测试帐户原因。

**参数**

| 姓名 | 位置 | 必填项 | 类型/默认 | 使用和ID源 |
| --- | --- | --- | --- | --- |
| ID | 路径 | 是 | 字符串 | 来自`GET /boards/{id}/posts`、`GET /posts`或帖子创建响应`data.id`的帖子ID。 |
| 正文 | 主体 | 是 | JSON数据对象 | type=reportAbuse；在attributes下提供原因。 |

**请求**

```http
POST https://learningmanager.adobe.com/primeapi/v2/posts/93101/reportAbuse
```

**请求正文**

用test-account值替换示例值。 将此JSON粘贴为单独的请求正文：

```json
{
  "data": {
    "type": "reportAbuse",
    "attributes": {
      "reason": "The content is not relevant to this discussion."
    }
  }
}
```

| 正文字段 | 要求 |
| --- | --- |
| `data.type` | reportAbuse。 |
| `data.attributes.reason` | 预期报告的说明字符串。 |
| `data.id` | 不要创建报告标识符；操作将从路径中选择其目标。 |

**响应**

已创建201，无响应正文。 未返回reportAbuse资源或报告ID。

```http
HTTP/1.1 201 Created
```

**分页、排序和包含**

| 特色 | 支持 |
| --- | --- |
| 分页 | 不适用。 |
| 排序 | 不适用。 |
| 学习者包括 | 未发布或未使用此操作。 |
| 管理员包括 | 不可用；操作在管理员上下文中不可用。 |

**错误和后续步骤**

| HTTP | 响应标题 | 条件/详细信息 | 故障排除 |
| --- | --- | --- | --- |
| 401 | 未经授权的访问 | 检查学习者授权和允许的访问权限。 | [按顺序排列的步骤](#error-auth) |
| 400 | 请求错误。 检查URL、参数和标头/对象不存在 | 帖子或主页不可用。 | [按顺序排列的步骤](#error-post-access) |
| 401 | 未经授权的访问 | 呼叫者无法使用父主板。 | [按顺序排列的步骤](#error-post-access) |
| 400 | 数据对象缺失/字段类型不正确/一般错误。 检查您的输入。 | 报表正文格式不正确。 | [按顺序排列的步骤](#error-body) |
| 400 | 不支持的媒体类型 | 更正Accept（接受）和Content-Type（对于JSON写入）。 | [按顺序排列的步骤](#error-media) |
| 400 | 为属性/正文提供的格式无效，请检查您的输入负载 | JSON格式不正确或请求正文无法读取。 | [按顺序排列的步骤](#error-json-format) |

**确认结果**

检查所选目标的201响应。 这五个API组不提供此操作的报告状态GET；请使用相应的“社交学习”审核工作流程进行跟进。

**使用说明**

- 与董事会报告不同，此内容报告接受单独的JSON正文。
- 成功响应为201，但引用通用200声明中未显示报告资源正文。

<a id="endpoint-29"></a>

### 端点29

**POST/posts/{id}/vote**

以经过身份验证的学习者身份提交对所选现用帖子的UP或DOWN投票。

**访问和评分**

| 项目 | 要求 |
| --- | --- |
| 学习者上下文 | 可用于`learner:read`，`learner:write` |
| 管理上下文 | 不可用。 管理员OAuth授权不授权此操作。 |
| 发布率 | 每分钟15个请求 |

**在呼叫之前**

GET帖子并使用其返回的ID。 明确发送方向，而不是依赖于UI标签或返回的状态标记。

**参数**

| 姓名 | 位置 | 必填项 | 类型/默认 | 使用和ID源 |
| --- | --- | --- | --- | --- |
| ID | 路径 | 是 | 字符串 | 来自`GET /boards/{id}/posts`、`GET /posts`或帖子创建响应`data.id`的帖子ID。 |
| 动作 | 查询 | 否；明确发送 | 字符串；缺省为UP | 允许：上、下。 引用将其标记为必需，但省略向上应用。 |

**请求**

```http
POST https://learningmanager.adobe.com/primeapi/v2/posts/93101/vote?action=UP
```

**请求正文**

**无正文。** 使用显示的路径和查询参数。

**响应**

200没有响应正文，没有帖子资源。

```http
HTTP/1.1 200 OK
```

**分页、排序和包含**

| 特色 | 支持 |
| --- | --- |
| 分页 | 不适用。 |
| 排序 | 不适用。 |
| 学习者包括 | 未发布或未使用此操作。 |
| 管理员包括 | 不可用；操作在管理员上下文中不可用。 |

**错误和后续步骤**

| HTTP | 响应标题 | 条件/详细信息 | 故障排除 |
| --- | --- | --- | --- |
| 401 | 未经授权的访问 | 检查学习者授权和允许的访问权限。 | [按顺序排列的步骤](#error-auth) |
| 400 | 字段类型不正确 | 不支持的操作值。 | [按顺序排列的步骤](#error-query-values) |
| 400 | 请求错误。 检查URL、参数和标头/对象不存在 | 现用帖子或主页不可用。 | [按顺序排列的步骤](#error-post-access) |
| 401 | 未经授权的访问 | 该来电者没有主板可用。 | [按顺序排列的步骤](#error-post-access) |
| 400 | 不支持的媒体类型 | 更正Accept（接受）和Content-Type（对于JSON写入）。 | [按顺序排列的步骤](#error-media) |

**确认结果**

`GET /posts/93101`并检查返回的投票信息和计数器。 其他学习者的活动也可能会影响计数器，因此这些计数器不是请求事务ID。

**使用说明**

- 没有尸体。 写入upVote、downVote或myVoteStatus属性不是此操作。
- 帖子的UP/DOWN投票与选择的投票选项不同。
- 显式使用action=UP或action=DOWN。

<a id="endpoint-30"></a>

### 端点30

**DELETE/posts/{id}/vote**

移除来电者对帖子的“向上”或“向下”投票操作。

**访问和评分**

| 项目 | 要求 |
| --- | --- |
| 学习者上下文 | 可用于`learner:read`，`learner:write` |
| 管理上下文 | 不可用。 管理员OAuth授权不授权此操作。 |
| 发布率 | 每分钟15个请求 |

**在呼叫之前**

使用目标帖子ID和来电者要移除的方向。 在协调不确定的早期请求时，首先检查当前状态。

**参数**

| 姓名 | 位置 | 必填项 | 类型/默认 | 使用和ID源 |
| --- | --- | --- | --- | --- |
| ID | 路径 | 是 | 字符串 | 来自`GET /boards/{id}/posts`、`GET /posts`或帖子创建响应`data.id`的帖子ID。 |
| 动作 | 查询 | 否；明确发送 | 字符串；缺省为UP | 允许：上、下。 使用要删除的方向。 |

**请求**

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/posts/93101/vote?action=UP
```

**请求正文**

**无正文。** 使用显示的路径和查询参数。

**响应**

200正常，没有响应正文。

```http
HTTP/1.1 200 OK
```

**分页、排序和包含**

| 特色 | 支持 |
| --- | --- |
| 分页 | 不适用。 |
| 排序 | 不适用。 |
| 学习者包括 | 未发布或未使用此操作。 |
| 管理员包括 | 不可用；操作在管理员上下文中不可用。 |

**错误和后续步骤**

| HTTP | 响应标题 | 条件/详细信息 | 故障排除 |
| --- | --- | --- | --- |
| 401 | 未经授权的访问 | 检查学习者授权和允许的访问权限。 | [按顺序排列的步骤](#error-auth) |
| 400 | 删除失败。 检查输入。 | 当删除检查未找到记录表决时，尚未对帖子进行投票。 | [按顺序排列的步骤](#error-no-vote) |
| 400 | 字段类型不正确 | 不支持的操作值。 | [按顺序排列的步骤](#error-query-values) |
| 400 | 请求错误。 检查URL、参数和标头/对象不存在 | 不可用的现用帖子或主讨论区。 | [按顺序排列的步骤](#error-post-access) |
| 401 | 未经授权的访问 | 该呼叫者无法使用主板或删除功能。 | [按顺序排列的步骤](#error-post-access) |
| 400 | 不支持的媒体类型 | 更正Accept（接受）和Content-Type（对于JSON写入）。 | [按顺序排列的步骤](#error-media) |

**确认结果**

`GET /posts/93101`具有相同的学习者上下文，并协调其返回的投票信息。 不要认为呼叫者可以仅因其他学习者已投票而删除选票。

**使用说明**

- 这样将删除投票操作，而不是帖子。
- 不返回任何正文。 请勿为此操作解析引用的播发帖子响应。
- 省略的操作应用UP；显式发送预期方向。

<a id="comment"></a>

## 注释API

阅读和创建帖子下的评论，更新拥有的内容，并使用问答帖子所有者的上下文来获取正确答案标记。 评论ID来自帖子的评论列表，而不是其回复列表。

<a id="endpoint-31"></a>

### 端点31

**GET/posts/{id}/comments**

使用支持的状态和日期过滤器列出所选帖子下的评论。

**访问和评分**

| 项目 | 要求 |
| --- | --- |
| 学习者上下文 | 可用于`learner:read` |
| 管理上下文 | 不可用。 管理员OAuth授权不授权此操作。 |
| 发布率 | 每分钟15个请求 |

**在呼叫之前**

从`GET /posts`或`GET /boards/{id}/posts`获取帖子ID。 使用预期的学习者上下文并保留帖子的讨论区链接。

**参数**

| 姓名 | 位置 | 必填项 | 类型/默认 | 使用和ID源 |
| --- | --- | --- | --- | --- |
| ID | 路径 | 是 | 字符串 | 来自`GET /posts`或`GET /boards/{id}/posts`的父帖子ID。 |
| 包括 | 查询 | 否 | 字符串 | 相关注释路径，如parent和createdBy。 |
| 页面[偏移] | 查询 | 否 | 整数；默认值0 | 要跳过的记录数。 请使用非负值。 |
| 第[页限制] | 查询 | 否 | 整数；默认值10 | 正常最大值10，带或不带include。 请使用正页面大小。 |
| 排序 | 查询 | 否 | 字符串；默认 — dateUpdated | 允许： dateCreated、dateUpdated、-dateCreated、-dateUpdated。 |
| ids | 查询 | 否 | 逗号分隔的注释ID；最多10个 | 为此帖子返回的注释ID；帐户和父约束仍然存在。 |
| filter.state | 查询 | 否 | 字符串 | 允许：活动、已删除。 为活动注释视图显式发送“活动”。 |

**请求**

```http
GET https://learningmanager.adobe.com/primeapi/v2/posts/93101/comments?page[offset]=0&page[limit]=10&sort=-dateUpdated&filter.state=ACTIVE
```

**请求正文**

**无正文。** 使用显示的路径和查询参数。

**响应**

200 OK with comment resources. 缩写形状：

```json
{
  "data": [
    {
      "id": "112101",
      "type": "comment",
      "attributes": {
        "text": "Check the board audience and the learner's permitted access.",
        "richText": "Check the board audience and the learner's permitted access.",
        "state": "ACTIVE",
        "dateCreated": "2026-10-21T10:15:00.000Z",
        "dateUpdated": "2026-10-21T10:15:00.000Z",
        "replyCount": 1,
        "upVote": 2,
        "downVote": 0,
        "isPinned": "false",
        "isCorrectAnswer": false
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48214",
            "type": "user"
          }
        },
        "parent": {
          "data": {
            "id": "93101",
            "type": "post"
          }
        }
      }
    }
  ]
}
```

**分页、排序和包含**

| 特色 | 支持 |
| --- | --- |
| 分页 | 偏移；默认值0/10；正常端点10。 最多10个ids查询条目。 |
| 排序 | 四种支持的日期排序；缺省为 — dateUpdated。 |
| 学习者包括 | 已发布。 从parent或createdBy开始。 对返回的帖子讨论区扩展parent.parent，或对其创建者扩展parent.parent.createdBy。 userMentions是用户链接，而不是编辑指令。 |
| 管理员包括 | 不可用；操作在管理员上下文中不可用。 |

**错误和后续步骤**

| HTTP | 响应标题 | 条件/详细信息 | 故障排除 |
| --- | --- | --- | --- |
| 401 | 未经授权的访问 | 检查学习者授权和允许的访问权限。 | [按顺序排列的步骤](#error-auth) |
| 400 | 超出页面限制 | 正常的最大页数是10。 | [按顺序排列的步骤](#error-page) |
| 400 | 请求错误。 检查URL、参数和标题 | 更正负页值和无效查询值。 | [按顺序排列的步骤](#error-format) |
| 400 | 请求错误。 检查URL、参数和标头/对象不存在 | 帖子或主页不可用。 | [按顺序排列的步骤](#error-comment-access) |
| 401 | 未经授权的访问 | 用户无法访问给定的PostId。 | [按顺序排列的步骤](#error-comment-access) |
| 400 | 请求错误。 检查URL、参数和标题 | 超过10个查询ID条目。 | [按顺序排列的步骤](#error-ids) |
| 400 | 请求错误。 检查URL、参数和标题 | 包含路径无效。 | [按顺序排列的步骤](#error-include) |
| 400 | 字段类型不正确 | 不支持的状态或排序值。 | [按顺序排列的步骤](#error-query-values) |
| 400 | 不支持的媒体类型 | 更正Accept（接受）和Content-Type（对于JSON写入）。 | [按顺序排列的步骤](#error-media) |

**确认结果**

将`data[].id`作为注释ID读取。 阅读帖子的父链接和注释所有者的createdBy链接。 根据需要跟踪位移页。

**使用说明**

- 此列表返回注释资源，而不是回复。 使用`GET /comments/{id}/replies`进行回复。
- 即使不存在include，也可以将提及的用户添加到包含中。
- 缺少注释数据或注释数据空不是删除缓存的父级内容的不受限制的信号。

<a id="endpoint-32"></a>

### 端点32

**POST/posts/{id}/comments**

在选定的现用帖子下创建评论。

**访问和评分**

| 项目 | 要求 |
| --- | --- |
| 学习者上下文 | 可用于`learner:read`，`learner:write` |
| 管理上下文 | 不可用。 管理员OAuth授权不授权此操作。 |
| 发布率 | 每分钟15个请求 |

**在呼叫之前**

在可访问讨论区中使用返回的活动帖子ID。 学习者令牌用于标识注释创建者；将示例帖子ID替换为实际目标。

**参数**

| 姓名 | 位置 | 必填项 | 类型/默认 | 使用和ID源 |
| --- | --- | --- | --- | --- |
| ID | 路径 | 是 | 字符串 | 来自`GET /posts`或`GET /boards/{id}/posts`的父帖子ID。 |
| 正文 | 主体 | 是 | JSON数据对象 | type=comment包含预期文本或富文本。 |

**请求**

```http
POST https://learningmanager.adobe.com/primeapi/v2/posts/93101/comments
```

**请求正文**

用test-account值替换示例值。 将此JSON粘贴为单独的请求正文：

```json
{
  "data": {
    "type": "comment",
    "attributes": {
      "text": "Check the board audience and the learner's permitted access."
    }
  }
}
```

| 正文字段 | 要求 |
| --- | --- |
| `data.type` | 评论。 |
| `data.id` | 创建时省略。 |
| 文本/富文本 | 发送预期的内容；非空richText优先。 |
| otherData / isPinned / commentMarker | 可选的键入字段。 isPinned是字符串；commentMarker是上下文特定的字符串位置标记，而不是父ID。 |
| 资源 | 可选平面`attributes.resource`对象。 如果在创建时提供，resource.data必须非空。 |
| state、dates、counts、createdBy、userMentions | 这些可读值不会作为普通的内容创建编辑进行转发。 使用父项的URI。 |

**响应**

200对生成的注释无误。 缩写形状：

```json
{
  "data": {
    "id": "112101",
    "type": "comment",
    "attributes": {
      "text": "Check the board audience and the learner's permitted access.",
      "richText": "Check the board audience and the learner's permitted access.",
      "state": "ACTIVE",
      "dateCreated": "2026-10-21T10:15:00.000Z",
      "dateUpdated": "2026-10-21T10:15:00.000Z",
      "replyCount": 1,
      "upVote": 2,
      "downVote": 0,
      "isPinned": "false",
      "isCorrectAnswer": false
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48214",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "93101",
          "type": "post"
        }
      }
    }
  }
}
```

**分页、排序和包含**

| 特色 | 支持 |
| --- | --- |
| 分页 | 不适用。 |
| 排序 | 不适用。 |
| 学习者包括 | 未发布或未使用此操作。 |
| 管理员包括 | 不可用；操作在管理员上下文中不可用。 |

**错误和后续步骤**

| HTTP | 响应标题 | 条件/详细信息 | 故障排除 |
| --- | --- | --- | --- |
| 401 | 未经授权的访问 | 检查学习者授权和允许的访问权限。 | [按顺序排列的步骤](#error-auth) |
| 400 | 请求错误。 检查URL、参数和标头/对象不存在 | 活动帖子或父上下文不可用。 | [按顺序排列的步骤](#error-comment-access) |
| 401 | 未经授权的访问 | 学习者无法看到父讨论区。 | [按顺序排列的步骤](#error-comment-access) |
| 400 | 请求错误。 检查URL、参数和标题 | 提供了创建ID。 | [按顺序排列的步骤](#error-content-id) |
| 400 | 字段类型不正确/数据对象缺失/一般错误。 检查您的输入。 | 正文形状或键入的字段不正确。 | [按顺序排列的步骤](#error-body) |
| 400 | 缺少字段 | 提供资源时，资源中的数据字段为空。 | [按顺序排列的步骤](#error-resource-data) |
| 403 | BAD_WORD_FOUND | 请求中提供的单词不可接受。 | [按顺序排列的步骤](#error-profanity) |
| 400 | 不支持的媒体类型 | 更正Accept（接受）和Content-Type（对于JSON写入）。 | [按顺序排列的步骤](#error-media) |
| 400 | 为属性/正文提供的格式无效，请检查您的输入负载 | JSON格式不正确或请求正文无法读取。 | [按顺序排列的步骤](#error-json-format) |

**确认结果**

读取返回`data.id`，然后返回`GET /comments/{id}`。 检查文本、父帖子链接、创建者链接和预期资源（如果存在）。

**使用说明**

- 请勿添加创建ID或尝试选择具有createdBy的其他创建者。
- 可读状态字段不是此注释正文的已发布状态转换控件。
- 此操作不会将userMentions链接转换为保证的标记或通知操作。

<a id="endpoint-33"></a>

### 端点33

**GET/comments/{id}**

阅读评论和支持的相关帖子或创建者信息。

**访问和评分**

| 项目 | 要求 |
| --- | --- |
| 学习者上下文 | 可用于`learner:read` |
| 管理上下文 | 不可用。 管理员OAuth授权不授权此操作。 |
| 发布率 | 每分钟15个请求 |

**在呼叫之前**

使用来自`GET /posts/{id}/comments`的注释ID或注释创建响应。 使用目标呼叫者的学习者令牌。

**参数**

| 姓名 | 位置 | 必填项 | 类型/默认 | 使用和ID源 |
| --- | --- | --- | --- | --- |
| ID | 路径 | 是 | 字符串 | 注释ID来自`GET /posts/{id}/comments`或其创建响应`data.id`。 |
| 包括 | 查询 | 否 | 字符串 | 从parent或createdBy开始，扩展支持的关系。 |

**请求**

```http
GET https://learningmanager.adobe.com/primeapi/v2/comments/112101
```

**请求正文**

**无正文。** 使用显示的路径和查询参数。

**响应**

200正常，带有一个注释资源。 缩写形状：

```json
{
  "data": {
    "id": "112101",
    "type": "comment",
    "attributes": {
      "text": "Check the board audience and the learner's permitted access.",
      "richText": "Check the board audience and the learner's permitted access.",
      "state": "ACTIVE",
      "dateCreated": "2026-10-21T10:15:00.000Z",
      "dateUpdated": "2026-10-21T10:15:00.000Z",
      "replyCount": 1,
      "upVote": 2,
      "downVote": 0,
      "isPinned": "false",
      "isCorrectAnswer": false
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48214",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "93101",
          "type": "post"
        }
      }
    }
  }
}
```

**分页、排序和包含**

| 特色 | 支持 |
| --- | --- |
| 分页 | 不适用。 |
| 排序 | 不适用。 |
| 学习者包括 | 已发布。 从parent或createdBy开始。 对返回的帖子讨论区扩展parent.parent，或对其创建者扩展parent.parent.createdBy。 userMentions是用户链接，而不是编辑指令。 |
| 管理员包括 | 不可用；操作在管理员上下文中不可用。 |

**错误和后续步骤**

| HTTP | 响应标题 | 条件/详细信息 | 故障排除 |
| --- | --- | --- | --- |
| 401 | 未经授权的访问 | 检查学习者授权和允许的访问权限。 | [按顺序排列的步骤](#error-auth) |
| 401 | 未经授权的访问 | 用户无法访问给定的CommentId。 | [按顺序排列的步骤](#error-comment-access) |
| 400 | 对象不存在 | 评论结果或请求的相关结果不可用。 | [按顺序排列的步骤](#error-object) |
| 400 | 请求错误。 检查URL、参数和标题 | 包含路径无效。 | [按顺序排列的步骤](#error-include) |
| 400 | 不支持的媒体类型 | 更正Accept（接受）和Content-Type（对于JSON写入）。 | [按顺序排列的步骤](#error-media) |

**确认结果**

阅读`data.id`、`attributes.text`/richText、isCorrectAnswer和父帖子链接。 读取位于`attributes.resource`，而不是`relationships.resource`的嵌入资源字段。

**使用说明**

- 注释所有者是linked createdBy用户。 问号所有者是另一种用于答案标记的所有权检查。
- 即使是在干净的详细信息调用中，也可在所提及的用户中返回。

<a id="endpoint-34"></a>

### 端点34

**PATCH/comments/{id}**

以所有者的身份编辑注释内容，或将正确答案标记更改为问题帖子所有者。

**访问和评分**

| 项目 | 要求 |
| --- | --- |
| 学习者上下文 | 可用于`learner:read`，`learner:write` |
| 管理上下文 | 不可用。 管理员OAuth授权不授权此操作。 |
| 发布率 | 每分钟15个请求 |

**在呼叫之前**

对于主要内容示例，使用注释所有者的学习者令牌。 读取注释并在路径和正文中使用其`data.id`。 对于答案标记，请使用下面单独的“问题所有者”示例。

**参数**

| 姓名 | 位置 | 必填项 | 类型/默认 | 使用和ID源 |
| --- | --- | --- | --- | --- |
| ID | 路径 | 是 | 字符串 | 注释ID来自`GET /posts/{id}/comments`或其创建响应`data.id`。 |
| 正文 | 主体 | 是 | JSON数据对象 | type=comment；匹配id；支持的内容字段或应答标记更改。 |

**请求**

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/comments/112101
```

**请求正文**

用test-account值替换示例值。 将此JSON粘贴为单独的请求正文：

```json
{
  "data": {
    "id": "112101",
    "type": "comment",
    "attributes": {
      "text": "Check the board audience, caller access, and the actual parent ID."
    }
  }
}
```

| 正文字段 | 要求 |
| --- | --- |
| `data.id` / `data.type` | 匹配注释ID和类型=注释。 |
| 文本/富文本 | 内容编辑需要注释所有者。 以非空richText优先。 |
| isCorrectAnswer | 布尔值。 更改它需要父QUESTION帖子的所有者。 |
| isPinned / otherData / commentMarker | 可选的键入内容字段使用的是；isPinned是一个字符串。 |
| 资源 | 仅使用预期的资源替换。 首先阅读当前内容；不得意外发送空替换内容。 |
| state、counts、dates、createdBy、userMentions | 未作为普通编辑转发。 不是评论所有者的帖子所有者不会通过答案标记获得内容编辑权限。 |

**响应**

200对生成的注释无误。 缩写的内容编辑形状：

```json
{
  "data": {
    "id": "112101",
    "type": "comment",
    "attributes": {
      "text": "Check the board audience, caller access, and the actual parent ID.",
      "richText": "Check the board audience, caller access, and the actual parent ID.",
      "state": "ACTIVE",
      "dateCreated": "2026-10-21T10:15:00.000Z",
      "dateUpdated": "2026-10-21T10:15:00.000Z",
      "replyCount": 1,
      "upVote": 2,
      "downVote": 0,
      "isPinned": "false",
      "isCorrectAnswer": false
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48214",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "93101",
          "type": "post"
        }
      }
    }
  }
}
```

**分页、排序和包含**

| 特色 | 支持 |
| --- | --- |
| 分页 | 不适用。 |
| 排序 | 不适用。 |
| 学习者包括 | 未发布或未使用此操作。 |
| 管理员包括 | 不可用；操作在管理员上下文中不可用。 |

**错误和后续步骤**

| HTTP | 响应标题 | 条件/详细信息 | 故障排除 |
| --- | --- | --- | --- |
| 401 | 未经授权的访问 | 检查学习者授权和允许的访问权限。 | [按顺序排列的步骤](#error-auth) |
| 400 | 字段缺失/字段值不正确 | 请求负载中缺少正文ID或ID不匹配。 | [按顺序排列的步骤](#error-content-id) |
| 401 | 未经授权的访问 | 调用方缺少内容或应答标记所有权。 | [按顺序排列的步骤](#error-answer) |
| 400 | 请求错误。 检查URL、参数和标题 | 帖子不是回答标记请求的QUESTION类型。 | [按顺序排列的步骤](#error-answer) |
| 400 | 请求错误。 检查URL、参数和标头/对象不存在 | 活动注释或父上下文不可用。 | [按顺序排列的步骤](#error-comment-access) |
| 400 | 字段类型不正确 | 键入的正文字段错误。 | [按顺序排列的步骤](#error-body) |
| 403 | BAD_WORD_FOUND | 请求中提供的单词不可接受。 | [按顺序排列的步骤](#error-profanity) |
| 400 | 不支持的媒体类型 | 更正Accept（接受）和Content-Type（对于JSON写入）。 | [按顺序排列的步骤](#error-media) |
| 400 | 为属性/正文提供的格式无效，请检查您的输入负载 | JSON格式不正确或请求正文无法读取。 | [按顺序排列的步骤](#error-json-format) |

**确认结果**

`GET /comments/112101`并比较请求的内容或isCorrectAnswer。 对于答案更改，同时GET父帖子并检查isAnswered。 确认实际属于此调用方允许操作的属性。

**使用说明**

- 不是评论所有者的问答式所有者可以更改答案标记，但其他评论属性不属于该上下文中的内容编辑。
- 通过此正文将状态更改为DELETED不是删除；请使用`DELETE /comments/{id}`。
- 资源替换可能会影响以前的附件。 发送审慎值并读取结果。

#### 标记问题答案

此独立正文将&#x200B;**问题帖子所有者的学习者令牌**&#x200B;与`learner:read`和`learner:write`一起使用。 帖子必须具有postingType=QUESTION，并且112101必须是`GET /posts/93101/comments`返回的注释。 注释所有者可以是不同的学习者。

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/comments/112101
```

```json
{
  "data": {
    "id": "112101",
    "type": "comment",
    "attributes": {
      "isCorrectAnswer": true
    }
  }
}
```

使用false而不是true取消标记答案。 如果帖子所有者不是注释所有者，则其他注释字段不会变为内容编辑。 确认返回的评论isCorrectAnswer和帖子通过它们支持的GET得到回答。

<a id="endpoint-35"></a>

### 端点35

**DELETE/comments/{id}**

通过其支持的删除操作删除选定的注释。

**访问和评分**

| 项目 | 要求 |
| --- | --- |
| 学习者上下文 | 可用于`learner:read`，`learner:write` |
| 管理上下文 | 不可用。 管理员OAuth授权不授权此操作。 |
| 发布率 | 每分钟15个请求 |

**在呼叫之前**

在允许删除测试帐户之前，阅读评论并保留其返回的评论ID、父帖子ID和预期内容。

**参数**

| 姓名 | 位置 | 必填项 | 类型/默认 | 使用和ID源 |
| --- | --- | --- | --- | --- |
| ID | 路径 | 是 | 字符串 | 注释ID来自`GET /posts/{id}/comments`或其创建响应`data.id`。 |

**请求**

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/comments/112101
```

**请求正文**

**无正文。** 使用显示的路径和查询参数。

**响应**

204无内容无可奉告JSON正文。

```http
HTTP/1.1 204 No Content
```

**分页、排序和包含**

| 特色 | 支持 |
| --- | --- |
| 分页 | 不适用。 |
| 排序 | 不适用。 |
| 学习者包括 | 未发布或未使用此操作。 |
| 管理员包括 | 不可用；操作在管理员上下文中不可用。 |

**错误和后续步骤**

| HTTP | 响应标题 | 条件/详细信息 | 故障排除 |
| --- | --- | --- | --- |
| 401 | 未经授权的访问 | 检查学习者授权和允许的访问权限。 | [按顺序排列的步骤](#error-auth) |
| 400 | 对象不存在 | 注释ID在此帐户/类型上下文中不可用。 | [按顺序排列的步骤](#error-object) |
| 400 | 删除失败。 检查输入。 | 未找到注释：： `<commentId>`，包括已删除的目标。 | [按顺序排列的步骤](#error-delete) |
| 400 | 请求错误。 检查URL、参数和标头/对象不存在 | 有效的评论、帖子或讨论区上下文不可用。 | [按顺序排列的步骤](#error-comment-access) |
| 400 | 不支持的媒体类型 | 更正Accept（接受）和Content-Type（对于JSON写入）。 | [按顺序排列的步骤](#error-media) |

**确认结果**

使用单独授权的注释详细信息或读取的父注释列表来协调状态。 例如，在允许的情况下使用`GET /posts/93101/comments?ids=112101&filter.state=DELETED`，并检查返回`attributes.state`。

**使用说明**

- 实际成功回复是204，而不是引用的一般回复200。
- 不要仅从角色/访问错误推断删除操作。 删除和投票删除是单独的操作。

<a id="endpoint-36"></a>

### 端点36

**POST/comments/{id}/reportAbuse**

报告具有说明性原因的选定注释。

**访问和评分**

| 项目 | 要求 |
| --- | --- |
| 学习者上下文 | 可用于`learner:read`，`learner:write` |
| 管理上下文 | 不可用。 管理员OAuth授权不授权此操作。 |
| 发布率 | 每分钟15个请求 |

**在呼叫之前**

使用选定帖子的评论列表返回的评论ID。 在报告之前，确认目标注释和活动的父上下文。

**参数**

| 姓名 | 位置 | 必填项 | 类型/默认 | 使用和ID源 |
| --- | --- | --- | --- | --- |
| ID | 路径 | 是 | 字符串 | 注释ID来自`GET /posts/{id}/comments`或其创建响应`data.id`。 |
| 正文 | 主体 | 是 | JSON数据对象 | 带有解释性原因字符串的type=reportAbuse。 |

**请求**

```http
POST https://learningmanager.adobe.com/primeapi/v2/comments/112101/reportAbuse
```

**请求正文**

用test-account值替换示例值。 将此JSON粘贴为单独的请求正文：

```json
{
  "data": {
    "type": "reportAbuse",
    "attributes": {
      "reason": "The comment is not relevant to the question."
    }
  }
}
```

| 正文字段 | 要求 |
| --- | --- |
| `data.type` | reportAbuse。 |
| `data.attributes.reason` | 字符串形式的预期报告原因。 |
| `data.id` | 不要构造报表ID；URI标识目标。 |

**响应**

已创建201，无响应正文。 未返回报告资源ID。

```http
HTTP/1.1 201 Created
```

**分页、排序和包含**

| 特色 | 支持 |
| --- | --- |
| 分页 | 不适用。 |
| 排序 | 不适用。 |
| 学习者包括 | 未发布或未使用此操作。 |
| 管理员包括 | 不可用；操作在管理员上下文中不可用。 |

**错误和后续步骤**

| HTTP | 响应标题 | 条件/详细信息 | 故障排除 |
| --- | --- | --- | --- |
| 401 | 未经授权的访问 | 检查学习者授权和允许的访问权限。 | [按顺序排列的步骤](#error-auth) |
| 400 | 请求错误。 检查URL、参数和标头/对象不存在 | 评论或活动的父上下文不可用。 | [按顺序排列的步骤](#error-comment-access) |
| 400 | 数据对象缺失/字段类型不正确/一般错误。 检查您的输入。 | 报表正文格式不正确。 | [按顺序排列的步骤](#error-body) |
| 400 | 不支持的媒体类型 | 更正Accept（接受）和Content-Type（对于JSON写入）。 | [按顺序排列的步骤](#error-media) |
| 400 | 为属性/正文提供的格式无效，请检查您的输入负载 | JSON格式不正确或请求正文无法读取。 | [按顺序排列的步骤](#error-json-format) |

**确认结果**

检查201响应中是否有预期目标。 使用适当的“社交学习”审核工作流程进行跟进；此用户组不提供报告状态GET。

**使用说明**

- 成功响应是没有JSON报告资源的201，而不是API参考中显示的通用200模型。
- 请使用注释ID，而非父帖子ID或回复ID。

<a id="endpoint-37"></a>

### 端点37

**POST/comments/{id}/vote**

为活动评论提交学习者的“向上”或“向下”投票。

**访问和评分**

| 项目 | 要求 |
| --- | --- |
| 学习者上下文 | 可用于`learner:read`，`learner:write` |
| 管理上下文 | 不可用。 管理员OAuth授权不授权此操作。 |
| 发布率 | 每分钟15个请求 |

**在呼叫之前**

阅读目标评论并确认要激活的帖子/讨论区上下文。 使用其注释ID并明确发送投票方向。

**参数**

| 姓名 | 位置 | 必填项 | 类型/默认 | 使用和ID源 |
| --- | --- | --- | --- | --- |
| ID | 路径 | 是 | 字符串 | 注释ID来自`GET /posts/{id}/comments`或其创建响应`data.id`。 |
| 动作 | 查询 | 否；明确发送 | 字符串；缺省为UP | 允许的值： UP、DOWN。 省略是适用的。 |

**请求**

```http
POST https://learningmanager.adobe.com/primeapi/v2/comments/112101/vote?action=UP
```

**请求正文**

**无正文。** 使用显示的路径和查询参数。

**响应**

200没有响应正文，没有返回的注释资源。

```http
HTTP/1.1 200 OK
```

**分页、排序和包含**

| 特色 | 支持 |
| --- | --- |
| 分页 | 不适用。 |
| 排序 | 不适用。 |
| 学习者包括 | 未发布或未使用此操作。 |
| 管理员包括 | 不可用；操作在管理员上下文中不可用。 |

**错误和后续步骤**

| HTTP | 响应标题 | 条件/详细信息 | 故障排除 |
| --- | --- | --- | --- |
| 401 | 未经授权的访问 | 检查学习者授权和允许的访问权限。 | [按顺序排列的步骤](#error-auth) |
| 400 | 字段类型不正确 | 不支持的操作值。 | [按顺序排列的步骤](#error-query-values) |
| 400 | 请求错误。 检查URL、参数和标头/对象不存在 | 不可用于活动注释或父上下文。 | [按顺序排列的步骤](#error-comment-access) |
| 400 | 不支持的媒体类型 | 更正Accept（接受）和Content-Type（对于JSON写入）。 | [按顺序排列的步骤](#error-media) |

**确认结果**

`GET /comments/112101`具有相同的学习者上下文，并协调返回的投票信息和计数器。 请不要将计数器用作请求ID。

**使用说明**

- 没有尸体。 upVote、downVote和myVoteStatus响应字段不是输入vote命令。
- 显式发送预期操作；不依赖于引用的必需/默认组合。

<a id="endpoint-38"></a>

### 端点38

**DELETE/comments/{id}/vote**

从评论中删除来电者预期的UP或DOWN投票操作。

**访问和评分**

| 项目 | 要求 |
| --- | --- |
| 学习者上下文 | 可用于`learner:read`，`learner:write` |
| 管理上下文 | 不可用。 管理员OAuth授权不授权此操作。 |
| 发布率 | 每分钟15个请求 |

**在呼叫之前**

阅读目标注释并协调学习者想要删除的方向。 不要通过其他学习者的投票推断出呼叫者的操作。

**参数**

| 姓名 | 位置 | 必填项 | 类型/默认 | 使用和ID源 |
| --- | --- | --- | --- | --- |
| ID | 路径 | 是 | 字符串 | 注释ID来自`GET /posts/{id}/comments`或其创建响应`data.id`。 |
| 动作 | 查询 | 否；明确发送 | 字符串；缺省为UP | 允许的值： UP、DOWN。 匹配预期的移除方向。 |

**请求**

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/comments/112101/vote?action=UP
```

**请求正文**

**无正文。** 使用显示的路径和查询参数。

**响应**

200正常，没有响应正文。

```http
HTTP/1.1 200 OK
```

**分页、排序和包含**

| 特色 | 支持 |
| --- | --- |
| 分页 | 不适用。 |
| 排序 | 不适用。 |
| 学习者包括 | 未发布或未使用此操作。 |
| 管理员包括 | 不可用；操作在管理员上下文中不可用。 |

**错误和后续步骤**

| HTTP | 响应标题 | 条件/详细信息 | 故障排除 |
| --- | --- | --- | --- |
| 401 | 未经授权的访问 | 检查学习者授权和允许的访问权限。 | [按顺序排列的步骤](#error-auth) |
| 400 | 删除失败。 检查输入。 | 当移除检查未找到记录表决时，尚未对评论进行投票。 | [按顺序排列的步骤](#error-no-vote) |
| 400 | 字段类型不正确 | 不支持的操作值。 | [按顺序排列的步骤](#error-query-values) |
| 400 | 请求错误。 检查URL、参数和标头/对象不存在 | 不可用于活动注释或父上下文。 | [按顺序排列的步骤](#error-comment-access) |
| 400 | 不支持的媒体类型 | 更正Accept（接受）和Content-Type（对于JSON写入）。 | [按顺序排列的步骤](#error-media) |

**确认结果**

`GET /comments/112101`具有相同的学习者上下文，并且协调返回的投票信息。 保留注释本身；此操作不会删除注释。

**使用说明**

- 省略的操作应用UP；显式发送预期方向。
- 尽管采用了广告中的参考响应模型，但不要期望得到评论JSON正文。

<a id="reply"></a>

## 回复API

使用该评论的回复列表返回的回复ID继续该评论会话。 回复内容编辑需要回复所有者；评论或帖子所有者不会自动成为回复所有者。

<a id="endpoint-39"></a>

### 端点39

**GET/comments/{id}/replies**

使用支持的状态和日期过滤器列出选定注释下的回复。

**访问和评分**

| 项目 | 要求 |
| --- | --- |
| 学习者上下文 | 可用于`learner:read` |
| 管理上下文 | 不可用。 管理员OAuth授权不授权此操作。 |
| 发布率 | 每分钟15个请求 |

**在呼叫之前**

从`GET /posts/{id}/comments`获取注释ID，并使用旨在读取对话串的学习者上下文。

**参数**

| 姓名 | 位置 | 必填项 | 类型/默认 | 使用和ID源 |
| --- | --- | --- | --- | --- |
| ID | 路径 | 是 | 字符串 | 来自`GET /posts/{id}/comments`的父注释ID；不是回复ID。 |
| 包括 | 查询 | 否 | 字符串 | 相关路径，如parent和createdBy。 |
| 页面[偏移] | 查询 | 否 | 整数；默认值0 | 要跳过的记录数。 请使用非负值。 |
| 第[页限制] | 查询 | 否 | 整数；默认值10 | 正常最大值10，带或不带include。 请使用正页面大小。 |
| 排序 | 查询 | 否 | 字符串；默认 — dateUpdated | 允许： dateCreated、dateUpdated、-dateCreated、-dateUpdated。 |
| ids | 查询 | 否 | 逗号分隔的回复ID；最多10个 | 为此评论返回的回复ID；帐户和父约束仍然存在。 |
| filter.state | 查询 | 否 | 字符串 | 允许：活动、已删除。 对于预期的Active-Reply视图，请使用“活动”。 |

**请求**

```http
GET https://learningmanager.adobe.com/primeapi/v2/comments/112101/replies?page[offset]=0&page[limit]=10&sort=-dateUpdated&filter.state=ACTIVE
```

**请求正文**

**无正文。** 使用显示的路径和查询参数。

**响应**

200 OK with reply resources. 缩写形状：

```json
{
  "data": [
    {
      "id": "121101",
      "type": "reply",
      "attributes": {
        "text": "Use the returned board ID and the intended learner context.",
        "richText": "Use the returned board ID and the intended learner context.",
        "state": "ACTIVE",
        "dateCreated": "2026-10-21T10:30:00.000Z",
        "dateUpdated": "2026-10-21T10:30:00.000Z",
        "upVote": 1,
        "downVote": 0,
        "isPinned": "false"
      },
      "relationships": {
        "createdBy": {
          "data": {
            "id": "48215",
            "type": "user"
          }
        },
        "parent": {
          "data": {
            "id": "112101",
            "type": "comment"
          }
        }
      }
    }
  ]
}
```

**分页、排序和包含**

| 特色 | 支持 |
| --- | --- |
| 分页 | 偏移；默认值0/10；正常端点10。 最多10个ids查询条目。 |
| 排序 | 四种支持的日期排序；缺省为 — dateUpdated。 |
| 学习者包括 | 已发布。 从parent或createdBy开始。 为帖子扩展parent.parent，然后为讨论区扩展parent.parent.parent. 按类型和ID解析每个返回的关系。 |
| 管理员包括 | 不可用；操作在管理员上下文中不可用。 |

**错误和后续步骤**

| HTTP | 响应标题 | 条件/详细信息 | 故障排除 |
| --- | --- | --- | --- |
| 401 | 未经授权的访问 | 检查学习者授权和允许的访问权限。 | [按顺序排列的步骤](#error-auth) |
| 400 | 超出页面限制 | 正常的最大页数是10。 | [按顺序排列的步骤](#error-page) |
| 400 | 请求错误。 检查URL、参数和标题 | 更正负页值和无效查询值。 | [按顺序排列的步骤](#error-format) |
| 401 | 未经授权的访问 | 来电者无法访问评论/讨论区上下文。 | [按顺序排列的步骤](#error-reply-access) |
| 400 | 请求错误。 检查URL、参数和标题 | 超过10个查询ID条目。 | [按顺序排列的步骤](#error-ids) |
| 400 | 请求错误。 检查URL、参数和标题 | 包含路径无效。 | [按顺序排列的步骤](#error-include) |
| 400 | 字段类型不正确 | 不支持的状态或排序值。 | [按顺序排列的步骤](#error-query-values) |
| 400 | 不支持的媒体类型 | 更正Accept（接受）和Content-Type（对于JSON写入）。 | [按顺序排列的步骤](#error-media) |

**确认结果**

将`data[].id`作为回复ID读取。 读取每个回复的父评论的`relationships.parent.data`，然后将该评论的父链接用于该帖子。

**使用说明**

- 此列表返回回复，而不是所选帖子的顶级评论。
- 提及的用户可在没有显式包含查询的包含中显示。
- 空白页面不是通用的删除主页信号。

<a id="endpoint-40"></a>

### 端点40

**POST/comments/{id}/replies**

为选定的活动注释创建回复。

**访问和评分**

| 项目 | 要求 |
| --- | --- |
| 学习者上下文 | 可用于`learner:read`，`learner:write` |
| 管理上下文 | 不可用。 管理员OAuth授权不授权此操作。 |
| 发布率 | 每分钟15个请求 |

**在呼叫之前**

使用所选帖子注释列表中的注释ID。 检查现有注释和可用帖子/讨论区上下文。 学习者令牌用于标识回复创建者。

**参数**

| 姓名 | 位置 | 必填项 | 类型/默认 | 使用和ID源 |
| --- | --- | --- | --- | --- |
| ID | 路径 | 是 | 字符串 | 来自`GET /posts/{id}/comments`的父注释ID。 |
| 正文 | 主体 | 是 | JSON数据对象 | type=用预期文本或富文本回复。 |

**请求**

```http
POST https://learningmanager.adobe.com/primeapi/v2/comments/112101/replies
```

**请求正文**

用test-account值替换示例值。 将此JSON粘贴为单独的请求正文：

```json
{
  "data": {
    "type": "reply",
    "attributes": {
      "text": "Use the returned board ID and the intended learner context."
    }
  }
}
```

| 正文字段 | 要求 |
| --- | --- |
| `data.type` | 回复。 |
| `data.id` | 创建时省略。 |
| 文本/富文本 | 发送预期的回复内容；非空richText优先。 |
| otherData / isPinned | 可选的键入字段。 isPinned是字符串，而不是JSON布尔值。 |
| 资源 | 创建时提供的可选平面`attributes.resource`对象；resource.data不能为空。 |
| state、counts、dates、createdBy、userMentions | 可读值不会作为普通回复创建编辑进行转发。 URI选择父注释。 |

**响应**

200 OK以及生成的回复。 缩写形状：

```json
{
  "data": {
    "id": "121101",
    "type": "reply",
    "attributes": {
      "text": "Use the returned board ID and the intended learner context.",
      "richText": "Use the returned board ID and the intended learner context.",
      "state": "ACTIVE",
      "dateCreated": "2026-10-21T10:30:00.000Z",
      "dateUpdated": "2026-10-21T10:30:00.000Z",
      "upVote": 1,
      "downVote": 0,
      "isPinned": "false"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48215",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "112101",
          "type": "comment"
        }
      }
    }
  }
}
```

**分页、排序和包含**

| 特色 | 支持 |
| --- | --- |
| 分页 | 不适用。 |
| 排序 | 不适用。 |
| 学习者包括 | 未发布或未使用此操作。 |
| 管理员包括 | 不可用；操作在管理员上下文中不可用。 |

**错误和后续步骤**

| HTTP | 响应标题 | 条件/详细信息 | 故障排除 |
| --- | --- | --- | --- |
| 401 | 未经授权的访问 | 检查学习者授权和允许的访问权限。 | [按顺序排列的步骤](#error-auth) |
| 400 | 请求错误。 检查URL、参数和标头/对象不存在 | 活动注释或父上下文不可用。 | [按顺序排列的步骤](#error-reply-access) |
| 401 | 未经授权的访问 | 呼叫者无法使用父主板。 | [按顺序排列的步骤](#error-reply-access) |
| 400 | 请求错误。 检查URL、参数和标题 | 提供了创建ID。 | [按顺序排列的步骤](#error-content-id) |
| 400 | 字段类型不正确/数据对象缺失/一般错误。 检查您的输入。 | 正文形状或键入的字段不正确。 | [按顺序排列的步骤](#error-body) |
| 400 | 缺少字段 | 提供资源时，资源中的数据字段为空。 | [按顺序排列的步骤](#error-resource-data) |
| 403 | BAD_WORD_FOUND | 请求中提供的单词不可接受。 | [按顺序排列的步骤](#error-profanity) |
| 400 | 不支持的媒体类型 | 更正Accept（接受）和Content-Type（对于JSON写入）。 | [按顺序排列的步骤](#error-media) |
| 400 | 为属性/正文提供的格式无效，请检查您的输入负载 | JSON格式不正确或请求正文无法读取。 | [按顺序排列的步骤](#error-json-format) |

**确认结果**

读取返回`data.id`，然后返回`GET /replies/{id}`。 检查文本、创建者、父注释链接和任何预期的资源。

**使用说明**

- 请勿在创建时提供回复ID或使用createdBy选择其他创建者。
- 使用public type=reply请求形状。 可读状态、计数器和userMentions不是创建控件。

<a id="endpoint-41"></a>

### 端点41

**GET/replies/{id}**

阅读一条回复及其支持的相关评论或创建者上下文。

**访问和评分**

| 项目 | 要求 |
| --- | --- |
| 学习者上下文 | 可用于`learner:read` |
| 管理上下文 | 不可用。 管理员OAuth授权不授权此操作。 |
| 发布率 | 每分钟15个请求 |

**在呼叫之前**

请使用`GET /comments/{id}/replies`或其创建响应的回复ID，而不是顶级注释ID。

**参数**

| 姓名 | 位置 | 必填项 | 类型/默认 | 使用和ID源 |
| --- | --- | --- | --- | --- |
| ID | 路径 | 是 | 字符串 | 来自`GET /comments/{id}/replies`的回复ID或回复创建响应`data.id`。 |
| 包括 | 查询 | 否 | 字符串 | 从parent或createdBy开始，然后扩展支持的关系。 |

**请求**

```http
GET https://learningmanager.adobe.com/primeapi/v2/replies/121101
```

**请求正文**

**无正文。** 使用显示的路径和查询参数。

**响应**

200正常，只有一个回复资源。 缩写形状：

```json
{
  "data": {
    "id": "121101",
    "type": "reply",
    "attributes": {
      "text": "Use the returned board ID and the intended learner context.",
      "richText": "Use the returned board ID and the intended learner context.",
      "state": "ACTIVE",
      "dateCreated": "2026-10-21T10:30:00.000Z",
      "dateUpdated": "2026-10-21T10:30:00.000Z",
      "upVote": 1,
      "downVote": 0,
      "isPinned": "false"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48215",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "112101",
          "type": "comment"
        }
      }
    }
  }
}
```

**分页、排序和包含**

| 特色 | 支持 |
| --- | --- |
| 分页 | 不适用。 |
| 排序 | 不适用。 |
| 学习者包括 | 已发布。 从parent或createdBy开始。 为帖子扩展parent.parent，然后为讨论区扩展parent.parent.parent. 按类型和ID解析每个返回的关系。 |
| 管理员包括 | 不可用；操作在管理员上下文中不可用。 |

**错误和后续步骤**

| HTTP | 响应标题 | 条件/详细信息 | 故障排除 |
| --- | --- | --- | --- |
| 401 | 未经授权的访问 | 检查学习者授权和允许的访问权限。 | [按顺序排列的步骤](#error-auth) |
| 401 | 未经授权的访问 | 用户无法访问给定的CommentId，可返回此回复上下文的注释ID。 | [按顺序排列的步骤](#error-reply-access) |
| 400 | 对象不存在 | 回复结果或相关结果不可用。 | [按顺序排列的步骤](#error-object) |
| 400 | 请求错误。 检查URL、参数和标题 | 包含路径无效。 | [按顺序排列的步骤](#error-include) |
| 400 | 不支持的媒体类型 | 更正Accept（接受）和Content-Type（对于JSON写入）。 | [按顺序排列的步骤](#error-media) |

**确认结果**

将`data.id`作为回复ID读取，将`relationships.parent.data`作为父注释。 如果存在，请直接读取`attributes.resource`；它是嵌入对象，而不是关系标识符。

**使用说明**

- 回复所有者是linked createdBy用户，不一定是帖子或评论所有者。
- 提及的用户可在包含中进行全新阅读。

<a id="endpoint-42"></a>

### 端点42

**PATCH/replies/{id}**

以经过身份验证的回复所有者的身份编辑回复内容。

**访问和评分**

| 项目 | 要求 |
| --- | --- |
| 学习者上下文 | 可用于`learner:read`，`learner:write` |
| 管理上下文 | 不可用。 管理员OAuth授权不授权此操作。 |
| 发布率 | 每分钟15个请求 |

**在呼叫之前**

GET当前回复，并使用回复所有者的学习者令牌。 将其`data.id`复制到路径和正文中，并发送预期的内容更改。

**参数**

| 姓名 | 位置 | 必填项 | 类型/默认 | 使用和ID源 |
| --- | --- | --- | --- | --- |
| ID | 路径 | 是 | 字符串 | 来自`GET /comments/{id}/replies`的回复ID或回复创建响应`data.id`。 |
| 正文 | 主体 | 是 | JSON数据对象 | type=reply以及匹配的id和支持的内容字段。 |

**请求**

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/replies/121101
```

**请求正文**

用test-account值替换示例值。 将此JSON粘贴为单独的请求正文：

```json
{
  "data": {
    "id": "121101",
    "type": "reply",
    "attributes": {
      "text": "Use the returned board ID, parent comment ID, and intended learner context."
    }
  }
}
```

| 正文字段 | 要求 |
| --- | --- |
| `data.id` / `data.type` | 匹配回复ID和public type=reply。 |
| 文本/富文本 | 内容编辑需要回复所有者。 以非空richText优先。 |
| otherData / isPinned | 可选的键入内容字段；isPinned是一个字符串。 |
| 资源 | 只是故意替换资源。 更改前先阅读当前附件/内容。 |
| state、counts、dates、createdBy、userMentions | 未作为普通编辑转发。 请勿将此正文用于生命周期过渡或保证提及操作。 |

**响应**

200 OK以及生成的回复。 缩写形状：

```json
{
  "data": {
    "id": "121101",
    "type": "reply",
    "attributes": {
      "text": "Use the returned board ID, parent comment ID, and intended learner context.",
      "richText": "Use the returned board ID, parent comment ID, and intended learner context.",
      "state": "ACTIVE",
      "dateCreated": "2026-10-21T10:30:00.000Z",
      "dateUpdated": "2026-10-21T10:30:00.000Z",
      "upVote": 1,
      "downVote": 0,
      "isPinned": "false"
    },
    "relationships": {
      "createdBy": {
        "data": {
          "id": "48215",
          "type": "user"
        }
      },
      "parent": {
        "data": {
          "id": "112101",
          "type": "comment"
        }
      }
    }
  }
}
```

**分页、排序和包含**

| 特色 | 支持 |
| --- | --- |
| 分页 | 不适用。 |
| 排序 | 不适用。 |
| 学习者包括 | 未发布或未使用此操作。 |
| 管理员包括 | 不可用；操作在管理员上下文中不可用。 |

**错误和后续步骤**

| HTTP | 响应标题 | 条件/详细信息 | 故障排除 |
| --- | --- | --- | --- |
| 401 | 未经授权的访问 | 检查学习者授权和允许的访问权限。 | [按顺序排列的步骤](#error-auth) |
| 400 | 字段缺失/字段值不正确 | 请求负载中缺少正文ID或ID不匹配。 | [按顺序排列的步骤](#error-content-id) |
| 401 | 未经授权的访问 | 呼叫者不是回复所有者。 | [按顺序排列的步骤](#error-reply-access) |
| 400 | 请求错误。 检查URL、参数和标头/对象不存在 | 活动回复或父上下文不可用。 | [按顺序排列的步骤](#error-reply-access) |
| 400 | 字段类型不正确 | 键入的字段错误。 | [按顺序排列的步骤](#error-body) |
| 403 | BAD_WORD_FOUND | 请求中提供的单词不可接受。 | [按顺序排列的步骤](#error-profanity) |
| 400 | 不支持的媒体类型 | 更正Accept（接受）和Content-Type（对于JSON写入）。 | [按顺序排列的步骤](#error-media) |
| 400 | 为属性/正文提供的格式无效，请检查您的输入负载 | JSON格式不正确或请求正文无法读取。 | [按顺序排列的步骤](#error-json-format) |

**确认结果**

`GET /replies/121101`与预期的学习者上下文进行比较，并将请求的实际内容、大头针和资源字段进行比较。 重新读取值，而不是假定每个接受的字段都已更改。

**使用说明**

- 帖子所有者、评论所有者、讨论区版主或管理员不能替代此内容PATCH上的回复所有者。
- 使用`DELETE /replies/{id}`进行删除；此内容正文中的状态不会作为生命周期编辑转发。
- 空资源替换可能会影响以前的附件。 发送审慎值并验证结果。

<a id="endpoint-43"></a>

### 端点43

**DELETE/replies/{id}**

通过支持的删除操作删除选定的回复。

**访问和评分**

| 项目 | 要求 |
| --- | --- |
| 学习者上下文 | 可用于`learner:read`，`learner:write` |
| 管理上下文 | 不可用。 管理员OAuth授权不授权此操作。 |
| 发布率 | 每分钟15个请求 |

**在呼叫之前**

在允许删除测试帐户之前，读取并确认该回复，并从其链接中保留实际的父注释ID。

**参数**

| 姓名 | 位置 | 必填项 | 类型/默认 | 使用和ID源 |
| --- | --- | --- | --- | --- |
| ID | 路径 | 是 | 字符串 | 来自`GET /comments/{id}/replies`的回复ID或回复创建响应`data.id`。 |

**请求**

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/replies/121101
```

**请求正文**

**无正文。** 使用显示的路径和查询参数。

**响应**

204无内容，无回复JSON正文。

```http
HTTP/1.1 204 No Content
```

**分页、排序和包含**

| 特色 | 支持 |
| --- | --- |
| 分页 | 不适用。 |
| 排序 | 不适用。 |
| 学习者包括 | 未发布或未使用此操作。 |
| 管理员包括 | 不可用；操作在管理员上下文中不可用。 |

**错误和后续步骤**

| HTTP | 响应标题 | 条件/详细信息 | 故障排除 |
| --- | --- | --- | --- |
| 401 | 未经授权的访问 | 检查学习者授权和允许的访问权限。 | [按顺序排列的步骤](#error-auth) |
| 400 | 对象不存在 | 回复ID在此帐户/类型上下文中不可用。 | [按顺序排列的步骤](#error-object) |
| 400 | 删除失败。 检查输入。 | 未找到回复：： `<replyId>`，包括已删除的目标。 | [按顺序排列的步骤](#error-delete) |
| 400 | 请求错误。 检查URL、参数和标头/对象不存在 | 活动回复或父上下文不可用。 | [按顺序排列的步骤](#error-reply-access) |
| 400 | 不支持的媒体类型 | 更正Accept（接受）和Content-Type（对于JSON写入）。 | [按顺序排列的步骤](#error-media) |

**确认结果**

使用单独授权的回复详细信息或父回复列表读取来协调状态。 例如，在允许的情况下使用`GET /comments/112101/replies?ids=121101&filter.state=DELETED`，并检查返回`attributes.state`。

**使用说明**

- 实际回复是204，而不是参照中通用的200回复模型。
- 请勿替换父注释ID，或仅根据访问错误推断删除操作。

<a id="endpoint-44"></a>

### 端点44

**POST/replies/{id}/reportAbuse**

报告所选回复及其原因说明。

**访问和评分**

| 项目 | 要求 |
| --- | --- |
| 学习者上下文 | 可用于`learner:read`，`learner:write` |
| 管理上下文 | 不可用。 管理员OAuth授权不授权此操作。 |
| 发布率 | 每分钟15个请求 |

**在呼叫之前**

使用选定评论的回复列表返回的回复ID。 在报告目标上下文和活动父上下文之前，请先确认它们。

**参数**

| 姓名 | 位置 | 必填项 | 类型/默认 | 使用和ID源 |
| --- | --- | --- | --- | --- |
| ID | 路径 | 是 | 字符串 | 来自`GET /comments/{id}/replies`的回复ID或回复创建响应`data.id`。 |
| 正文 | 主体 | 是 | JSON数据对象 | 带有解释性原因字符串的type=reportAbuse。 |

**请求**

```http
POST https://learningmanager.adobe.com/primeapi/v2/replies/121101/reportAbuse
```

**请求正文**

用test-account值替换示例值。 将此JSON粘贴为单独的请求正文：

```json
{
  "data": {
    "type": "reportAbuse",
    "attributes": {
      "reason": "The reply is not relevant to this discussion."
    }
  }
}
```

| 正文字段 | 要求 |
| --- | --- |
| `data.type` | reportAbuse。 |
| `data.attributes.reason` | 字符串形式的预期原因。 |
| `data.id` | 不要构建报告标识符；路径会选择目标回复。 |

**响应**

已创建201，无响应正文。 未返回报告资源ID。

```http
HTTP/1.1 201 Created
```

**分页、排序和包含**

| 特色 | 支持 |
| --- | --- |
| 分页 | 不适用。 |
| 排序 | 不适用。 |
| 学习者包括 | 未发布或未使用此操作。 |
| 管理员包括 | 不可用；操作在管理员上下文中不可用。 |

**错误和后续步骤**

| HTTP | 响应标题 | 条件/详细信息 | 故障排除 |
| --- | --- | --- | --- |
| 401 | 未经授权的访问 | 检查学习者授权和允许的访问权限。 | [按顺序排列的步骤](#error-auth) |
| 400 | 请求错误。 检查URL、参数和标头/对象不存在 | 回复或活动的父上下文不可用。 | [按顺序排列的步骤](#error-reply-access) |
| 400 | 数据对象缺失/字段类型不正确/一般错误。 检查您的输入。 | 报表正文格式不正确。 | [按顺序排列的步骤](#error-body) |
| 400 | 不支持的媒体类型 | 更正Accept（接受）和Content-Type（对于JSON写入）。 | [按顺序排列的步骤](#error-media) |
| 400 | 为属性/正文提供的格式无效，请检查您的输入负载 | JSON格式不正确或请求正文无法读取。 | [按顺序排列的步骤](#error-json-format) |

**确认结果**

检查201结果是否与预期目标相符。 使用“社交学习审核”工作流程进行跟进；这些组不会公开此操作的报告状态GET。

**使用说明**

- 此JSON正文操作报告回复，而不是父注释。
- 不要期望引用通用200响应通告的报告资源主体。

<a id="endpoint-45"></a>

### 端点45

**POST/replies/{id}/vote**

在选定的有效回复上提交学习者的“向上”或“向下”投票操作。

**访问和评分**

| 项目 | 要求 |
| --- | --- |
| 学习者上下文 | 可用于`learner:read`，`learner:write` |
| 管理上下文 | 不可用。 管理员OAuth授权不授权此操作。 |
| 发布率 | 每分钟15个请求 |

**在呼叫之前**

从父注释的回复列表中获取回复ID并检查预期的活动上下文。 明确发送方向。

**参数**

| 姓名 | 位置 | 必填项 | 类型/默认 | 使用和ID源 |
| --- | --- | --- | --- | --- |
| ID | 路径 | 是 | 字符串 | 来自`GET /comments/{id}/replies`的回复ID或回复创建响应`data.id`。 |
| 动作 | 查询 | 否；明确发送 | 字符串；缺省为UP | 允许的值： UP、DOWN。 省略是适用的。 |

**请求**

```http
POST https://learningmanager.adobe.com/primeapi/v2/replies/121101/vote?action=UP
```

**请求正文**

**无正文。** 使用显示的路径和查询参数。

**响应**

200没有响应正文，没有回复资源。

```http
HTTP/1.1 200 OK
```

**分页、排序和包含**

| 特色 | 支持 |
| --- | --- |
| 分页 | 不适用。 |
| 排序 | 不适用。 |
| 学习者包括 | 未发布或未使用此操作。 |
| 管理员包括 | 不可用；操作在管理员上下文中不可用。 |

**错误和后续步骤**

| HTTP | 响应标题 | 条件/详细信息 | 故障排除 |
| --- | --- | --- | --- |
| 401 | 未经授权的访问 | 检查学习者授权和允许的访问权限。 | [按顺序排列的步骤](#error-auth) |
| 400 | 字段类型不正确 | 不支持的操作值。 | [按顺序排列的步骤](#error-query-values) |
| 400 | 请求错误。 检查URL、参数和标头/对象不存在 | 不可用的活动回复或父上下文。 | [按顺序排列的步骤](#error-reply-access) |
| 400 | 不支持的媒体类型 | 更正Accept（接受）和Content-Type（对于JSON写入）。 | [按顺序排列的步骤](#error-media) |

**确认结果**

`GET /replies/121101`具有相同的学习者上下文，并协调返回的投票信息和计数器。 返回的计数器不是请求事务ID。

**使用说明**

- 没有尸体。 请勿将upVote、downVote或myVoteStatus属性作为投票提交。
- 明确发送操作，而不是依赖引用的必需/默认组合。

<a id="endpoint-46"></a>

### 端点46

**DELETE/replies/{id}/vote**

从回复中删除来电者预期的UP或DOWN投票操作。

**访问和评分**

| 项目 | 要求 |
| --- | --- |
| 学习者上下文 | 可用于`learner:read`，`learner:write` |
| 管理上下文 | 不可用。 管理员OAuth授权不授权此操作。 |
| 发布率 | 每分钟15个请求 |

**在呼叫之前**

使用回复ID和学习者打算删除的方向。 在对帐先前的不确定请求时检查当前状态。

**参数**

| 姓名 | 位置 | 必填项 | 类型/默认 | 使用和ID源 |
| --- | --- | --- | --- | --- |
| ID | 路径 | 是 | 字符串 | 来自`GET /comments/{id}/replies`的回复ID或回复创建响应`data.id`。 |
| 动作 | 查询 | 否；明确发送 | 字符串；缺省为UP | 允许的值： UP、DOWN。 使用预期的移除方向。 |

**请求**

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/replies/121101/vote?action=UP
```

**请求正文**

**无正文。** 使用显示的路径和查询参数。

**响应**

200正常，没有响应正文。

```http
HTTP/1.1 200 OK
```

**分页、排序和包含**

| 特色 | 支持 |
| --- | --- |
| 分页 | 不适用。 |
| 排序 | 不适用。 |
| 学习者包括 | 未发布或未使用此操作。 |
| 管理员包括 | 不可用；操作在管理员上下文中不可用。 |

**错误和后续步骤**

| HTTP | 响应标题 | 条件/详细信息 | 故障排除 |
| --- | --- | --- | --- |
| 401 | 未经授权的访问 | 检查学习者授权和允许的访问权限。 | [按顺序排列的步骤](#error-auth) |
| 400 | 删除失败。 检查输入。 | 当删除检查未找到记录表决时，尚未对回复进行投票。 | [按顺序排列的步骤](#error-no-vote) |
| 400 | 字段类型不正确 | 不支持的操作值。 | [按顺序排列的步骤](#error-query-values) |
| 400 | 请求错误。 检查URL、参数和标头/对象不存在 | 不可用的活动回复或父上下文。 | [按顺序排列的步骤](#error-reply-access) |
| 400 | 不支持的媒体类型 | 更正Accept（接受）和Content-Type（对于JSON写入）。 | [按顺序排列的步骤](#error-media) |

**确认结果**

`GET /replies/121101`具有相同的学习者上下文，并且协调返回的投票信息。 回复将保留；这不是其删除操作。

**使用说明**

- 省略的操作适用于UP。 使用实际要删除的方向。
- 尽管引用是广告模式，但不要期望收到评论或回复JSON资源。

<a id="errors"></a>

## 排除错误

读取HTTP状态、标题和`source.info`（如果存在）。 处理的请求失败可以使用平面错误对象，而不是API引用中显示的紧凑元错误形状。 仅在返回时使用代码或errorId；并非每个错误都提供它们。 成功的响应也可以包含`meta.errors`，或者忽略无法解析的相关数据。 按照操作的错误表中链接的带编号的过程进行操作。

<a id="error-auth"></a>

### 401：未经授权的访问

**返回的信息：**&#x200B;学习者上下文或允许的访问权限不足，或者帐户或调用方未启用“社交学习”。 所有这些都会返回标题`Unauthorized Access`，但不包含`source.info`，因此请使用以下步骤区分它们。

1. 集成管理员：检查应用程序的学习者OAuth授权以及用于授权的区域/帐户。 获取学习者上下文令牌而不是管理上下文令牌。
2. 开发人员：确认存在授权标头且使用了预期的学习者令牌。 请勿记录令牌。
3. 管理员或讨论区参与者：对于对象访问失败，请在UI中检查“社交学习启用”、讨论区受众、私人讨论区会员资格以及实际内容所有者。
4. 如果故障是令牌格式或令牌过期问题，请在集成中更正授权。 作者或讨论区版主无法修复令牌或覆盖内容所有权。

<a id="error-page"></a>

### 400：已超出页面限制

**返回的信息：** `source.info`可以包含10。

1. 开发人员：将页面[限制]设置为不大于10的正值，然后再次启动预期的页面序列。
2. 在跟随序列时，保留相同的过滤器、排序和包含。 不要将偏移列表切换到光标分页。
3. 任何管理员或作者UI设置均不更改格式错误的页面值；此更正由集成负责。

<a id="error-format"></a>

### 400：请求错误。 检查URL、参数和标题

**返回的信息：**&#x200B;请求可能具有无效的页值、查询值、ID格式或组合。

1. 开发人员：检查操作表中的确切方法、/primeapi/v2路径、参数拼写和允许的值。 使用相应的发现终结点返回的字符串ID。
2. 删除不支持的查询参数并更正负页值。 保持所需的路径父级和滤镜不变。
3. 对于目标记录问题，请管理员或讨论区参与者在“社交学习”中检查讨论区/内容。 对于格式问题，管理员或作者UI未修复；集成必须更正请求。

<a id="error-self"></a>

### 400：用户不匹配

**返回的信息：**&#x200B;路径变量中的用户与当前用户不匹配

1. 开发人员：使用相同的学习者令牌调用`GET /user`并复制`data.id`。
2. 在`GET /socialProfiles/{id}/followed`中使用该ID。 请勿使用他人的ID或从其他帐户/令牌获取的ID。
3. 集成管理员：如果应用程序作为错误的学习者，请更正授权上下文。 管理员或作者UI角色不会覆盖仅供自己使用的规则。

<a id="error-object"></a>

### 400：对象不存在

**返回的信息：**&#x200B;代码可以是OBJECT_DOESNT_EXIST；`source.info`标识不可用的对象或值。

1. 开发人员：在同一帐户和区域中从该资源类型的发现终结点再次检索ID。
2. 管理员或讨论区参与者：检查目标讨论区、内容、技能或用户是否在适用的UI中存在并可访问。 对于技能，管理员会检查处于活动状态的技能定义。
3. 对于社交个人资料，使用社交统计数据区分帐户用户和用户。 检查学习者的社交学习个人资料，而不是假设每`GET /users`条记录保证会收到社交个人资料响应。
4. 不要通过创建或删除用户来修复错误的ID，也不要将每个400或401视为对象已被删除的证据。

<a id="error-body"></a>

### 400：数据对象缺失/字段缺失/字段类型不正确

**返回的信息：**&#x200B;响应标题标识缺失的数据包装器、字段或错误的类型。 某些格式不正确的体产生一般错误。 检查您的输入。

1. 开发人员：首先学习该操作的单独JSON示例。 资源写入使用数据对象；成员身份写入使用用户标识符的数据数组。
2. 对ID和指定类型使用JSON字符串。 保留所需属性，并使PATCH正文ID与其路径匹配。 仅对布尔型字段使用JSON布尔值；isPinned是字符串。
3. 不要将包含计数器和日期的响应对象粘贴为写入主体。 更正JSON语法和内容类型。
4. 管理员或作者UI操作均不修复格式错误的JSON或类型不匹配；此集成负责更正。

<a id="error-query-values"></a>

### 400：字段类型不正确

**返回的信息：** `source.info`可以命名查询参数及其允许的值。

1. 开发人员：使用参数表中允许使用的确切值之一，包括大小写。
2. 对于投票，请显式发送action=UP或action=DOWN。 对于社交统计数据，请将allTime、7、14或30用于filter.window。
3. 管理员或作者UI设置均不会更改查询格式错误；请在集成中更正该错误。

<a id="error-ids"></a>

### 400：请求错误。 检查URL、参数和标题

**返回的信息：**&#x200B;一次可以传递的最大ID数为10

1. 开发人员：将ID查询拆分为最多10个逗号分隔ID的列表。 使用正确父级下的受支持资源列表。
2. 将ID保留为返回的字符串，并保留帐户、区域、筛选器和权限。 不要假定较大的非包含页会增加ID上限。
3. 任何管理员或作者UI操作都不会更改过大的查询。 集成必须减少批量。

<a id="error-board-body"></a>

### 400：董事会请求字段

**返回的信息：**&#x200B;标题包含错误的请求。 检查URL、参数和标头、字段值不正确以及缺少字段。 `source.info`的示例：可见性类型无法识别；名称不能留空；讨论区ID不匹配。

1. 开发人员：包括非空的名称和可识别的可见性（公共、私有或受限）。 在PATCH上，包括与该路径匹配的`data.id`。
2. 对于创建，忽略`data.id`并使用来自`GET /skills`的活动数字技能ID提供一个非空技能链接列表。
3. 管理员：在“社交学习”设置中检查所选技能和讨论区创建权限。 有效的正文不授予讨论区管理权限。
4. 请勿将state=DELETED或state=RETIRED提交为讨论区编辑。 使用记录的DELETE操作进行删除；作者无法覆盖所有权或访问失败。

<a id="error-board-create"></a>

### 400：创建讨论区和建立技能关联

**返回的信息：**&#x200B;示例包括需要与讨论区关联的技能、无效的技能ID以及不存在不可用的技能对象响应。

1. 开发人员：将filter.createdBy设置为`GET /user`中的调用方ID并且sort=-dateCreated的情况下读取`GET /boards`。 在重试之前，检查是否有与预期创建相匹配的讨论区。
2. 管理员或讨论区参与者：检查“社交学习”中最近的讨论区，并确认是否在没有预期技能关联的情况下创建讨论区。
3. 开发人员和管理员：从`GET /skills`检索现用技能定义ID并更正技能链接。 请勿使用复合技能级别ID。
4. 如果预期讨论区存在，请在允许的PATCH中使用其返回的ID，并带有名称、可见性和预期的有效技能列表。 不要盲目发送其他POST。

<a id="error-board-missing"></a>

### 400/401：主板不可用

**返回的信息：**&#x200B;未找到活动讨论区操作可以返回讨论区：<id>；详细信息/访问检查可能会返回未授权访问。

1. 开发人员：在同一帐户和学习者上下文中从`GET /boards`重新检索讨论区ID。 请勿使用快捷键ID或帖子ID。
2. 管理员或讨论区参与者：检查讨论区在社交学习中的当前状态和受众。 对于私人讨论区，请检查来电者的实际会员资格。
3. 使用适合该状态和权限的操作。 仅缺少列表条目或授权错误不能作为删除证明。
4. 作者角色或管理员上下文令牌不会绕过这些学习者上下文操作。

<a id="error-members"></a>

### 400：讨论区用户标识符正文

**返回的信息：**&#x200B;示例包括缺少Data对象、需要数据列表以及缺少Type或ID。 检查您的输入。

1. 开发人员：提供一个数据数组，其每个条目都包含type=user和字符串id。 不要粘贴讨论区资源或userGroup标识符。
2. 从预期帐户的`GET /users`或`GET /users/{id}`中获取用户ID，并更正缺失或错误的标识符类型。
3. 管理员或讨论区参与者：检查社交学习中选定的讨论区和人员。 对于用户附加项，请选择预期的PRIVATE讨论区，而不是公共或受限讨论区。
4. 集成拥有JSON格式设置。 管理员/作者UI更改无法修复格式错误的数据数组。

<a id="error-member-visibility"></a>

### 400：无法将用户添加到此讨论区类型

**返回的信息：**&#x200B;无法添加用户，因为讨论区可见性是公开的；或者无法添加用户，因为讨论区可见性受到限制

1. 开发人员：阅读`GET /boards/{id}`并检查`data.attributes.visibility`。 `POST /boards/{id}/users`适用于私人讨论区用户会员资格。
2. 管理员或讨论区参与者：确认私人讨论区是预期的受众范围。 不要仅为了避免错误而不批准而更改可见性。
3. 将`POST /boards/{id}/moderators`用于允许的审阅人添加，或用于私人讨论区用户组的管理UI工作流；不要为此API创建组成员身份正文。

<a id="error-delete"></a>

### 400：删除失败。 检查输入。

**返回的信息：**&#x200B;已删除的目标或无效的删除状态可能会产生未找到的特定于对象的详细信息。

1. 开发人员：请先阅读对象或其支持的父列表，然后再尝试进行另一次删除/删除。 使用为该确切资源类型返回的ID。
2. 管理员或内容参与者：在社交学习中检查目标并确认其当前状态和所有权。
3. 如果预期操作已完成，请协调应用程序状态，而不是重复删除。 如果授权失败，请使用授权的内容所有者或讨论区工作流程；作者无法覆盖该授权内容。

<a id="error-include"></a>

### 400：包含路径无效

**返回的信息：**&#x200B;本机读取标题：请求错误。 检查url、参数和标头； `source.info`：模型路径无效：： `<path>`。 讨论区用户搜索标题：模型路径不存在或模型路径太长。 讨论区`moderators`和`users`列表是异常：这两个操作上的无效`include`返回200，其中具有空的`data`数组，而不是此错误。

1. 开发人员：返回到操作的clean请求，然后添加列出的关系，如createdBy、skills、parent或model。 不要将数据、关系、包含的、属性或ID放入包含路径中。
2. 对于讨论区用户搜索，每个请求使用一个点分隔路径，路径段不得超过7段。 不要将其扩展与逗号结合起来。
3. 将页面[限制]保持在10或更低值，并在读取页面时保留相同的筛选器、排序和帐户上下文。
4. 管理员或内容参与者：如果有效关系解决时没有完整对象，请在UI中检查访问权限和底层对象。 权限不会使无效路径有效，并且没有针对拼写错误的include的管理员或作者UI修复。

<a id="error-post-access"></a>

### 400/401：帖子或主板不可用

**返回的信息：**&#x200B;示例包括：未找到指定资源的Post、未找到指定资源的讨论区以及未授权访问。

1. 开发人员：在同一学习者/帐户上下文中从`GET /boards/{id}/posts`或`GET /posts`获取帖子ID。 保留讨论区ID自`relationships.parent.data`，而不是拆分帖子ID。
2. 管理员或内容参与者：在“社交学习”中查看帖子或父讨论区。 检查其当前状态以及呼叫者的董事会受众或私人会员资格。
3. 使用现用的帖子进行投票、报告、评论创建和内容PATCH工作流程。 单个帖子详细信息读取可返回可访问的活动、草稿或已停用内容，但不是已删除帖子列表操作。
4. 如果存在访问或内容所有权方面的问题，请使用授权参与者工作流。 作者或管理员上下文令牌无法覆盖学习者上下文内容所有权。

<a id="error-content-id"></a>

### 400：内容写入ID

**返回的信息：**&#x200B;创建标题：错误请求。 创建资源时不应填充带有id的检查url、参数和标头。 PATCH标题：字段缺失或字段值不正确，在请求负载中找不到ID或在请求负载中不匹配ID。

1. 开发人员：创建帖子、评论或回复时省略`data.id`。 在URI中使用父ID。
2. 对于PATCH，将目标返回的`data.id`同时复制到路径和正文中，根据需要保留type=post、comment或reply。
3. 请勿替换其他帐户的父ID、其他资源类型或ID。 正文父项不会替换路径父项。
4. 没有管理员或作者UI操作可修复路径/正文ID不匹配问题；请更正集成请求。

<a id="error-post-state"></a>

### 400：过帐状态或过帐类型

**返回的信息：**&#x200B;标题：请求错误。 检查url、参数和标头。 `source.info`的示例：允许的状态包括：：ACTIVE或allowed-postTypes详细信息。

1. 开发人员：在为帖子写入提供状态时使用ACTIVE。 使用postingType DEFAULT、QUESTION或POLL。
2. 不要将PATCHstate=DELETED用作删除请求；请使用`DELETE /posts/{id}`。
3. 对于投票，请在选项中包含所需的otherData JSON字符串。 对于普通文本或问题，可显式使用预期的postingType。
4. 管理员或内容参与者：检查讨论区和监管设置以了解发布问题。 集成仍必须更正无效状态/类型值；作者角色无法覆盖正文验证错误。

<a id="error-poll-body"></a>

### 400：投票选项正文

**返回的信息：**&#x200B;当帖子类型为POLL时，需要otherData

1. 开发人员：将otherData作为包含轮询选项数组的JSON字符串提供，而不是作为属性中未引用的JSON数组提供。
2. 使用轮询创建示例，并在选项表示中保留数字选项标识符。 创建帖子后，请阅读回文，并使用实际返回的选项进行投票。
3. 内容所有者会在社交学习UI中检查预期问题和选项。 管理员和作者UI更改都不会修复键入错误的JSON负载。

<a id="error-poll-option"></a>

### 400：对象不存在

**返回的信息：**&#x200B;选择的选项未找到

1. 开发人员： `GET /posts/{id}`，并检查postingType=POLL和在`attributes.otherData`中编码的选项。
2. 在optionId查询中使用为该完全相同的轮询返回的选项的ID。 不要使用帖子ID、投票ID或其他投票中的选项。
3. 内容所有者或讨论区参与者：检查目标投票是否存在，以及是否可在“社交学习”中访问。 当目标不是可用轮询时，也会出现相同的错误，因此请重新检查帖子，而不是假定该选项是错的。
4. 不要尝试通过PATCHmyPoll正文投票。 使用无主体投票操作。

<a id="error-no-vote"></a>

### 400：删除失败。 检查输入。

**返回的信息：**&#x200B;示例：帖子尚未投票，评论尚未投票，回复尚未投票。

1. 开发人员：使用相同的学习者令牌读取预期目标，并协调该学习者录制的投票操作。
2. 针对要移除的投票，请明确发送action=UP或action=DOWN 。 不要盲目地将返回的投票状态标记复制到操作查询中。
3. 学习者或内容参与者：在社交学习UI中检查所选目标和投票方向。 其他用户的投票无法证明此学习者可以删除投票。
4. 如果不需要删除，请更新应用程序状态，而不是重试DELETE。 管理员/作者UI权限不会替换调用方自己的投票操作。

<a id="error-profanity"></a>

### 403： BAD_WORD_FOUND

**返回的信息：**&#x200B;请求中提供的单词不可接受

1. 内容所有者：检查提交的文本或富文本，并替换不可接受的措辞。 保留预期的讨论上下文。
2. 开发人员：发送正确目标ID和类型的正确内容正文。 请勿重试未更改的正文，或尝试避免使用其他角色进行检查。
3. 管理员或内容参与者：检查UI工作流程中适用的“社交学习”内容策略。 作者无法通过学习者PATCH覆盖此拒绝内容或编辑其他人的内容。

<a id="error-comment-access"></a>

### 400/401：注释或父上下文不可用

**返回的信息：**&#x200B;示例包括：用户无法访问给定的CommentId、用户无法访问给定的PostId、无效的commentId以及未找到父对象的详细信息。

1. 开发人员：从`GET /posts/{id}/comments`检索注释ID并从其父链接保留帖子ID。 请勿使用回复ID作为评论ID。
2. 管理员或内容参与者：查看社交学习中的帖子、评论和主页。 检查其当前状态和目标学习者的讨论区访问权限。
3. 在活动的帖子/讨论区上下文中使用活动评论执行评论操作和创建回复。 对于内容PATCH，使用注释所有者的学习者令牌；对于答案标记更改，使用问号所有者的学习者令牌。
4. 缺少对象/无法访问对象错误通过切换到管理上下文令牌未修复。 作者无法覆盖其他学习者的内容所有权。

<a id="error-answer"></a>

### 400 / 401：问题答案标记

**返回的信息：**&#x200B;标题：请求错误。 检查URL、参数和标头，Post的类型不是QUESTION (400)；未授权访问(401)表示所有权不足。

1. 开发人员：GET父帖，并确认`attributes.postingType`=QUESTION。 从该帖子的评论列表中获取评论ID。
2. 帖子所有者：使用实际问题帖子所有者的学习者令牌，由`relationships.createdBy.data`在帖子阅读中标识。 请勿用讨论区版主或管理员替换所有者。
3. 发送具有匹配的`data.id`、type=comment和布尔型isCorrectAnswer的注释PATCH。 如果调用者不是注释所有者，则仅发送预期的应答标记更改，而不是内容编辑。
4. 确认评论返回的isCorrectAnswer和帖子返回的isAnswered。 作者UI角色无法覆盖这些所有权/类型检查。

<a id="error-resource-data"></a>

### 400：缺少字段

**返回的信息：**&#x200B;数据字段在资源中为空

1. 开发人员：当注释/回复创建包含`attributes.resource`时，请提供非空的resource.data字符串和所需的已键入资源字段。 不要将空对象作为附件发送。
2. 对测试帐户和支持的上传/内容工作流使用有效的资源值。 将虚拟URL保留在实时写入之外。
3. 内容所有者或讨论区参与者：检查目标附件/内容在社交学习UI中是否可用。
4. 集成必须更正缺少的数据值。 管理员或作者UI更改不会修复JSON正文。

<a id="error-json-format"></a>

### 400：为属性/正文提供的格式无效，请检查您的输入负载

**返回的信息：**&#x200B;格式错误的JSON、无法读取的正文或错误的字段格式。

1. 开发人员：从操作单独的JSON示例开始，检查引号、逗号、大括号以及字段类型。
2. 发送记录的JSON媒体类型。 将ID保留为字符串，仅在指定的地方将布尔值保留为布尔值，将isPinned保留为字符串。
3. 确认PATCH`data.id`与该路径匹配且资源类型正确。
4. 没有管理员或作者UI操作可以修复格式错误的JSON；集成拥有此更正。

<a id="error-reply-access"></a>

### 400 / 401：回复或父上下文不可用

**返回的信息：**&#x200B;示例包括：用户无法访问给定的CommentId、无效的commentId以及在回复上下文中未找到父对象的详细信息。

1. 开发人员：从`GET /comments/{id}/replies`获取回复ID。 从回复的父链接或所选帖子的注释列表中获取父注释ID。 请勿使用评论ID作为回复ID。
2. 管理员或内容参与者：检查社交学习中的回复、家长评论、帖子以及讨论区。 确认目标学习者的访问权限和当前父上下文。
3. 对于回复内容PATCH，请使用回复所有者的学习者令牌。 要创建内容，请在可用的帖子/讨论区上下文中使用有效的父注释。
4. 一条错误消息可能会提及回复路径的CommentId；请重新检查确切的资源类型和父ID。 作者和管理上下文令牌不会覆盖回复所有者检查。

<a id="error-media"></a>

### 400：不支持的媒体类型

**返回的信息：**&#x200B;支持的请求/响应媒体类型与请求标头不匹配。

1. 开发人员：发送接受：application/vnd.api+json；charset=UTF-8用于这些操作。
2. 对于JSON正文写入，同时发送内容类型：application/vnd.api+json；charset=UTF-8和有效的JSON。 不要将未记录的正文添加到无正文操作。
3. 确认方法和区域/primeapi/v2端点。 Inspect会做出实际响应，而不是假定每个介质类型的问题都处于406状态。
4. 管理员或作者UI设置均不修复请求标头错误；此更正操作由集成负责。

<a id="workflows"></a>

## 工作流程和常见问题解答

### 构建登录社交帖子

1. 获取所需的学习者上下文令牌并调用`GET /user`以确认调用方ID。
2. 当应用程序需要这些视图时，请阅读学习者的社交个人资料或以下列表。 这些读数不是每次讨论区操作的强制性先决条件。
3. 使用显式状态和排序发现具有`GET /boards`的活动讨论区。 在显示写入操作之前，检查所选讨论区的可见性和postingAllowed。
4. 使用显式sort=-dateCreated和filter.state=ACTIVE读取`GET /boards/{id}/posts`。 使用返回的帖子ID。
5. 读取`GET /posts/{id}/comments`，然后使用返回的注释ID读取`GET /comments/{id}/replies`。 使用父链接保留整个串接。
6. 使用所选级别的最小POST正文创建内容。 使用返回的ID读取生成的对象。
7. 使用自己的授权和所有者，将内容编辑、问题解答标记、投票、投票选择、收藏夹和报告作为不同的操作来保留。

### 创建和恢复讨论区

1. 管理员：确认社交学习、讨论区创建权限、受众设置和活动技能。
2. 开发人员：从`GET /user`获取调用方ID，从`GET /skills`获取技能定义ID。 在`POST /boards`中使用名称、可见性和非空的有效技能链接；省略`data.id`。
3. 成功后，请保留返回的讨论区ID，并将其读回以检查属性和技能。
4. 出现错误或超时后，请先检查调用方创建的最近的讨论区，然后再重复POST。 讨论区可以在没有预期技能关联的情况下存在。
5. 如果预期讨论区存在，请使用经过许可的PATCH，其中要包含匹配的ID、名称、可见性和经过更正的技能列表。 重新阅读并确认关联集。
6. 在没有获得批准的讨论区所有者/管理工作流程的情况下，请勿更改受众或删除部分创建的讨论区。

### 维护私人受众

1. 选择一个私人讨论区，并确认允许学习者管理预期会员资格。
2. 从`GET /users`或`GET /users/{id}`获取单个用户ID；不要传递userGroup标识符。
3. 将数据数组发送到`POST /boards/{id}/users`，预计无正文204。
4. 通过`learner:read`，通过`GET /boards/{id}/users`确认用户成员资格。 单独检查主持人名册。
5. 使用管理UI工作流程进行私人讨论区用户 — 组共享。 空成员资格数据数组不是存在性或权限测试。

### 标记并取消标记问题答案

1. 阅读QUESTION帖子，并保留来自createdBy链接的所有者之后的用户ID。
2. 阅读该帖子的评论，并选择返回的评论ID。
3. 对于带有isCorrectAnswer=true或false的注释PATCH，使用问号所有者的`learner:read`和`learner:write`上下文。
4. 如果帖子所有者不是注释所有者，请保留对应答标记更改的请求；其他内容字段在该上下文中不是编辑内容。
5. 读回评论isCorrectAnswer和帖子isAnswered。 请勿以讨论区版主或管理员状态替换帖子所有权。

### 提交投票选择

1. 使用字符串值otherData选项数组创建POLL帖子，或读取现有可访问的轮询。
2. `GET /posts/{id}`并使用针对该投票实际返回的选项。
3. 提交`POST /posts/{id}/pollvote?optionId=<actual-option-id>`，但不包含正文和`learner:write`。
4. 使用`learner:read`，读回返回的myPoll.optionId。 UP/DOWN投票与投票选择是分开的；PATCHmyPoll不是选择操作。

### 对空白视图或部分视图进行故障诊断

1. 集成管理员：确认学习者授权、授权、帐户区域和实际调用方ID。
2. 开发人员：检查确切的资源类型和ID发现端点；请勿混合讨论区、帖子、注释和回复ID。
3. 管理员或讨论区参与者：在UI中检查社交学习启用、范围/受众、讨论区状态和私人会员资格。
4. 开发人员：使用显式状态、排序和源类别。 MyBoards/FavoriteBoards是现用讨论区视图；省略/posts board.category将选择MyBoards分支。
5. Inspect链接且单独包含。 缺少关系或部分扩展不能证明对象已被删除。
6. 请使用链接有序错误过程。 在集成中更正请求格式；不要尝试通过作者UI角色修复令牌或JSON错误。

### 常见问题解答

**管理员令牌是否可以调用这些社交学习操作？**
数字 这46项全都是学习者上下文操作。 管理员授权不是学习者授权的超集。 管理UI电源和应用程序的OAuth上下文是不同的控件。

**被关注者和关注者可以互换吗？**
数字 /followed列出经过身份验证的用户所关注的人员，并且仅供自己查看。 /followers列出路径用户的关注者。 即使简要参考说明的读数不同，也使用这些方向。

**如果不包含，我是否可以使用100大小的页面？**
数字 这些操作的正常最大页面数是10，无论是否包含。 请勿从其他API系列传输页面限制。

**每位POST都拍摄身体吗？**
数字 “关注”、“讨论区收藏”、“讨论区报告”、“讨论区视图”、“投票选择”和“向上/向下投票”都是非正式POST操作。 资源创建、内容报告、成员资格和PATCH操作各节分别显示了各自的机构。

**每次成功写入是否都会返回JSON？**
数字 删除和添加成员资格/版主，可返回204而不带正文。 投票结果回到200票。 内容报告及回车201没有正文。 “收藏夹删除”也使用201。 检查特定于操作的状态。

**是否可以在没有讨论区名称和可见性的情况下PATCH讨论区？**
数字 发送非空名称、可识别可见性和与路径匹配的正文ID。 省略技能关系将保留当前技能关联；提供的有效列表将替换技能集。

**为什么帖子PATCH会移除其文本？**
省略的帖子文本可能会变成空字符串。 阅读当前的帖子并发送预期的文本或富文本，然后再更改其他受支持的属性。

**我是否可以通过在PATCH中设置状态来删除评论或回复？**
数字 其内容写入映射不会将状态应用于生命周期编辑。 使用具有正确资源ID和允许上下文的已记录DELETE操作。

**为什么在干净响应中包含提及的用户？**
可以自动添加提及用户。 将包含作为相关资源并按类型和ID进行匹配；不要假定干净请求始终缺少包含的数据。 仅请求userMentions链接不能建立保证的提及/通知写入。

**空讨论区用户或版主列表是否验证该讨论区？**
数字 如果找不到匹配的会员资格行（包括不存在的讨论区），这些名册读取可能会返回空的200行。 单独阅读并检查主板。

**是替换的社交个人资料结果`GET /users?`**
不行。 用户可能没有社交统计数据记录，并且社交排名路径不同于UI的限定范围排行榜。 使用用户API查找用户，并使用社交个人资料查找相应的社交统计数据视图。

**能否将游标存储为永久同步检查点？**
数字 仅将其用作同一请求上下文的延续。 它不是持久的检查点，也不是一次性的馈送。

**为什么错误不包含所需的符号名称？**
已处理的错误可提供易于读取的标题和`source.info`；代码和errorId不会统一返回。 使用HTTP状态和可用字段。 “未找到对象”错误可以是400，访问失败可以是401；不要假定每个缺失对象的情况都是404。

**谁修复了令牌、格式错误的正文或所有权问题？**
集成管理员负责管理应用程序授权和授权，开发人员会修复标头/JSON/ID。 实际内容所有者执行仅限所有者的编辑。 作者角色不会修复令牌或覆盖所有权。

<a id="resources"></a>

## 其他资源

- [开发人员手册](https://experienceleague.adobe.com/zh-hans/docs/learning-manager/using/integration/developer-manual)
- [管理员社交学习设置和审核](https://experienceleague.adobe.com/zh-hans/docs/learning-manager/using/admin/social-learning-configurations-as-an-admin)
- [社交学习学习者体验](https://experienceleague.adobe.com/zh-hans/docs/learning-manager/using/learner/social-learning-web-user)
- [选择帐户区域API参考](#api-reference)
