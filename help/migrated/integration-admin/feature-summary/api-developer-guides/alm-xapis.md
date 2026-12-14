---
title: Adobe Learning Manager xAPI — 开发人员指南
description: 使用Adobe Learning Manager连接外部学习体验、模块完成和学习记录。
product: Adobe Learning Manager
api_version: xAPI 1.0.3
endpoint_count: 18
http_methods:
  - GET
  - POST
  - PUT
  - DELETE
source-git-commit: 3c6d3dec8801036d695bd80f9d862fbc79213b65
workflow-type: tm+mt
source-wordcount: '19706'
ht-degree: 2%
---

# Adobe Learning Manager xAPI

**区域请求URL：**&#x200B;本指南中的请求示例使用美国地区。 确认您帐户的区域，并使用相应的区域请求URL。 这些示例是在美国地区账户中测试的，没有在其他地区单独测试。

**适用于本指南中每个操作的限制**

- **访问令牌被拒绝。** 具有无效、过期或作用域不足访问令牌的请求在到达记录存储之前被具有HTTP 401和标题`Execution Error`的授权服务拒绝。
- **请求过多。** 超过该限制的请求被拒绝，HTTP为429，正文为`{"message":"429 Too many requests"}`。 响应包括`Retry-After` （等待的秒数）、`x-rate-limit` （配置的速率）和`x-burst` （配置的突发）。 强制执行率由Adobe Learning Manager配置，并且可能因帐户、应用程序或用户而异。 等待`Retry-After`，然后使用较低的并发性更慢地重试。

将外部学习体验引入Adobe Learning Manager (ALM)。 使用xAPI语句记录学习者执行的操作、捕获结果并将符合条件的外部活动与ALM模块进度关联。 检索要报告的学习记录，通过“状态”保存学习者/活动简历数据，并通过“客服专员配置文件”和“活动配置文件API”存储应用程序文档。

本指南按此顺序涵盖18项操作： **语句、代理、活动、状态、代理配置文件、活动配置文件、关于**。 它分别说明了学习者和管理员访问权限、实际请求主体、标识符发现、响应导航和故障排除。

**开始之前：**&#x200B;请使用测试帐户和正确的xAPI OAuth权限。 将所有示例电子邮件、ID、UUID和活动IRI替换为授权的测试值。 格式良好的示例不会授权呼叫者或创建学习者注册。

## 目录

