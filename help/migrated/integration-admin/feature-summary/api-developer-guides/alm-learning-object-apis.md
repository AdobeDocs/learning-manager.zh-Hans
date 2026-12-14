---
title: Adobe Learning Manager学习对象API — 开发人员指南
description: 将学习发现、注册、反馈和自适应学习与您的应用程序联系起来。
product: Adobe Learning Manager
api_version: primeapi/v2
api_tag: learning object
document_version: v3
document_status: draft
endpoint_count: 31
http_methods:
  - GET
  - POST
  - PATCH
  - DELETE
source-git-commit: d532865971673541bf5dc2d36bc0307bd01e1f9b
workflow-type: tm+mt
source-wordcount: '33955'
ht-degree: 2%
---

# Adobe Learning Manager学习对象API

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
| `MODEL_PATH_DOESNT_EXIST` | `Model path doesn't exist` |
| `TOO_LONG_MODEL_PATH` | `Model path too long` |

将学习发现、注册和学习者操作导入应用程序。 Adobe Learning Manager学习对象API可帮助您展示课程、学习路径、认证和工作辅助，处理其实例，并连接支持的学习者和管理员工作流程。

本指南涵盖学习对象API系列中的31项操作。 使用职责表选择所需的OAuth授权、用于获取实际帐户ID的标识符引用以及用于构建每个工作流的请求示例。

**开始之前：**&#x200B;注册应用程序并获得所需的权限。 使用测试帐户进行注册更改、实例切换、文件提交、反馈、评分、书签和完成刷新。 在发送请求之前，替换所有示例ID和URL。

