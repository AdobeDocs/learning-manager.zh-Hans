---
title: Adobe Learning Manager用户组API — 开发人员指南
description: 组织学习者受众并管理支持的用户组成员资格工作流。
product: Adobe Learning Manager
api_version: primeapi/v2
api_tag: user group
guide_version: v3
endpoint_count: 12
http_methods:
  - GET
  - POST
  - PUT
  - DELETE
source-git-commit: ec9f7b8592f2b85937b45ed504c2c1465c9f8977
workflow-type: tm+mt
source-wordcount: '15326'
ht-degree: 3%
---

# Adobe Learning Manager用户组API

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
| `FIELD_TYPE_INCORRECT` | `Field Type incorrect` |
| `BAD_REQUEST` | `Bad request. Check url, params and headers` |
| `ERROR_INTERNAL`, `ERROR_OTHER` | `An internal error occurred` |

使用Adobe Learning Manager User Group API组织学习者受众，并使支持的组成员资格与您的应用程序保持一致。 检索组，使用初始用户集创建自定义组，更新组详细信息，以及通过同步或异步请求添加或删除直接成员。

本指南涵盖API参考中&#x200B;**用户组**&#x200B;下的12项操作。 其中分别介绍了学习者和管理员的访问权限、请求格式、相关信息限制、帐户设置和故障排除。

**开始之前：**&#x200B;使用所需的OAuth权限注册您的应用程序。 使用测试帐户和测试组进行创建、更新、成员资格更改和删除。 所有示例ID和UUID都是虚拟值；请将其替换为帐户中的授权值。 示例说明请求和响应形状，而不是承诺使用示例值成功请求。

## 目录