1. [目的和资源图](#purpose-and-resource-map)
2. [快速参考和角色列表](#quick-reference-and-role-matrix)
3. [设置xAPI模块和测试课程](#set-up-an-xapi-module-and-test-course)
4. [身份验证、区域和请求标头](#authentication-regions-and-request-headers)
5. [标识符、负载、分页和限制](#identifiers-payloads-pagination-and-limits)
6. [完成负载和JSON字段引用](#completion-payload-and-json-field-reference)
7. [声明](#statement)
8. [代理](#agents)
9. [活动](#activity)
10. [状态](#state)
11. [客服专员配置文件](#agent-profile)
12. [活动配置文件](#activity-profile)
13. [关于](#about)
14. [响应导航并提供支持](#response-navigation-and-include-support)
15. [错误和故障排除](#errors-and-troubleshooting)
16. [常见工作流程和启动检查](#common-workflows-and-launch-checks)
17. [常见问题解答](#faq)
18. [其他资源](#additional-resources)

## 目的和资源图

### xAPI的功能

体验API（通常称为&#x200B;**xAPI**）将学习体验描述为&#x200B;**演员、动词和对象**：学习者完成了模块、回答了问题或练习了某个过程。 可选结果记录完成、通过或失败、分数、持续时间和响应。 上下文和扩展添加了对您的学习应用程序和报告工具有用的详细信息。

**学习记录存储(LRS)**&#x200B;接受和检索这些语句。 ALM具有集成的LRS，可从外部xAPI活动提供程序接收语句。 ALM播放器不记录来自ALM中托管内容的xAPI语句；请使用外部xAPI活动提供程序向LRS发送语句。 它支持xAPI 1.0.3。 不要假定对xAPI 1.0.3的支持也会建立对xAPI 2.0、特定xAPI配置文件或cmi5启动工作流程的支持。

请参阅[xAPI.com](https://xapi.com/)及其[开发人员概述](https://xapi.com/developer-overview/)，了解更全面的标准。 使用本指南中针对ALM的权限、标识符和完成规则处理ALM请求。

### 在哪里有所帮助

- 将外部培训平台、评估或模拟器连接到ALM xAPI模块。
- 捕获比单独捕获完成标记更详细的结果，包括应答数据和花费的时间。
- 使用注册UUID跨多个语句关联体验。
- 检索已批准报告或数据仓库工作流的学习记录。
- 存储代理的应用程序首选项或活动的共享元数据，而无需将这些文档视为ALM课程配置。

记录LRS中的体验和更新ALM模块相关，但结果不同。 如果无法解析语句的学习者、模块IRI、课程或课程实例，则无需更改课程进度即可存储语句。 课程完成情况仍取决于配置的课程要求。

### 资源术语表

| 资源 | 含义 | 标识 |
| --- | --- | --- |
| 声明 | 经历记录。 现有语句不是通过PATCH编辑的。 | 语句UUID。 |
| 代理 | 在ALM学习者声明中呈现的人员。 | 使用`mbox`中注册的电子邮件，前缀`mailto:`。 |
| 人员 | 来自GET/agent的组合信息响应。 | 标识值出现在数组中，如`mbox`。 |
| 动词 | 发生的情况，例如已完成或已回答。 | `verb.id`中的词汇IRI。 |
| 活动 | 体验或学习活动。 | `object.id`或`activityId`中的IRI。 |
| 活动定义 | 关于活动的可读且结构化的详细信息。 | 活动的一部分，而不是新的ALM课程。 |
| 州文档 | 代理和活动的应用程序恢复/书签/应答数据（可选）。 | 独特状态UUID；正文架构属于应用程序。 |
| 客服专员配置文件 | 与代理关联的应用程序文档。 | 新的配置文件UUID和代理查询值。 |
| 活动配置文件 | 用于活动的应用程序文档。 | 新的配置文件UUID和活动IRI。 |
| 注册 | 特定体验或尝试的关联标识符。 | UUID；不是ALM复合注册ID。 |
| ALM学习对象、实例、注册、模块资源 | 用于连接学习结果的ALM课程和学习者作业。 | 单独的v2 ID；请勿将其替换为“活动IRI”。 |

## 快速参考和角色列表

以下路径是相对于xAPI API参考（您的帐户）中显示的LRS基路径。 对于美国引用，基是`https://captivateprimelrs.adobe.com/api/xapi`。 请参阅[区域和标题](#authentication-regions-and-request-headers)。

OAuth范围是应用程序授权，而不是帐户角色。 在UI中保留Admin不会将`admin:xapi`添加到令牌，而选择API引用中的角色不会更改现有令牌。 请勿将“管理员访问权限”视为学习者访问权限的通用超集。

| 设置 | 操作 | 学习者权限和边界 | 管理员权限和边界 |
| --- | --- | --- | --- |
| 声明 | `POST https://captivateprimelrs.adobe.com/api/xapi/statements` | `learner:xapi`；操作者必须是调用方。 | `admin:xapi`；操作者必须是帐户中的注册用户。 |
| 声明 | `PUT https://captivateprimelrs.adobe.com/api/xapi/statements` | `learner:xapi`；操作者必须是调用方。 | `admin:xapi`；操作者必须是帐户中的注册用户。 |
| 声明 | `GET https://captivateprimelrs.adobe.com/api/xapi/statements` | `learner:xapi`；与调用方相关的集合；单个读取也会验证学习者身份。 失效语句读取受到限制。 | `admin:xapi`；帐户记录，具有支持的筛选器。 |
| 代理 | `GET https://captivateprimelrs.adobe.com/api/xapi/agents` | `learner:xapi`；注册帐户代理查找。 这不是不受限制的公共目录。 | `admin:xapi`；注册帐户代理查找。 |
| 活动 | `GET https://captivateprimelrs.adobe.com/api/xapi/activities` | `learner:xapi`；IRI存储的帐户活动。 | `admin:xapi`；IRI存储的帐户活动。 |
| 状态 | `GET https://captivateprimelrs.adobe.com/api/xapi/activities/state` | `learner:xapi`；提供的代理必须是调用方；请通过正确的应用程序映射选择UUID。 | `admin:xapi`；符合条件的帐户代理；应用单个UUID关联警告。 |
| 状态 | `PUT https://captivateprimelrs.adobe.com/api/xapi/activities/state` | `learner:xapi`；提供的代理必须是调用方；新状态UUID。 | `admin:xapi`；符合条件的帐户代理；新状态UUID。 |
| 状态 | `POST https://captivateprimelrs.adobe.com/api/xapi/activities/state` | `learner:xapi`；提供的代理必须是调用方；创建/更新所选文档。 | `admin:xapi`；符合条件的帐户代理；创建/更新所选文档。 |
| 状态 | `DELETE https://captivateprimelrs.adobe.com/api/xapi/activities/state` | `learner:xapi`；提供的代理必须是调用方；显式文档/集合批准。 | `admin:xapi`；符合条件的帐户代理；明确的文档/集合批准。 |
| 客服专员配置文件 | `GET https://captivateprimelrs.adobe.com/api/xapi/agents/profile` | `learner:xapi`；提供的代理必须是调用方。 | `admin:xapi`；提供的代理必须在帐户中注册。 |
| 客服专员配置文件 | `PUT https://captivateprimelrs.adobe.com/api/xapi/agents/profile` | `learner:xapi`；提供的代理必须是调用方。 | `admin:xapi`；提供的代理必须在帐户中注册。 |
| 客服专员配置文件 | `POST https://captivateprimelrs.adobe.com/api/xapi/agents/profile` | `learner:xapi`；提供的代理必须是调用方。 | `admin:xapi`；提供的代理必须在帐户中注册。 |
| 客服专员配置文件 | `DELETE https://captivateprimelrs.adobe.com/api/xapi/agents/profile` | `learner:xapi`；提供的代理必须是调用方。 | `admin:xapi`；提供的代理必须在帐户中注册。 |
| 活动配置文件 | `GET https://captivateprimelrs.adobe.com/api/xapi/activities/profile` | `learner:xapi`；帐户范围的活动文档。 | `admin:xapi`；帐户范围的活动文档。 |
| 活动配置文件 | `PUT https://captivateprimelrs.adobe.com/api/xapi/activities/profile` | `learner:xapi`；帐户范围的活动文档。 | `admin:xapi`；帐户范围的活动文档。 |
| 活动配置文件 | `POST https://captivateprimelrs.adobe.com/api/xapi/activities/profile` | `learner:xapi`；帐户范围的活动文档。 | `admin:xapi`；帐户范围的活动文档。 |
| 活动配置文件 | `DELETE https://captivateprimelrs.adobe.com/api/xapi/activities/profile` | `learner:xapi`；帐户范围的活动文档。 | `admin:xapi`；帐户范围的活动文档。 |
| 关于 | `GET https://captivateprimelrs.adobe.com/api/xapi/about` | 版本发现；无特定于学习者的数据。 | 版本发现；无管理员特定的数据。 |

**所有18个操作的速率：**&#x200B;此处未建立每操作每分钟固定请求数。 使用限制请求卷，在返回时执行`429`和`Retry-After`，并咨询ALM支持部门有关适用于您的帐户的限制。 请不要使用没有规定费率的呼叫来允许无限次呼叫。 同样的规则适用于每个端点部分。

**针对两个角色都包含：**&#x200B;这些xAPI操作不提供v2相关资源`include`功能。 [响应导航](#response-navigation-and-include-support)解释了正确的原始JSON形状和单独的v2发现演练。

## 设置xAPI模块和测试课程

以下模块/课程步骤支持链接的学习成果工作流程。 对于独立的恢复数据存储，请使用[准备状态工作流](#prepare-a-state-workflow)；课程发布或注册并非仅针对该文档存储的先决条件。

### 集成管理员：注册并授权应用程序

1. 以集成管理员身份登录并打开&#x200B;**应用程序>注册**。
2. 注册应用程序及其允许的重定向域。
3. 启用预期的&#x200B;**学习者角色xAPI读写权限**&#x200B;和/或&#x200B;**管理员角色xAPI读写权限**&#x200B;权限。 仅提供应用程序所需的内容。
4. 保存应用程序。 在受信任的集成环境中保留客户端密钥。
5. 针对帐户区域对所需的`learner:xapi`或`admin:xapi`授权完成授权。 分别生成和验证每个有效的角色令牌。
6. 如果集成还通过v2查找用户、课程资源或注册，请授予相应的`learner:read`或`admin:read`权限。 xAPI授权不会自动授予v2读取，v2读取授权不会自动授予xAPI访问权限。

仅更改申请权限不能代替获得预期的批准权限。 不能假定刷新令牌会添加缺少的作用域。

### 作者：创建活动模块

1. 打开课程创作工作流程并添加&#x200B;**活动模块**。
2. 在&#x200B;**类型**&#x200B;中，选择&#x200B;**基于xAPI的模块**。
3. 输入外部平台将作为`object.id`发送的活动IRI，或让ALM生成IRI。
4. 返回“活动模块”页面，并准确复制保存的IRI。 保持外部平台和ALM模块配置的同步。
5. 通过正常创作工作流程Publish该模块和课程。

IRI标识一个逻辑活动，并且对于相关的模块配置必须是唯一的。 不要将IRI重复用于不相关的模块。 共享帐户和循环认证工作流程可以生成不同的IRI；发现当前目标而不是保留旧值。

### 管理员：准备学习者和课程实例

1. 在&#x200B;**“用户”>“内部”**&#x200B;或&#x200B;**“用户”>“外部”**&#x200B;中，确认学习者已注册并且符合目标帐户的条件。
2. 打开课程并确认其发布状态和预期实例。
3. 通过正常注册工作流程在该实例中注册测试学习者。
4. 确认xAPI模块为目标模块，并检查其他必修模块、先决条件、截止日期和完成要求。
5. 如果涉及多个注册或课程实例，请在提交完成之前明确确定预期注册。 仅自定义注册UUID不会选择ALM课程实例。 查看[课程中多个注册的6.11名学习者](#learners-with-more-than-one-enrollment-in-a-course)。

### 连接外部活动提供程序

为活动提供商提供正确的LRS端点、批准的授权机制、已注册的学习者身份和模块活动IRI。 活动IRI是一个标识符；它不必是打开培训的相同URL。 请勿将持有者令牌放入活动IRI、文档正文、扩展或共享屏幕截图中。

对于简单的映射模块测试，请在替换其邮箱和活动IRI之后使用[完成负载](#complete-an-alm-xapi-module)。 读回返回的语句，然后在ALM中确认模块结果。 HTTP成功确认请求处理，而不是确认每个课程要求都已满足。

### 下载xAPI报告

**管理员：**&#x200B;打开&#x200B;**报告> Excel报告> xAPI活动报告**。 使用可用的报告控件生成和下载报告，然后检查相关的学习者、活动和报告期。 该报告独立于学习者成绩单和原始语句GET响应。

**集成管理员：** FTP和Box连接器工作流可以为已批准的下游集成生成或安排&#x200B;**xAPI活动报告**。 通过连接器配置目标和计划，而不是通过此系列中未记录的终结点。

可选`result.response`、描述性元数据和自定义扩展在检索的语句中仍然很有用，即使这些语句没有呈现为专用转录文本列。 不要承诺每个自定义键都会成为单独的ALM UI或报表列。

有关产品设置和报告工作流程，请参阅Learning Manager中的[xAPI](https://experienceleague.adobe.com/zh-hans/docs/learning-manager/using/admin/xapi)。

## 身份验证、区域和请求标头

### 打开您的帐户区域的参考

| 帐户区域 | xAPI Swagger API参考 | 用于支持发现的v2 Swagger API参考 |
| --- | --- | --- |
| 美国 | [US xAPI引用](https://learningmanager.adobe.com/docs/primeapi/xapi/) | [US v2引用](https://learningmanager.adobe.com/docs/primeapi/v2/) |
| 欧盟 | [欧盟xAPI引用](https://learningmanagereu.adobe.com/docs/primeapi/xapi/) | [EU v2引用](https://learningmanagereu.adobe.com/docs/primeapi/v2/) |
| 亚太地区 | [APAC xAPI引用](https://learningmanagerapac.adobe.com/docs/primeapi/xapi/) | [APAC v2引用](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) |
| 法国 | [法国xAPI引用](https://learningmanagerfr.adobe.com/docs/primeapi/xapi/) | [法国v2引用](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) |

使用帐户分配的区域ALM主机进行登录和OAuth授权。 将该区域xAPI引用&#x200B;**显示的** LRS请求主机用于xAPI操作。 ALM授权主机和LRS请求主机可以不同。 不要将这些xAPI路径附加到`/primeapi/v2`，也不要通过编辑美国主机名推断EU或APAC LRS主机名。

### Swagger API参考中的测试

1. 打开您帐户区域的xAPI参考。 如有必要，请使用API选择器选择&#x200B;**xAPI**。
2. 在&#x200B;**选择角色**&#x200B;中，为您正在测试的操作选择&#x200B;**学习者**&#x200B;或&#x200B;**管理员**。
3. 选择&#x200B;**授权**&#x200B;并授权匹配的帐户和xAPI范围。 选择器会更改显示的角色上下文，但不会升级令牌。
4. 展开所需的集合和操作。 输入终结点所需的确切标题、查询值和请求正文。
5. 选择&#x200B;**试用！**。 检查&#x200B;**请求URL**、生成的&#x200B;**卷边**、响应状态、响应标头和响应正文。 生成的Curl可用于检查已发送的内容；本指南不需要命令行请求。
6. 在共享任何这些详细信息之前，请删除令牌、个人信息和受保护的URL。

**试用！ 发送真实请求。** 使用测试帐户进行语句写入、配置文件更新和删除。 如果测试表单中没有可选查询字段，请使用具有此处记录的参数的HTTP API工具；不要为仅查询GET创建JSON请求正文。

### 标准标头

对于受保护的xAPI操作：

```http
Authorization: Bearer <access-token>
X-Experience-API-Version: 1.0.3
Accept: application/json
```

对于JSON-body编写，请同时发送：

```http
Content-Type: application/json
```

对于JSON配置文件和状态示例，使用准确的`application/json`媒体类型。 添加字符集后缀会更改文档合并处理，并可能导致不兼容媒体类型失败。 对于检索到的配置文件或状态文档，请使用其返回的`Content-Type`来选择解析器。 对于使用`attachments=true`请求的语句，请处理`multipart/mixed`响应，而不是假定整个响应为JSON。

对于具有`If-Match`或`If-None-Match`的配置文件请求，如果浏览器阻止跨域印前检查，请使用受信任的后端或HTTP API客户端。 LRS跨源策略可以在端点收到请求之前拒绝这些条件标头。 请勿删除所需的并发条件来绕过浏览器限制。

可以在没有角色令牌或请求版本标头的情况下调用About操作。 它仅报告版本功能；其成功并不验证受保护端点所需的授权。

针对每个受保护的请求发送`X-Experience-API-Version`。 根据标头是否存在，传送该请求，然后检查其值。 省略标头的经过身份验证的请求被处理为旧请求：对于语句、活动和代理，请求它返回没有正文的HTTP 400，因此缺少标头很容易被误认为是令牌或参数问题。

### 隐私和安全更改

- 对已注册、登录的学习者工作流程使用单独的学习者授权。 请勿将共享的学习者令牌作为匿名数据馈送发布。
- 将管理授权保留在受信任的后端，并在您自己的应用程序中强制执行权限检查。
- 报表、回复、个人资料文档、姓名、电子邮件和附件可以包含个人或敏感信息。 仅收集批准的详细信息。
- 对真正的新事件使用新的语句UUID，并在检查或重试该事件时重用其原始UUID。
- 超时后，请勿使用新UUID重试学习事件：第二个事件可添加持续时间或再次更新等级。
- 对每个独立状态、客服专员配置文件和活动配置文件文档使用全新的、独特的UUID。 在活动和注册中将状态UUID分开，并在应用程序中强制执行文档映射。 不要将调用方提供的Agent/activity值用作重复使用的UUID的唯一隔离机制。
- 在自定义扩展和文档中保留令牌和机密应用程序配置。

## 标识符、负载、分页和限制

### 每个标识符的来源

| 输入或筛选 | 从何处获取 | 使用和替换规则 |
| --- | --- | --- |
| `statementId`或语句`id` | 由POST/statements返回的UUID数组；来自GET/statements的`statements[].id`；或用于PUT的新的应用程序生成的UUID。 | 保留返回的UUID。 对于PUT，可选正文`id`必须与查询UUID匹配。 |
| `voidedStatementId` | 在作废之前获取的原始语句UUID，或作废的StatementRef的`object.id`。 | 这是已失效的原始ID，不是新失效语句的ID。 使用此筛选器的学习者阅读受限。 |
| `agent`, `actor.mbox` | v2GET/user或授权管理员GET/users/{id}；使用`data.attributes.email`。 GET/客服专员提供合并的个人信息。 | 使用`mailto:`给注册的电子邮件添加前缀，并将代理作为字符串JSON发送以进行`agent`查询。 GET/客服专员不会创建ALM学习者或分配新的用户ID。 |
| `activity`，`activityId`，活动`object.id` | 已保存的作者活动模块IRI；正确的相关v2资源`attributes.location`；或现有statement/activities /activities响应中的GETID。 | 准确复制当前IRI。 `activity`是语句筛选器名称；`activityId`由Activity和Activity Profile端点使用。 |
| `verb`, `verb.id` | 所选的xAPI词汇，如ADL已完成的IRI或现有的`statements[].verb.id`。 | 在这七组中没有谓词列表终结点。 保留词汇IRI及其含义。 |
| 代理/活动`profileId` | 创建文档时有一个新的应用程序生成的UUID；然后GET相关配置文件终结点（不含`profileId`）以列出存储的UUID。 | 没有配置文件UUID颁发终结点。 为单独的文档保留单独的UUID，并仅重复使用要更新的文档的UUID。 |
| `stateId` | 为一个状态文档生成新的应用程序UUID；GET/activities/state，不用stateId列出与存储的UUID匹配的列表。 | 无状态ID颁发终结点。 为每个独立的文档保留不同的UUID和正确的帐户/代理/活动/注册映射。 |
| `registration`, `context.registration` | 由活动提供程序分配的注册UUID，或从以前检索的语句中分配的`context.registration`。 | 此系列中没有注册创建终结点。 为要关联的体验保留一个UUID。 请勿替换ALM注册ID。 |
| ALM课程ID | v2GET/learningObjects或授权的课程详细信息阅读。 | 仅用于支持设置，例如`course:70001`。 这不是xAPI活动IRI。 |
| ALM课程实例ID | `instances`关系或在课程详细信息读取中包括的实例。 | 选择所需实例。 其公共ID不是注册UUID。 |
| ALM注册ID | 学习者：v2GET/注册。 管理员： v2GET/users/{id}/enrollments。 | 使用相应的特定于角色的注册终结点。 请勿拆分复合注册ID来制造xAPI标识。 |
| 模块/资源Id | 课程实例`loResources`与v2中每个模块`resources`的关系。 | 请使用它来查找正确的模块及其IRI；不要将该复合ID用作xAPI对象ID。 |
| 上下文活动ID和自定义扩展键 | 已批准的活动提供方词汇、检索语句中的现有上下文或组织控制的命名空间。 | 这些集合中的任何端点都不会发出自定义词汇IRI。 扩展键是IRI，而不是ALM对象ID。 |
| 附件`fileUrl`，`length`，`sha2` | 您批准的证据存储、确切的文件字节长度和这些字节的散列。 | 此处的终结点均不生成有效的附件元数据。 在文件更改时一起替换所有值。 |

[v2发现演练](#discover-the-module-iri-through-v2)显示精确的`data`、`attributes`、`relationships`和`included`导航。 那些支持读操作需要他们自己的v2范围。

### 查询值和正文系列

xAPI使用Raw语句和文档JSON，而不是v2 `data.type.attributes`信封。 GET和DELETE示例为&#x200B;**仅查询：无正文**。 POST/statements接受一个Statement对象或数组。 PUT/statements接受一个Statement对象。 配置文件PUT/POST和状态PUT/POST接受应用程序文档本身，而不是强制的`content`包装。 使用根JSON对象获得精确的JSON文档示例；允许使用嵌套数组。 在这七组作用域中没有PATCH操作。

例如，`agent`查询的逻辑值为：

```json
{
  "mbox": "mailto:xyzuser@example.com",
  "objectType": "Agent"
}
```

将完整的JSON值放在查询字符串中时，对其URL编码一次。 在JSON中将布尔值保留为`true`/`false`，将数值保留为数字；不要引用它们。 使用负载定义数组的数组，包括`attachments`和`contextActivities.parent`、`grouping`、`category`和`other`。

### 语句分页和排序

| 参数或行为 | 规则 |
| --- | --- |
| `limit` | 有效缺省值为5。 缺失、零或负值使用默认值；发送正有界值用于可预知的分页。 此处未建立普遍正极大值。 |
| `offset` | 默认值为0。 非正值从0开始。 建议按照返回的`more` URL重建下一个查询。 |
| `ascending` | 默认值为`false`：存储时间降序。 `true`请求按存储时间升序排列。 |
| `since` | 选择在提供时间戳之后严格存储的语句。 |
| `until` | 选择存储在所提供时间戳处或之前的语句。 |
| `more` | 包含基于偏移的参数的延续URL；如果未提供延续，则可能缺少延续URL。 一个整页仍然可以后跟一个空页。 |
| 存储时间相等 | 对于具有相同存储时间的记录，不要假定稳定的辅助排序。 |
| 光标，排序，包括 | 不要将`page[cursor]`、`page[limit]`、`page[offset]`、`sort`或`include`添加到xAPI语句GET。 它们不是此终结点参数语法。 |

`more` URL不是持久的同步检查点。 在转发授权之前，根据为您的帐户区域批准的端点验证其HTTPS主机、公共路径和查询参数。 续集可以使用与API参考不同的AdobeLRS主机名。 如果主机名未被批准用于集成，请保留已知HTTPS LRS终结点，并将经过验证的分页查询应用于同一`https://captivateprimelrs.adobe.com/api/xapi/statements`路径；不要将令牌发送到未经验证的原点。 保留所有返回的滤镜和更新的偏移。

对于增量提取，请使用经过批准的有界存储时间窗口，保留用于重复数据消除的语句UUID，遵循每个经过验证的延续，并考虑延迟可见性和等时记录。 不要将学习事件`timestamp`用作LRS存储时间筛选器。

配置文件和状态ID列表没有公开的页面大小、偏移、光标或排序参数。 其可选的`since`筛选文档更新时间。 状态列表选择还使用客服专员、活动和可选注册；忽略注册可能包括注册之间的匹配文档。 代理和活动详细信息读取不会按分页收集。

### 有效负载大小和批处理安全

此处未建立通用语句批处理计数、语句字节或配置文件字节最大值。 保持批量小且重点处理负载，然后遵循帐户指导并返回错误。 活动配置文件写入可以拒绝具有`403`的超大正文；不要对每个帐户或代理配置文件采用相同的数字阈值。

假设将处理每个项目，则不要发送新语句和以前存储的语句ID的混合批。 现有的可比较ID可以返回`204`，而不使用常规新ID数组。 在重试或异常响应之后验证预期的ID。 空POST数组可以返回带有`[]`的`200`，这不能证明发生了完成事件。

### 配置文件合并和并发规则

| 操作 | 行为 |
| --- | --- |
| 配置文件PUT，新UUID | 提供`If-None-Match: *`以供仅创建使用。 无条件的new-documentPUT失败。 |
| 配置文件PUT，现有UUID | 阅读该文档并在`If-Match`中重新使用其精确引用的ETag。 无条件更新冲突；过时的标签不符合前提条件。 |
| 配置文件PUT或POST，确切地是`application/json` | 浅合并顶级JSON密钥。 新值将覆盖相同的键；缺少顶级键将保留下来。 嵌套对象和数组在其顶级键处被替换，而不是递归合并。 |
| 个人资料PUT或POST，其他内容类型 | 原始内容替换而不是JSON合并规则。 在JSON和非JSON内容之间更改可能会失败。 |
| 配置文件POST | 不强制使用提供的`If-Match`或`If-None-Match`。 首选受保护更新的PUT。 |
| 配置文件DELETE | 不强制执行这些条件标头。 请在删除之前确认目标文档。 |
| 配置文件GET，缺少UUID | 成功的响应不能包含文档正文。 不要将空`200`视为已填充的JSON文档。 |

状态更新语义与配置文件语义是分开的：PUT创建新的状态UUID，如果已存在则发生冲突；POST创建/更新状态UUID。 不要将配置文件ETag更新条件应用于State。 有关其JSON合并和删除作用域，请参阅[状态](#state)。

## 完成负载和JSON字段引用

### 完成ALM xAPI模块

**方法和路径：** `POST https://captivateprimelrs.adobe.com/api/xapi/statements`在帐户LRS基础上。 **正文：**&#x200B;一个原始JSON语句。 **权限：** `learner:xapi`（已验证的学习者）或`admin:xapi`（已授权的相同帐户学习者工作流程）。

**先决条件：**&#x200B;已注册的学习者、目标课程实例中符合条件的注册以及已发布的xAPI活动模块，其保存的IRI完全等于`object.id`。 将`xyzuser@example.com`替换为已注册的学习者电子邮件，并将示例活动IRI替换为已保存的模块IRI。 不能保证您的帐户中存在这些示例值。

**准备粘贴的JSON：**

```json
{
  "verb": {
    "id": "http://adlnet.gov/expapi/verbs/completed"
  },
  "actor": {
    "mbox": "mailto:xyzuser@example.com",
    "objectType": "Agent"
  },
  "object": {
    "id": "https://app.externalPlatform.com/activity/66422d385d73557e2c85ce9c1111",
    "objectType": "Activity"
  },
  "result": {
    "score": {
      "max": 100,
      "min": 30,
      "raw": 70,
      "scaled": 0.77
    },
    "success": true,
    "completion": true
  }
}
```

该语句使用提供的分数值记录已完成的成功活动。 `result.completion`和`result.success`表示不同事实：已完成并通过。 分数本身不是完成说明。

**确认结果：**
1. 检查POST响应并保留返回的语句UUID。 正常的新语句响应是JSON UUID数组。
2. 使用/statements？statementId={returned-uuid}读取GET的UUID；检查操作器、活动IRI、结果、时间戳和存储时间。
3. 确认学习者/课程工作流程中的目标模块结果和课程实例。 其他必修模块可能会使课程保持未完成状态。
4. 让管理员生成相应期间的xAPI活动报告，并检查记录的体验。

### 完成示例中的每个键

| JSON路径 | 类型 | 示例值和用途 |
| --- | --- | --- |
| `verb` | 对象 | 包含动作。 |
| `verb.id` | IRI字符串 | 已完成ADL标识完成操作；不要将其替换为显示文本。 |
| `actor` | 对象 | 标识记录其经验的人员。 |
| `actor.mbox` | 字符串 | `mailto:xyzuser@example.com`；注册的ALM电子邮件，带有mailto前缀。 |
| `actor.objectType` | 字符串 | `Agent`；用于完成此模块的人员表示形式。 |
| `object` | 对象 | 已完成的学习活动。 |
| `object.id` | IRI字符串 | 保存的xAPI模块活动IRI，而不是课程ID、资源ID或注册ID。 |
| `object.objectType` | 字符串 | `Activity`；将其与Agent、StatementRef或SubStatement对象区分开。 |
| `result` | 对象 | 与本活动关联的测量结果。 |
| `result.score` | 对象 | 提供的计分值；它本身不标记完成。 |
| `result.score.max` | 编号 | 100是Raw评分等级的上限。 |
| `result.score.min` | 编号 | 30是raw积分尺度的下限。 这不是过关门槛。 |
| `result.score.raw` | 编号 | 70是已获得raw分数。 当有边界时，它必须位于边界内。 |
| `result.score.scaled` | 编号 | 0.77是单独提供的标准化分数。 允许的范围是–1到1；对于普通打分百分比，它表示77%。 ALM不从该请求中的三个原始分数值派生它。 |
| `result.success` | 布尔值 | `true`表示学习者已通过或达到了预期成功条件。 |
| `result.completion` | 布尔值 | `true`表示活动已完成。 |

**评分一致性：**&#x200B;此示例保留原始分数70和比例分数0.77。 仅当这些积分准确反映您的外部平台的评分策略时，才将这些积分一起发送。 如果目的仅为70%，请选择相应的缩放值0.70。 该API不会将`min: 30`重新解释为通行标记或为您计算比例分数。

### 添加描述性信息、上下文和自定义结果

以下示例保留相同的完成和评分值，并添加可选属性。 这是相同有效载荷设计的单独示例，而不是紧跟在第一个事件之后发布的第二个事件。 将其UUID和时间戳替换为实际事件的值，并仅使用与您的集成相关的可选字段。 退出服务器管理的`stored`，通常将`authority`排除在请求之外。

**方法和路径：** `POST https://captivateprimelrs.adobe.com/api/xapi/statements`。 **权限和模块先决条件：**&#x200B;与第6.1节相同。 自定义`example.com`扩展IRI可说明应用程序架构；请将其替换为您批准的词汇。 上下文活动IRI描述相关体验，并不创建或注册ALM课程。

**可供粘贴的扩展JSON：**

```json
{
  "id": "2b5581fa-413c-4f11-8ad8-fa604c408d16",
  "verb": {
    "id": "http://adlnet.gov/expapi/verbs/completed",
    "display": {
      "en-US": "completed"
    }
  },
  "actor": {
    "mbox": "mailto:xyzuser@example.com",
    "objectType": "Agent",
    "name": "Jordan Learner"
  },
  "object": {
    "id": "https://app.externalPlatform.com/activity/66422d385d73557e2c85ce9c1111",
    "objectType": "Activity",
    "definition": {
      "name": {
        "en-US": "Safe equipment operation"
      },
      "description": {
        "en-US": "Complete the external equipment safety module."
      },
      "type": "http://adlnet.gov/expapi/activities/lesson",
      "moreInfo": "https://example.com/module-guides/safe-operation",
      "extensions": {
        "https://example.com/xapi/extensions/module-category": "safety",
        "https://example.com/xapi/extensions/content-version": "2.0"
      }
    }
  },
  "result": {
    "score": {
      "max": 100,
      "min": 30,
      "raw": 70,
      "scaled": 0.77
    },
    "success": true,
    "completion": true,
    "duration": "PT12M30S",
    "extensions": {
      "https://example.com/xapi/extensions/attempt-number": 1,
      "https://example.com/xapi/extensions/competency-breakdown": {
        "procedure": 0.8,
        "judgement": 0.7
      },
      "https://example.com/xapi/extensions/feedback": "All required safety steps completed."
    }
  },
  "context": {
    "registration": "6a170993-6b78-4c77-9399-1f1a62a478ca",
    "platform": "External learning platform",
    "language": "en-US",
    "revision": "2.0",
    "contextActivities": {
      "parent": [
        {
          "id": "https://example.com/xapi/courses/equipment-safety",
          "objectType": "Activity"
        }
      ],
      "grouping": [
        {
          "id": "https://example.com/xapi/programs/onboarding",
          "objectType": "Activity"
        }
      ],
      "category": [
        {
          "id": "https://example.com/xapi/profiles/safety-training",
          "objectType": "Activity"
        }
      ],
      "other": [
        {
          "id": "https://example.com/xapi/campaigns/new-starter-training",
          "objectType": "Activity"
        }
      ]
    },
    "extensions": {
      "https://example.com/xapi/extensions/delivery-mode": "external-platform",
      "https://example.com/xapi/extensions/tags": [
        "onboarding",
        "safety"
      ]
    }
  },
  "timestamp": "2026-01-15T10:30:00.000Z",
  "version": "1.0.3"
}
```

**确认：**&#x200B;保留UUID并根据该ID读取确切的语句。 分别验证添加的元数据和预期的模块结果。 自定义扩展不会自动添加ALM UI列或创建新的分级规则。

### 可选顶级属性

| 属性 | 类型 | 用途和ALM使用 |
| --- | --- | --- |
| `id` | UUID字符串 | 客户端分配的语句标识，用于跟踪和重试。 在省略时，POST可以分配它。 PUT使用所需的查询UUID。 |
| `timestamp` | ISO日期 — 时间字符串 | 发生体验的时间。 使用带毫秒的UTC值，例如`2026-01-15T10:30:00.000Z`。 如果省略，则提供当前时间。 请使用事件时间，而不是人工登记日期。 |
| `stored` | 响应中的ISO日期时间字符串 | 当LRS存储记录时。 对于公共写入，ALM会提供此值；不要尝试倒填该值。 |
| `version` | 字符串 | xAPI语句版本；使用`1.0.3`。 如果忽略，则ALM提供其xAPI版本。 |
| `authority` | 代理或组 | 提交属性。 通常省略，并允许ALM填充经过身份验证的提交者/应用程序信息。 这并非模拟学习者或授予授权的方法。 |
| `attachments` | 附件元数据数组 | 与声明有关的证据。 请参阅附件字段表；文件引用不是ALM颁发的徽章或证书。 |
| `result` | 对象 | 对于一般学习记录可选。 包括ALM模块结果工作流的适当结果。 省略了completion、success和score属性，这些属性不会仅因语句DTO存在而变为false或0。 |
| `context` | 对象 | 将此事件连接到更广泛体验的可选信息。 |
| 任意顶级属性 | 不是支持的扩展位置 | 请勿添加`attributes`、`extensions`、`voided`或无关的自定义顶级属性。 将自定义数据放在定义的扩展位置下。 |

### 客服专员、动词和活动属性

| 属性 | 类型 | 目的和限制 |
| --- | --- | --- |
| `actor.name` | 字符串 | 可选的人可读名称。 它不会标识或重命名ALM用户。 |
| `actor.mbox` | 字符串 | 已为ALM学习者语句注册邮箱标识。 请使用一种受支持的身份，而不是相互竞争的标识符。 |
| `actor.objectType` | 字符串 | 请在完成示例中使用`Agent`。 组不能代替映射的学习者完成。 |
| `verb.id` | IRI字符串 | 动作稳定的词汇标识。 |
| `verb.display` | 语言地图 | 可选的本地化操作文本，例如`{"en-US":"completed"}`。 |
| `object.id` | IRI字符串 | 稳定的活动标识。 在更新模块时，复制保存的ALM模块IRI。 |
| `object.objectType` | 字符串 | `Activity`作为完成示例。 如果对活动形状对象省略，则使用活动形式。 |
| `object.definition` | 对象 | 有关该逻辑活动的可选描述性/交互数据。 |
| `object.definition.name` | 语言地图 | 本地化活动标题。 不重命名ALM课程。 |
| `object.definition.description` | 语言地图 | 本地化活动描述。 |
| `object.definition.type` | IRI字符串 | 词汇活动类型，例如课程、评估或cmi.interaction；不是ALM课程类型参数。 |
| `object.definition.moreInfo` | URL字符串 | 一个人类可读的信息位置，与“活动”标识符分开。 |
| `object.definition.extensions` | IRI-keyed JSON对象 | 自定义活动定义元数据。 |
| `object.definition.interactionType` | 字符串 | 问题/互动记录的互动类别。 使用下面描述的匹配的受支持交互值。 |
| `object.definition.correctResponsesPattern` | 字符串数组 | 交互的响应模式。 在提供正确响应模式时包括交互类型。 |
| `object.definition.choices` | 组件数组 | 选择选项用于选择或排序交互。 |
| `object.definition.scale` | 组件数组 | 链接交互的缩放选项。 |
| `object.definition.source` | 组件数组 | 用于匹配交互的源组件。 |
| `object.definition.target` | 组件数组 | 用于匹配交互的目标组件。 |
| `object.definition.steps` | 组件数组 | 性能交互的步骤。 |
| 组件`id` | 字符串 | 由标识符提供者定义的本地选择/缩放/步长。 它不是语句UUID或ALM用户ID。 |
| 组件`description` | 语言地图 | 交互组件本地化描述。 |
| 语言映射键，如`en-US` | 语言标记 | 语言标识符。 每个值都是一个字符串；语言映射不是裸文本值。 |

对于ALM学习者语句和代理配置文件操作，请使用已注册的`mbox`标识。 操作者仅支持`mbox`：从常规xAPI示例复制的`account`、`openid`或`mbox_sha1sum`标识被拒绝，HTTP为400且正文为空。 邮箱必须属于同一帐户中的活动用户，并且学习者令牌必须使用学习者自己的邮箱。 服务器填充的授权机构或人员模型可以具有不同的身份形状。

用于xAPI交互定义的交互值包括`true-false`、`choice`、`fill-in`、`long-fill-in`、`matching`、`performance`、`sequencing`、`likert`、`numeric`和`other`。 使响应编码和组件数组与选定的交互保持一致。 问题级记录本身并不完成ALM模块，其IRI标识了整个培训。

### 结果属性和学习效果

| 属性 | 类型 | 目的和行为 |
| --- | --- | --- |
| `result.completion` | 布尔值 | 映射的活动/模块的完成状态。 不要从分数推断出来。 |
| `result.success` | 布尔值 | 成功/通过状态，与完成分开。 |
| `result.score.scaled` | 编号 | 规范化分数；必须介于–1和1之间。 为普通百分比结果提供非负分数。 |
| `result.score.raw` | 编号 | 在提供商量表上获得得分。 |
| `result.score.min` | 编号 | 原始等级下限，不是传递阈值。 |
| `result.score.max` | 编号 | Raw比例上界。 将max保持为最小值或大于最小值，并将raw值保留在提供的范围内。 |
| `result.response` | 字符串 | 学习者回答或活动特定的响应。 这丰富了记录；它不是自动的ALM测验问题配置终结点。 |
| `result.duration` | ISO持续时间字符串 | 已用时间，例如`PT12M30S`用12分30秒。 对于映射模块结果，可将持续时间添加到累计学习时间。 |
| `result.extensions` | IRI-keyed JSON对象 | 自定义结果数据。 ALM识别的分级扩展可能会与您自己的描述性扩展产生不同的效果。 |

模块学习时间使用过去的时间（小时/分/秒），而不是日历月份或年。 请勿使用分数对进度进行编码，也不要以不限定的数字形式发送持续时间，也不要为了检查完成情况而在新UUID下重播事件。

ALM先解析学习者、课程、模块和课程实例，然后再应用模块结果。 匹配的结果可标记学习开始时间、更新提供的完成/成功/分数值、添加持续时间以及触发完成检查。 仍然可以有其他课程要求。 请勿承诺存储的结果等同于已完成的课程。

**决定模块进度的内容。** 语句的`verb`不用于更新模块进度。 任何其`object.id`与模块的活动IRI匹配且带有`result`的语句都可为已解析的学习者和课程实例更新该模块：

- `result.completion: true`将模块标记为完成，并将语句`timestamp`记录为完成日期。 后面带有`result.completion: false`的语句将替换存储的完成状态，因此，对于学习者已经完成的模块，除非您打算更改，否则不要发送`completion: false`。
- `result.success`和`result.score`值将替换以前语句中存储的值。 `result.duration`已添加到累积时间中。
- 尚未启动的模块的第一个带有`result`的语句将语句`timestamp`记录为开始日期。

**如何选择课程实例。** 当您发送它时，ALM在`object.definition.extensions`中使用`courseInstanceId`扩展（一个IRI以`/object/extensions/courseInstanceId`结尾；请请求ALM支持人员为您的环境获取准确的IRI）。 否则，ALM将使用学习者唯一的课程注册信息。 如果学习者没有注册或拥有多个注册，则ALM无法选择实例。 请求仍然以正常响应成功并存储语句，但模块结果&#x200B;**未**&#x200B;更新。 如果学习者在课程中有多个注册，包括通过多个注册创建的其他注册，请始终发送`courseInstanceId`扩展。 查看[课程中多个注册的6.11名学习者](#learners-with-more-than-one-enrollment-in-a-course)。

### 上下文属性

| 属性 | 类型 | 目的和限制 |
| --- | --- | --- |
| `context.registration` | UUID字符串 | 将相关语句关联为一次体验或尝试。 它不是ALM注册ID或自动实例切换。 |
| `context.instructor` | 代理或组 | 讲师上下文。 操作者验证也适用于此身份：管理员可以使用符合条件的同一帐户代理；学习者不得使用此字段来提交未经授权的代理身份。 |
| `context.team` | 组 | 团队上下文；成员仍受支持的身份和权限检查的约束。 如果未测试预期工作流程，请不要在基线学习者完成示例中引入组标识。 |
| `context.contextActivities` | 对象 | 使用下面四个阵列进行活动关联。 |
| `context.contextActivities.parent` | 活动数组 | 直接包含活动，如包含本课程的外部课程。 |
| `context.contextActivities.grouping` | 活动数组 | 更广泛的协会，如计划或组织学习分组。 |
| `context.contextActivities.category` | 活动数组 | 描述语句惯例的类别/配置文件词汇；不是ALM用户配置文件文档。 |
| `context.contextActivities.other` | 活动数组 | 前面类别未表示的其他活动关联。 |
| 上下文活动`id`和`objectType` | IRI字符串和字符串 | 在`object`中使用的活动标识字段相同；这些示例使用`objectType: Activity`。 |
| `context.revision` | 字符串 | 有经验内容的修订。 它不会更改ALM模块版本。 |
| `context.platform` | 字符串 | 发生该体验的平台。 |
| `context.language` | 语言标记字符串 | 体验的语言，例如`en-US`。 此操作不会更改学习者UI首选项。 |
| `context.statement` | StatementRef对象 | 对另一相关语句的引用；使用其实际UUID和`objectType: StatementRef`。 |
| `context.extensions` | IRI-keyed JSON对象 | 此体验的自定义环境。 |

如果包含`revision`或`platform`，则语句对象必须是Activity。 不要将它们添加到需要相同行为的Agent、Group、StatementRef或SubStatement对象中。

### 扩展：选择正确的位置和稳定键

| 位置 | 将其用于 | 扩展有效负载中的示例 |
| --- | --- | --- |
| `object.definition.extensions` | 逻辑活动/内容的属性。 | `.../module-category` = `safety`; `.../content-version` = `2.0`. |
| `context.extensions` | 这种特定经历的情况。 | `.../delivery-mode` = `external-platform`； `.../tags` =载入/安全字符串数组。 |
| `result.extensions` | 可衡量的结果或反馈。 | `.../attempt-number` = 1；`.../competency-breakdown` =数值对象；`.../feedback` =反馈字符串。 |

每个扩展键都必须是一个完整的IRI。 首选您的组织拥有或有权使用的现有词汇或命名空间。 跨语句保持每个键的相同含义和JSON值形状。 值可以是字符串、数字、布尔值、数组或对象；ALM不要求每个扩展值都为字符串。

competency-breakdown值内的`procedure`和`judgement`键是应用程序定义的指标名称，每个指标名称都有一个数值。 他们不是ALM技能ID，也不授予ALM技能。 `tags`值是字符串数组，而不是逗号分隔的字符串。 这些自定义密钥示例均不提供令牌、更改角色、创建注册或覆盖课程策略。

ALM可以识别模块进度和注释的指定结果扩展。 它们的IRI必须是为您的环境配置且经过批准的ALM标识符。 不要从主机名猜测这些IRI，或将以`progress`或`comment`结尾的任意自定义密钥视为ALM分级指令。 上述`example.com`键是描述性自定义数据。

通过读取确切的存储语句并检查其位置、IRI键、值类型和值来确认添加的扩展名。 不要假定自定义键是受支持的语句GET筛选器或专用报告列。

### 多态语句对象和归因

| `object.objectType` | 关键字段 | 含义和ALM注意事项 |
| --- | --- | --- |
| `Activity` | `id`，可选`definition` | 映射模块完成表单。 |
| `Agent` | `mbox`，可选`name` | 关于一个人的体验。 支持的客服专员身份检查仍然适用；它不是用于完成模块的活动表单。 |
| `Group` | 组标识和成员 | 常规xAPI模型。 请勿将其替换为完成单个ALM学习者，或承担不受限制的组工作流程支持。 |
| `StatementRef` | `id` UUID | 对存储语句的引用，包括失效语句的目标。 |
| `SubStatement` | `actor`，`verb`，`object`，可选的结果/上下文/时间戳 | 嵌入式语句。 它不能包含另一个SubStatement作为其对象，并且它没有独立的LRS UUID。 |

`authority`响应可以是代表应用程序和已验证提交者的代理或组。 对于组，`member`是数组；成员可以包含具有`homePage`和`name`的应用程序`account`。 这些是属性值，而不是凭据或新颁发的ALM帐户ID。 在假定每个权限都是仅限电子邮件的代理之前，先读取对象类型。

### 附件属性

| 属性 | 类型 | 目的和要求 |
| --- | --- | --- |
| `attachments` | 阵列 | 一个或多个元数据对象，而不是二进制文件字节。 |
| `attachments[].usageType` | IRI字符串 | 为什么声明包含附件。 必需。 |
| `attachments[].display` | 语言地图 | 人类可读的附件名称。 必需。 |
| `attachments[].description` | 语言地图 | 可选的完整说明。 |
| `attachments[].contentType` | MIME字符串 | 真实的文件媒体类型。 必需。 |
| `attachments[].length` | 整数 | 实际的非零字节长度。 这些示例/工作流程所需。 |
| `attachments[].sha2` | 哈希字符串 | 实际附件字节的哈希。 必需；绝不要为实际上载创建虚拟哈希。 |
| `attachments[].fileUrl` | URL字符串 | 未将文件作为多部分内容提供时用于检索的批准位置。 |
| 复合`X-Experience-API-Hash` | 标头值 | 将提供的附件部分与其元数据哈希相匹配。 |

完成示例有意省略附件，因此它们不依赖于不可用的文件、虚假哈希或示例证据URL。 如果添加附件，请提供其实际需要的元数据以及支持的多部分请求中的文件内容或相应的文件引用。 ALM多部分附件处理不是通用的多语句二进制批处理接口。 使用单个语句进行多部分上传，并在检索过程中验证上传的字节数和散列。

在集成日志中保留原始附件元数据、哈希、字节长度和文件URL。 ALM语句GET响应可以忽略`attachments`元数据数组，包括来自`attachments=true`多部分响应的JSON部分。 上载的内容仍可在具有内容标题和匹配哈希的单独的多部分部分中返回。 仅`fileUrl`引用不表示ALM下载或镜像该文件；不要仅因为接受该引用而期望额外的文件内容部分。

有关进一步的字段设计指导，请参阅[语句101](https://xapi.com/statements-101/)、[结果](https://xapi.com/blog/deep-dive-result/)、[上下文](https://xapi.com/blog/deep-dive-context/)、[扩展](https://xapi.com/blog/deep-dive-extensions/)和[附件](https://xapi.com/blog/deep-dive-attachments/)。

### 课程中有多个注册的学习者

学习者可以在同一课程中持有多个注册：小注册，如果课程允许多个注册，则在其他情况下可持有更多注册。 学习对象开发人员指南的多注册部分描述了这些注册的创建方式。 ALM会将模块结果应用于一个课程实例，因此此类学习者的声明必须确定目标实例。

**ALM如何选择实例。** 对于来自外部活动提供程序的语句，ALM按以下顺序解析实例：

1. **扩展`courseInstanceId`。** 如果`object.definition.extensions`包含`courseInstanceId`扩展，则ALM使用其值作为实例。 该值是数字实例ID（例如`81401`），而不是公共ID `course:70001_81401`。
2. **学习者已注册该课程。** 如果不进行扩展，ALM会查看学习者课程的所有注册：任意州的小学注册和每次额外注册，包括已完成注册。 仅在只有一个注册时才使用该实例。
3. **实例特定的模块IRI。** 如果模块的“活动IRI”属于某个特定课程实例，而不是整个模块，则当前两个步骤未提供实例时，ALM可以从IRI中获取实例。 询问作者或管理员您的模块IRI是否为特定于实例的；不要依赖此步骤。
4. **无实例。** 如果所有步骤都没有提供实例，则ALM不会更新模块结果。 请求仍返回成功响应，并存储语句。

`context.registration`不参与此选择。

| 学习者课程注册 | `courseInstanceId`扩展 | 模块结果 |
| --- | --- | --- |
| 只注册一次 | 未发送 | 应用于该注册的实例 |
| 初级注册和一个或多个附加注册 | 未发送 | 不应用，除非模块IRI特定于实例 |
| 任何数字 | 已发送 | 已应用于扩展中的实例。 发送学习者注册的实例 |
| 无 | 未发送 | 未应用。 学习者必须完成注册 |

**要发送的内容。**

- 对于允许多次注册的课程，即使学习者今天只有一个注册，在每次完成或进度语句时都发送`courseInstanceId`扩展。 以后添加附加注册会更改语句在没有扩展时的解析方式：它们会停止更新模块。
- 使用学习者注册实例的数字ID。 从预期注册的`data.relationships.loInstance.data.id`中读取它（例如`course:70001_81401`），并在下划线后保留数字。 学习者列表仅返回`includeMultiInstanceEnrollments=true`的额外注册。 您也可以使用`include=instances`从课程详细信息中读取实例ID，如[发现模块IRI到v2](#discover-the-module-iri-through-v2)所示。
- 请咨询ALM支持以获得适用于您的环境的确切扩展IRI。 它在`/object/extensions/courseInstanceId`结束。

**示例。** 扩展位于`object`的活动定义中。 使用ALM支持提供的确切IRI替换扩展库，并使用帐户中的值替换邮箱、活动IRI和实例ID。

```json
{
  "verb": {
    "id": "http://adlnet.gov/expapi/verbs/completed"
  },
  "actor": {
    "mbox": "mailto:xyzuser@example.com",
    "objectType": "Agent"
  },
  "object": {
    "id": "https://app.externalPlatform.com/activity/66422d385d73557e2c85ce9c1111",
    "objectType": "Activity",
    "definition": {
      "extensions": {
        "https://REPLACE-WITH-BASE-FROM-ALM-SUPPORT/object/extensions/courseInstanceId": 81401
      }
    }
  },
  "result": {
    "success": true,
    "completion": true
  }
}
```

**确认结果。**

1. 使用`GET /statements?statementId={returned-uuid}`读取返回的语句UUID。
2. 使用自己的注册ID `include=loResourceGrades.loResource`读取预期实例的注册，并在那里确认模块结果。 检查学习者课程中的其他注册是否未更改。
3. 如果模块未更改且响应成功，请首先查看注册数量和扩展值。 跳过的模块结果未报告为错误。

## 声明

使用语句记录、检索学习体验以及使其无效。 completed-module事件属于此集。 POST和PUT存储记录；现有语句的PATCH样式编辑也不是。

### 终结点1：POST/语句

**目的：**&#x200B;存储一个学习语句或一组小语句。 当外部平台完成ALM xAPI模块时，单对象完成正文很有用。

| 项目 | 规则 |
| --- | --- |
| Prime 中的讲师 | `learner:xapi`；每个相关的学习者代理都必须通过调用方身份验证。 |
| 管理员 | `admin:xapi`；符合条件的注册帐户代理。 |
| 请求正文 | 原始JSON语句或数组；必需。 |
| 分页 | 没有用于写操作；响应通常是语句UUID数组。 |
| 排序 | 不适用于写入。 |
| 包括 | 不支持任一角色；仅原始xAPI/文档响应。 |
| 比率处理 | 此处未建立固定数字比率；请使用限制卷并遵循[限制指导](#server-errors-and-throttling)。 |

| 参数/标题 | 必填项 | 目的 |
| --- | --- | --- |
| `X-Experience-API-Version` | 是 | 发送`1.0.3`。 |
| `Content-Type` | 此示例为“是” | 发送`application/json`。 |
| `Authorization` | 是 | 与xAPI持有者授予相匹配。 |
| JSON身体 | 是 | 语句本身或数组；没有`data`或`attributes`封套。 |
| 语句`id` | POST无 | 新事件的全新UUID；保留相同的UUID以供重试/验证。 |

**先决条件和替换：**&#x200B;遵循[模块设置](#set-up-an-xapi-module-and-test-course)。 将邮箱替换为授权的注册学习者，并将活动IRI替换为保存的xAPI模块IRI。 学习者 — 上下文调用无法将事件分配给其他学习者。 匹配的IRI不会创建注册。

**HTTP请求：**

```http
POST https://captivateprimelrs.adobe.com/api/xapi/statements
Authorization: Bearer <access-token>
X-Experience-API-Version: 1.0.3
Content-Type: application/json
Accept: application/json
```

**准备粘贴的JSON：**

```json
{
  "verb": {
    "id": "http://adlnet.gov/expapi/verbs/completed"
  },
  "actor": {
    "mbox": "mailto:xyzuser@example.com",
    "objectType": "Agent"
  },
  "object": {
    "id": "https://app.externalPlatform.com/activity/66422d385d73557e2c85ce9c1111",
    "objectType": "Activity"
  },
  "result": {
    "score": {
      "max": 100,
      "min": 30,
      "raw": 70,
      "scaled": 0.77
    },
    "success": true,
    "completion": true
  }
}
```

在[完成字段表](#every-key-in-the-completion-sample)中说明了所有键。 对于可选的名称、本地化定义、持续时间、上下文和自定义扩展值，请使用单独说明的[扩展负载](#add-descriptive-information-context-and-custom-results)。 不要将这两个示例作为同一事件的两个记录发布。

**典型的新事件响应：** `200 OK`，带有UUID数组：

```json
[
  "2b5581fa-413c-4f11-8ad8-fa604c408d16"
]
```

UUID是新的语句标识。 它不是用户、活动或注册ID。 对于数组请求，请保留返回的ID并确认预期的记录，而不是在异常重试后仅依赖数组长度。

**小批正文：**&#x200B;下面数组显示了一个事件的JSON形状。 仅添加具有自身UUID的真正不同的事件。

```json
[
  {
    "verb": {
      "id": "http://adlnet.gov/expapi/verbs/completed"
    },
    "actor": {
      "mbox": "mailto:xyzuser@example.com",
      "objectType": "Agent"
    },
    "object": {
      "id": "https://app.externalPlatform.com/activity/66422d385d73557e2c85ce9c1111",
      "objectType": "Activity"
    },
    "result": {
      "score": {
        "max": 100,
        "min": 30,
        "raw": 70,
        "scaled": 0.77
      },
      "success": true,
      "completion": true
    },
    "id": "2b5581fa-413c-4f11-8ad8-fa604c408d16"
  }
]
```

**确认结果：**
1. 保留每个返回的UUID。
2. 使用仅包含`statementId`的/statementsGET以及任何支持的响应格式选项读取每个预期记录。
3. 确认操作者身份、活动IRI和结果；允许在处理后查看记录。
4. 分别检查映射的模块和相关的课程实例。

**错误和警告：**
- `401`或其他授权失败：身份验证和授予失败：请参阅[权限](#authentication-and-permissions)。 仅有效的v2令牌无法建立xAPI访问权限。
- `400`：格式错误/不支持的JSON、标识无效、批处理内的冲突ID、分数/次数无效或附件无效。 遵循[JSON检查](#headers-query-values-and-json)和[身份检查](#identity-course-and-activity-checks)。
- `409`：现有UUID与提交的记录冲突。 遵循[语句ID检查](#statement-ids-duplicates-and-voiding)。
- `500`：处理失败；请遵循[服务器错误指导](#server-errors-and-throttling)并在重试之前验证原始ID。
- 空数组可以返回带有`[]`的`200`。 以前存储的可比较UUID可以返回`204`，而不是新的UUID数组。 这两个响应都不能证明混合重试批处理中的每个新事件都已存储。
- **批处理中的现有UUID。** 如果数组中的任何语句ID已存储了可比较的内容，则整个请求将返回`204`，其中没有正文，并且不会存储数组中的任何其他语句（包括新的语句）。 具有不同内容的存储ID返回`409`。 同一数组内的重复ID或任何无效语句会为整个请求返回`400`，并且不会存储任何内容；对已存储ID的检查将首先运行，因此包含一个ID的批处理可以在验证其他语句之前返回`204`。 发送您之前未在单独的请求中发送的声明。
- **存储是异步的。** 接受请求后不久就会存储一条语句，因此对立即重试的重复检查可能会丢失该语句。 立即使用相同的语句ID重试可再次应用结果的分数和持续时间，POST成功后不久的GET暂时无法找到该语句。 请稍等片刻，然后再读回语句，并且不要因为语句尚未显示而重新发送语句。
- 持续时间和分级效果使新的UUID重试对同一学习事件不安全。 本指南中不存在假定的最大批计数或自动事务性保证。

### 终结点2：PUT/语句

**目的：**&#x200B;将单个语句存储在应用程序已分配的UUID下。 将其用于具有已知标识的新事件，而不是更改存储的记录。

| 项目 | 规则 |
| --- | --- |
| Prime 中的讲师 | `learner:xapi`；学习者角色必须与调用方匹配。 |
| 管理员 | `admin:xapi`；操作者必须具有帐户资格。 |
| 请求正文 | 一个原始JSON语句；必需。 |
| 分页 | 无。 |
| 排序 | 无。 |
| 包括 | 不支持任一角色；仅原始xAPI/文档响应。 |
| 比率处理 | 此处未建立固定数字比率；请使用限制卷并遵循[限制指导](#server-errors-and-throttling)。 |

| 参数/标题 | 必填项 | 目的 |
| --- | --- | --- |
| `statementId` | 是 | 查询一条记录的UUID。 为新事件生成一个全新的UUID，或使用原始事件UUID进行受控重试。 |
| `X-Experience-API-Version` | 是 | `1.0.3`. |
| `Authorization` | 是 | 与xAPI持有者授予相匹配。 |
| `Content-Type` | 对于JSON，为“是” | `application/json`. |
| JSON身体 | 是 | 一份声明。 如果正文`id`存在，它必须等于`statementId`。 |

**前提条件和替换条件：**&#x200B;将相同的注册学习者、保存的模块IRI、POST和角色条件用作ROLE。 用此事件的UUID替换查询UUID。 以下正文有意省略`id`，因此不存在路径/正文标识不匹配问题。

**HTTP请求：**

```http
PUT https://captivateprimelrs.adobe.com/api/xapi/statements?statementId=2b5581fa-413c-4f11-8ad8-fa604c408d16
X-Experience-API-Version: 1.0.3
Content-Type: application/json
Authorization: Bearer <access-token>
```

**准备粘贴的JSON：**

```json
{
  "verb": {
    "id": "http://adlnet.gov/expapi/verbs/completed"
  },
  "actor": {
    "mbox": "mailto:xyzuser@example.com",
    "objectType": "Agent"
  },
  "object": {
    "id": "https://app.externalPlatform.com/activity/66422d385d73557e2c85ce9c1111",
    "objectType": "Activity"
  },
  "result": {
    "score": {
      "max": 100,
      "min": 30,
      "raw": 70,
      "scaled": 0.77
    },
    "success": true,
    "completion": true
  }
}
```

**响应：** `204 No Content`成功；不要将其解析为JSON对象。 重复的可比较事件也可以在不更改存储语句的情况下生成`204`。

**确认：** GET/statements？statementId={the-same-uuid}，然后分别检查记录和映射模块。 对于存储的事件，保留其原始标识和内容，而不是尝试覆盖它。

**错误和警告：**&#x200B;无效/缺少UUID、版本/标头无效、正文格式不正确、标识失败或正文/查询ID不匹配可能会返回`400`；重复使用的冲突UUID可能会返回`409`；处理失败可能会返回`500`。 遵循[查询/JSON检查](#headers-query-values-and-json)、[身份检查](#identity-course-and-activity-checks)和[语句ID/重试检查](#statement-ids-duplicates-and-voiding)。 身份验证和授予失败：请参阅[权限](#authentication-and-permissions)。 仅有效的v2令牌无法建立xAPI访问权限。

### 终结点3：GET/语句

**用途：**&#x200B;通过UUID检索一个正常或失效的语句，或检索已批准的学习记录工作流程的筛选集合。

| 项目 | 规则 |
| --- | --- |
| Prime 中的讲师 | `learner:xapi`；集合筛选器受限于经过身份验证的代理。 单个阅读还可验证学习者身份。 `voidedStatementId`不能作为无限制的学习者阅读。 |
| 管理员 | `admin:xapi`；帐户记录，包括符合条件的失效语句读取。 |
| 请求正文 | 仅查询：无正文。 |
| 分页 | `limit`、`offset`并返回了`more`续集。 有效默认限制5。 |
| 排序 | 默认情况下存储时间降序；`ascending=true`请求升序。 |
| 包括 | 不支持任一角色；仅原始xAPI/文档响应。 |
| 比率处理 | 此处未建立固定数字比率；请使用限制卷并遵循[限制指导](#server-errors-and-throttling)。 |

| 查询/标题 | 必填项 | 默认/类型 | 目的和限制 |
| --- | --- | --- | --- |
| `X-Experience-API-Version` | 是 | `1.0.3` | 所需的版本头。 |
| `Authorization` | 是 | 持有者令牌 | 匹配的xAPI授权。 |
| `statementId` | 否 | UUID字符串 | 检索一个未失效的记录。 请勿与收藏集过滤器合并。 |
| `voidedStatementId` | 否 | UUID字符串 | 检索已失效的原始记录。 与`statementId`互斥；学习者阅读受到限制。 |
| `agent` | 否 | Stringified Agent JSON | 管理员选择注册帐户客服专员；学习者身份仅限主叫方查看。 |
| `verb` | 否 | IRI字符串 | 按词汇或先前记录中的`verb.id`筛选。 |
| `activity` | 否 | IRI字符串 | 按活动ID筛选。 未在此终结点上将其命名为`activityId`。 |
| `registration` | 否 | UUID字符串 | 按录制的`context.registration`筛选。 |
| `related_agents` | 否 | `false`，布尔值 | 展开与相关客服专员职位（如权限和上下文）匹配的客服专员。 不授予其他权限。 |
| `related_activities` | 否 | `false`，布尔值 | 可选的活动匹配开关。 不要依赖它来发现仅上下文活动匹配项；请使用下面的指导。 |
| `since` | 否 | ISO日期和时间 | 这次之后就严格保存。 |
| `until` | 否 | ISO日期和时间 | 存储于此时间或之前。 |
| `limit` | 否 | 生效日期5，整数 | 正的限制页面大小；非正值使用默认值。 |
| `offset` | 否 | 0，整数 | 跳过的行数；希望返回后续项。 |
| `ascending` | 否 | `false`，布尔值 | 按存储时间排序。 |
| `format` | 否 | `exact`，字符串 | 允许的值： `exact`、`ids`、`canonical`。 保留`exact`以完成原始记录验证。 |
| `attachments` | 否 | `false`，布尔值 | `true`请求具有附件内容处理的多部分响应。 |
| `Accept-Language` | 否 | 语言首选项 | 与本地化/规范渲染相关；不是授权或学习者UI设置。 |

**单记录限制：** `statementId`和`voidedStatementId`不能一起使用。 不将ID与`agent`、`verb`、`activity`、`registration`、相关标志`since`、`until`、`offset`、`limit`或`ascending`合并。 `format`和`attachments`是响应选项，但使用`format=exact`且无附件是最简单的身份验证。

**上下文活动发现：**&#x200B;成功响应`related_activities=true`并不保证将返回每个匹配的`contextActivities`父级、分组、类别或其他活动。 对于本指南中的示例，请将主要活动ID作为可靠的活动过滤器。 对于仅上下文报告要求，请检索相应的授权存储时间/注册集，并检查返回的`context.contextActivities`阵列。 不要将空的仅上下文查询解释为未记录此类语句的证据。

**清理集合调用：**

```http
GET https://captivateprimelrs.adobe.com/api/xapi/statements
X-Experience-API-Version: 1.0.3
Authorization: Bearer <access-token>
Accept: application/json
```

**典型集合响应：**

```json
{
  "statements": [
    {
      "verb": {
        "id": "http://adlnet.gov/expapi/verbs/completed"
      },
      "actor": {
        "mbox": "mailto:xyzuser@example.com",
        "objectType": "Agent"
      },
      "object": {
        "id": "https://app.externalPlatform.com/activity/66422d385d73557e2c85ce9c1111",
        "objectType": "Activity"
      },
      "result": {
        "score": {
          "max": 100,
          "min": 30,
          "raw": 70,
          "scaled": 0.77
        },
        "success": true,
        "completion": true
      },
      "id": "2b5581fa-413c-4f11-8ad8-fa604c408d16",
      "timestamp": "2026-01-15T10:30:00.000Z",
      "stored": "2026-01-15T10:30:02.000Z",
      "authority": {
        "mbox": "mailto:xyzuser@example.com",
        "objectType": "Agent"
      },
      "version": "1.0.3"
    }
  ],
  "more": "https://captivateprimelrs.adobe.com/api/xapi/statements?offset=1&limit=1"
}
```

这是一个带连续字体的说明性单行页面。 实际的`more` URL包含该请求的参数；请使用返回的URL而不是此示例URL。 `more`可以不存在。 没有匹配记录的有效查询可以返回`{"statements":[]}`。

**先添加一个筛选器，然后添加限制的时间范围：**

```http
GET https://captivateprimelrs.adobe.com/api/xapi/statements?activity=https%3A%2F%2Fapp.externalPlatform.com%2Factivity%2F66422d385d73557e2c85ce9c1111&limit=5

GET https://captivateprimelrs.adobe.com/api/xapi/statements?activity=https%3A%2F%2Fapp.externalPlatform.com%2Factivity%2F66422d385d73557e2c85ce9c1111&since=2026-01-15T00%3A00%3A00.000Z&until=2026-01-15T23%3A59%3A59.000Z&limit=5&ascending=true
```

将活动IRI和时间窗口替换为实际的报告目标。 集合学习者过滤器可以匹配操作者或其他受支持的直接客服专员职位中经过身份验证的客服专员；这并不意味着每个帐户陈述都可见。 读取个人ID比应用集合关联更严格的学习者身份验证。

**单记录调用：**

```http
GET https://captivateprimelrs.adobe.com/api/xapi/statements?statementId=2b5581fa-413c-4f11-8ad8-fa604c408d16
```

**单记录响应：**&#x200B;语句本身，而不是一个元素`statements`包装器：

```json
{
  "verb": {
    "id": "http://adlnet.gov/expapi/verbs/completed"
  },
  "actor": {
    "mbox": "mailto:xyzuser@example.com",
    "objectType": "Agent"
  },
  "object": {
    "id": "https://app.externalPlatform.com/activity/66422d385d73557e2c85ce9c1111",
    "objectType": "Activity"
  },
  "result": {
    "score": {
      "max": 100,
      "min": 30,
      "raw": 70,
      "scaled": 0.77
    },
    "success": true,
    "completion": true
  },
  "id": "2b5581fa-413c-4f11-8ad8-fa604c408d16",
  "timestamp": "2026-01-15T10:30:00.000Z",
  "stored": "2026-01-15T10:30:02.000Z",
  "authority": {
    "mbox": "mailto:xyzuser@example.com",
    "objectType": "Agent"
  },
  "version": "1.0.3"
}
```

`id`是记录UUID，`timestamp`是事件时间，`stored`是LRS存储时间，`authority`是提交属性，`version`是xAPI版本。 第6节对操作者/谓词/对象/结果字段进行了说明。 学习者和管理员提交的权限值可能不同。

**响应格式：** `exact`是默认记录表示形式。 `ids`减少了标识对象的次数，并且可以省略显示/名称/定义详细信息。 `canonical`使用可用的存储定义和语言首选项。 不要求每种格式都使用相同的描述性密钥或附件详细信息，也不将这些格式转换为v2 `include`请求。

使用`exact`进行例行记录验证。 如果非精确读取失败或超时，请使用`format=exact`重试同一UUID，而不是更改或重新发布学习事件。 成功的精确读取并不保证同一记录的另一个表示方式会成功。 如果故障特定于某个表示形式，请保留密文状态/请求详细信息并联系ALM支持。

**错误和警告：**
- 版本无效、参数未知、代理/UUID/时间格式错误或不兼容的单ID筛选器可以返回`400`。 遵循[请求检查](#headers-query-values-and-json)。
- 不存在的一般语句UUID可以返回`404`。 通过`statementId`读取已失效的原始文件也可以返回`404`；不正确的失效记录请求返回`400`，而使用`voidedStatementId`读取的学习者令牌始终返回`400`。 遵循[ID/失效检查](#statement-ids-duplicates-and-voiding)。
- 即使令牌本身有效，调用方/代理不匹配也可能返回`400`。 遵循[身份检查](#identity-course-and-activity-checks)。
- 处理错误可能返回`500`。 身份验证和授予失败：请参阅[权限](#authentication-and-permissions)。 仅有效的v2令牌无法建立xAPI访问权限。
- 不要添加`include`、`ids`、`sort`或v2 `page[...]`参数。 仅在受信任的LRS/帐户请求上下文中关注`more`，并且不将其视为持久的同步检查点。

## 代理

### 端点4：GET/agents

**目的：**&#x200B;获取已注册帐户代理的组合人员信息。 此操作不会创建ALM用户、颁发用户UUID或枚举每个学习者。

| 项目 | 规则 |
| --- | --- |
| Prime 中的讲师 | `learner:xapi`；注册帐户代理查找。 Protect个人信息周围应用程序。 |
| 管理员 | `admin:xapi`；注册帐户代理查找。 |
| 请求正文 | 仅查询：无正文。 |
| 分页 | 无；人员信息是一个包含标识数组的对象。 |
| 排序 | 无。 |
| 包括 | 不支持任一角色；仅原始xAPI/文档响应。 |
| 比率处理 | 此处未建立固定数字比率；请使用限制卷并遵循[限制指导](#server-errors-and-throttling)。 |

| 参数/标题 | 必填项 | 目的 |
| --- | --- | --- |
| `agent` | 是 | JSON探员。 使用已注册的`mbox`和`mailto:`；通过授权用户读取获取电子邮件。 |
| `X-Experience-API-Version` | 是 | `1.0.3`. |
| `Authorization` | 是 | 匹配的xAPI授权。 |

**逻辑查询值：**

```json
{
  "mbox": "mailto:xyzuser@example.com",
  "objectType": "Agent"
}
```

**编码的HTTP请求：**

```http
GET https://captivateprimelrs.adobe.com/api/xapi/agents?agent=%7B%22mbox%22%3A%22mailto%3Axyzuser%40example.com%22%2C%22objectType%22%3A%22Agent%22%7D
X-Experience-API-Version: 1.0.3
Authorization: Bearer <access-token>
```

**说明性响应：** `200 OK`：

```json
{
  "objectType": "Person",
  "name": [
    "Jordan Learner"
  ],
  "mbox": [
    "mailto:xyzuser@example.com"
  ]
}
```

`objectType`是&#x200B;**人**，不是代理。 `name`和`mbox`是组合值的数组。 该名称可以从已注册的帐户配置文件中获取，而不是从查询中的可选文本获取。 Person模型也可以表示标准标识数组，如`account`、`openid`或`mbox_sha1sum`；不要假定它们可以在完成写入中替换已注册的ALM邮箱。

**确认：**&#x200B;使用批准的数据处理检查返回的注册邮箱和名称。 在单独的v2用户工作流程中保留ALM用户ID发现。

**错误和警告：**&#x200B;无效的版本/查询/代理数据或未知的注册学习者邮箱可以返回`400`；失败的响应可以是`{}`。 未注册的代理没有假定`404`。 遵循[查询检查](#headers-query-values-and-json)和[注册用户检查](#identity-course-and-activity-checks)。 身份验证和授予失败：请参阅[权限](#authentication-and-permissions)。 仅有效的v2令牌无法建立xAPI访问权限。

## 活动

### 端点5：GET/活动

**目的：**&#x200B;通过其IRI读取一个帐户Activity的存储定义。 使用它检查LRS中已表示的活动；它不是ALM课程/模块创建API。

| 项目 | 规则 |
| --- | --- |
| Prime 中的讲师 | `learner:xapi`；帐户活动查找。 |
| 管理员 | `admin:xapi`；帐户活动查找。 |
| 请求正文 | 仅查询：无正文。 |
| 分页 | 无；一个活动。 |
| 排序 | 无。 |
| 包括 | 不支持任一角色；仅原始xAPI/文档响应。 |
| 比率处理 | 此处未建立固定数字比率；请使用限制卷并遵循[限制指导](#server-errors-and-throttling)。 |

| 参数/标题 | 必填项 | 目的 |
| --- | --- | --- |
| `activityId` | 是 | 从保存的模块配置或先前检索的Activity语句中准确找到Activity IRI。 |
| `X-Experience-API-Version` | 是 | `1.0.3`. |
| `Authorization` | 是 | 匹配的xAPI授权。 |

**HTTP请求：**

```http
GET https://captivateprimelrs.adobe.com/api/xapi/activities?activityId=https%3A%2F%2Fapp.externalPlatform.com%2Factivity%2F66422d385d73557e2c85ce9c1111
X-Experience-API-Version: 1.0.3
Authorization: Bearer <access-token>
```

**说明性响应：** `200 OK`：

```json
{
  "objectType": "Activity",
  "id": "https://app.externalPlatform.com/activity/66422d385d73557e2c85ce9c1111",
  "definition": {
    "name": {
      "en-US": "Safe equipment operation"
    },
    "description": {
      "en-US": "External equipment safety module."
    },
    "type": "http://adlnet.gov/expapi/activities/lesson"
  }
}
```

`id`是活动IRI。 `definition`包含存储的描述性数据；其`name`和`description`是语言映射，`type`是活动类型的词汇IRI。 并非每个“活动”都具有所有可选的定义密钥。 此响应不返回v2注册或模块关系。

**确认：**&#x200B;将准确返回的IRI与作者模块配置和存储语句中的Activity进行比较。 在通过LRS详细信息读取使用某个已发布的模块的“活动”定义之前，该模块便已存在。

**错误和警告：**&#x200B;无效的版本/query/IRI可以返回`400`；未为帐户存储的活动返回`404`。 课程ID（如`course:70001`）不能替代预期的模块IRI。 遵循[活动身份检查](#identity-course-and-activity-checks)。 身份验证和授予失败：请参阅[权限](#authentication-and-permissions)。 仅有效的v2令牌无法建立xAPI访问权限。

## 状态

状态文档包含&#x200B;**代理和活动**&#x200B;的应用程序数据，并且为体验或尝试使用了可选的注册UUID。 将此集用于书签、保存的答案、访问的页面或外部应用程序恢复体验所需的信息。 应用程序选择文档架构，并在恢复时读取保存的值。

状态与语句结果、客服专员配置文件和活动配置文件是分开的。 存储`resumePosition`、`answers`或其他自定义密钥不会将ALM模块标记为已完成、添加学习时间、更改学习者配置文件或创建学习语句。 使用语句API学习结果和报告事件。

### 准备状态工作流

1. **集成管理员：**&#x200B;在帐户区域中为预期的`learner:xapi`或`admin:xapi`授权注册/授权应用程序。 仅v2授权是不够的。
2. **管理员：**&#x200B;确认所选学习者邮箱已注册且符合帐户条件。 对于学习者令牌，提供的客服专员必须与登录的学习者匹配。
3. **活动提供程序或作者：**&#x200B;提供此应用程序工作流使用的绝对活动IRI。 状态需要诸如`https:`或`urn:`的方案。 不能直接使用没有方案的模块标识符。 不要只为了通过验证就附加方案，因为这会更改活动标识。
4. 确定文档是属于一次尝试中的活动，还是属于一次注册。 对于前者，忽略`registration`；对于后者，使用提供商分配的注册UUID。 xAPI注册UUID不是ALM复合注册ID。
5. 为每个独立的文档生成一个新的状态UUID。 在应用程序中保持帐户、代理、活动、可选注册、逻辑文档用途和UUID之间的映射。 ALM不颁发状态UUID，也不接受任意名称（如`bookmark`）来代替它。
6. 使用PUT创建、使用GET验证和使用POST进行更新。 在应用程序中处理返回的JSON或原始文档以恢复已保存的位置或答案。

无需发布课程或注册，即可单独存储独立的国家文档。 对于与ALM模块关联的状态，请将外部应用程序与该模块的绝对已保存IRI对齐。 用于文档测试的单独有效IRI不会自动链接到课程。

### 标识符、架构和身份边界

| 值 | 从何处获取 | 使用 |
| --- | --- | --- |
| `activityId` | 活动提供者配置、已保存的作者模块IRI（如果绝对）或现有活动/语句记录。 | 准确的绝对活动IRI；不是复合课程/资源ID或自动规范化的启动URL。 |
| `agent` | 从授权v2用户读取或批准的应用程序标识流中注册的邮箱。 | 将代理JSON与`mbox: mailto:...`字符串化；URL对代理编码一次。 |
| `stateId` | 创建时在应用程序中生成一个全新的UUID；GET上下文特定的状态列表以检索存储的UUID。 | PUT/POST和单个文档读取/删除所需。 不存在状态ID颁发终结点。 |
| `registration` | 由活动提供程序分配的UUID，或之前从语句中记录的`context.registration`。 | 可选的相关作用域；不是由州写入颁发的，也不能与ALM注册ID互换。 |
| ETag | 来自已填充状态GET的响应标头。 | 不透明的内容标记；请将其与返回的内容完全保持一致。 它不会将状态PUT或POST设置为受保护的更新。 |
| 上次修改时间 | 来自已填充文档或列表的响应标头（如果可用）。 | 文档更新时间元数据，而不是语句存储时间或您的自定义会话时间戳。 |

**重要提示：**&#x200B;对于独立文档（包括跨活动和注册），状态文档UUID必须不同。 在验证提供的请求上下文和代理后，单个状态查找会解析帐户和UUID；它不是针对您提供的活动/注册值的关联检查。 使用上下文过滤列表和您自己的映射来选择正确的UUID。 请勿转发管理令牌下的任意UUID，或为不同的学习者或尝试重复使用一个UUID。

没有`registration`的列表可以包含跨注册的匹配文档，包括在没有注册的情况下创建的文档。 选择一次尝试时，请提供其准确的注册UUID。 `since`按文档更新时间筛选列表；它不限制单个文档的UUID读取。

### 终结点6：GET/activities/state

**目的：**&#x200B;读取一个状态文档，或发现其存储的代理/活动和可选注册的UUID。

| 项目 | 规则 |
| --- | --- |
| Prime 中的讲师 | `learner:xapi`；提供的注册代理必须是经过身份验证的学习者。 |
| 管理员 | `admin:xapi`；提供的代理必须是帐户中符合条件的注册用户。 |
| 请求正文 | 仅查询：无正文。 |
| 分页和排序 | 没有页面、偏移、光标或排序参数；不依赖列表顺序。 |
| 包括 | 这两个角色均无相关资源包含功能。 |
| 速率和负载大小 | 此处未建立通用数字速率或状态文档大小限制。 保持应用程序文档紧凑且请求卷有界限。 |

| 参数/标题 | 必填项 | 目的 |
| --- | --- | --- |
| `activityId` | 是 | 绝对活动IRI。 |
| `agent` | 是 | 已字符串化注册代理JSON。 |
| `stateId` | 否 | UUID。 当前：阅读一个文档。 省略：列表状态UUID。 |
| `registration` | 否 | 列表的UUID过滤器；在读取一个UUID时使用实际文档上下文。 |
| `since` | 否 | 列表的ISO日期 — 时间过滤器：文档严格在此时间之后更新。 使用带毫秒的UTC值，例如`2026-01-15T00:00:00.000Z`。 |
| `X-Experience-API-Version` | 是 | `1.0.3`. |
| `Authorization` | 是 | 匹配学习者/管理员xAPI授权。 |
| `Accept` | 推荐 | 使用返回的Content-Type选择文档解析器。 |

**清除上下文列表请求：无正文。** 替换活动IRI和已注册的邮箱。 在所有缩写示例上保留标准授权/版本标头。

```http
GET https://captivateprimelrs.adobe.com/api/xapi/activities/state?activityId=https%3A%2F%2Fexample.com%2Fxapi%2Factivities%2Fequipment-safety&agent=%7B%22objectType%22%3A%22Agent%22%2C%22mbox%22%3A%22mailto%3Axyzuser%40example.com%22%7D
Authorization: Bearer <access-token>
X-Experience-API-Version: 1.0.3
Accept: application/json
```

**说明性列表响应：** `200 OK`，带有UUID字符串：

```json
[
  "08b998c3-5f25-4f4d-a4d2-6b5d7f31d6a8",
  "34f0e26e-8398-4f15-a055-83ea4fcbdb2c"
]
```

这些字符串是状态ID，而不是代理或注册ID。 命令不是保证。 没有文档的上下文可以返回`[]`。 不要使用v2 `data`、`relationships`或`included`分析器。

**将列表限制为一个注册和一个时间范围：无正文。**

```http
GET https://captivateprimelrs.adobe.com/api/xapi/activities/state?activityId=https%3A%2F%2Fexample.com%2Fxapi%2Factivities%2Fequipment-safety&agent=%7B%22objectType%22%3A%22Agent%22%2C%22mbox%22%3A%22mailto%3Axyzuser%40example.com%22%7D&registration=7bcbdcce-8c75-41f2-9773-f240fd4da75b&since=2026-01-15T00%3A00%3A00.000Z
```

**读取选定的UUID：无正文。** 使用相应列表或您自己的创建记录中的ID。

```http
GET https://captivateprimelrs.adobe.com/api/xapi/activities/state?activityId=https%3A%2F%2Fexample.com%2Fxapi%2Factivities%2Fequipment-safety&agent=%7B%22objectType%22%3A%22Agent%22%2C%22mbox%22%3A%22mailto%3Axyzuser%40example.com%22%7D&stateId=08b998c3-5f25-4f4d-a4d2-6b5d7f31d6a8
```

**说明性填充的JSON文档响应：**

```json
{
  "schemaVersion": 1,
  "resumePosition": {
    "page": 2,
    "offsetSeconds": 30
  },
  "visitedPages": [
    1,
    2
  ],
  "answers": [
    {
      "questionId": "safety-check-1",
      "response": "stop"
    }
  ],
  "preferences": {
    "captions": true,
    "textSize": "large"
  },
  "sessionNotes": "Resume data for the external learning application."
}
```

填充的读取将在可用时返回文档正文、其存储的内容类型和ETag/上次修改的元数据。 缺少的有效UUID可返回带有空正文的`200`；不要将其视为填充的JSON或需要404。

**确认：**&#x200B;将返回的应用程序值与预期文档和保存的身份映射进行比较。 对于恢复工作流程，应用程序随后会使用这些值来恢复自己的页面/位置/答案。 读取状态文档不会自动恢复ALM播放器。

**错误和警告：**&#x200B;无效/缺少Activity或Agent、无效的UUID/registration/date/version或未知的GET参数可以返回`400`，通常没有正文。 不要添加`page[...]`、`sort`、`include`或语句`format`参数。 令牌/授予错误是单独的。 遵循[状态疑难解答](#state-errors-and-troubleshooting)和[身份验证指南](#authentication-and-permissions)。

### 终结点7：PUT/activities/state

**目的：**&#x200B;创建一个具有新的应用程序分配的UUID的状态文档。 这不是Profile guarded-update模式：即使提供了If-Match标头，PUT也会拒绝现有的状态UUID。

| 项目 | 规则 |
| --- | --- |
| Prime 中的讲师 | `learner:xapi`；提供的注册代理必须是经过身份验证的学习者。 |
| 管理员 | `admin:xapi`；提供的代理必须是帐户中符合条件的注册用户。 |
| 请求正文 | 原始文档正文；必填。 对于JSON示例，请使用具有精确`application/json`的对象。 |
| 分页和排序 | 没有页面、偏移、光标或排序参数；不依赖列表顺序。 |
| 包括 | 这两个角色均无相关资源包含功能。 |
| 速率和负载大小 | 此处未建立通用数字速率或状态文档大小限制。 保持应用程序文档紧凑且请求卷有界限。 |

| 参数/标题 | 必填项 | 目的 |
| --- | --- | --- |
| `activityId` | 是 | 绝对活动IRI。 |
| `agent` | 是 | 已字符串化注册代理JSON。 |
| `stateId` | 是 | 此独立文档的全新UUID。 |
| `registration` | 否 | 可选体验/尝试UUID。 使其与文档映射保持一致。 |
| `X-Experience-API-Version` | 是 | `1.0.3`. |
| `Content-Type` | 对于JSON，为“是” | 精确到`application/json`；根JSON对象，根据需要包含嵌套对象/数组。 |
| `Authorization` | 是 | 匹配的xAPI授权。 |
| `If-Match` / `If-None-Match` | 不是状态创建/更新条件 | 请勿复制“个人资料ETag”工作流。 新的状态UUID不需要这些标头；现有UUID仍然冲突。 |
| 文档正文 | 是 | 应用程序数据本身，不是必需的`content`、`data`或语句包装。 |

**先决条件和替换：**&#x200B;已批准的xAPI授权、已注册的代理、绝对活动IRI和新状态UUID。 将示例电子邮件/IRI/UUID替换为批准值。 可选的注册UUID属于查询，而不只是作为自定义正文字段。 不能保证这些虚拟值存在。

**方法和路径：** `PUT https://captivateprimelrs.adobe.com/api/xapi/activities/state`在帐户LRS基础上。

```http
PUT https://captivateprimelrs.adobe.com/api/xapi/activities/state?activityId=https%3A%2F%2Fexample.com%2Fxapi%2Factivities%2Fequipment-safety&agent=%7B%22objectType%22%3A%22Agent%22%2C%22mbox%22%3A%22mailto%3Axyzuser%40example.com%22%7D&stateId=08b998c3-5f25-4f4d-a4d2-6b5d7f31d6a8
Authorization: Bearer <access-token>
X-Experience-API-Version: 1.0.3
Content-Type: application/json
Accept: application/json
```

**准备粘贴的JSON：**

```json
{
  "schemaVersion": 1,
  "resumePosition": {
    "page": 2,
    "offsetSeconds": 30
  },
  "visitedPages": [
    1,
    2
  ],
  "answers": [
    {
      "questionId": "safety-check-1",
      "response": "stop"
    }
  ],
  "preferences": {
    "captions": true,
    "textSize": "large"
  },
  "sessionNotes": "Resume data for the external learning application."
}
```

**响应：** `204 No Content`。 保留您发送的UUID；服务器不返回新分配的ID。 GET确切的文件并验证其内容。 对于特定于注册的文档，请将实际`registration`UUID添加到查询中，并保留单独的状态UUID。

**冲突处理：**&#x200B;现有UUID可以返回`409`，其中包含文本，例如`document with id: <state-uuid>, already exists`。 如果预期操作是更新已知文档，请使用POST。 如果该文件确实是新的独立文档，请使用新的UUID和映射。 超时后，请在创建其他文档之前GET原始UUID。

**错误：**&#x200B;缺少/无效的UUID、IRI、代理、注册、版本或正文/内容类型可以返回`400`。 未知/不符合资格的客服专员和错误的学习者身份也会导致验证失败。 请参阅[状态疑难解答](#state-errors-and-troubleshooting)。

### 终结点8：POST/activities/state

**目的：**&#x200B;在应用程序提供的UUID下创建或更新文档。 精确的JSON MIME更新执行浅顶级合并。

| 项目 | 规则 |
| --- | --- |
| Prime 中的讲师 | `learner:xapi`；提供的注册代理必须是经过身份验证的学习者。 |
| 管理员 | `admin:xapi`；提供的代理必须是帐户中符合条件的注册用户。 |
| 请求正文 | 原始文档正文；必填。 精确的JSON MIME合并对象键；原始文本文档将被替换。 |
| 分页和排序 | 没有页面、偏移、光标或排序参数；不依赖列表顺序。 |
| 包括 | 这两个角色均无相关资源包含功能。 |
| 速率和负载大小 | 此处未建立通用数字速率或状态文档大小限制。 保持应用程序文档紧凑且请求卷有界限。 |

| 参数/标题 | 必填项 | 目的 |
| --- | --- | --- |
| `activityId` | 是 | 绝对活动IRI。 |
| `agent` | 是 | 已字符串化注册代理JSON。 |
| `stateId` | 是 | 要创建/更新的文档的UUID。 |
| `registration` | 否 | 使用该独立文档的实际范围。 |
| `X-Experience-API-Version` | 是 | `1.0.3`. |
| `Content-Type` | JSON合并为“是” | 准确的`application/json`。 |
| `Authorization` | 是 | 匹配的xAPI授权。 |
| 条件标题 | 未对国家POST强制执行 | 不要假定过期If-Match会阻止更新。 |
| JSON身体 | 是 | 要写入的应用程序键；没有JSON修补程序阵列或所需的封套。 |

**先决条件和替换：**&#x200B;对于此更新示例，请按照上述步骤创建/读取您的状态文档，并验证其标识映射。 替换查询UUID、邮箱和活动IRI。 新文档POST仍需要客户端分配的全新UUID；响应中不会发出ID。

**方法和路径：** `POST https://captivateprimelrs.adobe.com/api/xapi/activities/state`。

```http
POST https://captivateprimelrs.adobe.com/api/xapi/activities/state?activityId=https%3A%2F%2Fexample.com%2Fxapi%2Factivities%2Fequipment-safety&agent=%7B%22objectType%22%3A%22Agent%22%2C%22mbox%22%3A%22mailto%3Axyzuser%40example.com%22%7D&stateId=08b998c3-5f25-4f4d-a4d2-6b5d7f31d6a8
Authorization: Bearer <access-token>
X-Experience-API-Version: 1.0.3
Content-Type: application/json
```

**准备粘贴的JSON：**

```json
{
  "resumePosition": {
    "page": 3
  },
  "visitedPages": [
    1,
    2,
    3
  ],
  "sessionNotes": "Updated resume position."
}
```

**响应：** `204 No Content`。 使用精确的JSON MIME时，会保留省略的顶级键，而提供的嵌套对象或数组会替换整个顶级值。 在此示例中，旧的`resumePosition.offsetSeconds`被删除，因为`resumePosition`被替换为仅页面对象。 当您需要保留这两个字段时，请提供完整的嵌套值。

**GET**&#x200B;上需要合并文档

```json
{
  "schemaVersion": 1,
  "resumePosition": {
    "page": 3
  },
  "visitedPages": [
    1,
    2,
    3
  ],
  "answers": [
    {
      "questionId": "safety-check-1",
      "response": "stop"
    }
  ],
  "preferences": {
    "captions": true,
    "textSize": "large"
  },
  "sessionNotes": "Updated resume position."
}
```

**确认：** GET相同的文档，并验证预期密钥、保留的顶级值和嵌套值的替换。 ETag可以在写入后更改，但StatePOST不强制执行ETag前提条件。 在应用程序中协调多编写器更新，而不是依赖自定义JSON版本字段或忽略的条件标头作为原子锁。

**原始文本替代项：**&#x200B;使用不同的UUID和`Content-Type: text/plain`作为原始文档。 使用相同的存储媒体类型的POST会替换旧文本；它不会追加或JSON合并旧文本。 保持内容类型一致。 不要在JSON和非JSON文档之间切换现有文档，或者添加字符集后缀（假定它是JSON合并MIME的精确值）。

**错误：**&#x200B;无效的标识/UUID/注册/版本、格式错误的JSON、具有完全JSON MIME的根JSON数组或不兼容的内容类型可以返回`400`。 执行[状态疑难解答](#state-errors-and-troubleshooting)。

### 终结点9：DELETE/activities/state

**目的：**&#x200B;删除所选状态文档，或为提供的代理/活动和可选注册删除明确批准的文档集合。 删除操作会影响已保存的应用程序数据，而不影响ALM课程进度或学习语句。

| 项目 | 规则 |
| --- | --- |
| Prime 中的讲师 | `learner:xapi`；提供的注册代理必须是经过身份验证的学习者。 |
| 管理员 | `admin:xapi`；提供的代理必须是帐户中符合条件的注册用户。 |
| 请求正文 | 仅查询：无正文。 |
| 分页和排序 | 没有页面、偏移、光标或排序参数；不依赖列表顺序。 |
| 包括 | 这两个角色均无相关资源包含功能。 |
| 速率和负载大小 | 此处未建立通用数字速率或状态文档大小限制。 保持应用程序文档紧凑且请求卷有界限。 |

| 参数/标题 | 必填项 | 目的 |
| --- | --- | --- |
| `activityId` | 是 | 绝对活动IRI。 |
| `agent` | 是 | 注册代理JSON。 |
| `stateId` | 可选，但对于一个文档删除，这是必需的 | 当前：删除选定的UUID。 省略或空：使用集合删除范围。 |
| `registration` | 否 | 筛选对该注册的集合删除（如果提供）。 如果没有它，则可以在注册之间删除匹配的状态文档。 |
| `X-Experience-API-Version` | 是 | `1.0.3`. |
| `Authorization` | 是 | 匹配的xAPI授权。 |
| 条件标题 | 不是删除安全机制 | 使用明确的应用程序批准和正确的UUID/上下文；不要假定强制执行ETag条件。 |

**删除一个文档：无正文。** 首先读取/列出它，确认映射，并在删除已保存的答案或恢复数据之前获得明确批准。

```http
DELETE https://captivateprimelrs.adobe.com/api/xapi/activities/state?activityId=https%3A%2F%2Fexample.com%2Fxapi%2Factivities%2Fequipment-safety&agent=%7B%22objectType%22%3A%22Agent%22%2C%22mbox%22%3A%22mailto%3Axyzuser%40example.com%22%7D&stateId=08b998c3-5f25-4f4d-a4d2-6b5d7f31d6a8
Authorization: Bearer <access-token>
X-Experience-API-Version: 1.0.3
```

**响应：** `204 No Content`。 缺少有效的UUID会产生相同的no-op响应。 通过列出正确的上下文和处理仍可返回200的空单个GET来确认删除。

**集合删除：无正文。** 仅在明确批准整个选定集合后使用。 首先列出相同的“Agent/Activity/registration（客服专员/活动/注册）”范围。

```http
DELETE https://captivateprimelrs.adobe.com/api/xapi/activities/state?activityId=https%3A%2F%2Fexample.com%2Fxapi%2Factivities%2Fequipment-safety&agent=%7B%22objectType%22%3A%22Agent%22%2C%22mbox%22%3A%22mailto%3Axyzuser%40example.com%22%7D&registration=7bcbdcce-8c75-41f2-9773-f240fd4da75b
```

**删除安全性：**&#x200B;删除或清空`stateId`会将单个文档请求更改为集合请求。 删除`registration`将扩大该集合在代理/活动的注册之间的范围。 不要删除任一值来解决输入错误。 在批准删除之前，保留恢复内容并应用您的数据保留策略。 此API不提供取消删除操作。

**错误：**&#x200B;缺少必需的标识/IRI/版本、UUID/注册格式不正确或未经授权的代理上下文可能返回`400`或授权失败。 请参阅[状态疑难解答](#state-errors-and-troubleshooting)。

### 状态错误和故障排除

| 条件 | 响应句柄 | 所有者支票和排序支票 |
| --- | --- | --- |
| 令牌缺失/过期或缺少xAPI授予 | 授权失败，通常为401。 | 集成开发人员检查host/token/role；集成管理员检查Applications xAPI权限和已批准的授权；在写入之前重试一个较小的GET。 |
| 缺少/无效的代理或邮箱不合格 | 400个，可能是空的。 | 管理员检查用户>内部/外部资格；开发人员检查准确的邮件身份和学习者自规则。 |
| ActivityId无效或无方案 | 400. | 活动提供者/作者提供了准确的绝对IRI；开发人员检查方案和编码。 不要通过预先制定方案来制造不同的身份。 |
| PUT/POST上缺少/无效的stateId；注册无效 | 400. | 开发人员使用应用程序UUID映射和实际可选注册。 无管理员/作者UI设置修复UUID语法。 |
| 用于PUT的现有状态UUID | 409；可以返回现有文档文本。 | 开发人员首先验证已知文档；对其更新使用POST，或仅对真正的新文档使用全新的UUID。 If-Match不会将PUT更改为更新。 |
| JSON格式不正确、根JSON数组或不兼容的MIME | 400个，通常是空的。 | 开发人员验证JSON对象和精确的JSON媒体类型，或保留不同的原始文本文档及其媒体类型。 无UI设置修复请求格式。 |
| 未知的GET参数或自此日期起无效 | 400. | 开发人员删除include/page/sort/Statement-format参数并检查有效的document-update-time过滤器。 |
| 缺少有效的状态UUID | 可以为空200；列表可以为[]。 | 开发人员处理缺少的内容，验证上下文特定的映射，并避免将空正文解析为JSON。 |
| 超时或服务失败 | 无客户端捕获的HTTP状态或返回的服务状态。 | 开发人员在重试写入之前检查原始UUID和文档状态；与集成管理员和ALM支持协调持久性服务问题。 |

应用以下有序过程：
1. **集成开发人员：**&#x200B;确定准确的方法、主机、版本头、查询值、内容类型、响应状态和任何安全消息。 不要假定空主体具有v2错误数组。
2. **集成管理员：**&#x200B;仅针对授权失败，确认应用程序授权和有效角色。 作者无法通过模块设置修复OAuth权限。
3. **管理员：**&#x200B;对于代理失败，请确认所选的已注册学习者符合条件。 学习者呼叫必须使用自己的客服专员身份。
4. 对于IRI失败，**活动提供程序/作者：**&#x200B;提供预期的绝对标识符。 对于独立状态存储，没有要求仅为修复文档请求而创建或注册课程。
5. **集成开发人员：**&#x200B;验证状态/注册UUID、原始JSON对象、合并/MIME规则以及列表与单个选择器的对比。 对现有状态文档使用POST。 格式化、陈旧假设或重复使用的UUID没有UI权限修复。
6. 阅读相应的状态列表/文档以确认结果。 不要仅仅因为意外响应而使用其他UUID或扩大DELETE范围。

### 状态示例中的每个键

JSON文档是您的应用程序架构，而不是固定的ALM状态模型。 这些示例键说明了有用的恢复数据；应用程序必须解释这些示例键。

| JSON密钥/路径 | 类型 | 目的 |
| --- | --- | --- |
| `schemaVersion` | 编号 | 应用程序文档架构的版本；不是ALM或xAPI API版本。 |
| `resumePosition` | 对象 | 已保存的应用程序位置。 具有此顶级键的POST将替换整个对象。 |
| `resumePosition.page` | 编号 | 应用程序定义的页/索引值。 同意您自己的播放器中的索引约定。 |
| `resumePosition.offsetSeconds` | 编号 | 媒体或页面中的可选位置，以秒为单位；不是ALM累计的学习时间。 |
| `visitedPages` | 数组 | 已访问应用程序页面。 POST在提供时替换数组。 |
| `answers` | 对象数组 | 应用程序定义的已保存答案；不是ALM测验创建或评分负载。 |
| `answers[].questionId` | 字符串 | 您的应用程序问题标识符，而不是语句或ALM资源UUID。 |
| `answers[].response` | 字符串 | 已保存的申请答案。 |
| `preferences` | 对象 | 外部应用程序首选项，而不是ALM帐户/用户设置。 |
| `preferences.captions` | 布尔值 | 您的应用程序字幕首选项。 |
| `preferences.textSize` | 字符串 | 您的应用程序文本大小首选项；示例使用“大”。 |
| `sessionNotes` | 字符串 | 与此状态文档关联的应用程序备注。 |

将身份和注册查询值保留在应用程序映射中；将类似命名的自定义字段放在正文中不会提供所需的查询参数。 避免存储令牌、机密、不必要的个人详细信息或敏感的自由文本答案，而无需考虑批准的目的。

### 恢复、更新和保留文档

1. 通过批准的身份/映射流程解析登录代理、确切的活动IRI、可选注册和存储状态UUID。
2. GET文档或列出正确的上下文以恢复其UUID。 将空结果作为无保存状态处理，而不是作为课程失败处理。
3. 通过应用程序逻辑恢复位置/答案。 请勿假设“状态”GET会更改ALM学习者UI。
4. 对于现有文档，请POST要更改的完整顶级值；必要时可包含完整的嵌套对象/数组。
5. 再次GET以验证已保存的申请值。 为下一个会话保留UUID和范围映射。
6. 根据您的应用程序策略保留文档。 仅在明确批准该文档或集合后使用DELETE。 请勿将删除状态视为重置ALM模块的方法。

有关常规xAPI概念，请参阅[状态和活动配置文件API](https://xapi.com/blog/deep-dive-state-activity/)。 对于实际请求，使用上面的ALM UUID、标识、更新和响应规则。

## 客服专员配置文件

客服专员配置文件是应用程序文档，如外部学习应用程序的显示偏好设置。 其自定义JSON不会修改ALM用户配置文件、角色、电子邮件或帐户设置。 使用新的不同UUID，并在您的应用程序中维护代理到文档的映射。

### 端点10：GET/agents/profile

**用途：**&#x200B;检索提供的代理的一个配置文件文档或列出配置文件UUID。

| 项目 | 规则 |
| --- | --- |
| Prime 中的讲师 | `learner:xapi`；提供的代理必须与调用方匹配。 |
| 管理员 | `admin:xapi`；提供的代理在帐户中必须符合条件。 |
| 请求正文 | 仅查询：无正文。 |
| 分页 | 无页面/偏移/光标参数。 对于UUID列表省略`profileId`。 |
| 排序 | 没有排序参数；不依赖列表排序。 |
| 包括 | 不支持任一角色；仅原始xAPI/文档响应。 |
| 比率处理 | 此处未建立固定数字比率；请使用限制卷并遵循[限制指导](#server-errors-and-throttling)。 |

| 参数/标题 | 必填项 | 目的 |
| --- | --- | --- |
| `agent` | 是 | 已字符串化注册代理JSON。 |
| `profileId` | 否 | UUID。 提交：一份文件。 不存在：列出存储的配置文件UUID。 |
| `since` | 否 | 文档列表的ISO日期 — 时间过滤器：在此时间之后严格更新。 它不是语句存储时间过滤器。 |
| `X-Experience-API-Version` | 是 | `1.0.3`. |
| `Authorization` | 是 | 匹配的xAPI授权。 |

**清除列表请求：**

```http
GET https://captivateprimelrs.adobe.com/api/xapi/agents/profile?agent=%7B%22mbox%22%3A%22mailto%3Axyzuser%40example.com%22%2C%22objectType%22%3A%22Agent%22%7D
```

**说明性列表响应：**

```json
[
  "77153109-e065-48ab-aafb-98a88eecdc51"
]
```

阵列值存储在配置文件UUID中，而不是代理或用户ID中。 没有记录的列表可以返回`[]`。

**检索返回的UUID：**

```http
GET https://captivateprimelrs.adobe.com/api/xapi/agents/profile?agent=%7B%22mbox%22%3A%22mailto%3Axyzuser%40example.com%22%2C%22objectType%22%3A%22Agent%22%7D&profileId=77153109-e065-48ab-aafb-98a88eecdc51
```

**说明性文档响应：** `200 OK`，存储文档正文为：

```json
{
  "schemaVersion": 1,
  "preferredLanguage": "en-US",
  "preferences": {
    "textSize": "large",
    "captions": true
  }
}
```

已填充的文档可以返回`ETag`、`Last-Modified`及其存储的`Content-Type`。 请保留准确引用的ETag以供日后保护的PUT；不要从印刷精美的JSON副本计算标签。 文档密钥由应用程序定义： `schemaVersion`标识您的架构；`preferredLanguage`是应用程序首选项；`preferences.textSize`和`preferences.captions`配置外部应用程序，而不是ALM。

**错误和警告：**&#x200B;无效的标识、UUID、日期、版本或未知查询参数可以返回`400`。 有效但缺失的文档UUID可能会生成没有正文或有用文档标头的`200`；请勿尝试对空正文进行JSON分析。 遵循[身份检查](#identity-course-and-activity-checks)和[个人资料内容检查](#profile-preconditions-content-and-size)。 身份验证和授予失败：请参阅[权限](#authentication-and-permissions)。 仅有效的v2令牌无法建立xAPI访问权限。

### 终结点11：PUT/agents/profile

**目的：**&#x200B;创建或更新具有有助于防止意外覆盖的条件的配置文件文档。 精确的`application/json`更新使用浅的顶级合并。

| 项目 | 规则 |
| --- | --- |
| Prime 中的讲师 | `learner:xapi`；提供的代理必须是调用方。 |
| 管理员 | `admin:xapi`；提供的代理在帐户中必须符合条件。 |
| 请求正文 | 原始文档JSON；必填。 |
| 分页 | 无。 |
| 排序 | 无。 |
| 包括 | 不支持任一角色；仅原始xAPI/文档响应。 |
| 比率处理 | 此处未建立固定数字比率；请使用限制卷并遵循[限制指导](#server-errors-and-throttling)。 |

| 参数/标题 | 必填项 | 目的 |
| --- | --- | --- |
| `agent` | 是 | 已字符串化注册代理JSON。 |
| `profileId` | 是 | 用于创建的刷新文档UUID；用于更新的现有文档UUID。 |
| `X-Experience-API-Version` | 是 | `1.0.3`. |
| `Content-Type` | 对这具尸体是 | 准确的`application/json`。 |
| `If-None-Match` | 用于创建 | `*`请求仅创建处理。 |
| `If-Match` | 用于更新 | 文档GET中确切引用的ETag。 使用适当的条件，而不是猜测的值。 |
| `Authorization` | 是 | 匹配的xAPI授权。 |
| JSON文档 | 是 | 文档本身；不需要`content`封套。 |

**先决条件和替换：**&#x200B;验证已注册的代理和角色。 将配置文件UUID替换为适用于新文档的新唯一UUID；请勿重复使用与其他客服专员或活动配置文件关联的UUID。 这些设置只影响外部应用程序文档。

**仅创建HTTP请求：**

```http
PUT https://captivateprimelrs.adobe.com/api/xapi/agents/profile?agent=%7B%22mbox%22%3A%22mailto%3Axyzuser%40example.com%22%2C%22objectType%22%3A%22Agent%22%7D&profileId=77153109-e065-48ab-aafb-98a88eecdc51
X-Experience-API-Version: 1.0.3
Content-Type: application/json
If-None-Match: *
Authorization: Bearer <access-token>
```

**准备粘贴的JSON：**

```json
{
  "schemaVersion": 1,
  "preferredLanguage": "en-US",
  "preferences": {
    "textSize": "large",
    "captions": true
  }
}
```

**响应：** `204 No Content`。

**受保护的更新：**&#x200B;读取文档，准确保留当前ETag，并使用`If-Match: <quoted-etag-from-get>`发送预期的文档，而不是使用“仅创建”条件。 相同键的嵌套对象将被替换，因此包括更新`preferences`时要保留的所有嵌套首选项。

**确认：** GET相同的代理配置文件UUID，检查所需的密钥和所有保留的顶级密钥，并保留新的ETag。

**错误和警告：**&#x200B;不带条件的新文档PUT可以返回`400`和`expected etag not found`；无条件的现有文档PUT可以返回`409`和`document conflict`；过期/不匹配的标记或现有仅创建目标可以返回`412`和`precondition match failed`。 其他identity/UUID/header/content错误可能返回`400`。 遵循[配置文件前提条件和内容](#profile-preconditions-content-and-size)。 身份验证和授予失败：请参阅[权限](#authentication-and-permissions)。 仅有效的v2令牌无法建立xAPI访问权限。

### 端点12：POST/agents/profile

**目的：**&#x200B;创建/更新没有受保护PUT条件的应用程序配置文件文档。 仅当应用程序有意选择此并发行为时才使用。

| 项目 | 规则 |
| --- | --- |
| Prime 中的讲师 | `learner:xapi`；提供的代理必须是调用方。 |
| 管理员 | `admin:xapi`；提供的代理在帐户中必须符合条件。 |
| 请求正文 | 原始文档JSON；必填。 精确的JSON MIME浅层合并顶级密钥。 |
| 分页 | 无。 |
| 排序 | 无。 |
| 包括 | 不支持任一角色；仅原始xAPI/文档响应。 |
| 比率处理 | 此处未建立固定数字比率；请使用限制卷并遵循[限制指导](#server-errors-and-throttling)。 |

| 参数/标题 | 必填项 | 目的 |
| --- | --- | --- |
| `agent` | 是 | 已字符串化注册代理JSON。 |
| `profileId` | 是 | 此文档的UUID。 |
| `X-Experience-API-Version` | 是 | `1.0.3`. |
| `Content-Type` | JSON合并为“是” | 准确的`application/json`。 |
| `Authorization` | 是 | 匹配的xAPI授权。 |
| JSON身体 | 是 | 要写入的文档密钥。 |
| 条件标题 | 这里没有安全机制 | POST不强制使用提供的`If-Match`或`If-None-Match`。 对受保护的更新使用PUT。 |

**先决条件和替换条件：**&#x200B;选择预期注册的代理和文档UUID。 对于示例更新，首先从第11.2节创建/读取文档。 将自定义首选项值替换为您自己的应用程序支持的值。

**HTTP请求：**

```http
POST https://captivateprimelrs.adobe.com/api/xapi/agents/profile?agent=%7B%22mbox%22%3A%22mailto%3Axyzuser%40example.com%22%2C%22objectType%22%3A%22Agent%22%7D&profileId=77153109-e065-48ab-aafb-98a88eecdc51
X-Experience-API-Version: 1.0.3
Content-Type: application/json
Authorization: Bearer <access-token>
```

**准备粘贴的JSON：**

```json
{
  "preferredLanguage": "fr-FR"
}
```

**响应：** `204 No Content`。 `preferredLanguage`是自定义的外部应用程序首选项，不是ALM学习者区域设置设置。 使用此精确的JSON MIME，当仅提供`preferredLanguage`时，现有顶级`schemaVersion`和`preferences`将保留。

**确认：** GET文档，并验证新首选项以及您打算保留的密钥。 如果不存在任何文档，则提交的正文可以是新文档；不要采用服务器创建的默认首选项架构。

**错误和警告：**&#x200B;无效的代理、UUID、版本、JSON或不兼容的JSON/非JSON内容可以返回`400`。 不要期望过时的ETag保护能够免受POST。 遵循[配置文件内容/并发检查](#profile-preconditions-content-and-size)。 身份验证和授予失败：请参阅[权限](#authentication-and-permissions)。 仅有效的v2令牌无法建立xAPI访问权限。

### 端点13：DELETE/agents/profile

**目的：**&#x200B;删除所选应用程序配置文件文档。 此操作不会删除ALM用户或清除学习进度。

| 项目 | 规则 |
| --- | --- |
| Prime 中的讲师 | `learner:xapi`；提供的代理必须是调用方。 |
| 管理员 | `admin:xapi`；提供的代理在帐户中必须符合条件。 |
| 请求正文 | 仅查询：无正文。 |
| 分页 | 无。 |
| 排序 | 无。 |
| 包括 | 不支持任一角色；仅原始xAPI/文档响应。 |
| 比率处理 | 此处未建立固定数字比率；请使用限制卷并遵循[限制指导](#server-errors-and-throttling)。 |

| 参数/标题 | 必填项 | 目的 |
| --- | --- | --- |
| `agent` | 是 | 已字符串化注册代理JSON。 |
| `profileId` | 是 | 要删除的文档的UUID；从配置文件列表/读取或应用程序映射中获取。 |
| `X-Experience-API-Version` | 是 | `1.0.3`. |
| `Authorization` | 是 | 匹配的xAPI授权。 |
| 条件标题 | 未强制执行 | 请在删除前确认预期的UUID。 |

**HTTP请求：**

```http
DELETE https://captivateprimelrs.adobe.com/api/xapi/agents/profile?agent=%7B%22mbox%22%3A%22mailto%3Axyzuser%40example.com%22%2C%22objectType%22%3A%22Agent%22%7D&profileId=77153109-e065-48ab-aafb-98a88eecdc51
X-Experience-API-Version: 1.0.3
Authorization: Bearer <access-token>
```

**响应：** `204 No Content`。 已经缺少的有效UUID可以产生相同的无操作成功。

**确认：**&#x200B;列出代理配置文件，并检查预期的UUID是否不再存在。 后续的单文档GET可以为空`200`，因此不需要`404`来确认删除。

**错误和警告：**&#x200B;忽略`profileId`、UUID/Agent/version格式不正确或未经授权的代理标识可能返回`400`。 请勿省略UUID以尝试delete-all，也不要依赖DELETEETag标头进行并发保护。 遵循[配置文件检查](#profile-preconditions-content-and-size)。 身份验证和授予失败：请参阅[权限](#authentication-and-permissions)。 仅有效的v2令牌无法建立xAPI访问权限。

## 活动配置文件

活动配置文件存储活动的共享应用程序元数据，例如外部应用程序目标和估计持续时间。 它们不会更改作者模块、ALM课程完成要求或学习者等级。 帐户范围的文档访问与学习者特定的客服专员配置文件不同。

活动配置文件请求需要使用方案的绝对活动IRI，如`https:`或`urn:`。 在标识符完成语句中可以接受没有方案的已保存模块请求，但是该模块对Activity Profile请求无效。 不要只为了通过验证就附加方案：这将创建不同的活动标识。 为文档工作流程使用适当设计的绝对活动IRI，使其不同于原始模块标识符。

### 端点14：GET/activities/profile

**用途：**&#x200B;检索一个活动配置文件文档或列出其存储的文档UUID。

| 项目 | 规则 |
| --- | --- |
| Prime 中的讲师 | `learner:xapi`；帐户范围的活动文档请求。 |
| 管理员 | `admin:xapi`；帐户范围的活动文档请求。 |
| 请求正文 | 仅查询：无正文。 |
| 分页 | 没有page、offset或光标参数。 对于UUID列表省略`profileId`。 |
| 排序 | 没有排序参数；列表排序不是一种保证。 |
| 包括 | 不支持任一角色；仅原始xAPI/文档响应。 |
| 比率处理 | 此处未建立固定数字比率；请使用限制卷并遵循[限制指导](#server-errors-and-throttling)。 |

| 参数/标题 | 必填项 | 目的 |
| --- | --- | --- |
| `activityId` | 是 | 从模块/应用程序配置或现有活动记录中准确找到“活动IRI”。 |
| `profileId` | 否 | 单个文档的UUID；忽略列表。 |
| `since` | 否 | 文档更新时间应严格晚于ISO时间戳，以便进行列表检索。 |
| `X-Experience-API-Version` | 是 | `1.0.3`. |
| `Authorization` | 是 | 匹配的xAPI授权。 |

**清除列表请求：**

```http
GET https://captivateprimelrs.adobe.com/api/xapi/activities/profile?activityId=https%3A%2F%2Fapp.externalPlatform.com%2Factivity%2F66422d385d73557e2c85ce9c1111
```

**说明性列表响应：**

```json
[
  "314accc8-88d6-4f7b-8985-819170fc0a5b"
]
```

**检索列出的文档：**

```http
GET https://captivateprimelrs.adobe.com/api/xapi/activities/profile?activityId=https%3A%2F%2Fapp.externalPlatform.com%2Factivity%2F66422d385d73557e2c85ce9c1111&profileId=314accc8-88d6-4f7b-8985-819170fc0a5b
```

**说明性文档响应：**

```json
{
  "schemaVersion": 1,
  "estimatedMinutes": 20,
  "difficulty": "introductory",
  "objectives": [
    "Identify safe operating steps",
    "Complete the safety assessment"
  ]
}
```

`schemaVersion`、`estimatedMinutes`、`difficulty`和`objectives`是您的应用程序架构。 `objectives`是文本值的数组。 这些不是ALM技能标识符，也不是覆盖作者课程持续时间的方式。 填充的响应可以包括存储的MIME类型、ETag和Last-Modified；保留精确引用的ETag以进行PUT。

**错误和警告：**&#x200B;无效的IRI/UUID/date/version或未知查询键可返回`400`；缺少的有效文档UUID可返回空`200`，空列表可返回`[]`。 为独立的代理/活动文档保留独立的UUID，并在周围应用程序中强制执行文档访问。 遵循[配置文件内容检查](#profile-preconditions-content-and-size)。 身份验证和授予失败：请参阅[权限](#authentication-and-permissions)。 仅有效的v2令牌无法建立xAPI访问权限。

### 端点15：PUT/activities/profile

**目的：**&#x200B;创建或更新具有受保护请求的共享活动文档。 精确的JSON MIME浅层合并顶级密钥。

| 项目 | 规则 |
| --- | --- |
| Prime 中的讲师 | `learner:xapi`；帐户范围的活动文档请求。 |
| 管理员 | `admin:xapi`；帐户范围的活动文档请求。 |
| 请求正文 | 原始文档JSON；必填。 |
| 分页 | 无。 |
| 排序 | 无。 |
| 包括 | 不支持任一角色；仅原始xAPI/文档响应。 |
| 比率处理 | 此处未建立固定数字比率；请使用限制卷并遵循[限制指导](#server-errors-and-throttling)。 |

| 参数/标题 | 必填项 | 目的 |
| --- | --- | --- |
| `activityId` | 是 | 确切的活动IRI。 |
| `profileId` | 是 | 用于创建的全新UUID；用于更新的此文档的UUID。 |
| `X-Experience-API-Version` | 是 | `1.0.3`. |
| `Content-Type` | JSON合并为“是” | 准确的`application/json`。 |
| `If-None-Match` | 用于创建 | `*`用于仅创建处理。 |
| `If-Match` | 用于更新 | GET中确切引用的ETag。 |
| `Authorization` | 是 | 匹配的xAPI授权。 |
| JSON身体 | 是 | 应用程序文档本身。 |

**前提条件和替换：**&#x200B;确定活动，为新文档使用新的独立配置文件UUID，并在外部应用程序中批准自定义元数据架构。 这些写入操作不是“作者”配置工作流程。

**仅创建HTTP请求：**

```http
PUT https://captivateprimelrs.adobe.com/api/xapi/activities/profile?activityId=https%3A%2F%2Fapp.externalPlatform.com%2Factivity%2F66422d385d73557e2c85ce9c1111&profileId=314accc8-88d6-4f7b-8985-819170fc0a5b
X-Experience-API-Version: 1.0.3
Content-Type: application/json
If-None-Match: *
Authorization: Bearer <access-token>
```

**准备粘贴的JSON：**

```json
{
  "schemaVersion": 1,
  "estimatedMinutes": 20,
  "difficulty": "introductory",
  "objectives": [
    "Identify safe operating steps",
    "Complete the safety assessment"
  ]
}
```

**响应：** `204 No Content`。 对于更新，请GET当前文档，并用其确切的引号`If-Match` ETag替换仅创建条件。

**确认：** GET文档，检查元数据和保留的顶级密钥，并保留更新的ETag。

**错误和警告：**&#x200B;不带条件的新PUT可以返回带有`expected etag not found`的`400`；现有无条件PUT可以返回带有`document conflict`的`409`；过时的标记或现有仅创建目标可以返回带有`precondition match failed`的`412`。 超大的Activity文档可以返回`403`；适用大小取决于帐户，不得从其他终结点推断。 其他IRI/UUID/header/JSON错误可能返回`400`。 遵循[配置文件条件和大小检查](#profile-preconditions-content-and-size)。 身份验证和授予失败：请参阅[权限](#authentication-and-permissions)。 仅有效的v2令牌无法建立xAPI访问权限。

### 终结点16：POST/activities/profile

**用途：**&#x200B;在不使用PUT提供的保护条件的情况下写入应用程序元数据。

| 项目 | 规则 |
| --- | --- |
| Prime 中的讲师 | `learner:xapi`；帐户范围的活动文档请求。 |
| 管理员 | `admin:xapi`；帐户范围的活动文档请求。 |
| 请求正文 | 原始JSON文档；必填。 精确的JSON MIME浅层合并顶级密钥。 |
| 分页 | 无。 |
| 排序 | 无。 |
| 包括 | 不支持任一角色；仅原始xAPI/文档响应。 |
| 比率处理 | 此处未建立固定数字比率；请使用限制卷并遵循[限制指导](#server-errors-and-throttling)。 |

| 参数/标题 | 必填项 | 目的 |
| --- | --- | --- |
| `activityId` | 是 | 确切的活动IRI。 |
| `profileId` | 是 | 此应用程序文档的UUID。 |
| `X-Experience-API-Version` | 是 | `1.0.3`. |
| `Content-Type` | JSON合并为“是” | 准确的`application/json`。 |
| `Authorization` | 是 | 匹配的xAPI授权。 |
| JSON身体 | 是 | 自定义文档值。 |
| 条件标题 | 未强制执行 | 如果更新需要ETag保护，请使用PUT。 |

**先决条件和替换：**&#x200B;首先确定活动和文档UUID。 在此示例中，从第12.2节创建/读取文档；将自定义估计分钟值替换为应用程序要显示的值。

**HTTP请求：**

```http
POST https://captivateprimelrs.adobe.com/api/xapi/activities/profile?activityId=https%3A%2F%2Fapp.externalPlatform.com%2Factivity%2F66422d385d73557e2c85ce9c1111&profileId=314accc8-88d6-4f7b-8985-819170fc0a5b
X-Experience-API-Version: 1.0.3
Content-Type: application/json
Authorization: Bearer <access-token>
```

**准备粘贴的JSON：**

```json
{
  "estimatedMinutes": 25
}
```

**响应：** `204 No Content`。 使用完全相同的JSON MIME，保留其他顶级元数据密钥。 此自定义估计不会更新ALM成绩单时间或作者课程持续时间。

**确认：** GET相同的文档并检查估计密钥和保留的密钥。

**错误和警告：**&#x200B;无效的IRI/UUID/version/JSON或不兼容的内容类型可以返回`400`；过大的活动配置文件数据可以返回`403`。 POST不强制执行提供的ETag条件。 遵循[配置文件内容/并发/大小检查](#profile-preconditions-content-and-size)。 身份验证和授予失败：请参阅[权限](#authentication-and-permissions)。 仅有效的v2令牌无法建立xAPI访问权限。

### 端点17：DELETE/activities/profile

**目的：**&#x200B;删除所选应用程序元数据文档，而不删除“活动”、“模块”、“课程”或“学习语句”。

| 项目 | 规则 |
| --- | --- |
| Prime 中的讲师 | `learner:xapi`；帐户范围的活动文档请求。 |
| 管理员 | `admin:xapi`；帐户范围的活动文档请求。 |
| 请求正文 | 仅查询：无正文。 |
| 分页 | 无。 |
| 排序 | 无。 |
| 包括 | 不支持任一角色；仅原始xAPI/文档响应。 |
| 比率处理 | 此处未建立固定数字比率；请使用限制卷并遵循[限制指导](#server-errors-and-throttling)。 |

| 参数/标题 | 必填项 | 目的 |
| --- | --- | --- |
| `activityId` | 是 | 确切的活动IRI。 |
| `profileId` | 是 | 文档列表/读取或应用程序映射中的UUID。 |
| `X-Experience-API-Version` | 是 | `1.0.3`. |
| `Authorization` | 是 | 匹配的xAPI授权。 |
| 条件标题 | 未强制执行 | 请在删除之前验证目标文档。 |

**HTTP请求：**

```http
DELETE https://captivateprimelrs.adobe.com/api/xapi/activities/profile?activityId=https%3A%2F%2Fapp.externalPlatform.com%2Factivity%2F66422d385d73557e2c85ce9c1111&profileId=314accc8-88d6-4f7b-8985-819170fc0a5b
X-Experience-API-Version: 1.0.3
Authorization: Bearer <access-token>
```

**响应：** `204 No Content`，包括已缺少有效UUID的no-op。

**确认：**&#x200B;列出活动配置文件并确认所选UUID不存在。 删除后，单个读取可返回空`200`。

**错误和警告：**&#x200B;缺少/格式错误的UUID、无效的IRI/版本或请求处理可能返回`400`。 请勿忽略`profileId`以尝试全部删除操作。 条件标题不会强制执行。 遵循[配置文件检查](#profile-preconditions-content-and-size)。 身份验证和授予失败：请参阅[权限](#authentication-and-permissions)。 仅有效的v2令牌无法建立xAPI访问权限。

## 关于

### 终结点18：GET/关于

**目的：**&#x200B;发现LRS支持的xAPI版本。 这不是活动详细信息读取或令牌权限测试。

| 项目 | 规则 |
| --- | --- |
| Prime 中的讲师 | 此公开版本响应没有特定于学习者的数据或所需的学习者授权。 |
| 管理员 | 此公共版本响应没有管理员特定的数据或需要管理员授权。 |
| 请求正文 | 仅查询：无正文。 |
| 分页 | 无。 |
| 排序 | 无。 |
| 包括 | 不支持任一角色；仅原始xAPI/文档响应。 |
| 比率处理 | 此处未建立固定数字比率；请使用限制卷并遵循[限制指导](#server-errors-and-throttling)。 |

| 参数/标题 | 必填项 | 目的 |
| --- | --- | --- |
| 查询参数 | 无 | 不需要标识符或过滤器。 |
| `X-Experience-API-Version` | 对于关于，否 | 版本发现不需要先猜测版本。 |
| `Authorization` | 此版本响应的否 | 成功的“关于”响应不会授权受保护的xAPI请求。 |
| `Accept` | 推荐 | `application/json`. |

**HTTP请求：**

```http
GET https://captivateprimelrs.adobe.com/api/xapi/about
Accept: application/json
```

**响应：** `200 OK`：

```json
{
  "version": [
    "1.0.3"
  ]
}
```

`version`是受支持的xAPI版本字符串的数组，而不是单个字符串、语句UUID或ALM API主版本。 不需要语句形响应、`included`图形或返回的版本标头来分析此响应。

**确认：**&#x200B;对受保护的请求版本头使用报告的受支持版本，然后通过受保护的读取验证实际的xAPI授权。

**错误和警告：**&#x200B;端点/网络/服务器错误与学习者授权是分开的。 使用[服务器错误指导](#server-errors-and-throttling)验证帐户LRS URL和服务可用性。 额外筛选器不会添加相关资源，也不会将“关于”展开到帐户/活动信息中。

## 响应导航并提供支持

### 包括对每个操作和角色的支持

xAPI语句包含它们自己的操作者、谓词、对象、结果和上下文结构。 配置文件返回文档或UUID列表。 这些不是v2关系图形，添加`include`不会检索xAPI响应的ALM课程、用户或注册。

| 操作 | 学习者包括 | 管理员包括 | 正确的响应系列 |
| --- | --- | --- | --- |
| POST/语句 | 不支持 | 不支持 | 通常为UUID数组；现有记录处理不能返回任何正文。 |
| PUT/语句 | 不支持 | 不支持 | 204无尸体。 |
| GET/语句 | 不支持 | 不支持 | 一个语句或具有可选`more`的`statements`集合。 |
| GET/代理 | 不支持 | 不支持 | 个人对象；名称和标识数组。 |
| GET/活动 | 不支持 | 不支持 | 活动对象。 |
| GET/agents/profile | 不支持 | 不支持 | 原始文档或UUID列表。 |
| PUT/agents/profile | 不支持 | 不支持 | 204无正文或错误。 |
| POST/agents/profile | 不支持 | 不支持 | 204无正文或错误。 |
| DELETE/agents/profile | 不支持 | 不支持 | 204无正文或错误。 |
| GET/activities/profile | 不支持 | 不支持 | 原始文档或UUID列表。 |
| PUT/activities/profile | 不支持 | 不支持 | 204无正文或错误。 |
| POST/activities/profile | 不支持 | 不支持 | 204无正文或错误。 |
| DELETE/activities/profile | 不支持 | 不支持 | 204无正文或错误。 |
| GET/activities/state | 不支持 | 不支持 | 原始状态文档或匹配的UUID列表。 |
| PUT/活动/状态 | 不支持 | 不支持 | 204无正文；现有国家UUID可能会发生冲突。 |
| POST/活动/状态 | 不支持 | 不支持 | 204文件写入后没有正文。 |
| DELETE/活动/状态 | 不支持 | 不支持 | 不包含正文的204；省略stateId时的范围不同。 |
| GET/关于 | 不支持 | 不支持 | `version`阵列。 |

对于具有已定义的查询白名单的xAPIGET端点，未知`include`参数可以返回`400`。 缺少include功能并不表示相应的ALM资源不存在。 通过单独授权的v2端点检索该资源。

### 发现从v2到IRI模块

此支持工作流程使用&#x200B;**v2**，而不是xAPI基础。 **学习者：** `learner:read`，用于可访问的课程。 帐户课程的&#x200B;**管理员：** `admin:read`。 保留相同的帐户区域并单独验证两个上下文。

下面的ID是说明性的。 使用为您的帐户返回的ID；不要通过连接这些示例段来构造真正的注册或模块资源。 显示的JSON缩写为导航键；省略不相关的响应字段。

**步骤1：阅读课程，但不包含。**

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:70001
Accept: application/vnd.api+json
Authorization: Bearer <v2-access-token>
```

**缩写响应：**

```json
{
  "data": {
    "id": "course:70001",
    "type": "learningObject",
    "attributes": {
      "loType": "course"
    },
    "relationships": {
      "instances": {
        "data": [
          {
            "id": "course:70001_71001",
            "type": "learningObjectInstance"
          }
        ]
      }
    }
  }
}
```

读取`data.id`和`data.type`。 `data.attributes.loType`描述ALM学习对象。 `data.relationships.instances.data`是链接对象的数组：每个对象都有一个`id`和一个`type`。 这是链接，不是完整的实例数据。

**步骤2：包括实例。**

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:70001?include=instances
```

**缩写响应：**

```json
{
  "data": {
    "id": "course:70001",
    "type": "learningObject",
    "attributes": {
      "loType": "course"
    },
    "relationships": {
      "instances": {
        "data": [
          {
            "id": "course:70001_71001",
            "type": "learningObjectInstance"
          }
        ]
      }
    }
  },
  "included": [
    {
      "id": "course:70001_71001",
      "type": "learningObjectInstance",
      "relationships": {
        "loResources": {
          "data": [
            {
              "id": "course:70001_71001_72001_1",
              "type": "learningObjectResource"
            }
          ]
        }
      }
    }
  ]
}
```

查找其&#x200B;**类型和ID均与**&#x200B;目标实例的链接匹配的包含对象。 不要选择`included`中的第一个项目或仅按`id`匹配。 读取该实例`relationships.loResources.data`以发现其模块资源。

**第3步：展开嵌套模块路径。**

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:70001?include=instances.loResources
```

**缩写响应：**

```json
{
  "data": {
    "id": "course:70001",
    "type": "learningObject",
    "attributes": {
      "loType": "course"
    },
    "relationships": {
      "instances": {
        "data": [
          {
            "id": "course:70001_71001",
            "type": "learningObjectInstance"
          }
        ]
      }
    }
  },
  "included": [
    {
      "id": "course:70001_71001",
      "type": "learningObjectInstance",
      "relationships": {
        "loResources": {
          "data": [
            {
              "id": "course:70001_71001_72001_1",
              "type": "learningObjectResource"
            }
          ]
        }
      }
    },
    {
      "id": "course:70001_71001_72001_1",
      "type": "learningObjectResource",
      "attributes": {
        "resourceType": "Activity",
        "resourceSubType": "XAPI"
      },
      "relationships": {
        "resources": {
          "data": [
            {
              "id": "course:70001_71001_72001_1_resource",
              "type": "resource"
            }
          ]
        }
      }
    }
  ]
}
```

使用`(type, id)`匹配模块链接。 对于xAPI活动模块，检查`resourceType: Activity`和`resourceSubType: XAPI`返回的模块属性。 读取其`relationships.resources.data`，它将链接到实际资源。 属性是对象上的值；关系是到另一个资源的链接。

**步骤4：展开到资源并复制活动IRI。**

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:70001?include=instances.loResources.resources
```

**缩写响应：**

```json
{
  "data": {
    "id": "course:70001",
    "type": "learningObject",
    "attributes": {
      "loType": "course"
    },
    "relationships": {
      "instances": {
        "data": [
          {
            "id": "course:70001_71001",
            "type": "learningObjectInstance"
          }
        ]
      }
    }
  },
  "included": [
    {
      "id": "course:70001_71001",
      "type": "learningObjectInstance",
      "relationships": {
        "loResources": {
          "data": [
            {
              "id": "course:70001_71001_72001_1",
              "type": "learningObjectResource"
            }
          ]
        }
      }
    },
    {
      "id": "course:70001_71001_72001_1",
      "type": "learningObjectResource",
      "attributes": {
        "resourceType": "Activity",
        "resourceSubType": "XAPI"
      },
      "relationships": {
        "resources": {
          "data": [
            {
              "id": "course:70001_71001_72001_1_resource",
              "type": "resource"
            }
          ]
        }
      }
    },
    {
      "id": "course:70001_71001_72001_1_resource",
      "type": "resource",
      "attributes": {
        "contentType": "Activity",
        "location": "https://app.externalPlatform.com/activity/66422d385d73557e2c85ce9c1111"
      }
    }
  ]
}
```

遵循课程实例与模块与资源之间相同的`(type, id)`匹配。 在匹配的资源上，读取&#x200B;**`attributes.location`**&#x200B;并将其与保存的作者xAPI模块IRI进行比较。 这是要用作完成语句活动`object.id`的值，或在相关xAPI查询中用作`activity`/`activityId`的值。 资源`id`不能替换`location`。

虚线包含路径是v2中的遍历路径；它不是xAPI筛选器。 由于资源配置、帐户、角色或请求的视图，相关数据可能不可用或不存在。 缺少链接不能证明对象从未存在。 包含的数据为空或缺失不会授权调用方使用其他角色令牌或制造IRI。

### 正确阅读本机xAPI JSON

| 响应 | 何处阅读 | 身份/导航规则 |
| --- | --- | --- |
| POST声明 | 顶级UUID数组 | 每个值都是一个语句标识；在单独授权的读取中将其用作`statementId`。 |
| 单语句GET | 顶级`id`、`actor`、`verb`、`object`、`result`、`context` | 没有`data`包装器。 在解释`object.id`之前阅读实际的`object.objectType`。 |
| 语句集合 | `statements[]`和可选的`more` | 阅读每条原始语句。 按照返回的继续操作；不需要v2 `links.next`或`included`图形。 |
| 活动对象 | `id`，`objectType`，可选`definition` | ID是IRI。 定义包含语言映射和可选交互/扩展数据。 |
| 代理对象 | `objectType`，`mbox`，可选`name` | 学习者陈述的邮箱IFI；不是数字的ALM用户ID。 |
| StatementRef对象 | `objectType: StatementRef`, `id` | ID是语句UUID，而不是Activity IRI。 |
| SubStatement对象 | `objectType: SubStatement`, `actor`, `verb`, `object` | 嵌入式语句；无单独的独立LRS记录ID。 |
| 人员GET/客服专员 | `objectType: Person`，数组，如`name`和`mbox` | 组合信息，而不是具有标量标识属性的代理。 |
| 配置文件ID列表 | 顶级UUID数组 | 查找并保留目标应用程序文档UUID。 |
| 个人资料文档 | 正文加存储`Content-Type`、ETag和上次修改时间（填充时） | 根据MIME和您的架构进行分析。 200可以是空的。 |
| 状态UUID列表 | 顶级UUID数组 | 使用正确的代理/活动/注册列表和应用程序映射；无JSON:API类型/ID联接。 |
| 州文档 | 原始正文加上Content-Type、ETag和Last-Modified（填充后上次修改） | 应用程序定义的架构。 空200表示没有文档。 查询标识值不是正文包络字段。 |
| 关于 | `version[]` | 仅支持的版本字符串。 |

对于没有显式对象类型的活动形状语句对象，请使用活动解释。 对于代理和组对象，标识可以使用邮箱字段和成员，而不是活动ID。 不要尝试在这些本机xAPI模型间使用一个通用`(type, id)`连接： `(type, id)`规则适用于支持的v2关系图形。

可选属性可以不存在。 不将不存在`result.success`与失败、不存在`result.completion`与重置进度的命令等同或不存在`definition`与无效的活动ID等同。 在存档完整记录时，请读取实际响应并保留未知的应用程序扩展密钥。

## 错误和故障排除

使用HTTP状态、响应内容类型、可用消息以及要调用的操作/角色。 某些故障没有正文，而某些消息是纯文本。 不需要每次失败都与v2 `errors`数组匹配或具有通用的命名xAPI错误代码。 在共享错误之前，将授权值、个人信息、受保护的URL和诊断详细信息标记为密文。

以下每个条件均指向具有负责集成/UI所有者的有序过程。

| 条件 | HTTP/状态或可用消息 | 有序过程 |
| --- | --- | --- |
| 缺少授权、已过期授权或未批准授权 | 401；授权失败可以表示`Approved scopes doesn't have permission to access this resource`。 | [15.1身份验证和权限](#authentication-and-permissions)。 |
| xAPI版本错误或缺少强制标头 | 400人，可能是空尸。 | [15.2请求格式](#headers-query-values-and-json)。 |
| 未知的查询键、v2页/包含/排序参数或不兼容的单ID筛选器 | 400人，可能是空尸。 | [15.2请求格式](#headers-query-values-and-json)。 |
| JSON格式错误、值类型错误、扩展键无效、语言标记、分数或持续时间 | 400人，可能是空尸。 | [15.2请求格式](#headers-query-values-and-json)。 |
| 未知/不合格客服专员或学习者角色不匹配 | 400；GET/agents在失败时可以返回`{}`。 | [15.3标识/配置](#identity-course-and-activity-checks)。 |
| 未存储帐户的活动 | 404. | [15.3标识/配置](#identity-course-and-activity-checks)。 |
| 语句UUID缺失、无效或找不到 | 无效的输入可以返回400；不存在的正常记录可以返回404。 | [15.4 ID和重复项](#statement-ids-duplicates-and-voiding)。 |
| PUT正文ID与查询语句ID不同或在批处理中出现重复ID | 400. | [15.4 ID和重复项](#statement-ids-duplicates-and-voiding)。 |
| 现有UUID与提交的语句冲突 | 409，通常没有填充的语句响应。 | [15.4 ID和重复项](#statement-ids-duplicates-and-voiding)。 |
| 读取作废的原始资料或学习者无效读取的错误方法 | Normal-ID失效读取可返回404；无效/受限的失效读取可返回400。 | [15.4失效](#statement-ids-duplicates-and-voiding)。 |
| 新配置文件PUT没有条件 | 400；可返回`expected etag not found`。 | [15.5配置文件先决条件](#profile-preconditions-content-and-size)。 |
| 现有配置文件PUT没有条件 | 409；可返回`document conflict`。 | [15.5配置文件先决条件](#profile-preconditions-content-and-size)。 |
| Profile If-Match过时或仅创建目标已存在 | 412；可返回`precondition match failed`。 | [15.5配置文件先决条件](#profile-preconditions-content-and-size)。 |
| 配置文件UUID/JSON/内容类型无效，或者DELETE省略了其UUID | 400. | [15.5个人资料内容](#profile-preconditions-content-and-size)。 |
| 超大活动配置文件 | 403；大小拒绝消息可能提及大于1MB的内容。 确认实际适用的帐户限制，而不是将该措辞视为通用阈值。 | [15.5配置文件大小](#profile-preconditions-content-and-size)。 |
| 服务器处理失败 | 500或其他服务错误。 | [15.6服务器错误](#server-errors-and-throttling)。 |
| 请求限制，当返回时 | 429；提供后请遵循Retry-After。 | [15.6限制](#server-errors-and-throttling)。 |
| 语句已存储，但模块/课程未完成 | 可能是HTTP成功，而不是错误信封。 | [15.3标识/配置](#identity-course-and-activity-checks)。 |
| 状态PUT重复使用现有UUID | 409；可以返回现有文档文本。 | [状态疑难解答](#state-errors-and-troubleshooting)；对已知文档更新使用POST。 |
| 状态标识、UUID、正文、MIME或列表查询无效 | 400个，通常是空的。 | [状态疑难解答](#state-errors-and-troubleshooting)；无UI设置修复格式错误。 |
| 状态DELETE省略或清空stateId | 可以删除收藏夹，而不是重试单个文档。 | 发送前在[状态DELETE](#endpoint-9-delete-activitiesstate)中确认预期的范围和批准。 |
| 成功的空结果 | 语句查询可以有`statements: []`；配置文件/状态列表可以是`[]`；单个缺失文档可以是空的200；缺失UUID的DELETE可以是204。 | 在应用错误过程之前，请检查预期的响应形状。 |

省略敏感诊断的简写授权失败可能如下所示：

```json
{
  "status": "UNAUTHORIZED",
  "title": "Execution Error",
  "source": {
    "info": "Approved scopes doesn't have permission to access this resource"
  }
}
```

`status`说明授权结果，`title`说明响应，`source.info`说明授权失败。 请勿从完整响应中复制或共享令牌或诊断URL。

### 身份验证和权限

**所有者：**&#x200B;集成开发人员，用于请求/令牌处理；集成管理员，用于应用程序权限。 作者无法通过更改模块来修复OAuth授予。

1. 确认请求使用正确的区域LRS URL和当前的持有者令牌，且没有意外的空格或备用帐户凭据。
2. 确认有效的令牌角色是预期的学习者或管理员。 角色选择器或管理员UI角色不是已授予xAPI范围的证明。
3. **集成管理员UI：**&#x200B;打开&#x200B;**应用程序**，选择集成，然后检查预期的特定于角色的xAPI读取/写入权限。 请勿替换仅v2授权。
4. 完成`learner:xapi`或`admin:xapi`的批准授权流；获取并验证相应的凭据。 不要假定刷新会添加缺少的授权。
5. 在发送完成或GET写入之前，请重试小型的受保护文档。 如果仍然失败，请仅与您的支持所有者共享密文状态/消息和操作/角色。

### 标题、查询值和JSON

**所有者：**&#x200B;集成开发人员。 不存在用于修复格式错误的JSON、编码错误的查询、错误的版本头或无效值类型的管理员或作者UI设置。

1. 将HTTP方法、xAPI路径、所需的版本头以及正文系列与端点表匹配。 在缩写的GET示例上保留标准标头。
2. 删除未知查询键，包括v2 `page[...]`、`sort`、`ids`和`include`。 对于单个语句ID，请删除集合过滤器，并且不要同时提供正常和失效的ID。
3. 检查Agent JSON是否以URL编码一次。 根据参数表检查UUID、日期时间、正页限制和布尔值。
4. 验证JSON语法和值类型： `object`而不是虚构的信封；布尔型完成/成功；数值分数；数组的数组；语言映射值作为字符串。 省略未知的可选值，而不是将空值插入到普通语句字段中。
5. 检查分数界限和缩放范围；使用已用过ISO持续时间，如`PT12M30S`；对扩展键和预期的JSON值类型使用完整IRI。
6. 仅重试已更正的请求。 如果已经接受写入，请在重新发送之前验证其原始UUID。

### 身份、课程和活动检查

**所有者：**&#x200B;注册学习者和注册的管理员；模块IRI和发布的作者；匹配请求标识的集成开发人员。

1. **管理员UI >“用户”>“内部/外部”：**&#x200B;确认邮箱属于此帐户中预期的已注册合格学习者。 请勿使用不相关的测试电子邮件或其他帐户中的用户。
2. 将邮箱与学习者呼叫的有效令牌持有者进行比较。 在可选的讲师/团队/对象位置中检查客服专员身份；添加上下文不会绕过身份验证。
3. **作者UI >课程>活动模块：**&#x200B;确认保存的xAPI模块IRI、xAPI模块类型和发布。 准确复制IRI，而不使用复合资源ID或外部启动URL而不进行检查。
4. **管理员课程/注册工作流程：**&#x200B;验证预期的学习者注册和课程实例，特别是当涉及多个实例或周期性课程时。 注册UUID不是自动实例选择器。 当学习者具有小学注册和其他注册时，发送`courseInstanceId`扩展；查看课程中多个注册的[6.11学习者](#learners-with-more-than-one-enrollment-in-a-course)。
5. 阅读存储的陈述，比较其使用者/IRI/结果，然后检查模块和其他课程完成要求。 如果未解析ALM映射，有效的LRS记录可以保留为信息记录。
6. 对于活动GET404，确认相关活动已实际记录在此帐户中。 模块发布本身不能证明LRS活动详细信息存在。
7. 对于报告差异，让管理员比较正确期间的xAPI活动报告和学习者成绩单。 在更改任何作者设置之前，请检查提供的缩放/原始/最大值。

### 对帐单ID、重复项和失效项

**所有者：**&#x200B;集成开发人员；管理员/支持所有者仅适用于单独批准的ALM进度校正工作流程。 没有UI设置可以修复格式错误或重复使用的语句UUID。

1. 从原始POST响应、先前检索到的语句或原始事件日志中恢复预期的UUID。 请勿通过课程、用户或注册ID伪造。
2. 对于PUT，将可选正文`id`与查询`statementId`进行比较。 对于批处理操作，请移除该请求中的重复ID。
3. 如果事件UUID已存在，请检索授权的原始事件并比较预期的事件。 不要使用PUT来编辑存储的事件，并且不要仅为了避免冲突而用新的UUID重试同一事件。
4. 在模糊超时、混合批处理或204POST响应后，请先验证每个预期的原始UUID，然后再确定需要重新发送的内容。
5. 对于已作废的原稿，请将其对应的UUID与新的作废语句UUID区分开来。 不要使用常规`statementId`筛选器请求它。 管理员已失效的检索使用`voidedStatementId`；使用该筛选器的学习者读取受到限制。
6. **管理员/作者UI：**&#x200B;没有模块设置会使语句撤消或更改UUID。 如果ALM进度需要更正，请协调单独支持的管理工作流程；撤消记录不会撤消已处理的学习效果。

### 配置文件先决条件、内容和大小

**所有者：**&#x200B;针对文档标识、架构、内容和并发性的集成开发人员；访问授权的集成管理员；对适用的服务大小限制的ALM支持。 这些文档不是“作者”课程设置。

1. 从预期配置文件列表或应用程序映射中获取UUID。 使其不同于其他所有独立的“客服专员/活动”文档。 在更新或删除之前确认代理/活动上下文和权限。
2. 对于创建，发送包含`If-None-Match: *`的全新UUID。 对于现有文档PUT，请GET当前文档，并将其精确引用的ETag复制到`If-Match`。
3. 在409/412号，重新阅读文件并调节预期更改。 请勿仅为了强制覆盖而放弃前提条件。 POST和DELETE不会强制实施播发条件，因此请酌情使用受保护的PUT。
4. 对JSON对象合并使用准确的`Content-Type: application/json`。 请勿无意中在JSON和其他内容类型之间切换。 替换该顶级键时，包括所有预期的嵌套对象/数组内容。
5. 对于过大的活动配置文件，请删除不必要的内容或将应用程序设计拆分为具有不同UUID且适当独立的文档。 请求ALM支持确认帐户限制；管理员/作者UI字段不会覆盖服务负载大小拒绝。
6. 对于成功GET的空文档，请处理缺失的文档，而不是解析不存在的JSON正文。 对于DELETE，请保留所需的UUID，并通过列表确认删除。
7. **集成管理员UI：**&#x200B;仅当授权/授权问题失败时，才检查应用程序权限。 请勿将令牌更改视为无效JSON或过期ETag的补救措施。

### 服务器错误和限制

**所有者：**&#x200B;集成开发人员，用于重试规范；集成管理员，用于支持协调；ALM支持，用于解决持久性服务失败或帐户限制问题。 没有针对服务器故障的作者UI修复。

1. 记录HTTP状态、操作、时间和任何安全关联标识符；将令牌、个人记录和受保护的诊断URL标记为密文。
2. 如果速率响应包括“重试次数”，请遵循该响应。 否则，请使用有界回退并减少并行请求量，而不是立即重复。
3. 在适当的时候重试读取。 对于写操作，首先阅读/检查原始UUID或文档状态，以避免创建其他学习事件或应用持续时间两次。
4. 保留相同的事件UUID和预期的有效负载以进行合理重试。 请不要重试400、409或412，就好像它们是临时服务器错误一样。
5. 如果故障仍然存在，请让集成管理员与ALM支持团队进行协调。 提供密文后的操作/角色/状态和相关配置事实，而不是凭据。

## 常见工作流程和启动检查

### 完成模块，然后检索并报告记录

1. 集成管理员会批准特定于角色的xAPI授权；作者发布xAPI模块；管理员注册测试学习者。
2. 使用授权设置/读取工作流程发现准确的当前模块IRI和注册学习者邮箱。
3. 使用实际值POST完成示例一次。 保留返回的事件UUID。
4. GET确切的语句，并确认输入结果以及生成的存储元数据。
5. 确认模块结果和其余课程要求，然后生成管理员xAPI活动报告。
6. 根据您的保留和隐私政策存档记录。

### 录制更丰富的问题级互动

对于不同的问题，使用单独的Activity IRI。 下面的问题标识符和本地选项ID由您的活动提供者定义；任何ALM端点都不会自动发出它们。 不要用问题IRI替换整个模块IRI，并假定模块完成仍然会被映射。

**方法和路径：** `POST https://captivateprimelrs.adobe.com/api/xapi/statements`。 **权限：**&#x200B;拥有调用方邮箱的学习者`learner:xapi`或拥有合格帐户代理的管理员`admin:xapi`。 **先决条件：**&#x200B;已批准的xAPI授权、已注册的代理和商定的问题/响应架构。 替换事件UUID、邮箱、问题IRI、选项和时间戳。

**准备粘贴的JSON：**

```json
{
  "id": "6f7cf43d-2907-4f77-a6e8-bc7b4fab2e44",
  "actor": {
    "mbox": "mailto:xyzuser@example.com",
    "objectType": "Agent"
  },
  "verb": {
    "id": "http://adlnet.gov/expapi/verbs/answered",
    "display": {
      "en-US": "answered"
    }
  },
  "object": {
    "id": "https://example.com/xapi/activities/safety-check-question-1",
    "objectType": "Activity",
    "definition": {
      "name": {
        "en-US": "Safety check"
      },
      "type": "http://adlnet.gov/expapi/activities/cmi.interaction",
      "interactionType": "choice",
      "correctResponsesPattern": [
        "stop"
      ],
      "choices": [
        {
          "id": "stop",
          "description": {
            "en-US": "Stop and complete the safety check"
          }
        },
        {
          "id": "continue",
          "description": {
            "en-US": "Continue without checking"
          }
        }
      ]
    }
  },
  "result": {
    "response": "stop",
    "success": true,
    "duration": "PT8S"
  },
  "timestamp": "2026-01-15T10:20:00.000Z"
}
```

`answered`标识操作；`definition.type`标识交互Activity；`interactionType: choice`选择选择格式；`correctResponsesPattern`列出正确的本地响应字符串；`choices`定义选项`id`和语言映射`description`；`result.response: stop`是实际选择的本地ID。 `success: true`描述了响应结果，`duration: PT8S`为8秒。 这些选项ID都不是语句UUID或ALM用户ID。

**确认：**&#x200B;保留新的UUID并GET确切的记录。 检查所选的响应和交互定义。 这是详细的学习记录，而不是课程创建请求，也不保证ALM会创建相应的测验问题/报告列。

### 添加自定义元数据，而无需发明分级指令

1. 对一个实际事件重复使用展开的完成设计；仅选择相关属性。
2. 将内容元数据放在`object.definition.extensions`中，将环境放在`context.extensions`中，将结果度量放在`result.extensions`中。
3. 使用批准的IRI键和有文档记录的稳定JSON值形状。 当标准结果/上下文字段已经表示含义时，应首选它们。
4. 使用语句GET确认确切存储的键和值。 对自定义度量使用下游报告逻辑，而不是假设ALM将每个键作为过滤器、分数、技能或成绩单列进行公开。

### 维护应用程序配置文件

1. 选择相应的“Agent（客服专员）”或“Activity Profile（活动配置文件）”系列。 请勿用作未记录的ALM用户/课程设置终结点。
2. 为一个文档生成一个独立的配置文件UUID；将映射保留在您的应用程序中。
3. 使用PUT和`If-None-Match: *`创建；GET并保留当前ETag。
4. 对于更新，请使用具有确切的当前`If-Match`和预期的JSON密钥的PUT。 在替换嵌套对象/数组的顶级键之前协调这些对象/数组。
5. GET以确认新内容和ETag。 仅当应用程序有意接受无保护合并时，才使用“POST”。
6. 仅删除预期的UUID，然后检查相关的配置文件列表。

### 在不假定进度重置的情况下使不正确的学习记录失效

失效记录会使之前的学习记录失效；它不是ALM模块重置。 仅在批准的更正工作流程中使用它。 语句不能使其本身失效或使其本身为失效语句的语句失效。 学习者所有权检查仍适用。

**方法和路径：** `POST https://captivateprimelrs.adobe.com/api/xapi/statements`。 **权限：** `learner:xapi`用于授权更正调用方记录，或`admin:xapi`用于授权帐户更正。 **先决条件：**&#x200B;通过授权声明GET检索原始图像，确认其实际UUID和所有权，并在必要时同意单独的ALM进度更正流程。 替换两个UUID：顶级`id`是新的；`object.id`是原始记录UUID。

**准备粘贴的JSON：**

```json
{
  "id": "07d5420b-22cb-4d55-9d42-a8b6d5ff3f42",
  "actor": {
    "mbox": "mailto:xyzuser@example.com",
    "objectType": "Agent"
  },
  "verb": {
    "id": "http://adlnet.gov/expapi/verbs/voided",
    "display": {
      "en-US": "voided"
    }
  },
  "object": {
    "objectType": "StatementRef",
    "id": "2b5581fa-413c-4f11-8ad8-fa604c408d16"
  }
}
```

操作为ADL `voided`。 对象是`StatementRef`：其`id`是现有目标UUID，而不是模块IRI。 新的顶层UUID标识更正记录。

**确认：**&#x200B;保留新的UUID并读取失效记录。 要获得授权管理员对原始文件的检查，请使用：

```http
GET https://captivateprimelrs.adobe.com/api/xapi/statements?voidedStatementId=2b5581fa-413c-4f11-8ad8-fa604c408d16
```

请勿将管理员风格的失效“阅读”用作无限制的学习者调用。 不要假定作废会使ALM分数、学习时间、完成、徽章或其他处理的效果发生反转。 使用单独支持的工作流程与管理员协调任何所需的进度校正。

### 启动清单

- 验证准确的帐户区域、LRS URL、xAPI版本和有效的学习者/管理员授权。
- 单独测试每个角色；不要从管理员响应中推断学习者可见性。
- 验证保存的模块IRI、学习者邮箱、注册和预期课程实例。
- 对于允许多次注册的课程，请发送数字`courseInstanceId`扩展名并确认注册目标实例的结果。
- 为重试和协调保留事件UUID；为独立的文档保留不同的配置文件UUID。
- 使用真实计分语义：完成与成功、原始界限与通过阈值、提供的比例分数与衍生的假设。
- 验证JSON、查询编码、语言映射、持续时间字符串和扩展键/值形状。
- 在准确的语句记录和相关的ALM模块/课程工作流程中确认结果。
- 验证对空主体、204、空列表、冲突、过期ETags的处理，以及任何返回的延续。
- 保持批处理卷和请求卷有界；确认适用的服务大小/速率指导。
- 最小化记录、配置文件、附件、日志和支持请求中的敏感数据。

### 保存和恢复应用程序状态文档

1. 使用批准的代理、绝对活动IRI、可选注册和独特状态UUID映射。
2. 使用PUT创建初始JSON状态；GET相同的上下文/UUID并验证正文。
3. 在恢复外部体验之前，请GET保存的文档并让应用程序解释resumePosition和保存的答案。
4. 在必须保留更改时，对更改使用POST，包括完整的嵌套对象/数组。 GET以确认保存的值。
5. 根据应用程序策略保留数据。 仅在对该DELETE进行明确批准后，才使用单文档或集合范围。

状态存储与学习完成无关。 保留级别/完成陈述工作流以及应用程序已保存数据的状态工作流。 请参阅[完成状态说明](#state)。

## 常见问题解答

**发布任何已完成的动词是否会完成ALM课程？**
数字 使用目标映射模块IRI、注册学习者、注册/课程实例和相应结果。 模块结果和课程完成要求不同。 存储的信息语句不能确定课程是否完成。

**为什么完成语句成功但模块没有为具有两个注册的学习者更新？**
ALM无法选择课程实例。 当学习者拥有课程的主注册和其他注册时，ALM不会为您选取一个注册：它存储语句并使模块结果保持不变。 在`object.definition.extensions`中发送数字`courseInstanceId`扩展名。 查看[课程中多次注册的学习者](#learners-with-more-than-one-enrollment-in-a-course)。

**是否可以添加`attributes`或顶级`extensions`对象？**
不要使用v2 `attributes`信封或发明顶级自定义扩展位置。 使用本机语句属性和`object.definition.extensions`、`result.extensions`或`context.extensions`。

**`min: 30`是否将30标记为通过标记？**
数字 这是原始分数的下限。 陈述通过`result.success`的真正通过/失败结果，并保持评分与外部平台策略一致。

**是从Raw 70自动计算的0.77？**
数字 它是提供的规范化分数。 就普通百分比而言，占77%。 仅在其与提供程序评分策略匹配时保留它；如果预期结果仅为70%，则使用0.70。

**是否可以省略持续时间、上下文或活动定义？**
可以，前提是这些可选属性不相关。 保持核心操作者/谓词/对象的有效性并使结果适合模块工作流。 不要用空值或假值替换未知属性。 添加持续时间可能会影响累计的模块学习时间。

**自定义进度或技能域是否会更改ALM进度或奖励技能？**
不仅仅是因为一个关键被命名为进步或技能。 除非应用明确受支持的、配置的ALM指令，否则您的自定义扩展是描述性数据。 不要猜测保留的扩展名IRI，或使用它来绕过注册或权限。

**活动IRI是否与其启动URL或ALM课程ID相同？**
不一定。 复制已保存的模块IRI，将其与正确的v2资源位置进行比较，并准确保留。 启动URL、课程ID和复合资源ID的目的不同。

**从哪里可以获取客服专员、谓词、语句、个人资料和注册ID？**
使用[标识符表](#where-each-identifier-comes-from)。 客服专员身份来自已注册的邮箱，动词标识来自商定的词汇，语句ID来自创建/检索，档案/注册UUID来自相应的应用程序/记录工作流。 并非每个标识符都有ALM颁发终结点。

**我是否可以使用管理员访问权限来读取或更改每个学习者资源？**
别这么想了。 每个操作都有其自己的边界，并且OAuth授权与帐户角色是分开的。 客服专员配置文件、活动配置文件和语句具有不同的身份规则。 使用逐个操作的角色表并测试确切的工作流。

**当对帐单GET失败时，为什么有关工作？**
关于报告版本功能。 它不会验证受保护请求所需的xAPI授权。 在测试写入之前，请检查应用程序权限和批准的角色令牌。

**配置文件PUT和POST是否像通用替换和合并API那样工作？**
使用记录的ALM行为：精确的`application/json`对两者执行浅顶级合并。 PUT支持受保护创建/更新所需的条件；POST不强制实施提供的ETag条件。 其他MIME类型使用原始替换行为。

**为什么我的个人资料UUID缺失但GET返回200？**
单个缺失的配置文件可以返回一个成功的空正文。 使用列表/文档响应形状，并且不要盲目解析空内容。 缺少有效UUID的DELETE可以是204 no-op。

**我能否将包含添加到xAPI，或保留更多内容作为同步光标？**
此处不提供v2相关资源包含功能。 `more`是基于偏移的延续，而不是持久的同步检查点。 对相关的ALM资源使用单独的v2发现工作流。

**撤消是撤消模块完成还是下载证书？**
数字 作废与学习记录有关。 附件或StatementRef不是自动颁发的ALM徽章、烘焙的断言或证书下载。 为这些结果使用适当的ALM审批工作流。

**管理员可以在哪里下载报告？**
打开&#x200B;**报告> Excel报告> xAPI活动报告**。 集成管理员还可以使用受支持的FTP/Box xAPI报告工作流进行下游调度。

**完成ALM xAPI模块是否需要状态？**
数字 状态存储应用程序数据，如书签和答案。 完成工作流程使用映射模块语句结果和课程要求。

**当PUT返回409时，如何更新状态文档？**
在检查已知状态文档的UUID和身份映射后，对其使用POST。 PUT将创建一个新文档，当提供ETag标头时，它不会变成更新。 如果打算更新现有的保存状态，请勿仅为了避免冲突而选择新的UUID。

**我是否可以将书签用作状态ID，或者每次尝试都重复使用一个UUID？**
ALM状态请求需要UUID。 为每个独立的文档生成一个不同的UUID，并保留Activity/Agent/registration映射。 注册是一个列表过滤器；不能保证单个UUID读取验证该关联。

**没有stateId的状态DELETE是否意味着什么也不会发生？**
数字 省略或清空stateId为代理/活动选择集合删除，并可选择由注册限制。 首先确认匹配列表并明确批准删除。 省略登记会扩大登记的范围。

## 其他资源

- [ALM xAPI设置和报告](https://experienceleague.adobe.com/zh-hans/docs/learning-manager/using/admin/xapi)。
- [状态和活动配置文件概念](https://xapi.com/blog/deep-dive-state-activity/)，以及本指南中说明的ALM特定状态UUID/更新规则。
- [ALM Developer Manual](https://experienceleague.adobe.com/zh-hans/docs/learning-manager/using/integration/developer-manual)，用于应用程序注册和单独的v2 API系列。
- [xAPI.com](https://xapi.com/)和[开发人员概述](https://xapi.com/developer-overview/)。
- [语句101](https://xapi.com/statements-101/)。
- [活动定义](https://xapi.com/deep-dive-activity/)。
- [语句对象](https://xapi.com/blog/deep-dive-object/)。
- [结果字段](https://xapi.com/blog/deep-dive-result/)。
- [上下文字段](https://xapi.com/blog/deep-dive-context/)。
- [扩展设计](https://xapi.com/blog/deep-dive-extensions/)。
- [附件元数据](https://xapi.com/blog/deep-dive-attachments/)。
- 适用于适用的xAPI 1.0.3数据和通信规范的[ADL xAPI规范](https://github.com/adlnet/xAPI-Spec)。
- 区域xAPI API引用：[美国](https://learningmanager.adobe.com/docs/primeapi/xapi/)、[欧盟](https://learningmanagereu.adobe.com/docs/primeapi/xapi/)、[亚太地区](https://learningmanagerapac.adobe.com/docs/primeapi/xapi/)、[法国](https://learningmanagerfr.adobe.com/docs/primeapi/xapi/)。