[打开您的帐户区域的Swagger API引用](#test-in-the-swagger-api-reference)。

## 目录

1. [范围和资源图](#scope-and-resource-map)
2. [快速参考和角色列表](#quick-reference-and-role-matrix)
3. [管理员作者和集成设置](#admin-author-and-integration-setup)
4. [身份验证区域和写入安全](#authentication-regions-and-write-safety)
5. [请求响应分页并包括](#requests-responses-pagination-and-includes)
6. [标识符资源字段和关系](#identifiers-resource-fields-and-relationships)
7. [端点1：GET/learningObjects](#endpoint-1)
8. [终结点2： /learningObjects/{id}GET](#endpoint-2)
9. [端点3：POST/learningObjects/query](#endpoint-3)
10. [端点4：GET/learningObjects/isMemberOfVisibleCatalogs](#endpoint-4)
11. [端点5：GET/learningObjects/{id}/relatedLO](#endpoint-5)
12. [终结点6：GET/learningObjects/{loId}/applicableCertification](#endpoint-6)
13. [终结点7： /learningObjects/{loId}/instances/{loInstanceId}GET](#endpoint-7)
14. [终结点8：GET/learningObjects/{loId}/instances/{loInstanceId}/conflictingSessions](#endpoint-8)
15. [终结点9：GET/learningObjects/{loId}/instances/{loInstanceId}/l1Feedback](#endpoint-9)
16. [终结点10：POST/learningObjects/{loId}/instances/{loInstanceId}/refreshCompletion](#endpoint-10)
17. [终结点11： /learningObjects/{loId}/instances/{loInstanceId}/summaryGET](#endpoint-11)
18. [端点12：GET/preview/learningObjects](#endpoint-12)
19. [端点13： /preview/learningObjects/{id}GET](#endpoint-13)
20. [端点14：GET/recommendations](#endpoint-14)
21. [端点15：POST/learningObjects/{id}/bookmark](#endpoint-15)
22. [端点16：DELETE/learningObjects/{id}/bookmark](#endpoint-16)
23. [终结点17：PATCH/learningObjects/{id}/loResources/{loResourceId}](#endpoint-17)
24. [端点18：GET/注册](#endpoint-18)
25. [端点19：POST/注册](#endpoint-19)
26. [终结点20：PATCH/注册](#endpoint-20)
27. [终结点21： /enrollments/{id}GET](#endpoint-21)
28. [终结点22：PATCH/enrollments/{id}](#endpoint-22)
29. [终结点23：DELETE/enrollments/{id}](#endpoint-23)
30. [终结点24：POST/enrollments/{id}/l1Feedback](#endpoint-24)
31. [终结点25：PATCH/enrollments/{id}/rate](#endpoint-25)
32. [终结点26： /enrollments/{id}/waitlistPositionGET](#endpoint-26)
33. [终结点27：GET/users/{id}/enrollments](#endpoint-27)
34. [终结点28：POST/users/{id}/enrollments](#endpoint-28)
35. [终结点29：GET/users/{id}/enrollments/{enrollmentId}](#endpoint-29)
36. [终结点30：PATCH/users/{id}/enrollments/{enrollmentId}](#endpoint-30)
37. [终结点31：DELETE/users/{id}/enrollments/{enrollmentId}](#endpoint-31)
38. [多注册](#multi-enrollment)
39. [排除错误](#troubleshoot-errors)
40. [重要使用说明](#important-usage-notes)
41. [构建常见工作流程](#build-common-workflows)
42. [准备启动](#prepare-for-launch)
43. [常见问题解答](#faq)
44. [其他资源](#additional-resources)

## 范围和资源图

使用这些API发现学习、检查内容和实例、处理注册并支持端点参考中描述的学习者操作。 此系列不提供常规的“学习对象”创作或删除界面。

| 面积 | 操作功能 | 保持分开 |
| --- | --- | --- |
| 学习发现 | 列出和查询学习对象、检索详细信息、解决相关学习问题和适用的认证版本 | 发现不是注册资格或付费访问权限 |
| 实例和会话 | 阅读实例、冲突、反馈表单和摘要 | 实例不是注册 |
| 个性化 | Recommendations和LO书签 | 书签不是注册或播放器主题书签 |
| 注册 | 学习者自助注册和支持的管理员分配/读取/更新/删除 | 学习者和管理员路径是不同的API |
| 学习者提交内容 | 链接活动提交和外部认证证明 | 提交的URL未上传文件字节数或审批信息 |
| 反馈和评分 | 提交配置的L1反馈和1-5评级 | 评级与L1反馈分数和测验分数是分开的 |
| 自适应完成刷新 | 刷新符合条件的已完成自适应课程或学习计划 | 这会更改完成/进度；它不是缓存刷新 |

### 术语

- **学习对象(LO)：**&#x200B;课程、学习计划、认证或工作辅助。 学习路径保留API名称`learningProgram`。 JSON资源类型为`learningObject`；特定种类为`attributes.loType`。
- **实例：**&#x200B;学习对象的特定计划或配置，由`learningObjectInstance`表示。
- **注册：**&#x200B;一个学习者分配给实例，由`learningObjectInstanceEnrollment`表示。 保留每个返回的注册ID，包括在实例切换之后。 当课程允许多注册时，学习者可以在同一课程的其他实例中持有&#x200B;**小注册**&#x200B;和&#x200B;**其他注册**；请参阅[多注册](#multi-enrollment)。
- **模块/学习对象资源：** `learningObjectResource`描述了课程模块。 其`resources`关系链接到由`resource`表示的内容或传递资源。 ID不可互换。
- **资源等级：** `learningObjectResourceGrade`描述模块/资源上下文的学习者进度或结果。 它不是模块定义。
- **已配置的徽章/已获得的徽章：** `badge`是定义；`userBadge`是奖励。 实例徽章不能证明学习者确实获得了该徽章。
- **角色/范围：**&#x200B;学习者和管理员是有效的API上下文。 `learner:read`、`learner:write`、`admin:read`和`admin:write`是OAuth授权，而不仅仅是用户的UI角色。

### 选择正确的工作流程

1. 使用目标帐户和角色的令牌发现学习对象。
2. 在选择计划之前，检索其实例和相关配置。
3. 对于学习者操作，请使用该学习者的授权上下文。 对于支持的管理员操作，请使用单独的管理员路径。
4. 更改后，再次阅读特定注册或学习对象并确认预期结果。 成功的响应不是注册、完成、批准或新分配的承诺，除非返回的状态建立了它。

## 快速参考和角色列表

所有路径都是相对于帐户的区域主机，后跟`/primeapi/v2`。 路径、参数名称和JSON键区分大小写。 “不支持”表示操作在该角色的API引用中不可用；管理员令牌不能替代学习者令牌。

| # | 操作 | 学习者授权 | 管理员授权 | 目的 |
| --- | --- | --- | --- | --- |
| 1 | [`GET /learningObjects`](#endpoint-1) | `learner:read` | `admin:read` | 列出学习对象 |
| 2 | [`GET /learningObjects/{id}`](#endpoint-2) | `learner:read` | `admin:read` | 检索学习对象 |
| 3 | [`POST /learningObjects/query`](#endpoint-3) | `learner:read` | 不支持 | 查询学习对象 |
| 4 | [`GET /learningObjects/isMemberOfVisibleCatalogs`](#endpoint-4) | `learner:read` | 不支持 | 检查可见目录成员资格 |
| 5 | [`GET /learningObjects/{id}/relatedLOs`](#endpoint-5) | `learner:read` | 不支持 | 检索相关学习 |
| 6 | [`GET /learningObjects/{loId}/applicableCertification`](#endpoint-6) | `learner:read` | 不支持 | 解决适用的认证 |
| 7 | [`GET /learningObjects/{loId}/instances/{loInstanceId}`](#endpoint-7) | `learner:read` | `admin:read` | 检索实例 |
| 8 | [`GET /learningObjects/{loId}/instances/{loInstanceId}/conflictingSessions`](#endpoint-8) | `learner:read` | 不支持 | 检索冲突会话 |
| 9 | [`GET /learningObjects/{loId}/instances/{loInstanceId}/l1Feedback`](#endpoint-9) | `learner:read` | 不支持 | 检索L1反馈表单 |
| 10 | [`POST /learningObjects/{loId}/instances/{loInstanceId}/refreshCompletion`](#endpoint-10) | `learner:write` | 不支持 | 刷新自适应完成 |
| 11 | [`GET /learningObjects/{loId}/instances/{loInstanceId}/summary`](#endpoint-11) | `learner:read` | `admin:read` | 检索实例摘要 |
| 12 | [`GET /preview/learningObjects`](#endpoint-12) | `learner:read` | 不支持 | 批量检索预览元数据 |
| 13 | [`GET /preview/learningObjects/{id}`](#endpoint-13) | `learner:read` | `admin:read` | 检索预览元数据 |
| 14 | [`GET /recommendations`](#endpoint-14) | `learner:read` | 不支持 | 检索学习者推荐 |
| 15 | [`POST /learningObjects/{id}/bookmark`](#endpoint-15) | `learner:read` | 不支持 | 添加学习对象书签 |
| 16 | [`DELETE /learningObjects/{id}/bookmark`](#endpoint-16) | `learner:read` | 不支持 | 删除学习对象书签 |
| 17 | [`PATCH /learningObjects/{id}/loResources/{loResourceId}`](#endpoint-17) | `learner:write` | 不支持 | 链接活动提交URL |
| 18 | [`GET /enrollments`](#endpoint-18) | `learner:read` | 不支持 | 列出学习者注册 |
| 19 | [`POST /enrollments`](#endpoint-19) | `learner:write` | 不支持 | 注册当前学习者 |
| 20 | [`PATCH /enrollments`](#endpoint-20) | `learner:write` | 不支持 | 切换课程实例或更新灵活的学习计划 |
| 21 | [`GET /enrollments/{id}`](#endpoint-21) | `learner:read` | 不支持 | 检索学习者注册 |
| 22 | [`PATCH /enrollments/{id}`](#endpoint-22) | `learner:write` | 不支持 | 提交外部认证证明 |
| 23 | [`DELETE /enrollments/{id}`](#endpoint-23) | `learner:write` | 不支持 | 取消注册当前学习者 |
| 24 | [`POST /enrollments/{id}/l1Feedback`](#endpoint-24) | `learner:write` | 不支持 | 提交L1反馈 |
| 25 | [`PATCH /enrollments/{id}/rate`](#endpoint-25) | `learner:write` | 不支持 | 提交星级评分 |
| 26 | [`GET /enrollments/{id}/waitlistPosition`](#endpoint-26) | `learner:read` | 不支持 | 检索轮候表位置 |
| 27 | [`GET /users/{id}/enrollments`](#endpoint-27) | 不支持 | `admin:read` | 列出管理员选择的学习者的注册 |
| 28 | [`POST /users/{id}/enrollments`](#endpoint-28) | 不支持 | `admin:write` | 将学习者注册为管理员 |
| 29 | [`GET /users/{id}/enrollments/{enrollmentId}`](#endpoint-29) | 不支持 | `admin:read` | 检索管理员选择的注册 |
| 30 | [`PATCH /users/{id}/enrollments/{enrollmentId}`](#endpoint-30) | 不支持 | `admin:write` | 更新课程内容访问结束日期 |
| 31 | [`DELETE /users/{id}/enrollments/{enrollmentId}`](#endpoint-31) | 不支持 | `admin:write` | 取消学习者管理员注册 |

### 重要权限区别

- 两个书签操作都会更改数据，但都会发布`learner:read`。 即使授权包含读取，也要保持用户故意操作。
- `POST /learningObjects/query`是`learner:read`下的只读查询，不是学习对象创建。
- 学习者`/enrollments`操作适用于已登录学习者的上下文。 管理员`/users/{id}/enrollments`操作是单独的路径，具有单独的权限和行为。
- 在课程的其他实例（`POST /enrollments`或`POST /users/{id}/enrollments`）中创建额外注册不是实例切换(`PATCH /enrollments`)。 请参阅[多注册](#multi-enrollment)。
- 完成刷新仅供学习者使用，需要`learner:write`，并更改了符合条件的自适应注册的完成/进度。
- 管理员LO模型不公开学习者的个人`enrollment`关系。 管理读权限不会添加仅限学习者的字段或操作。

按端点列出速率。 **rpm**&#x200B;表示每分钟请求数；**rph**&#x200B;表示每小时请求数。 列出的值是来自API引用的信息标签，而不是强制的限制（请参阅本指南顶部有关请求限制的注释）。 缺少的已发布编号不是无限使用。 在提供限制响应和`Retry-After`时执行操作。

## 管理员作者和集成设置

### 集成管理员

1. 在集成管理员应用程序中打开&#x200B;**应用程序**&#x200B;并注册集成。
2. 选择端点所需的最低权限学习者或管理员读/写授权。 将管理凭据保留在受信任的后端。
3. 确认帐户区域和授权用户上下文。 在API参考中选择“管理员”不会更改现有令牌的授权。
4. 将测试凭据和个人信息放在共享请求和屏幕截图之外。

### 作者和管理员依赖关系

| 所有者 | UI区域或配置 | API影响 |
| --- | --- | --- |
| 作者 | 课程和其他学习内容；保存、Publish、重新发布 | 学习者发现不是草稿内容预览。 发布和生命周期影响访问 |
| 管理员 | 目录：内容、启用状态、内部共享和用户组 | 已知学习对象或目录ID不会授予学习者访问权限 |
| 管理员 | 用户和用户组成员资格 | 确定目标学习者和受众；使用预期学习者上下文 |
| 作者/管理员 | 课程或学习计划实例 | 检查实例状态、开始日期、注册/完成/取消注册截止日期、名额限制和会话 |
| 作者/管理员 | 注册类型 | 自助注册、审批和提名工作流会产生不同的结果 |
| 作者 | 课程设置：先决条件、订购和必修模块 | 发现不会放弃完成或启动要求 |
| 作者/管理员 | 实例切换和多注册设置 | 切换实例与添加其他注册不同。 课程设置（`multienrollmentEnabled`在学习者学习对象上读取）和帐户设置决定是否可创建其他注册。 请参阅[多注册](#multi-enrollment) |
| 管理员 | 课程学习者和轮候表 | 验证分配、批准/等待状态、所选实例和容量 |
| 作者 | 活动模块和会话配置 | 文件提交需要具有预定的注册模块/会话和提交权限 |
| 管理员 | 认证：外部颁发者和完成日期配置 | 提交的证明适用于外部认证，未获批准 |
| 管理员 | 反馈表单和课程/实例学习者反馈；或现有反馈UI中的“设置”>“反馈” | 使用实际实例表单和问题。 帐户默认值不会替换所有现有实例设置 |
| 管理员 | 星级评定设置 | 评级演示文稿取决于帐户设置；评级与L1反馈不同 |
| 作者/管理员 | 自适应内容和学习者受众 | 确定可访问的模块和自适应完成刷新的资格 |
| 作者/管理员 | 技能、标签、目录标签、翻译和推荐标准 | 筛选器必须使用实际配置的值；请求区域设置不会创建转换 |

### 准备测试记录

1. **作者：**&#x200B;发布包含已知模块的测试课程并记录其预期实例配置。
2. **管理员：**&#x200B;将其置于与测试学习者组共享的已启用目录中；确认学习者会员资格和注册策略。
3. **开发人员：**&#x200B;使用第6节中的端点发现课程和实例ID。 请勿从其他帐户复制ID。
4. **管理员：**&#x200B;在测试注册更改时检查&#x200B;**课程>所选课程>学习者**&#x200B;和所选实例。
5. 对于反馈，**管理员**&#x200B;确认分配给该特定实例的表单及其启用状态。 对于提交，**作者**&#x200B;确认模块类型和会话开始/提交设置。
6. 使用单独的已批准自适应内容进行完成 — 刷新测试。 请勿在普通的已完成课程或制作成绩单上测试此操作。

### UI和API边界

除了这些操作之外，UI还提供创作、批量注册、出勤、评分、报告、指派、反馈管理和内容预览功能。 不要将UI功能转变为未记录的API请求。 本指南中的轻量级预览资源是元数据，而不是播放器预览内容。

## 身份验证区域和写入安全

使用为帐户区域和终结点授权颁发的有效OAuth持有者令牌。 应用程序的OAuth授权、调用方的有效API角色和人员的UI角色是不同的。 仅授予您的工作流所需的访问权限。

<a id="test-in-the-swagger-api-reference"></a>

### Swagger API参考中的测试

| 帐户区域 | Swagger API参考 | API主机 |
| --- | --- | --- |
| 美国 | [打开美国Swagger API引用](https://learningmanager.adobe.com/docs/primeapi/v2/) | `https://learningmanager.adobe.com` |
| 欧盟 | [打开EU Swagger API引用](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | `https://learningmanagereu.adobe.com` |
| 亚太地区 | [打开APAC Swagger API引用](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | `https://learningmanagerapac.adobe.com` |
| 法国 | [打开France Swagger API引用](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | `https://learningmanagerfr.adobe.com` |

使用分配给您的帐户的参考和主机。 上面的链接选择一个区域引用；它们不会移动帐户或授权跨区域请求。

1. 在&#x200B;**选择角色**&#x200B;中，为操作选择&#x200B;**学习者**&#x200B;或&#x200B;**管理员**。 选择&#x200B;**授权**&#x200B;并授权相应的帐户/用户。 选择器更改显示的端点，而不是现有令牌的权限。
2. 展开&#x200B;**学习对象**，打开方法和路径，然后输入所需的ID和查询值。 通过第6节中的发现端点获取ID。
3. 对于具有JSON正文的操作，在替换样本值之后，仅将其单独的JSON样本粘贴到正文字段中。 对于仅查询或无体请求，请将正文留空。
4. 选择&#x200B;**试用！**。 这会发送真正的请求。 使用测试帐户和测试学习者进行更改。
5. Inspect **请求URL**，生成的&#x200B;**卷曲**&#x200B;值、响应状态和响应正文。 确认区域主机和准确的方法/路径/查询。
6. 在共享请求URL、卷曲、屏幕截图或响应之前，将访问令牌、已签名的URL、个人数据和帐户敏感信息标记为密文。 卷曲值是诊断输出，而不是本指南所需的片段。

### 标头

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

上例是一个读操作。 对于JSON正文POST或PATCH，还设置`Content-Type: application/vnd.api+json;charset=UTF-8`，如端点示例所示。 在这些工作流中，GET、DELETE、书签、完成刷新和创建管理员注册不需要包含JSON正文。

### 隐私和最低权限

- 对已注册、已登录的学习者使用学习者API。 不要在不相关的访问者之间共享一个学习者令牌，或将开发人员指南视为匿名API访问。
- 将管理员凭据放在浏览器捆绑包、移动包、URL、分析和客户端可见日志之外。 在转发管理令牌下的任何任意目标用户或学习对象ID之前强制执行授权。
- 注册、进度、等级、反馈、提交、徽章以及包含的用户记录可以是个人信息。 仅返回批准的数据，并最大限度地减少存储和日志记录。
- 将内容、下载、提交、校样和启动URL视为敏感信息。 请勿将其作为永久匿名链接发布或重复使用。
- `include`更改了响应扩展；它不授予共享相关用户数据的访问权限或同意。

### 有意进行更改

1. 在更改之前阅读学习对象、实例和现有注册。 在应用程序中记录预期目标和操作。
2. 仅使用为该终结点记录的可写字段。 不要将整个GET响应发送回PATCH。
3. 发送一次更改。 超时后，请在决定是否重复之前读取目标；不要盲目地重试注册、提交、反馈、评分或完成更改。
4. 处理成功的空主体，而不尝试分析JSON。 通过为终结点描述的支持跟踪读取来确认更改的状态。
5. 切换课程实例后，保留返回的注册ID并用于后续操作。 将以前的ID仅保留为历史上下文。
6. 保留自适应完成刷新以便用于有意设计的学习者工作流程。 它可以删除已完成状态并更新进度；它不是进度报告GET。

## 请求响应分页并包括

### 请求形状

| 工作流程 | 请求形状 | 基本规则 |
| --- | --- | --- |
| 只读学习对象查询 | 平面JSON滤镜键和数组 | 无`data.attributes`包装器；URL控件包括、光标、页面大小和排序 |
| 学习者课程/认证/工作辅助注册 | 查询中的`loId`和`loInstanceId`；**无正文** | 非空的JSON正文不适用。 对于课程，`allowMultiEnrollment`是可选的，默认为`true` |
| 灵活的学习计划注册/更新 | 平面`enroll`映射 | 课程ID映射到选定的课程实例ID；使用灵活的程序工作流程 |
| 课程实例切换 | `PATCH /enrollments?enrollmentId=...`上的平面`enroll`映射 | 同一课程仅有一个不同的目标实例 |
| 外部认证证明 | JSON:API-style `data.id`，`type`，`attributes.url` | 使用`learningObjectInstanceEnrollment`；这不是课程进度PATCH |
| 活动提交 | JSON:API-style模块ID/类型和`attributes.submissionUrl` | 使用`learningObjectResource`，而不是内容`resource` ID |
| L1反馈 | 具有`questions`和`score`属性的JSON:API-style `feedback` | 使用当前实例表单和已完成的合格注册 |
| 星级评分 | 平面`rating`整数 | 1到5，不是封装的注册或L1反馈有效负载 |
| 创建管理员注册 | 查询参数； **无正文** | 显式选择`allowMultiEnrollment`；默认值为false |
| 管理员注册PATCH | 包含`attributes.lastAccessDate`的JSON:API-style注册 | 仅限课程内容访问结束日期 |
| 书签、取消注册、完成刷新 | **无正文** | 使用确切的方法/路径和后续读取 |

### 响应形状

大多数资源读取使用`data`、`attributes`和`relationships`。 列表具有`data[]`；详细信息在`data`下具有一个资源。 展开的资源位于顶级`included[]`中，而不是链接内的嵌套完整对象。 示例是简短的插图，而不是完整的字段或状态保证。

| 操作 | 响应解释 |
| --- | --- |
| 学习对象/目录成员资格检查 | 将公共课程ID直接映射到布尔值；无`data`包装器 |
| 轮候表位置 | 原始数字文本；`-1`不足以建立有效的轮候表结果 |
| 评级 | 小对象（可选，带`awardedPoints`）；不是注册 |
| 书签 | 具有空正文的HTTP 201 |
| L1反馈提交 | 具有空正文的HTTP 204 |
| 活动提交和完成刷新 | 具有空正文的HTTP 200 |
| 取消注册 | 成功清空正文；不需要JSON资源 |

### 分页和排序

| 操作 | 分页 | 正确继续 |
| --- | --- | --- |
| GET /learningObjects | 光标 | 先省略`page[cursor]`；继续时保留角色、筛选器、排序和包含 |
| POST /learningObjects/query | 光标 | 对相同的滤镜主体和控件重复POST，并添加返回的光标；下一个链接本身不携带主体 |
| 学习者/管理员注册列表 | 光标 | 对相同的目标用户和`filter.loTypes`使用返回的接续 |
| GET/recommendations | 光标 | 保持`filter.recType`、学习对象种类和`strip`不变 |
| 冲突会话GET | 位移 | 从`page[offset]=0`开始，使用`page[limit]=10`并遵循提供的下一个链接 |
| GET相关学习对象 | 前N个`limit` | 默认值5；recommendations/related-program modes cap results at 10；这不是光标分页 |
| 预览、成员资格和详细操作 | 无 | 不要从其他终结点添加寻呼方案 |

为新的同步运行启动新的扫描。 **游标不是持久的同步检查点、稳定的快照、一次快进或删除流。** 请勿在更改请求上下文后编辑/解码游标或恢复游标。 检查返回的继续和诊断；按资源类型和ID消除重复，并停止重复光标循环。

`GET /learningObjects`默认为`filter.loTypes=course`和`sort=name`。 学习者到期日期或注册日期排序需要显式`filter.learnerState=enrolled,started,completed`子集；隐式集还包括`notenrolled`。 管理员`dueDate`不是可用顺序，即使它出现在允许值列表中。 遵循端点规则，而不是向每个排序令牌添加减号。

### 限制

| 输入 | 规则 |
| --- | --- |
| 正常起始页面大小 | 10 |
| 附加注释的学习对象/注册/推荐列表，不包括 | 最多100个；便携示例使用10个 |
| 包含非空的相同列表 | 最多10个 |
| conflictingSessions | 包含或不包含的最大页面大小为10；偏移量必须为非负值 |
| 标准显式ID批处理 | 提交的最大值为10个；重复项不会增加上限 |
| 预览批次 | 最多提交100个学习对象ID |
| 可见目录成员资格批处理 | 最多提交10个课程ID |
| 每个点线都包含路径 | 最多7个片段 |
| 学习者学习对象搜索中的排序语言 | 最多4个值 |
| 高级标记/标签表达式 | 每行最多10行和20个或OR个替代项 |

较大的非包含页不会产生`ids`上限。 向100条记录的请求添加include可能会使该请求无效；首先将该页减少到10。 使用正页面大小。 显式ID读取选择直接查找，而不是与每个搜索过滤器的任意交集。

<a id="use-include-to-retrieve-related-information"></a>

### 包括按操作和角色提供的支持

仅在发布的位置使用“包含” 。 包含关系的响应不添加对写操作的支持。 未发布意味着不依赖该参数；它不声明以相同的方式拒绝每个不支持的参数。

| # | 操作 | Prime 中的讲师 | 管理员 | 第一步和更深层的扩展 | 链接到Inspect |
| --- | --- | --- | --- | --- | --- |
| 1 | `GET /learningObjects` | 支持 | 支持 | `instances`，然后`instances,skills.skillLevel.skill` | `data[].relationships.instances.data[]` |
| 2 | `GET /learningObjects/{id}` | 支持 | 支持 | `instances`，然后`instances.loResources.resources,skills.skillLevel.skill` | `data.relationships.instances.data[]` |
| 3 | `POST /learningObjects/query` | 支持 | 不支持的角色 | `instances`，然后`instances,skills.skillLevel.skill` | `data[].relationships.skills.data[]` |
| 4 | `GET /learningObjects/isMemberOfVisibleCatalogs` | 未发布 | 不支持的角色 | 此操作中没有Include；请使用其记录的后续读取。 | 读取指定的主要响应或成功的空正文。 |
| 5 | `GET /learningObjects/{id}/relatedLOs` | 支持 | 不支持的角色 | `instances`，然后`instances.badge` | `data[].relationships.instances.data[]` |
| 6 | `GET /learningObjects/{loId}/applicableCertification` | 支持 | 不支持的角色 | `instances`，然后`subLOs.instances` | `data.relationships.subLOs.data[]` |
| 7 | `GET /learningObjects/{loId}/instances/{loInstanceId}` | 支持 | 支持 | `loResources`，然后`loResources.resources` | `data.relationships.loResources.data[]` |
| 8 | `GET /learningObjects/{loId}/instances/{loInstanceId}/conflictingSessions` | 支持 | 不支持的角色 | `learningObjectResource`，然后`learningObjectResource.resources` | `data[].relationships.learningObjectResource.data` |
| 9 | `GET /learningObjects/{loId}/instances/{loInstanceId}/l1Feedback` | 未发布 | 不支持的角色 | 此操作中没有Include；请使用其记录的后续读取。 | 读取指定的主要响应或成功的空正文。 |
| 10 | `POST /learningObjects/{loId}/instances/{loInstanceId}/refreshCompletion` | 未发布 | 不支持的角色 | 此操作中没有Include；请使用其记录的后续读取。 | 读取指定的主要响应或成功的空正文。 |
| 11 | `GET /learningObjects/{loId}/instances/{loInstanceId}/summary` | 未发布 | 未发布 | 此操作中没有Include；请使用其记录的后续读取。 | 读取指定的主要响应或成功的空正文。 |
| 12 | `GET /preview/learningObjects` | 未发布 | 不支持的角色 | 此操作中没有Include；请使用其记录的后续读取。 | 读取指定的主要响应或成功的空正文。 |
| 13 | `GET /preview/learningObjects/{id}` | 未发布 | 未发布 | 此操作中没有Include；请使用其记录的后续读取。 | 读取指定的主要响应或成功的空正文。 |
| 14 | `GET /recommendations` | 支持 | 不支持的角色 | `learningObject`，然后`learningObject.instances` | `data[].relationships.learningObject.data` |
| 15 | `POST /learningObjects/{id}/bookmark` | 未发布 | 不支持的角色 | 此操作中没有Include；请使用其记录的后续读取。 | 读取指定的主要响应或成功的空正文。 |
| 16 | `DELETE /learningObjects/{id}/bookmark` | 未发布 | 不支持的角色 | 此操作中没有Include；请使用其记录的后续读取。 | 读取指定的主要响应或成功的空正文。 |
| 17 | `PATCH /learningObjects/{id}/loResources/{loResourceId}` | 未发布 | 不支持的角色 | 此操作中没有Include；请使用其记录的后续读取。 | 读取指定的主要响应或成功的空正文。 |
| 18 | `GET /enrollments` | 支持 | 不支持的角色 | `learningObject`，然后`loInstance,loResourceGrades.loResource` | `data[].relationships.learningObject.data` |
| 19 | `POST /enrollments` | 未发布 | 不支持的角色 | 此操作中没有Include；请使用其记录的后续读取。 | 读取指定的主要响应或成功的空正文。 |
| 20 | `PATCH /enrollments` | 未发布 | 不支持的角色 | 此操作中没有Include；请使用其记录的后续读取。 | 读取指定的主要响应或成功的空正文。 |
| 21 | `GET /enrollments/{id}` | 支持 | 不支持的角色 | `loInstance`，然后`loResourceGrades.loResource.resources` | `data.relationships.loResourceGrades.data[]` |
| 22 | `PATCH /enrollments/{id}` | 未发布 | 不支持的角色 | 此操作中没有Include；请使用其记录的后续读取。 | 读取指定的主要响应或成功的空正文。 |
| 23 | `DELETE /enrollments/{id}` | 未发布 | 不支持的角色 | 此操作中没有Include；请使用其记录的后续读取。 | 读取指定的主要响应或成功的空正文。 |
| 24 | `POST /enrollments/{id}/l1Feedback` | 未发布 | 不支持的角色 | 此操作中没有Include；请使用其记录的后续读取。 | 读取指定的主要响应或成功的空正文。 |
| 25 | `PATCH /enrollments/{id}/rate` | 未发布 | 不支持的角色 | 此操作中没有Include；请使用其记录的后续读取。 | 读取指定的主要响应或成功的空正文。 |
| 26 | `GET /enrollments/{id}/waitlistPosition` | 未发布 | 不支持的角色 | 此操作中没有Include；请使用其记录的后续读取。 | 读取指定的主要响应或成功的空正文。 |
| 27 | `GET /users/{id}/enrollments` | 不支持的角色 | 支持 | `learningObject`，然后`loInstance.badge` | `data[].relationships.loInstance.data` |
| 28 | `POST /users/{id}/enrollments` | 不支持的角色 | 未发布 | 此操作中没有Include；请使用其记录的后续读取。 | 读取指定的主要响应或成功的空正文。 |
| 29 | `GET /users/{id}/enrollments/{enrollmentId}` | 不支持的角色 | 支持 | `loInstance`，然后`loInstance.badge` | `data.relationships.loInstance.data` |
| 30 | `PATCH /users/{id}/enrollments/{enrollmentId}` | 不支持的角色 | 未发布 | 此操作中没有Include；请使用其记录的后续读取。 | 读取指定的主要响应或成功的空正文。 |
| 31 | `DELETE /users/{id}/enrollments/{enrollmentId}` | 不支持的角色 | 未发布 | 此操作中没有Include；请使用其记录的后续读取。 | 读取指定的主要响应或成功的空正文。 |

包含`loResources`的学习对象列表/查询模块路径受到限制。 使用学习对象&#x200B;**详细信息**&#x200B;或实例详细信息进行模块/内容扩展，如下所示。 管理员学习对象/实例响应不会仅通过请求获得学习者的`enrollment`关系。

### 准确读取JSON链接

| 问题 | JSON位置 |
| --- | --- |
| 主要种类和ID | `data.type`和`data.id`；将每个`data[index]`用于列表 |
| 标量/本地化字段 | `data.attributes`或匹配的包含资源的`attributes` |
| 一种关系 | `data.relationships.<name>.data`作为`{type,id}`对象或null |
| 对多关系 | `data.relationships.<name>.data[]`；未完成相关对象 |
| 扩展对象 | 与&#x200B;**类型和ID**&#x200B;匹配的顶级`included[]` |
| 模块内容 | 实例`relationships.loResources.data[]`，然后模块`relationships.resources.data[]` |
| 学习者模块结果 | 注册`relationships.loResourceGrades.data[]`，然后评分`relationships.loResource.data` |
| 已赚取徽章的收入资源 | `userBadge.relationships.model.data`和`attributes.modelType` |

### 从干净的详细呼叫开始

此学习者请求不包含且需要`learner:read`。

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "course:77341",
    "type": "learningObject",
    "attributes": {
      "loType": "course",
      "localizedMetadata": [
        {
          "locale": "en-US",
          "name": "Cloud Security Fundamentals"
        }
      ]
    }
  }
}
```

读取`data.id`和`data.attributes.localizedMetadata[].name`。 缩写的示例省略了链接。 这种遗漏并不能证明不存在实例或技能。 Inspect采用相同的角色模型，并请求提供所需的受支持关系。

### 添加一个关系

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341?include=instances
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "course:77341",
    "type": "learningObject",
    "attributes": {
      "loType": "course",
      "localizedMetadata": [
        {
          "locale": "en-US",
          "name": "Cloud Security Fundamentals"
        }
      ]
    },
    "relationships": {
      "instances": {
        "data": [
          {
            "id": "course:77341_88001",
            "type": "learningObjectInstance"
          }
        ]
      },
      "skills": {
        "data": [
          {
            "id": "course:77341_4101",
            "type": "learningObjectSkill"
          }
        ]
      }
    }
  },
  "included": [
    {
      "id": "course:77341_88001",
      "type": "learningObjectInstance",
      "attributes": {
        "isDefault": true,
        "localizedMetadata": [
          {
            "locale": "en-US",
            "name": "Default Instance"
          }
        ]
      },
      "relationships": {
        "loResources": {
          "data": [
            {
              "id": "course:77341_88001_99001_0",
              "type": "learningObjectResource"
            }
          ]
        }
      }
    }
  ]
}
```

读取`data.relationships.instances.data[0]`：它的对是`(learningObjectInstance, course:77341_88001)`。 在`included`中的任意位置查找该对。 不要依赖`included[0]`或查找`data.attributes`中的实例。 此简短示例中的其他技能链接不是包含的技能记录。

### 扩展模块内容和技能

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341?include=instances.loResources.resources,skills.skillLevel.skill
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "course:77341",
    "type": "learningObject",
    "attributes": {
      "loType": "course",
      "localizedMetadata": [
        {
          "locale": "en-US",
          "name": "Cloud Security Fundamentals"
        }
      ]
    },
    "relationships": {
      "instances": {
        "data": [
          {
            "id": "course:77341_88001",
            "type": "learningObjectInstance"
          }
        ]
      },
      "skills": {
        "data": [
          {
            "id": "course:77341_4101",
            "type": "learningObjectSkill"
          }
        ]
      }
    }
  },
  "included": [
    {
      "id": "course:77341_88001",
      "type": "learningObjectInstance",
      "attributes": {
        "isDefault": true,
        "localizedMetadata": [
          {
            "locale": "en-US",
            "name": "Default Instance"
          }
        ]
      },
      "relationships": {
        "loResources": {
          "data": [
            {
              "id": "course:77341_88001_99001_0",
              "type": "learningObjectResource"
            }
          ]
        }
      }
    },
    {
      "id": "course:77341_88001_99001_0",
      "type": "learningObjectResource",
      "attributes": {
        "resourceType": "Activity",
        "loResourceType": "Content",
        "submissionEnabled": true
      },
      "relationships": {
        "resources": {
          "data": [
            {
              "id": "course:77341_88001_99001_0_resource",
              "type": "resource"
            }
          ]
        }
      }
    },
    {
      "id": "course:77341_88001_99001_0_resource",
      "type": "resource",
      "attributes": {
        "name": "Security Review Activity",
        "locale": "en-US"
      }
    },
    {
      "id": "course:77341_4101",
      "type": "learningObjectSkill",
      "relationships": {
        "skillLevel": {
          "data": {
            "id": "4101_2",
            "type": "skillLevel"
          }
        }
      }
    },
    {
      "id": "4101_2",
      "type": "skillLevel",
      "attributes": {
        "name": "Practitioner"
      },
      "relationships": {
        "skill": {
          "data": {
            "id": "4101",
            "type": "skill"
          }
        }
      }
    },
    {
      "id": "4101",
      "type": "skill",
      "attributes": {
        "name": "Cloud Security"
      }
    }
  ]
}
```

1. 将学习对象的`instances`链接与包含的`learningObjectInstance`匹配。
2. 从该实例将`relationships.loResources.data[]`解析为`learningObjectResource`。 这是用于活动提交的模块ID。
3. 从模块中，将`relationships.resources.data[]`解析为`resource`。 读取该资源的名称、区域设置和适用的内容/交付字段。
4. 另外，将学习对象的`skills`链接解析为`learningObjectSkill`，然后解析为`skillLevel`，再解析为`skill`。 读取匹配技能的`attributes.name`。
5. 将主阵列和包含的阵列分开。 即使是深度响应，也有一个平淡无奇的顶级收藏。

管理员详细信息调用可以将这些内容/技能路径与`admin:read`一起使用。 它的发布字段与学习者上下文不同；它不提供仅学习者注册关系或每个学习者 — 尝试字段。

### 展开注册进度

```http
GET https://learningmanager.adobe.com/primeapi/v2/enrollments/course:77341_88001_48213
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/enrollments/course:77341_88001_48213?include=loResourceGrades
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/enrollments/course:77341_88001_48213?include=loResourceGrades.loResource.resources
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

从干净的呼叫开始，检查`data.relationships.loResourceGrades.data[]`，然后通过`(learningObjectResourceGrade,id)`解析每个等级。 读取其`attributes.progressPercent`、`completed`、`hasPassed`和分数字段（如果存在）。 遵循其`loResource`关系以标识模块。 切勿仅从实例的已配置徽章、模块名称或成员资格推断完成情况。

### 处理多态徽章模型

注册可以链接到`learnerBadge`。 要检查奖励的收入资源，请先请求`include=learnerBadge`，然后再请求`include=learnerBadge.model`。

```json
{
  "data": {
    "id": "course:77341_88001_48213",
    "type": "learningObjectInstanceEnrollment",
    "relationships": {
      "learnerBadge": {
        "data": {
          "id": "example-earned-badge-id",
          "type": "userBadge"
        }
      }
    }
  },
  "included": [
    {
      "id": "example-earned-badge-id",
      "type": "userBadge",
      "attributes": {
        "modelType": "learningObject"
      },
      "relationships": {
        "model": {
          "data": {
            "id": "course:77341",
            "type": "learningObject"
          }
        }
      }
    },
    {
      "id": "course:77341",
      "type": "learningObject",
      "attributes": {
        "loType": "course",
        "localizedMetadata": [
          {
            "locale": "en-US",
            "name": "Cloud Security Fundamentals"
          }
        ]
      }
    }
  ]
}
```

首先匹配徽章链接，然后匹配其`relationships.model.data`。 `learningObject`模型可以遵循学习对象关系，如`instances`或`skills`。 `skillLevel`模型改为遵循`skill`或`badge`。 `modelType`是属性提示，不是包含段，也不是链接精确类型的替代项。 不要对每个已获得的徽章应用技能级别分支。

### 缺少链接和无效路径

- 清理调用中没有`included`键是正常的。 缺少链接本身并不证明相关对象不存在。
- 如果存在链接但相关对象不可用，请保持其不可解析，而不是创建属性。
- 使用关系名称，而不是JSON容器： `instances.loResources`是路径；`data.relationships.instances`和`included.instances`不是。
- `localizedMetadata`、`catalogs`、`questions`和普通标量字段是属性，而不是要添加到包含的关系。
- 有效路径不会覆盖帐户权限、生命周期、自适应模块可见性或缺少配置。 相关收藏集并不是承诺无限次完全导出。
- 更改包括新首页请求的路径，然后保持这些路径不变以进行延续。 对POST查询进行分页时，请保持正确的正文。
- 在第39节中使用`MODEL_PATH_DOESNT_EXIST`、`TOO_LONG_MODEL_PATH`、`BAD_REQUEST`和`PAGE_LIMIT_OVER_MAX`的相关步骤。

## 标识符资源字段和关系

### 在调用其他终结点之前获取ID

所有示例标识符均为虚构。 使用令牌发出请求的帐户中返回的ID。 将它们视为字符串，准确保留它们，并对路径/查询值进行编码。 请勿拆分、连接或更改前缀来制造其他资源的ID。

| 标识符或输入 | 发现终结点 | 使用方式 |
| --- | --- | --- |
| 公共学习对象ID | `GET /learningObjects?filter.loTypes=course,learningProgram,certification,jobAid` | 读取数据[].id；选择预期的attributes.loType。 父/子ID也可以来自子学习对象或必备学习对象链接。 |
| 根认证ID | `Learner GET /learningObjects/{certificationId}` | 读取data.attributes.rootCertificationId并将确切的公共ID传递给applicableCertification。 请勿从最新版本号推断root。 |
| 实例 ID | `GET /learningObjects/{id}?include=instances` | 针对包含的类型learningObjectInstance解析data.relationship.instances.data[]。 检查预期的计划和状态。 |
| 注册 ID | `Learner GET /enrollments; Admin GET /users/{id}/enrollments` | 读取数据[].id。 有意设置filter.loTypes；默认值为course。 学习对象小学注册关系并非每次多次注册。 对于学习者的其他注册，请在学习者列表中发送`includeMultiInstanceEnrollments=true`，或保留创建注册时返回的ID。 |
| 目标用户ID | `GET /user for self; authorized Admin GET /users for another learner` | 请使用返回的用户ID，而不是电子邮件或显示名称。 管理员选择的路径不会更改令牌所有者。 |
| 模块/学习资源标识 | `LO detail with include=instances.loResources` | 按照所选实例loResources链接进行操作；使用learningObjectResource ID，而不是资源ID。 |
| 内容资源ID | `LO detail with include=instances.loResources.resources` | 解析模块资源与资源的关系。 本地化资源或交付资源与其模块不同。 |
| 资源级别ID | `Learner GET /enrollments/{id}?include=loResourceGrades` | 读取learningObjectResourceGrade链接。 遵循loResource来标识其模块，而不是拆分等级ID。 |
| 已配置的徽章ID | `LO detail with include=instances.badge; or skills.skillLevel.badge` | 解析类型徽章。 这是定义，不是得奖。 |
| 已获得的徽章ID | `Enrollment detail with include=learnerBadge; or the supported userBadges endpoints` | 解析类型userBadge。 其模型关系可以针对learningObject或skillLevel。 |
| 技能和技能级别ID | `GET /skills; GET /skills/{id}?include=levels; or LO detail include=skills.skillLevel.skill` | 将技能ID用于技能API。 对于filter.skillName ，请使用名称；对于filter.skill.level ，请使用配置的级别值，而不是技能级别的复合ID。 |
| 目录ID | `GET /catalogs in the matching authorized role` | 在filter.catalogIds中使用返回的目录ID；列出ID不会添加目录共享。 |
| 内部/外部作者标识符 | `Learner LO detail authorDetails and the authors relationship` | 将authorId及其authorType用于查询作者筛选器。 外部作者标识符不会自动成为用户ID。 |
| 公告组ID | `Learner GET /users/{userId}/userGroups?filter.announcedGroupsOnly=true` | 请使用可供学习者用于公告筛选的组，而不是任意的管理员组。 |
| 目录标签值标识符 | `Learner GET /data/filters?type=catalogLabel` | 在高级标签过滤器中使用返回的标签值标识符；标签不是目录ID。 |
| 结构化位置筛选器值 | `Learner GET /data/filters?type=structuredLocations` | 使用返回的国家/地区、州/省或国家/地区、州/省或城市层次结构值；它不是教室名称或发明的数字。 |
| 城市、标签和技能名称筛选值 | `Learner GET /data with filter.cityName, filter.tagName or filter.skillName` | 使用完全相同的已配置字符串。 这些滤镜使用名称，而不是对象ID。 |
| 推荐标准 | `Learner GET /recommendationProducts and GET /recommendationRoles` | 为查询对象使用配置的条件名称/级别。 |
| 反馈问题Id | `GET /learningObjects/{loId}/instances/{loInstanceId}/l1Feedback` | 读取data.attributes.questions[].questionId和匹配类型、强制和范围/文本设置。 |
| 会议室ID | `LO detail with include=instances.loResources.resources.room` | 读取返回的资源会议室链接；不要通过多元化资源类型来构建会议室终结点。 |

### 公开学习对象类型

| attributes.loType | 产品术语 | 学习对象标识示例 |
| --- | --- | --- |
| 课程 | 课程 | `course:77341` |
| learningProgram | 学习计划/学习路径 | `learningProgram:9102` |
| 认证 | 认证 | `certification:2201` |
| jobAid | 工作辅助 | `jobAid:8801` |

上面的每一行都使用JSON资源类型`learningObject`。 实例、注册、学习对象资源和内容资源会保留各自返回的ID和类型。 下面的示例不建立ID生成格式。

### 阅读上下文中的字段

- 响应属性不是可写请求字段。 使用端点的单独正文示例并编写规则。
- `duration`和`creditDuration`是不同的字段；信用期单位遵循帐户配置的术语。 不要将每个持续时间重新标记为实时会话占用时间。
- 学习对象上的`enrollment`是学习者上下文，而不是管理员名册。 使用预期学习者和实例的注册端点。
- `products`和`roles`是较旧的推荐属性；请使用`recommendationProducts`和`recommendationRoles`关系进行新扩展。
- 被省略、空或Null关系需要与包含对象不可用的链接进行不同的处理。 按照第五部分中的演练进行操作。
- 启动/下载/校样URL可能会携带授权或到期信息。 请勿发布它们，或者假定它们永久有效。

### 响应字段引用

### `learningObject`

下面的字段描述的是响应模型，没有写入模型的权限。 资源类型、注册状态、帐户设置或可用关系可以确定返回哪些值。 参照中存在模型并不能使所有操作都可供该角色使用。

**读取意义列中的标记和前缀。** `[enforced]`标记API从响应中省略的字段，除非您用`enforcedFields`查询参数请求它，例如`enforcedFields[learningObject]=catalogLabels`（一种资源类型的字段名称列表，以逗号分隔）。 如果标记字段在没有请求的情况下返回，则将其视为可选字段。 `[DEPRECATED]`标记保持兼容的字段；请使用注释中命名的替换项。 前导`name::`命名相关值或嵌套值的资源或对象类型；例如，`user::`表示`user`资源。

| 属性 | JSON类型 | 已发布的模型上下文 | 含义 |
| --- | --- | --- | --- |
| `adaptiveConfigs` | 对象数组 | 管理员 | [强制] adaptiveConfig：：课程的每个（模块、用户 — 组）自适应规则的平面列表。 每个条目都使用必填标志将loResource绑定到用户组。 仅限管理员。 |
| `analysisLaunchUrl` | 字符串 | Prime 中的讲师 | 仅工作辅助，并且仅当loSubType为AI_COACH时：LTI重新启动URL以查看以前生成的AI指导分析，或者空字符串（如果尚不存在） |
| `authorDetails` | 对象数组 | Prime 中的讲师 | 作者：学习对象作者的详细信息 |
| `authorNames` | 字符串数组 | 学习者/管理员 | 学习对象的作者名称。 还包括旧版作者 |
| `bannerUrl` | 字符串 | 学习者/管理员 | 学习对象的横幅URL |
| `catalogLabels` | 对象数组 | 学习者/管理员 | [强制]目录标签：：与给定学习对象关联的目录标签 |
| `catalogs` | 字符串数组 | 学习者/管理员 | 目录成员资格属性。 不是名为catalogs的关系，也不是包含路径。 |
| `completionDateSameAsApprovalDate` | 布尔值 | 学习者/管理员 | 学习对象的完成日期 |
| `creditDuration` | BigDecimal | Prime 中的讲师 | 学习对象的积分持续时间。 原始数值，其单位由帐户命名法定义。 |
| `dateCreated` | 字符串 | 学习者/管理员 | 学习对象的创建日期。 日期采用ISO 8601格式：yyy-MM-ddTHH:mm:ss.fffZ |
| `datePublished` | 字符串 | 学习者/管理员 | 学习对象的发布日期。 日期采用ISO 8601格式：yyy-MM-ddTHH:mm:ss.fffZ |
| `dateUpdated` | 字符串 | 学习者/管理员 | 学习对象的修改日期。 日期采用ISO 8601格式：yyy-MM-ddTHH:mm:ss.fffZ |
| `downloadable` | 布尔值 | 学习者/管理员 | 学习对象是否可下载。 |
| `duration` | 整数 | Prime 中的讲师 | 学习对象的持续时间（秒）。 目前，此字段表示课程中所有自学模块的总持续时间。 |
| `effectiveModifiedDate` | 字符串 | 学习者/管理员 | 修改学习对象时的上次日期。 |
| `effectivenessData` | 字符串 | 学习者/管理员 | 学习对象的[强制]效果数据 |
| `effectivenessIndex` | 整数 | 学习者/管理员 | 学习对象效果指标 |
| `enrollmentType` | 字符串 | 学习者/管理员 | 学习对象的注册类型。 自助注册、经理指派、经理审批和自动注册 |
| `extensionOverrides` | 对象数组 | 学习者/管理员 | [强制]本机扩展：：学习对象中的扩展覆盖 |
| `externalSkillNames` | 字符串数组 | 学习者/管理员 | 与学习对象关联的外部技能名称 |
| `gracePeriod` | 整数 | 学习者/管理员 | 认证的宽限期 |
| `gradebookAllModules` | 布尔值 | 学习者/管理员 | gradebook是否适用于课程中的所有模块 |
| `gradebookEnabled` | 布尔值 | 学习者/管理员 | 是否为该课程启用gradebook |
| `gradebookPassingScore` | 整数 | 学习者/管理员 | 为课程分级簿配置的及格分数 |
| `gradebookVisibleLearner` | 布尔值 | 学习者/管理员 | 课程学习者是否看见Gradebook |
| `hasOptionalLoResources` | 布尔值 | 学习者/管理员 | 给定学习对象的学习对象是否具有任何可选模块 |
| `hasPreview` | 布尔值 | 学习者/管理员 | 学习对象是否包含预览模块 |
| `imageUrl` | 字符串 | 学习者/管理员 | 学习对象的缩略图URL |
| `instanceSwitchEnabled` | 布尔值 | 学习者（仅限课程） | 课程是否允许学习者切换到其他实例。 API引用列出了两个角色的字段，但管理员响应不包含此字段 |
| `isAdaptive` | 布尔值 | 学习者/管理员 | 学习对象是否自适应 |
| `isAlternateComplete` | 布尔值 | Prime 中的讲师 | 该学习对象是否已被另一个学习对象完成 |
| `isBookmarked` | 布尔值 | 学习者/管理员 | 学习对象是否已添加书签。 |
| `isEnhancedLP` | 布尔值 | 学习者/管理员 | 学习计划是否为增强学习对象 |
| `isExternal` | 布尔值 | 学习者/管理员 | 学习对象是内部还是外部 |
| `isMqaEnabled` | 布尔值 | 学习者/管理员 | 是否启用多次测试尝试 |
| `isPrerequisiteEnforced` | 布尔值 | 学习者/管理员 | 学习对象中是否强制实施必备学习对象？ |
| `isSubLoOrderEnforced` | 布尔值 | 学习者/管理员 | 子学习对象在学习对象中是否强制顺序？ |
| `loFormat` | 字符串 | 学习者/管理员 | 学习对象的交付类型，例如在线/混合/F2F/活动/VC |
| `loResourceCompletionCount` | 整数 | 学习者/管理员 | 完成课程所需消耗的最少学习资源数量 |
| `loSubType` | 字符串 | 学习者/管理员 | 学习对象的类型，例如基于联机、F2F、混合、VC或活动 |
| `loType` | 字符串 | 学习者/管理员 | 学习对象的类型，例如课程、学习计划、认证、工作辅助 |
| `localizedMetadata` | 对象数组 | 学习者/管理员 | 本地化的元数据对象。 读取所需的区域设置及其名称/说明；不要假定数组索引零是所需的语言。 |
| `moduleResetEnabled` | 布尔值 | 学习者/管理员 | 为此帐户启用模块进度重置 |
| `modulesMandatory` | 布尔值 | 学习者/管理员 | 认证的必修模块 |
| `multienrollmentEnabled` | 布尔值 | 学习者（仅限课程） | 课程是否允许学习者注册多个实例。 API引用列出了两个角色的字段，但管理员响应不包含此字段 |
| `prequisiteConstraints` | 对象数组 | 学习者/管理员 | 前提条件约束。 拼写prequisiteConstraints是公共JSON键。 |
| `price` | 编号 | 学习者/管理员 | 学习对象的价格 |
| `products` | 对象数组 | 学习者/管理员 | [已弃用] [已强制]推荐产品：：学习对象的推荐产品 |
| `rating` | 对象 | 学习者/管理员 | 评分：学习对象的评分 |
| `recurVersion` | 整数 | 学习者/管理员 | 认证的重复版本 |
| `recurred` | 布尔值 | 学习者/管理员 | 认证是否已重复出现 |
| `recurringMonths` | 整数 | 学习者/管理员 | 认证的重复月份 |
| `retireOn` | 字符串 | 学习者/管理员 | 停用学习对象的日期。 日期采用ISO 8601格式：yyy-MM-ddTHH:mm:ss.fffZ |
| `roles` | 对象数组 | 学习者/管理员 | [已弃用] [已强制]推荐角色：：学习对象的推荐角色 |
| `rootCertificationId` | 字符串 | 学习者/管理员 | 认证链的公共根认证ID；请使用适用认证的学习者详细信息结果。 |
| `sections` | 对象数组 | 学习者/管理员 | [强制执行]节： LP中的节 |
| `showAggregatedResources` | 布尔值 | 学习者/管理员 | 显示在“学习路径”层级汇总的组成课程资源 |
| `state` | 字符串 | 学习者/管理员 | 学习对象的当前状态。 可能的值为“已发布”和“已过期” |
| `tags` | 字符串数组 | 学习者/管理员 | 与学习对象关联的标签 |
| `unenrollmentAllowed` | 布尔值 | 学习者/管理员 | 是否允许学习者自行取消注册 |
| `uniqueId` | 字符串 | 学习者/管理员 | 作者/管理员为学习对象分配的唯一ID |
| `whoShouldTake` | 字符串数组 | 学习者/管理员 | 有关学习对象适用对象的说明。 目前仅限于课程 |

| 关系 | 已发布的模型上下文 | 目标和含义 |
| --- | --- | --- |
| `alternateCompletions` | Prime 中的讲师 | learningObject：：此学习对象已替换完成的学习对象。 仅返回最新的此类学习对象。 |
| `authors` | 学习者/管理员 | 用户：学习对象的作者 |
| `enrollment` | Prime 中的讲师 | learningObjectInstanceEnrollment：此用户学习对象的主要注册ID。 |
| `instances` | 学习者/管理员 | [强制]学习对象实例：与学习对象关联的实例 |
| `prerequisiteLOs` | 学习者/管理员 | [强制]学习对象：：学习对象的先决条件 |
| `recommendationProducts` | 学习者/管理员 | recommendationProduct：：学习对象的推荐产品 |
| `recommendationRoles` | 学习者/管理员 | recommendationRole：学习对象的推荐产品 |
| `skills` | 学习者/管理员 | learningObjectSkill：与学习对象关联的技能。 对于学习计划和认证，它将提供所有subLo技能。 |
| `subLOs` | 学习者/管理员 | [强制]学习对象：：此学习对象包含的子学习对象。 |
| `supplementaryLOs` | 学习者/管理员 | [强制]学习对象：：学习对象的补充工作辅助内容 |
| `supplementaryResources` | 学习者/管理员 | [强制]资源：学习对象的补充内容 |

### `learningObjectInstance`

下面的字段描述的是响应模型，没有写入模型的权限。 资源类型、注册状态、帐户设置或可用关系可以确定返回哪些值。 参照中存在模型并不能使所有操作都可供该角色使用。

| 属性 | JSON类型 | 已发布的模型上下文 | 含义 |
| --- | --- | --- | --- |
| `completionDeadline` | 字符串 | 学习者/管理员 | 学习对象实例的完成截止日期。 日期采用ISO 8601格式：yyyy-MM-ddTHH:mm:ss.fffZ。 对于认证实例，从注册日期起算需要几天才能完成。 |
| `dateCreated` | 字符串 | 学习者/管理员 | 学习对象实例的创建日期。 日期采用ISO 8601格式：yyy-MM-ddTHH:mm:ss.fffZ |
| `enabledL1FeedbackForEachCourse` | 布尔值 | 学习者/管理员 | 根据课程级别应用的设置，是否为学习计划的每门课程启用L1反馈 |
| `enrollmentDeadline` | 字符串 | 学习者/管理员 | 学习对象实例的注册截止日期。 日期采用ISO 8601格式：yyyy-MM-ddTHH:mm:ss.fffZ。 |
| `gamificationEnabled` | 布尔值 | 学习者/管理员 | 是否在学习对象实例上启用游戏 |
| `isAET` | 布尔值 | Prime 中的讲师 | 是否为AET实例 |
| `isDefault` | 布尔值 | 学习者/管理员 | 是否为默认学习对象实例 |
| `isFlexible` | 布尔值 | 学习者/管理员 | 指示学习者是否可以在可用子学习对象实例之间进行选择 |
| `locale` | 字符串 | 学习者/管理员 | 与实例关联的区域设置 |
| `localizedMetadata` | 对象数组 | 学习者/管理员 | 本地化的元数据对象。 读取所需的区域设置及其名称/说明；不要假定数组索引零是所需的语言。 |
| `seatLimit` | 整数 | 学习者/管理员 | 为给定learningObject分配的最大名额。 |
| `startDate` | 字符串 | 学习者/管理员 | 学习对象实例的开始日期。 日期采用ISO 8601格式：yyyy-MM-ddTHH:mm:ss.fffZ。 |
| `state` | 字符串 | 学习者/管理员 | 学习对象实例的当前状态。 可能的值为“活动”和“已弃用” |
| `timeZoneCode` | 字符串 | Prime 中的讲师 | 学习对象实例的时区代码 |
| `type` | 字符串 | 学习者/管理员 | 类型 |
| `unenrollmentDeadline` | 字符串 | 学习者/管理员 | 学习对象实例的取消注册截止日期。 日期采用ISO 8601格式：yyyy-MM-ddTHH:mm:ss.fffZ。 |
| `validity` | 字符串 | 学习者/管理员 | 学习对象的有效期。 如果不存在，则有效期为永久。 其格式为：数字后跟持续时间。 例如：- 8d（表示8天）或12m（表示12个月）或1y（表示1年）等 |

| 关系 | 已发布的模型上下文 | 目标和含义 |
| --- | --- | --- |
| `badge` | 学习者/管理员 | 徽章：与学习对象实例关联的徽章 |
| `enrollment` | Prime 中的讲师 | [强制]学习对象实例注册：用户此学习对象实例的注册ID。 此字段目前仅适用于课程。 |
| `l1FeedbackInfo` | 学习者/管理员 | feedbackInfo： L1反馈信息 |
| `learningObject` | 学习者/管理员 | learningObject：：与学习对象实例关联的学习对象 |
| `loResources` | 学习者/管理员 | learningObjectResource：与学习对象实例关联的学习对象资源 |
| `subLoInstances` | 学习者/管理员 | learningObjectInstance：与此学习对象实例关联的子学习对象实例 |

### `learningObjectInstanceEnrollment`

下面的字段描述的是响应模型，没有写入模型的权限。 资源类型、注册状态、帐户设置或可用关系可以确定返回哪些值。 参照中存在模型并不能使所有操作都可供该角色使用。

| 属性 | JSON类型 | 已发布的模型上下文 | 含义 |
| --- | --- | --- | --- |
| `completionDeadline` | 字符串 | 学习者/管理员 | 学习对象注册的完成截止日期 |
| `dateCompleted` | 字符串 | 学习者/管理员 | 完成学习对象注册的日期。 日期采用ISO 8601格式：yyy-MM-ddTHH:mm:ss.fffZ |
| `dateEnrolled` | 字符串 | 学习者/管理员 | 学习对象注册的注册日期。 日期采用ISO 8601格式：yyy-MM-ddTHH:mm:ss.fffZ |
| `dateStarted` | 字符串 | 学习者/管理员 | 学习对象注册的开始日期。 日期采用ISO 8601格式：yyy-MM-ddTHH:mm:ss.fffZ |
| `enrollmentSource` | 字符串 | 学习者/管理员 | 学习对象注册的源。 可能的值为SELF_ENROLL、ADMIN_ENROLL、MGR_ENROLL、MGR_APPROVAL、AUTO_ENROLL和LMS_MIGRATION |
| `hasPassed` | 布尔值 | 学习者/管理员 | [强制]是否通过学习对象注册 |
| `lastAccessDate` | 字符串 | 学习者/管理员 | 内容访问结束日期。 不是学习者上次访问内容的时间；管理员课程PATCH会更新此字段。 |
| `previousExpiryDate` | 字符串 | 学习者/管理员 | 认证的[强制]前到期日期 |
| `previousState` | 字符串 | 学习者/管理员 | [已强制执行]之前的认证状态 |
| `progressPercent` | 整数 | 学习者/管理员 | 学习对象注册的[强制]进度百分比 |
| `purchasedPrice` | 编号 | 学习者/管理员 | 学习对象的购买价格 |
| `rating` | 编号 | 学习者/管理员 | 学习者提供的学习对象的[强制]评分 |
| `score` | 编号 | 学习者/管理员 | 此学习对象注册中获得[强制]分数 |
| `state` | 字符串 | 学习者/管理员 | 学习对象注册的当前状态。 可能的值包括STARTED、ENROLLED、WAITING、PENDING_APPROVAL、PENDING_ACCEPTION、COMPLETED、EXPIRED、REJECTED、EXPIRING |
| `url` | 字符串 | 学习者/管理员 | 外部认证证明URL。 提交学习者证明时使用此公钥。 |

| 关系 | 已发布的模型上下文 | 目标和含义 |
| --- | --- | --- |
| `learner` | 学习者/管理员 | 用户：学习对象注册的学习者ID |
| `learnerBadge` | 学习者/管理员 | userBadge：与学习对象注册关联的徽章 |
| `learningObject` | 学习者/管理员 | learningObject：：学习对象注册的学习对象ID |
| `loInstance` | 学习者/管理员 | learningObjectInstance：学习对象注册的学习对象实例 |
| `loResourceGrades` | 学习者/管理员 | [强制]学习对象资源等级：：学习对象资源等级ID对此学习对象有效。 将仅适用于课程。 |

### `learningObjectResource`

下面的字段描述的是响应模型，没有写入模型的权限。 资源类型、注册状态、帐户设置或可用关系可以确定返回哪些值。 参照中存在模型并不能使所有操作都可供该角色使用。

| 属性 | JSON类型 | 已发布的模型上下文 | 含义 |
| --- | --- | --- | --- |
| `analysisLaunchUrl` | 字符串 | Prime 中的讲师 | 仅工作辅助，并且仅当loSubType为AI_COACH时：LTI重新启动URL以查看以前生成的AI指导分析，或者空字符串（如果尚不存在） |
| `checklistComment` | 字符串 | Prime 中的讲师 | 审阅者对清单评估的评论 |
| `checklistEvaluationStatus` | 字符串 | 学习者/管理员 | 清单评估状态，即 挂起，通过，失败 |
| `creditDuration` | BigDecimal | 学习者/管理员 | 模块或会话的学分持续时间。 原始数值，其单位由帐户命名法定义。 |
| `externalReporting` | 布尔值 | 学习者/管理员 | 如果为true，则模块在Prime中播放时不发送报告信息 |
| `hasContentDrivenAttemptTracking` | 布尔值 | 学习者/管理员 | 资源是否启用了内容驱动尝试跟踪 |
| `isChecklistMandatory` | 布尔值 | 学习者/管理员 | 如果资源类型是ACTIVITY，而资源SubType是CHECKLIST，则清单类型可以是强制的，也可以是非强制的 |
| `isExpiredSubmission` | 布尔值 | Prime 中的讲师 | 提交内容已过期时 |
| `launchMode` | 字符串 | 学习者/管理员 | 模块启动模式：EMBED在播放器内启动；弹出窗口在新窗口中启动 |
| `learnerAttemptInfo` | 对象 | Prime 中的讲师 | learnerAttemptInfo：尝试获取给定学习者资源中的学习者信息 |
| `loResourceType` | 字符串 | 学习者/管理员 | 学习对象资源的类型。 可能的值包括“Content”（内容）、“Pre Work”（准备工作）、“Pre Test”（预测试）、“Test Out”（测试） |
| `localizedMetadata` | 对象数组 | 学习者/管理员 | 本地化的元数据对象。 读取所需的区域设置及其名称/说明；不要假定数组索引零是所需的语言。 |
| `mandatory` | 布尔值 | Prime 中的讲师 | LOResource是否为必填项 |
| `multipleAttempt` | 对象 | 学习者/管理员 | multipleAttempt：：模块的多次尝试信息 |
| `multipleAttemptEnabled` | 布尔值 | 学习者/管理员 | 是否在模块级别启用多次尝试。 |
| `previewEnabled` | 布尔值 | 学习者/管理员 | 是否为预览模块 |
| `resourceSessionState` | 字符串 | Prime 中的讲师 | 仅当学习者处于资源会话的轮候表状态时，才显示 |
| `resourceSubType` | 字符串 | 学习者/管理员 | 活动的类型。 可能的值为“无”、“提交” |
| `resourceType` | 字符串 | 学习者/管理员 | 资源的类型。 可能的值为E-LEARNING、ACTIVITY、F2F、VC |
| `sessionRecordingInfo` | 对象数组 | 学习者/管理员 | sessionRecordingInfo：：会话录制的详细信息。 |
| `showChecklistComment` | 布尔值 | Prime 中的讲师 | 学习者是否可以看到审阅者的注释 |
| `showReviewerNameToLearner` | 布尔值 | Prime 中的讲师 | 学习者是否可以看到审阅者的姓名 |
| `submissionDate` | 字符串 | 学习者/管理员 | 提交日期 |
| `submissionEnabled` | 布尔值 | 学习者/管理员 | 是否已启用活动的文件提交 |
| `submissionState` | 字符串 | 学习者/管理员 | 提交的状态，即 PENDING_SUBMISSION， PENDING_APPROVAL， APPROVED |
| `submissionUrl` | 字符串 | 学习者/管理员 | ResourceSubType SUBMISSION的活动loResource的文件提交URL |
| `timeSlot` | 对象 | 学习者/管理员 | 时隙：冲突的时隙 |
| `vcHostingSystem` | 字符串 | 学习者/管理员 | VC托管系统 — Adobe Connect、BJ、连接器等 |
| `version` | 整数 | 学习者/管理员 | 学习对象资源的版本 |
| `weight` | 编号 | 学习者/管理员 | 学习对象资源的加权百分比(0-100) |

| 关系 | 已发布的模型上下文 | 目标和含义 |
| --- | --- | --- |
| `checklistReviewedBy` | Prime 中的讲师 | 用户：评估清单的用户 |
| `learningObject` | 学习者/管理员 | learningObject：：学习对象资源的学习对象（课程/工作辅助）ID |
| `loInstance` | 学习者/管理员 | learningObjectInstance：学习对象资源的学习对象实例 |
| `resources` | 学习者/管理员 | 资源：此模块基于区域设置的资源 |

### `resource`

下面的字段描述的是响应模型，没有写入模型的权限。 资源类型、注册状态、帐户设置或可用关系可以确定返回哪些值。 参照中存在模型并不能使所有操作都可供该角色使用。

| 属性 | JSON类型 | 已发布的模型上下文 | 含义 |
| --- | --- | --- | --- |
| `CCCriteria` | 字符串 | 学习者/管理员 | 资源内容的URL。 需要使用嵌入式播放器播放此内容。 如果是F2F，则为教室的位置 |
| `authorDesiredDuration` | 整数 | 学习者/管理员 | 作者设置的学习对象的持续时间 |
| `avatarUrls` | 字符串数组 | 管理员 | 讲师的头像URL |
| `captionData` | 字符串数组 | 学习者/管理员 | 视频资源的字幕数据，包括语言、URL和元数据 |
| `captionSourceUrl` | 字符串 | 学习者/管理员 | 字幕源Url |
| `clearStateOnCmiExitNormal` | 布尔值 | 学习者/管理员 | [强制]清除cmi.exit=normal上的状态数据 |
| `completionDeadline` | 字符串 | 学习者/管理员 | VC、F2F资源类型的完成截止日期 |
| `contentStructureInfoUrl` | 字符串 | 学习者/管理员 | CAPI资源的内容结构信息URL |
| `contentType` | 字符串 | 学习者/管理员 | 与资源关联的内容类型。 可能的值包括AICC、CP、DOC、脱机、PDF、PPT、PR、SCORM12、SCORM2004、TINCAN、VIDEO、Virtual Classroom、Activity、Classroom、Adobe Connect |
| `contentZipSize` | 整数 | 学习者/管理员 | 资源内容的ZIP大小（如果可用） |
| `contentZipUrl` | 字符串 | 学习者/管理员 | 资源内容的Zip URL（如果可用） |
| `dateCreated` | 字符串 | 学习者/管理员 | 资源的创建日期。 日期采用ISO 8601格式：yyy-MM-ddTHH:mm:ss.fffZ |
| `dateStart` | 字符串 | 学习者/管理员 | VC、F2F资源类型的开始时间 |
| `desiredDuration` | 整数 | 学习者/管理员 | 所需资源的持续时间 |
| `downloadUrl` | 字符串 | 学习者/管理员 | 资源内容的下载URL（如果可用） |
| `extraData` | 字符串 | 学习者/管理员 | 播放资源所需的任何其他额外数据。 |
| `hasQuiz` | 布尔值 | 学习者/管理员 | 资源中是否有测验内容？ |
| `hasToc` | 布尔值 | 学习者/管理员 | 资源中是否包含目录？ |
| `inferPassOnComplete` | 布尔值 | 学习者/管理员 | [强制]根据完成状态假设非测验现场资源通过 |
| `instructorNames` | 字符串数组 | 学习者/管理员 | VC和F2F资源的讲师姓名 |
| `isDefault` | 布尔值 | 学习者/管理员 | 资源是否为默认资源 |
| `isExternalUrl` | 布尔值 | 学习者/管理员 | 如果附件是外部URL |
| `launchUrl` | 字符串 | 学习者/管理员 | 与学习对象模块关联的启动URL |
| `locale` | 字符串 | 学习者/管理员 | 资源的区域设置 |
| `location` | 字符串 | 学习者/管理员 | 资源内容的URL。 需要使用嵌入式播放器播放此内容。 如果是F2F，则为教室的位置 |
| `name` | 字符串 | 学习者/管理员 | 资源的名称 |
| `onlyQuiz` | 布尔值 | 学习者/管理员 | 资源中是否只有测验内容？ |
| `reportingInfo` | 字符串 | 学习者/管理员 | 此资源的报告信息 |
| `reportingType` | 字符串 | 学习者/管理员 | 报告类型。 可能的值为NONE、AICC、CAPI、SCORM12、SCORM2004、TINCAN |
| `roomLocation` | 字符串 | 学习者/管理员 | 虚拟教室位置信息 |
| `seatLimit` | 整数 | 学习者/管理员 | 如果是F2f，则将是教室里的座位数 |
| `timeZoneCode` | 字符串 | 学习者/管理员 | VC、F2F资源类型会话的时区代码 |
| `type` | 字符串 | 学习者/管理员 | 类型 |

| 关系 | 已发布的模型上下文 | 目标和含义 |
| --- | --- | --- |
| `room` | 学习者/管理员 | 文件室：与资源关联的文件室 |

### `learningObjectResourceGrade`

下面的字段描述的是响应模型，没有写入模型的权限。 资源类型、注册状态、帐户设置或可用关系可以确定返回哪些值。 参照中存在模型并不能使所有操作都可供该角色使用。

| 属性 | JSON类型 | 已发布的模型上下文 | 含义 |
| --- | --- | --- | --- |
| `completed` | 布尔值 | 学习者/管理员 | loResource已完成评分 |
| `dateCompleted` | 字符串 | 学习者/管理员 | 完成学习对象资源注册的日期。 日期采用ISO 8601格式：yyy-MM-ddTHH:mm:ss.fffZ |
| `dateStarted` | 字符串 | 学习者/管理员 | 学习对象资源注册的开始日期。 日期采用ISO 8601格式：yyy-MM-ddTHH:mm:ss.fffZ |
| `dateSuccess` | 字符串 | 学习者/管理员 | 学习对象资源注册成功日期。 日期采用ISO 8601格式：yyy-MM-ddTHH:mm:ss.fffZ |
| `duration` | 编号 | 学习者/管理员 | 此学习对象资源花费的时间（秒） |
| `hasPassed` | 布尔值 | 学习者/管理员 | 是否传递了学习对象资源注册 |
| `highestScore` | 编号 | 学习者/管理员 | 此学习对象资源注册中获得的最高分数 |
| `maxScore` | 编号 | 学习者/管理员 | 此学习对象资源注册中可达到的最高分数 |
| `progressPercent` | 整数 | 学习者/管理员 | 学习对象资源注册的进度百分比 |
| `score` | 编号 | 学习者/管理员 | 此学习对象资源注册中的得分 |

| 关系 | 已发布的模型上下文 | 目标和含义 |
| --- | --- | --- |
| `loResource` | 学习者/管理员 | learningObjectResource：学习对象资源注册的学习对象资源ID |

### `feedbackInfo`

下面的字段描述的是响应模型，没有写入模型的权限。 资源类型、注册状态、帐户设置或可用关系可以确定返回哪些值。 参照中存在模型并不能使所有操作都可供该角色使用。

| 属性 | JSON类型 | 已发布的模型上下文 | 含义 |
| --- | --- | --- | --- |
| `questions` | 对象数组 | 学习者/管理员 | 反馈问题：反馈问题 |
| `score` | 整数 | 学习者/管理员 | 反馈分数 |
| `showAutomatically` | 布尔值 | 学习者/管理员 | 完成后是否自动显示反馈 |

未在此响应模型上定义关系扩展。

### `feedbackQuestion`

下面的字段描述的是响应模型，没有写入模型的权限。 资源类型、注册状态、帐户设置或可用关系可以确定返回哪些值。 参照中存在模型并不能使所有操作都可供该角色使用。

| 属性 | JSON类型 | 已发布的模型上下文 | 含义 |
| --- | --- | --- | --- |
| `answer` | 字符串 | 学习者/管理员 | 对反馈问题的答复 |
| `localizedMetadata` | 对象数组 | 学习者/管理员 | 本地化的元数据对象。 读取所需的区域设置及其名称/说明；不要假定数组索引零是所需的语言。 |
| `mandatory` | 布尔值 | 学习者/管理员 | 此问题是否为必填问题 |
| `order` | 整数 | 学习者/管理员 | 问题在整个反馈问题列表中的顺序 |
| `questionId` | 字符串 | 学习者/管理员 | 反馈问题的问题ID |
| `questionType` | 字符串 | 学习者/管理员 | 反馈问题的问题类型。 可能的值为l1Qualidatic、likeability、scaleTen |
| `rangeEnd` | 整数 | 学习者/管理员 | NPS类型问题范围结束（仅适用于新的反馈表单工作流程） |
| `rangeStart` | 整数 | 学习者/管理员 | NPS类型问题的范围开始（仅适用于新的反馈表单工作流程） |
| `textMaxLength` | 整数 | 学习者/管理员 | 定性/文本类型问题允许的最大答案长度（仅适用于新的反馈表单工作流程） |

未在此响应模型上定义关系扩展。

### `sessionConflict`

下面的字段描述的是响应模型，没有写入模型的权限。 资源类型、注册状态、帐户设置或可用关系可以确定返回哪些值。 参照中存在模型并不能使所有操作都可供该角色使用。

此模型在其发布的形状中没有业务属性；请使用其关系。

| 关系 | 已发布的模型上下文 | 目标和含义 |
| --- | --- | --- |
| `course` | 学习者/管理员 | learningObject：：冲突会话的课程 |
| `courseInstance` | 学习者/管理员 | learningObjectInstance：：冲突会话的课程实例 |
| `learningObjectResource` | 学习者/管理员 | learningObjectResource：冲突会话的学习对象资源 |
| `rootLearningObject` | 学习者/管理员 | learningObject：：冲突课程的根学习对象 |
| `rootLearningObjectInstance` | 学习者/管理员 | learningObjectInstance：学习对象资源的学习对象实例 |

### `recommendation`

下面的字段描述的是响应模型，没有写入模型的权限。 资源类型、注册状态、帐户设置或可用关系可以确定返回哪些值。 参照中存在模型并不能使所有操作都可供该角色使用。

| 属性 | JSON类型 | 已发布的模型上下文 | 含义 |
| --- | --- | --- | --- |
| `externalSkills` | 对象 | 学习者/管理员 | 因推荐该学习对象而获得的外部技能的详细信息 |
| `internalSkills` | 对象 | 学习者/管理员 | 由于推荐了学习对象而获得的内部技能的详细信息 |
| `reason` | 字符串数组 | 学习者/管理员 | 推荐原因 |
| `reasonModel` | 对象数组 | 学习者/管理员 | recommendationReasonModel： Recommendation reason |

| 关系 | 已发布的模型上下文 | 目标和含义 |
| --- | --- | --- |
| `learningObject` | 学习者/管理员 | 学习对象：推荐的学习对象ID |

### `learningObjectPreview`

下面的字段描述的是响应模型，没有写入模型的权限。 资源类型、注册状态、帐户设置或可用关系可以确定返回哪些值。 参照中存在模型并不能使所有操作都可供该角色使用。

| 属性 | JSON类型 | 已发布的模型上下文 | 含义 |
| --- | --- | --- | --- |
| `catalogLabels` | 对象数组 | 学习者/管理员 | [强制]目录标签：：与给定学习对象关联的目录标签 |
| `imageUrl` | 字符串 | 学习者/管理员 | 学习对象的缩略图URL |
| `localizedMetadata` | 对象数组 | 学习者/管理员 | 本地化的元数据对象。 读取所需的区域设置及其名称/说明；不要假定数组索引零是所需的语言。 |

未在此响应模型上定义关系扩展。

### `loInstanceSummary`

下面的字段描述的是响应模型，没有写入模型的权限。 资源类型、注册状态、帐户设置或可用关系可以确定返回哪些值。 参照中存在模型并不能使所有操作都可供该角色使用。

| 属性 | JSON类型 | 已发布的模型上下文 | 含义 |
| --- | --- | --- | --- |
| `asOf` | 字符串 | 学习者/管理员 | 最新响应的时间戳 |
| `completionCount` | 整数 | 学习者/管理员 | 已完成给定learningObject实例的学习者计数 |
| `enrollmentCount` | 整数 | 学习者/管理员 | 给定learningObject实例中的注册计数 |
| `seatLimit` | 整数 | 学习者/管理员 | 给定learningObject实例中允许的最大席位数 |
| `waitlistCount` | 整数 | 学习者/管理员 | 注册等待队列中的学习者计数 |
| `waitlistLimit` | 整数 | 学习者/管理员 | 在学习对象实例上配置的轮候表的最大数量 |

未在此响应模型上定义关系扩展。

## 端点1

**GET/learningObjects**

**目的：**&#x200B;列出学习对象。

### 可用性和比率

| 上下文 | 可用性和OAuth授权 | 发布率 |
| --- | --- | --- |
| Prime 中的讲师 | `learner:read` | 70转/分钟 |
| 管理员 | `admin:read` | 500 rph |

**请求正文：**&#x200B;无。 此操作没有JSON请求正文。

### 参数

| 参数 | 位置 | 类型 | Prime 中的讲师 | 管理员 | 含义 |
| --- | --- | --- | --- | --- | --- |
| `include` | 查询 | 字符串 | 可选 | 可选 | 相关资源路径。 在此终结点和第5节中使用特定于角色的路径。 |
| `page[cursor]` | 查询 | 字符串 | 可选 | 可选 | 前一个请求返回的继续。 忽略第一个请求；保留角色、筛选、排序并包括未更改的内容。 |
| `page[limit]` | 查询 | 整数 | 可选；默认`10` | 可选；默认`10` | 页面大小：默认值10；包含非空的最大值为10，不包含非空的最大值为100。 示例中使用10。 |
| `filter.loTypes` | 查询 | 逗号分隔的字符串 | 可选；默认`"course"`；允许： `course`、`learningProgram`、`jobAid`、`certification` | 可选；默认`"course"`；允许： `course`、`learningProgram`、`jobAid`、`certification` | 根据学习对象的类型选择过滤器。 |
| `filter.catalogIds` | 查询 | 逗号分隔的字符串 | 可选 | 可选 | 提及要从中筛选结果的目录ID |
| `filter.learnerState` | 查询 | 逗号分隔的字符串 | 可选；允许： `enrolled`、`completed`、`started`、`notenrolled` | 未发布 | 从可用选项中根据学习者状态选择过滤器。 |
| `filter.bookmarks` | 查询 | 布尔值 | 可选 | 可选 | 选择是否要根据书签进行筛选。 如果选择此项，则除了page_limit、page_offset和includes之外，不适用于其他筛选器或字段。 |
| `sort` | 查询 | 字符串 | 可选；默认`"name"`；允许： `name`、`date`、`dateCreated`、`dateEnrolled`、`-name`、`-date`、`dueDate`、`-dateCreated`、`-dateEnrolled`、`effectiveness`、`rating`、`-rating`、`-recommendationScore` | 可选；默认`"name"`；允许： `name`、`date`、`-name`、`-date`、`dueDate`、`effectiveness`、`rating`、`-rating` | 选择要应用于结果的排序类型。 根据推荐分数排序仅适用于已启用PRL的学习对象 |
| `filter.cityName` | 查询 | 逗号分隔的字符串 | 可选 | 未发布 | 提供确切的城市名称以筛选结果。 |
| `filter.lo.locationId` | 查询 | 逗号分隔的字符串 | 可选 | 未发布 | 按位置ID（帐户默认区域设置）筛选学习对象。 接受一个或多个分层路径值：仅限国家/地区、国家/地区或国家/地区、国家/地区、城市。 Id由/data/filters？type=structuredLocations返回。 |
| `filter.announcedGroups` | 查询 | 逗号分隔的字符串 | 可选 | 未发布 | 提及公告组ID以筛选结果。 |
| `filter.skillName` | 查询 | 逗号分隔的字符串 | 可选 | 未发布 | 提供确切的技能名称以筛选结果。 |
| `filter.skill.level` | 查询 | 逗号分隔的字符串 | 可选 | 未发布 | 提及确切的技能级别以筛选结果。 |
| `filter.tagName` | 查询 | 逗号分隔的字符串 | 可选 | 未发布 | 提及准确的标签名称以筛选结果。 |
| `language` | 查询 | 逗号分隔的字符串 | 可选 | 未发布 | 要考虑的语言。 例如：- en、fr、ja等 |
| `ids` | 查询 | 逗号分隔的字符串 | 可选 | 可选 | 此资源最多有10个公共ID。 直接查找；不要将其与过滤搜索示例相结合，或者依赖普通分页。 |
| `filter.duration.range` | 查询 | 逗号分隔的字符串 | 可选 | 未发布 | 以逗号分隔的提及持续时间范围，例如“filter.duration.range=0-200,300-1200”。 |
| `filter.priceRange` | 查询 | 逗号分隔的字符串 | 可选 | 未发布 | 以逗号分隔的提及价格范围，例如“filter.priceRange=0-200,300-1200”。 |
| `filter.price` | 查询 | 字符串 | 可选；允许： `free`，`paid` | 未发布 | 设置filter.price=paid以仅获取付费学习对象。 filter.price=免费获取免费学习对象 |
| `filter.loFormat` | 查询 | 逗号分隔的字符串 | 可选；允许： `Activity`、`Blended`、`Classroom`、`Self Paced`、`Virtual Classroom` | 未发布 | 提及要应用为过滤器的一个或多个传递类型 |
| `filter.jobAidType` | 查询 | 字符串 | 可选；允许： `AI_COACH` | 未发布 | 按工作辅助类型筛选学习对象（仅适用于筛选工作辅助时） |
| `filter.ignoreHigherOrderLOEnrollment` | 查询 | 布尔值 | 可选 | 未发布 | 设置filter.ignoreHigherOrderLOEnrollment=true以列出属于高阶学习对象且学习者已注册的课程。 默认值为false，表示课程是高级学习对象的一部分，学习者未注册的位置将不会列出 |
| `filter.ignoreEnhancedLP` | 查询 | 布尔值 | 可选；默认`true` | 可选；默认`true` | 设置filter.ignoreEnhancedLP=false以列出增强的学习计划，默认值为true。 |
| `sortLanguage` | 查询 | 逗号分隔的字符串 | 可选 | 可选 | 搜索结果应按语言排序的顺序。 与name等排序参数一起使用。 最多可以传递4个值 |
| `filter.creationDate.range` | 查询 | 逗号分隔的字符串 | 可选 | 可选 | CreationDate时间范围筛选器。 只能传递一个时间范围，数组[startTime、endTime]，开始时间和结束时间都应采用ISO 8601格式 |
| `filter.excludeAdaptiveLps` | 查询 | 布尔值 | 可选 | 可选 | 从搜索结果中排除自适应LP |
| `filter.alternateCompleteLo.mode` | 查询 | 字符串 | 可选；允许： `union`，`intersection` | 可选；允许： `union`，`intersection` | 根据替代完成状态筛选学习对象。 允许的值： union （包括正常结果的替代完整LO）、intersection （仅返回替代完整LO） |
| `filter.alternateCompleteLo.exclude` | 查询 | 字符串 | 可选；允许： `completed` | 可选；允许： `completed` | 从替代完成结果中排除学习者状态。 仅当设置了filter.alternateCompleteLo.mode时才适用。 允许的值：已完成 |

### 从干净的列表开始

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.loTypes=course&page[limit]=10&sort=name
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": [
    {
      "id": "course:77341",
      "type": "learningObject",
      "attributes": {
        "loType": "course",
        "localizedMetadata": [
          {
            "locale": "en-US",
            "name": "Cloud Security Fundamentals"
          }
        ]
      }
    }
  ]
}
```

每个`data[]`记录都是`learningObject`。 读取`attributes.localizedMetadata[].name`而不是`attributes.name`。 成功清空页面可能表示没有匹配的可访问内容；在声明扫描完成之前检查是否继续。

### 学习者筛选和排序

- 默认学习对象类型为`course`，并非所有四种类型。 若要包含学习路径，请使用`learningProgram`；增强计划也需要`filter.ignoreEnhancedLP=false`。
- 从`GET /catalogs`获取目录ID；从学习者`GET /data`获取技能/标签/城市名称；从学习者`GET /data/filters`获取结构化位置和标签值。 第6节中的标识符引用区分了名称、层次结构值和ID。
- `filter.bookmarks=true`选择呼叫者的个人书签。 仅保留分页并包含控件；不要将其与其他滤镜合并。
- `ids`是最多10个已知学习对象ID的直接查找，而不是与每个搜索筛选器的交集。 保留返回的ID，不采用输入顺序。

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.loTypes=course&filter.learnerState=enrolled,started,completed&sort=dueDate&page[limit]=10
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.loTypes=learningProgram&filter.ignoreEnhancedLP=false&page[limit]=10&sort=name
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

`dueDate`、`dateEnrolled`和`-dateEnrolled`需要`enrolled`、`started`和`completed`的显式学习者状态子集。 请求`jobAid`时，`dateCreated`和`-dateCreated`被拒绝。 仅使用角色的参数表中的排序标记；未列出`-dueDate`。

### 管理员请求

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.loTypes=course,learningProgram,certification,jobAid&filter.ignoreEnhancedLP=false&page[limit]=10&sort=-date
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

仅对管理员列表使用有效的管理员过滤器。 不要依赖`sortLanguage`、`filter.creationDate.range`、`filter.excludeAdaptiveLps`或`filter.alternateCompleteLo`选项来缩小管理员结果的范围，即使它们出现在引用中也是如此。 `dueDate`不提供管理员到期日期排序，可返回带有HTTP 200的元数据警告。 首选`name`、`-name`、`date`、`-date`或其他适用的受支持顺序。

管理员列表不是所选学习者的视图。 它不会添加仅学习者注册关系。 使用相应的学习者令牌进行学习者发现，或使用管理员注册路径进行特定学习者分配。

### 添加支持的扩展

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.loTypes=course&page[limit]=10&sort=name&include=instances,skills.skillLevel.skill
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

使用第5节解析`instances`和`skills`链接。 使用学习对象详细信息（而非此列表）扩展整个`instances.loResources.resources`的模块。

### 错误和注意事项

| 条件 | HTTP和诊断 | 有序故障排除 |
| --- | --- | --- |
| 不兼容的书签过滤器 | 400； INCORRECT_FIELD_VALUE | &#x200B;1. 开发人员：从书签呼叫中删除目录、学习者状态、技能、标签、语言、ID、价格、持续时间、交付情况和其他过滤器。 2.开发人员：启动仅具有分页/包含控件的空白书签请求。 3.管理员/作者：无UI更改修复了不兼容的参数组合。 |
| 没有所需学习者状态的截止/注册日期排序 | 400； INCORRECT_FIELD_VALUE | &#x200B;1. 开发人员：add filter.learnerState=enrolled、started、completed或选择其他允许的排序。 2.开发人员：更改查询后重新启动分页。 3.管理员/作者：此格式规则无需更改UI。 |
| 未知城市或不可用的公告组 | 400； BAD_REQUEST | &#x200B;1. 开发人员：通过/data获取城市值，并通过学习者的userGroups请求获取公告组。 2.管理员：检查学习者的群组和公告受众是否缺少某个群组。 3.作者：仅在筛选值和受众正确无误之后才检查预期内容。 |
| 页面或ID批处理太大；包含无效 | 400； PAGE_LIMIT_OVER_MAX、BAD_REQUEST或模型路径诊断 | &#x200B;1. 开发人员：使用页面大小10、最多10个ID且支持的包含。 2.开发人员：将模块扩展移至学习对象详细信息。 3.集成管理员：仅当单独响应指示授权失败时，才检查授权。 |

积极的会员资格、推荐或可见性结果不能证明自助注册、付费权利、可用席位、满足的先决条件或启动权限。 发布、共享和实例设置仍适用。

### 分页排序和包含

- **分页：**&#x200B;光标；忽略第一个请求上的页面[光标]。 对于ID，不依赖于普通列表分页。 对书签路径使用单独的第5节规则。
- **排序：**&#x200B;特定于角色的值和默认值在参数表中。 上述日期/注册状态限制适用。
- **包括：**&#x200B;学习者和管理员支持学习对象关系。 从实例开始，然后选取skills.skillLevel.skill。 包含loResources的模块路径属于详细请求。

### 常见请求检查

对于身份验证或权限错误，请使用[访问和令牌](#error-access)。 对于格式错误的ID、参数或JSON，请使用[请求格式](#error-format)。 对于包含或分页错误，请使用[包含和分页](#error-include)。 这些故障排除部分确定了开发人员以及适用的集成管理员、管理员或作者检查。 不要重试未更改的错误请求。

## 端点2

**GET/learningObjects/{id}**

**目的：**&#x200B;检索学习对象。

### 可用性和比率

| 上下文 | 可用性和OAuth授权 | 发布率 |
| --- | --- | --- |
| Prime 中的讲师 | `learner:read` | 15转/分钟 |
| 管理员 | `admin:read` | 500 rph |

**请求正文：**&#x200B;无。 此操作没有JSON请求正文。

### 参数

| 参数 | 位置 | 类型 | Prime 中的讲师 | 管理员 | 含义 |
| --- | --- | --- | --- | --- | --- |
| `include` | 查询 | 字符串 | 可选 | 可选 | 相关资源路径。 在此终结点和第5节中使用特定于角色的路径。 |
| `id` | 路径 | 字符串 | 必填项 | 必填项 | 提及为其请求数据的学习对象的ID，该ID受制于必要权限 |

### 清除学习者和管理员呼叫

从匹配角色的`GET /learningObjects`结果获取学习对象ID。

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "course:77341",
    "type": "learningObject",
    "attributes": {
      "loType": "course",
      "localizedMetadata": [
        {
          "locale": "en-US",
          "name": "Cloud Security Fundamentals"
        }
      ]
    },
    "relationships": {
      "instances": {
        "data": [
          {
            "id": "course:77341_88001",
            "type": "learningObjectInstance"
          }
        ]
      },
      "skills": {
        "data": [
          {
            "id": "course:77341_4101",
            "type": "learningObjectSkill"
          }
        ]
      }
    }
  }
}
```

这种简短的回答显示的是链接，而不是完全扩展的实例或技能。 学习者请求取决于学习者可见性。 管理上下文不是其他学习者的个人视图。

### 展开详细信息页面

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341?include=instances
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341?include=instances.loResources.resources,skills.skillLevel.skill,enrollment
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341?include=instances.loResources.resources,skills.skillLevel.skill
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

使用第5节中的确切链接遍历。 仅限学习者的`enrollment`关系是主注册，而不是多实例注册的完整历史记录。 管理员调用有意忽略此项。

对于名称和说明，请在`attributes.localizedMetadata`中选择所需的条目。 有效的区域设置或包含路径不会创建缺少的转换或放弃权限。 已配置的`instances.badge`和`skills.skillLevel.badge`是徽章定义，不是授予证明。

### 错误和注意事项

| 条件 | HTTP和诊断 | 有序故障排除 |
| --- | --- | --- |
| 裸露、格式错误或种类错误的LO标识符 | 400； BAD_REQUEST | &#x200B;1. 开发人员：使用/learningObjectsGET中确切的公共ID，包括其类型前缀。 2.开发人员：将ID编码为路径值并保留大小写。 3.管理员/作者：没有UI设置可以修复格式错误的标识符。 |
| 学习者上下文中的未知或不可见学习对象 | 400； OBJECT_DOESNT_EXIST | &#x200B;1. 开发人员：使用预期的学习者令牌和区域主持人重新发现项目。 2.管理员：检查目录内容、启用状态、共享和学习者组成员资格。 3.作者：确认出版物/生命周期和预期实例。 |
| 包含名称错误或深度过多 | 400； MODEL_PATH_DOESNT_EXIST或TOO_LONG_MODEL_PATH | &#x200B;1. 开发人员：以include=instances开始，然后一次扩展一个关系。 2.开发人员：删除属性/容器名称，并将每个点线路径保留在七个段内。 3.管理员/作者：仅在有效关系没有关联数据时检查内容配置。 |

请勿添加`userId`以将此请求转换为其他学习者的视图。 将任何返回的启动/下载URL视为敏感链接，并仅在其授权上下文中使用它。

### 分页排序和包含

- **分页：**&#x200B;无；这是单个资源读取。
- **排序：**&#x200B;未发布任何排序参数；请勿添加。
- **包括：**&#x200B;两个角色都支持发布的学习对象图形；学习者注册和其他角色受限的字段仍然特定于角色。 如上所示，依次为Clean call、instances和instances.loResources.resources。

### 常见请求检查

对于身份验证或权限错误，请使用[访问和令牌](#error-access)。 对于格式错误的ID、参数或JSON，请使用[请求格式](#error-format)。 对于包含或分页错误，请使用[包含和分页](#error-include)。 这些故障排除部分确定了开发人员以及适用的集成管理员、管理员或作者检查。 不要重试未更改的错误请求。

## 端点3

**POST/learningObjects/query**

**目的：**&#x200B;查询学习对象。

### 可用性和比率

| 上下文 | 可用性和OAuth授权 | 发布率 |
| --- | --- | --- |
| Prime 中的讲师 | `learner:read` | 70转/分钟 |
| 管理员 | 不支持此操作 | 不适用 |

**请求正文：**&#x200B;可选的平面筛选器JSON。 上面的单独示例显示了支持的形状；正文不是注册或学习对象资源。

### 参数

| 参数 | 位置 | 类型 | Prime 中的讲师 | 管理员 | 含义 |
| --- | --- | --- | --- | --- | --- |
| `include` | 查询 | 字符串 | 可选 | 未发布 | 相关资源路径。 在此终结点和第5节中使用特定于角色的路径。 |
| `page[cursor]` | 查询 | 字符串 | 可选 | 未发布 | 前一个请求返回的继续。 忽略第一个请求；保留角色、筛选、排序并包括未更改的内容。 |
| `page[limit]` | 查询 | 整数 | 可选；默认`10` | 未发布 | 页面大小：默认值10；包含非空的最大值为10，不包含非空的最大值为100。 示例中使用10。 |
| `sort` | 查询 | 字符串 | 可选；默认`"name"`；允许： `name`、`date`、`dateCreated`、`dateEnrolled`、`-name`、`-date`、`dueDate`、`-dateCreated`、`-dateEnrolled`、`effectiveness`、`rating`、`-rating`、`-recommendationScore` | 未发布 | 选择要应用于结果的排序类型。 根据推荐分数排序仅适用于已启用PRL的学习对象 |
| `body` | 主体 | JSON对象 | 可选 | 未发布 | JSON正文如下所述。 响应字段列表不是写允许列表。 |

### 正文字段

此POST读取数据；它不创建学习对象。 正文是带有文字虚线键的&#x200B;**平面JSON对象**。 将`include`、`page[cursor]`、`page[limit]`和`sort`放入URL中。 不要使用JSON:API包装器或`pageLimit`正文字段来控制请求。

| 正文键 | JSON类型 | 含义和输入源 |
| --- | --- | --- |
| `filter.loTypes` | 字符串数组 | 课程，学习计划，认证，工作辅助；默认课程。 |
| `filter.catalogIds` | 字符串数组 | 学习者上下文中GET/目录中的目录ID。 |
| `filter.learnerState` | 字符串数组 | 已注册、已开始、已完成、未注册。 |
| `filter.bookmarks` | 布尔值 | true可选择个人书签；请勿与其他过滤器组合使用。 |
| `filter.cityName` | 字符串数组 | 学习者GET/data中的确切城市值。 |
| `filter.lo.locationId` | 字符串数组 | /data/filters？type=structuredLocations中的层次结构值。 |
| `filter.announcedGroups` | 字符串数组 | 可用的学习者公告组ID。 |
| `filter.skillName` | 字符串数组 | 已配置的技能名称，而非技能ID。 |
| `filter.skill.level` | 字符串数组 | 已配置的级别值（例如2），而不是复合技能级别ID。 |
| `filter.tagName` | 字符串数组 | 配置准确的标记名称。 |
| `language` | 字符串数组 | 搜索en和fr等语言；不平移内容。 |
| `ids` | 字符串数组 | 最多10个公共学习对象ID；直接查找而不是搜索交叉点。 |
| `filter.duration.range` | 字符串数组 | 数值范围，如0-200和300-1200。 |
| `filter.priceRange` | 字符串数组 | 数字价格范围。 保留此确切的键拼写。 |
| `filter.price` | 字符串 | 免费或付费。 |
| `filter.loFormat` | 字符串数组 | 活动、混合、教室、自学、虚拟教室。 |
| `filter.jobAidType` | 字符串 | AI_COACH，用于工作辅助查询。 |
| `filter.ignoreHigherOrderLOEnrollment` | 布尔值 | 控制学习者搜索中包含的组成课程，而不是访问授权。 |
| `filter.ignoreEnhancedLP` | 布尔值 | 默认值true；false表示包含增强型学习计划。 |
| `filter.excludeAdaptiveLps` | 布尔值 | 从学习者搜索中排除自适应学习计划。 |
| `filter.excludeIgnoredRecommendations` | 布尔值 | 排除学习者忽略的推荐学习对象。 |
| `filter.creationDate.range` | 两个时间戳字符串的数组 | 创建时间的一个ISO-8601起始/结束范围。 |
| `sortLanguage` | 字符串数组 | 最多四个语言顺序值。 |
| `filter.alternateCompleteLo.mode` | 字符串 | 并集或交集。 |
| `filter.alternateCompleteLo.exclude` | 字符串 | 已完成；需要模式。 |
| `filter.authors` | 对象数组 | authorId和authorType；内部或外部，不能混合在一个请求中。 |
| `filter.recommendationProducts` | 对象数组 | 已配置的产品名称和级别。 |
| `filter.recommendationRoles` | 对象数组 | 已配置的角色名称和级别。 |
| `filter.advanced.catalogLabel` | 阵列阵列 | 标签值标识符；OR位于每一行中，AND跨行。 |
| `filter.advanced.tagName` | 阵列阵列 | 确切的标签字符串；或位于每一行内，AND位于各行之间。 |
| `filter.availability` | 字符串数组 | seatAvailable和/或waitlistAvailable；最多两个值。 |
| `filter.session.range` | 字符串数组 | startTime_endTime表单中的时间戳范围；在开始后结束，不在过去开始，最大范围为365天。 |

此时会应用学习者GET列表排序/筛选限制。 高级标记/标签表达式最多允许每行10个外部AND行和20个OR替代行。 例如，两行表示两个条件必须匹配；一行内的值是替代值。 使用目标帐户中的实际标记字符串或目录标签值ID。

### 准备只读查询

**权限：** `learner:read`。 **先决条件：**&#x200B;已注册的学习者、相应的目录访问权限和已发布的内容。 以下第一正文不需要示例帐户ID，任何返回的数据仍取决于学习者的访问权限。

```http
POST https://learningmanager.adobe.com/primeapi/v2/learningObjects/query?page[limit]=10&sort=name
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**请求正文示例(JSON)**

```json
{
  "filter.loTypes": [
    "course"
  ]
}
```

**说明性响应**

```json
{
  "data": [
    {
      "id": "course:77341",
      "type": "learningObject",
      "attributes": {
        "loType": "course",
        "localizedMetadata": [
          {
            "locale": "en-US",
            "name": "Cloud Security Fundamentals"
          }
        ]
      }
    }
  ]
}
```

**确认：**&#x200B;读取返回的学习对象类型和ID，检查连续性，并使用`GET /learningObjects/{id}`打开所选记录。 对于无匹配的可访问内容，空结果是一个有效结果。

### 添加目录筛选器并包括

将`123`替换为学习者`GET /catalogs`返回的目录ID。 保持相同的学习者上下文。

```http
POST https://learningmanager.adobe.com/primeapi/v2/learningObjects/query?page[limit]=10&sort=name&include=instances,skills.skillLevel.skill
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**请求正文示例(JSON)**

```json
{
  "filter.loTypes": [
    "course",
    "learningProgram"
  ],
  "filter.catalogIds": [
    "123"
  ],
  "filter.ignoreEnhancedLP": false
}
```

使用第5部分解析`data[].relationships.instances`和`skills`。 不要将`ids`添加到用于演示组合搜索过滤器的示例，因为ID选择其他查找路径。 有关模块/内容详细信息，请遵循返回的学习对象ID和`GET /learningObjects/{id}`。

### 输入注释

- URL控件优先于正文控件；即使继续进行POST查询，也始终如一地使用该URL。
- 作者筛选器接受对象，而不接受字符串列表。 从学习者学习对象作者元数据中获取作者ID/类型。 不要在一个过滤器中混合使用内部和外部作者类型。
- 城市/地点/标签值是第6节中配置的值。 `filter.cityName=["true"]`不是有意义的城市示例。
- 可用性描述了可用的结果；它不保留席位。 会话筛选器不会覆盖可见性或注册策略。
- 这不是自由文本搜索终结点。 不发明`q`或嵌套查询对象。

### 错误和注意事项

| 条件 | HTTP和诊断 | 有序故障排除 |
| --- | --- | --- |
| 正文包装或字段类型不正确 | 400或未应用的滤镜；不依靠拒绝 | &#x200B;1. 开发人员：使用文字虚线键和真正的JSON数组/布尔值发送平面对象。 2.开发人员：在URL中添加寻呼/包含/排序控件，并确认返回的学习对象类型和目录上下文。 3.管理员/作者：无UI更改会修复形状不正确的身体。 |
| 混合作者类型 | 400； INCORRECT_FILTER | &#x200B;1. 开发人员：在一个查询中仅发送内部或外部作者对象。 2.开发人员：使用为学习对象作者标识符返回元数据和类型。 3.作者/管理员：如果有效的作者过滤器没有匹配项，则确认预期的创作内容。 |
| 高级标签/标记表达式无效 | 400；输入/过滤器诊断 | &#x200B;1. 开发人员：每行最多保留10行AND和20个OR值，并使用有效的字符串/ID。 2.管理员：检查配置的目录标签及其用途。 3.作者：确认应用于已发布内容的标记/标签。 |
| 城市、可用性或范围无效 | 400； BAD_REQUEST或INCORRECT_FIELD_VALUE | &#x200B;1. 开发人员：获取已配置的城市/地点值；仅使用允许的可用性值和有效的范围边界。 2.管理员/作者：确认相关实例/会话和位置配置。 3.开发人员：更正筛选器后开始新的查询。 |

### 分页排序和包含

- **分页：**&#x200B;光标。 先省略它；继续时对相同的身体和其他控件重复POST。 下一个URL不能替换POST正文。
- **排序：**&#x200B;学习者学习对象对来自端点1的值进行排序；在URL中传递排序。 对于到期/注册日期排序，请在正文中设置所需的学习者状态子集。
- **包含：仅限**&#x200B;个学习者。 开始而不包含，添加实例，然后添加skills.skillLevel.skill。 不要在此查询上使用loResources路径。

### 常见请求检查

对于身份验证或权限错误，请使用[访问和令牌](#error-access)。 对于格式错误的ID、参数或JSON，请使用[请求格式](#error-format)。 对于包含或分页错误，请使用[包含和分页](#error-include)。 这些故障排除部分确定了开发人员以及适用的集成管理员、管理员或作者检查。 不要重试未更改的错误请求。

## 端点4

**GET/learningObjects/isMemberOfVisibleCatalogs**

**目的：**&#x200B;检查可见目录成员资格。

### 可用性和比率

| 上下文 | 可用性和OAuth授权 | 发布率 |
| --- | --- | --- |
| Prime 中的讲师 | `learner:read` | 15转/分钟 |
| 管理员 | 不支持此操作 | 不适用 |

**请求正文：**&#x200B;无。 此操作没有JSON请求正文。

### 参数

| 参数 | 位置 | 类型 | Prime 中的讲师 | 管理员 | 含义 |
| --- | --- | --- | --- | --- | --- |
| `ids` | 查询 | 逗号分隔的字符串 | 必填项 | 未发布 | 需要非空的逗号分隔课程ID；提交的最大值为10个，包括重复项。 |

### 请求

从`GET /learningObjects?filter.loTypes=course`获取课程ID。 发送以逗号分隔的列表，而不是在URL中发送JSON数组。

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/isMemberOfVisibleCatalogs?ids=course:77341,course:77342
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### 响应

```json
{
  "course:77341": true,
  "course:77342": false
}
```

每个唯一请求的格式良好的课程ID都是一个键。 `true`表示学习者可见的目录中的成员资格，包括帐户默认目录路由。 `false`涵盖非会员资格、缺失课程或帐户之外的课程；它不能证明课程在全球范围内不存在。 重复项在输出中折叠，但submitted-ID上限仍对提交的值计数。

这不是完整的学习对象权限或注册资格检查。 积极结果不建立发布、可用名额、开放截止日期、先决条件、自助注册或付费权利。

### 错误和检查

| 条件 | HTTP和诊断 | 有序故障排除 |
| --- | --- | --- |
| 缺少ID/ID为空，或查询语法错误 | 400；缺少参数或BAD_REQUEST | &#x200B;1. 开发人员：提供非空ID作为逗号分隔的公共ID，不带括号、引号或双逗号。 2.开发人员：使用学习者课程列表返回的ID。 3.管理员/作者：无UI更改可修复缺失或格式错误的输入。 |
| 非课程学习对象类型 | 400； BAD_REQUEST | &#x200B;1. 开发人员：从此纯课程呼叫中删除学习计划、认证和工作辅助ID。 2.开发人员：请改用其支持的学习对象详细信息工作流。 3.管理员：检查目录共享是否仅提供有效的课程标识。 |
| 提交的ID超过10个 | 400； BAD_REQUEST | &#x200B;1. 开发人员：将请求拆分为多至10个已提交值的批，包括重复项。 2.开发人员：将每个失败的请求保留为错误；不要构建成功的伪映射。 3.集成管理员：无其他授权会增加此批处理上限。 |

对于需要调查的false有效结果，**管理员**&#x200B;会检查“目录”>“内容”、“已启用状态”、“共享”和测试学习者组。 **作者**&#x200B;单独检查发布和实例；仅成员身份无法回答这些问题。

### 分页排序和包含

- **分页：**&#x200B;无；批处理上限10。
- **排序：**&#x200B;未发布任何排序参数；请勿添加。
- **包括：**&#x200B;未为任一角色发布；响应是直接布尔映射。 管理员角色不受支持。

### 常见请求检查

对于身份验证或权限错误，请使用[访问和令牌](#error-access)。 对于格式错误的ID、参数或JSON，请使用[请求格式](#error-format)。 对于包含或分页错误，请使用[包含和分页](#error-include)。 这些故障排除部分确定了开发人员以及适用的集成管理员、管理员或作者检查。 不要重试未更改的错误请求。

## 端点5

**GET/learningObjects/{id}/relatedLOs**

**目的：**&#x200B;检索相关学习。

### 可用性和比率

| 上下文 | 可用性和OAuth授权 | 发布率 |
| --- | --- | --- |
| Prime 中的讲师 | `learner:read` | 15转/分钟 |
| 管理员 | 不支持此操作 | 不适用 |

**请求正文：**&#x200B;无。 此操作没有JSON请求正文。

### 参数

| 参数 | 位置 | 类型 | Prime 中的讲师 | 管理员 | 含义 |
| --- | --- | --- | --- | --- | --- |
| `include` | 查询 | 字符串 | 可选 | 未发布 | 相关资源路径。 在此终结点和第5节中使用特定于角色的路径。 |
| `limit` | 查询 | 整数 | 可选；默认`5` | 未发布 | 这是将返回的RelatedLO的数量上限 |
| `id` | 路径 | 字符串 | 必填项 | 未发布 | 提及为其请求数据的学习对象的ID，该ID受制于必要权限 |
| `type` | 查询 | 字符串 | 可选；默认`"recommendations"`；允许： `recommendations`、`learningPrograms`、`sourceAlternateLOs` | 未发布 | 要获取的相关学习对象的类型。 推荐将返回推荐的学习对象，而学习计划将返回相关的学习计划 |

### 检索相关学习

使用学习者学习对象列表/详细信息中的学习对象ID。 对于`sourceAlternateLOs`，目标必须是课程或学习计划。

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/relatedLOs?type=recommendations&limit=5
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": [
    {
      "id": "course:77342",
      "type": "learningObject",
      "attributes": {
        "loType": "course",
        "localizedMetadata": [
          {
            "locale": "en-US",
            "name": "Secure Cloud Operations"
          }
        ]
      }
    }
  ],
  "meta": {
    "count": 1
  }
}
```

### 关系模式

| 类型 | 含义 | 重要区别 |
| --- | --- | --- |
| recommendations | 建议的相关学习；默认 | 推荐数据和学习者可见性决定候选者 |
| 学习计划 | 相关学习计划 | 不是推荐排名的同义词 |
| sourceAlternateLOs | 可以完成目标学习对象的可见替代字 | 课程/学习计划仅限目标；配置，而非学习者的已完成历史记录 |

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/relatedLOs?type=learningPrograms&limit=5
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/relatedLOs?type=sourceAlternateLOs&limit=5
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/relatedLOs?type=recommendations&limit=5&include=instances
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

根据需要为已配置的徽章定义添加`instances.badge`。 遵循返回的学习对象和实例ID；相关项目不会成为注册内容。 `meta.count`可超过应用限制后返回的数量，并且零个可见的候选者可以返回一个空的成功列表。

### 错误和检查

| 条件 | HTTP和诊断 | 有序故障排除 |
| --- | --- | --- |
| 源ID无效或类型值不受支持 | 400； BAD_REQUEST或FIELD_TYPE_INCORRECT | &#x200B;1. 开发人员：重新发现源学习对象并选择其中一个已发布的类型值。 2.管理员：确认学习者目录/受众访问权限。 3.作者：确认发布和预期的父/子或替代学习配置。 |
| 源替代的认证或工作辅助目标 | 400； BAD_REQUEST | &#x200B;1. 开发人员：对sourceAlternateLO使用课程或学习计划目标。 2.作者/管理员：确认为该目标配置了替代完成关系。 3.开发人员：请勿从空或不相关的建议列表中推断替代完成。 |
| 无结果 | 200；空数据列表 | &#x200B;1. 开发人员：确认学习者和请求的模式，并区分空白列表和错误。 2.管理员：确认相关建议和目录共享。 3.作者：确认已发布的相关内容或替代内容；不要扩大访问范围，以填写可选列表。 |

使用正数`limit`。 Recommendations和相关程序模式的上限值为10。 源替代最多考虑50个可见的候选项；这两种模式都不提供游标导出。

### 分页排序和包含

- **分页：**&#x200B;前N个限制，默认值5。 没有发布游标/偏移延续；meta.count不是页面序列的证明。
- **排序：**&#x200B;无排序参数；使用特定于模式的返回顺序。
- **包含：仅限**&#x200B;个学习者。 首先从实例开始，然后是instances.badge；使用学习对象详细信息满足更深入的内容需求。

### 常见请求检查

对于身份验证或权限错误，请使用[访问和令牌](#error-access)。 对于格式错误的ID、参数或JSON，请使用[请求格式](#error-format)。 对于包含或分页错误，请使用[包含和分页](#error-include)。 这些故障排除部分确定了开发人员以及适用的集成管理员、管理员或作者检查。 不要重试未更改的错误请求。

## 端点6

**GET/learningObjects/{loId}/applicableCertification**

**目的：**&#x200B;解决适用的认证。

### 可用性和比率

| 上下文 | 可用性和OAuth授权 | 发布率 |
| --- | --- | --- |
| Prime 中的讲师 | `learner:read` | 70转/分钟 |
| 管理员 | 不支持此操作 | 不适用 |

**请求正文：**&#x200B;无。 此操作没有JSON请求正文。

### 参数

| 参数 | 位置 | 类型 | Prime 中的讲师 | 管理员 | 含义 |
| --- | --- | --- | --- | --- | --- |
| `include` | 查询 | 字符串 | 可选 | 未发布 | 相关资源路径。 在此终结点和第5节中使用特定于角色的路径。 |
| `loId` | 路径 | 字符串 | 必填项 | 未发布 | GET/learningObjects中的公共学习对象ID。 请参阅以下支持的学习对象类型和先决条件。 |

### 选择根ID

1. 使用学习者学习对象详细信息端点检索认证。
2. 读取`data.attributes.rootCertificationId`。 使用该返回的公共认证ID保持不变。
3. 使用相同的学习者上下文调用解决方案端点。 请勿替换实例/注册ID或假定最新版本为根。

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/certification:2201/applicableCertification
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "certification:2202",
    "type": "learningObject",
    "attributes": {
      "loType": "certification",
      "rootCertificationId": "certification:2201",
      "recurVersion": 2,
      "localizedMetadata": [
        {
          "locale": "en-US",
          "name": "Cloud Security Certification"
        }
      ]
    }
  }
}
```

该示例显示了输入根目录和不同的解析版本。 系统会首先考虑学习者在循环版本顺序中的非循环注册。 否则，将选择最新的非递归非删除认证版本。 选定的学习对象仍必须传递学习者可见性；这不是无条件承诺返回最新发布或较旧可见版本。

### 展开已解决的认证

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/certification:2201/applicableCertification?include=instances
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/certification:2201/applicableCertification?include=subLOs.instances
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

响应的主要`data.id`是解析的认证ID。 使用其`instances`链接进行后续实例操作，并使用`subLOs`标识组成课程。 不要继续使用根ID，就好像它标识了返回版本的实例一样。

### 错误和检查

| 条件 | HTTP和诊断 | 有序故障排除 |
| --- | --- | --- |
| ID格式错误、种类错误或非根认证 | 400； BAD_REQUEST或输入诊断 | &#x200B;1. 开发人员：从学习者认证详细信息中获取rootCertificationId并保留认证前缀。 2.开发人员：请勿通过课程、实例或注册ID。 3.管理员：如果返回的根/版本不是预期的根/版本，请确认预期的认证链。 |
| 没有适用或可见的认证 | 400； OBJECT_DOESNT_EXIST | &#x200B;1. 开发人员：检查已登录的学习者和帐户，然后使用该学习者重新发现认证。 2.管理员：确认目录共享和认证/版本配置。 3.作者/管理员：确认生命周期和可用内容；请勿使用管理员身份作为学习者覆盖。 |

### 分页排序和包含

- **分页：**&#x200B;无；已解析一个适用的学习对象。
- **排序：**&#x200B;未发布任何排序参数；请勿添加。
- **包含：仅限**&#x200B;个学习者。 从实例开始；subLOs.instances可以识别组成部分的学习。 将data.id读取为解析版本，而不是输入根。

### 常见请求检查

对于身份验证或权限错误，请使用[访问和令牌](#error-access)。 对于格式错误的ID、参数或JSON，请使用[请求格式](#error-format)。 对于包含或分页错误，请使用[包含和分页](#error-include)。 这些故障排除部分确定了开发人员以及适用的集成管理员、管理员或作者检查。 不要重试未更改的错误请求。

## 端点7

**GET/learningObjects/{loId}/instances/{loInstanceId}**

**目的：**&#x200B;检索实例。

### 可用性和比率

| 上下文 | 可用性和OAuth授权 | 发布率 |
| --- | --- | --- |
| Prime 中的讲师 | `learner:read` | 15转/分钟 |
| 管理员 | `admin:read` | 未发布每个操作的速率 |

**请求正文：**&#x200B;无。 此操作没有JSON请求正文。

### 参数

| 参数 | 位置 | 类型 | Prime 中的讲师 | 管理员 | 含义 |
| --- | --- | --- | --- | --- | --- |
| `include` | 查询 | 字符串 | 可选 | 可选 | 相关资源路径。 在此终结点和第5节中使用特定于角色的路径。 |
| `loId` | 路径 | 字符串 | 必填项 | 必填项 | GET/learningObjects中的公共学习对象ID。 请参阅以下支持的学习对象类型和先决条件。 |
| `loInstanceId` | 路径 | 字符串 | 必填项 | 必填项 | 包含=instances的学习对象详细信息中的实例ID。 选择同一学习对象的实例。 |

### 选择学习对象的实例

通过`GET /learningObjects/{id}?include=instances`获取`loId`和`loInstanceId`。 使用完整的返回实例ID，而不是注册ID或猜测的日程安排编号。

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/instances/course:77341_88001
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/instances/course:77341_88001
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "course:77341_88001",
    "type": "learningObjectInstance",
    "attributes": {
      "isDefault": true,
      "localizedMetadata": [
        {
          "locale": "en-US",
          "name": "Default Instance"
        }
      ]
    },
    "relationships": {
      "loResources": {
        "data": [
          {
            "id": "course:77341_88001_99001_0",
            "type": "learningObjectResource"
          }
        ]
      }
    }
  }
}
```

这种缩短的实例响应会链接到其模块，但不会扩展它们。 Inspect在提供注册选择之前编写了日期/截止日期、名额配置和可用关系。 实例定义不是学习者注册或实时席位预留。

### 展开模块

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/instances/course:77341_88001?include=loResources
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/instances/course:77341_88001?include=loResources.resources
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

将`data.relationships.loResources.data[]`解析为`learningObjectResource`，然后解析每个模块与`resource`的`resources`关系。 要获取已配置的徽章，请使用`include=badge`。 对于可用的学习者注册，请使用学习者模型的`enrollment`关系；它不是管理员关系。 实例模型描述了课程的注册链接，并不是假设每种学习对象都有相同的链接。

### 错误和检查

| 条件 | HTTP和诊断 | 有序故障排除 |
| --- | --- | --- |
| 学习对象/实例对格式错误或不匹配 | 400； BAD_REQUEST | &#x200B;1. 开发人员：从同一学习对象详细信息响应中获取两个ID，并对其执行未更改的编码。 2.开发人员：请勿将用户注册ID替换为loInstanceId。 3.管理员/作者：在保留旧ID时，确认目标学习对象下选定的实例。 |
| 学习者看不到该学习对象 | 400； OBJECT_DOESNT_EXIST | &#x200B;1. 开发人员：使用目标学习者和帐户测试发现。 2.管理员：确认目录内容/共享和组成员资格。 3.作者：确认已发布/生命周期状态和预期实例。 |
| 空的或部分详细信息数据 | 成功的响应可能缺少可用的实例资源 | &#x200B;1. 开发人员：检查数据和诊断，并重新发现当前实例。 2.管理员/作者：检查实例是否已停用、替换或删除，然后选择所需的可用实例。 3.开发人员：不要仅将HTTP 200视为实例可以注册或启动的证据。 |

### 分页排序和包含

- **分页：**&#x200B;无；单个实例。
- **排序：**&#x200B;未发布任何排序参数；请勿添加。
- **包含：**&#x200B;这两个角色都支持适用的实例关系。 显示Clean call、loResources和loResources.resources。 学习者注册仍为仅学习者注册。

### 常见请求检查

对于身份验证或权限错误，请使用[访问和令牌](#error-access)。 对于格式错误的ID、参数或JSON，请使用[请求格式](#error-format)。 对于包含或分页错误，请使用[包含和分页](#error-include)。 这些故障排除部分确定了开发人员以及适用的集成管理员、管理员或作者检查。 不要重试未更改的错误请求。

## 端点8

**GET/learningObjects/{loId}/instances/{loInstanceId}/conflictingSessions**

**目的：**&#x200B;检索冲突的会话。

### 可用性和比率

| 上下文 | 可用性和OAuth授权 | 发布率 |
| --- | --- | --- |
| Prime 中的讲师 | `learner:read` | 15转/分钟 |
| 管理员 | 不支持此操作 | 不适用 |

**请求正文：**&#x200B;无。 此操作没有JSON请求正文。

### 参数

| 参数 | 位置 | 类型 | Prime 中的讲师 | 管理员 | 含义 |
| --- | --- | --- | --- | --- | --- |
| `include` | 查询 | 字符串 | 可选 | 未发布 | 相关资源路径。 在此终结点和第5节中使用特定于角色的路径。 |
| `page[offset]` | 查询 | 整数 | 可选；默认`0` | 未发布 | 非负值的起始位置；默认值为0。 此操作使用偏移分页，而不是游标。 |
| `page[limit]` | 查询 | 整数 | 可选；默认`10` | 未发布 | 页面大小：使用1到10，包括不存在include时的值。 |
| `loId` | 路径 | 字符串 | 必填项 | 未发布 | GET/learningObjects中的公共学习对象ID。 请参阅以下支持的学习对象类型和先决条件。 |
| `loInstanceId` | 路径 | 字符串 | 必填项 | 未发布 | 包含=instances的学习对象详细信息中的实例ID。 选择同一学习对象的实例。 |

### 查找重叠的会话

使用学习对象和从学习对象详细信息中选择的实例ID。 这是对学习者上下文的检查，不会为学习者保留位置或注册。

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/instances/course:77341_88001/conflictingSessions?page[offset]=0&page[limit]=10
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": [
    {
      "id": "example-conflict-id",
      "type": "sessionConflict",
      "relationships": {
        "course": {
          "data": {
            "id": "course:77342",
            "type": "learningObject"
          }
        },
        "courseInstance": {
          "data": {
            "id": "course:77342_88003",
            "type": "learningObjectInstance"
          }
        },
        "learningObjectResource": {
          "data": {
            "id": "course:77342_88003_99002_0",
            "type": "learningObjectResource"
          }
        },
        "rootLearningObject": {
          "data": {
            "id": "learningProgram:9102",
            "type": "learningObject"
          }
        },
        "rootLearningObjectInstance": {
          "data": {
            "id": "learningProgram:9102_91021",
            "type": "learningObjectInstance"
          }
        }
      }
    }
  ]
}
```

阅读冲突的关系，而不是期望将课程标题或会话时间作为根属性。 `course`标识了冲突的课程；`rootLearningObject`可以标识其包含的学习计划或其他根学习对象。 在显示冲突时保留特定的实例和模块链接。

### 展开冲突详细信息

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/instances/course:77341_88001/conflictingSessions?page[offset]=0&page[limit]=10&include=learningObjectResource
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/instances/course:77341_88001/conflictingSessions?page[offset]=0&page[limit]=10&include=learningObjectResource.resources,course,courseInstance
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

解析模块的内容/交付资源以获取适用的会话信息。 成功的空列表表示该请求上下文没有返回的冲突；它不是可用名额、付费权利或注册资格的证明。 随着计划和注册情况的变化，冲突数据也会发生变化。

### 错误和检查

| 条件 | HTTP和诊断 | 有序故障排除 |
| --- | --- | --- |
| 错误的学习对象/实例对或工作辅助目标 | 400； BAD_REQUEST | &#x200B;1. 开发人员：使用同一学习对象的实例，并且不发送工作辅助目标。 2.管理员/作者：检查预期的课程/计划实例及其会话映射。 3.开发人员：对更正后的返回ID重复读取。 |
| 负偏移量、无效限制或包含 | 400； BAD_REQUEST、PAGE_LIMIT_OVER_MAX或模型路径诊断 | &#x200B;1. 开发人员：起始偏移量为0，保持页面限制为1至10，并使用已发布的关系。 2.开发人员：对后续请求使用相同的角色/实例和正常分页控件。 3.管理员/作者：无UI更改会修复负分页或关系名称无效。 |
| 冲突检索失败 | 输入/服务诊断；不是空的冲突列表 | &#x200B;1. 开发人员：保留状态和经过整理的响应详细信息；请勿在没有冲突的情况下替换错误。 2.管理员/作者：如果故障特定于一个配置的实例，请检查相关的实例会话。 3.开发人员：提供经过清理的ID，并在有效读取继续失败时响应支持。 |

### 分页排序和包含

- **分页：**&#x200B;偏移，默认值0；页面大小默认值/最大值为10。 在提供时按照下一步进行，否则按请求的页面大小前进并在空的终端页面处停止。
- **排序：**&#x200B;未发布可配置的排序；不依赖于自定义排序。
- **包含：仅限**&#x200B;个学习者。 首先使用learningObjectResource，然后使用learningObjectResource.resources。 课程和courseInstance可提供相应的上下文。

### 常见请求检查

对于身份验证或权限错误，请使用[访问和令牌](#error-access)。 对于格式错误的ID、参数或JSON，请使用[请求格式](#error-format)。 对于包含或分页错误，请使用[包含和分页](#error-include)。 这些故障排除部分确定了开发人员以及适用的集成管理员、管理员或作者检查。 不要重试未更改的错误请求。

## 端点9

**GET/learningObjects/{loId}/instances/{loInstanceId}/l1Feedback**

**目的：**&#x200B;检索L1反馈表单。

### 可用性和比率

| 上下文 | 可用性和OAuth授权 | 发布率 |
| --- | --- | --- |
| Prime 中的讲师 | `learner:read` | 15转/分钟 |
| 管理员 | 不支持此操作 | 不适用 |

**请求正文：**&#x200B;无。 此操作没有JSON请求正文。

### 参数

| 参数 | 位置 | 类型 | Prime 中的讲师 | 管理员 | 含义 |
| --- | --- | --- | --- | --- | --- |
| `loId` | 路径 | 字符串 | 必填项 | 未发布 | GET/learningObjects中的公共学习对象ID。 请参阅以下支持的学习对象类型和先决条件。 |
| `loInstanceId` | 路径 | 字符串 | 必填项 | 未发布 | 包含=instances的学习对象详细信息中的实例ID。 选择同一学习对象的实例。 |

### 在提交答案之前检索表单

使用课程或学习计划及其从学习对象详细信息中选择的实例ID。 实例必须启用反馈。 在完成所需学习之前，无法提交可用的表单。

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/instances/course:77341_88001/l1Feedback
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "example-feedback-form-id",
    "type": "feedbackInfo",
    "attributes": {
      "score": 0,
      "showAutomatically": true,
      "questions": [
        {
          "questionId": "1",
          "questionType": "scaleTen",
          "mandatory": true,
          "order": 1,
          "rangeStart": 1,
          "rangeEnd": 10
        }
      ]
    }
  }
}
```

直接读取`data.attributes.questions[]`。 这些是嵌入的问题对象，而不是名为`questions`的关系。 保留每个已返回的`questionId`和`questionType`。 返回这些字段时，尊重`mandatory`、`rangeStart`、`rangeEnd`和`textMaxLength`。 该示例是一个包含一个比例问题的表单；不要将该问题重复用于具有不同表单的实例。

`showAutomatically`描述反馈演示文稿设置。 表单ID无法替代`POST /enrollments/{id}/l1Feedback`使用的学习者注册ID。 从学习者注册列表/详细信息中获取该注册ID。

### 在用户界面中配置反馈

1. **管理员：**&#x200B;检查分配给特定课程/学习计划实例的表单。
2. 在使用可重复使用表单的帐户中，查看&#x200B;**反馈表单**&#x200B;和课程的&#x200B;**学习者反馈**&#x200B;设置。 现有实例可以保留其分配的表单。
3. 在现有反馈UI中，检查&#x200B;**设置>反馈**&#x200B;和实例的L1反馈设置。
4. 对于学习计划中的课程，请检查计划的每门课程反馈配置和课程实例反馈设置；一个切换开关不会替换另一个。
5. **开发人员：**&#x200B;在配置更改后重新检索表单，然后构建答案。

### 错误和检查

| 条件 | HTTP和诊断 | 有序故障排除 |
| --- | --- | --- |
| 反馈已禁用或没有可用的表单 | 400； OBJECT_DOESNT_EXIST；没有为请求的learningObject启用反馈 | &#x200B;1. 开发人员：确认确切的课程/计划和实例ID。 2.管理员：启用/检查针对该实例的反馈，并在适用的反馈UI中验证分配的表单。 3.开发人员：在提交之前重复此GET；请勿发明缺失的问题。 |
| 不支持的学习对象类型或无效对 | 400； INCORRECT_FIELD_VALUE或BAD_REQUEST | &#x200B;1. 开发人员：使用课程或学习计划以及属于该课程的实例。 2.管理员：检查预期的培训和实例选择。 3.开发人员：不要从UI其他位置提供的反馈功能推断认证API支持。 |
| 学习者无法检索学习对象 | 400； OBJECT_DOESNT_EXIST | &#x200B;1. 开发人员：使用预期的学习者和正确的区域/帐户。 2.管理员：检查目录共享/受众。 3.作者：确认出版物和预期实例。 |

### 分页排序和包含

- **分页：**&#x200B;无；一种形式。
- **排序：**&#x200B;未发布任何排序参数；请勿添加。
- 未为任一角色发布&#x200B;**包含：**。 将问题作为属性阅读，并使用单独的反馈提交端点获得答案。

### 常见请求检查

对于身份验证或权限错误，请使用[访问和令牌](#error-access)。 对于格式错误的ID、参数或JSON，请使用[请求格式](#error-format)。 对于包含或分页错误，请使用[包含和分页](#error-include)。 这些故障排除部分确定了开发人员以及适用的集成管理员、管理员或作者检查。 不要重试未更改的错误请求。

## 终结点10

**POST/learningObjects/{loId}/instances/{loInstanceId}/refreshCompletion**

**目的：**&#x200B;刷新自适应完成。

### 可用性和比率

| 上下文 | 可用性和OAuth授权 | 发布率 |
| --- | --- | --- |
| Prime 中的讲师 | `learner:write` | 10转/分钟 |
| 管理员 | 不支持此操作 | 不适用 |

**请求正文：**&#x200B;无。 此操作没有JSON请求正文。

### 参数

| 参数 | 位置 | 类型 | Prime 中的讲师 | 管理员 | 含义 |
| --- | --- | --- | --- | --- | --- |
| `loId` | 路径 | 字符串 | 必填项 | 未发布 | GET/learningObjects中的公共学习对象ID。 请参阅以下支持的学习对象类型和先决条件。 |
| `loInstanceId` | 路径 | 字符串 | 必填项 | 未发布 | 包含=instances的学习对象详细信息中的实例ID。 选择同一学习对象的实例。 |

### 仅用于符合条件的自适应学习

此操作可回退已登录学习者在&#x200B;**自适应课程或自适应学习计划**&#x200B;上的完成情况。 清除该实例的完成和通过结果。 对于课程，它还会将学习者的非活动模块注册返回到活动或等待状态，发送进度通知，并触发依赖于该模块的任何替代完成操作的回滚。 它不是读取、通用标记 — 完成命令、模块重置或缓存刷新。

**权限：** `learner:write`。 **正文：**&#x200B;无。 **支持的学习对象类型：** `course`和`learningProgram`，具有自适应内容先决条件。

### 先决条件

1. **管理员/作者：**&#x200B;确认目标是为测试学习者配置的自适应学习；请勿仅通过更改不相关的课程配置来启用此调用。
2. **开发人员：**&#x200B;从学习者学习对象详细信息中获取学习对象/实例ID，并通过`GET /enrollments`或其详细信息确认当前学习者注册。
3. 学习者必须在相关实例中注册并完成。 对于课程，该学习者必须存在适用的必修模块。
4. 更改前将检查完成刷新的资格。 已完成的记录不会自动使每个刷新请求都符合条件。
5. 使用测试帐户和有意确认的学习者，因为操作会更改学习进度。

### 请求和响应

将两个ID替换为预期的自适应课程及其实例。 把尸体留空。

```http
POST https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/instances/course:77341_88001/refreshCompletion
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
HTTP/1.1 200 OK
```

对于学习计划，请使用自己的学习对象和实例ID：

```http
POST https://learningmanager.adobe.com/primeapi/v2/learningObjects/learningProgram:9102/instances/learningProgram:9102_91021/refreshCompletion
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### 确认结果

1. 使用更改前获得的注册ID（除非响应/发现标识不同的当前注册）再次阅读同一学习者注册。
2. Inspect `state`、`dateCompleted`、`progressPercent`和适用的模块等级，而不仅仅是HTTP状态。
3. 再次阅读学习对象/实例详细信息，以了解学习者的适用内容。 刷新任何显示已完成学习的应用程序视图。
4. 不要承诺徽章或每份下游报告保持不变。 该操作会发送进度通知，并回退依赖于此完成的任何替代完成。 使用前与管理员一同查看预期学习者工作流程。

### 错误和检查

| 条件 | HTTP和诊断 | 有序故障排除 |
| --- | --- | --- |
| 未注册 | 400；返回时，出现errorId ERROR_NOT_ENROLLED | &#x200B;1. 开发人员：检索当前的学习者注册并验证学习对象和实例ID。 2.管理员：检查目标课程/计划和选定实例下的学习者。 3.开发人员：使用实际注册上下文；请勿将其他用户ID添加到此自定操作。 |
| 未完成 | 400；返回时出现errorId ERROR_NOT_COMPLETED | &#x200B;1. 开发人员：在调用refresh之前读取注册状态/dateCompleted。 2.管理员：检查学习者完成记录和所选实例。 3.开发人员：请勿使用refreshCompletion来标记未完成的学习完成。 |
| 不符合完成刷新条件 | 400；返回错误ID ERROR_NOT_ELIGIBLE_FOR_ROLLBACK | &#x200B;1. 开发人员：停止自动重试并重新阅读学习者注册/内容。 2.管理员/作者：检查自适应配置和适用的完成要求。 3.开发人员：仅通过预期的合格工作流程请求刷新；它不会覆盖学习规则。 |
| 非自适应目标或无效目标 | 400；非自适应课程或学习计划返回标题`An internal error occurred` | &#x200B;1. 开发人员：确认公共ID类型以及实例属于它。 2.管理员/作者：验证目标内容是否为自适应。 3.开发人员：请勿替换普通的课程、认证或工作辅助。 |

这些公共故障类别的状态是400，但上游名称可以出现在`errorId`中而不是`code`中。 被拒绝的请求也可以带有标题`An internal error occurred`，因此匹配HTTP状态`title`和`source.info`，而不是大写名称。 使用完整回复，如第39节所述。

### 分页排序和包含

- **分页：**&#x200B;无。
- **排序：**&#x200B;未发布任何排序参数；请勿添加。
- **包含：**&#x200B;未发布。 成功的响应为空；之后请使用注册/详细信息GET。

### 常见请求检查

对于身份验证或权限错误，请使用[访问和令牌](#error-access)。 对于格式错误的ID、参数或JSON，请使用[请求格式](#error-format)。 对于包含或分页错误，请使用[包含和分页](#error-include)。 这些故障排除部分确定了开发人员以及适用的集成管理员、管理员或作者检查。 不要重试未更改的错误请求。

## 终结点11

**GET/learningObjects/{loId}/instances/{loInstanceId}/summary**

**用途：**&#x200B;检索实例摘要。

### 可用性和比率

| 上下文 | 可用性和OAuth授权 | 发布率 |
| --- | --- | --- |
| Prime 中的讲师 | `learner:read` | 80转/分钟 |
| 管理员 | `admin:read` | 未发布每个操作的速率 |

**请求正文：**&#x200B;无。 此操作没有JSON请求正文。

### 参数

| 参数 | 位置 | 类型 | Prime 中的讲师 | 管理员 | 含义 |
| --- | --- | --- | --- | --- | --- |
| `loId` | 路径 | 字符串 | 必填项 | 必填项 | GET/learningObjects中的公共学习对象ID。 请参阅以下支持的学习对象类型和先决条件。 |
| `loInstanceId` | 路径 | 字符串 | 必填项 | 必填项 | 包含=instances的学习对象详细信息中的实例ID。 选择同一学习对象的实例。 |
| `excludeCompletionCount` | 查询 | 布尔值 | 可选 | 未发布 | 是否将完成计数排除在LOInstance摘要之外（排除该计数可提高性能） |

### 检索实例的计数

使用学习对象详细信息返回的实例ID，而不是注册ID。

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/instances/course:77341_88001/summary
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/instances/course:77341_88001/summary
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "example-summary-id",
    "type": "loInstanceSummary",
    "attributes": {
      "seatLimit": 30,
      "enrollmentCount": 18,
      "waitlistCount": 2,
      "completionCount": 8,
      "waitlistLimit": 10
    }
  }
}
```

摘要报告实例级别信息。 字段适用性因学习对象类型和可用配置而异。 名额限制/名额数不是保留或保证以后注册成功。 对于其他实例操作，请避免将实际实例ID显示在学习对象详细信息中；摘要记录ID不是用于构建您自己的注册或实例标识符。

### 学习者完成数量选项

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/instances/course:77341_88001/summary?excludeCompletionCount=true
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

`excludeCompletionCount`是学习者参数。 省略完成计数与零完成不同。 它未发布为管理员查询控件。

### 错误和检查

| 条件 | HTTP和诊断 | 有序故障排除 |
| --- | --- | --- |
| 错误的学习对象/实例标识符 | 400或不可用的详细信息结果 | &#x200B;1. 开发人员：重新发现目标学习对象下的实例；保留两个完整ID。 2.管理员/作者：如果旧版标识符不再解析，请检查所选实例和生命周期。 3.开发人员：检查数据和诊断，而不是用零计数代替错误。 |
| 学习者访问权限或不可用的内容 | 缺少/访问诊断或没有可用的摘要 | &#x200B;1. 开发人员：验证学习者上下文和区域宿主。 2.管理员：检查目录/受众和所选实例。 3.作者：确认相关的内容生命周期；不要将不可用的摘要视为实时容量。 |

### 分页排序和包含

- **分页：**&#x200B;无；一个摘要。
- **排序：**&#x200B;未发布任何排序参数；请勿添加。
- **包含：**&#x200B;未发布。 计数是属性，而不是要展开的关系。 对链接的资源使用学习对象/实例详细信息。

### 常见请求检查

对于身份验证或权限错误，请使用[访问和令牌](#error-access)。 对于格式错误的ID、参数或JSON，请使用[请求格式](#error-format)。 对于包含或分页错误，请使用[包含和分页](#error-include)。 这些故障排除部分确定了开发人员以及适用的集成管理员、管理员或作者检查。 不要重试未更改的错误请求。

## 端点12

**GET/preview/learningObjects**

**用途：**&#x200B;在批处理中检索预览元数据。

### 可用性和比率

| 上下文 | 可用性和OAuth授权 | 发布率 |
| --- | --- | --- |
| Prime 中的讲师 | `learner:read` | 15转/分钟 |
| 管理员 | 不支持此操作 | 不适用 |

**请求正文：**&#x200B;无。 此操作没有JSON请求正文。

### 参数

| 参数 | 位置 | 类型 | Prime 中的讲师 | 管理员 | 含义 |
| --- | --- | --- | --- | --- | --- |
| `ids` | 查询 | 逗号分隔的字符串 | 必填项 | 未发布 | 需要逗号分隔的公共学习对象ID；提交的最多ID为100个。 不呼叫或包括。 |

### 检索已知学习对象的轻型元数据

通过学习者`GET /learningObjects`获取公共学习对象ID。 此操作不是内容播放器预览、创作预览或不受限制的草稿导出。

```http
GET https://learningmanager.adobe.com/primeapi/v2/preview/learningObjects?ids=course:77341,learningProgram:9102
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": [
    {
      "id": "example-course-preview-id",
      "type": "learningObjectPreview",
      "attributes": {
        "imageUrl": "https://example.com/images/cloud-security.png",
        "localizedMetadata": [
          {
            "locale": "en-US",
            "name": "Cloud Security Fundamentals"
          }
        ]
      }
    },
    {
      "id": "example-program-preview-id",
      "type": "learningObjectPreview",
      "attributes": {
        "localizedMetadata": [
          {
            "locale": "en-US",
            "name": "Cloud Security Learning Path"
          }
        ]
      }
    }
  ]
}
```

预览模型包含轻量级`imageUrl`、`catalogLabels`和`localizedMetadata`属性。 为学习对象详细信息、实例或注册操作保留输入学习对象ID；请勿替换预览资源ID。

该批最多可接受&#x200B;**100个已提交的学习对象ID**。 API引用的通用ID的描述为10；此预览操作具有自己的100-ID限制。 该示例使批保持较小。 批处理结果中可省略不可见或不可用的记录，因此可将返回的记录与请求的集进行比较，而不是使用数组位置。

### 错误和检查

| 条件 | HTTP和诊断 | 有序故障排除 |
| --- | --- | --- |
| 缺少ID、ID格式不正确或批处理过多 | 400；required-parameter或BAD_REQUEST诊断 | &#x200B;1. 开发人员：提供逗号分隔的有效公共学习对象ID，提交值最多为100个。 2.开发人员：从其他资源系列中删除JSON括号、引号、空标记和标识符。 3.管理员/作者：无UI设置可修复格式不正确或大小过大的批。 |
| 预览记录比请求的少 | 200；数据列表缩短 | &#x200B;1. 开发人员：保留原始学习对象ID，并通过学习者发现/详细信息验证访问权限。 2.管理员：检查目录共享和学习者受众。 3.作者：酌情检查出版物/生命周期；不要假定缺少预览证明全局删除。 |

### 分页排序和包含

- **分页：**&#x200B;无；仅限ID批次，最多100个。 请勿添加光标/偏移/页面控件。
- **排序：**&#x200B;未发布任何排序参数；请勿添加。
- **包含：**&#x200B;未发布。 预览元数据在此工作流中没有关系扩展。

### 常见请求检查

对于身份验证或权限错误，请使用[访问和令牌](#error-access)。 对于格式错误的ID、参数或JSON，请使用[请求格式](#error-format)。 对于包含或分页错误，请使用[包含和分页](#error-include)。 这些故障排除部分确定了开发人员以及适用的集成管理员、管理员或作者检查。 不要重试未更改的错误请求。

## 端点13

**GET/preview/learningObjects/{id}**

**用途：**&#x200B;检索预览元数据。

### 可用性和比率

| 上下文 | 可用性和OAuth授权 | 发布率 |
| --- | --- | --- |
| Prime 中的讲师 | `learner:read` | 15转/分钟 |
| 管理员 | `admin:read` | 未发布每个操作的速率 |

**请求正文：**&#x200B;无。 此操作没有JSON请求正文。

### 参数

| 参数 | 位置 | 类型 | Prime 中的讲师 | 管理员 | 含义 |
| --- | --- | --- | --- | --- | --- |
| `id` | 路径 | 字符串 | 必填项 | 必填项 | 提及为其请求数据的学习对象的ID，该ID受制于必要权限 |

### 请求

使用授权学习对象发现中的学习对象ID。 路径接受学习对象ID，而非预览资源标识符。

```http
GET https://learningmanager.adobe.com/primeapi/v2/preview/learningObjects/course:77341
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/preview/learningObjects/course:77341
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "example-course-preview-id",
    "type": "learningObjectPreview",
    "attributes": {
      "imageUrl": "https://example.com/images/cloud-security.png",
      "localizedMetadata": [
        {
          "locale": "en-US",
          "name": "Cloud Security Fundamentals"
        }
      ]
    }
  }
}
```

读取轻型演示文稿元数据。 对于注册设置、实例、模块、技能关系或学习者进度，请使用相应的学习对象、实例和注册操作。 预览可用性不能证明学习者可以注册或启动该项目。

### 错误和检查

| 条件 | HTTP和诊断 | 有序故障排除 |
| --- | --- | --- |
| 学习对象ID格式不正确 | 400； BAD_REQUEST | &#x200B;1. 开发人员：使用匹配的授权学习对象列表返回的公共学习对象ID。 2.开发人员：请勿使用实例、注册或预览资源ID。 3.管理员/作者：无UI更改会修复输入格式。 |
| 未知或不可见的学习者目标 | 400； OBJECT_DOESNT_EXIST或不可用的响应数据 | &#x200B;1. 开发人员：使用预期的学习者令牌重新发现学习对象并检查响应数据。 2.管理员：检查目录受众/共享。 3.作者：检查发布/生命周期；元数据端点不是草稿预览解决方法。 |

### 分页排序和包含

- **分页：**&#x200B;无；一个预览元数据记录。
- **排序：**&#x200B;未发布任何排序参数；请勿添加。
- **包含：**&#x200B;未发布。 使用学习对象详细信息检索支持的关系。

### 常见请求检查

对于身份验证或权限错误，请使用[访问和令牌](#error-access)。 对于格式错误的ID、参数或JSON，请使用[请求格式](#error-format)。 对于包含或分页错误，请使用[包含和分页](#error-include)。 这些故障排除部分确定了开发人员以及适用的集成管理员、管理员或作者检查。 不要重试未更改的错误请求。

## 端点14

**GET/recommendations**

**目的：**&#x200B;检索学习者推荐。

### 可用性和比率

| 上下文 | 可用性和OAuth授权 | 发布率 |
| --- | --- | --- |
| Prime 中的讲师 | `learner:read` | 25转/分钟 |
| 管理员 | 不支持此操作 | 不适用 |

**请求正文：**&#x200B;无。 此操作没有JSON请求正文。

### 参数

| 参数 | 位置 | 类型 | Prime 中的讲师 | 管理员 | 含义 |
| --- | --- | --- | --- | --- | --- |
| `include` | 查询 | 字符串 | 可选 | 未发布 | 相关资源路径。 在此终结点和第5节中使用特定于角色的路径。 |
| `page[cursor]` | 查询 | 字符串 | 可选 | 未发布 | 前一个请求返回的继续。 忽略第一个请求；保留角色、筛选、排序并包括未更改的内容。 |
| `page[limit]` | 查询 | 整数 | 可选；默认`10` | 未发布 | 页面大小：默认值10；包含非空的最大值为10，不包含非空的最大值为100。 示例中使用10。 |
| `filter.recType` | 查询 | 字符串 | 可选；默认`"standard"`；允许： `standard`、`announcement`、`skill_interest`、`peer_group`、`multi_skill_interest` | 未发布 | 允许使用不同类型建议的过滤器 |
| `filter.loTypes` | 查询 | 逗号分隔的字符串 | 可选；默认`"course"`；允许： `course`、`learningProgram`、`certification`、`jobAid` | 未发布 | 根据学习对象的类型选择过滤器。 |
| `strip` | 查询 | 整数 | 可选；默认`1` | 未发布 | 提及1到5之间的条带值以获得相应条带的推荐 |

### 检索学习者推荐

```http
GET https://learningmanager.adobe.com/primeapi/v2/recommendations?filter.recType=standard&filter.loTypes=course&page[limit]=10
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": [
    {
      "id": "example-recommendation-id",
      "type": "recommendation",
      "attributes": {
        "reason": [
          "Recommended learning for you"
        ]
      },
      "relationships": {
        "learningObject": {
          "data": {
            "id": "course:77341",
            "type": "learningObject"
          }
        }
      }
    }
  ]
}
```

阅读`data[].attributes.reason`以了解提供的原因文本，阅读`relationships.learningObject.data`以了解推荐的学习对象ID。 推荐ID不是学习对象ID或注册。 返回的列表是学习者上下文，而不是管理清单。

### 推荐模式

| filter.recType | 使用情况 |
| --- | --- |
| 标准 | 标准建议；默认 |
| 公告 | 与发布相关的建议 |
| skill_interest | 基于技能兴趣的建议 |
| peer_group | 基于对等组的建议 |
| multi_skill_interest | 按条带技能兴趣推荐；选择1至5条 |

默认学习对象类型为`course`。 在参数表中使用允许的类型。 `strip`默认为1；在条带中保持不变以进行延续。 相关兴趣、公告、推荐数据和学习者可见性决定可用结果。 成功的空列表不是公开其他学习者内容的指令。

### 展开建议的学习对象

```http
GET https://learningmanager.adobe.com/primeapi/v2/recommendations?filter.recType=standard&filter.loTypes=course&page[limit]=10&include=learningObject
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/recommendations?filter.recType=standard&filter.loTypes=course&page[limit]=10&include=learningObject.instances
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

通过所包含的`(learningObject,id)`匹配每个学习对象链接，然后检查其实例。 建议不建立自助注册、可用席位、已完成的先决条件或付费访问权限。

### 错误和检查

| 条件 | HTTP和诊断 | 有序故障排除 |
| --- | --- | --- |
| 未知推荐/学习对象类型或无效的条带 | 400； FIELD_TYPE_INCORRECT或BAD_REQUEST | &#x200B;1. 开发人员：仅使用已发布模式和学习对象值；对于multi_skill_interest，请选择“条带化1至5”。 2.开发人员：在更改模式或条带化时重新启动请求，而不是重复使用旧光标。 3.管理员：仅在请求值正确后检查相关推荐/兴趣设置。 |
| 页面过大或扩展无效 | 400； PAGE_LIMIT_OVER_MAX或模型路径诊断 | &#x200B;1. 开发人员：在使用“包括”时，将页面大小缩减到10 。 2.开发人员：首先使用learningObject，然后使用learningObject.instances。 3.作者/管理员：如果有效的链接学习对象不可用，请检查已配置的已发布内容。 |
| 建议列表为空 | 200；空数据列表 | &#x200B;1. 开发人员：确认已登录的学习者、模式、学习对象类型和延续。 2.管理员：检查相关公告/兴趣/建议设置。 3.作者：确认适用的已发布内容和元数据；空的可选推荐列表不是绕开可见性的原因。 |

### 分页排序和包含

- **分页：**&#x200B;光标。 先省略光标；保持recType、LO types、strip、include和页面大小不变。 游标不是同步检查点。
- **排序：**&#x200B;未发布任何排序参数；请使用推荐顺序。
- **包含：仅限**&#x200B;个学习者。 首先使用learningObject，然后使用learningObject.instances；与学习对象ID分别解析推荐根ID。

### 常见请求检查

对于身份验证或权限错误，请使用[访问和令牌](#error-access)。 对于格式错误的ID、参数或JSON，请使用[请求格式](#error-format)。 对于包含或分页错误，请使用[包含和分页](#error-include)。 这些故障排除部分确定了开发人员以及适用的集成管理员、管理员或作者检查。 不要重试未更改的错误请求。

## 端点15

**POST/learningObjects/{id}/bookmark**

**目的：**&#x200B;添加学习对象书签。

### 可用性和比率

| 上下文 | 可用性和OAuth授权 | 发布率 |
| --- | --- | --- |
| Prime 中的讲师 | `learner:read` | 15转/分钟 |
| 管理员 | 不支持此操作 | 不适用 |

**请求正文：**&#x200B;无。 此操作没有JSON请求正文。

### 参数

| 参数 | 位置 | 类型 | Prime 中的讲师 | 管理员 | 含义 |
| --- | --- | --- | --- | --- | --- |
| `id` | 路径 | 字符串 | 必填项 | 未发布 | 提及为其请求数据的学习对象的ID，该ID受制于必要权限 |

### 添加个人学习对象书签

**权限：** `learner:read`，尽管这是一个数据更改POST。 **正文：**&#x200B;无。 从学习者学习对象发现/详细信息中获取学习对象ID。 此书签适用于学习对象，而不是内容播放器内的主题书签。

```http
POST https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/bookmark
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
HTTP/1.1 201 Created
```

### 确认书签

1. 使用相同的学习者令牌检索相同的学习对象，并在返回时检查`attributes.isBookmarked`。
2. 或者，列出来电者的书签并找到确切的学习对象ID：

   ```http
   GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.bookmarks=true&page[limit]=10
   Authorization: Bearer <learner-token>
   Accept: application/vnd.api+json;charset=UTF-8
   ```

3. 根据需要执行后续操作。 请勿将书签过滤器与目录、学习者状态、技能、标签、价格、语言、ID或其他搜索过滤器结合使用。
4. 如果读取操作省略了书签属性，则不要将省略操作解释为false；请使用支持的书签列表。

### 错误和检查

| 条件 | HTTP和诊断 | 有序故障排除 |
| --- | --- | --- |
| 标识错误或缺少授权 | 401或授权诊断 | &#x200B;1. 开发人员：使用预期的学习者令牌，而不是管理员令牌或共享用户令牌。 2.集成管理员：检查“应用程序”和“帐户”区域中的学习者阅读权限。 3.管理员/作者：目录或课程设置不会修复无效令牌。 |
| 学习对象标识符格式错误或无法使用 | 400；输入/服务诊断 | &#x200B;1. 开发人员：选择学习者发现返回的公共学习对象ID并保留其前缀。 2.管理员：如果学习者无法发现项目，请检查共享/受众。 3.作者：检查出版物/生命周期（如相关）；请勿伪造身份证。 |

API引用的生成的成功列表显示200，但此操作返回201，且没有资源正文。 不需要JSON或注册结果。 超时后，在决定是否重复该操作之前读取书签状态。

### 分页排序和包含

- POST上的&#x200B;**分页：**&#x200B;无；单独的书签列表使用光标延续。
- **排序：**&#x200B;未发布任何排序参数；请勿添加。
- **包含：**&#x200B;未在写入时发布。 之后，使用学习对象详细信息或支持的书签列表。

### 常见请求检查

对于身份验证或权限错误，请使用[访问和令牌](#error-access)。 对于格式错误的ID、参数或JSON，请使用[请求格式](#error-format)。 对于包含或分页错误，请使用[包含和分页](#error-include)。 这些故障排除部分确定了开发人员以及适用的集成管理员、管理员或作者检查。 不要重试未更改的错误请求。

## 端点16

**DELETE/learningObjects/{id}/bookmark**

**目的：**&#x200B;删除学习对象书签。

### 可用性和比率

| 上下文 | 可用性和OAuth授权 | 发布率 |
| --- | --- | --- |
| Prime 中的讲师 | `learner:read` | 15转/分钟 |
| 管理员 | 不支持此操作 | 不适用 |

**请求正文：**&#x200B;无。 此操作没有JSON请求正文。

### 参数

| 参数 | 位置 | 类型 | Prime 中的讲师 | 管理员 | 含义 |
| --- | --- | --- | --- | --- | --- |
| `id` | 路径 | 字符串 | 必填项 | 未发布 | 提及为其请求数据的学习对象的ID，该ID受制于必要权限 |

### 删除个人学习对象书签

**权限：** `learner:read`。 **正文：**&#x200B;无。 使用为同一学习者发现的学习对象ID，例如，从呼叫者的书签列表中发现的学习对象ID。

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/bookmark
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
HTTP/1.1 201 Created
```

即使删除书签，成功状态为201；这并不表示已创建学习对象。 不需要JSON资源正文。 该API引用的生成的200列表未描述此空的201响应。

### 确认删除

1. 在同一学习者上下文中阅读该学习对象，并检查`isBookmarked`（如果存在）。
2. 阅读`GET /learningObjects?filter.bookmarks=true&page[limit]=10`并按照后续说明确认不再列出预期的ID。
3. 不要将失败的书签列表请求视为空的成功列表。 请保持该错误不同。
4. 删除书签不会取消注册学习者、删除学习对象或重置进度。

### 错误和检查

| 条件 | HTTP和诊断 | 有序故障排除 |
| --- | --- | --- |
| 错误的上下文或标识符无效 | 授权或400输入诊断 | &#x200B;1. 开发人员：保留学习者上下文和确切的学习对象ID，而不是注册或播放器主题标识符。 2.集成管理员：检查学习者是否仅获得授权授权。 3.管理员/作者：如果无法发现学习对象，请检查受众/出版物；没有UI更改可以修复格式错误的输入。 |
| 超时或模糊的写入结果 | 没有可靠的最终响应 | &#x200B;1. 开发人员：在重复DELETE之前阅读当前书签状态。 2.开发人员：验证书签列表中的相同学习者和准确学习对象ID。 3.管理员：请勿取消注册或删除内容来代替删除书签。 |

### 分页排序和包含

- DELETE上的&#x200B;**分页：**&#x200B;无。
- **排序：**&#x200B;未发布任何排序参数；请勿添加。
- **包含：**&#x200B;未发布。 使用支持的学习者学习对象读取来确认书签状态。

### 常见请求检查

对于身份验证或权限错误，请使用[访问和令牌](#error-access)。 对于格式错误的ID、参数或JSON，请使用[请求格式](#error-format)。 对于包含或分页错误，请使用[包含和分页](#error-include)。 这些故障排除部分确定了开发人员以及适用的集成管理员、管理员或作者检查。 不要重试未更改的错误请求。

## 端点17

**PATCH/learningObjects/{id}/loResources/{loResourceId}**

**目的：**&#x200B;链接活动提交URL。

### 可用性和比率

| 上下文 | 可用性和OAuth授权 | 发布率 |
| --- | --- | --- |
| Prime 中的讲师 | `learner:write` | 15转/分钟 |
| 管理员 | 不支持此操作 | 不适用 |

**请求正文：**&#x200B;必需的JSON:API-style模块对象，该对象具有匹配的data.id、type=learningObjectResource和attributes.submissionUrl。

### 参数

| 参数 | 位置 | 类型 | Prime 中的讲师 | 管理员 | 含义 |
| --- | --- | --- | --- | --- | --- |
| `id` | 路径 | 字符串 | 必填项 | 未发布 | 提及需要提交文件的学习对象ID |
| `loResourceId` | 路径 | 字符串 | 必填项 | 未发布 | 包含include=instances.loResources的学习对象详细信息中的模块/学习对象资源ID。 这不是内容资源ID。 |
| `body` | 主体 | JSON对象 | 必填项 | 未发布 | JSON正文如下所述。 响应字段列表不是写允许列表。 |

### 准备活动提交

**权限：** `learner:write`。 此PATCH可将提交URL链接到课程活动模块。 它不上传字节，也不批准提交。

1. **开发人员：**&#x200B;从学习者学习对象发现获取课程ID，并从学习对象详细信息中获取精确的模块ID `include=instances.loResources`。 在学习者注册的课程实例中选择模块。
2. **作者：**&#x200B;确认活动模块/会话允许提交文件。 在适用开始时间时，会话必须已经启动。
3. **开发人员：**&#x200B;完成支持的文件上传工作流程并保留其生成的URL。 [区域API引用](#test-in-the-swagger-api-reference)中单独记录了上传端点，如`/uploadInfo`和`/uploadSignature`。
4. 替换`course:77341`、完整的学习对象资源ID和下面的示例URL。 示例主机是占位符，而不是承诺将接受任意外部URL。

### 请求

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/loResources/course:77341_88001_99001_0
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**请求正文示例(JSON)**

```json
{
  "data": {
    "id": "course:77341_88001_99001_0",
    "type": "learningObjectResource",
    "attributes": {
      "submissionUrl": "https://example.com/submissions/security-review.pdf"
    }
  }
}
```

`data.id`必须等于路径的`loResourceId`。 使用`type=learningObjectResource`且仅使用`attributes.submissionUrl`执行此操作。 不要将标志、完成、批准、尝试信息或整个模块的响应复制到正文中。

### 响应和确认

```http
HTTP/1.1 200 OK
```

尽管引用列出了学习对象资源响应模型，但成功正文为空。

1. 使用选定的模块扩展重新阅读学习者学习对象/实例详细信息，例如`include=instances.loResources`。
2. 解析相同的模块ID，并检查其返回的提交URL/状态/日期字段（如果存在）。
3. 请勿将提交与批准、通过状态或课程完成等同。 单独查看学习者的模块/注册进度。
4. 超时后，检查提交状态，然后再重复写入。

### 错误和检查

| 条件 | HTTP和诊断 | 有序故障排除 |
| --- | --- | --- |
| 路径/正文/模块标识不匹配 | 400； BAD_REQUEST； loResourceIds不匹配或loResource不属于学习对象 | &#x200B;1. 开发人员：使用选定实例中的learningObjectResource ID并使data.id等于路径值。 2.开发人员：请勿替换内容资源或等级ID。 3.作者/管理员：如果内容被替换，请确认模块仍属于预期的课程/实例。 |
| 未注册该课程/实例 | 400； BAD_REQUEST；未找到注册 | &#x200B;1. 开发人员：检索当前的学习者注册并验证模块实例。 2.管理员：检查课程>所选课程>学习者和所选实例。 3.开发人员：使用已注册的模块上下文；仅可见性不是注册的。 |
| 不允许提交或未启动会话 | 400； BAD_REQUEST | &#x200B;1. 开发人员：检查返回的模块/会话计时和提交设置。 2.作者：验证活动模块类型和提交配置。 3.管理员/作者：确认所选实例/会话开始时间；请勿跳过计时规则。 |

### 分页排序和包含

- **分页：**&#x200B;无。
- **排序：**&#x200B;未发布任何排序参数；请勿添加。
- **包含：**&#x200B;未发布在此PATCH上。 之后，通过支持的学习对象/实例详细信息检索模块状态。

### 常见请求检查

对于身份验证或权限错误，请使用[访问和令牌](#error-access)。 对于格式错误的ID、参数或JSON，请使用[请求格式](#error-format)。 对于包含或分页错误，请使用[包含和分页](#error-include)。 这些故障排除部分确定了开发人员以及适用的集成管理员、管理员或作者检查。 不要重试未更改的错误请求。

## 端点18

**GET/enrollments**

**目的：**&#x200B;列出学习者注册。

### 可用性和比率

| 上下文 | 可用性和OAuth授权 | 发布率 |
| --- | --- | --- |
| Prime 中的讲师 | `learner:read` | 38转/分钟 |
| 管理员 | 不支持此操作 | 不适用 |

**请求正文：**&#x200B;无。 此操作没有JSON请求正文。

### 参数

| 参数 | 位置 | 类型 | Prime 中的讲师 | 管理员 | 含义 |
| --- | --- | --- | --- | --- | --- |
| `include` | 查询 | 字符串 | 可选 | 未发布 | 相关资源路径。 在此终结点和第5节中使用特定于角色的路径。 |
| `page[cursor]` | 查询 | 字符串 | 可选 | 未发布 | 前一个请求返回的继续。 忽略第一个请求；保留角色、筛选、排序并包括未更改的内容。 |
| `page[limit]` | 查询 | 整数 | 可选；默认`10` | 未发布 | 页面大小：默认值10；包含非空的最大值为10，不包含非空的最大值为100。 示例中使用10。 |
| `filter.loTypes` | 查询 | 逗号分隔的字符串 | 可选；默认`"course"`；允许： `course`、`learningProgram`、`jobAid`、`certification` | 未发布 | 根据学习对象的类型选择过滤器。 |
| `filter.states` | 查询 | 字符串 | 可选；允许： `active` | 未发布 | 选择“活动”以仅获取活动注册 |
| `filter.hasDeadline` | 查询 | 布尔值 | 可选 | 未发布 | 仅选择具有截止日期的注册。 不适用于工作辅助 |
| `filter.completed` | 查询 | 布尔值 | 可选 | 未发布 | 根据完成状态筛选注册。 不适用于工作辅助 |
| `includeHierarchicalEnrollments` | 查询 | 布尔值 | 可选；默认`false` | 未发布 | 仅在首先注册子学习对象时，才响应性地包含子学习对象注册。 |
| `includeMultiInstanceEnrollments` | 查询 | 布尔值 | 可选；默认`false` | 未发布 | `true`时，列表还会返回学习者在课程的其他实例（多实例注册）中的其他注册。 这适用于课程注册，因此`filter.loTypes`必须包括`course`。 当提供`ids`时，它无效。 |
| `ids` | 查询 | 逗号分隔的字符串 | 可选 | 未发布 | 此资源最多有10个公共ID。 直接查找；不要将其与过滤搜索示例相结合，或者依赖普通分页。 |
| `sort` | 查询 | 字符串 | 可选；默认`"dateEnrolled"`；允许： `dateEnrolled`、`-dateEnrolled`、`dueDate` | 未发布 | 选择要应用于结果的排序类型。 根据推荐分数排序仅适用于已启用PRL的学习对象 |

### 列出已登录学习者的注册

```http
GET https://learningmanager.adobe.com/primeapi/v2/enrollments?filter.loTypes=course&page[limit]=10&sort=dateEnrolled
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": [
    {
      "id": "course:77341_88001_48213",
      "type": "learningObjectInstanceEnrollment",
      "attributes": {
        "state": "ENROLLED",
        "dateEnrolled": "2026-10-15T10:00:00.000Z",
        "progressPercent": 0
      },
      "relationships": {
        "learner": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "learningObject": {
          "data": {
            "id": "course:77341",
            "type": "learningObject"
          }
        },
        "loInstance": {
          "data": {
            "id": "course:77341_88001",
            "type": "learningObjectInstance"
          }
        }
      }
    }
  ]
}
```

该端点解析当前学习者；不接受目标用户。 `filter.loTypes`默认为`course`，因此请设置所需的学习对象类型，而不是假设转录文本是完整的交叉类型。

```http
GET https://learningmanager.adobe.com/primeapi/v2/enrollments?filter.loTypes=course,learningProgram,certification,jobAid&page[limit]=10&sort=-dateEnrolled
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### 筛选器和ID

- `filter.states=active`选择活动课程注册；不要将其视为每个学习对象类别的通用状态名称过滤器。
- `filter.hasDeadline`和`filter.completed`适用于相关注册，而不是工作辅助历史记录。
- `includeHierarchicalEnrollments`默认为false。 默认列表会忽略与学习者的学习计划或认证注册关联的课程。 如果将其设置为true，则仅显示由于其他原因（如独立注册）而存在的课程注册；它仍然排除仅通过父级计划或认证创建的注册。 它不会创建注册或返回完整的学习对象子树。
- `includeMultiInstanceEnrollments`默认为false。 如果没有该选项，课程列表将仅返回每个课程的小学注册人数。 发送包含`course`的`filter.loTypes`的`includeMultiInstanceEnrollments=true`，以便也接收学习者的其他实例注册。 此参数仅在学习者列表中可用。
- `ids`最多接受10个注册ID并使用直接查找。 使用为调用方返回的实际ID；它不会授权其他学习者的记录。

### 添加关系

```http
GET https://learningmanager.adobe.com/primeapi/v2/enrollments?filter.loTypes=course&page[limit]=10&sort=dateEnrolled&include=learningObject
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/enrollments?filter.loTypes=course&page[limit]=10&sort=dateEnrolled&include=loInstance,loResourceGrades.loResource
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

将`data[].id`作为注册ID读取。 将`learningObject`解析为学习对象，`loInstance`解析为实际实例，`loResourceGrades`解析为学习者结果。 默认课程列表仅返回主要注册内容。 若要在学习者列表中包含其他实例注册，请发送包含`course`的`filter.loTypes`的`includeMultiInstanceEnrollments=true`。 您还可以保留各个注册操作返回的注册ID，并按ID检索这些记录。

### 错误和检查

| 条件 | HTTP和诊断 | 有序故障排除 |
| --- | --- | --- |
| 注册ID格式无效或ID过多 | 400； BAD_REQUEST | &#x200B;1. 开发人员：最多使用10个从此学习者列表中获取的准确注册ID。 2.开发人员：请勿将学习对象或实例ID传递给ID。 3.管理员：任何受众或课程变更都不会修复无效的标识符形状。 |
| 筛选器、页面或包含无效 | 400； FIELD_TYPE_INCORRECT、BAD_REQUEST、PAGE_LIMIT_OVER_MAX或模型路径诊断 | &#x200B;1. 开发人员：在展开关系时仅使用发布的筛选值和页面大小10。 2.开发人员：首先不包含，然后添加learningObject或loInstance。 3.集成管理员：仅当单独响应指示授权失败时，才检查授权。 |
| 缺少预期的注册 | 200；没有匹配的返回记录或空列表 | &#x200B;1. 开发人员：确认学习者令牌，请求学习对象种类和延续。 2.管理员：按照实际课程/计划/认证和实例检查学习者。 3.作者/管理员：查看报废/生命周期和分层注册上下文；请勿从遗漏推断全局删除或完成。 |

### 分页排序和包含

- **分页：**&#x200B;光标，第一个请求没有光标；保留学习对象类型、筛选器、排序和包含。 ID查找不使用正常分页。
- **排序：** dateEnrolled（默认已注册）；-dateEnrolled和dueDate是发布的替代项。
- **包含：仅限**&#x200B;个学习者。 首先使用learningObject或loInstance；使用loResourceGrades.loResource获取模块结果，使用learnerBadge.model获取适用的已获取徽章。

### 常见请求检查

对于身份验证或权限错误，请使用[访问和令牌](#error-access)。 对于格式错误的ID、参数或JSON，请使用[请求格式](#error-format)。 对于包含或分页错误，请使用[包含和分页](#error-include)。 这些故障排除部分确定了开发人员以及适用的集成管理员、管理员或作者检查。 不要重试未更改的错误请求。

## 端点19

**POST/enrollments**

**目的：**&#x200B;注册当前学习者。

### 可用性和比率

| 上下文 | 可用性和OAuth授权 | 发布率 |
| --- | --- | --- |
| Prime 中的讲师 | `learner:write` | 15转/分钟 |
| 管理员 | 不支持此操作 | 不适用 |

**请求正文：**&#x200B;没有课程/认证/工作辅助或普通非灵活计划注册的正文。 灵活的学习计划支持可选的平面注册图。

### 参数

| 参数 | 位置 | 类型 | Prime 中的讲师 | 管理员 | 含义 |
| --- | --- | --- | --- | --- | --- |
| `loId` | 查询 | 字符串 | 必填项 | 未发布 | GET/learningObjects中的公共学习对象ID。 请参阅以下支持的学习对象类型和先决条件。 |
| `loInstanceId` | 查询 | 字符串 | 必填项 | 未发布 | 包含=instances的学习对象详细信息中的实例ID。 选择同一学习对象的实例。 |
| `allowMultiEnrollment` | 查询 | 布尔值 | 可选；默认`true` | 未发布 | 仅限课程。 控制当学习者已在课程的其他实例中拥有主注册时，请求是否可以创建额外注册。 默认`true`在课程允许多次注册时允许此请求；发送`false`以改为拒绝此请求。 学习计划、认证和工作辅助的设置被忽略。 此参数未列在学习者角色的Swagger API参考中。 请参阅[多注册](#multi-enrollment)。 |
| `body` | 主体 | JSON对象 | 可选 | 未发布 | JSON正文如下所述。 响应字段列表不是写允许列表。 |

### 课程认证或工作辅助注册：无正文

**权限：** `learner:write`。 **目标：**&#x200B;已登录的学习者。 在发出请求之前，请先从学习者学习对象详细信息及其实例中获取`loId`和`loInstanceId`。

1. **作者/管理员：**&#x200B;确认内容发布、实例状态、注册类型、截止日期、容量和适用的先决条件。
2. **开发人员：**&#x200B;确认目标学习者和现有注册，以避免分配错误实例或重复已完成的操作。
3. 对于付费学习，请使用支持的购买/注册流程；可见性不是付款权限。 对于自适应内容，学习者受众的访问权限也很重要。
4. 替换两个示例ID，并将课程、认证或工作辅助的正文留空。

```http
POST https://learningmanager.adobe.com/primeapi/v2/enrollments?loId=course:77341&loInstanceId=course:77341_88001
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**说明性响应**

```json
{
  "data": {
    "id": "course:77341_88001_48213",
    "type": "learningObjectInstanceEnrollment",
    "attributes": {
      "state": "ENROLLED",
      "dateEnrolled": "2026-10-15T10:00:00.000Z",
      "progressPercent": 0
    },
    "relationships": {
      "learner": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "learningObject": {
        "data": {
          "id": "course:77341",
          "type": "learningObject"
        }
      },
      "loInstance": {
        "data": {
          "id": "course:77341_88001",
          "type": "learningObjectInstance"
        }
      }
    }
  }
}
```

此示例是一个注册结果。 必须从实际回应中读取批准、等待和其他符合条件的状态；成功并不总是表示立即注册或新分配。 可以返回有效的现有课程注册。 保留返回的注册ID以用于后续读取/操作。

### 注册课程的其他实例

如果学习者已在课程的其他实例中拥有主注册，并且该课程允许多重注册，则可将同一请求与不同的`loInstanceId`结合使用。 请求会创建一个附加注册。 此操作不会切换学习者的实例。

**先决条件：**&#x200B;学习者拥有另一个实例中的活动主注册，课程的`multienrollmentEnabled`值为`true`，而学习者尚未在请求的实例中注册。 `allowMultiEnrollment=true`是此学习者操作的默认值，因此该参数是可选的。 在应用程序决不能创建额外注册时发送`allowMultiEnrollment=false`。

```http
POST https://learningmanager.adobe.com/primeapi/v2/enrollments?loId=course:77341&loInstanceId=course:77341_88002&allowMultiEnrollment=true
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

响应是请求实例的注册资源，例如`course:77341_88002_48213`。 对于学习者已有注册的实例，请求会返回现有注册而不是错误。 有关完整规则、每种情况的结果和错误表，请参阅[多注册](#multi-enrollment)。

### 灵活学习计划：可选选择正文

本机构仅适用于灵活的学习计划。 **管理员/作者**&#x200B;确认该课程实例具有灵活性，并且选定的课程实例属于其课程。 通过学习对象/实例详细信息获取计划/实例ID和课程ID/实例，包括`subLOs`和适用的实例映射。

替换`learningProgram:9102`及其实例，以及映射中的每个课程/实例对。

```http
POST https://learningmanager.adobe.com/primeapi/v2/enrollments?loId=learningProgram:9102&loInstanceId=learningProgram:9102_91021
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**请求正文示例(JSON)**

```json
{
  "enroll": {
    "course:77341": "course:77341_88001"
  }
}
```

`enroll`是公共课程ID到所选公共课程实例ID的平面映射。 不要将其包装在`data`中或发送给普通课程/认证/工作辅助注册。 非弹性程序不接受此选择主体。

### 确认结果

1. 使用`GET /enrollments/{id}`检索返回的注册并检查`state`、`learningObject`和`loInstance`链接。
2. 对于灵活的程序，请阅读所选程序和课程注册；在重试之前检查每个课程的任何结果/错误信息。
3. **管理员：**&#x200B;在审批或容量决策需要调查时，在培训的“学习者”页面下确认学习者和所选实例。
4. 对于课程，此学习者操作中的`allowMultiEnrollment`默认为`true`。 管理员操作默认为`false`。 课程和帐户多注册设置仍决定是否可以创建额外注册。
5. **一个课程的多个实例。** 如果学习者已拥有一个课程实例的主要注册信息并且该课程允许多个注册，则另一个实例的`POST`将在该实例中创建额外的注册。 它不会切换学习者的实例；请使用`PATCH /enrollments`进行切换（请参阅[终结点20](#endpoint-20)）。 默认注册列表中不显示其他注册。 按其注册ID检索它，或在学习者注册列表中发送`includeMultiInstanceEnrollments=true`。 如果课程不允许多次注册，或者您发送了`allowMultiEnrollment=false`，则请求被拒绝，并出现注册错误；请检查响应状态`title`、`errorId`和`source.info`。 在学习者已有注册的实例请求中，返回现有注册而不是创建另一个注册。 有关完整规则和错误表，请参阅[多注册](#multi-enrollment)。

### 错误和检查

| 条件 | HTTP和诊断 | 有序故障排除 |
| --- | --- | --- |
| 在不适用的地方提供了JSON | 400； PAYLOAD_NOT_APPLICATE | &#x200B;1. 开发人员：移除课程、认证、工作辅助或不灵活计划的正文。 2.开发人员：在URL查询中保留loId和loInstanceId。 3.管理员/作者：仅在实际打算采用灵活程序选择时才确认灵活性。 |
| 无效的灵活选择 | 400； INVALID_PAYLOAD或输入诊断 | &#x200B;1. 开发人员：使用搜索到的ID提供非空的课程到实例对。 2.管理员/作者：确认每个选定实例映射到灵活计划中的课程，且未弃用。 3.开发人员：更正这些对，然后在另一个POST之前读取现有注册状态。 |
| 弹性方案相关登记失败 | 424； CREATION_FAILED包含每个课程的错误信息 | &#x200B;1. 开发人员：检查每个返回的课程结果并阅读计划/课程注册情况。 2.管理员：调查受影响的实例、学习者、截止日期或能力；作者检查课程/实例映射。 3.开发人员：在重试之前调节结果；不要假定全部或全部都不交易。 |
| 注册策略或内容阻止注册 | 400；注册/输入诊断 | &#x200B;1. 开发人员：验证确切的学习者、学习对象和实例，并保留特定响应。 2.管理员：检查注册类型、批准、名额、截止日期和受众。 3.作者：检查发布、先决条件和自适应模块配置（如果适用）。 |
| 未创建其他注册 | 400； CREATION_FAILED和`errorId` ERROR_CRS_DOESNT_SUPPORT_ME、ERROR_LEARNER_ALREADY_ENROLLED或ERROR_LEARNER_ENROLLED_IN_ANOTHER_INSTANCE | &#x200B;1. 开发人员：阅读`errorId`和`source.info`，然后列出学习者在`includeMultiInstanceEnrollments=true`的注册。 2.开发人员：仅在必须拒绝额外注册时发送`allowMultiEnrollment=false`。 3.管理员/作者：检查课程和帐户的多重注册设置以及小学注册的状态。 请参阅[多注册错误](#multi-enrollment-errors)。 |

### 分页排序和包含

- POST上的&#x200B;**分页：**&#x200B;无。 使用返回的注册ID确认其他分配，或使用`includeMultiInstanceEnrollments=true`读取学习者注册列表。
- **排序：**&#x200B;未发布任何排序参数；请勿添加。
- **包含：**&#x200B;未在此写入中发布。 之后，使用支持的include选项检索返回的注册。

### 常见请求检查

对于身份验证或权限错误，请使用[访问和令牌](#error-access)。 对于格式错误的ID、参数或JSON，请使用[请求格式](#error-format)。 对于包含或分页错误，请使用[包含和分页](#error-include)。 这些故障排除部分确定了开发人员以及适用的集成管理员、管理员或作者检查。 不要重试未更改的错误请求。

## 端点20

**PATCH/enrollments**

**目的：**&#x200B;切换课程实例或更新灵活的学习计划。

### 可用性和比率

| 上下文 | 可用性和OAuth授权 | 发布率 |
| --- | --- | --- |
| Prime 中的讲师 | `learner:write` | 15转/分钟 |
| 管理员 | 不支持此操作 | 不适用 |

**请求正文：**&#x200B;需要平面注册映射。 查询enrollmentId标识源注册；这不是JSON:API注册PATCH。

### 参数

| 参数 | 位置 | 类型 | Prime 中的讲师 | 管理员 | 含义 |
| --- | --- | --- | --- | --- | --- |
| `enrollmentId` | 查询 | 字符串 | 必填项 | 未发布 | 返回的注册ID。 对于管理员路径，必须在URL中标识目标学习者。 |
| `body` | 主体 | JSON对象 | 必填项 | 未发布 | JSON正文如下所述。 响应字段列表不是写允许列表。 |

### 课程实例切换

**权限：** `learner:write`。 此操作在&#x200B;**查询参数**&#x200B;中使用注册ID，而不是`/enrollments/{id}`。 后者PATCH是外部认证证明提交。

1. 从`GET /enrollments`或其详细信息中获取当前课程注册ID。
2. 从`GET /learningObjects/{id}?include=instances`中获取候选实例并为同一课程选择其他未弃用的实例。
3. **作者/管理员：**&#x200B;确认课程的实例切换配置允许预期的学习者工作流程。 切换不是绕过注册策略的方法。
4. 替换源注册ID和目标课程实例ID。 课程结构图只能包含一个课程切换条目。

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/enrollments?enrollmentId=course:77341_88001_48213
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**请求正文示例(JSON)**

```json
{
  "enroll": {
    "course:77341": "course:77341_88002"
  }
}
```

**说明性响应**

```json
{
  "data": {
    "id": "course:77341_88002_48213",
    "type": "learningObjectInstanceEnrollment",
    "attributes": {
      "state": "STARTED",
      "progressPercent": 40
    },
    "relationships": {
      "learner": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "learningObject": {
        "data": {
          "id": "course:77341",
          "type": "learningObject"
        }
      },
      "loInstance": {
        "data": {
          "id": "course:77341_88002",
          "type": "learningObjectInstance"
        }
      }
    }
  }
}
```

目标注册ID可以与源不同。 保留返回的ID。 课程实例切换功能可通过其支持的工作流程保持进度；请勿在删除后进行重新注册。

**额外注册的学习者。** 此切换会移动课程中学习者的&#x200B;**小学**&#x200B;注册。 `enrollmentId`中的实例用于拒绝与同一实例相同的目标，但不选择移动哪些注册：发送其他注册的ID将改为切换主注册。 使用主注册的ID作为源，并使每个存储的ID在返回的目标ID中保持为最新。 请参阅[多注册](#multi-enrollment)。

### 灵活学习计划更新

API参考说明强调了灵活的程序；此操作还支持上面的课程切换。 要更新灵活的计划，请使用该计划的注册ID及其课程选择的平面图。

**先决条件：** **管理员/作者**&#x200B;确认灵活的实例和有效的课程实例映射。 **开发人员**&#x200B;从`GET /enrollments?filter.loTypes=learningProgram`获取计划注册，并从计划/学习对象详细信息获取每个课程/实例。 在更改选择之前查看相关学习的效果。

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/enrollments?enrollmentId=learningProgram:9102_91021_48213
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**请求正文示例(JSON)**

```json
{
  "enroll": {
    "course:77341": "course:77341_88001"
  }
}
```

### 确认结果

1. 对于课程切换，请GET **返回的目标注册ID**，并确认其学习对象/实例链接和进度。
2. 对于灵活的课程更新，请阅读课程和受影响的课程注册情况，并检查每门课程出现的任何错误结果。
3. **管理员：**&#x200B;在需要支持时，按照预期培训和实例检查学习者。 **作者**&#x200B;检查灵活的课程表和实例映射。
4. 在超时或部分失败后，请在重复PATCH之前协调当前注册。

### 错误和检查

| 条件 | HTTP和诊断 | 有序故障排除 |
| --- | --- | --- |
| 注册属于其他学习者 | 401； UNAUTHORIZED_ACCESS | &#x200B;1. 开发人员：通过当前学习者令牌获取注册并比较预期身份。 2.集成管理员：如果为其他用户颁发了令牌，请确认授权学习者上下文。 3.管理员/作者：请勿将共享更改为绕过注册所有权。 |
| 空、多条目或不匹配的课程切换正文 | 400； INVALID_PAYLOAD或UNEXPECTED_PARAM | &#x200B;1. 开发人员：使用有效的源注册并为该课程仅使用一个注册条目。 2.开发人员：选择其他目标实例；保持课程ID和目标实例正确映射。 3.管理员/作者：确认目标实例处于活动状态/未弃用状态，并且属于课程。 |
| 不支持的认证/工作辅助更新 | 400； UNSUPPORTED_PUT_CERTIFICATE或UNSUPPORTED_PUT_JOBAID | &#x200B;1. 开发人员：此操作仅适用于支持的课程切换或灵活的程序更新。 2.开发人员：将/enrollments/{id}PATCH仅用于外部认证证明，而不用于切换。 3.管理员：改为选择合适的受支持注册管理工作流程。 |
| 与程序相关的柔性故障 | 424； CREATION_FAILED及课程结果 | &#x200B;1. 开发人员：阅读报告的成果和受影响的计划/课程注册情况。 2.管理员/作者：检查受影响的实例映射和注册先决条件。 3.开发人员：在重试之前进行协调，而不是盲目重复整个选区。 |

### 分页排序和包含

- **分页：**&#x200B;无。
- **排序：**&#x200B;未发布任何排序参数；请勿添加。
- **包含：**&#x200B;未在PATCH上发布。 更新后使用支持的学习者注册详细信息/列表读取。

### 常见请求检查

对于身份验证或权限错误，请使用[访问和令牌](#error-access)。 对于格式错误的ID、参数或JSON，请使用[请求格式](#error-format)。 对于包含或分页错误，请使用[包含和分页](#error-include)。 这些故障排除部分确定了开发人员以及适用的集成管理员、管理员或作者检查。 不要重试未更改的错误请求。

## 端点21

**GET/enrollments/{id}**

**目的：**&#x200B;检索学习者注册。

### 可用性和比率

| 上下文 | 可用性和OAuth授权 | 发布率 |
| --- | --- | --- |
| Prime 中的讲师 | `learner:read` | 10转/分钟 |
| 管理员 | 不支持此操作 | 不适用 |

**请求正文：**&#x200B;无。 此操作没有JSON请求正文。

### 参数

| 参数 | 位置 | 类型 | Prime 中的讲师 | 管理员 | 含义 |
| --- | --- | --- | --- | --- | --- |
| `include` | 查询 | 字符串 | 可选 | 未发布 | 相关资源路径。 在此终结点和第5节中使用特定于角色的路径。 |
| `id` | 路径 | 字符串 | 必填项 | 未发布 | GET/注册为当前学习者返回的注册ID。 |

### 检索特定注册

使用`GET /enrollments`为登录学习者返回的注册ID。 课程ID或实例ID不是注册ID。

```http
GET https://learningmanager.adobe.com/primeapi/v2/enrollments/course:77341_88001_48213
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "course:77341_88001_48213",
    "type": "learningObjectInstanceEnrollment",
    "attributes": {
      "state": "ENROLLED",
      "dateEnrolled": "2026-10-15T10:00:00.000Z",
      "progressPercent": 0
    },
    "relationships": {
      "learner": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "learningObject": {
        "data": {
          "id": "course:77341",
          "type": "learningObject"
        }
      },
      "loInstance": {
        "data": {
          "id": "course:77341_88001",
          "type": "learningObjectInstance"
        }
      }
    }
  }
}
```

学习者必须与注册的所有者匹配，并且学习者学习对象可见性仍然适用。 从实际响应中读取`state`、日期和适用的进度/分数字段。 请勿将已配置的学习对象、书签或实例徽章的100%视为此注册完成。

要读取其他注册，请发送其自己的注册ID。 默认注册列表省略了其他注册；在`GET /enrollments`上使用`includeMultiInstanceEnrollments=true`检索这些注册，或保留创建注册时返回的ID。 请参阅[多注册](#multi-enrollment)。

### 展开实例和模块结果

```http
GET https://learningmanager.adobe.com/primeapi/v2/enrollments/course:77341_88001_48213?include=loInstance
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/enrollments/course:77341_88001_48213?include=loInstance.badge,loResourceGrades.loResource.resources
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

将`loInstance`用于分配的实例，而不是学习对象的默认实例。 `loResourceGrades`适用于课程结果；每个等级通过`loResource`链接到其模块。 分别解释`completed`、`hasPassed`和分数，并保留服务返回的模块/版本上下文。

对于已获得的徽章，从`learnerBadge`开始，然后是`learnerBadge.model`。 其收入模型可以是`learningObject`或`skillLevel`；请按照第5节中所述的返回类型选择更深的路径。

### 错误和检查

| 条件 | HTTP和诊断 | 有序故障排除 |
| --- | --- | --- |
| 注册目标为其他学习者 | 400； USER_MISMATCH | &#x200B;1. 开发人员：使用当前学习者令牌获取ID，而不是使用其他学习者帐户或复制到自调用中的管理员响应获取ID。 2.集成管理员：如果颁发了错误的学习者令牌，请验证授权用户上下文。 3.管理员/作者：请勿将共享更改为绕过所有权。 |
| 未知或不可见学习对象 | 400； OBJECT_DOESNT_EXIST | &#x200B;1. 开发人员：验证是否在同一区域/帐户/学习者上下文中发现了学习对象/注册。 2.管理员：检查学习者分配和目录受众。 3.作者：检查出版物/生命周期和预期内容。 |
| ID格式不正确、包含无效或没有可用的注册 | 400输入/模型路径诊断或空/部分资源数据 | &#x200B;1. 开发人员：使用准确返回的注册ID并在不包含的情况下启动。 2.开发人员：检查响应数据和诊断；不需要通用404或替换空等级。 3.管理员：确认所选学习者/实例分配（如果该记录不再可用）。 |

### 分页排序和包含

- **分页：**&#x200B;无；单次注册。
- **排序：**&#x200B;未发布任何排序参数；请勿添加。
- **包含：仅限**&#x200B;个学习者。 从loInstance或learningObject开始；然后从loResourceGrades.loResource.resources开始，查看课程模块结果或适用的learnerBadge.model分支。

### 常见请求检查

对于身份验证或权限错误，请使用[访问和令牌](#error-access)。 对于格式错误的ID、参数或JSON，请使用[请求格式](#error-format)。 对于包含或分页错误，请使用[包含和分页](#error-include)。 这些故障排除部分确定了开发人员以及适用的集成管理员、管理员或作者检查。 不要重试未更改的错误请求。

## 端点22

**PATCH/enrollments/{id}**

**目的：**&#x200B;提交外部认证证明。

### 可用性和比率

| 上下文 | 可用性和OAuth授权 | 发布率 |
| --- | --- | --- |
| Prime 中的讲师 | `learner:write` | 15转/分钟 |
| 管理员 | 不支持此操作 | 不适用 |

**请求正文：**&#x200B;必需的JSON:API-style注册正文，它具有匹配的data.id、type=learningObjectInstanceEnrollment和预期的attributes.url。

### 参数

| 参数 | 位置 | 类型 | Prime 中的讲师 | 管理员 | 含义 |
| --- | --- | --- | --- | --- | --- |
| `id` | 路径 | 字符串 | 必填项 | 未发布 | GET/注册为当前学习者返回的注册ID。 |
| `body` | 主体 | JSON对象 | 必填项 | 未发布 | JSON正文如下所述。 响应字段列表不是写允许列表。 |

### 准备外部认证证明

**权限：** `learner:write`。 此PATCH将证明链接到学习者的&#x200B;**外部认证**&#x200B;注册。 它不能更改课程的进度、分数或注册实例。

1. 从学习者学习对象发现/详细信息中获取外部认证学习对象ID。 对于认证链，请在需要时先解决适用的版本。
2. 从`GET /enrollments?filter.loTypes=certification`获取实际注册ID。 使用返回的ID，而不仅仅是认证ID。
3. **管理员：**&#x200B;确认认证颁发者是外部的，并检查学习者的提交/审批状态。 先前提交的证明被拒绝时，可使用此工作流程替换，而不仅仅是因为学习者提供了另一个URL。
4. **开发人员：**&#x200B;完成支持的上传工作流程并保留其文件引用URL。 替换下面的示例注册ID和URL。 示例URL是占位符，而不是承诺将接受任意外部主机。

### 请求

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/enrollments/certification:2202_33002_48213
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**请求正文示例(JSON)**

```json
{
  "data": {
    "id": "certification:2202_33002_48213",
    "type": "learningObjectInstanceEnrollment",
    "attributes": {
      "url": "https://example.com/certificates/cloud-security-proof.pdf"
    }
  }
}
```

使用`attributes.url`进行证书证明；`submissionUrl`属于活动终结点。 `data.id`必须等于路径注册ID，并且`type`为`learningObjectInstanceEnrollment`。

### 接受的证明字段

| 字段 | JSON类型 | 使用 |
| --- | --- | --- |
| data.id | 字符串 | 返回的外部认证注册ID与路径相同 |
| data.type | 字符串 | learningObjectInstanceEnrollment |
| data.attributes.url | 字符串 | 受支持上传工作流程的文件引用URL |
| data.attributes.dateCompleted | 时间戳字符串，可选 | 遵循认证中允许的完成日期政策；如果提供了学习者完成日期，请使用ISO-8601 |

此证明工作流支持的文件扩展名为`pdf`、`doc`、`docx`、`png`、`jpeg`、`jpg`、`gif`、`mp4`和`mov`。 请保留支持的小写扩展名以及上传工作流的预期参考；不要追加跟踪文本或编辑签名信息。 URL不是文件字节。

### 响应和确认

```json
{
  "data": {
    "id": "certification:2202_33002_48213",
    "type": "learningObjectInstanceEnrollment",
    "attributes": {
      "url": "https://example.com/certificates/cloud-security-proof.pdf"
    }
  }
}
```

缩短的响应显示校样URL字段，而不是校样审批。 返回的URL可能是受保护的，或者表示方式与提交的引用不同。

1. 再次GET同一注册并检查其校样URL和返回的状态。
2. **管理员：**&#x200B;检查认证的学习者/提交记录和适用的审批工作流程。
3. 不要仅因为PATCH返回200或回显URL而将认证报告为已批准或已完成。
4. 省略或将`url`留空可能会使证明保持不变。 始终发送预期的非空参考并通过刷新阅读进行验证。

### 错误和检查

| 条件 | HTTP和诊断 | 有序故障排除 |
| --- | --- | --- |
| 路径/正文或学习者不匹配 | 400； BAD_REQUEST或USER_MISMATCH | &#x200B;1. 开发人员：使用当前的学习者注册，并使data.id等于路径ID。 2.开发人员：请勿使用根认证、学习对象或实例ID作为注册。 3.集成管理员：如果预期的学习者不同，请检查令牌用户上下文。 |
| 非外部认证或缺席注册 | 400； BAD_REQUEST | &#x200B;1. 开发人员：使用学习者列表中的现有认证注册。 2.管理员：在“认证”中确认外部颁发者和学习者分配。 3.开发人员：请勿向此证明端点发送课程、程序或工作辅助目标。 |
| 已提交证明 | 400； BAD_REQUEST；已提交认证证明 | &#x200B;1. 开发人员：GET注册并检查其现有证明/状态，然后再重复写入。 2.管理员：检查实际审核结果；在适用时，使用允许的拒绝提交工作流程。 3.开发人员：请勿通过盲试覆盖或复制待定/已批准的校样。 |
| 不支持的文件引用或无效的完成日期 | 400； BAD_REQUEST或INCORRECT_FIELD_VALUE | &#x200B;1. 开发人员：提供支持的上传文件参考和有效的ISO-8601日期。 2.管理员：确认认证完成日期政策（如需要学习者提供的日期）。 3.开发人员：任何作者/UI更改都不会修复格式错误的URL/日期输入；请更正后重试。 |

### 分页排序和包含

- **分页：**&#x200B;无。
- **排序：**&#x200B;未发布任何排序参数；请勿添加。
- **包含：**&#x200B;未在PATCH上发布。 更改后使用学习者注册详细信息和支持的关系。

### 常见请求检查

对于身份验证或权限错误，请使用[访问和令牌](#error-access)。 对于格式错误的ID、参数或JSON，请使用[请求格式](#error-format)。 对于包含或分页错误，请使用[包含和分页](#error-include)。 这些故障排除部分确定了开发人员以及适用的集成管理员、管理员或作者检查。 不要重试未更改的错误请求。

## 端点23

**DELETE/enrollments/{id}**

**目的：**&#x200B;取消注册当前学习者。

### 可用性和比率

| 上下文 | 可用性和OAuth授权 | 发布率 |
| --- | --- | --- |
| Prime 中的讲师 | `learner:write` | 10转/分钟 |
| 管理员 | 不支持此操作 | 不适用 |

**请求正文：**&#x200B;无。 此操作没有JSON请求正文。

### 参数

| 参数 | 位置 | 类型 | Prime 中的讲师 | 管理员 | 含义 |
| --- | --- | --- | --- | --- | --- |
| `id` | 路径 | 字符串 | 必填项 | 未发布 | GET/注册为当前学习者返回的注册ID。 |

### 取消注册已登录的学习者

**权限：** `learner:write`。 **正文：**&#x200B;无。 从当前学习者的注册列表/详细信息中获取确切的注册ID，并在删除之前确认目标实例。

1. **开发人员：**&#x200B;读取当前注册及其学习对象/实例链接。
2. **管理员/作者：**&#x200B;检查培训的学习者取消注册设置和任何实例取消注册截止日期。 可见的课程无法自动删除。
3. 查看当前状态。 在此工作流程中，已完成、已过期、已拒绝和即将过期的培训注册不是普通的学习者取消注册候选对象。
4. 让学习者确认预期的移除操作，然后发送一次DELETE。

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/enrollments/course:77341_88001_48213
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
HTTP/1.1 200 OK
```

成功的空主体是正常的。 当正文为空时，不需要204或尝试分析JSON。 此操作不会删除学习对象或用户帐户。

**课程中有多个注册。** 注册ID中的实例会选择删除的内容。 删除其他注册将保留小注册和其他额外注册。 如果在存在额外注册的情况下删除小注册，则会将其中一个升级到小注册。 使用`includeMultiInstanceEnrollments=true`再次列出学习者的注册，并替换您存储的ID。 请参阅[多注册](#multi-enrollment)。

### 确认结果

1. 阅读相关学习对象类型的学习者注册列表，并检查目标记录/状态和诊断。
2. 如果详细信息读取不再返回可用记录，则不需要一个通用缺失记录状态；需要时可使用列表和管理员的选定实例学习者视图。
3. 不要假定课程、计划、认证和工作辅助历史记录具有相同的删除语义。 具体而言，删除学习者工作辅助并不是管理员工作辅助删除工作流程。
4. 超时后，请在重复DELETE之前确认当前状态。

### 错误和检查

| 条件 | HTTP和诊断 | 有序故障排除 |
| --- | --- | --- |
| 所有者错误或注册ID格式不正确 | 400； USER_MISMATCH或输入诊断 | &#x200B;1. 开发人员：使用为登录学习者返回的完整注册ID。 2.集成管理员：如果授权了错误的学习者，请验证令牌上下文。 3.管理员/作者：请勿通过更改受众共享来绕过所有权。 |
| 不允许取消注册学习者，否则州阻止取消注册 | 400； BAD_REQUEST；不允许取消注册给定学习对象 | &#x200B;1. 开发人员：在尝试删除之前读取实际注册状态。 2.管理员/作者：检查培训取消注册设置和相关政策。 3.管理员：如果不允许删除学习者，请使用适当的授权管理工作流程；请勿绕过学习者API规则。 |
| 超过取消注册期限 | 400； BAD_REQUEST；超过取消注册的截止日期 | &#x200B;1. 开发人员：确认所选实例和当前注册上下文。 2.管理员/作者：检查该实例取消注册截止日期和批准的培训政策。 3.开发人员：不要改变日期，或者自动重试同一被拒绝的请求。 |
| 学习对象、实例或注册不可用 | 400； OBJECT_DOESNT_EXIST、BAD_REQUEST或DELETION_FAILED | &#x200B;1. 开发人员：重新发现当前学习者记录并检查特定响应。 2.管理员：确认学习者分配和所选实例。 3.作者/管理员：检查培训/实例的生命周期或更换。 |

### 分页排序和包含

- DELETE上的&#x200B;**分页：**&#x200B;无。
- **排序：**&#x200B;未发布任何排序参数；请勿添加。
- **包含：**&#x200B;未发布。 使用支持的学习者注册/学习对象读取进行确认；成功后无需包含任何图形。

### 常见请求检查

对于身份验证或权限错误，请使用[访问和令牌](#error-access)。 对于格式错误的ID、参数或JSON，请使用[请求格式](#error-format)。 对于包含或分页错误，请使用[包含和分页](#error-include)。 这些故障排除部分确定了开发人员以及适用的集成管理员、管理员或作者检查。 不要重试未更改的错误请求。

## 端点24

**POST/enrollments/{id}/l1Feedback**

**目的：**&#x200B;提交L1反馈。

### 可用性和比率

| 上下文 | 可用性和OAuth授权 | 发布率 |
| --- | --- | --- |
| Prime 中的讲师 | `learner:write` | 15转/分钟 |
| 管理员 | 不支持此操作 | 不适用 |

**请求正文：**&#x200B;需要JSON:API-style反馈对象，其中包含当前表单问题和分数。 请勿发送统一评分或注册进度对象。

### 参数

| 参数 | 位置 | 类型 | Prime 中的讲师 | 管理员 | 含义 |
| --- | --- | --- | --- | --- | --- |
| `id` | 路径 | 字符串 | 必填项 | 未发布 | GET/注册为当前学习者返回的注册ID。 |
| `body` | 主体 | JSON对象 | 必填项 | 未发布 | JSON正文如下所述。 响应字段列表不是写允许列表。 |

### 准备当前实例的答案

**权限：** `learner:write`。 **支持的学习对象类型：**&#x200B;课程和学习计划。 **目标：**&#x200B;当前学习者已完成的合格注册。

1. 从`GET /enrollments`或注册详细信息中获取注册ID和学习对象/实例链接。
2. 检索该实例的`GET /learningObjects/{loId}/instances/{loInstanceId}/l1Feedback`。
3. **管理员：**&#x200B;确认已启用反馈并分配了预期的表单。 对于学习计划中的课程，请查看适用的计划和课程实例反馈设置。
4. 学习者必须满足注册的完成/通过检查。 请勿仅因学习者可看到课程而提交表单。
5. 将示例注册ID、问题ID/类型、答案和分数替换为当前表单的支持值。 以下一个问题示例仅适用于匹配比例表；它不是通用调查表或评分公式。

### 请求

```http
POST https://learningmanager.adobe.com/primeapi/v2/enrollments/course:77341_88001_48213/l1Feedback
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**请求正文示例(JSON)**

```json
{
  "data": {
    "id": "course:77341_88001_48213",
    "type": "feedback",
    "attributes": {
      "questions": [
        {
          "answer": "8",
          "questionId": "1",
          "mandatory": true,
          "questionType": "scaleTen"
        }
      ],
      "score": 80
    }
  }
}
```

使`data.id`与路径注册保持一致。 使用`type=feedback`和所需的`attributes.questions`和`attributes.score`。 答案是此形状中的字符串。 使用每个问题的返回类型、强制和范围/文本设置；不要发明问题ID，或者假设每个表单使用一个十点问题。

`score`是反馈信息，而不是测验分数、星级评分或课程完成指示。 请勿在此处放置星级评定机构。

### 响应和确认

```http
HTTP/1.1 204 No Content
```

此操作返回204，不包含正文，尽管在引用中生成了200列表。 不需要反馈资源或注册JSON响应。

1. 将204视为已接受的提交响应，不允许重复发送相同的响应。
2. **管理员：**&#x200B;使用培训的L1反馈查看/报告，并根据需要选择所需实例以确认存储的响应。
3. 表单GET会检索表单信息，而不是单独的提交收据或返回学习者已保存答案的承诺。
4. 在不明确超时后，请先通过获批的学习者/管理员工作流程确认存储结果，然后再重复POST。

### 错误和检查

| 条件 | HTTP和诊断 | 有序故障排除 |
| --- | --- | --- |
| 注册属于其他学习者 | 401； UNAUTHORIZED_ACCESS | &#x200B;1. 开发人员：使用在当前学习者令牌下发现的注册。 2.集成管理员：如果目标学习者不同，则确认令牌用户上下文。 3.管理员/作者：目录设置不会覆盖反馈提交的所有权。 |
| 未注册、未完成或反馈不适用 | 400； BAD_REQUEST | &#x200B;1. 开发人员：读取注册状态、完成/通过和实例链接。 2.管理员：检查该课程/计划和所选实例下的学习者。 3.管理员：查看课程属于学习计划的计划/课程反馈规则。 |
| 反馈已禁用或表单不可用 | 400； BAD_REQUEST或OBJECT_DOESNT_EXIST | &#x200B;1. 开发人员：为同一实例再次GET当前表单。 2.管理员：在适用的反馈UI中启用/检查分配的实例反馈表单。 3.开发人员：从该表格重建答题正文；不要编造问题。 |
| 无效的回答或已经提供的反馈 | 400；输入/反馈诊断 | &#x200B;1. 开发人员：保留确切的答案，并将问题ID/类型、所需答案以及提供的分数与当前表单进行比较。 2.管理员：在重试之前检查实例存储的响应/表单。 3.开发人员：请勿更改正文中的必填标志，以规避配置的调查表。 |

### 分页排序和包含

- **分页：**&#x200B;无。
- **排序：**&#x200B;未发布任何排序参数；请勿添加。
- **包括：**&#x200B;提交时未发布。 单独检索当前窗体；成功的POST主体为空。

### 常见请求检查

对于身份验证或权限错误，请使用[访问和令牌](#error-access)。 对于格式错误的ID、参数或JSON，请使用[请求格式](#error-format)。 对于包含或分页错误，请使用[包含和分页](#error-include)。 这些故障排除部分确定了开发人员以及适用的集成管理员、管理员或作者检查。 不要重试未更改的错误请求。

## 端点25

**PATCH/enrollments/{id}/rate**

**目的：**&#x200B;提交星级评分。

### 可用性和比率

| 上下文 | 可用性和OAuth授权 | 发布率 |
| --- | --- | --- |
| Prime 中的讲师 | `learner:write` | 10转/分钟 |
| 管理员 | 不支持此操作 | 不适用 |

**请求正文：**&#x200B;需要整数评分为1到5的平面JSON对象。

### 参数

| 参数 | 位置 | 类型 | Prime 中的讲师 | 管理员 | 含义 |
| --- | --- | --- | --- | --- | --- |
| `id` | 路径 | 字符串 | 必填项 | 未发布 | GET/注册为当前学习者返回的注册ID。 |
| `body` | 主体 | JSON对象 | 必填项 | 未发布 | JSON正文如下所述。 响应字段列表不是写允许列表。 |

### 为课程或学习计划评分

**权限：** `learner:write`。 学习者必须拥有课程或学习计划的有效注册。 仅提交星级评分不要求完成。 **管理员**&#x200B;确认已为学习者体验启用相关评分设置。

从学习者注册列表/详细信息中获取注册ID。 在下方替换该属性，并选择1到5之间的整数。

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/enrollments/course:77341_88001_48213/rate
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**请求正文示例(JSON)**

```json
{
  "rating": 4
}
```

使用平面对象：无`data`、`attributes`或`type`包装器。 不支持在1到5范围之外使用小数值、字符串或值。 此操作不支持认证和工作辅助评级。

### 响应和确认

```json
{}
```

空对象可能是成功的结果。 如果返回`awardedPoints`，它将描述此操作中的点数；不要假定每个评级奖励点数或返回注册资源。

1. 检索学习者注册并在评分设置下返回时检查`attributes.rating`。
2. 如果应用程序显示平均值/计数；一个学习者评分和学习对象平均值不同，请单独阅读学习对象返回的总评分。
3. 学习者可以通过支持的工作流程提交更新的评分；如果不读取当前结果，请不要将多项更改作为超时重试策略发布。
4. **管理员：**&#x200B;在学习者UI未显示评分时，检查帐户评分设置。 请勿通过更改L1反馈设置来修复星级评定请求。

### 错误和检查

| 条件 | HTTP和诊断 | 有序故障排除 |
| --- | --- | --- |
| 学习对象类型错误、所有者或注册无效 | 400； INCORRECT_FIELD_VALUE或USER_MISMATCH | &#x200B;1. 开发人员：使用当前的学习者课程/计划注册ID，而不是学习对象ID或其他学习者记录。 2.管理员：如果缺少注册，请检查预期的学习者/实例分配。 3.集成管理员：如果授权学习者有误，请检查令牌用户上下文。 |
| 缺失、非整数或超出范围评分 | 400； INCORRECT_FIELD_VALUE或输入诊断 | &#x200B;1. 开发人员：发送包含1到5级整数评级的平面JSON对象。 2.开发人员：请勿发送null、带引号的编号、分数或L1分数正文。 3.管理员/作者：无UI更改可修复JSON形状或数字范围。 |
| 请求成功后未显示评级 | 演示或响应字段问题，不是自动请求失败 | &#x200B;1. 开发人员：读取注册并区分单个评级和学习对象聚合值。 2.管理员：检查帐户星级评分设置。 3.开发人员：不得要求赔偿点数或展示虚假总数。 |

### 分页排序和包含

- **分页：**&#x200B;无。
- **排序：**&#x200B;未发布任何排序参数；请勿添加。
- **包含：**&#x200B;未发布。 使用注册和学习对象GET检查个人和综合评分数据。

### 常见请求检查

对于身份验证或权限错误，请使用[访问和令牌](#error-access)。 对于格式错误的ID、参数或JSON，请使用[请求格式](#error-format)。 对于包含或分页错误，请使用[包含和分页](#error-include)。 这些故障排除部分确定了开发人员以及适用的集成管理员、管理员或作者检查。 不要重试未更改的错误请求。

## 端点26

**GET/enrollments/{id}/waitlistPosition**

**目的：**&#x200B;检索轮候表位置。

### 可用性和比率

| 上下文 | 可用性和OAuth授权 | 发布率 |
| --- | --- | --- |
| Prime 中的讲师 | `learner:read` | 15转/分钟 |
| 管理员 | 不支持此操作 | 不适用 |

**请求正文：**&#x200B;无。 此操作没有JSON请求正文。

### 参数

| 参数 | 位置 | 类型 | Prime 中的讲师 | 管理员 | 含义 |
| --- | --- | --- | --- | --- | --- |
| `id` | 路径 | 字符串 | 必填项 | 未发布 | GET/注册为当前学习者返回的注册ID。 |

### 请求课程注册职位

从`GET /enrollments`或详细信息中获取当前学习者的课程注册ID。 Inspect在显示课程轮候表时的状态；请勿替换课程或实例ID。

```http
GET https://learningmanager.adobe.com/primeapi/v2/enrollments/course:77341_88001_48213/waitlistPosition
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
HTTP/1.1 200 OK

2
```

正文是原始数字文本，而不是`data`、注册或JSON:API对象。 示例值具有说明性；不要从一个位置导出队列移动或保证注册时间。

### 将–1视为没有结果的查找

此工作流内的验证、所有权和查找失败可能会返回`-1`，HTTP为200。 不要将每个`-1`标记为未轮候、零等待用户或已确认的有效注册。 在确认正确的注册上下文之前，将其保持为不可用/无结论位置。

1. **开发人员：**&#x200B;再次检索学习者注册，确认调用方并比较学习对象/实例链接。
2. **管理员：**&#x200B;在轮候表结果需要调查时，检查&#x200B;**课程>所选课程>轮候表**&#x200B;和所选实例/学习者。
3. **管理员：**&#x200B;检查当前注册/等待状态和实例名额/轮候表配置。
4. **开发人员：**&#x200B;保留非确定性位置，使之不同于已确认的数值队列位置。 永远不要替换零或伪造的成功记录。

### 错误和检查

| 条件 | HTTP和诊断 | 有序故障排除 |
| --- | --- | --- |
| Raw -1或意外的空/非数字正文 | 200可能仍然没有结论；查找/验证可能会失败 | &#x200B;1. 开发人员：使用当前准确的学习者注册ID，并将正文解析为记录的数字结果。 2.管理员：在轮候表/学习者中检查学习者和选定的课程实例。 3.开发人员：当无法确认时显示不可用的位置；不要推断无轮候表。 |
| 身份验证失败 | 401或授权诊断 | &#x200B;1. 开发人员：确认令牌和区域主机。 2.集成管理员：检查学习者阅读权限和授权用户。 3.管理员/作者：无培训设置可修复无效或过期的令牌。 |

### 分页排序和包含

- **分页：**&#x200B;无；一个位置查找。
- **排序：**&#x200B;未发布任何排序参数；请勿添加。
- **包含：**&#x200B;未发布。 单独使用学习者注册详细信息了解注册状态和关系。

### 常见请求检查

对于身份验证或权限错误，请使用[访问和令牌](#error-access)。 对于格式错误的ID、参数或JSON，请使用[请求格式](#error-format)。 对于包含或分页错误，请使用[包含和分页](#error-include)。 这些故障排除部分确定了开发人员以及适用的集成管理员、管理员或作者检查。 不要重试未更改的错误请求。

## 端点27

**GET/users/{id}/enrollments**

**目的：**&#x200B;列出管理员选择的学习者的注册。

### 可用性和比率

| 上下文 | 可用性和OAuth授权 | 发布率 |
| --- | --- | --- |
| Prime 中的讲师 | 不支持此操作 | 不适用 |
| 管理员 | `admin:read` | 500 rph |

**请求正文：**&#x200B;无。 此操作没有JSON请求正文。

### 参数

| 参数 | 位置 | 类型 | Prime 中的讲师 | 管理员 | 含义 |
| --- | --- | --- | --- | --- | --- |
| `include` | 查询 | 字符串 | 未发布 | 可选 | 相关资源路径。 在此终结点和第5节中使用特定于角色的路径。 |
| `id` | 路径 | 字符串 | 未发布 | 必填项 | 根据授权GET/users结果确定目标学习者用户ID；而不是注册ID。 |
| `page[cursor]` | 查询 | 字符串 | 未发布 | 可选 | 前一个请求返回的继续。 忽略第一个请求；保留角色、筛选、排序并包括未更改的内容。 |
| `page[limit]` | 查询 | 整数 | 未发布 | 可选；默认`10` | 页面大小：默认值10；包含非空的最大值为10，不包含非空的最大值为100。 示例中使用10。 |
| `filter.loTypes` | 查询 | 逗号分隔的字符串 | 未发布 | 可选；默认`"course"`；允许： `course`、`learningProgram`、`jobAid`、`certification` | 根据学习对象的类型选择过滤器。 |
| `filter.states` | 查询 | 字符串 | 未发布 | 可选；允许： `active` | 选择“活动”以仅获取活动注册 |
| `sort` | 查询 | 字符串 | 未发布 | 可选；默认`"dateEnrolled"`；允许： `dateEnrolled`，`-dateEnrolled` | 选择要应用于结果的排序类型。 根据推荐分数排序仅适用于已启用PRL的学习对象 |

### 选择目标学习者

使用`admin:read`和授权的`GET /users`请求返回的用户ID。 目标用户ID不是课程、电子邮件地址或注册ID。 学习者令牌无法通过替换其自己的用户ID来访问此路径。

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments?filter.loTypes=course&page[limit]=10&sort=dateEnrolled
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": [
    {
      "id": "course:77341_88001_48213",
      "type": "learningObjectInstanceEnrollment",
      "attributes": {
        "state": "ENROLLED",
        "dateEnrolled": "2026-10-15T10:00:00.000Z",
        "progressPercent": 0
      },
      "relationships": {
        "learner": {
          "data": {
            "id": "48213",
            "type": "user"
          }
        },
        "learningObject": {
          "data": {
            "id": "course:77341",
            "type": "learningObject"
          }
        },
        "loInstance": {
          "data": {
            "id": "course:77341_88001",
            "type": "learningObjectInstance"
          }
        }
      }
    }
  ]
}
```

默认学习对象类型为`course`。 要请求其他支持的类型，请特意设置过滤器：

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments?filter.loTypes=course,learningProgram,certification,jobAid&page[limit]=10&sort=-dateEnrolled
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

管理员列表发布的查询过滤器数量少于学习者列表。 请勿将学习者截止日期/完成/层次结构控件复制到其中。 `filter.states=active`与活动课程注册有关；不要将其视为所有学习对象类型的自由形式泛型状态筛选器。

对于有多个注册的课程，普通管理员列表会返回主要注册信息。 这不是完整的多注册导出。 保留分配操作中的登记ID，并使用管理员登记详细信息端点检查特定的附加登记。

### 扩展相关学习

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments?filter.loTypes=course&page[limit]=10&sort=dateEnrolled&include=learningObject
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments?filter.loTypes=course&page[limit]=10&sort=dateEnrolled&include=learningObject,loInstance.badge
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

按类型和ID解析目标注册的`learningObject`和`loInstance`链接。 已配置的实例徽章无法证明目标学习者已获得该徽章；如需奖励，请查看实际的`learnerBadge`记录。

### 错误和检查

| 条件 | HTTP和诊断 | 有序故障排除 |
| --- | --- | --- |
| 身份验证或角色失败 | 401或授权诊断 | &#x200B;1. 开发人员：为此路径使用管理员上下文令牌。 2.集成管理员：检查应用程序中的管理员阅读权限和帐户区域。 3.管理员：确认集成已获得目标帐户的授权；作者无法更改OAuth授权。 |
| 筛选器、页面大小、光标或包含无效 | 400；输入、PAGE_LIMIT_OVER_MAX或模型路径诊断 | &#x200B;1. 开发人员：仅对includes使用管理员参数集和页大小10。 2.开发人员：更改目标学习者、过滤器或包含内容后，重新开始第一页。 3.管理员/作者：无培训设置修复无效的查询或关系名称。 |
| 结果中没有预期的注册 | 200；没有匹配的返回注册 | &#x200B;1. 开发人员：验证确切的目标用户、帐户、学习对象类型和返回的后续项。 2.管理员：检查目标学习者以及“学习者”下选定的培训/实例。 3.作者/管理员：检查生命周期和实际分配上下文；请勿从仅限课程的第一页得出学习者没有学习历史记录的结论。 |

### 分页排序和包含

- **分页：**&#x200B;光标。 首先省略页面[光标]，并在继续时保留相同的目标学习者、学习对象种类、过滤器、排序和包含。
- **排序：** dateEnrolled默认注册或 — dateEnrolled。 学习者到期日期不是此处发布的排序。
- **包括：仅限**&#x200B;管理员。 首先使用learningObject，然后使用loInstance.badge。 使用准确的注册链接，而不是学习对象默认实例。

### 常见请求检查

对于身份验证或权限错误，请使用[访问和令牌](#error-access)。 对于格式错误的ID、参数或JSON，请使用[请求格式](#error-format)。 对于包含或分页错误，请使用[包含和分页](#error-include)。 这些故障排除部分确定了开发人员以及适用的集成管理员、管理员或作者检查。 不要重试未更改的错误请求。

## 端点28

**POST/users/{id}/enrollments**

**目的：**&#x200B;将学习者注册为管理员。

### 可用性和比率

| 上下文 | 可用性和OAuth授权 | 发布率 |
| --- | --- | --- |
| Prime 中的讲师 | 不支持此操作 | 不适用 |
| 管理员 | `admin:write` | 未发布每个操作的速率 |

**请求正文：** **无正文。** 在查询参数中提供路径和loId、loInstanceId的目标用户以及深思熟虑的课程多注册选择。

### 参数

| 参数 | 位置 | 类型 | Prime 中的讲师 | 管理员 | 含义 |
| --- | --- | --- | --- | --- | --- |
| `id` | 路径 | 字符串 | 未发布 | 必填项 | 根据授权GET/users结果确定目标学习者用户ID；而不是注册ID。 |
| `loId` | 查询 | 字符串 | 未发布 | 必填项 | GET/learningObjects中的公共学习对象ID。 请参阅以下支持的学习对象类型和先决条件。 |
| `loInstanceId` | 查询 | 字符串 | 未发布 | 必填项 | 包含=instances的学习对象详细信息中的实例ID。 选择同一学习对象的实例。 |
| `allowMultiEnrollment` | 查询 | 布尔值 | 未发布 | 可选；默认`false` | 课程多注册选项；忽略时默认为false。 明确包括它。 它不会覆盖课程或帐户策略。 |

### 准备管理员分配

**权限：** `admin:write`。 **正文：**&#x200B;无。 此选项仅供查询使用，学习计划灵活多变时亦适用；请勿在此处发送学习者的`enroll`选择映射。

1. 从授权管理员用户发现中获取目标用户ID。
2. 使用管理员学习对象/详细信息请求获取学习对象ID及其实例ID。 选择预期培训和实例，而不是注册ID或猜测的默认值。
3. **管理员：**&#x200B;检查目标学习者、分配策略、预期实例、截止日期和容量。 **作者**&#x200B;确认已发布的内容和相关先决条件/模块配置。
4. 在新分配之前检查现有登记。
5. 为课程明确选择`allowMultiEnrollment`。 尽管引用将字段标记为必填，但将其省略时，其缺省值为false。 它不会覆盖帐户/课程策略，也不是每个学习对象类型的一般规则。 若要为已在其他实例中具有主注册的学习者在第二个实例中添加注册，请发送`allowMultiEnrollment=true`；默认的`false`请求被拒绝。 请参阅[多注册](#multi-enrollment)。

### 请求：无正文

更换所有三个ID。 让尸体空着。

```http
POST https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments?loId=course:77341&loInstanceId=course:77341_88001&allowMultiEnrollment=false
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### 说明性回复

```json
{
  "data": {
    "id": "course:77341_88001_48213",
    "type": "learningObjectInstanceEnrollment",
    "attributes": {
      "state": "ENROLLED",
      "dateEnrolled": "2026-10-15T10:00:00.000Z",
      "progressPercent": 0
    },
    "relationships": {
      "learner": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "learningObject": {
        "data": {
          "id": "course:77341",
          "type": "learningObject"
        }
      },
      "loInstance": {
        "data": {
          "id": "course:77341_88001",
          "type": "learningObjectInstance"
        }
      }
    }
  }
}
```

可以返回有效的现有课程注册。 仅HTTP 200不能证明已创建新分配、发生了新的多注册或重置了学习者进度。 保留实际返回的注册ID。

### 确认结果

1. 使用目标用户读取`GET /users/{id}/enrollments/{enrollmentId}`并返回注册ID。
2. Inspect `state`、`learningObject`和`loInstance`。 普通管理员列表返回主课程注册；使用其保留的注册ID和详细信息端点来比较其他分配。
3. **管理员：**&#x200B;验证学习者和在培训的“学习者”页面下选定的实例。
4. 超时后，请在重复POST之前阅读。 将操作日志与假设（200表示新创建）分开。

### 错误和检查

| 条件 | HTTP和诊断 | 有序故障排除 |
| --- | --- | --- |
| 目标用户、学习对象或实例值错误 | 400；输入/注册诊断 | &#x200B;1. 开发人员：重新发现管理员帐户中的所有ID并使用同一学习对象的实例。 2.管理员：检查预期的学习者和培训/实例分配。 3.作者：当所选培训不可用时，确认内容/生命周期。 |
| 注册策略、实例状态或容量块分配 | 400；具体注册诊断 | &#x200B;1. 开发人员：保留并阅读完整的整理后的回复。 2.管理员：检查实例、学习者、席位/截止日期设置和分配策略。 3.作者/管理员：在更正请求之前，确认发布的内容和适用的先决条件。 |
| 未创建其他注册 | 400； CREATION_FAILED和`errorId` ERROR_LEARNER_ALREADY_ENROLLED、ERROR_CRS_DOESNT_SUPPORT_ME或ERROR_LEARNER_ENROLLED_IN_ANOTHER_INSTANCE | &#x200B;1. 开发人员：读取`errorId`和`source.info`，然后列出目标用户的注册。 2.开发人员：仅当需要额外注册时，才发送`allowMultiEnrollment=true`；默认值为`false`。 3.管理员/作者：检查课程和帐户的多重注册设置以及小学注册的状态。 请参阅[多注册错误](#multi-enrollment-errors)。 |
| 结果不明确或重复分配 | 返回的注册可能已存在 | &#x200B;1. 开发人员：在其他POST之前GET/列出目标用户注册。 2.管理员：确认预期实例以及是否为该课程配置了多个注册。 3.开发人员：不要仅从成功状态推断出新的分配或进度重置。 |

### 分页排序和包含

- POST上的&#x200B;**分页：**&#x200B;无。 使用返回的注册ID确认其他分配；普通管理员列表不是完整的多注册清单。
- **排序：**&#x200B;未发布任何排序参数；请勿添加。
- **包括：**&#x200B;创建时未发布。 然后，通过管理员详细信息端点读取返回的注册。

### 常见请求检查

对于身份验证或权限错误，请使用[访问和令牌](#error-access)。 对于格式错误的ID、参数或JSON，请使用[请求格式](#error-format)。 对于包含或分页错误，请使用[包含和分页](#error-include)。 这些故障排除部分确定了开发人员以及适用的集成管理员、管理员或作者检查。 不要重试未更改的错误请求。

## 端点29

**GET/users/{id}/enrollments/{enrollmentId}**

**目的：**&#x200B;检索管理员选择的注册。

### 可用性和比率

| 上下文 | 可用性和OAuth授权 | 发布率 |
| --- | --- | --- |
| Prime 中的讲师 | 不支持此操作 | 不适用 |
| 管理员 | `admin:read` | 500 rph |

**请求正文：**&#x200B;无。 此操作没有JSON请求正文。

### 参数

| 参数 | 位置 | 类型 | Prime 中的讲师 | 管理员 | 含义 |
| --- | --- | --- | --- | --- | --- |
| `include` | 查询 | 字符串 | 未发布 | 可选 | 相关资源路径。 在此终结点和第5节中使用特定于角色的路径。 |
| `id` | 路径 | 字符串 | 未发布 | 必填项 | 根据授权GET/users结果确定目标学习者用户ID；而不是注册ID。 |
| `enrollmentId` | 路径 | 字符串 | 未发布 | 必填项 | 返回的注册ID。 对于管理员路径，必须在URL中标识目标学习者。 |

### 检索目标学习者的注册

使用授权管理员用户搜索中的用户ID以及该用户的注册列表返回的注册ID。 确保用户和注册所有者一致。 资源ID无权跨帐户读取。

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments/course:77341_88001_48213
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "course:77341_88001_48213",
    "type": "learningObjectInstanceEnrollment",
    "attributes": {
      "state": "ENROLLED",
      "dateEnrolled": "2026-10-15T10:00:00.000Z",
      "progressPercent": 0
    },
    "relationships": {
      "learner": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "learningObject": {
        "data": {
          "id": "course:77341",
          "type": "learningObject"
        }
      },
      "loInstance": {
        "data": {
          "id": "course:77341_88001",
          "type": "learningObjectInstance"
        }
      }
    }
  }
}
```

响应是`learningObjectInstanceEnrollment`，不是LO或实例定义。 读取实际分配的`learningObject`和`loInstance`链接、状态、日期和适用字段。 请勿替换管理员令牌所有者的注册或学习对象的默认实例。

### 展开分配的实例

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments/course:77341_88001_48213?include=loInstance
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments/course:77341_88001_48213?include=learningObject,loInstance.badge
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

将`data.relationships.loInstance.data`解析为其包含的`learningObjectInstance`记录。 按照`badge`进行配置，而不是获取凭据。 模型的已发布相关字段描述了可用的资源形状；数据可用性仍遵循特定的注册和帐户权限。

### 错误和检查

| 条件 | HTTP和诊断 | 有序故障排除 |
| --- | --- | --- |
| USER_MISMATCH诊断 | 400；返回时USER_MISMATCH | &#x200B;1. 开发人员：使用其注册列表返回注册ID的用户ID。 2.管理员：检查该学习者和选定的培训/实例，而不是令牌所有者。 3.开发人员：保持路径和所有者一致；不要使用不匹配作为发现机制。 |
| 标识符错误、数据缺失或不可用 | 400输入诊断，或者没有可用的资源数据 | &#x200B;1. 开发人员：从目标用户注册列表开始并保留返回的ID。 2.管理员：确认当前分配和实例/生命周期。 3.开发人员：检查状态、数据和诊断，而不是要求通用404或伪造空注册。 |
| 包含无效或包含过多深度 | 400；模型路径诊断 | &#x200B;1. 开发人员：首先从loInstance开始，然后根据需要扩展到loInstance.badge。 2.开发人员：使用关系名称，每个路径最多使用七段。 3.管理员/作者：仅在路径有效后检查相关徽章/实例配置。 |

### 分页排序和包含

- **分页：**&#x200B;无；单次注册。
- **排序：**&#x200B;未发布任何排序参数；请勿添加。
- **包括：仅限**&#x200B;管理员。 依次显示清理读取、loInstance和loInstance.badge。 请使用目标注册关系，而不是一般的学习者主注册。

### 常见请求检查

对于身份验证或权限错误，请使用[访问和令牌](#error-access)。 对于格式错误的ID、参数或JSON，请使用[请求格式](#error-format)。 对于包含或分页错误，请使用[包含和分页](#error-include)。 这些故障排除部分确定了开发人员以及适用的集成管理员、管理员或作者检查。 不要重试未更改的错误请求。

## 端点30

**PATCH/users/{id}/enrollments/{enrollmentId}**

**目的：**&#x200B;更新课程内容访问结束日期。

### 可用性和比率

| 上下文 | 可用性和OAuth授权 | 发布率 |
| --- | --- | --- |
| Prime 中的讲师 | 不支持此操作 | 不适用 |
| 管理员 | `admin:write` | 未发布每个操作的速率 |

**请求正文：**&#x200B;必需的JSON:API-style课程注册对象，这些对象具有匹配的data.id和attributes.lastAccessDate。

### 参数

| 参数 | 位置 | 类型 | Prime 中的讲师 | 管理员 | 含义 |
| --- | --- | --- | --- | --- | --- |
| `id` | 路径 | 字符串 | 未发布 | 必填项 | 根据授权GET/users结果确定目标学习者用户ID；而不是注册ID。 |
| `enrollmentId` | 路径 | 字符串 | 未发布 | 必填项 | 返回的注册ID。 对于管理员路径，必须在URL中标识目标学习者。 |
| `body` | 主体 | JSON对象 | 未发布 | 必填项 | JSON正文如下所述。 响应字段列表不是写允许列表。 |

### 仅更新课程内容访问结束日期

**权限：** `admin:write`。 **支持的学习对象类型：**&#x200B;课程。 公共字段`lastAccessDate`是&#x200B;**内容访问结束日期**，而不是学习者上次的活动时间。 此操作不是常规进度、分数、状态、截止日期或实例切换PATCH。

1. 从管理员用户发现中获取目标用户ID，并从该用户的注册列表/详细信息中获取课程注册ID。
2. 阅读当前注册并验证其课程和实例。
3. **管理员：**&#x200B;确认该学习者/课程实例已批准的内容访问期限。 **作者**&#x200B;未更改应用程序授权或使用此API绕过策略。
4. 替换用户/注册ID和示例时间戳。 保持`data.id`与路径注册ID完全相同。
5. 使用不晚于`2038-01-19T03:14:07.000Z`的有效ISO-8601时间戳。 发送前先在本地验证日期。

### 请求

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments/course:77341_88001_48213
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**请求正文示例(JSON)**

```json
{
  "data": {
    "id": "course:77341_88001_48213",
    "type": "learningObjectInstanceEnrollment",
    "attributes": {
      "lastAccessDate": "2027-01-31T23:59:59.000Z"
    }
  }
}
```

不要添加`progressPercent`、`score`、`hasPassed`、`state`、`completionDeadline`或其他需要进度更新的字段。 其他解析域不会仅因出现在GET或宽泛模型样本中而变为可写。

### 响应和确认

```json
{
  "data": {
    "id": "course:77341_88001_48213",
    "type": "learningObjectInstanceEnrollment",
    "attributes": {
      "state": "ENROLLED",
      "lastAccessDate": "2027-01-31T23:59:59.000Z"
    },
    "relationships": {
      "learner": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "learningObject": {
        "data": {
          "id": "course:77341",
          "type": "learningObject"
        }
      },
      "loInstance": {
        "data": {
          "id": "course:77341_88001",
          "type": "learningObjectInstance"
        }
      }
    }
  }
}
```

1. PATCH后GET管理员选择的相同注册。
2. 将返回的`attributes.lastAccessDate`与预期访问结束日期进行比较。
3. 确认目标用户/课程/实例链接仍然是预期的分配。 不要将写入解释为完成、评分或实例切换。
4. **管理员：**&#x200B;在生成的访问行为需要调查时，检查学习者分配/内容访问策略。

### 错误和检查

| 条件 | HTTP和诊断 | 有序故障排除 |
| --- | --- | --- |
| 正文/ID/日期缺失或格式不正确 | 400；字段/输入诊断；lastAccessDate在适用时不能留空 | &#x200B;1. 开发人员：发送data.id、正确的注册类型和非空的ISO-8601 lastAccessDate。 2.开发人员：使正文和路径ID相等并保留目标用户。 3.管理员/作者：无UI更改可修复格式错误的JSON或缺失的日期。 |
| 访问日期超出支持的范围 | 400； BAD_REQUEST；检查lastAccessDate。 | &#x200B;1. 开发人员：使用2038-01-19T03:14:07.000Z或之前的有效时间戳。 2.管理员：同意预期的允许访问期，而不是替换任意的远期值。 3.开发人员：在更正请求后读取字段。 |
| 非课程注册 | 400； BAD_REQUEST；此处不允许更新learningProgram、认证和jobAid注册 | &#x200B;1. 开发人员：确认目标注册中的学习对象类型。 2.管理员：请对该培训类型使用相应的受支持产品工作流程。 3.开发人员：请勿更改前缀，或者为其他学习对象类型重复使用课程示例。 |
| 目标用户与注册所有者不匹配 | 400； USER_MISMATCH | &#x200B;1. 开发人员：通过预期用户列表/详细信息检索注册。 2.管理员：确认学习者分配。 3.开发人员：在重试之前保持URL用户、注册ID和正文ID一致。 |

### 分页排序和包含

- **分页：**&#x200B;无。
- **排序：**&#x200B;未发布任何排序参数；请勿添加。
- **包含：**&#x200B;未在PATCH上发布。 使用管理员注册GET验证访问结束日期。

### 常见请求检查

对于身份验证或权限错误，请使用[访问和令牌](#error-access)。 对于格式错误的ID、参数或JSON，请使用[请求格式](#error-format)。 对于包含或分页错误，请使用[包含和分页](#error-include)。 这些故障排除部分确定了开发人员以及适用的集成管理员、管理员或作者检查。 不要重试未更改的错误请求。

## 端点31

**DELETE/users/{id}/enrollments/{enrollmentId}**

**目的：**&#x200B;取消将学习者注册为管理员。

### 可用性和比率

| 上下文 | 可用性和OAuth授权 | 发布率 |
| --- | --- | --- |
| Prime 中的讲师 | 不支持此操作 | 不适用 |
| 管理员 | `admin:write` | 未发布每个操作的速率 |

**请求正文：**&#x200B;无。 此操作没有JSON请求正文。

### 参数

| 参数 | 位置 | 类型 | Prime 中的讲师 | 管理员 | 含义 |
| --- | --- | --- | --- | --- | --- |
| `id` | 路径 | 字符串 | 未发布 | 必填项 | 根据授权GET/users结果确定目标学习者用户ID；而不是注册ID。 |
| `enrollmentId` | 路径 | 字符串 | 未发布 | 必填项 | 返回的注册ID。 对于管理员路径，必须在URL中标识目标学习者。 |

### 删除管理员选择的注册

**权限：** `admin:write`。 **正文：**&#x200B;无。 从授权管理员发现中获取用户和注册ID；在删除之前确认它们的关系。

1. 阅读目标注册及其课程/计划/认证、所选实例和当前状态。
2. **管理员：**&#x200B;确认已批准的移除请求，以及培训的学习者页面下的目标学习者。
3. 仅针对受支持的培训注册发送此DELETE。 此操作拒绝管理员工作辅助取消注册。
4. 保留目标用户/注册的记录，并在决定是否重复超时请求之前阅读结果。

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments/course:77341_88001_48213
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
HTTP/1.1 200 OK
```

请求或成功响应时无需JSON正文。 不要仅仅因为另一个ALMDELETE使用它就假定为204。 此操作不会删除学习者帐户或培训定义。

### 确认结果

1. 读取/列出用户的相关学习对象类型的注册，并检查返回的状态/数据和诊断。
2. **管理员：**&#x200B;检查所选培训的学习者页面和预期实例。
3. 以不同方式处理丢失的细节、历史数据和一次失败的读取；每种培训类型不需要一种通用的丢失记录状态。
4. 其他地方的“学习者工作辅助移除”操作并不证明管理员令牌可以在此处移除工作辅助。

### 错误和检查

| 条件 | HTTP和诊断 | 有序故障排除 |
| --- | --- | --- |
| 目标用户/注册不匹配 | 400； USER_MISMATCH | &#x200B;1. 开发人员：通过该目标用户列表获取注册并保持路径用户一致。 2.管理员：检查预期的学习者分配，而不是集成令牌所有者。 3.开发人员：更正其他DELETE之前的标识符。 |
| 工作辅助目标 | 400； BAD_REQUEST；管理员工作辅助取消注册被拒绝 | &#x200B;1. 开发人员：不向此管理员操作发送jobAid注册。 2.管理员：使用相关的支持工作辅助产品工作流；请勿删除内容以模拟取消注册。 3.开发人员：请勿将学习者工作辅助语义复制到管理员。 |
| 注册或策略阻止删除 | 400；特定取消注册/输入诊断 | &#x200B;1. 开发人员：保留完整的已整理响应并读取当前目标分配。 2.管理员：检查学习者、培训实例和已批准的删除策略。 3.作者/管理员：确认培训/实例被替换或停用时的生命周期；请勿盲目重试。 |

### 分页排序和包含

- DELETE上的&#x200B;**分页：**&#x200B;无。
- **排序：**&#x200B;未发布任何排序参数；请勿添加。
- **包含：**&#x200B;未发布。 使用支持的管理员注册读取进行确认；不需要包含响应图形。

### 常见请求检查

对于身份验证或权限错误，请使用[访问和令牌](#error-access)。 对于格式错误的ID、参数或JSON，请使用[请求格式](#error-format)。 对于包含或分页错误，请使用[包含和分页](#error-include)。 这些故障排除部分确定了开发人员以及适用的集成管理员、管理员或作者检查。 不要重试未更改的错误请求。

## 多注册

课程可让一个学习者同时注册多个实例。 本节介绍了本指南中这些注册在操作中的行为方式。 仅适用于课程。 学习计划、认证和工作辅助不会产生额外注册。

### 条款和设置

| 术语 | 含义 |
| --- | --- |
| 小学 | 学习者首次注册了课程。 学习者每个课程至多有一个小注册。 默认的学习者和管理员注册列表会返回此列表，而学习对象上的仅学习者`enrollment`关系会指向此列表。 |
| 其他注册 | 同一课程的不同实例中的注册，在存在主注册时创建。 它具有自己的注册ID。 |
| `multienrollmentEnabled` | 学习者学习对象中的课程布尔值为（仅限课程）。 此时会显示课程是否允许学习者多次注册。 帐户资源有一个与帐户级别设置同名的字段。 |
| `allowMultiEnrollment` | `POST /enrollments`（学习者）和`POST /users/{id}/enrollments`（管理员）上的查询参数。 如果学习者已在其他实例中拥有主注册，系统会要求服务创建额外注册。 |
| `includeMultiInstanceEnrollments` | 学习者`GET /enrollments`列表中的查询参数。 这样会将学习者的其他注册信息添加到响应中。 |

每个注册都有自己的ID。 对于一个学习者和课程，主注册可以是`course:77341_88001_48213`，也可以是附加注册`course:77341_88002_48213`。 将注册ID视为不透明：将API返回的ID与其实例一起存储，并且不要从课程、实例和用户构建一个ID。

多注册具有帐户级别设置和作者或管理员配置的每课程&#x200B;**多注册**&#x200B;设置。 创建附加注册将检查课程设置。 读取和取消注册其他注册也取决于帐户设置，因此请保持启用两项设置，同时学习者保留其他注册。

### 创建其他注册

仅当所有条件都成立时，才会创建附加注册：

1. 学习者已拥有小注册，并且处于请求注册以外的其他实例中。
2. 主注册有效。 如果请求正在等待审批或某个席位，或者处于无效状态，则请求将失败，并显示`ERROR_LEARNER_ENROLLED_IN_ANOTHER_INSTANCE`。
3. 课程允许多注册（`multienrollmentEnabled`是`true`）。
4. 请求会要求提供它。 默认情况下，学习者操作会执行此操作，因为`allowMultiEnrollment`默认为`true`。 管理员操作不会，因为其`allowMultiEnrollment`默认为`false`。
5. 学习者尚未在请求的实例中进行注册。
6. 新注册将立即生效。 将学习者置于轮候表或审批状态的请求将被拒绝，而不是创建额外注册。 例程规则（如截止日期、登记窗口和能力）也可以拒绝请求。

`allowMultiEnrollment`仅适用于课程，对于其他学习对象类型则会忽略。 学习者参数未列在该学习者角色的Swagger API引用中，但`POST /enrollments`接受它。 当您的应用程序不得创建额外注册时，请对学习者操作发送`allowMultiEnrollment=false`：对于已在其他实例中拥有主注册的学习者，请求会被拒绝。

### 按情况显示结果

此表描述了一个实例(`loInstanceId`)的课程注册请求。 学习者和管理员操作遵循相同的规则；它们仅在默认值`allowMultiEnrollment`中有所不同。

| 学习者课程注册 | `allowMultiEnrollment` | 结果 |
| --- | --- | --- |
| 无 | 任何 | 根据常规实例规则，将注册创建为主注册。 |
| 所请求实例中的注册（处于任何状态的小级或附加） | 任何 | 现有注册的成功响应。 不会创建、切换或重置任何内容。 读取`state`和`loInstance`。 |
| 另一个实例中的活动小注册，并且该课程允许多个注册 | `true` | 如果请求的实例立即处于活动状态，则会在请求的实例中创建额外注册。 |
| 小册子注册另外一个，课程允许多个注册 | `false` | HTTP 400， `Creation failed. Check inputs.`， `errorId` `ERROR_LEARNER_ALREADY_ENROLLED`。 |
| 小学注册仅限其他情况，课程不允许多次注册 | 任何 | HTTP 400， `Creation failed. Check inputs.`， `errorId` `ERROR_CRS_DOESNT_SUPPORT_ME`。 |
| 另一个非活动实例中的小注册，并且该课程允许多个注册 | `true` | HTTP 400， `Creation failed. Check inputs.`， `errorId` `ERROR_LEARNER_ENROLLED_IN_ANOTHER_INSTANCE`。 |

**学习者示例。** 学习者已拥有主注册`course:77341_88001_48213`。 将两个ID替换为您帐户中的值。

```http
POST https://learningmanager.adobe.com/primeapi/v2/enrollments?loId=course:77341&loInstanceId=course:77341_88002&allowMultiEnrollment=true
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "course:77341_88002_48213",
    "type": "learningObjectInstanceEnrollment",
    "attributes": {
      "state": "ENROLLED",
      "dateEnrolled": "2026-10-15T10:30:00.000Z",
      "progressPercent": 0
    },
    "relationships": {
      "learner": {
        "data": {
          "id": "48213",
          "type": "user"
        }
      },
      "learningObject": {
        "data": {
          "id": "course:77341",
          "type": "learningObject"
        }
      },
      "loInstance": {
        "data": {
          "id": "course:77341_88002",
          "type": "learningObjectInstance"
        }
      }
    }
  }
}
```

响应的形状与任何注册形状相同。 其他实例的新ID可确认已创建额外注册。 您已保留的ID表示请求返回了该实例的现有注册。

**管理员示例。** 响应具有相同的形状。 管理员操作需要`allowMultiEnrollment=true`才能创建其他注册。

```http
POST https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments?loId=course:77341&loInstanceId=course:77341_88002&allowMultiEnrollment=true
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### 多注册错误

这些创建失败使用HTTP 400和标题`Creation failed. Check inputs.`。 在`errorId`和`source.info`上匹配，因为每次创建失败时标题都相同。

| 条件 | `errorId` | `source.info` | 原因和解决方法 |
| --- | --- | --- | --- |
| 该课程不允许多次注册 | `ERROR_CRS_DOESNT_SUPPORT_ME` | `Course doesn't support Multi enrollments` | 学习者已在其他实例中注册了主注册，但该课程只允许注册一次。 此检查在读取`allowMultiEnrollment`之前运行，因此`true`没有帮助。 使用`PATCH /enrollments`切换实例，或询问作者或管理员课程是否应允许多重注册。 |
| 请求已选择退出附加注册 | `ERROR_LEARNER_ALREADY_ENROLLED` | `Learner is already enrolled into this instance` | 此课程允许多个注册，但`allowMultiEnrollment`是`false`。 省略参数时，管理员操作使用`false`。 如果打算额外注册，请发送`allowMultiEnrollment=true`。 使用`errorId`来识别这种情况：消息文本名为“此实例”，但现有注册在另一个实例中。 |
| 主注册无效 | `ERROR_LEARNER_ENROLLED_IN_ANOTHER_INSTANCE` | `Learner is already enrolled into another instance` | 本课程允许多个注册并且请求注册，但主注册正在等待批准、等待批准或者未激活。 管理员会检查主注册的状态。 |
| 其他注册不会立即生效，或另一个注册规则失败 | 未返回 | `Given (Course, Learning Path OR Certification) is not available for enrollment.` | 例如，请求的实例需要获得批准或需要轮候表位置。 管理员或作者会检查实例的注册类型、容量和截止日期。 |

其他注册规则（例如已关闭的注册窗口或已超过截止日期）将相同的标题与自己的`errorId`和`source.info`一起使用。

```json
{
  "title": "Creation failed. Check inputs.",
  "errorId": "ERROR_CRS_DOESNT_SUPPORT_ME",
  "source": {
    "info": "Course doesn't support Multi enrollments"
  }
}
```

### 读取其他注册

| 操作 | 小学 | 其他注册 |
| --- | --- | --- |
| 学习者`GET /enrollments` | 已返回 | 仅在`includeMultiInstanceEnrollments=true`和`filter.loTypes`包含`course`时返回。 提供`ids`时，参数无效。 |
| 学习者`GET /enrollments/{id}` | 通过其ID返回 | 由其自己的ID返回 |
| 学习对象（学习者）上的`enrollment`关系 | 指向它 | 不包括 |
| 管理员`GET /users/{id}/enrollments` | 已返回 | 未返回 |
| 管理员`GET /users/{id}/enrollments/{enrollmentId}` | 通过其ID返回 | 由其自己的ID返回 |

### 切换、取消注册和其他操作

**切换实例(`PATCH /enrollments`)。** 切换按钮可移动学习者的&#x200B;**小学**&#x200B;注册。 该API仅使用`enrollmentId`中的实例来拒绝其目标是同一实例的请求，然后请求Learning Manager切换该课程中学习者的主注册。 `enrollmentId`中的实例不选择移动哪些注册，因此发送其他注册的ID将切换主注册，而不是其他注册。 使用主注册的ID作为源。 API引用没有将其他注册移动到其他实例的操作。

**取消注册（`DELETE /enrollments/{id}`和`DELETE /users/{id}/enrollments/{enrollmentId}`）。** 注册ID中的实例会选择要删除的注册。

- 删除其他注册将仅删除该注册。 小学注册和任何其他额外注册保持不变。
- 如果在学习者拥有额外注册的情况下删除主注册，则不会在未完成主注册的情况下离开课程：系统会进行一次额外注册。 删除主注册后，将学习者的注册列为`includeMultiInstanceEnrollments=true`，并替换您存储的主注册和其他ID。
- 普通取消注册规则适用于您删除的注册，如培训的学习者取消注册设置和实例的取消注册截止日期。

**xAPI.** 当学习者在课程中有多个注册时，请发送包含每个xAPI语句的`courseInstanceId`扩展，以便Learning Manager可以将模块结果应用于预期实例。 xAPI开发人员指南介绍了如何选择实例。

### 建议的方法

1. 使用`GET /learningObjects/{id}?include=instances`阅读课程。 确认`multienrollmentEnabled`为`true`，并选择学习者无注册的实例。
2. 将学习者的注册列为`filter.loTypes=course&includeMultiInstanceEnrollments=true`。 确认主注册处于活动状态，并且没有返回的`loInstance`是所选实例。
3. 发送注册请求。 不依赖默认值：在两项操作中显式设置`allowMultiEnrollment`。
4. 将返回的注册ID与其实例一起存储。 请将其与在将其视为新之前已持有的ID进行比较。
5. 按其自己的ID读取每个注册并确认`state`和`loInstance`。
6. 在切换或取消注册主注册后，再次列出注册并刷新每个存储的ID。

## 排除错误

将HTTP状态与实际响应字段结合使用。 不要假设有一个错误封套，或者将每个HTTP 200都视为完全成功的资源。 本指南中的诊断名称标识了错误类别；它们不是保证每个名称都出现在`code`属性中的承诺。

### 阅读回复

错误可能包含顶级`title`和`source.info`，可选为`code`、`errorId`或`errors`。 某些资源响应包含元数据警告/错误。 网关或传输响应可以为空或非JSON。 保留状态和经过整理的响应以供诊断，而不假定缺少字段表示没有错误。

**缩短的缺少对象示例；HTTP状态400：**

```json
{
  "code": "OBJECT_DOESNT_EXIST",
  "title": "Object doesn't exist",
  "source": {
    "info": "course:77341"
  }
}
```

**缩短页限制示例；HTTP状态400：**

```json
{
  "title": "Page limit exceeded",
  "source": {
    "info": "10"
  }
}
```

这些示例有意省略特定于请求的诊断。 切勿共享来自错误的访问令牌、签名URL、个人记录或内部诊断详细信息。

<a id="error-access"></a>

### 访问和令牌

**适用于：** HTTP 401、`UNAUTHORIZED_ACCESS`和权限失败；对于返回的403，请遵循相同的权限调查。

1. **开发人员：**&#x200B;确认区域主机和格式正确的`Authorization: Bearer <access-token>`标头。 为预期的应用程序/帐户/用户使用有效的令牌。 切勿将令牌粘贴到支持消息中。
2. **开发人员：**&#x200B;将确切的方法/路径与其学习者/管理员表进行比较。 并非每个学习者端点都接受管理令牌，并且角色选择器不会更改令牌权限。
3. **集成管理员：**&#x200B;打开&#x200B;**应用程序**，检查已注册应用程序的学习者/管理员读/写授权和授权帐户上下文，并使用支持的授权流获得所需的访问权限。
4. **管理员：**&#x200B;在令牌有效但应用程序正在错误的上下文中使用时，确认预期的目标帐户/用户。
5. **作者：**&#x200B;内容编辑无法修复过期的令牌、缺少持有者标头、授予错误或令牌标识错误。 首先更正授权；仅在身份验证成功后调查内容访问。

<a id="error-format"></a>

### 请求格式

**适用于：** HTTP 400输入错误；`BAD_REQUEST`、`MISSING_PARAM`、`UNEXPECTED_PARAM`、`PARAM_NOT_AS_EXPECTED`、`INCORRECT_FIELD_KEY`、`INCORRECT_FIELD_VALUE`、`FIELD_TYPE_INCORRECT`、`DATA_OBJECT_MISSING`、缺少字段/意外诊断或正文标题无效。

1. **开发人员：**&#x200B;将方法/路径、所需值和正文形状与端点示例进行比较。 GET/query-array值以逗号分隔； JSON-body数组是实际的数组。 保持文字虚线查询正文键平坦。
2. **开发人员：**&#x200B;从第6节获取ID，保留其类型/前缀/大小写并对每个路径/查询值进行编码。 请勿交换学习对象、实例、注册、模块、内容资源或等级ID。
3. **开发人员：**&#x200B;对于JSON:API-style正文，请保持`data.type`正确，并使正文ID等于路径ID。 对于平面评分或`enroll`地图，不要添加JSON:API包装器。
4. **开发人员：**&#x200B;使用列出的允许值和正确的JSON类型。 在操作需要显式值（如提交URL或评级）时，避免使用null或忽略的值。
5. **管理员/作者：**&#x200B;无UI设置可修复格式错误的JSON、不支持的查询语法或错误的数字范围。 仅当请求使用必须存在于帐户中的正确格式值（如目录、城市、标签或作者）时，才要求他们检查配置的值。
6. 在重试之前更正输入。 请勿重复提交相同的400请求。

<a id="error-include"></a>

### 包括和寻呼

**适用于：** `MODEL_PATH_DOESNT_EXIST` （模型路径不存在）、`TOO_LONG_MODEL_PATH` （模型路径过长）、`PAGE_LIMIT_OVER_MAX` （超出页面限制）、无法访问路径`BAD_REQUEST`、无效的排序/分页诊断。

1. **开发人员：**&#x200B;确认操作和角色发布包含。 从一个干净的呼叫开始，然后从其模型中创建一个一级关系。
2. **开发人员：**&#x200B;仅使用关系名称。 从包含路径中删除`data`、`included`、`attributes`和属性名称；将每个点线路径保留在七个段内。
3. **开发人员：**&#x200B;将页面大小10用于展开的列表和冲突会话分页。 包含100条记录的no-include列表不允许包含100条或100条显式ID。
4. **开发人员：**&#x200B;从学习对象或实例详细信息而不是学习对象列表/查询请求模块/内容路径。 继续游标序列时，保持请求正文、筛选、排序和包含不变。
5. **开发人员：**&#x200B;仅使用角色的已发布的排序令牌。 对于学习者学习对象到期/注册日期排序，请提供所需的学习者状态子集。 请勿使用管理员`dueDate`作为实际订购。
6. **管理员/作者：**&#x200B;仅在有效路径没有关联数据时检查实例/模块/徽章/技能配置。 UI编辑无法修复拼写错误或路径过深或页面大小过大的问题。

### 资源缺少可见性或用户不匹配

**适用于：** `OBJECT_DOESNT_EXIST`、`USER_MISMATCH`、缺失/不可用的资源或省略了预期记录的成功列表。

1. **开发人员：**&#x200B;在同一帐户/区域/角色中重新发现该项目。 对于自行操作，请使用为登录学习者返回的ID。 对于管理员路径，请从所选目标用户的列表中获取注册信息并保持路径所有者一致。
2. **开发人员：**&#x200B;检查延续和筛选条件。 仅含课程的首页不是完整的学习者历史记录，直接ID查找也不是不受限制的跨帐户搜索。
3. **管理员：**&#x200B;检查学习者帐户/组、启用的目录、目录内容/共享和所选实例分配。
4. **作者/管理员：**&#x200B;检查发布/生命周期、已弃用/已替换实例以及预期的父/子关系。
5. 不要从学习者的不可见或遗漏推断出全局删除。 缺失/不可见对象通常使用HTTP 400；某些工作流返回空数据或部分数据。 保持未解决的结果与已确认的空关系不同。

### 创建或更新注册

**适用于：** `PAYLOAD_NOT_APPLICABLE`、`INVALID_PAYLOAD`、`CREATION_FAILED`、不受支持的更新诊断、每个课程的依赖性错误或特定的注册策略失败。

1. **开发人员：**&#x200B;选择正确的路径和正文系列：学习者仅查询注册、灵活计划`enroll`地图、课程切换、校样提交或管理员访问日期PATCH。
2. **开发人员：**&#x200B;在另一个写入之前检查当前注册和每个课程`errors`返回的任何内容。 返回的现有课程注册不是新分配的证明。
3. **管理员：**&#x200B;检查注册类型、批准/等待状态、学习者受众、名额、截止日期和所选实例。
4. **作者/管理员：**&#x200B;检查发布、先决条件、灵活程序课程/映射、课程实例切换设置和自适应配置（如适用）。
5. 对于报告的HTTP 424灵活程序故障，请调节每个受影响的课程和程序注册。 不要假定有或无行为，或盲目重复每个作业。
6. **开发人员：**&#x200B;更正后，读取生成的注册ID、状态和学习对象/实例链接。 请勿将整个响应用作可写有效负载。

### 多注册

**适用于具有`errorId` `ERROR_CRS_DOESNT_SUPPORT_ME`、`ERROR_LEARNER_ALREADY_ENROLLED`或`ERROR_LEARNER_ENROLLED_IN_ANOTHER_INSTANCE`的** `CREATION_FAILED`；返回您不期望的注册的注册请求；默认列表中缺少的额外注册。

1. **开发人员：**&#x200B;首先阅读`errorId`和`source.info`。 每个创建失败的标题都相同。 在[多注册错误](#multi-enrollment-errors)中列出了案例。
2. **开发人员：**&#x200B;将学习者的课程注册情况列为`includeMultiInstanceEnrollments=true`，并将每个返回的课程`loInstance`与请求的实例进行比较。 返回您已保留的ID表示学习者已注册该实例，且未创建新注册。
3. **管理员/作者：**&#x200B;检查课程的&#x200B;**多个注册**&#x200B;设置和帐户设置，以及学习者的主注册状态。 正在等待或等待审批的主注册会阻止其他注册。
4. **开发人员：**&#x200B;不使用其他`allowMultiEnrollment`值重试，除非额外注册是预期的业务结果。 仅使用`PATCH /enrollments`移动主注册。
5. 如果`GET /enrollments`中缺少其他注册，请添加`includeMultiInstanceEnrollments=true` （包含`course`的`filter.loTypes`）或使用自己的注册ID读取它。 管理员列表不返回其他注册。

### 取消注册

**适用于：** `DELETION_FAILED`、取消注册策略/截止日期错误、错误的所有者或管理员工作辅助限制。

1. **开发人员：**&#x200B;确认目标学习者/DELETE并在Enrollment之前读取其实际状态和所选实例。
2. **管理员/作者：**&#x200B;检查学习者取消注册权限和实例截止日期。 学习者已完成/已过期/已拒绝/即将过期培训状态不是普通的自行取消注册候选人。
3. **管理员：**&#x200B;当学习者删除被拒绝时，仅使用批准的支持管理员删除工作流程。 管理员工作辅助取消注册被此系列拒绝。
4. **开发人员：**&#x200B;在超时后，在重复DELETE之前读取/列出目标。 成功的空主体是正常的；不要将空主体转变为失败的JSON错误。

### 反馈和评分

1. **开发人员：**&#x200B;将L1反馈与星级评分区分开来。 反馈使用当前表单的问题和分数；评分使用从1到5的统一整数`rating`。
2. **开发人员：**&#x200B;确认学习者拥有注册。 L1提交要求适用的“已完成/通过”状态；评分不限于此API独有的已完成学习。
3. **管理员：**&#x200B;对于L1错误，请在&#x200B;**反馈表单/学习者反馈**&#x200B;或现有的&#x200B;**设置>反馈** UI中，检查分配给确切实例的表单、启用状态和适用的程序/课程设置。
4. **管理员：**&#x200B;要检查星级评分设置，而不是L1反馈配置。
5. **开发人员：**&#x200B;检索当前表单并使用实际问题ID/类型。 请勿编辑必填标志来规避配置的表单。 如果可能已存储反馈，请在重复记录之前确认记录。
6. 在本地更正格式错误的JSON/类型。 没有作者UI编辑修复了分数评分、错误的正文包装或无效的持有者令牌。

### 活动或认证证明

1. **开发人员：**&#x200B;确认操作：活动使用模块`submissionUrl`；外部认证使用注册`url`。 两者都链接文件引用而不是上载字节。
2. **开发人员：**&#x200B;通过支持的发现链获取模块/注册ID，并使用支持的上载工作流的URL。 匹配正文和路径ID。
3. **作者：**&#x200B;有关活动，请检查已启用提交的模块/会话配置和开始时间。 **管理员**&#x200B;会检查学习者的选定实例注册。
4. **管理员：**&#x200B;有关证明，请检查外部认证颁发者、学习者注册、当前证明/审阅状态和完成日期策略。 请勿仅通过发送其他URL来替换提交的证明。
5. **开发人员：**&#x200B;使用支持的证明扩展和有效日期（如果提供）。 缺少的校样URL可能会保持数据不变，而突出显示的URL不是批准证明。 再次阅读记录。

### 自适应完成刷新

1. **开发人员：**&#x200B;验证课程或学习计划类型、返回的学习对象/实例对以及当前的学习者注册。 有意使用这种变异。
2. **管理员/作者：**&#x200B;确认自适应内容和适用的强制学习配置；普通内容不可替代。
3. 对于`ERROR_NOT_ENROLLED`，确认实际分配。 对于`ERROR_NOT_COMPLETED`，检查当前已完成状态。 对于`ERROR_NOT_ELIGIBLE_FOR_ROLLBACK`，请停止重试，并与管理员/作者一起检查适用的完成要求。
4. **开发人员：**&#x200B;读取公共响应的`errorId`、标题和信息，而不是期望`code`中的上游名称。 这些公共故障类别使用HTTP 400。
5. 成功后，重新阅读注册/进度并刷新学习者视图。 不要将200个空位视为新的已完成奖项或无害的阅读。

### 轮候表或容量结果

1. **开发人员：**&#x200B;将数字轮候表位置与摘要计数或保留区分开来。 `-1`可以是无结论/失败的查找，即使使用HTTP 200也是如此。
2. **开发人员：**&#x200B;确认确切的当前学习者注册和所选实例。
3. **管理员：**&#x200B;检查课程&#x200B;**轮候表**&#x200B;和&#x200B;**学习者**&#x200B;查看次数、学习者等待状态和实例名额/轮候表设置。
4. 保持不可用的位置/容量数据不同于零冲突或无冲突。 在作出注册决定之前重新阅读；阅读内容不保留位置。

### 限制和临时故障

1. **开发人员：**&#x200B;读取HTTP状态和`Retry-After`（如果提供）。 按终结点的已发布单位计步；每小时为500 rph，而不是每分钟。
2. 减少并发性、绑定读取重试和在抖动中使用增加的延迟。 不要变换读取成功的空列表失败。
3. 在超时或临时失败后重试更改之前，请检查是否已发生更改。
4. **集成管理员：**&#x200B;确认应用程序和操作访问要求。 如果问题是特定于帐户的，则&#x200B;**管理员**&#x200B;会确认帐户上下文；作者内容编辑不是限制补救措施。
5. 联系Adobe支持团队，了解正确格式请求继续失败时整理的方法/路径、状态、相关ID和错误信息。 请勿包含令牌、签名URL或个人响应记录。

## 重要使用说明

### 推荐的集成选项

- **以页面大小10开始。** 在需要时，仅提出支持的无包含列表；保持ID批限制和预览的单独例外不同。
- **发现一次，谨慎展开。** 对列表视图使用列表数据，对模块、内容和技能关系使用选定的学习对象详细信息。 当相应的列表/包含提供所需数据时，避免每个列表卡都有一个详细请求。
- **保留键入的标识符注册表。** 将帐户/区域、资源类型和返回的ID存储在一起。 不能将注册实例替换为学习对象默认实例，并且内容资源ID不是模块ID。
- **保持学习者和管理员工作流程分开。** 请勿转发管理令牌下的任意用户ID，或将管理员视为学习者可见性测试。
- **使用最小写入体。** 复制终结点的请求示例，而不是完整的资源模型。 即使响应模型相同，可写字段也因操作而异。
- **保留更新的注册ID。** 课程切换可以返回新的目标注册ID。 可用于以后的评分、反馈和详细请求。
- **保持主要注册和其他注册分开。** 将每个注册ID与其实例一起存储。 切换移动主注册，取消注册主注册可以升级其他注册。 执行任一操作后再次列出注册。 请参阅[多注册](#multi-enrollment)。
- **读回更改。** 200/201/204的空响应是有效的成功表单；通过支持的跟进来验证状态，而不是解析不存在的正文或假定新的分配。
- **使错误和空结果保持不同。** 错误的成员值、空的推荐列表、省略的预览记录、未解析的包含和失败的请求具有不同的含义。
- **遵循实际配置。** 可见性、注册资格、先决条件、名额、付费访问、会话定时、提交权限和完成情况都是单独的决定。
- **将自适应完成刷新视为变异。** 它可能会更改完成/进度。 切勿仅为了刷新屏幕而按轮询计划运行它。
- **使用新扫描进行同步。** 返回的游标不是持久的检查点。 按类型/ID消除重复，在扫描中保留请求上下文，并为下一次运行启动新序列。
- **最小化个人数据和URL。** 相关的学习者/徽章/提交记录可能很敏感，并且启动/下载URL可能包含授权。 在应用程序的相应受信任端保留令牌和管理访问权限。

### 仔细解释公共字段

| 字段或关系 | 正确解释 |
| --- | --- |
| localizedMetadata[].name | 本地化的学习对象名称；不是根名称属性或保证第一语言匹配 |
| 注册 | 学习者对于学习对象进行了小注册；并非每个多注册或管理员名册 |
| 实例 | 可用的相关实例ID；不确认当前学习者注册 |
| isBookmaked | 返回的个人学习对象书签状态；不是注册或播放器主题书签 |
| lastAccessDate | 管理员PATCH中的课程内容访问结束日期；不是最近一次活动 |
| hasPassed和completed/dateCompleted | 不同的通过/完成字段；检查实际资源和配置的条件 |
| 评级 | 取决于模型的单个注册评级或学习对象评级结构；而不是L1分数 |
| url | 关于注册的外部认证证明参考；不是一般课程启动字段 |
| submissionurl | 活动模块提交引用；不是审批或上传的字节 |
| 徽章与learnerBadge | 已配置的定义与已获得的用户徽章记录 |
| 目录 | LO属性；不是要包含的名为catalogs的关系 |
| prequisiteConstraints | 完全相同的公共拼写；请勿以静默方式重命名API密钥 |

### 将确认与更改分开

在发送操作之前，存储预期操作和目标。 然后，使用授权GET/列表读取资源的实际状态。 当写入操作返回现有注册、空正文、回显提交值或每个课程的结果时，这一点尤为重要。 不要使盲写重试您的确认机制。

## 构建常见工作流程

### 学习者发现和详细信息页面

1. 如果体验涉及目录，请通过`GET /catalogs`获取学习者可见的目录ID。
2. 将`GET /learningObjects`或只读POST查询与深思熟虑的学习对象类型、过滤器、页面大小和排序结合使用。
3. 从`data[].attributes.localizedMetadata`中读取显示字段。 保留每个公用学习对象ID及其`loType`。
4. 使用`GET /learningObjects/{id}`打开选定的学习对象，无需先包含，然后添加`instances`、`skills.skillLevel.skill`和其他所需的关系。
5. 对于模块/内容，请使用学习对象详细信息`instances.loResources.resources`或实例详细信息`loResources.resources`。 按类型和ID解析每个链接。
6. 将注册/容量/付费访问显示为单独的决策，而不是发现的结果。

### 学习计划和组成实例

1. 使用`filter.loTypes=learningProgram`发现程序；在需要时特意加入增强程序。
2. 读取程序的`subLOs`和实例关系。 使用实际返回的课程ID和适用的`subLoInstances`映射，而不是每个课程的假定默认实例。
3. 在提供会话选择之前，请先阅读选定的课程/实例。
4. 若要灵活选择计划，请使用学习者注册/更新流程，其中含平面`enroll`映射和真实的所选课程实例ID。
5. 在撰写完本课程后，检查计划、受影响的课程注册情况以及每门课程产生的任何结果。 选择失败后，向管理员/作者确认课程/映射。

### 自助注册和进度

1. 发现当前学习者的学习对象和实例；使用正确的学习对象类型阅读现有注册。
2. 检查配置的注册类型、实例计时/容量、前提条件和适用的付费/自适应访问。
3. 使用`loId`和`loInstanceId`POST学习者注册；普通课程/认证/工作辅助注册没有正文。
4. 存储返回的注册ID并检查其状态。 等待或审批不是立即有效注册。
5. 在需要模块结果时检索包含`include=loInstance,loResourceGrades.loResource`的注册。
6. 将进度与其返回的模块/资源上下文匹配；不要从已配置的徽章或书签派生出来。

### 切换课程实例

1. 阅读当前学习者课程注册和可用课程实例。
2. 与作者/管理员确认实例切换配置，并为同一课程选择其他未停用的实例。
3. 仅使用一个课程到目标实例的映射来PATCH`/enrollments?enrollmentId=...`。
4. 保存返回的目标注册ID并再次读取以确认其实例链接和进度。
5. 请勿通过删除并重新创建注册来模拟切换。

### 在课程的第二个实例中注册学习者

1. 使用`GET /learningObjects/{id}?include=instances`阅读课程。 确认`multienrollmentEnabled`为`true`，并选择学习者无注册的实例。
2. 将学习者的注册列为`filter.loTypes=course&includeMultiInstanceEnrollments=true`。 确认主注册处于活动状态，并且没有返回的`loInstance`是所选实例。
3. 显式设置了`allowMultiEnrollment`的发送注册请求：学习者`POST /enrollments`或管理员为`allowMultiEnrollment=true`。`POST /users/{id}/enrollments`
4. 将返回的注册ID与其实例一起存储。 返回您已持有的ID表示学习者已注册该实例。
5. 通过各自的ID读取主注册和其他注册，并确认每个`loInstance`。
6. 仅使用`PATCH /enrollments`移动主注册。 在切换或取消注册主注册后，再次列出注册并刷新存储的ID。

### 提交活动或外部证明

1. 确定操作是针对模块还是针对外部认证注册。
2. 从学习对象/实例详细信息中获取模块ID，或从学习者注册发现中获取外部认证注册ID。
3. 完成受支持的上传工作流程，并使用其返回的文件引用。
4. 使用`submissionUrl`PATCH活动，或使用`url`验证注册，同时保留正确的资源类型和匹配的正文/路径ID。
5. 再次阅读目标。 提交内容未获批准、通过状态或认证完成。
6. 作者检查活动/会话配置；管理员检查学习者分配或认证/证明审阅策略。 无UI更改会修复格式错误的JSON或令牌错误。

### 收集反馈并评分

1. 阅读当前的学习者注册信息并确定正确的课程/计划实例。
2. 在确认适用的完成/通过状态和反馈可用性后，检索该实例的L1表单。
3. 根据返回的问题ID/类型和支持的设置构建答案；将反馈JSON发送到注册反馈端点。
4. 手柄204空置，不需要资源。 必要时，可使用管理员反馈视图/报告确认存储的响应。
5. 单独处理星级评分：有效的课程/计划注册可以发送从1到5的统一整数评分。 请单独阅读单个评级和学习对象汇总信息。

### 管理员注册管理

1. 通过管理员读取发现授权的目标用户、学习对象和预期实例。
2. 在分配其他学习对象类型之前，请列出用户故意学习对象种类和延续性。
3. 使用显式课程POST选项注册仅查询分配，且没有JSON正文。
4. 读取具有相同目标用户的返回注册并确认状态和实例。
5. 批准后，仅PATCH课程的`lastAccessDate`访问结束日期；请勿包含任意进度或状态字段。
6. 对于已批准的删除，请DELETE支持的课程/计划/认证注册，并通过“读取”/“管理学习者”视图检查结果。 不要发送管理员工作辅助目标。

### 刷新符合条件的自适应完成

1. 使用学习者学习对象/实例和注册读取来识别预期的自适应内容和完成的注册。
2. 向管理员/作者确认适用的配置。 资格由操作检查；仅完成不能保证成功。
3. 让学习者确认进度更改操作，然后POST`refreshCompletion`，不显示正文。
4. 根据需要处理200个空注册和重新阅读注册/进度，包括受影响的相关学习。
5. 不要将此操作作为读取刷新、通用完成命令或在资格拒绝之后自动重试循环运行。

### 定期授权库存

1. 为每个具有预期角色和显式学习对象类型的运行启动新的学习对象列表序列。
2. 在该序列中保持筛选器、排序和页面大小不变。 对于POST查询，请在每页上保留其正文。
3. 遵循连续性，拒绝重复游标循环，并按帐户/类型/ID协调记录。
4. 使失败页面、成功的空白页面和忽略/不可见的资源保持不同。 不要以静默方式将错误转换为删除操作。
5. 不要将结束光标存储为持久的下一次运行检查点，或者声明创建日期过滤器提供了完整的更改/删除源。

## 准备启动

在连接生产学习数据之前，请使用您自己的测试帐户和配置进行这些检查。 分别测试学习者和管理员上下文。

| 检查 | 所有者 | 预计的准备或确认 |
| --- | --- | --- |
| 区域和最小权限 | 集成管理员/开发人员 | 已注册的应用程序、正确的OAuth授权和指定的区域主机；在客户端可见的日志中没有机密 |
| 受众和内容 | 管理员/作者 | 发布内容、已启用/共享目录、正确的学习者组和预期的实例 |
| 标识符处理 | 开发人员 | ID来自发现表；正文/路径ID匹配；源和目标实例/注册ID保持不同 |
| 默认过滤器 | 开发人员 | 明确测试仅课程默认类型和预期学习对象类型/增强程序选项 |
| 分页 | 开发人员 | 在不更改请求上下文的情况下完成多个页；保留POST正文；停止重复的游标；以后每次重新扫描时重新开始 |
| 限制并包括 | 开发人员 | 起始页10；测试有效的第一个/较深的include；处理超大的批处理/路径而不进行静默式回退 |
| 学习者/管理员差异 | 开发人员/集成管理员 | 未使用不支持的角色路径；管理员响应并不表示学习者访问权限或个人注册 |
| 登记结果 | 管理员/开发人员 | 现有、已注册、等待/批准和选定实例结果将通过实际返回状态处理 |
| 实例切换 | 作者/管理员/开发人员 | 支持的课程配置、不同的有效目标、保留返回的目标注册ID、检查进度 |
| 多注册 | 作者/管理员/开发人员 | 课程和帐户多注册设置、主注册和其他注册的单独存储ID，以及持有两个注册的学习者的测试创建、切换和取消注册 |
| 活动提交 | 作者/管理员/开发人员 | 正确的模块/会话、自己的注册、提交权限、支持的上传文件参考和跟进阅读 |
| 外部校样 | 管理员/开发人员 | 外部颁发者，正确的学习者注册，允许的审阅状态/日期策略，校样URL无需批准即可读回 |
| 反馈和评分 | 管理员/开发人员 | 当前实例形式、反馈的完成/通过、正确的答案形状和单独的平面星级评定请求 |
| 清空成功 | 开发人员 | 书签201、反馈204、活动/刷新200和取消注册空正文不会触发JSON分析器失败 |
| 自适应完成刷新 | 管理员/作者/开发人员 | 自适应内容和预期资格工作流程；有意确认；更改进度读回 |
| 诊断和重试 | 开发人员 | HTTP状态加上实际错误字段、元数据警告、限制延迟以及无盲写重试 |
| 隐私 | 集成管理员/管理员/开发人员 | 批准的数据收集/共享和整理的令牌、签名的URL、用户记录、提交和反馈 |

### 更改生产之前

1. 确定确切的学习者、培训、实例和操作，包括任何内容访问日期或选定的目标实例。
2. 通过相应角色的GET/列表确认业务批准和当前记录。
3. 仅发送一次终结点支持的正文/查询字段。
4. 读回结果并记录实际生成的状态/ID。
5. 停止并调查错误请求、资格拒绝或部分依赖结果；不要仅为了成功处理失败的请求而扩大权限或更改内容配置。

## 常见问题解答

**管理员令牌是否可以调用每个学习者操作？**
数字 管理员访问权限不是超集。 使用可用性表可以获得准确的方法/路径和正确的OAuth授权。 API引用角色选择器不会修改令牌。

**此系列是否创建或编辑课程定义？**
它不提供常规的LO-Authoring CRUD界面。 `POST /learningObjects/query`是读取的，注册/提交/反馈写入具有其特定目的。 使用支持的创作/产品工作流进行内容配置。

**为什么我的第一个列表中缺少学习路径？**
学习对象列表和查询默认为`course`。 显式请求`learningProgram`并在需要增强程序时设置`filter.ignoreEnhancedLP=false`。 受众/发布规则仍然适用。

**学习对象名称在哪里？**
阅读`attributes.localizedMetadata[].name`以了解所需的区域设置。 它不是平面学习对象`attributes.name`字段，区域设置排序不能保证第一个条目与学习者的语言匹配。

**如何获取课程实例模块或注册ID？**
使用第6节中的标识符表。 具有`include=instances`个供应实例的学习对象详细信息；为模块添加`instances.loResources`。 学习者或管理员注册列出提供的注册ID。 请勿拆分或构造ID。

**为什么include不返回完整对象？**
检查操作/角色支持的包括、路径使用关系以及每个链接是否由类型和ID匹配。 缺少链接或未解析的包含数据不会自动证明不存在任何对象。 帐户可见性和配置仍然适用。

**我是否可以使用学习对象列表展开每个模块？**
对`loResources`路径使用详细信息/实例请求。 从所选学习对象开始并展开`instances.loResources.resources`，而不是依赖列表/查询上的受限模块路径。

**真正的成员资格或推荐结果是否保证注册？**
数字 目录成员资格、可见性、资格、容量、先决条件、付费访问和实际注册是分开的。 阅读内容不会保留席位或完成学习。

**哪个PATCH切换实例？**
为支持的课程/灵活程序工作流使用带有平面`enroll`映射的`PATCH /enrollments?enrollmentId=...`。 `PATCH /enrollments/{id}`是外部认证证明。 管理员注册PATCH仅更改课程内容访问结束日期。

**如何为学习者注册同一课程的第二个实例？**
使用其他实例的ID发送相同的注册请求。 课程和帐户必须允许多重注册，且学习者的小注册必须处于活动状态。 学习者操作默认创建额外注册；管理员操作需要`allowMultiEnrollment=true`。 请参阅[多注册](#multi-enrollment)。

**为什么注册请求返回了注册，但没有出现任何新内容？**
如果学习者已在请求的实例（任何状态的主要或其他实例）中进行了注册，则API会返回该注册，而不是返回错误。 将返回的ID和`state`与您已经持有的注册进行比较。

**当学习者拥有多个注册时，切换会移动哪个注册？**
小学。 `enrollmentId`中的实例未选择要移动的注册，本指南中的任何操作均未移动其他注册。 请参阅[多注册](#multi-enrollment)。

**在管理员PATCH中，lastAccessDate表示什么？**
这是内容访问结束日期，而不是学习者的最后一次活动。 使用受支持的时间戳绑定并读取回字段。 它不会更新进度、等级或完成状态。

**反馈和评分是否相同？**
数字 L1反馈使用当前表单的问题/分数和适用的完成/通过检查，返回204为空。 评级使用从1到5的固定整数来表示有效的课程/计划注册，并且可能会返回空的对象或奖励点数。

**链接文件URL是否批准提交或认证？**
数字 活动/证明端点链接支持的文件引用。 审阅/批准和完成是分开进行的。 阅读目标并使用适用的管理员/作者工作流程；突出显示的URL或200状态不是批准证明。

**为什么在成功更改后没有JSON？**
多个操作有意返回空的成功主体。 书签使用201、反馈使用204和活动提交/刷新使用200。 按照终结点的确认读取操作，而不是需要JSON资源。

**轮候表位置–1表示什么？**
在学习者注册和轮候表确认之前，将其视为非决定性/不可用。 验证和查找失败也会在HTTP 200中生成–1。 这不是一个可靠的通用非等待结果。

**能否刷新任何已完成的课程以重新计算进度？**
数字 完成更新是符合条件的自适应课程/学习计划的学习者变体。 它检查注册、完成和资格，并且可以回滚已完成状态。 它不是无害的缓存读取。

**光标能否作为我的增量同步检查点？**
数字 仅将其用于继续相同的请求序列。 启动新扫描以便以后运行；不要将其视为稳定的快照、持久的检查点或删除源。

**我可以重复使用示例ID和URL吗？**
数字 它们都是虚构的。 通过列出的端点发现真正的帐户ID，完成相关的受支持上传工作流程，并使用您自己批准的记录测试更改。

## 其他资源

### API引用

- [美国Swagger API参考](https://learningmanager.adobe.com/docs/primeapi/v2/)
- [欧盟Swagger API参考](https://learningmanagereu.adobe.com/docs/primeapi/v2/)
- [亚太地区Swagger API参考](https://learningmanagerapac.adobe.com/docs/primeapi/v2/)
- [法国Swagger API参考](https://learningmanagerfr.adobe.com/docs/primeapi/v2/)
- [应用程序开发人员手册](https://experienceleague.adobe.com/zh-hans/docs/learning-manager/using/integration/developer-manual)

使用帐户分配的区域主机处理授权和API请求。 在参考中选择所需角色，并查阅确切的操作、模型和允许的值，然后再添加新工作流。

### 产品设置和学习者体验

- [创建、修改和发布课程](https://experienceleague.adobe.com/zh-hans/docs/learning-manager/using/authors/courses)
- [创建课程实例、注册学习者并配置反馈](https://experienceleague.adobe.com/zh-hans/docs/learning-manager/using/admin/courses)
- [创建和管理认证](https://experienceleague.adobe.com/zh-hans/docs/learning-manager/using/admin/certifications)
- [管理目录和共享](https://experienceleague.adobe.com/zh-hans/docs/learning-manager/using/admin/catalogs)
- [学习者课程、实例切换和评分](https://experienceleague.adobe.com/zh-hans/docs/learning-manager/using/learner/courses)
- [配置可重复使用的L1反馈表单](https://experienceleague.adobe.com/zh-hans/docs/learning-manager/using/admin/l1-feedback-form)

这些产品页面描述了UI设置和支持的体验。 它们不会向API操作添加方法、授权、可写字段或请求参数。 将本指南的端点规则和特定于角色的请求规则与应用程序连接时，使用这些体验。