1. [范围和资源图](#scope-and-resource-map)
2. [快速参考和角色列表](#quick-reference-and-role-matrix)
3. [管理员和集成设置](#administrator-and-integration-setup)
4. [身份验证、区域和写入安全](#authentication-regions-and-write-safety)
5. [请求、分页、排序和包含](#requests-pagination-sorting-and-includes)
6. [资源字段引用](#resource-field-reference)
7. [终结点1：GET/userGroups](#endpoint-1)
8. [终结点2：POST/userGroups](#endpoint-2)
9. [终结点3：GET/userGroups/search](#endpoint-3)
10. [终结点4：GET/userGroups/{id}](#endpoint-4)
11. [终结点5：PUT/userGroups/{id}](#endpoint-5)
12. [终结点6：DELETE/userGroups/{id}](#endpoint-6)
13. [终结点7：POST/userGroups/{id}/users](#endpoint-7)
14. [终结点8：DELETE/userGroups/{id}/users](#endpoint-8)
15. [终结点9：POST/async/userGroups/{id}/users](#endpoint-9)
16. [终结点10：DELETE/async/userGroups/{id}/users](#endpoint-10)
17. [终结点11： /userGroups/{userGroupId}/userGroupsGET](#endpoint-11)
18. [终结点12： /users/{userId}/userGroupsGET](#endpoint-12)
19. [跟踪异步完成](#track-asynchronous-completion)
20. [排除错误](#troubleshoot-errors)
21. [重要使用说明](#important-usage-notes)
22. [构建常见工作流程](#build-common-workflows)
23. [准备启动](#prepare-for-launch)
24. [常见问题解答](#faq)
25. [其他资源](#additional-resources)

## 范围和资源图

用户组将用户组织到受众中。 组可被其他ALM工作流程使用，如目录共享、推荐、报告或学习分配。 创建或加入组本身并不表明学习者可以访问目录或注册特定培训。

| 资源或概念 | 含义 | 重要区别 |
| --- | --- | --- |
| `userGroup` | 由其帐户特定组ID标识的组 | 组不是用户配置文件或注册 |
| 自动生成的组 | 由系统角色或用户属性维护的组 | 这些API不能提供重写其规则或使其可编辑的方法 |
| 自定义组 | 管理员创建的组 | 支持的元数据更新和组删除需要一个可编辑的自定义组 |
| 直接成员 | 明确包含在组的直接用户列表中的用户 | 直接成员资格不同于通过包含的组继承的成员资格 |
| 包含的组 | 用作其他组的成员资格条件的一部分的组 | 子组终结点返回直接子级，而不是完整的递归层次结构 |
| 排除的用户或组 | 在组标准中配置的例外 | 通过这些API删除直接用户不会创建排除 |
| `userGroupSearchResult` | 轻型组搜索结果 | 读取组详细信息以检索完整的组属性 |
| 异步请求 | 已提交的成员资格更改批 | 立即`event_id`确认提交；单独报告完成 |

管理员UI支持包含集、排除集和组组合规则，但不支持本指南中的编写正文。 请勿在用户标识符字段中发送未记录的条件、组ID或电子邮件地址。

**此标记之外的相关API：** `GET /userGroups/{userGroupId}/users`属于&#x200B;**用户** API系列。 这是管理员会员资格文本，对于确认有效的会员资格非常有用。 在这12项操作指南中，这不是一项附加操作。 必须在用户API参考中检查其权限和分页。

## 快速参考和角色列表

以下路径相对于帐户的区域主机，后跟`/primeapi/v2`。 参数和JSON密钥名称区分大小写。 “不支持”表示未为该角色发布操作；替换学习者自己的ID不会使管理员操作可用。

| # | 操作 | 学习者上下文 | 管理上下文 | 成功 |
| --- | --- | --- | --- | --- |
| 1 | `GET /userGroups` | 不支持 | `admin:read` | 200，组列表 |
| 2 | `POST /userGroups` | 不支持 | `admin:write` | 201，已创建的组 |
| 3 | `GET /userGroups/search` | 不支持 | `admin:read` | 200，搜索结果列表 |
| 4 | `GET /userGroups/{id}` | 不支持 | `admin:read` | 200，组 |
| 5 | `PUT /userGroups/{id}` | 不支持 | `admin:write` | 200，更新的组 |
| 6 | `DELETE /userGroups/{id}` | 不支持 | `admin:write` | 204，无答复机构 |
| 7 | `POST /userGroups/{id}/users` | 不支持 | `admin:write` | 204，无答复机构 |
| 8 | `DELETE /userGroups/{id}/users` | 不支持 | `admin:write` | 204，无答复机构 |
| 9 | `POST /async/userGroups/{id}/users` | 不支持 | `admin:write` | 200，提交标识符 |
| 10 | `DELETE /async/userGroups/{id}/users` | 不支持 | `admin:write` | 200，提交标识符 |
| 11 | `GET /userGroups/{userGroupId}/userGroups` | 不支持 | `admin:read` | 200个直系儿童群体 |
| 12 | `GET /users/{userId}/userGroups` | `learner:read`，仅自己 | `admin:read`，帐户范围目标 | 200，组列表 |

### 费率和权限

| 操作和角色 | 已发布的特定于操作的比率 |
| --- | --- |
| 异步添加，管理员 | 每小时500个请求 |
| 异步删除，管理员 | 每小时500个请求 |
| 用户的“组”，“学习者” | 每分钟15个请求 |
| 本指南中的所有其它操作/角色组合 | 未发布；这并不意味着无限制使用 |

OAuth范围是应用程序授权，而不是帐户角色。 集成管理员会注册应用程序并选择其范围；令牌的有效用户、帐户、角色和特定于操作的检查仍适用。 管理员访问权限不是学习者行为的通用超集。 特别是，仅针对所读取的学习者成员资格发布`filter.announcedGroupsOnly`。

## 管理员和集成设置

### 准备组和用户

1. 作为&#x200B;**管理员**，选择&#x200B;**用户>用户组**。 确定预期的组，以及它是自动生成还是自定义组。
2. 对于UI中的新组，请选择“**添加**”，输入姓名和说明，然后配置“**包含学习者**”和任何“**排除学习者**”条件。 当需要这些公共编写机构不代表的基于组的包含、排除或AND/OR规则时，请使用UI。
3. 确认&#x200B;**用户**&#x200B;中的目标用户以及适当的内部或外部填充。 API请求使用以字符串形式表示的数值用户ID，而不是电子邮件地址或客户定义的UUID。
4. 要创建API，请在同一帐户中选择1至100个不同的ACTIVE用户。 现有组可以拥有更多成员；此创建请求的初始用户限制为100，而不是最大组大小。
5. 在修改现有组之前，请确认其当前状态、可编辑性、直接包含和继承的成员资格。 有效成员列表中显示的用户无需直接包含在内。
6. 如果目录、HR集成、CSV导入或其他管理员流程控制用户属性，请与该所有者协调更改。 对属性进行更改可能会影响自动生成的组和依赖它们的组。

阅读[Adobe Learning Manager](https://experienceleague.adobe.com/zh-hans/docs/learning-manager/using/admin/user-management/user-group)中的用户组，了解用户界面支持的包含和排除工作流程。

### 注册应用程序

1. 以&#x200B;**集成管理员**&#x200B;的身份打开&#x200B;**应用程序>注册**。
2. 注册应用程序，使其具有计划操作所需的重定向域和权限。 为受信任的管理工作流选择仅管理员读/写访问权限。
3. 保存应用程序，并为目标帐户和有效角色完成OAuth授权流程。
4. 将管理令牌保留在受信任的后端上。 请勿公开转发服务，此服务允许不受信任的调用方在管理员令牌下提交任意组或用户ID。

作者无权通过拥有使用该组的培训来修改组。 仅让作者检查培训出版物、目录内容或下游学习工作流程的其他内容先决条件。

### 配置依赖项

| 所有者和用户界面检查 | 为什么它很重要 | 这些API不能替换的内容 |
| --- | --- | --- |
| 管理员：用户>用户组 | 组状态、自定义与自动生成的状态、直接用户、包含和排除规则 | 完整的组规则编辑器 |
| 管理员：用户 | 为初始创建用户更正帐户、用户身份和ACTIVE状态 | 用户注册、激活或身份管理 |
| 管理员：目录>所选目录>内部共享 | 与其共享目录的受众 | 目录创建、启用或内容发布 |
| 管理员：公告>推荐 | 已发布或计划针对该组的建议 | 发布每种类型的公告 |
| 集成管理员：应用程序 | OAuth应用程序范围和帐户授权 | 仅通过更改请求授予帐户角色 |
| 集成管理员：Webhook | 针对异步结果的目标URL、身份验证、触发事件、激活和测试 | 将提交内容视为已完成的成员资格 |
| 作者或内容拥有管理员：培训详细信息 | 后续任务或推荐的内容和实例先决条件 | 用户组权限或直接成员资格管理 |

### 准备异步完成处理

作为&#x200B;**集成管理员**，选择&#x200B;**Webhook >添加Webhook**。 配置目标URL、支持的身份验证方法、相关的触发事件和&#x200B;**激活状态**。 使用&#x200B;**测试Webhook**&#x200B;测试侦听器连接，然后完成真正的测试帐户成员资格请求并验证其回调。

完成事件包括：

- `RESPONSE:ASYNCAPI_USERGROUP_USER_ADDED`
- `RESPONSE:ASYNCAPI_USERGROUP_USER_REMOVED`

成功的Webhook连接测试不能证明特定成员资格批处理已完成。 请参阅[跟踪异步完成](#track-asynchronous-completion)。

## 身份验证、区域和写入安全

### Swagger API参考中的测试

使用帐户分配的区域处理授权和API请求。 下面的链接提供了区域入口点；不要假定选择不同的区域会移动您的帐户，或者每个区域都有相同的行为。

| 帐户区域 | Swagger API参考 | API主机 |
| --- | --- | --- |
| 美国 | [打开美国API引用](https://learningmanager.adobe.com/docs/primeapi/v2/) | `https://learningmanager.adobe.com` |
| 欧盟 | [打开EU API引用](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | `https://learningmanagereu.adobe.com` |
| 亚太地区 | [打开APAC API引用](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | `https://learningmanagerapac.adobe.com` |
| 法国 | [打开France API引用](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | `https://learningmanagerfr.adobe.com` |

1. 打开帐户区域的参考。 在&#x200B;**选择角色**&#x200B;中，为您要使用的操作选择&#x200B;**学习者**&#x200B;或&#x200B;**管理员**。
2. 选择&#x200B;**授权**&#x200B;并授权匹配的帐户。 角色选择器会更改显示的引用；它不会更改现有令牌的权限。
3. 展开&#x200B;**用户组**，打开操作，然后输入所需的值。 对于正文承载请求，在替换虚拟ID和文本后使用其独立的JSON示例。
4. 选择&#x200B;**试用！**。 它会发送真实的请求，并可以更改或删除组，或更改其成员资格。
5. Inspect **请求URL**、生成的&#x200B;**卷曲**&#x200B;值、HTTP状态和响应。 确认区域主机和准确的方法/路径。 切勿在未删除令牌、个人信息和敏感组数据的情况下共享生成的滚动值或响应。

使用测试帐户进行更改。 本指南中的美国请求示例说明了路径和形状；在您的帐户使用其他区域时替换主机，并在使用前查看该区域的引用。

### 标头

```http
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

对于具有JSON正文的请求，另发送：

```http
Content-Type: application/vnd.api+json;charset=UTF-8
```

API参考为本指南中的操作发布此媒体类型。 使用操作的标题和正文形状，而不是假定另一个API系列中的常规JSON示例适用。

### 隐私和安全更改

组名和成员资格可以显示组织结构或个人信息。 将导出和日志限制为批准的用途。 请勿公开管理员令牌、完整成员配置文件、Webhook凭据或诊断请求详细信息。

在写入之前，在应用程序中记录预期的组、用户和操作。 在不明确超时后，请检查提交或成员资格结果，然后重试。 关联ID不是防止重复请求的保证。 当您需要可预测的结果时，避免对同一组进行并发编辑，并读取最终状态。

删除组与删除用户不同。 更改组成员资格与注册或取消注册不同。 在更改生产受众之前，请检查下游目录、推荐、分配和报告依赖关系。

## 请求、分页、排序和包含

### 正文格式

| 操作 | 请求格式 | 关键规则 |
| --- | --- | --- |
| 创建组 | 平面JSON： `name`，可选`description`，需要`data`数组 | 每个标识符都是`{"type":"user","id":"48213"}`；没有`attributes`包装器 |
| 更新组 | 平面JSON： `name`和/或`description` | 不包括`data`，即使为空数组 |
| 添加/删除直接成员 | 具有`data`数组的JSON对象 | 这包括DELETE成员资格请求 |
| 异步添加/删除成员 | 具有必需`data`和可选`metadata`的JSON对象 | 提交返回`event_id`；最终状态是单独的 |
| GET操作和DELETE组 | 无正文 | 使用发布的路径和查询参数 |

此标记中没有仅查询写入操作或PATCH操作。 PUT和两种会员DELETE操作都应执行与POST相同的机构准备和确认步骤。

**API引用注释：**&#x200B;生成的正文模型可以显示资源样式的`id/type/attributes`字段，即使其示例使用平面正文也是如此。 使用本指南中特定于操作的主体。 `userGroup`响应不是创建或更新负载。

### 分页和排序

| 列表 | 分页 | 默认 | 对值排序 |
| --- | --- | --- | --- |
| 帐户组 | 位移 | `page[offset]=0`, `page[limit]=10` | `name`, `-name`, `dateCreated`, `-dateCreated` |
| 组搜索 | 光标 | 无初始光标； `page[limit]=10` | `name`, `-name` |
| 直接子组 | 位移 | `page[offset]=0`, `page[limit]=10` | `name`, `-name`, `dateCreated`, `-dateCreated` |
| 用户的组，两个受支持的角色 | 位移 | `page[offset]=0`, `page[limit]=10` | `name`, `-name` |

默认排序为`name`。 前导减号要求降序。 请勿替换用户API ID排序或不受支持的推荐分数排序。

从干净的呼叫开始，页面大小为10。 返回后按照`links.next`进行操作，保留帐户、用户、角色、排序和筛选器。 偏移列表可返回最后的全页，后跟空页。 检查响应元数据并防止重复链接。 扫描期间的更改可以移动结果；按资源类型和ID进行协调，而不是假定快照稳定。

要进行搜索，请在同一请求序列中传递返回的光标。 **游标不是持久的同步检查点、删除源或一次性的更改流。** 开始一个新序列以便稍后扫描。 不要构造或解码搜索光标。

学习者的`filter.announcedGroupsOnly=true`路径忽略了`page[offset]`和`page[limit]`：它在一个响应中返回每个符合条件的组，并且分页值仅在响应链接中显示。 请勿将过滤后的响应用作可分页的帐户范围导出。

### 限制和允许的值

| 项目 | 限制或行为 | 集成指南 |
| --- | --- | --- |
| 默认页面大小 | 10 | 这些示例将保留此便携起始大小 |
| 没有`include`的页面大小 | 这些列表操作最多100个 | 引用描述仍然可以为10；处理拒绝的较大请求并将数量减少到10 |
| 非空`include`查询值 | 通用页面上限为10；此系列中不支持扩展 | 完全忽略`include` |
| 帐户组列表上的`ids` | 最多10个逗号分隔的ID | 分页被绕过；请勿将ID与过滤器结合使用以实现便携行为 |
| 创建时的初始用户 | 来自同一帐户的1至100个不同的ACTIVE用户 | 组可包含的成员数没有上限 |
| 异步用户批处理 | 默认最多20个标识符 | 将批处理保持在记录的20个用户大小内 |
| 异步元数据 | 默认情况下，最多50个条目和1,000个组合键/值字符 | 使用字符串键和非空字符串值，并为相关数据留出空间 |
| 帐户中的活动自定义组 | 创建检查限制15,000 | 在请求其他自定义组之前，请管理员检查未使用的自定义组 |
| `filter.readOnly` | `true`或`false` | 在帐户和子组列表中发布 |
| `filter.states` | `Active`或`Deleted` | 一个已发布状态筛选器值；区分大小写 |
| `filter.announcedGroupsOnly` | 布尔值，默认`false` | 仅在学习者用户组请求时发布 |

偏移值和限制值必须为非负值；在一般请求中使用正限制。 此处未发布全系列范围的最大位移。 请勿复制用户API的偏移上限，或者将缺少已发布的上限视为无限制的导出容量。 较大的no-include页不会提高显式ID或写体批处理限制。

丢失的数字ID可以从列表结果中忽略。 标识符格式不正确、查询无效、权限失败和不可用的记录不可互换。 空200响应不能证明提供的目录、用户或每个请求的组ID有效。

### 包括按操作和角色提供的支持

此标记中的任何操作都没有发布`include`。 两种响应模型没有可扩展的关系。 该表将不受支持的操作与不受支持的操作区分开，而不包括支持。

| 操作 | 学习者包含支持 | 管理员包括支持 |
| --- | --- | --- |
| `GET /userGroups` | 操作不受支持 | 不支持 |
| `POST /userGroups` | 操作不受支持 | 不支持 |
| `GET /userGroups/search` | 操作不受支持 | 不支持 |
| `GET /userGroups/{id}` | 操作不受支持 | 不支持 |
| `PUT /userGroups/{id}` | 操作不受支持 | 不支持 |
| `DELETE /userGroups/{id}` | 操作不受支持 | 不支持 |
| `POST /userGroups/{id}/users` | 操作不受支持 | 不支持 |
| `DELETE /userGroups/{id}/users` | 操作不受支持 | 不支持 |
| `POST /async/userGroups/{id}/users` | 操作不受支持 | 不支持 |
| `DELETE /async/userGroups/{id}/users` | 操作不受支持 | 不支持 |
| `GET /userGroups/{userGroupId}/userGroups` | 操作不受支持 | 不支持 |
| `GET /users/{userId}/userGroups` | 不支持，仅自己 | 不支持 |

未知的`include`值可能无效，而不是始终被拒绝。 不要依赖它，期望`included`数组，或尝试使用发明的include路径检索组成员。 常规API包含深度限制不会为这些资源创建任何有效路径。

### 读取确切的响应键

| 信息 | 单个组 | 组列表或搜索列表 |
| --- | --- | --- |
| 主要资源 | `data`对象 | `data`数组中的每个条目 |
| 资源标识 | `data.type`和`data.id` | `data[index].type`和`data[index].id` |
| 普通价值 | `data.attributes` | `data[index].attributes` |
| 继续 | 不是分页详细信息请求 | `links.next`（如果存在） |
| 相关资源链接 | 这些模型上没有已发布的关系 | 这些模型上没有已发布的关系 |
| 展开的相关对象 | 不支持的`included`扩展 | 不支持的`included`扩展 |

`userCount`是属性，不是用户列表。 创建正文的`data`数组是输入，而不是响应关系。 异步`metadata`属于已提交的批处理，而不是组资源。

维护资源存储时，按&#x200B;**(type， id)**&#x200B;匹配资源。 搜索结果和完整组可以具有相同的ID，但具有不同的类型： `userGroupSearchResult`与`userGroup`。 不要仅因为ID匹配就用较小的搜索记录覆盖整个组。

### 从干净开始，然后刻意检索更多信息

1. 在不使用`include`的情况下检索支持的列表或详细信息操作。 确认呼叫者并读取主要`type`、`id`和`attributes`。
2. 对于搜索命中，请在管理员组详细信息操作中使用其返回的组ID 。 这是一个单独的授权请求，不是包含扩展。
3. 对于直接子级，请使用子组终结点。 不要假定它返回每个子体或在JSON中创建组关系。
4. 对于有效的成员，请使用单独记录的管理员用户API `GET /userGroups/{userGroupId}/users`。 学习者不能使用include获得此仅管理员访问权限。
5. 如果属性不存在，则不要生成默认值或断定基础对象不存在。 处理可选和不可用的值，并读取相应的授权资源。

此系列中没有嵌套的include路径或多态关系模型。 正确的进度是先得到干净的响应，再得到适当的支持请求，而不是更深入的点分隔包。

清除管理员呼叫：

```http
GET https://learningmanager.adobe.com/primeapi/v2/userGroups/73120
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

说明性简短回复：

```json
{
  "data": {
    "id": "73120",
    "type": "userGroup",
    "attributes": {
      "name": "Safety cohort",
      "readOnly": false,
      "state": "Active",
      "userCount": 2
    }
  }
}
```

从`data.attributes.name`中读取组名。 此响应中没有要展开的`relationships.users`链接。 缺少`relationships`键并不意味着组没有成员或没有已配置的依赖项。

## 资源字段引用

### 用户组

| JSON位置 | 类型 | 含义和注意事项 |
| --- | --- | --- |
| `id` | 字符串 | 返回的组ID；请勿替换为名称、电子邮件或UUID |
| `type` | 字符串 | `userGroup` |
| `attributes.name` | 字符串 | 组名称 |
| `attributes.description` | 字符串 | 组说明；可能不存在；存储创建回退可以使用名称 |
| `attributes.dateCreated` | 字符串 | 返回创建时间戳时采用ISO 8601格式 |
| `attributes.readOnly` | 布尔值 | 组是否为只读；仅`false`不能确定允许每次写入 |
| `attributes.state` | 字符串 | 已发布值`Active`和`Deleted` |
| `attributes.userCount` | 整数 | 提供时组成员计数；不是直接用户列表、完成信号或分页总数 |

两个受支持的角色引用都发布相同的组字段，但呼叫者访问、选择以及值是否可用仍然重要。 不要假定每个写响应都包括状态、创建日期和用户计数。 API引用标签`userCount`已强制执行；客户端仍应处理其缺失，不应使用它来证明异步请求已完成。

只有记录的创建/更新字段和成员资格操作是可写的。 响应字段（如`state`、`readOnly`、`dateCreated`和`userCount`）不是常规更新接口。 删除操作使用自己的操作。

### 用户组搜索结果

| JSON位置 | 类型 | 含义和注意事项 |
| --- | --- | --- |
| `id` | 字符串 | 搜索返回的组ID；将其用于授权详细信息请求 |
| `type` | 字符串 | `userGroupSearchResult`，不是`userGroup` |
| `attributes.name` | 字符串 | 搜索结果名称 |
| `attributes.type` | 字符串 | 已在引用中列出，但从未在搜索结果中填充。 不需要它或从中推断权限 |

搜索不会将整个组的描述、状态、可编辑性、成员计数或关系作为保证记录返回。 在提供写操作之前阅读组详细信息。

### 异步标识符

即时异步响应是具有`event_id`的平面对象。 它没有组`data`信封。 Webhook将`events[index].eventId`用于事件关联，将`events[index].data.status`用于报告的结果。 有关完整的导航示例，请参阅[跟踪异步完成](#track-asynchronous-completion)。

## 端点1

**GET/userGroups**

`GET /userGroups`检索帐户的组。 可使用它选择受众、检查状态和可编辑性，或检索一组已知的组ID。 它不是学习者发现终结点。

| 上下文 | 权限 | 发布率 | 可用性 |
| --- | --- | --- | --- |
| Prime 中的讲师 | 此操作无 | 不适用 | 不支持 |
| 管理员 | `admin:read` | 未发布 | 帐户范围的组读取 |

### 参数

| 参数 | 位置/类型 | 必需/默认 | 含义和允许的值 |
| --- | --- | --- | --- |
| `page[offset]` | 查询/整数 | 可选/ 0 | 起始偏移量；非负值 |
| `page[limit]` | 查询/整数 | 可选/ 10 | 页面大小；最初使用10；请参阅不含限制说明 |
| `ids` | 查询/逗号分隔的ID | 可选 | 最多10个组ID；提供时不支持普通分页 |
| `sort` | 查询/字符串 | 可选/ `name` | `name`, `-name`, `dateCreated`, `-dateCreated` |
| `filter.readOnly` | 查询/字符串 | 可选 | `true`用于只读组；`false`用于可编辑组 |
| `filter.states` | 查询/字符串 | 可选 | `Active`或`Deleted` |
| `catalogId` | 查询/字符串 | 可选 | 将选择范围限制为与目录关联的组 |
| 请求正文 | 无 | 不适用 | 不要为此GET发送JSON |

### 清理请求和响应

```http
GET https://learningmanager.adobe.com/primeapi/v2/userGroups?page[limit]=10
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

200简短的说明性回复：

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/userGroups?page[offset]=0&page[limit]=10"
  },
  "data": [
    {
      "id": "73120",
      "type": "userGroup",
      "attributes": {
        "name": "Safety cohort",
        "description": "Learners included in the safety onboarding cohort",
        "dateCreated": "2026-01-15T09:00:00.000Z",
        "readOnly": false,
        "state": "Active",
        "userCount": 2
      }
    }
  ]
}
```

已过滤活动可编辑组的调用：

```http
GET https://learningmanager.adobe.com/primeapi/v2/userGroups?filter.readOnly=false&filter.states=Active&sort=name&page[limit]=10
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

已知ID呼叫，与筛选和寻呼分开：

```http
GET https://learningmanager.adobe.com/primeapi/v2/userGroups?ids=73120,73121
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### 分页、排序和包含

对普通列表使用偏移分页，并在存在时遵循`links.next`。 默认排序方式是升序名称；同时支持创建日期排序。 具有`ids`的请求绕过普通分页。 不支持`include`扩展。

**参数组合注释：提供`ids`时可绕过**&#x200B;筛选器。 不依赖`ids`与`catalogId`、`filter.readOnly`或`filter.states`的组合来强制实施您的选择。 使用仅ID查找和检查返回的属性，或发出单独的筛选请求。 过滤器不是授权边界。

### 错误、警告和确认

- ID过多、页面大小无效、分页值为负和不支持的排序/筛选值都是请求错误。 请参阅[查询和分页错误](#query-and-pagination-errors)。
- ID结果中可省略没有匹配帐户组的有效数字ID。 将请求的ID与返回的ID进行比较；不要将部分列表视为已找到所有列表的证据。
- 空的目录过滤列表不能证明目录ID有效。 单独确认目录。
- 如果没有`filter.states`，列表中将包含处于“已删除”状态的组。 当您的工作流需要活动组时，请指定`filter.states=Active`。
- 组计数不是直接成员列表。 当您需要有效成员时，请使用相关的用户API。

1. **开发人员：**&#x200B;确认确切的参数、值、页面大小和角色；仅在更正无效请求后重试。
2. **管理员：**&#x200B;检查&#x200B;**用户>用户组**，如果使用`catalogId`，则检查所选目录的&#x200B;**内部共享**&#x200B;配置。
3. **集成管理员：**&#x200B;在请求未获授权时检查应用程序权限。 作者无法授予组读取权限。

## 端点2

**POST/userGroups**

`POST /userGroups`使用初始直接用户列表创建可编辑的自定义组。 它不会创建自动生成组，也不接受UI的完整规则条件。

| 上下文 | 权限 | 发布率 | 可用性 |
| --- | --- | --- | --- |
| Prime 中的讲师 | 此操作无 | 不适用 | 不支持 |
| 管理员 | `admin:write` | 未发布 | 创建帐户自定义组 |

### 参数和正文字段

| 参数或字段 | 位置/类型 | 必需/默认 | 含义 |
| --- | --- | --- | --- |
| 请求正文 | JSON对象 | 必填项 | 平面对象；无`attributes`包装器 |
| `name` | 正文/字符串 | 必填项 | 非空组名 |
| `description` | 正文/字符串 | 可选 | 描述；省略/空的存储描述可以回退到名称 |
| `data` | 正文/数组 | 必填项 | 1-100个不同的用户标识符 |
| `data[index].type` | 正文/字符串 | 必填项 | 刚好`user` |
| `data[index].id` | 正文/字符串 | 必填项 | 同一帐户中ACTIVE用户的数字ID |
| 路径或查询参数 | 未发布 | 不适用 | 请勿添加组ID、状态或规则定义 |

### 要替换的先决条件和值

1. **集成管理员：**&#x200B;确认应用程序具有管理员写入权限，并为目标帐户授权令牌。
2. **管理员：**&#x200B;确认用户在同一帐户中处于“活动”状态。 选择不同ID并确认帐户有空间容纳其他活动的自定义组。
3. 将`48213`和`48214`替换为用户ID。 将示例名称和描述替换为预期的组详细信息。
4. 在发送请求之前查看受众。 此操作会创建新组；名称不是经过验证的重复请求密钥。

方法和路径：

```http
POST https://learningmanager.adobe.com/primeapi/v2/userGroups
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

独立JSON正文：

```json
{
  "name": "Safety cohort",
  "description": "Learners included in the safety onboarding cohort",
  "data": [
    {
      "type": "user",
      "id": "48213"
    },
    {
      "type": "user",
      "id": "48214"
    }
  ]
}
```

### 响应和确认

成功是使用`userGroup`资源创建的&#x200B;**201**。 ALM返回创建的组ID；请勿选择它或重复使用下面的示例组ID。

说明性简短回复：

```json
{
  "data": {
    "id": "73120",
    "type": "userGroup",
    "attributes": {
      "name": "Safety cohort",
      "description": "Learners included in the safety onboarding cohort",
      "readOnly": false
    }
  }
}
```

1. 记录返回的`data.id`并确认`data.type=userGroup`。
2. 使用返回的ID和授权管理员读取令牌读取`GET /userGroups/{id}`。 确认存储的名称、描述、状态和可编辑性。
3. 通过相关用户API或&#x200B;**管理员>用户>用户组**&#x200B;和组的&#x200B;**No确认有效成员。 第**&#x200B;个人员条目。 如果尚未更新单独的成员资格视图，请在发送重复创建请求之前重新检查该视图。

初始用户限制不是永久性组大小限制。 组被创建为可编辑和自定义的；`state`、`readOnly`、`dateCreated`、`userCount`、组条件和子组不是由调用方控制的创建字段。 写入响应不需要包含稍后详细信息读取返回的每个字段。

### 分页、排序和包含

不适用于创建。 此请求没有`include`参数或仅查询变量。

### 错误和注意事项

在获得用户成员资格之前，会先检查名称存在和初始列表。 标识符必须包含类型和ID、使用`type=user`、保持在100个条目内、使用数字字符串ID以及解析为请求的ACTIVE同一帐户用户数。 因此，重复ID可能无法通过用户计数检查。

请参阅[创建错误](#creation-errors)和[正文和标识符错误](#body-and-identifier-errors)。 此处未指定确切的最大名称/描述长度和重名策略；不要围绕它们构建唯一性或重复数据消除保证。

**API引用注释：**&#x200B;引用可以列出HTTP 200并省略所需的初始用户限制。 准备201响应，并使用上面的扁平主体，包括所需的用户。

## 端点3

**GET/userGroups/search**

`GET /userGroups/search`检索轻量级组名搜索结果。 将其用于管理员选择流程，然后在执行操作之前阅读所选组的详细信息。

| 上下文 | 权限 | 发布率 | 可用性 |
| --- | --- | --- | --- |
| Prime 中的讲师 | 此操作无 | 不适用 | 不支持 |
| 管理员 | `admin:read` | 未发布 | 帐户组搜索 |

### 参数

| 参数 | 位置/类型 | 必需/默认 | 含义和允许的值 |
| --- | --- | --- | --- |
| `page[cursor]` | 查询/字符串 | 可选 | 返回继续游标；省略第一个请求 |
| `page[limit]` | 查询/整数 | 可选/ 10 | 页面大小；最初使用10 |
| `nameStartsWith` | 查询/字符串 | 可选 | 要在组名中搜索的文本 |
| `sort` | 查询/字符串 | 可选/ `name` | `name`或`-name` |
| 请求正文 | 无 | 不适用 | 无JSON正文 |

### 清理请求和响应

```http
GET https://learningmanager.adobe.com/primeapi/v2/userGroups/search?nameStartsWith=Safety&page[limit]=10&sort=name
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

200简短的说明性回复：

```json
{
  "data": [
    {
      "id": "73120",
      "type": "userGroupSearchResult",
      "attributes": {
        "name": "Safety cohort"
      }
    }
  ]
}
```

后续的详细信息请求使用返回的组ID：

```http
GET https://learningmanager.adobe.com/primeapi/v2/userGroups/73120
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### 分页、排序和包含

搜索使用&#x200B;**游标分页**，而不是`page[offset]`。 当`links.next`存在时跟随，或将其返回的光标完全复制到同一搜索请求中。 在继续操作期间保持查询、角色、帐户、页面大小和排序不变。 不支持包含扩展。

参数名为`nameStartsWith`，而引用描述了名称包含。 不应假定使用完全匹配的前缀、大小写、标记化和子字符串。 Inspect在目标帐户中返回了名称并测试应用程序需要的搜索词。 此搜索不是精确名称唯一性检查。

### 错误、警告和确认

- 按[查询和分页错误](#query-and-pagination-errors)中所述处理无效限制和排序值。
- 使返回的光标保持原样。 此处未指定确切的格式错误/已过期光标错误文本；如果继续不再可用，请重新启动搜索。
- 不需要在搜索结果中添加`attributes.type`或完整的组元数据。 请改为阅读所选组。
- 搜索命中不能证明组是活动、可编辑、已填充或允许进行建议的写入。
- 搜索和组详细信息结果不应被视为原子快照。

1. **开发人员：**&#x200B;检查查询和返回的名称，保留正确的游标，然后单独读取选定的组ID。
2. **管理员：**&#x200B;在&#x200B;**用户>用户组**&#x200B;中确认该组，如果结果缺失、过时、被删除或不适合预期的工作流程。
3. **集成管理员：**&#x200B;检查应用程序的管理员是否允许读取未授权请求。 不要更改组规则来修复格式错误的游标。

## 端点4

**GET/userGroups/{id}**

`GET /userGroups/{id}`在管理员的帐户上下文中检索一个组。 使用它可以在写入之前或之后确认组元数据。

| 上下文 | 权限 | 发布率 | 可用性 |
| --- | --- | --- | --- |
| Prime 中的讲师 | 此操作无 | 不适用 | 不受支持，包括学习者自己的组 |
| 管理员 | `admin:read` | 未发布 | 帐户组详细信息 |

### 参数

| 参数 | 位置/类型 | 必需/默认 | 含义 |
| --- | --- | --- | --- |
| `id` | 路径/字符串 | 必填项 | ALM为帐户返回的组ID |
| 请求正文 | 无 | 不适用 | 无JSON正文 |
| 查询参数 | 没有为此操作发布任何内容 | 不适用 | 无分页、排序或包含扩展 |

### 清理请求和响应

```http
GET https://learningmanager.adobe.com/primeapi/v2/userGroups/73120
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

200简短的说明性回复：

```json
{
  "data": {
    "id": "73120",
    "type": "userGroup",
    "attributes": {
      "name": "Safety cohort",
      "description": "Learners included in the safety onboarding cohort",
      "dateCreated": "2026-01-15T09:00:00.000Z",
      "readOnly": false,
      "state": "Active",
      "userCount": 2
    }
  }
}
```

### 分页、排序和包含

不适用于此单一资源读取。 计数不是嵌入式成员列表。 对直接子代使用子组端点，对有效成员使用相关的用户API；这两种方法都没有包含路径。

### 错误、警告和确认

缺少或其他帐户的数值组ID会产生找不到对象的错误，通常是HTTP **400**，标题为`code=OBJECT_DOESNT_EXIST`和`Object doesn't exist`。 不要假定HTTP 404。 请参阅[组存在和状态错误](#group-existence-and-state-errors)。

可读组仍然可以是“删除”或“只读”。 可读性不授权更改元数据、删除组或直接更改成员资格。 在写入之前确认准确的目标，在出现不明确的响应后重新检查。

1. **开发人员：**&#x200B;使用未更改的返回组ID和正确的区域帐户。 区分缺失对象和格式错误的标识符文本。
2. **管理员：**&#x200B;在&#x200B;**用户>用户组**&#x200B;中查找该组，并确认其状态以及操作适用性。
3. **集成管理员：**&#x200B;根据需要更正应用程序的帐户授权或读取权限。 作者无法覆盖组访问权限。

## 端点5

**PUT/userGroups/{id}**

`PUT /userGroups/{id}`更改可编辑自定义组的名称和/或说明。 它不会替换成员资格，也不是对组读取返回的每个字段的常规更新。

| 上下文 | 权限 | 发布率 | 可用性 |
| --- | --- | --- | --- |
| Prime 中的讲师 | 此操作无 | 不适用 | 不支持 |
| 管理员 | `admin:write` | 未发布 | 未删除的可编辑自定义组 |

### 参数和正文字段

| 参数或字段 | 位置/类型 | 必需/默认 | 含义 |
| --- | --- | --- | --- |
| `id` | 路径/字符串 | 必填项 | 目标组ID |
| 请求正文 | JSON对象 | 必填项 | 包含要更改的支持字段的平面对象 |
| `name` | 正文/字符串 | 可选 | 新的非空白名称（如果提供） |
| `description` | 正文/字符串 | 可选 | 新描述；不要依赖null或空文本来清除它 |
| `data` | 主体 | 非空时不允许 | 会员资格必须使用专用的添加/删除操作 |
| 查询参数 | 未发布 | 不适用 | 无分页、排序或包含扩展 |

### 要替换的先决条件和值

1. **管理员：**&#x200B;已读取该组，并确认它是正确帐户中可编辑的自定义组，而不是“已删除”。 如果不确定，请检查&#x200B;**用户>用户组**。
2. **集成管理员：**&#x200B;确认应用程序的管理员写入权限。 读取权限不足，无法发出此请求。
3. 将`73120`替换为预期的组ID。 将示例名称/说明替换为批准值。 发送至少一个您打算更改的受支持值。
4. 不要在正文中包含`id`或`type`包装器、成员资格数据、条件、状态或计数。

方法和路径：

```http
PUT https://learningmanager.adobe.com/primeapi/v2/userGroups/73120
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

独立JSON正文：

```json
{
  "name": "Safety cohort - West",
  "description": "Learners included in the western region safety cohort"
}
```

### 响应和确认

成功是&#x200B;**200正常**，具有组资源。 说明性简短回复：

```json
{
  "data": {
    "id": "73120",
    "type": "userGroup",
    "attributes": {
      "name": "Safety cohort - West",
      "description": "Learners included in the western region safety cohort",
      "readOnly": false
    }
  }
}
```

1. 确认响应`data.id`等于路径组ID。
2. 使用管理员读取权限读取`GET /userGroups/73120`并确认存储值。
3. 如果显示的结果不同，请让管理员检查&#x200B;**用户>用户组**&#x200B;中的组名称和说明。

省略的字段保持不变。 说明为Null或为空不是可靠的清除操作。 空对象不是有用的更改请求，可以保持组不变。 不要仅使用200响应来证明应用了不受支持的字段。

### 分页、排序和包含

不适用。 此操作未发布`include`。 跟进授权详细信息GET以确认结果。

### 错误和注意事项

在现有组的状态检查之前拒绝非null `data`字段，即使`data`是`[]`。 已拒绝提供的空白名称。 然后，组检查需要现有的组、非已删除状态、可编辑性和自定义组类型。

请参阅[正文和标识符错误](#body-and-identifier-errors)和[组存在和状态错误](#group-existence-and-state-errors)。 如果响应提及组类型`HIGHER`，请选择支持的自定义组；这不是要发送的字段或您可以授予的角色。

管理员UI支持在此操作之外编辑规则。 当您需要更改包含/排除条件时，请使用该UI。 不要发明PATCH路由或将此PUT正文转换为User API样式的负载。

## 端点6

**DELETE/userGroups/{id}**

`DELETE /userGroups/{id}`通过将可编辑的自定义组的状态更改为“已删除”来删除它。 这是组生命周期管理，而不是删除其用户或清除用户数据。

| 上下文 | 权限 | 发布率 | 可用性 |
| --- | --- | --- | --- |
| Prime 中的讲师 | 此操作无 | 不适用 | 不支持 |
| 管理员 | `admin:write` | 未发布 | 尚未删除的可编辑自定义组 |

### 参数

| 参数 | 位置/类型 | 必需/默认 | 含义 |
| --- | --- | --- | --- |
| `id` | 路径/字符串 | 必填项 | 要删除的组 |
| 请求正文 | 无 | 不适用 | **无正文** |
| 查询参数 | 未发布 | 不适用 | 无分页、排序或包含 |

### 要替换的先决条件和值

1. **管理员：**&#x200B;在&#x200B;**用户>用户组**&#x200B;中确认组的用途、当前状态和可编辑性。 在删除受众之前，查看相关的目录共享、推荐、分配和报告。
2. **集成管理员：**&#x200B;确认管理员写入权限和正确的帐户授权。
3. 将`73120`替换为组ID并获取相应的操作员批准。 请勿使用此请求删除所选成员。

请求，**无正文**：

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/userGroups/73120
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
```

成功响应：

```http
HTTP/1.1 204 No Content
```

### 确认

1. 将没有正文的204视为成功；不要尝试从中解析组JSON对象。
2. 阅读组的详细信息或检索具有授权管理员阅读请求的已删除组以确认其状态。
3. 请管理员在&#x200B;**用户>用户组**&#x200B;中确认预期结果并查看受影响的下游配置。 不要假定删除操作已撤消先前每个登记或分配。

### 分页、排序和包含

不适用。 没有要扩展的响应资源，也不支持`include`。

### 错误和注意事项

该组必须存在于帐户中，且尚未被删除、可编辑并且是受支持的自定义组。 重复删除可能会返回已删除组错误，而不是另一个204。 在出现不确定的响应后检查状态，然后重试。

请参阅[组存在和状态错误](#group-existence-and-state-errors)。 API引用可以列出HTTP 200；处理此处显示的no-content 204响应。 此系列中未发布任何还原操作，因此不要设计仅写入`state=Active`的回滚。

## 端点7

**POST/userGroups/{id}/users**

`POST /userGroups/{id}/users`将现有用户添加到组的直接包含中。 可用于小的交互式管理成员资格更改。 它不会添加其他组作为子级，也不会替换包含/排除规则。

| 上下文 | 权限 | 发布率 | 可用性 |
| --- | --- | --- | --- |
| Prime 中的讲师 | 此操作无 | 不适用 | 不支持 |
| 管理员 | `admin:write` | 未发布 | 现有的可编辑、未删除的组 |

### 参数和正文字段

| 参数或字段 | 位置/类型 | 必需/默认 | 含义 |
| --- | --- | --- | --- |
| `id` | 路径/字符串 | 必填项 | 目标组ID |
| 请求正文 | JSON对象 | 必填项 | 包含非空`data`数组 |
| `data` | 正文/数组 | 必填项 | 用户资源标识符；使用不同的ID |
| `data[index].type` | 正文/字符串 | 必填项 | 刚好`user` |
| `data[index].id` | 正文/字符串 | 必填项 | 帐户中有效用户的数字ID |
| 查询参数 | 未发布 | 不适用 | 不分页、不排序也不包含 |

### 要替换的先决条件和值

1. **管理员：**&#x200B;在&#x200B;**用户>用户组**&#x200B;中检查目标组的直接包含项和排除项。 该组必须可编辑且不可以删除。
2. 确认用户记录在帐户中有效且可用。 添加操作会拒绝已删除的用户。 请勿使用电子邮件地址或UUID作为ID。
3. **集成管理员：**&#x200B;确认管理员写入权限。
4. 将`73120`替换为组ID，将`48215`替换为要添加的用户。 不要通过此同步操作发送已明确作为直接成员包括的用户。

方法和路径：

```http
POST https://learningmanager.adobe.com/primeapi/v2/userGroups/73120/users
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

独立JSON正文：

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

成功响应：

```http
HTTP/1.1 204 No Content
```

### 确认

1. 接受204响应，而不尝试JSON分析。
2. 通过相关用户API `GET /userGroups/{userGroupId}/users`读取有效成员，或打开&#x200B;**用户>用户组**&#x200B;并选择组的&#x200B;**否。 第**&#x200B;个人员条目。
3. 如果用户没有出现，请让管理员检查组的包含和排除规则。 不能使用直接包含来承诺已覆盖配置的排除。
4. 超时后，在重复POST之前检查成员资格；同步API可以拒绝已直接包括的用户。

### 分页、排序和包含

不适用于写入。 不支持`include`。 用于确认的“读取”有自己的分页，必须按照该分页来查找用户。

### 错误和注意事项

在组存在/状态检查之前，主体结构和标识符类型检查可能会失败。 然后，组和用户必须有效，列表非空，并且提供的所有用户记录都是可解析的。 同步添加会拒绝已直接包含在`INVALID_EXISTENT_USERIDS`中的ID和已删除的`INVALID_UNPORCESSABLE_USER`用户。 处理错误时保留这些精确的标识符。

请参阅[正文和标识符错误](#body-and-identifier-errors)、[组存在和状态错误](#group-existence-and-state-errors)和[成员资格错误](#membership-errors)。

此处未指定同步成员资格批处理上限。 不要复制100的创建限制或20的异步限制作为保证的同步许可。 使用经测试的小型请求或记录的异步批处理工作流。 引用可以列出HTTP 200；成功的同步添加返回无内容204。

## 端点8

**DELETE/userGroups/{id}/users**

`DELETE /userGroups/{id}/users`从组的直接包含内容中删除用户。 这不是删除用户操作，也不会为通过包含的组继承的用户创建排除规则。

| 上下文 | 权限 | 发布率 | 可用性 |
| --- | --- | --- | --- |
| Prime 中的讲师 | 此操作无 | 不适用 | 不支持 |
| 管理员 | `admin:write` | 未发布 | 具有指定直接用户的现有可编辑、未删除的组 |

### 参数和正文字段

| 参数或字段 | 位置/类型 | 必需/默认 | 含义 |
| --- | --- | --- | --- |
| `id` | 路径/字符串 | 必填项 | 目标组ID |
| 请求正文 | JSON对象 | 必填项 | DELETE **对此成员资格操作确实需要正文** |
| `data` | 正文/数组 | 必填项 | 要删除的直接用户标识符的非空列表 |
| `data[index].type` | 正文/字符串 | 必填项 | 刚好`user` |
| `data[index].id` | 正文/字符串 | 必填项 | 数字用户ID；必须解析并直接包括在其中 |
| 查询参数 | 未发布 | 不适用 | 不分页、不排序也不包含 |

### 要替换的先决条件和值

1. **管理员：**&#x200B;检查&#x200B;**用户>用户组**&#x200B;中的组。 确认直接包括每个请求的用户，而不仅仅是通过子组或其他包括的组包括的有效成员。
2. 确保删除操作不会离开没有直接用户和没有包含组的组。 如果不再需要整个受众，请查看单独的组删除工作流程，而不是删除其最后一个直接用户。
3. **集成管理员：**&#x200B;确认管理员写入权限，并确保任何代理/客户端保留DELETE请求正文。
4. 将`73120`替换为组ID，将`48215`替换为要移除的直接包含用户。 其余的用户/组必须满足组的非空要求。

方法和路径：

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/userGroups/73120/users
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

独立JSON正文：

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

成功响应：

```http
HTTP/1.1 204 No Content
```

### 确认

1. 在没有响应机构的情况下，将204视为成功的直接包含更新。
2. 让管理员检查组的直接用户和有效成员，或使用相关的用户API来读取有效成员资格。
3. 如果用户仍然是有效成员，请检查包含的组和其他适用的条件。 不要重复删除相同的直接ID以尝试覆盖继承的成员资格。
4. 对于必需的例外，管理员必须使用支持的组规则UI并查看排除项。 请勿为此API构建排除负载。

### 分页、排序和包含

不适用于写入。 不支持`include`扩展。 按照确认读取自己的分页码进行操作。

### 错误和注意事项

常见错误包括`data`数组为空或格式不正确、ID无效/不可用、缺少/已删除/只读组、不在直接列表中的用户以及删除将使仅直接组为空的组。 请参阅[成员资格错误](#membership-errors)。

同步操作可以拒绝直接包含中不存在的ID，即使它们出现在有效成员资格中也是如此。 它还可以拒绝重复删除；不要认为每个DELETE请求都是等幂的no-op。 创建时仅活动初始用户规则不是每次删除检查的常规语句。

此处未指定同步批处理上限。 使用已针对您的帐户测试的小型请求，并在其批处理/结果模型适合集成时使用异步操作。 该API引用可以列出HTTP 200；成功的同步删除返回204，没有正文。

## 端点9

**POST/async/userGroups/{id}/users**

`POST /async/userGroups/{id}/users`提交批处理，以异步方式将用户添加到直接包含。 当您的集成可以跟踪提交情况并等待单独的完成结果时，请使用它。

| 上下文 | 权限 | 发布率 | 可用性 |
| --- | --- | --- | --- |
| Prime 中的讲师 | 此操作无 | 不适用 | 不支持 |
| 管理员 | `admin:write` | 每小时500个请求 | 向可编辑的非删除组提交添加的成员资格 |

### 参数和正文字段

| 参数或字段 | 位置/类型 | 必需/默认 | 含义 |
| --- | --- | --- | --- |
| `id` | 路径/字符串 | 必填项 | 目标组ID |
| 请求正文 | JSON对象 | 必填项 | 必填`data`和可选`metadata` |
| `data` | 正文/数组 | 必填项 | 1-20个用户标识符；使用不同的ID |
| `data[index].type` | 正文/字符串 | 必填项 | 刚好`user` |
| `data[index].id` | 正文/字符串 | 必填项 | 有效帐户用户的数字ID；添加操作拒绝已删除的用户 |
| `metadata` | 正文/对象 | 可选 | 相关信息；默认情况下，最多50个条目和1,000个组合键/值字符 |
| `metadata.event_id` | 正文/非空白字符串 | 可选/生成的UUID | 以非空白字符串形式提供的调用方相关标识符 |
| 查询参数 | 未发布 | 不适用 | 不分页、不排序也不包含 |

使用非空字符串元数据值。 可以将非字符串值转换为字符串，并且不支持使用格式错误/非对象元数据来保留应用程序状态。 用户批和元数据默认值可能受帐户服务设置约束；设计时不可超过规定的20位用户大小。

### 要替换的先决条件和值

1. **管理员：**&#x200B;确认目标组可编辑且未被删除，检查其条件，并确认帐户中的用户ID。
2. **集成管理员：**&#x200B;在依赖异步结果之前，确认管理员写入权限并配置添加完成Webhook。
3. **开发人员：**&#x200B;在发送请求之前保留预期的组、操作、用户和相关ID。
4. 将`73120`和`48215`替换为预期的ID。 将虚拟UUID和`sourceSystem`值替换为您自己的非敏感相关信息，或省略`metadata`以让ALM生成标识符。

方法和路径：

```http
POST https://learningmanager.adobe.com/primeapi/v2/async/userGroups/73120/users
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

独立JSON正文：

```json
{
  "metadata": {
    "event_id": "5d284c3c-846f-4e48-83f4-5b3fcf4a1f20",
    "sourceSystem": "Example HR"
  },
  "data": [
    {
      "type": "user",
      "id": "48215"
    }
  ]
}
```

### 立即响应和确认

说明性&#x200B;**200 OK**&#x200B;提交响应：

```json
{
  "event_id": "5d284c3c-846f-4e48-83f4-5b3fcf4a1f20"
}
```

1. 记录返回的`event_id`。 它不是`userGroup`资源、作业API ID或已完成成员资格的证明。
2. 等待`RESPONSE:ASYNCAPI_USERGROUP_USER_ADDED`并将其`eventId`与此提交关联。
3. Inspect处于报告状态。 在不将批处理标记为完成的情况下处理故障。
4. 在工作流需要时，通过相关的用户API或管理员UI确认最终有效的会员资格。 遵循[异步完成工作流](#track-asynchronous-completion)。

### 分页、排序和包含

不适用。 将较大的预期更改拆分为最多有20个用户的单独批次，并单独跟踪每个批次。 此处未描述`include`扩展或保证的批处理完成顺序。

### 错误和注意事项

正文结构无效、用户和组状态/可编辑性失败可能会在提交之前拒绝请求。 批量大小和元数据检查可以返回带有`Model size exceeded`、`Metadata counts exceeded`或`Metadata size exceeded`的HTTP 400。 请参阅[异步请求验证错误](#async-request-validation-errors)。

与同步添加不同，异步添加不会仅因为ID已在直接包含中而拒绝请求。 这不是一般的重复请求保证。 重复使用`event_id`不是记录中的幂等机制，提交重叠的添加/删除更改可能会使结果更难解释。

接受后，组可以在处理前进行更改。 之后的Deleted/read-only/missing-group结果是完成失败，与成功提交并不矛盾。 不要盲目重试不确定的提交。

## 终结点10

**DELETE/async/userGroups/{id}/users**

`DELETE /async/userGroups/{id}/users`提交从直接包含中移除用户的操作。 正文形状与异步添加相匹配，但动作和完成事件不同。

| 上下文 | 权限 | 发布率 | 可用性 |
| --- | --- | --- | --- |
| Prime 中的讲师 | 此操作无 | 不适用 | 不支持 |
| 管理员 | `admin:write` | 每小时500个请求 | 为可编辑的非删除组提交直接包含移除 |

### 参数和正文字段

| 参数或字段 | 位置/类型 | 必需/默认 | 含义 |
| --- | --- | --- | --- |
| `id` | 路径/字符串 | 必填项 | 目标组ID |
| 请求正文 | JSON对象 | 必填项 | DELETE **确实需要正文** |
| `data` | 正文/数组 | 必填项 | 1-20个用户标识符；使用不同的ID |
| `data[index].type` | 正文/字符串 | 必填项 | 刚好`user` |
| `data[index].id` | 正文/字符串 | 必填项 | 在帐户中解析的数字用户ID |
| `metadata` | 正文/对象 | 可选 | 默认情况下，最多50个条目和1,000个组合键/值字符；使用非空字符串 |
| `metadata.event_id` | 正文/非空白字符串 | 可选/生成的UUID | 调用方关联标识符 |
| 查询参数 | 未发布 | 不适用 | 不分页、不排序也不包含 |

### 要替换的先决条件和值

1. **管理员：**&#x200B;确认预期的直接删除，并检查用户是否将通过包含的组继续作为成员。 确保预期的最终组不是空的仅直接组。
2. **集成管理员：**&#x200B;确认管理员写入权限、删除完成事件、侦听器身份验证，并且您的HTTP客户端/代理保留DELETE正文。
3. **开发人员：**&#x200B;将此删除操作记录为具有不同相关ID的自己的批处理。 不要对跟踪系统中的其他操作重复使用添加示例ID。
4. 替换`73120`、`48215`、虚拟UUID和源系统标签。 请求示例不能证明示例用户是任何实际组的可删除成员。

方法和路径：

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/async/userGroups/73120/users
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

独立JSON正文：

```json
{
  "metadata": {
    "event_id": "ac62110b-9240-49e4-a27a-2b41e5100439",
    "sourceSystem": "Example HR"
  },
  "data": [
    {
      "type": "user",
      "id": "48215"
    }
  ]
}
```

### 立即响应和确认

说明性&#x200B;**200 OK**&#x200B;提交响应：

```json
{
  "event_id": "ac62110b-9240-49e4-a27a-2b41e5100439"
}
```

1. 记录`event_id`已提交，尚未完成。
2. 等待`RESPONSE:ASYNCAPI_USERGROUP_USER_REMOVED`并检查其匹配的相关ID和状态。
3. 根据需要确认直接有效的会员资格结果。 用户可以通过其他包含的组或标准保持为有效成员。
4. 如果删除操作将仅直接组留空，请处理完成失败。 不要假定接受的一批已经放弃了该组的最终状态限制。

### 分页、排序和包含

不适用。 每个批都有其自己的标识符和结果。 不支持`include`扩展。

### 错误和注意事项

共享请求检查和异步批处理/元数据限制仍然适用。 当前直接成员资格和最终空组行为不同于同步删除：可以接受删除而不进行同步`USERS_NOT_EXIST_IN_GROUP`检查，并且在处理过程中可以报告最终空组问题。

使用[异步请求验证错误](#async-request-validation-errors)可立即出现HTTP失败，使用[异步完成失败](#async-completion-failures)可稍后获得结果。 不要由于不存在立即的同步成员资格错误而生成虚假的成功。 此API不会删除用户或创建排除规则。

## 终结点11

**GET/userGroups/{userGroupId}/userGroups**

`GET /userGroups/{userGroupId}/userGroups`检索组的直接子组。 使用它可以检查一个级别的组合成。 它不会递归返回每个子体，也不会添加或删除子组。

| 上下文 | 权限 | 发布率 | 可用性 |
| --- | --- | --- | --- |
| Prime 中的讲师 | 此操作无 | 不适用 | 不支持 |
| 管理员 | `admin:read` | 未发布 | 帐户范围的父组和子组读取 |

### 参数

| 参数 | 位置/类型 | 必需/默认 | 含义和允许的值 |
| --- | --- | --- | --- |
| `userGroupId` | 路径/字符串 | 必填项 | 父组ID |
| `page[offset]` | 查询/整数 | 可选/ 0 | 起始偏移量；非负值 |
| `page[limit]` | 查询/整数 | 可选/ 10 | 页面大小；最初使用10 |
| `sort` | 查询/字符串 | 可选/ `name` | `name`, `-name`, `dateCreated`, `-dateCreated` |
| `filter.readOnly` | 查询/字符串 | 可选 | `true`或`false` |
| `filter.states` | 查询/字符串 | 可选 | `Active`或`Deleted` |
| `catalogId` | 查询/字符串 | 可选 | 将子组选择限制为指定的目录关联 |
| 请求正文 | 无 | 不适用 | 无JSON正文 |

### 清理请求和响应

```http
GET https://learningmanager.adobe.com/primeapi/v2/userGroups/73130/userGroups?page[limit]=10&sort=name
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

200简短的说明性回复：

```json
{
  "data": [
    {
      "id": "73120",
      "type": "userGroup",
      "attributes": {
        "name": "Safety cohort",
        "readOnly": false,
        "state": "Active"
      }
    }
  ]
}
```

此处`73130`是父级，`73120`是返回的子级。 该列表不是包含父项后跟所有子项的响应封套。

### 分页、排序和包含

使用偏移分页和四个已发布的排序值。 此处未发布`ids`参数或`include`扩展。 一次筛选一个级别；仅当您的工作流程需要另一个级别时，才单独关注每个相关的子级。 跟踪已访问的ID，避免将多个引用视为不同的组。

### 错误、警告和确认

无效的/缺少的数值父项生成带有`Bad request. Check url, params and headers`和源信息`Invalid userGroupId`的HTTP 400。 没有匹配子级的现有父级可以生成一个空的200列表。 这些结果有不同的含义。

请参阅[查询和分页错误](#query-and-pagination-errors)和[组存在和状态错误](#group-existence-and-state-errors)。 空的目录筛选结果无法独立验证目录。 对于仅活动子级，没有隐含的保证；为此目的提供状态过滤器。

1. **开发人员：**&#x200B;检查父ID、筛选器和分页，并将一个级别与递归遍历区分开。
2. **管理员：**&#x200B;检查&#x200B;**用户>用户组**&#x200B;中的父用户及其包含的组。 按目录筛选时，请单独检查目录共享。
3. **集成管理员：**&#x200B;检查管理员对未授权请求的读取权限。 请勿尝试通过提供学习者ID来修复无效的父级。

## 端点12

**GET/users/{userId}/userGroups**

`GET /users/{userId}/userGroups`检索路径用户的组。 这是此标记中唯一的学习者操作。 它列出了组资源，而不是这些组中的其他人员。

| 上下文 | 权限 | 发布率 | 可用性 |
| --- | --- | --- | --- |
| Prime 中的讲师 | `learner:read` | 每分钟15个请求 | 仅通过身份验证的学习者自己的用户ID |
| 管理员 | `admin:read` | 未发布 | 帐户上下文中的目标用户 |

### 参数

| 参数 | 位置/类型 | 必需/默认 | 适用于 | 含义和允许的值 |
| --- | --- | --- | --- | --- |
| `userId` | 路径/字符串 | 必填项 | 学习者/管理员 | 学习者必须使用已验证用户的ID；管理员选择目标 |
| `page[offset]` | 查询/整数 | 可选/ 0 | 学习者/管理员 | 普通会员资格列表的起始偏移量 |
| `page[limit]` | 查询/整数 | 可选/ 10 | 学习者/管理员 | 普通会员资格列表的页面大小 |
| `sort` | 查询/字符串 | 可选/ `name` | 学习者/管理员 | `name`或`-name` |
| `filter.announcedGroupsOnly` | 查询/布尔值 | 可选/ `false` | 仅限学习者 | 选择合格的推荐 — 公告组 |
| 请求正文 | 无 | 不适用 | 学习者/管理员 | 无JSON正文 |

### 满足学习者请求和响应

仅在`48213`已被身份验证的学习者自己的ID替换时才使用。

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userGroups?page[limit]=10&sort=name
Authorization: Bearer <learner-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

200简短的说明性回复：

```json
{
  "data": [
    {
      "id": "73120",
      "type": "userGroup",
      "attributes": {
        "name": "Safety cohort",
        "readOnly": false,
        "state": "Active",
        "userCount": 2
      }
    }
  ]
}
```

管理员针对授权目标用户的请求：

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userGroups?page[limit]=10&sort=name
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### 学习者推荐 — 公告过滤器

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userGroups?filter.announcedGroupsOnly=true&sort=name
Authorization: Bearer <learner-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

此筛选器的范围比所有公告受众都窄。 它会选择与学习者限定的&#x200B;**推荐**&#x200B;公告关联的组，并启用组名显示和适用的实时/计划时间窗口。 仅凭通知、刊头或电子邮件受众本身是不够的。

管理员应检查&#x200B;**公告**&#x200B;以及帐户中可用的建议的目标组、发布/日程安排和组名称可见性设置。 该可见性设置的确切UI标签可以改变；不要将此参数解释为宣布组的方式。

### 分页、排序和包含

普通成员资格列表使用`name`或`-name`的偏移分页。 学习者仅公告路径(`filter.announcedGroupsOnly=true`)忽略偏移和限制，即使操作中列出了分页参数。 不要通过重复增加偏移量或将它用作完整导出来分页特殊结果。

任一角色均不支持包含扩展。 `filter.announcedGroupsOnly`不是管理员参数；不要假定管理员令牌提供学习者筛选视图。 管理路径应忽略此项。

### 错误、警告和确认

以其他用户为目标的学习者会收到HTTP 400 `User mismatch`。 使用经过身份验证的实际身份（而非管理员令牌）来模仿学习者过滤器。 请参阅[身份验证和上下文错误](#authentication-and-context-errors)。

不存在的数字管理目标会产生空列表，而不是找不到对象的错误。 在得出真实用户没有组的结论之前，应单独确认用户身份。 还需要检查组状态和属性可用性；此列表不是直接成员资格编辑映射。

1. **开发人员：**&#x200B;确认令牌的有效用户、帐户和角色；对于学习者请求使用学习者自己的ID，并且支持普通读取的分页。
2. **管理员：**&#x200B;确认&#x200B;**用户**&#x200B;和&#x200B;**用户>用户组**&#x200B;中的用户和组成员资格。 对于学习者过滤器，请检查符合条件的推荐配置、日程安排和受众。
3. **集成管理员：**&#x200B;确认正确的读取授权。 作者无法授予其他学习者组的访问权限。

## 跟踪异步完成

### 提交和完成是相互独立的

在您的申请中保持以下状态不同：已准备、已提交、已成功完成、失败和结果未知。 超时与失败的操作不同，即时的200 `event_id`响应不是已完成的成员资格更改。

1. **开发人员：**&#x200B;在发送前记录预期的组ID、添加/删除操作、确切的用户ID、相关ID和源系统批处理引用。
2. 提交支持的POST或DELETE正文并记录返回的`event_id`。 重复使用了非空白字符串`metadata.event_id`；否则，ALM会生成UUID。
3. 通过集成管理员配置的侦听器接收相应的完成Webhook。 使用配置的Webhook方法对回调进行身份验证和验证。
4. 使用`events[index].eventId`或附带的请求元数据将回调与已提交的批处理匹配；还要检查预期的操作事件名称和帐户。
5. Inspect会独立显示每个事件的报告状态。 将结果和任何错误详细信息保留在提交的请求中。
6. 在需要时，通过分页的授权读取或管理员UI确认有效的会员资格。 仅凭计数无法确定是否添加或删除了特定用户。
7. 在提交重叠或重复更改之前，调查未知或失败的结果。 没有记录这些事件ID的作业API轮询操作。

### 成功回电示例

实例说明和简明扼要。 请勿将示例UUID或帐户ID视为实际提交。 Webhook可承载多个事件。

```json
{
  "accountId": 24680,
  "events": [
    {
      "eventId": "5d284c3c-846f-4e48-83f4-5b3fcf4a1f20",
      "eventName": "RESPONSE:ASYNCAPI_USERGROUP_USER_ADDED",
      "timestamp": "2026-01-15T09:05:00.000Z",
      "eventInfo": "5d284c3c-846f-4e48-83f4-5b3fcf4a1f20",
      "data": {
        "status": "SUCCESS",
        "request": {
          "metadata": {
            "event_id": "5d284c3c-846f-4e48-83f4-5b3fcf4a1f20",
            "sourceSystem": "Example HR"
          },
          "data": [
            {
              "type": "user",
              "id": "48215"
            }
          ]
        }
      }
    }
  ]
}
```

完成失败会使用相同的封套。 `data.status`为`FAILURE`，事件添加`data.message`和带有`errorCode`和`description`的`data.error`对象：

```json
{
  "accountId": 24680,
  "events": [
    {
      "eventId": "9b3f7a10-52c8-4d1e-8a6b-0c4e2d7f1a35",
      "eventName": "RESPONSE:ASYNCAPI_USERGROUP_USER_ADDED",
      "timestamp": "2026-01-15T09:07:00.000Z",
      "eventInfo": "9b3f7a10-52c8-4d1e-8a6b-0c4e2d7f1a35",
      "data": {
        "status": "FAILURE",
        "message": "User group is read only",
        "request": {
          "metadata": {
            "event_id": "9b3f7a10-52c8-4d1e-8a6b-0c4e2d7f1a35",
            "sourceSystem": "Example HR"
          },
          "data": [
            {
              "type": "user",
              "id": "48215"
            }
          ]
        },
        "error": {
          "errorCode": "USER_GROUP_READ_ONLY",
          "description": "User group is read only"
        }
      }
    }
  ]
}
```

### 确切的回电键

| JSON路径 | 含义 |
| --- | --- |
| `accountId` | 与回电关联的帐户 |
| `events` | 数组；处理每个事件，而不只是第一个事件 |
| `events[index].eventId` | 与已提交批的`event_id`的关联 |
| `events[index].eventName` | 添加或删除完成事件 |
| `events[index].timestamp` | 报告的事件时间；未达到承诺的处理截止日期 |
| `events[index].eventInfo` | 返回时的相关信息 |
| `events[index].data.status` | 报告的结果： `SUCCESS`或`FAILURE` |
| `events[index].data.message` | 失败消息；仅当状态为`FAILURE`时存在 |
| `events[index].data.error.errorCode` | 失败代码，仅在失败时存在： `USER_GROUP_NOT_FOUND`、`USER_GROUP_DELETED`、`USER_GROUP_READ_ONLY`、`GROUP_CANNOT_BE_EMPTY`、`UPDATE_FAILED`或`INTERNAL_ERROR` |
| `events[index].data.error.description` | 失败文本，仅在失败时出现。 对于`INTERNAL_ERROR`，它可以包含技术消息 |
| `events[index].data.request.metadata.event_id` | 回显相关值 |
| `events[index].data.request.data` | 已提交用户标识符数组 |

即时响应的蛇形大小写`event_id`与事件信封的驼形大小写`eventId`不同。 组ID不能替代任何一个。 保持您自己与已提交批次的组/操作关联，因为呼出的成员身份正文无需标识路径组。

在往返值精确到位时使用字符串元数据。 元数据值可以规范化为字符串，并且可以添加生成的相关ID；不要承诺无字节的任意JSON元数据。

### 失败、重试和最终成员资格

提交后，组可能会丢失、被删除或变为只读。 删除操作也可能会失败，因为最终仅直接操作组将为空。 将报告的完成失败与立即发生的HTTP验证失败分开处理。 如果ALM无法应用整个批次，它将单独重试每个用户并报告这些单独的结果，因此将单独处理每个事件和每个`data.status`。

重复的事件不能导致您的消费者将相同的外部副作用应用两次。 维护您自己的事件处理记录。 此使用者端重复处理与重新提交API请求是分开的：调用方提供的`event_id`不建立服务器端幂等性。

请勿根据速率限制或采样时间戳推断完成时间保证。 如果未收到任何结果，**集成管理员**&#x200B;将检查Webhook激活、触发器选择、身份验证和侦听器连接。 **管理员**&#x200B;检查组的当前状态和有效成员资格。 **开发人员**&#x200B;在决定另一个请求是否合适之前，将存储的请求和响应相关联。

## 排除错误

同时使用HTTP状态、返回的标题、可选的错误标识符和可用的源信息。 不要假定每个失败的请求都返回HTTP 404，每个内部错误标题都为HTTP 500，或者每个响应都使用相同的JSON包络。

API引用的错误模型可显示`meta.error`和`meta.detail`。 API错误可能会返回顶级`status`、`title`、`errorId`、`code`和`source.info`。 并非每个字段都存在。 网关响应和下游故障可能会进一步不同。 将204的成功视为无正文，而非无效的JSON。

表中的验证名称有助于识别条件。 它们&#x200B;**不是承诺在`code`**&#x200B;中显示每个名称。 某些条件返回`errorId`，某些条件仅返回标题和源信息。 保留消息中的准确拼写，包括`INVALID_UNPORCESSABLE_USER`。

说明性缩短缺失对象错误：

```json
{
  "status": "BAD_REQUEST",
  "code": "OBJECT_DOESNT_EXIST",
  "title": "Object doesn't exist",
  "source": {
    "info": "73199"
  }
}
```

说明性写入只读组错误：

```json
{
  "status": "BAD_REQUEST",
  "errorId": "READ_ONLY_USERGROUP",
  "title": "Error",
  "source": {
    "info": "UserGroup is read only"
  }
}
```

响应可以包含额外的诊断详细信息。 在共享机密信息、个人信息和诊断请求上下文之前，请将其删除。 请勿发布公开敏感请求URL或帐户数据的完整错误响应。

请求检查并不是一个通用失败顺序的承诺。 一般检查可在角色值或允许的值之前检查ID和分页；主体绑定可能之前失败。 在报告组的存在/状态错误之前，成员资格标识符分析可能会失败。 纠正返回的故障，然后重新评估下一个结果。 切勿从错误出现的位置推断授权。

### 身份验证和上下文错误

| 条件 | HTTP和标识符 | 标题或消息 | 有序故障排除和所有者 |
| --- | --- | --- | --- |
| 缺少持有者令牌、令牌已过期、令牌格式不正确或令牌区域错误 | 通常为401；网关主体/状态可以不同 | 身份验证失败；此处未修复确切的网关包络 | &#x200B;1. **开发人员：**&#x200B;检查区域主机，并且授权标头包含预期的持有者令牌，无需对其进行记录。 2. **集成管理员：**&#x200B;检查注册的应用程序及其针对目标帐户的授权；需要时通过支持的OAuth流程续订授权。 3. **开发人员：**&#x200B;在写入之前重试允许的读取。 不存在可以修复格式错误或过期的令牌的组或作者UI更改。 |
| 有效角色不支持该操作 | 401; `UNAUTHORIZED_ACCESS` | `Unauthorized Access` | &#x200B;1. **开发人员：**&#x200B;将操作与角色矩阵进行比较；学习者令牌无法启用管理员操作。 2. **集成管理员：**&#x200B;检查&#x200B;**应用程序**、请求的范围和授权的角色/帐户。 3. **开发人员：**&#x200B;获取相应的授权令牌或选择支持的学习者操作；仅更改Swagger角色选择器不会授予访问权限。 |
| 缺少必需的应用程序权限 | 授权失败；通常是401或网关特定的 | Inspect返回实际响应；并非每个图层都返回唯一的缺少作用域代码 | &#x200B;1. **开发人员：**&#x200B;确认操作需要`admin:read`、`admin:write`或`learner:read`。 2. **集成管理员：**&#x200B;检查&#x200B;**申请**&#x200B;并通过批准的流程更正授权/授权。 3. **开发人员：**&#x200B;使用新的有效权限重新测试；作者或组成员资格编辑无法绕过授权。 |
| 学习者将另一个用户的组作为目标 | 400; `USER_MISMATCH` | `User mismatch` | &#x200B;1. **开发人员：**&#x200B;将路径ID与经过身份验证的学习者自己的ID进行比较。 2. **集成管理员：**&#x200B;确认令牌的帐户和用户上下文（如果标识异常）。 3. **开发人员：**&#x200B;使用自访问或批准的管理员工作流程；不要要求管理员或作者更改组规则以绕过自访问功能。 |

### 查询和分页错误

| 条件 | HTTP和标识符 | 标题或源信息 | 有序故障排除和所有者 |
| --- | --- | --- | --- |
| 帐户组列表中超过10个`ids` | 400; `BAD_REQUEST` | 标题`Bad request. Check url, params and headers`；信息`Max number of ids that can be passed at a time is 10` | &#x200B;1. **开发人员：**&#x200B;统计所有逗号分隔的条目（包括重复项），并最多拆分为批10。 2. **开发人员：**&#x200B;从已知ID查找中删除分页和筛选器并协调返回的ID。 3.没有管理员、作者或集成管理员UI设置是增加此批次补贴的书面方式。 |
| 页面限制超出适用的最大值 | 400; `PAGE_LIMIT_OVER_MAX` | `Page limit exceeded`；源信息可包含适用的最大值，如`100`或`10` | &#x200B;1. **开发人员：**&#x200B;省略不受支持的`include`，并将`page[limit]`减少到10。 2. **开发人员：**&#x200B;检查较大的不包含大小是否适合此列表，并在继续期间保持相同的大小。 3.任何组或作者UI更改都不会修复请求；请让&#x200B;**集成管理员**&#x200B;仅在记录的小型请求仍然失败时协调支持。 |
| 负偏移量或限制 | 400; `BAD_REQUEST` | `Bad request. Check url, params and headers` | &#x200B;1. **开发人员：**&#x200B;使用偏移量0或大于0且页面大小为正数。 2. **开发人员：**&#x200B;为更改的查询重置分页，而不是从游标或标识符中减去。 3.更正数字格式不需要更改管理员、作者或集成管理员UI。 |
| 查询值不整数或格式不正确 | 400；确切的绑定/验证响应可能有所不同 | 可以返回`Generic Error. Check your input.`或请求格式标题 | &#x200B;1. **开发人员：**&#x200B;发送整数分页值和有效的布尔值/字符串参数表单。 2. **开发人员：**&#x200B;将拼写和编码与操作的表进行比较，然后使用干净的请求重试。 3.未修复组管理UI；仅针对单独标识的帐户/授权问题涉及&#x200B;**集成管理员**。 |
| 不支持的排序、状态或只读值 | 400; `FIELD_TYPE_INCORRECT` | `Field Type incorrect`；信息标识参数及其允许的值 | &#x200B;1. **开发人员：**&#x200B;仅使用操作的确切允许值和大小写。 2. **管理员：**&#x200B;如果选择过滤器，请检查&#x200B;**用户>用户组**&#x200B;中预期的组状态/可编辑性，而不要仅更改组来满足语法格式错误。 3. **开发人员：**&#x200B;发送单个支持的值并重新测试；不要从用户API复制排序选项。 |
| 搜索光标无法继续 | 错误响应可能有所不同；此处未指定格式错误/已过期游标的确切映射 | Inspect实际状态和消息 | &#x200B;1. **开发人员：**&#x200B;使用与帐户、角色、查询、排序和页面大小完全相同的返回光标。 2. **开发人员：**&#x200B;当该序列不再可用时，将在第一页重新启动；不要解码或发明光标。 3.任何管理员或作者UI更改都不会修复格式错误的游标；**集成管理员**&#x200B;可以使用密文化的请求详细信息来协调对可重现失败的支持。 |
| 不支持的`include`或其他额外查询参数没有有用效果 | 仍可返回200年；不保证持续拒绝 | 此处不支持相关资源扩展 | &#x200B;1. **开发人员：**&#x200B;删除`include`和其他未发布的参数。 2. **开发人员：**&#x200B;使用授权的组详细信息、子组读取或相关的用户API以获取所需信息。 3. **管理员：**&#x200B;仅在支持的读取仍提供意外数据时，才检查组合成；不要查找添加API包含路径的UI切换开关。 |

### 正文和标识符错误

| 条件 | HTTP和标识符 | 标题或源信息 | 有序故障排除和所有者 |
| --- | --- | --- | --- |
| JSON无效、正文不可读或不兼容的正文格式 | 400；请求正文格式失败 | `Invalid format supplied for attributes/body, please check your input payload` | &#x200B;1. **开发人员：**&#x200B;验证JSON语法，并对该方法使用完全独立的正文。 2. **开发人员：**&#x200B;确保正文已发送（包括用于成员资格DELETE），并避免在平面创建/PUT请求上使用资源样式`attributes`包装器。 3.管理员、作者或集成管理员UI的任何更改均不修复JSON语法；请更正客户端或代理。 |
| 缺少/空成员身份`data` | 400; `DATA_OBJECT_MISSING` | `Data object missing` | &#x200B;1. **开发人员：**&#x200B;将所需的顶级`data`数组添加到成员资格请求。 2. **开发人员：**&#x200B;检查任何放置DELETE正文的中间。 3. **集成管理员**&#x200B;仅在需要时检查基础结构所有权；组或作者设置不提供缺少的正文。 |
| 成员`data`不是数组 | 400; `FIELD_TYPE_INCORRECT` | `Field Type incorrect`；信息`Expecting data list` | &#x200B;1. **开发人员：**&#x200B;使`data`成为标识符对象的数组，即使对于一个用户也是如此。 2. **开发人员：**&#x200B;比较操作的示例并保留字符串ID。 3.管理员、作者或集成管理员UI操作均不会更改所需的JSON类型。 |
| 标识符缺少`type`或`id` | 400; `INCORRECT_RESOURCE_IDENTIFIER` | `Either type or id is missing. Check your input` | &#x200B;1. **开发人员：**&#x200B;检查每个数组项，并为这两个键提供字符串值。 2. **管理员：**&#x200B;在源缺少ID时，使用&#x200B;**用户**&#x200B;确认预期的真实用户记录。 3. **开发人员：**&#x200B;在重试之前替换占位符ID；电子邮件地址不是替代项。 |
| 标识符类型不是`user` | 400; `FIELD_TYPE_INCORRECT` | `Field Type incorrect`；源信息可显示提供的类型 | &#x200B;1. **开发人员：**&#x200B;将`type=user`用于每个成员资格/初始用户标识符。 2. **管理员：**&#x200B;如果要包含其他组，请使用支持的组规则UI。 3. **开发人员：**&#x200B;不要将组ID重新标记为用户以绕过类型检查。 |
| 用户ID为空、非数字、未知、来自其他帐户或者无法完全解析 | 400; `INVALID_USER_IDS` | `Invalid User IDs.`；源信息可以是`Invalid userIds`、`Invalid User Ids`或ID列表 | &#x200B;1. **开发人员：**&#x200B;使用数字字符串、删除重复条目并将ID与正确的帐户进行比较。 2. **管理员：**&#x200B;确认&#x200B;**用户**&#x200B;中的每个用户以及预期的内部/外部填充；创建操作还需要ACTIVE用户。 3. **集成管理员：**&#x200B;如果所有ID均显示错误，请检查授权帐户；未经管理员批准的生命周期流程，请勿创建或重新激活用户。 |
| 组ID格式不正确或超出范围的数字标识符 | 通常400或空/失败的查找；精确响应在操作间并不一致 | Inspect实际标题和源信息 | &#x200B;1. **开发人员：**&#x200B;使用ALM返回的ID，而不是名称、前缀搜索类型、电子邮件或UUID。 2. **管理员：**&#x200B;在&#x200B;**用户>用户组**&#x200B;中找到预期的组。 3. **开发人员：**&#x200B;重试正确的受支持读取；不要将格式错误的ID视为可靠的存在测试。 |
| HTTP方法或URL错误 | API请求处理程序处为400，或者网关特定响应处为400 | 可以返回`Method Not Supported`或`Invalid Url` | &#x200B;1. **开发人员：**&#x200B;检查区域主机、`/primeapi/v2`前缀、区分大小写的路径和精确方法；组更新PUT，而不是PATCH。 2. **开发人员：**&#x200B;与匹配角色的引用进行比较。 3.没有管理员或作者UI更改会创建未发布的路由；**集成管理员**&#x200B;只检查路由基础结构是否存在单独的已配置代理问题。 |
| 不支持的接受或内容类型 | API请求处理程序处为400；网关响应可以不同 | `Unsupported Media Types` | &#x200B;1. **开发人员：**&#x200B;使用操作的已发布供应商JSON标头。 2. **开发人员：**&#x200B;确保包含用于身体部位DELETE以及POST/PUT的Content-Type。 3.任何管理员或作者UI内容更改都不会修复媒体类型标头；仅当网关重写时，才涉及&#x200B;**集成管理员**。 |

### 创建错误

| 条件 | HTTP和标识符 | 标题或确切来源信息 | 有序故障排除和所有者 |
| --- | --- | --- | --- |
| 创建时名称缺失或为空 | 400; `MISSING_PARAM` | `Missing Param`; `name is required to create a user group` | &#x200B;1. **开发人员：**&#x200B;提供非空白的顶级`name`。 2. **管理员：**&#x200B;批准&#x200B;**用户>用户组**&#x200B;中的组名称和受众。 3. **开发人员：**&#x200B;重新发送更正的正文；角色更改不提供缺少的值。 |
| 初始用户缺失或为空 | 400; `MISSING_PARAM` | `Missing Param`; `At least one user must be provided to create a user group` | &#x200B;1. **开发人员：**&#x200B;提供一个非空的顶级`data`列表。 2. **管理员：**&#x200B;在&#x200B;**用户**&#x200B;中选择至少一个已批准的ACTIVE同一帐户用户。 3. **开发人员：**&#x200B;发送实数ID并保留其他创建先决条件。 |
| 超过100个初始用户 | 400; `USERGROUP_USERS_MAX_LIMIT_EXCEEDED` | `Maximum 100 users can be added while creating a user group` | &#x200B;1. **开发人员：**&#x200B;用1-100个不同的合格初始用户创建。 2. **管理员：**&#x200B;查看计划的完整受众和任何相关规则。 3. **开发人员：**&#x200B;通过单独确认的支持成员资格请求添加更多用户；不要假设一个原子事务跨越创建和后续批处理。 |
| 初始用户不全是ACTIVE、同一帐户和不同帐户 | 400; `INVALID_USER_IDS` | `Invalid User IDs.`; `One or more user IDs do not belong to this account or not in an active state` | &#x200B;1. **开发人员：**&#x200B;删除重复项并确认与每个ID关联的帐户。 2. **管理员：**&#x200B;检查&#x200B;**用户**&#x200B;中的用户状态和身份；通过批准的过程解决合法的生命周期问题。 3. **开发人员：**&#x200B;仅重新发送符合条件的ID；不要推断相同的仅ACTIVE规则适用于每个删除操作。 |
| 帐户已达到活动自定义组创建限制 | 创建时返回的错误；确切的公共信封/消息可能有所不同 | 已检查限制：15,000个活动的自定义组 | &#x200B;1. **管理员：**&#x200B;审阅&#x200B;**用户>用户组**&#x200B;中的自定义组，并确定是否可以重复使用现有受众。 2. **管理员：**&#x200B;在删除未使用的组之前，请检查依赖项；不要仅删除组以未经批准重试。 3. **集成管理员：**&#x200B;在帐户需要更多容量或显示的计数不清晰时协调支持。 |
| 无法成功返回创建的组 | 400； `ERROR_GENERIC`用于特定失败 | `Error`; `Failed to create user group` | &#x200B;1. **开发人员：**&#x200B;保留响应，并在重试之前检查是否已进行创建。 2. **管理员：**&#x200B;检查&#x200B;**用户>用户组**&#x200B;和预期的初始用户。 3. **集成管理员：**&#x200B;如果结果仍然未知，请协调支持人员与已标记密文的请求详细信息；不要假定此错误证明未创建任何内容。 |

### 组存在和状态错误

| 条件 | HTTP和标识符 | 标题或确切来源信息 | 有序故障排除和所有者 |
| --- | --- | --- | --- |
| 详细信息读取时缺少组 | 400; `OBJECT_DOESNT_EXIST` | `Object doesn't exist`；源信息可以包含请求的ID | &#x200B;1. **开发人员：**&#x200B;检查准确的ID、区域主机和帐户。 2. **管理员：**&#x200B;在&#x200B;**用户>用户组**&#x200B;中找到组及其状态。 3. **集成管理员：**&#x200B;检查帐户授权（如果组存在于其他位置）；不要将其他帐户的ID重新解释为可访问。 |
| PUT或组DELETE上缺少组 | 400； `OBJECT_DOESNT_EXIST`，也可用作错误ID | `Object doesn't exist`; `UserGroup Id provided is invalid` | &#x200B;1. **开发人员：**&#x200B;验证路径组ID是否具有允许的读取。 2. **管理员：**&#x200B;在&#x200B;**用户>用户组**&#x200B;中确认组已被删除或被替换。 3. **开发人员：**&#x200B;使用正确的现有目标；不要对未确认的ID重试突变。 |
| 成员资格写入中缺少组 | 400； `OBJECT_DOESNT_EXIST`，也可用作错误ID | `Object doesn't exist`; `UserGroup id incorrect` | &#x200B;1. **开发人员：**&#x200B;单独确认组ID，并保持用户标识符与其不同。 2. **管理员：**&#x200B;检查&#x200B;**用户>用户组**。 3. **集成管理员：**&#x200B;确认目标帐户，如果ID在其他上下文中有效；学习者令牌无法授予管理员成员资格访问权限。 |
| 子组列表缺少父级/父级无效 | 400; `BAD_REQUEST` | `Bad request. Check url, params and headers`; `Invalid userGroupId` | &#x200B;1. **开发人员：**&#x200B;提供父组的ID，而不是用户ID。 2. **管理员：**&#x200B;确认&#x200B;**用户>用户组**&#x200B;中的父合成和预期合成。 3. **开发人员：**&#x200B;重试干净的子组读取；没有子级的现有父级可以合法返回空列表。 |
| 已删除组 | 400； `ERROR_GENERIC`与`errorId=DELETED_USERGROUP` | `Error`; `UserGroup is in Deleted state` | &#x200B;1. **开发人员：**&#x200B;停止变异，并读取组的当前状态。 2. **管理员：**&#x200B;查看组是否被有意删除，并根据需要选择已批准的活动受众。 3. **开发人员：**&#x200B;不重复组DELETE或创建`state=Active`还原正文；此处未发布还原API。 |
| 组是只读的 | 400； `ERROR_GENERIC`与`errorId=READ_ONLY_USERGROUP` | `Error`; `UserGroup is read only` | &#x200B;1. **开发人员：**&#x200B;确认`readOnly`并停止突变。 2. **管理员：**&#x200B;检查&#x200B;**用户>用户组**&#x200B;并使用可编辑的自定义组或支持的上游属性工作流。 3. **开发人员：**&#x200B;不发送`readOnly=false`或要求作者覆盖组所有权。 |
| 元数据更新或删除不支持组类型 | 400; `BAD_REQUEST` | `Only user groups of type HIGHER can be updated or deleted` | &#x200B;1. **开发人员：**&#x200B;将此视为受支持的自定义组限制，而不是可写字段。 2. **管理员：**&#x200B;在&#x200B;**用户>用户组**&#x200B;中选择正确的可编辑自定义组。 3. **开发人员：**&#x200B;不发送未记录的类型/条件更改来转换组。 |
| PUT包含非null `data`，包括空数组 | 400; `BAD_REQUEST` | `User addition or removal is not allowed in update. Use the dedicated add/remove users endpoints.` | &#x200B;1. **开发人员：**&#x200B;从PUT正文中删除`data`，并仅保留受支持的元数据字段。 2. **管理员：**&#x200B;确认实际意图是名称/说明更改还是直接成员资格更改。 3. **开发人员：**&#x200B;将相应的专用会员资格请求与自己的检查和确认结合使用。 |
| PUT供应为空`name` | 400; `BAD_REQUEST` | `name cannot be blank when provided` | &#x200B;1. **开发人员：**&#x200B;提供一个非空名称，或者仅在更改描述时省略它。 2. **管理员：**&#x200B;确认&#x200B;**用户>用户组**&#x200B;中批准的组名。 3. **开发人员：**&#x200B;在更正后的请求后读取存储的结果。 |
| 无法成功返回更新的组 | 400； `ERROR_GENERIC`用于特定失败 | `Error`; `Failed to update user group` | &#x200B;1. **开发人员：**&#x200B;在重试之前读取当前组详细信息。 2. **管理员：**&#x200B;检查组的当前名称、说明、状态和任何竞争性更改。 3. **集成管理员：**&#x200B;协调对未解决差异的支持，该差异与已标记密文的请求不一致；不要假定返回的错误已撤消每个更改。 |

### 成员资格错误

| 条件 | HTTP和标识符 | 标题或确切来源信息 | 有序故障排除和所有者 |
| --- | --- | --- | --- |
| 成员`data`列表为空 | 400； `MISSING_PARAM`与`errorId=EMPTY_USER_IDS` | `Missing Param`; `UserIds empty` | &#x200B;1. **开发人员：**&#x200B;至少提供一个有效的用户标识符。 2. **管理员：**&#x200B;确认&#x200B;**用户>用户组**&#x200B;中的预期用户和直接成员资格操作。 3. **开发人员：**&#x200B;不使用空数组作为清除组的请求。 |
| 同步添加包括已直接包括的用户 | 400; `INVALID_EXISTENT_USERIDS` | `User Id already Exists`；源信息可以列出ID | &#x200B;1. **开发人员：**&#x200B;检查早期完成的请求、重复的批处理或不明确的超时。 2. **管理员：**&#x200B;检查&#x200B;**用户>用户组**&#x200B;中的直接包含项，而不仅仅是有效计数。 3. **开发人员：**&#x200B;协调所需的结果并仅发送必要的新增内容。 |
| 添加包含已删除的用户 | 400; `INVALID_UNPORCESSABLE_USER` | `Deleted Users can not be processed.`；源信息可以列出ID | &#x200B;1. **开发人员：**&#x200B;从计划的添加中删除被拒绝的ID。 2. **管理员：**&#x200B;检查&#x200B;**用户**&#x200B;中每个用户的状态，如果需要合法重新激活，请遵循批准的生命周期过程。 3. **开发人员：**&#x200B;仅在确认资格后重试；作者无法覆盖已删除用户的检查。 |
| 同步删除以不在直接包含范围内的用户为目标 | 400; `USERS_NOT_EXIST_IN_GROUP` | `Users do not belong to the Usergroup`；源信息可以列出ID | &#x200B;1. **开发人员：**&#x200B;将请求的ID与预期的直接移除以及任何早期的成功请求进行比较。 2. **管理员：**&#x200B;检查&#x200B;**用户>用户组**&#x200B;中包含的组和排除项；可能会继承有效成员。 3. **管理员/开发人员：**&#x200B;使用合适的受支持规则更改或已更正的直接删除请求；不要重复删除继承的成员资格。 |
| 同步删除操作会将仅用于直接操作的组留空 | 400； `PARAM_NOT_AS_EXPECTED`与`errorId=USERGROUP_CANNOT_BE_EMPTY` | `Param not as expected`; `Group should have atleast one user` | &#x200B;1. **开发人员：**&#x200B;停止并检查预期的最终直接用户/包含的组。 2. **管理员：**&#x200B;保留批准的非空受众，或者如果不再需要组，请查看单独的组删除工作流程。 3. **开发人员：**&#x200B;不添加虚拟生产成员，或假定异步路由放弃最终状态限制。 |
| 有效的成员资格不同于成功的直接包含更改 | 可能是204/200成功，不一定是API错误 | 包含组规则、排除项或稍后未确认的结果可以解释这种差异 | &#x200B;1. **开发人员：**&#x200B;通过完全支持的成员资格读取（而不仅仅是`userCount`）验证准确的用户身份。 2. **管理员：**&#x200B;检查&#x200B;**用户>用户组**&#x200B;中的直接包含、包含的组和排除项。 3. **开发人员：**&#x200B;协调预期的基于规则的受众；不要盲目地覆盖不相关的标准或重复写入。 |

### 异步请求验证错误

即时验证失败与稍后的Webhook结果不同。 对于不明确的传输或提交失败，不要假定没有排队任何内容。

| 条件 | HTTP和标识符 | 标题或确切来源信息 | 有序故障排除和所有者 |
| --- | --- | --- | --- |
| 异步标识符数组太大 | 400； `BAD_REQUEST`，可能为`errorId=BAD_REQUEST` | `Bad request. Check url, params and headers`; `Model size exceeded` | &#x200B;1. **开发人员：**&#x200B;拆分为最多20个不同用户ID的批。 2. **开发人员：**&#x200B;为每个计划的批处理提供其自己的相关记录并保留组/操作上下文。 3.没有管理员或作者组设置会增加记录的请求大小；**集成管理员**&#x200B;协调服务限制问题。 |
| 元数据条目过多 | 400； `BAD_REQUEST`，可能为`errorId=BAD_REQUEST` | `Metadata counts exceeded` | &#x200B;1. **开发人员：**&#x200B;将元数据减少到最多50个条目，包括关联密钥。 2. **开发人员：**&#x200B;仅保留匹配回电所需的简洁非敏感字符串。 3.不需要更改组或作者UI；**集成管理员**&#x200B;仅在小型有效请求失败时才会检查特定于帐户的服务问题。 |
| 元数据组合键/值长度过大 | 400； `BAD_REQUEST`，可能为`errorId=BAD_REQUEST` | `Metadata size exceeded` | &#x200B;1. **开发人员：**&#x200B;将所有键和值长度的总和最多减少1,000个字符，并具有余量。 2. **开发人员：**&#x200B;将大型源记录存储在您自己的系统中，并发送简短引用。 3.不要将凭据放入元数据中；管理员或作者UI更改不会修复过大负载。 |
| 元数据具有null/不受支持的值，或者不保留预期类型 | 可以返回400，以不支持的形式被忽略，或者被规范化 | 对于每个标识符形状问题，都不保证会提供唯一的错误元数据 | &#x200B;1. **开发人员：**&#x200B;发送具有非null字符串值和非空白字符串`event_id`的对象（如果提供）。 2. **开发人员：**&#x200B;比较立即返回的ID和附带的请求，而不是假定逐字节的JSON保留。 3.组UI更改未修复数据形状；**集成管理员**&#x200B;仅针对单独的传递问题检查回调配置。 |
| 提交失败或超时 | 特定API失败可以是400； `ERROR_INTERNAL` | `An internal error occurred`; `Failed to call API` | &#x200B;1. **开发人员：**&#x200B;保留预期的关联ID，并检查结果或成员资格更改是否已存在。 2. **集成管理员：**&#x200B;检查侦听器/服务连接，并使用密文详细信息协调支持。 3. **开发人员：**&#x200B;仅在协调不确定结果后决定重试；内部一词本身不表示HTTP 500或安全重复。 |

共享正文、用户ID和组状态错误也适用于这两种异步方法。 验证名称和错误可能会出现在大小检查之前，因此大型格式错误的批处理不需要先失败并显示大小消息。

### 异步完成失败

这些是接受后报告的完成问题。 它们不是原始请求的HTTP状态。 失败的完成将`data.status`报告为`FAILURE`，标识符在`data.error.errorCode`中，文本在`data.error.description`中（请参阅[精确回调密钥](#exact-callback-keys)）。 处理实际状态和返回的详细信息。

| 完成问题 | 可能的标识符/消息 | 有序故障排除和所有者 |
| --- | --- | --- |
| 处理期间组不可用 | `USER_GROUP_NOT_FOUND` / `User group not found` | &#x200B;1. **开发人员：**&#x200B;将完成情况与存储的组/动作批处理相匹配。 2. **管理员：**&#x200B;检查&#x200B;**用户>用户组**&#x200B;中的组是否已删除或目标是否错误。 3. **开发人员：**&#x200B;在重新提交之前选择已批准的现有目标；不要自动替换其他组。 |
| 已删除组 | `USER_GROUP_DELETED` / `User group is deleted` | &#x200B;1. **开发人员：**&#x200B;停止失败批处理的相关操作。 2. **管理员：**&#x200B;确认预期的组生命周期，并在必要时选择已批准的活动受众。 3. **开发人员：**&#x200B;不要重试写入已删除的组或发明还原正文。 |
| 组在处理过程中是只读的 | `USER_GROUP_READ_ONLY` / `User group is read only` | &#x200B;1. **开发人员：**&#x200B;记录失败，但不将提交视为成功。 2. **管理员：**&#x200B;检查&#x200B;**用户>用户组**&#x200B;中的组，并选择支持的可编辑受众。 3. **开发人员：**&#x200B;仅在目标合适后重新提交；作者无法授予可编辑性。 |
| 删除操作将留下仅供直接访问的空组 | `GROUP_CANNOT_BE_EMPTY` / `Group cannot be empty` | &#x200B;1. **开发人员：**&#x200B;协调最终预期的用户和包含的组。 2. **管理员：**&#x200B;批准非空受众或单独的组删除决定。 3. **开发人员：**&#x200B;修改计划的操作；不要依赖接受来绕过最终状态检查。 |
| 更新未完成 | `UPDATE_FAILED` / `Update failed` | &#x200B;1. **开发人员：**&#x200B;保留请求和实际结果，并检查当前成员资格。 2. **管理员：**&#x200B;检查组和任何并发编辑。 3. **集成管理员：**&#x200B;在结果不清晰时协调支持；仅在协调后重试。 |
| 处理错误 | `INTERNAL_ERROR`；随附的详细信息可能会有所不同 | &#x200B;1. **开发人员：**&#x200B;记录实际状态/详细信息，并在重复请求之前检查当前成员资格。 2. **集成管理员：**&#x200B;使用密文数据向支持人员检查回电和服务问题。 3. **管理员：**&#x200B;确认组状态和目标受众；不要仅为了防止技术故障而更改不相关的组规则。 |
| 找不到完成回调或关联 | 未建立已完成结果 | &#x200B;1. **开发人员：**&#x200B;检查每个事件保存的立即`event_id`、事件名称、帐户和回调记录。 2. **集成管理员：**&#x200B;检查&#x200B;**Webhook**、触发器选择、激活状态、身份验证、目标URL和&#x200B;**测试Webhook**。 3. **管理员/开发人员：**&#x200B;在重试之前确认成员资格并协调未知结果；连接测试不是批处理结果。 |

### 服务、下游和网关错误

| 条件 | HTTP和消息处理 | 有序故障排除和所有者 |
| --- | --- | --- |
| 其他内部或下游请求错误 | 某些API层`ERROR_INTERNAL`/`ERROR_OTHER`失败为400次，错误为`An internal error occurred`；确切的下游转换可能会有所不同 | &#x200B;1. **开发人员：**&#x200B;在重复写入之前，检查实际状态/标题，保留预期的操作，并读回状态。 2. **管理员：**&#x200B;检查相关组/用户状态以及是否正在运行其他已批准的帐户进程。 3. **集成管理员：**&#x200B;在有效的最小请求继续失败时协调支持；提供密文后的详细信息，而不是包含个人信息的令牌或诊断。 |
| 限制 | 网关可以返回429；该系列的操作特定的错误信封未得到承诺 | &#x200B;1. **开发人员：**&#x200B;在提供时遵循Retry-After，减少并发性，并使用限制回退进行适当的重试。 2. **集成管理员：**&#x200B;查看聚合应用程序流量和已发布的每操作速率。 3. **开发人员：**&#x200B;在重试前协调不确定的写入；没有组或作者UI设置会移除速率限制。 |
| 在列出的API错误之外的网关、方法、媒体类型或上游服务状态 | 网关可以返回403、404、405、406、415、5xx或其他主体 | &#x200B;1. **开发人员：**&#x200B;验证主机、方法、路径、标头和请求标识符，而不记录密码。 2. **集成管理员：**&#x200B;调查授权、网关策略或实际响应所指示的服务可用性。 3. **管理员/作者：**&#x200B;仅在错误识别该资源时才检查组或内容配置；不要将UI编辑用作通用修复。 |
| HTTP 200，出现部分/空结果或警告 | Inspect `data`、请求与返回的ID、后续和`meta.errors`（如果存在） | &#x200B;1. **开发人员：**&#x200B;不假定返回了每个请求的ID或字段；协调完整的响应。 2. **管理员：**&#x200B;在相应的UI中单独确认预期的组/用户/目录。 3. **开发人员：**&#x200B;仅重复必要的授权读取或升级可重现的差异；空列表不能证明输入有效或没有帐户数据。 |

## 重要使用说明

- **请慎重选择有效角色。** 学习者只能通过一个支持的学习者操作列出自己的组。 管理员访问权限不会将仅学习者公告过滤器设为管理员参数。
- **单独处理直接和有效的会员资格。** 用户可以通过包含的组出现，而排除可能影响最终受众。 直接添加/删除主体不是完整的条件编辑器。
- **不要将响应模型用作写主体。** 创建和PUT使用平面名称/描述字段；成员资格使用用户标识符数组包装。 组ID不是用户ID。
- **不要从请求限制推断最大组大小。** 100个用户的创建限制、20个用户的异步批处理大小、10-ID查找上限和读取页面大小有不同的用途。
- **将已知ID查找与筛选器分开。** 可以使用`ids`绕过筛选器；请求组合不是可靠的数据选择或授权规则。
- **检查实际到达的响应。** 创建的组使用201；三个同步无内容操作使用204；异步提交使用200和`event_id`。 对于无内容响应，不需要JSON资源。
- **错误标题不是HTTP类。** 具有内部错误标题的多个API层失败为HTTP 400。 一些缺失对象也返回400，而不是404。
- **此处不存在包含图形。** 缺少关系不能证明缺少成员。 使用支持的单独读取，而不是发明的包含路径或通用资源多元化。
- **不要将搜索变成唯一性保证。** 读取选定组详细信息并确认其适用性。 本指南不保证名称完全匹配的语义和重名策略。
- **光标是临时延续上下文。** 不要将其保留为持久同步检查点。 组列表不是删除/更改源或原子快照。
- **小心使用异步关联。** 保留`event_id`并关联每个回调事件。 不要假定重复使用调用方值可防止重复提交或时间戳表明处理截止日期。
- **协调对同一组的更改。** 避免应用程序无法协调的未跟踪重叠写入或UI和API编辑的混合。 这些操作不会记录客户端并发令牌或多请求事务。
- **单独检查下游学习访问权限。** 组成员资格、目录共享、目录启用、推荐、培训发布和注册是不同的配置。
- **在集成中保留安全边界。** Protect组ID、成员数据、令牌、回调身份验证和日志。 选定的响应字段或筛选器不是权限边界。

## 构建常见工作流程

### 创建自定义受众并确认它

1. **管理员：**&#x200B;批准受众，然后选择帐户中符合条件的初始用户。 检查相应的自定义组是否不存在。
2. **开发人员：**&#x200B;使用授权的`admin:write`令牌提交平面创建正文，其中具有1到100个不同的ACTIVE用户ID。
3. 记录201响应的组ID并使用`admin:read`读取组详细信息。
4. 确认存储的元数据和有效成员。 如果描述被忽略/为空，请检查存储的回退而不是假定它仍然不存在。
5. 通过支持的会员资格工作流程进一步添加直接用户，确认每个请求或批。 不要假定初始组和后续写入只是一笔事务。
6. **管理员：**&#x200B;单独配置任何所需的目录共享、推荐、分配或其他相关工作流。

### 协调外部受众

1. **开发人员：**&#x200B;定义哪个系统拥有预期的直接用户列表。 不要假定每个有效成员都是您的集成应删除的直接成员。
2. **管理员：**&#x200B;检查基于组的包含项和排除项，并同意它们与外部系统的受众交互的方式。
3. 按照所有页面，以适当的权限读取必要的帐户/用户/组数据。 将外部标识映射到实际的ALM数字用户ID。
4. 将拟直接添加物与直接移除物分开。 在更改任何内容之前，请检查用户资格、组可编辑性和最终非空要求。
5. 对批准的交互式流使用较小的同步请求，或者使用单独的关联记录提交最多20个用户的异步批。
6. 独立跟踪故障。 在处理之后确认最终有效的会员资格，而不是从提交的计数推断。
7. 向管理员调查意外继承或排除的成员资格。 不要覆盖不相关的条件或使用保存的搜索光标作为下一个同步起点。

### 更改组名而不更改成员资格

1. **管理员：**&#x200B;确认确切的可编辑自定义组和批准的新名称/描述。
2. **开发人员：**&#x200B;读取当前组，然后发送仅包含预期支持的平面字段的PUT。 完全忽略`data`。
3. 检查返回的组ID并再次阅读详细信息。 确认存储的值，而不是仅依赖200状态。
4. 保持直接成员资格、包含的组、排除项和组生命周期不变。 空说明不是记录的clear操作。

### 调查学习者缺少的目录或推荐

1. **开发人员：**&#x200B;确认学习者令牌，并使用学习者自己的ID阅读会员资格。 请勿为他人使用共享的学习者令牌。
2. **管理员：**&#x200B;检查&#x200B;**用户>用户组**&#x200B;中的学习者和有效会员资格，包括包括排除项和排除项。
3. 对于目录访问，请检查&#x200B;**“目录”>“所选目录”>“内部共享”**、目标组和目录启用。 仅组结果不授予目录访问权限。
4. 对于推荐，请检查&#x200B;**公告**、推荐受众、出版物/日程安排和组名称显示设置。 “仅用于发布公告”过滤器并非包含所有公告受众。
5. **作者或内容拥有管理员：**&#x200B;仅在下游问题识别内容时检查培训的发布/可用性。 内容所有权不授予组编辑权限。
6. 重新测试相应的学习者视图。 不要仅为了解决无效令牌、不正确的用户ID或不支持的查询而更改组成员资格。

### 淘汰集成管理的受众

1. **开发人员：**&#x200B;停止对预期组的新自动写入，并在生命周期更改之前协调未完成的异步批处理。
2. **管理员：**&#x200B;查看目录、推荐、分配和报告依赖项，并决定是否应删除该组。
3. 读取组详细信息，以确认目标是可编辑的自定义组，且尚未被删除。
4. 提交受支持的组DELETE（无正文），并在没有JSON分析的情况下将204视为成功。
5. 通过授权读取确认组状态，并更新您自己的记录。 不要假定用户记录已被删除、先前的注册已撤销或存在还原终结点。
6. 如果结果不确定，请在重试之前检查状态。 重复删除可能会返回“已删除的组”错误。

## 准备启动

使用测试帐户和一组经过批准的测试记录。 本指南中的示例ID不是真正的测试夹具。

| 检查 | 所有者 | 完成标准 |
| --- | --- | --- |
| 更正区域和授权 | 集成管理员/开发人员 | 授权主机和API主机与帐户匹配；令牌受保护 |
| 学习者/管理员分离 | 开发人员 | 学习者自助阅读适用于登录用户；不提供不受支持的学习者操作 |
| 读取请求 | 开发人员/管理员 | 帐户列表、详细信息、搜索、子组和用户组将被解释为其自己的资源形状 |
| 分页和过滤器 | 开发人员 | 普通偏移和搜索光标流将单独处理；ID查找不依赖过滤器；已处理学习者公告异常 |
| 扁平创建主体 | 开发人员/管理员 | 创建测试自定义组时，将记录符合条件的初始用户、返回ID并确认存储值 |
| PUT行为 | 开发人员/管理员 | 名称/描述被读回；成员资格数据不被发送；空值/空值不被用作清算保证 |
| 同步成员资格 | 开发人员/管理员 | 确认添加/删除结果，包括已直接、继承、排除和最后用户的案例 |
| 异步提交 | 开发人员 | 每个批处理均在用户/元数据限制范围内，并与其自己的组/操作/相关记录一起存储 |
| 异步完成 | 集成管理员/开发人员 | 实际添加和删除回调已匹配、状态已处理并确认预期会员资格 |
| 未知的结果和重复 | 开发人员 | 超时、反复回电、缺失结果和不明确的写入不会导致盲目的重新提交 |
| 错误演示 | 开发人员 | 应用程序接受各种错误信封，保留有用的标题/ID，并且不公开诊断或个人数据 |
| 组删除 | 管理员/开发人员 | 批准的测试删除不会返回任何内容，并且会与用户生命周期或注册分开确认 |
| 相关工作流 | 管理员/作者（如果适用） | 目录共享、公告和内容先决条件会单独检查 |
| 交通控制 | 集成管理员/开发人员 | 系统会遵守已发布的操作速率和观察到的服务响应，而无需假定不限数量的未列出端点 |

在生产更改之前，记录谁拥有组规则、哪个系统拥有直接成员资格、谁可以批准删除，以及团队将如何解决具有未知结果的已提交批。 这些操作不建立多请求原子性、一次准确交付、完成时间保证或无限批量/导出容量。

## 常见问题解答

**学习者是否可以创建或修改自己的组？**
此标记中的任何操作均不提供此功能。 学习者操作为已验证学习者自己的ID的`GET /users/{userId}/userGroups`。 创建、元数据更新、成员资格更改、组删除、帐户列表、详细信息、搜索和子组读取是管理员在此处执行的操作。

**管理员访问权限是否包括学习者公告过滤器？**
不是作为已发布的管理员参数发布的。 `filter.announcedGroupsOnly`仅供学习者使用，其含义特定于符合条件的推荐公告。 请勿将其添加到期望获得学习者视图的管理员请求中。

**能否创建一个空组，或仅使用名称创建一个组？**
不是通过此创建操作。 发送非空白名称和1-100个不同的ACTIVE SAME-account用户。 管理员UI完整的基于规则的创建工作流程与此处显示的有限公共机构不同。

**组是否限制为100个成员？**
100个用户的限制适用于初始创建请求。 它不会建立永久的最大组大小。 异步请求限制是每批单独处理20个用户，此处未指定同步成员资格上限。

**当引用显示200时，为什么创建返回201？**
创建使用201已创建。 处理其返回的组资源并记录实际组ID。 同步组删除和直接成员添加/删除使用204，而不使用正文，即使引用的通用成功条目显示为200也是如此。

**是否应将创建或PUT正文放在data.attributes中？**
数字 使用平面`name`、`description`以及用于创建的初始`data`标识符数组，如相应部分所示。 PUT拒绝非null `data`。 响应资源模型不是请求模板。

**DELETE是否始终意味着没有身体？**
数字 组删除没有正文，但同步和异步成员资格DELETE操作需要其`data`数组正文。 确认您的HTTP客户端和代理保留它。

**是否可以使用include来检索组成员或子组？**
此系列中不存在支持的包含路径。 为有效成员使用单独的直接子组读取或相关的管理员用户API。 忽略的包含不是成功的扩展，仍会影响常规页面大小验证。

**为什么删除用户会将其留在有效组中？**
该API删除直接包含，而不是通过其他包含组删除基于规则的路径，并且不创建排除。 管理员必须检查包含和排除规则。 重复直接删除不能替代该规则更改。

**为什么上次用户删除被拒绝？**
操作不能离开没有任何用户的仅直接组。 可以先接受异步删除，稍后再使此最终状态条件失效。 请让管理员批准相应的非空受众群体或单独的组删除决定。

**异步event_id能否证明用户已更改？**
数字 它确认提交。 等待匹配的添加/删除完成事件，检查其状态，并在需要时确认所需成员资格。 它不是作业API ID或记录的幂等密钥。

**提供的元数据是否会恢复原样？**
使用简明的非空字符串值。 其他值可以规范化为字符串，ALM可以添加或生成相关ID。 比较返回的标识符和实际回传的请求，而不是假定任意JSON往返等价。

**是否可以保存搜索光标并将其用于下一次每日同步？**
不要将游标视为持久同步检查点。 它属于其请求序列，不建立完整的更改或删除订阅源。 启动刷新扫描，并按资源标识协调结果，以便稍后进行同步。

**空200列表是否证明用户、目录或组ID有效？**
数字 空列表行为或部分列表行为与缺少单个资源行为不同。 单独确认目标资源。 缺少组详细信息可返回400 `OBJECT_DOESNT_EXIST`，而管理员用户的 — 组请求对未知数字用户可返回空列表。

**是否保证nameStartsWith执行精确的前缀匹配？**
参数名称和引用的名称 — 包含措辞不会建立完全匹配的语义。 测试应用程序所需的搜索行为，检查返回的名称，并使用所选组的ID了解详细信息。 请勿将搜索用作确切的唯一性检查。

**作者能否修复只读组或OAuth错误？**
作者不会覆盖组权限或OAuth授权。 管理员拥有组/用户配置，集成管理员拥有应用程序授权和Webhook设置。 仅在与内容相关的先决条件时，才让作者参与内容特定的先决条件。

## 其他资源

| 资源 | 将其用于 |
| --- | --- |
| [US Swagger API引用](https://learningmanager.adobe.com/docs/primeapi/v2/) | 选择角色并检查美国帐户的操作 |
| [欧盟Swagger API引用](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | 欧盟账户的地区参考输入点 |
| [APAC Swagger API引用](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | APAC帐户的区域参考输入点 |
| [法国Swagger API引用](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | 法国客户的区域参考入口点 |
| [Adobe Learning Manager Developer Manual](https://experienceleague.adobe.com/zh-hans/docs/learning-manager/using/integration/developer-manual) | OAuth应用程序注册和常规v2 API概念 |
| [Adobe Learning Manager中的用户组](https://experienceleague.adobe.com/zh-hans/docs/learning-manager/using/admin/user-management/user-group) | 管理员组设置、包含/排除规则、编辑、成员和删除 |
| [目录](https://experienceleague.adobe.com/zh-hans/docs/learning-manager/using/admin/catalogs) | 目录配置、启用和组共享 |
| [公告](https://experienceleague.adobe.com/zh-hans/docs/learning-manager/using/admin/announcements) | 推荐受众和发布/日程安排 |
| [用户组成员资格的异步公共API](https://experienceleague.adobe.com/zh-hans/docs/learning-manager/using/api-changes/api-changes-alm#asynchronous-public-apis-for-user-group-membership) | 公共异步请求和相关指导 |
| [用于添加和删除用户组成员资格的Webhook](https://experienceleague.adobe.com/zh-hans/docs/learning-manager/using/integration/webhooks/webhooks#webhooks-for-adding-and-removing-user-group-membership) | 完成事件、回调示例和集成管理员设置 |

使用帐户分配的区域主机处理授权和API请求。 在共享请求URL、卷曲、响应或Webhook记录之前，将令牌和个人信息标记为密文。 在生产使用之前使用批准的测试记录测试更改。
