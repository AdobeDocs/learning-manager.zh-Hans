---
title: Adobe Learning Manager用户API — 开发人员指南
description: 将学习者配置文件、注册、成就、技能、通知和奖励与您的应用程序相关联。
product: Adobe Learning Manager
api_version: primeapi/v2
api_tag: user
endpoint_count: 34
http_methods:
  - GET
  - POST
  - PATCH
  - DELETE
source-git-commit: ec9f7b8592f2b85937b45ed504c2c1465c9f8977
workflow-type: tm+mt
source-wordcount: '32405'
ht-degree: 2%
---

# Adobe Learning Manager用户API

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

使用Adobe Learning Manager User API连接您的人员和学习工作流程。 构建个性化的学习者体验，自动执行受支持的用户和注册任务，并将成就、技能、通知和奖励带入您的应用程序。

本指南介绍了34种用户API操作，包括学习者和管理员访问权限、请求示例、相关信息、设置要求和疑难解答。 使用终结点权限表为每个任务选择正确的访问权限。

**开始之前：**&#x200B;注册您的应用程序并获取具有所需权限的访问令牌。 在搭配学习者数据使用用户更改、注册、进度重置、级别和点事务之前，在测试帐户中测试这些更改。

[打开您的帐户区域的Swagger API引用](#test-in-the-swagger-api-reference)。

## 目录

1. [范围和资源图](#scope-and-resource-map)
2. [快速参考和角色列表](#quick-reference-and-role-matrix)
3. [管理员、作者和集成设置依赖项](#admin-author-and-integration-setup-dependencies)
4. [身份验证、区域、隐私和写入安全](#authentication-regions-privacy-and-write-safety)
5. [惯例、有效载荷系列、分页和限制](#conventions-payload-families-pagination-and-limits)
6. [资源字段和关系引用](#resource-field-and-relationship-reference)
7. [终结点1：GET/用户](#endpoint-1)
8. [终结点2：GET/userGroups/{userGroupId}/users](#endpoint-2)
9. [终结点3：GET/用户](#endpoint-3)
10. [终结点4：POST/用户](#endpoint-4)
11. [终结点5： /users/{email}/accountsGET](#endpoint-5)
12. [终结点6：DELETE/users/{id}](#endpoint-6)
13. [终结点7：GET/users/{id}](#endpoint-7)
14. [终结点8：PATCH/users/{id}](#endpoint-8)
15. [终结点9：GET/users/{id}/enrollments](#endpoint-9)
16. [终结点10：POST/users/{id}/enrollments](#endpoint-10)
17. [终结点11：DELETE/users/{id}/enrollments/{enrollmentId}](#endpoint-11)
18. [终结点12： /users/{id}/enrollments/{enrollmentId}GET](#endpoint-12)
19. [终结点13：PATCH/users/{id}/enrollments/{enrollmentId}](#endpoint-13)
20. [终结点14：POST/users/{id}/userRedeemGamificationPoints](#endpoint-14)
21. [端点15：GET/users/{userId}/learningObjects/{loId}/userBadges](#endpoint-15)
22. [终结点16：POST/users/{userId}/moduleResetPost](#endpoint-16)
23. [终结点17：GET/users/{userId}/skillInterests](#endpoint-17)
24. [终结点18：GET/users/{userId}/userBadges](#endpoint-18)
25. [终结点19：GET/users/{userId}/userBadges/{id}](#endpoint-19)
26. [终结点20：GET/users/{userId}/userGroups](#endpoint-20)
27. [终结点21：POST/users/{userId}/userModuleGrade](#endpoint-21)
28. [终结点22：GET/users/{userId}/userNotifications](#endpoint-22)
29. [终结点23：GET/users/{userId}/userSkills](#endpoint-23)
30. [终结点24：GET/users/{userId}/userSkills/{id}](#endpoint-24)
31. [端点25：POST/users/externalGamificationPoint](#endpoint-25)
32. [端点26：POST/头像](#endpoint-26)
33. [端点27：DELETE/头像](#endpoint-27)
34. [终结点28：GET/users/{id}/calendar](#endpoint-28)
35. [终结点29：GET/users/userNotifications/{id}](#endpoint-29)
36. [终结点30：PATCH/users/{userId}/userNotifications/{id}](#endpoint-30)
37. [终结点31：PUT/users/{userId}/userNotificationsMarkRead](#endpoint-31)
38. [终结点32：GET/userSettings](#endpoint-32)
39. [终结点33：PATCH/userSettings](#endpoint-33)
40. [终结点34：GET/loResourceGrades/{id}](#endpoint-34)
41. [排除错误](#troubleshoot-errors)
42. [重要使用说明](#important-usage-notes)
43. [构建常见工作流程](#build-common-workflows)
44. [解决问题并准备启动](#resolve-issues-and-prepare-for-launch)
45. [常见问题解答](#faq)
46. [其他资源](#additional-resources)

有关准确的JSON密钥和清理调用扩展步骤，请参阅[使用include检索相关信息](#use-include-to-retrieve-related-information)。

## 范围和资源图

**用户**&#x200B;标记是API引用分组，而不是单个统一的授权边界。 这些操作跨越多种资源类型和应用程序工作流。

| 面积 | 操作 | 主要问题 |
| --- | --- | --- |
| 身份和用户生命周期 | 当前用户；用户列表/详细信息/创建/更新/删除；电子邮件帐户发现 | 身份、由系统负责这些详细信息的所有权、隐私、字段可编辑性 |
| 群组 | 组成员；用户的组 | 受众成员资格和可见性，而不是自动注册 |
| 注册 | /users/{id}/enrollments下的List/create/detail/update/delete | 管理分配和课程内容访问日期 |
| 凭据 | 每个用户的徽章列表/详细信息和每个学习对象徽章 | 获得的奖励与配置的徽章定义 |
| 技能 | 技能兴趣和已获得/正在学习的用户技能 | 兴趣不是成就，用户技能不是技能定义 |
| 通知 | 用户通知列表、详细信息、更新和标记读取 | 该列表在API中仅供自己使用，包括管理上下文；Detail、Update和Mark-Read均仅限学习者使用 |
| 进度和分级 | moduleResetPost； userModuleGrade | 破坏性进度变化、成就副作用、内容/实例标识 |
| 游戏 | 兑换点数；添加外部点数 | 类似财务的交易纪律和结果检查 |
| 学习者自助服务 | 头像；日历；免打扰设置；一个模块资源等级 | 仅学习者操作，对已登录的学习者起作用 |

### 重要术语

- **用户**：ALM帐户用户，由字符串用户ID标识。 一个人员/电子邮件可以与多个帐户关联。 ALMAdobe记录不是用户身份删除API。
- **内部/外部**：用户群体；不是OAuth角色。 此处的“创建用户”操作仅接受“内部”操作，即使UI支持其他外部用户登入工作流程。
- **学习者/管理员**：有效的API角色。 在UI中同时具有这两个角色的人员，不会导致学习者上下文令牌充当管理员令牌。
- **学习对象(LO)**：课程、学习计划、认证或工作辅助。 学习计划（也称为学习路径）保留API术语“学习计划”。
- **学习对象实例**：学习对象的具体实例/计划。 公共实例ID不是用户注册ID。
- **注册**：实例中的特定用户注册。 必须保留返回ID；请勿通过拆分应用程序代码中的其他ID来派生它们。
- **小学注册和其他注册**：当课程允许多重注册时，学习者可以在课程中注册一个小学，并可以额外注册同一课程的其他实例。 每个帐户都有自己的注册ID。 默认注册列表仅返回主要注册。 请参阅端点10。
- **用户徽章/用户技能/技能兴趣**：分别为奖励记录、学习者技能/进度记录和学习者兴趣。 “无”与其基础徽章/技能定义可互换。

## 快速参考和角色列表

所有路径相对于区域主机，后跟&#x200B;**/primeapi/v2**。 路径和参数名称区分大小写。 “不受支持”表示该角色的Swagger API引用中不存在，而不是添加更多查询参数将授权它。

| # | 操作 | 学习者上下文 | 管理上下文 | 主要限制 |
| --- | --- | --- | --- | --- |
| 1 | `GET /user` | 学习者:read | 管理员:read | 经过身份验证的呼叫者 |
| 2 | `GET /userGroups/{userGroupId}/users` | 不支持 | 管理员:read | 已读取管理员组成员资格 |
| 3 | `GET /users` | 学习者:read | 管理员:read | 学习者可见性和游戏规则 |
| 4 | `POST /users` | 不支持 | 管理员:write | 仅限内部活动创建 |
| 5 | `GET /users/{email}/accounts` | 没有特定于角色的范围 | 没有特定于角色的范围 | 特殊帐户发现声明（请参阅终结点5） |
| 6 | `DELETE /users/{id}` | 不支持 | 管理员:write | 204 API；不是永久清除操作 |
| 7 | `GET /users/{id}` | 学习者:read | 管理员:read | 显式目标；可见性和对等字段限制 |
| 8 | `PATCH /users/{id}` | 学习者:write | 管理员:write | 学习者自行/可编辑子集；管理员不同 |
| 9 | `GET /users/{id}/enrollments` | 不支持 | 管理员:read | 仅限管理员；默认学习对象类型课程 |
| 10 | `POST /users/{id}/enrollments` | 不支持 | 管理员:write | 管理员分配；查询参数，无JSON正文 |
| 11 | `DELETE /users/{id}/enrollments/{enrollmentId}` | 不支持 | 管理员:write | 仅限管理员；工作辅助取消注册被拒绝 |
| 12 | `GET /users/{id}/enrollments/{enrollmentId}` | 不支持 | 管理员:read | 注册必须属于路径用户 |
| 13 | `PATCH /users/{id}/enrollments/{enrollmentId}` | 不支持 | 管理员:write | 仅课程lastAccessDate |
| 14 | `POST /users/{id}/userRedeemGamificationPoints` | 不支持 | 管理员:write | 管理点兑换 — 写入 |
| 15 | `GET /users/{userId}/learningObjects/{loId}/userBadges` | 不支持 | 管理员:read | 仅限管理员；光标分页 |
| 16 | `POST /users/{userId}/moduleResetPost` | 学习者:write，学习者:read | 管理员:read，管理员:write | 更改学习者进度；角色特定的控件 |
| 17 | `GET /users/{userId}/skillInterests` | 学习者:read | 管理员:read | 所需的利息类型筛选器 |
| 18 | `GET /users/{userId}/userBadges` | 学习者:read | 管理员:read | 学习者偏移；管理员光标 |
| 19 | `GET /users/{userId}/userBadges/{id}` | 学习者:read | 管理员:read | 学习者自己；奖励所有权检查 |
| 20 | `GET /users/{userId}/userGroups` | 学习者:read | 管理员:read | 学习者自己；仅向学习者发布过滤器 |
| 21 | `POST /users/{userId}/userModuleGrade` | 不支持 | 管理员:write | 模块等级；不是部分更新 |
| 22 | `GET /users/{userId}/userNotifications` | 学习者:read | 管理员:read | 即使对于管理员也是如此，仅供自己使用 |
| 23 | `GET /users/{userId}/userSkills` | 学习者:read | 管理员:read | 学习者自己；显式ID所有权检查 |
| 24 | `GET /users/{userId}/userSkills/{id}` | 学习者:read | 管理员:read | 学习者自己；用户技能ID所有权 |
| 25 | `POST /users/externalGamificationPoint` | 不支持 | 管理员:write | 管理员外部点事件写入 |
| 26 | `POST /avatar` | 学习者:write | 不支持 | 学习者自己；图像由URL提供 |
| 27 | `DELETE /avatar` | 学习者:write | 不支持 | 学习者自己；移除头像 |
| 28 | `GET /users/{id}/calendar` | 学习者:read | 不支持 | 学习者日历；选择月、季度或年窗口 |
| 29 | `GET /users/userNotifications/{id}` | 学习者:read | 不支持 | 一个通知；路径中没有用户ID |
| 30 | `PATCH /users/{userId}/userNotifications/{id}` | 学习者:write | 不支持 | 学习者自己；阅读和操作状态 |
| 31 | `PUT /users/{userId}/userNotificationsMarkRead` | 学习者:write | 不支持 | 学习者自己；JSON数组正文 |
| 32 | `GET /userSettings` | 学习者:read | 不支持 | 来电者的免打扰设置 |
| 33 | `PATCH /userSettings` | 学习者:write | 不支持 | 呼叫者设置的部分更新 |
| 34 | `GET /loResourceGrades/{id}` | 学习者:read | 不支持 | 等级必须属于调用方 |

### 非明显的授权规则

- 所有五个/users/{id}/enrollments操作均为&#x200B;**仅限管理员**。 其他地方存在单独的学习者注册端点；在这些路径中替换学习者自己的ID无法使用这些端点。
- GET/user始终解析经过身份验证的调用方。 GET/users/{id}是受可见性约束的显式目标配置文件读取，不一定是自定操作。
- 学习者的个人资料PATCH是仅自定的，包含受限的可编辑子集。 管理员PATCH不是它的超集：两个角色可以更改不同的字段（请参阅端点8）。
- 即使对于API中的管理令牌&#x200B;**，/users/{userId}/userNotifications也是**&#x200B;自行GET。 列出的管理员:read不表示“读取每个用户的收件箱”。
- 技能兴趣、用户技能、用户徽章和用户组会限制学习者对自己的呼叫。 管理员读取操作将受到帐户和操作特定的检查。
- 即使Swagger API引用列出了读取和写入权限，`moduleResetPost`也会更改进度。 仅在获批准的学习者或支持工作流程中使用它。 请让集成管理员确认应用程序权限；请勿由于权限标签而将该操作视为只读。
- 在API参考中，电子邮件帐户发现被描述为不需要身份验证检查，并且它不声明任何特定于角色的范围。 在公开之前确认网关或网络要求，并参阅端点5了解适用的隐私注意事项。
- 端点26至34（头像、日历、通知详细信息、更新和标记读取、设置和资源等级）为&#x200B;**仅限学习者**。 管理API引用中缺少这些代码，因此管理员令牌无法调用它们，即使使用学习者的ID也无法调用。

## 管理员、作者和集成设置依赖项

### 身份和用户管理设置

1. 仅使用所需的权限注册integration/OAuth应用程序。 将管理凭据保留在受信任的后端。
2. 确认ALM区域帐户、用户数量、许可/注册要求以及负责每个字段数据的预期系统。
3. 在管理员UI中，检查&#x200B;**用户>内部/外部**、活动/自定义字段、允许的值、唯一标识符规则、经理分配以及适用的帐户策略。
4. 如果HR、目录、CSV、SSO或连接器集成管理用户详细信息，请同意每个值由哪个系统拥有。 更新负责的系统或坐标更改，以便下次同步不会替换所需的配置文件值。
5. 对于外部用户，请配置支持的&#x200B;**外部注册配置文件**&#x200B;工作流：启用、名额限制、过期、允许的域和电子邮件验证（如果适用）。 POST/users不是外部用户注册终结点。
6. 先配置用户组/受众规则和外部注册配置文件，然后再假定某个学习者可以发现其他学习者或某个用户显示在所需的目录/排行榜中。
7. 单独使用实际有效的学习者/管理员令牌进行测试。 管理员UI可见性不是一项充分的学习者可见性测试。

### 配置到API的依赖关系映射

| 所有者/设置 | API影响 | 集成规则 |
| --- | --- | --- |
| 管理员：活动字段/自定义元数据 | 可写配置文件字段、允许的值、分组、可能的唯一性/验证失败 | 使用确切的字段名称和帐户支持的值；不要从一个帐户创建字段列表 |
| 管理员/上游身份系统：电子邮件和唯一ID | 身份冲突、登录链接、未来同步 | 将更改视为身份操作，而不是仅供显示的编辑 |
| 管理员：用户类型/外部注册配置文件 | 用户发现和学习者对等可见性边界 | 不要假定内部和外部学习者共享一个全局目录 |
| 管理员：经理和角色 | 组织层次结构和权限 | 响应字段不能证明每个来电者都可以更改它 |
| 管理员：游戏启用/范围/保密 | 用户列表和排行榜行为；点数演示 | 可以故意获得空/受限的学习者结果；尊重机密用户和特定范围的竞争 |
| 管理员：社交学习和学习者可见性设置 | 在可见性逻辑中可能影响学习者发现其他用户 | 请勿将学习者列表用作不受限制的管理导出 |
| 管理员：组/动态分组规则 | 组成员列表和用户组成员资格 | 更新字段可能会影响处理后的组；成员资格并不自动表示直接注册课程 |
| 作者：学习对象出版物、模块、技能标签、徽章 | 可以分配、重置、评分或最终获得的内容 | 首先阅读配置；徽章/技能附件不是已获得的凭据 |
| 管理员/作者：实例、名额、截止日期、注册类型 | 注册/取消注册资格和实例选择 | 可见性或学习对象ID本身不足以识别预期注册 |
| 管理员/作者：多注册/实例切换设置 | 多个课程实例和等级归因 | 明确选择正确的实例；allowMultiEnrollment不是通用帐户策略劐免 |
| 管理员/作者：模块重置/多次尝试 | 学习者重置控件和允许的尝试工作流程 | 使用支持的播放器/重置语义；不要伪造尝试时间戳或绕过锁定/策略规则 |
| 管理员：外部游戏/奖励工作流程 | 积分奖励和兑换结果检查 | 维护您自己的事件/兑换日志；这些负载不建立防止重复密钥 |
| 管理员：与内部/业界公认的技能 | 技能兴趣类型和可用定义 | 业界公认的利益需要适用的功能/配置 |
| 管理员：通知渠道和本地化 | 存在哪些通知及其呈现的语言 | 列表不会发送通知或将其标记为已读 |
| 管理员：用户删除/保留策略 | 生命周期和下游效果 | DELETE/users/{id}是软删除，不能证明从每个Adobe系统中进行不可逆的清除或删除；清除是单独的管理员步骤 |

### 注册和内容先决条件

在注册之前，请通过单独记录的内容API阅读目标学习对象及其实例。 使用为目标帐户返回的ID并检查学习对象类型、发布/生命周期、实例状态、日期和相关注册策略。 对于报告，请包含相应的相关学习对象/实例资源，而不是从注册ID推断。

发布等级或重置进度之前，请确认学习者、注册、课程实例和当前模块/资源ID。 要求作者确认模块版本和完成要求。 检查之后的结果，因为这些更改可能会影响学习进度和相关成就。

### UI与API边界

管理员UI支持此34操作集以外的批量导入、外部注册、角色管理、清除、报告和通知配置。 作者UI管理内容/实例和完成配置。 这些用户API不会替换每个UI操作，也不会针对技能、徽章、通知或帐户创建建立未记录写入端点。

## 身份验证、区域、隐私和写入安全

大多数操作将学习者:read、学习者:write、管理员:read或管理员:write的OAuth持有者令牌用于每个端点。 电子邮件帐户发现具有一个不重复的声明： API引用表明它不需要身份验证检查。 请参阅其端点部分。 引用角色选择器会更改显示的API引用，而不是现有令牌的权限。

### Swagger API参考中的测试

打开托管Adobe Learning Manager帐户的地区的参考。 使用同一区域主机处理授权和API请求。 如果您不确定要使用哪个区域，请让您的管理员确认您帐户的登录区域。

| 帐户区域 | Swagger API参考 | API主机 |
| --- | --- | --- |
| 美国 | [打开美国Swagger API引用](https://learningmanager.adobe.com/docs/primeapi/v2/) | `https://learningmanager.adobe.com` |
| 欧盟 | [打开EU Swagger API引用](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | `https://learningmanagereu.adobe.com` |
| 亚太地区 | [打开APAC Swagger API引用](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | `https://learningmanagerapac.adobe.com` |
| 法国 | [打开France Swagger API引用](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | `https://learningmanagerfr.adobe.com` |

1. 在&#x200B;**选择角色**&#x200B;中，根据为终结点指定的选择&#x200B;**学习者**&#x200B;或&#x200B;**管理员**。 选择&#x200B;**授权**&#x200B;并登录到匹配的帐户。 在API引用中选择一个角色将更改显示的端点；它不会向您的应用程序授予附加权限。
2. 展开&#x200B;**用户**&#x200B;并打开要测试的终结点。 输入所需的路径和查询值。 对于接受JSON正文的端点，在将示例值替换为测试帐户详细信息后，将示例正文粘贴到请求正文字段中。
3. 选择&#x200B;**试用！** 发送请求。 您可以尝试适用于您的角色和帐户的端点。 在同一页面上检查&#x200B;**请求URL**、生成的&#x200B;**卷边**&#x200B;值以及响应状态和正文。 确认请求URL使用您帐户的地区主机。
4. 在共享任何访问令牌和个人数据之前，请将其从请求URL、滚动值或响应中删除。

**重要提示：**&#x200B;为更改数据的请求使用测试帐户和测试记录。 **试用！** 发送真实请求，并可以更改配置文件、注册、等级、进度或点数。

### 标头

```http
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

对于JSON正文写入，还使用：

```http
Content-Type: application/vnd.api+json;charset=UTF-8
```

POST并不总是表示JSON正文。 管理注册创建和模块重置使用查询参数；不能将其示例重写到未记录的JSON正文中。

### 隐私和最低权限

- 对已注册、已登录的学习者使用学习者API。 保持每个学习者的访问个性化；不要使用一个共享的学习者令牌提供匿名数据馈送。
- 在您自己的后端强制执行授权。 不要公开接受任意用户ID并在强大的管理令牌下转发这些用户ID的端点。
- 电子邮件地址、配置文件、自定义字段、注册历史记录、通知、技能记录、断言和组成员资格都可能区分个人或组织。 返回批准的数据，并最大程度地减少记录/缓存。
- 帐户查找可显示帐户关联。 不要将其变为电子邮件枚举；保护周围的发现流，并限制其速率。
- 请勿发布持有者令牌、客户端密钥、整个包含的用户对象、已签名的URL、通知内容或服务器调试诊断。 将示例和日志标记为密文。
- 公共凭据共享需要单独的同意、规定范围的共享引用、到期/吊销和颁发者支持的验证。 仅include=badge不获取学习者的姓名；include=learner不授权公开披露每个返回的字段。

### 安全处理更改

在发送更改之前，在应用程序中保留操作引用和预期目标。 这些请求不提供记录的防止重复密钥。 超时后，请检查操作是否已经完成，然后再重新发送。 对于创建用户、更改级别或尝试以及奖励或兑换点数，这一点尤其重要。 在发送另一个请求之前更正可识别的验证失败。 通用HTTP 400本身并不确定原因；如果写入结果不确定，则首先检查结果。

使用测试帐户和深思熟虑的操作员确认破坏性工作流程。 没有响应正文的DELETE可能成功，而不是JSON分析失败。 不要将JSON资源的每个HTTP 200响应都误认为是错误，并且不要将GET重试用作所有POST/PATCH/DELETE调用的策略模板。

## 惯例、有效载荷系列、分页和限制

### 标识符和资源信封

完全按照返回的结果使用字符串ID。 用户ID、组ID、帐户ID、注册ID、模块/资源ID和用户徽章/用户技能ID标识不同的资源。 使用URL构建器对路径/查询值进行编码；对于电子邮件查找，对电子邮件路径段(包括+ （编码为%2B）)进行编码，而不是连接未转义的URL。

学习对象发现使用前缀的公共ID，例如course：77341和learningProgram：9102。 实例和注册拥有自己的公共ID表单。 **模块级负载使用其示例**&#x200B;中显示的单独课程/模块/courseInstance关系；不要机械地将learningObject或loResource标识符替换为这些关系。

典型的资源响应结构：

```json
{
  "data": {
    "id": "48213",
    "type": "user",
    "attributes": {"name": "Jordan Lee", "email": "jordan.lee@example.com"},
    "relationships": {
      "manager": {"data": {"id": "48001", "type": "user"}}
    }
  }
}
```

这个简写的管理/自我配置文件示例不能保证同事学习者可以读取电子邮件/经理。 列表通常将数据作为数组返回。 包括请求在可用时将相关资源返回到included中；按(type， id)连接，而不是仅按数组位置或id连接。 处理缺失、空、空、已标记密文和部分不可用的相关数据。

### 请求主体不统一

| 操作 | 请求格式 | 重要规则 |
| --- | --- | --- |
| POST/用户 | JSON:API-style数据/类型/属性 | type=user；无data.id；所需的电子邮件、名称、userType=INTERNAL |
| PATCH/users/{id} | JSON:API-style数据/id/类型/属性和支持的关系 | data.id必须等于路径ID；学习者无法对每个可读用户字段进行变异 |
| POST/users/{id}/enrollments | 查询参数 | 必需的loId和loInstanceId；有意包含allowMultiEnrollment；未发布JSON正文 |
| PATCH注册 | JSON:API-style数据/id/类型/属性 | 仅限课程lastAccessDate；非任意进度/分数/状态PATCH |
| POST已兑换点数 | 平面JSON | pointsToBeRedeemed；无数据包装 |
| POSTmoduleResetPost | 查询参数 | 课程/资源标识符；学习者尝试控件；非JSON正文 |
| userModuleGradePOST | JSON:API-style数据/类型/属性/关系 | 学习者、模块、必修课程；API不需要courseInstance，而是发送预期实例以进行特定实例评分 |
| POSTexternalGamificationPoint | 平面JSON | userId、eventTime、points、source；无数据包装 |
| POST/头像 | 平面JSON | 单个属性`imageUrl`；无数据包装 |
| PATCH/users/{userId}/userNotifications/{id} | JSON:API-style数据/id/类型/属性 | 需要`attributes.read` |
| PUT/users/{userId}/userNotificationsMarkRead | JSON通知ID数组 | `application/json`内容类型；无数据包装 |
| PATCH/userSetting | JSON:API-style数据/id/类型/属性 | `data.id`是`<userId>_setting`；仅更改您发送的DND值 |
| 此处提供GET/DELETE操作 | 没有已发布的JSON请求正文 | 不要发明正文来替换路径/查询参数 |

在API的某些部分中可以忽略未知负载密钥或属性，而不是可靠地拒绝它们。 JSON null的处理方式也可以与“清除此字段”不同。 不要从200响应推断更新/删除语义；请使用特定于端点的字段并读取预期值。

### 分页特定于角色和端点

| 列表 | 学习者API参考 | 管理员API参考 | 备注 |
| --- | --- | --- | --- |
| /users | 偏移（使用偏移；返回的光标不适用于学习者） | `sort=id`或`sort=-id`的游标（不含`ids`）；否则为offset | 首选返回延续；偏移由上限限制（默认情况下为500；每个帐户可以不同），默认情况下拒绝名称排序 |
| /userGroups/{userGroupId}/users | 不支持 | 位移 | 使用偏移分页，而不是光标分页 |
| /users/{id}/enrollments | 不支持 | 光标 | Default filter.loTypes=course，而不是所有四个学习对象类型 |
| /users/{userId}/learningObjects/{loId}/userBadges | 不支持 | 光标 | 角色API引用不在此处发布偏移 |
| /users/{userId}/skillInterests | 位移 | 位移 | 所需的类型筛选器；默认sort=dateCreated |
| /users/{userId}/userBadges | **偏移** | **光标** | 不要将一个角色的连续计划复制到另一个角色中 |
| /users/{userId}/userGroups | 位移 | 位移 | “仅学习者公告”过滤器不是管理员参数 |
| /users/{userId}/userNotifications | 光标 | 光标，仅自身 | 光标是一个整数位置；将返回值视为连续值，而不是更改馈送 |
| /users/{id}/日历 | 未分页 | 不支持 | 选择月、季度、带月的年或当月而不是分页 |
| /users/{userId}/userSkills | 位移 | 位移 | 默认sort=dateAchived； ID具有所有权检查 |
| 电子邮件帐户查找 | 未发布页面参数 | 未发布页面参数 | 不发明寻呼/导出接口 |

为计划的扫描启动一个新的请求序列。 仅在相同的请求上下文中传回返回的游标：区域/帐户、角色/用户、筛选器、包含和排序。 光标不是用于稍后同步、稳定快照、精确一次馈送或删除流的已保存位置。 删除重复记录并按资源类型和ID比较结果。 不要混合偏移/游标方案或分析ID来构建游标。

对于偏移扫描，优先使用已提供的服务后续链接；否则，请根据请求的页面大小前进，使用终止保护，并在列表更改时重新检查结果。 较短的已过滤/部分加载的页面不会普遍建立完成；检查连续性和错误。 拒绝重复的游标/链接以防止无限循环。

### 页面限制、批限制和比率单位

- 发布的页面描述通常默认为10，最多可说明10。 本指南中的示例使用10个可移动的实例。
- 使用`page[limit]=10`作为标准起点。 在未使用`include`时，多个列表端点（`/users`、组成员、注册、技能兴趣、用户组、用户技能和徽章列表）最多也接受100个；任何具有`include`的请求仅限于10个。 在使用较大的页面之前，请检查Swagger API参考中的端点。
- 通知请求的页面大小为10。 不要从其他列表终结点复制较大的页面大小设置。
- 用户技能发布了`restrictPageLimitIncludes`。 它是保留的，没有效果，因此保持未设置状态。 处理PAGE\_LIMIT\_OVER\_MAX并回退到10。
- 显式ID批在这些操作的共享默认验证中上限为10，计为逗号分隔值（再次计为重复ID）。 较大的非包含页不会提高ids上限。 ID可以绕过普通分页或使用直接查找路径；不要假定普通页面/排序/过滤语义仍然相同。
- 每个单独包括路径被限制为7个点分隔的段。 端点适用于每个路径，而不适用于总逗号分隔的include字符串。
- 在API引用中，用户/组成员列表默认采用id / -id排序；名称/ -name已弃用，除非为帐户启用旧版名称排序，否则将拒绝使用。 不要使客户端依赖于不在当前允许值中的名称排序。
- 默认情况下，`/users`偏移的上限为500，帐户可以具有不同的值。 较大的偏移量会返回`BAD_REQUEST`，并显示消息“支持的页面偏移值为N”，其中N是适用的上限。 使用光标分页(admin， `sort=id`)进行更深层的扫描。

每个端点部分都会列出自己的播发率。 **rpm**&#x200B;表示每分钟请求数，每小时&#x200B;**rph**&#x200B;个请求数。 多个管理员用户/注册GET操作通告的rph为500，而不是500 rpm。 缺少已发布的号码不是无限使用；可能适用帐户/应用程序/共享网关限制。 在提供后执行Retry-After，减少并发性，使用有界回退并抖动适当的限制/暂时性故障。

### 包括相关信息

在`include`中使用关系名称。 例如，用户具有`manager`和`account`；注册具有`learningObject`和`loInstance`；用户徽章具有`badge`、`learner`和`model`。 仅当终结点列出参数时，添加includes。 通知读取不支持它，日历发布关系`course`、`containerLO`、`instructors`和`room`，而用户的组列表忽略它。

```text
/user?include=manager,account
/users/48213/enrollments?include=learningObject,loInstance
/users/48213/userBadges?include=badge,model
/users/48213/userSkills?include=skill,skillLevel
```

每个示例仍然需要适当的角色和用户上下文。 通过其他资源请求用户不会移除隐私/字段可见性限制。 共享框架支持的选定字段不是授权边界，不保证所有未指定/强制的数据消失。 保持每个包含目的明确；大型关系图形会增加成本和故障面。

### 使用include来检索相关信息

**注意：**&#x200B;示例使用示例ID和缩短的响应。 将ID替换为帐户中的值。 可用字段和相关信息取决于呼叫者的权限和帐户设置。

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

**模型不是通用JSON密钥。** 它是userBadge上的关系。 用户资料使用经理/帐户等关系；注册使用learningObject/loInstance；学习对象使用技能/实例/子学习对象。 通知modelIds/modelTypes/modelNames属性不是泛型关系。可以使用include=model展开的model.model。

关系的数据可以是&#x200B;**{type，id}**&#x200B;对象、此类对象的数组或null/空。 type/id链接对象不是完全相关的对象。 返回时，通过匹配included中的&#x200B;**类型和id**&#x200B;找到其完整属性，而不是使用included\[0]。

#### 从干净的电话开始，然后有意扩展

1. 在不包含&#x200B;**的情况下调用支持的终结点**，并确认角色/帐户、主要数据类型、所需的属性以及实际返回的任何关系链接。
2. 如果所需关系不存在，不要立即得出不存在相关记录的结论。 某些默认/部分响应忽略链接。 在&#x200B;**相同角色**&#x200B;下Inspect引用中的资源模型，并确认终结点发布的包含。
3. 请求一个有效的关系名称，例如，userBadge上的include=model或用户上的include=manager。 保持现有过滤器、排序、页面大小和角色不变。 如果没有查询参数，请使用&#x200B;**？include=...**；如果查询字符串已存在，请使用&#x200B;**\&amp;include=...**。
4. 读取主要资源的`relationships.<name>.data`。 通过对&#x200B;**(type，id)**&#x200B;解析所包含的平面数组的每个链接，然后读取匹配资源的属性。
5. Inspect匹配资源自己的关系或其字段列表。 使用点和&#x200B;**下一个关系名称**&#x200B;扩展原始包含路径，而不是其类型、ID或属性名称。
6. 仅对您实际需要的信息重复此操作。 包括路径深度上限为七段；语法有效的路径仍然不会覆盖权限、不可用数据、端点限制或功能配置。

这些示例会明确列出父路径和较深的路径，以提高可读性。 不要依赖包含的假定顺序。 较深的复合响应保持&#x200B;**在包括的最高级别平坦**；ALM不必将完整的技能对象嵌套在完整的skillLevel对象中。

#### 路径语法：仅关系名称

| 包含值 | 解释 |
| --- | --- |
| **徽章，型号** | 来自主userBadge的两个同级关系 |
| **model.skill** | 遵循模型，然后遵循所包含的skillLevel的技能关系 |
| **skills.skillLevel.skill** | 依次遵循学习对象技能、学习对象技能、技能级别和技能级别 |
| **manager.manager** | 依次关注user.manager、该用户的经理，具体视具体情况而定 |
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
- 具有关系的模型本身无法证明&#x200B;**此终结点/角色**&#x200B;支持的包含。 首先检查端点参数表。
- 不要通过多元化类型或拆分ID来构建后续端点。 仅对返回的资源系列和允许的角色或支持的相关链接使用单独记录的详细信息API。 在将持有者令牌发送到返回的URL之前，请强制执行已批准的原点和授权策略。
- 无效关系名称会生成MODEL\_PATH\_DOESNT\_EXIST；过深的路径会生成TOO\_LONG\_MODEL\_PATH。 其他端点限制可能会因BAD\_REQUEST而失败。 Inspect实际错误字段，而不是假设每个响应都具有平面错误属性。
- Include将允许的较大页减少为正常的10记录上限。 从page\[limit]=10开始并保留正常分页；包括相关集合不证明返回的每个相关记录都没有其自身的限制。
- 加载一个包含的资源时失败，并不总是生成错误响应；`included`可以是部分响应。 在依赖结果之前，将`data`中的每个链接与`included`进行比较。
- 这些是只读形式的演练，不是已完成学习的证明、已获得的凭据、当前资格或公开公开数据的权限。

#### 包括支持所有34个用户操作

这些数字与终结点引用匹配。 “未发布”意味着&#x200B;**不依赖包含执行此操作**，而不是每个服务器都必定针对未知查询参数返回相同的拒绝。 包含关系的创建/PATCH响应不会向该写入中添加未记录的include参数。

| # | 操作 | 包括已发布的对象 | 第一个/较深的扩展或支持的替代方案 | 用于检查的JSON链接/键 |
| --- | --- | --- | --- | --- |
| 1 | GET/user | 学习者/管理员 | 经理，帐户；在允许的情况下再运行manager.manager | data.relationship.manager.data |
| 2 | /userGroups/{userGroupId}/usersGET | 管理员 | manager；然后manager.manager | data\[].relationship.manager.data |
| 3 | GET/users | 学习者/管理员 | 经理，帐户；在允许的情况下再运行manager.manager | data\[].relationship.manager.data |
| 4 | POST/用户 | 未发布 | 不包括；创建后遵循授权GET/users/{id} | 创建数据不是包含请求 |
| 5 | /users/{email}/accountsGET | 未发布 | 无包括分期付款查找 | data\[].attributes；不推断泛型模型关系 |
| 6 | DELETE/users/{id} | 未发布 | 不包含；空的成功可能是正常的 | DELETE上无相关资源扩展 |
| 7 | /users/{id}GET | 学习者/管理员 | 经理，帐户；在允许的情况下再运行manager.manager | data.relationship.manager.data |
| 8 | PATCH/users/{id} | 未发布 | 不包括；用支持的GET/users/{id}回读 | 可写有效负载字段与可读包含字段分开 |
| 9 | GET/users/{id}/enrollments | 管理员 | learningObject；然后learningObject.skills.skillLevel.skill | data\[].relationship.learningObject.data |
| 10 | POST/users/{id}/enrollments | 未发布 | 不包含；在其支持的GET中使用返回的注册ID | 保持所需的注册查询参数不变 |
| 11 | DELETE/users/{id}/enrollments/{enrollmentId} | 未发布 | 取消注册时不包含 | 不需要相关资源响应 |
| 12 | /users/{id}/enrollments/{enrollmentId}GET | 管理员 | learningObject、loInstance，然后是loInstance.badge | data.relationships.loInstance.data |
| 13 | PATCH/users/{id}/enrollments/{enrollmentId} | 未发布 | 不包含；使用支持的注册GET进行扩展 | 课程lastAccessDate写入不是关系查询 |
| 14 | POST/users/{id}/userRedeemGamificationPoints | 未发布 | 不包括；保留平面点有效负载 | 成功时不需要JSON:API资源正文 |
| 15 | GET/users/{userId}/learningObjects/{loId}/userBadges | 管理员 | 徽章、学习者、模型；然后为学习对象模型创建model.skills.skillLevel.skill | data\[].relationship.model.data |
| 16 | POST/users/{userId}/moduleResetPost | 未发布 | 重置时不包括；使用单独授权的进度/详细信息读取 | 重置响应是原始服务主体，可能是JSON或空，而不是包含的图形 |
| 17 | GET/users/{userId}/skillInterests | 学习者/管理员 | userSkills；然后userSkills.skillLevel.skill | data\[].relationship.userSkills.data\[]；保留所需的兴趣类型筛选器 |
| 18 | /users/{userId}/userBadgesGET | 学习者自助/管理员 | 徽章、学习者、模型；根据实际模型类型选择model.skill或model.skills | data\[].relationship.model.data |
| 19 | /users/{userId}/userBadges/{id}GET | 学习者自助/管理员 | 徽章、学习者、模型；扩展前选择其实际资源形状 | data.relationship.model.data |
| 20 | /users/{userId}/userGroupsGET | 未发布 | 此成员资格操作中无include；忽略include值 | data\[].attributes；不是用include=users展开的用户列表 |
| 21 | POST/users/{userId}/userModuleGrade | 未发布 | 不包括；等级关系是输入/回显，而不是扩展控件 | 通过支持的授权注册/等级读取验证结果 |
| 22 | /users/{userId}/userNotificationsGET | 未发布 | 不包括； modelIds/modelTypes/modelNames是属性 | data\[].attributes.modelIds / modelTypes / modelNames |
| 23 | /users/{userId}/userSkillsGET | 学习者自助/管理员 | skill、skillLevel、skillLevel.skill或learnerBadge.badge | data\[].relationship.skillLevel.data |
| 24 | /users/{userId}/userSkills/{id}GET | 学习者自助/管理员 | skill、skillLevel、skillLevel.skill或learnerBadge.badge | data.relationships.skillLevel.data |
| 25 | POST /users/externalGamificationPoint | 未发布 | 不包括；保留平面事件JSON | 未承诺返回任何资源或事务ID |
| 26 | POST/头像 | 未发布 | 不包括；响应是用户资源 | data.attributes.avatarUrl |
| 27 | DELETE/头像 | 未发布 | 不包括；响应是用户资源 | data.attributes.avatarUrl |
| 28 | /users/{id}/calendarGET | Prime 中的讲师 | 课程，容器，讲师，教室 | data\[].relationships.course.data |
| 29 | /users/userNotifications/{id}GET | 未发布 | 不包括； modelIds/modelTypes/modelNames是属性 | data.attributes.modelIds / modelTypes / modelNames |
| 30 | PATCH/users/{userId}/userNotifications/{id} | 未发布 | 不包括；使用终结点29重新读取 | 写入没有相关资源响应 |
| 31 | PUT/users/{userId}/userNotificationsMarkRead | 未发布 | 不包括；使用通知列表回读 | 写入没有相关资源响应 |
| 32 | GET/userSettings | 未发布 | 不包括 | data.attributes.dndSetting |
| 33 | PATCH/userSetting | 未发布 | 不包括；使用终结点32重新读取 | data.attributes.dndSetting |
| 34 | /loResourceGrades/{id}GET | 未发布 | 不包括；遵循学习对象详细信息与学习对象之间的链接 | data.relationships.loResource.data |

所有学习者自我/配对可见性和管理员帐户限制仍适用。 字段列表图形显示如何构建路径；它不保证其他人的私人经理链或用户数据可用。 对于skillInterests，保留&#x200B;**filter.skillInterestTypes=ADMIN\_DEFINED**&#x200B;或其他支持的必需类型；对于列表，保留角色的正确分页。

#### 用户示例A：读取的清除配置文件

下一个经理链示例为目标用户使用&#x200B;**授权管理员:read上下文**。 学习者可以使用/user作为自己并请求许可的管理者关系，但可以对下一配对的经理应用密文。 有效的manager.manager路径不能绕过该限制。

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213
Authorization: Bearer <admin-read-token>
```

```json
{
  "data": {
    "id": "48213",
    "type": "user",
    "attributes": {
      "name": "Jordan Lee"
    }
  }
}
```

读取&#x200B;**data.type = user**&#x200B;和配置文件的属性。 此响应没有通用的模型关系，并且有意省略了管理器链接。 用户字段列表发布管理器，GET详细信息发布包含，因此接下来请求&#x200B;**include=manager**。

#### 用户示例B：解析直接经理

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213?include=manager
Authorization: Bearer <admin-read-token>
```

```json
{
  "data": {
    "id": "48213",
    "type": "user",
    "attributes": {
      "name": "Jordan Lee"
    },
    "relationships": {
      "manager": {
        "data": {
          "id": "48001",
          "type": "user"
        }
      }
    }
  },
  "included": [
    {
      "id": "48001",
      "type": "user",
      "attributes": {
        "name": "Casey Chen"
      }
    }
  ]
}
```

读取&#x200B;**data.relationship.manager.data**，然后在包含中匹配type=user/id=48001，并读取&#x200B;**attributes.name**。 在data.attributes.manager或data.relationship.manager.data.attributes中不应存在完整的用户对象。

#### 用户示例C：请求经理的管理员

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213?include=manager,manager.manager
Authorization: Bearer <admin-read-token>
```

```json
{
  "data": {
    "id": "48213",
    "type": "user",
    "attributes": {
      "name": "Jordan Lee"
    },
    "relationships": {
      "manager": {
        "data": {
          "id": "48001",
          "type": "user"
        }
      }
    }
  },
  "included": [
    {
      "id": "48001",
      "type": "user",
      "attributes": {
        "name": "Casey Chen"
      },
      "relationships": {
        "manager": {
          "data": {
            "id": "47001",
            "type": "user"
          }
        }
      }
    },
    {
      "id": "47001",
      "type": "user",
      "attributes": {
        "name": "Morgan Rivera"
      }
    }
  ]
}
```

第一段从主配置文件开始。 第二管理器是匹配的用户48001的关系，而不是主用户上的第二管理器字段。 两个全经理资源在包括时仍然是单独的条目。

空/缺失/已标记密文的链接必须在应用程序中与完全解析的用户保持可分辨状态。 不要捏造名称、假定不存在全局经理或仅因同一公共字段列表列出对等字段而披露对等字段。

#### 注册示例A：清除管理注册列表

此用户注册路径仅限管理员使用。 请求学习者自己的ID并不会将其视为学习者呼叫。

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments?filter.loTypes=course&page[limit]=10
Authorization: Bearer <admin-read-token>
```

```json
{
  "data": [
    {
      "id": "course:77341_81401_48213",
      "type": "learningObjectInstanceEnrollment",
      "attributes": {
        "state": "ENROLLED"
      }
    }
  ]
}
```

主要数据类型是&#x200B;**learningObjectInstanceEnrollment**，而不是learningObject。 其&#x200B;**learningObject**&#x200B;关系指向内容定义。 开始于：

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments?filter.loTypes=course&page[limit]=10&include=learningObject
Authorization: Bearer <admin-read-token>
```

然后，按类型/ID解析data\[index].relationship.learningObject.data，并读取匹配的学习对象的attributes.localizedMetadata以获取显示标题。 请勿使用include=model：注册模型具有learningObject/loInstance，而不是通用模型关系。

#### 注册示例B：从注册追溯到课程技能

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments?filter.loTypes=course&page[limit]=10&include=learningObject,learningObject.skills,learningObject.skills.skillLevel,learningObject.skills.skillLevel.skill
Authorization: Bearer <admin-read-token>
```

```json
{
  "data": [
    {
      "id": "course:77341_81401_48213",
      "type": "learningObjectInstanceEnrollment",
      "attributes": {
        "state": "ENROLLED"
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
  ],
  "included": [
    {
      "id": "course:77341",
      "type": "learningObject",
      "attributes": {
        "loType": "course",
        "state": "Published",
        "localizedMetadata": [
          {
            "locale": "en_US",
            "name": "Spreadsheet Foundations"
          }
        ]
      },
      "relationships": {
        "skills": {
          "data": [
            {
              "id": "course:77341_410",
              "type": "learningObjectSkill"
            }
          ]
        }
      }
    },
    {
      "id": "course:77341_410",
      "type": "learningObjectSkill",
      "attributes": {
        "credits": 10
      },
      "relationships": {
        "skillLevel": {
          "data": {
            "id": "410_2",
            "type": "skillLevel"
          }
        }
      }
    },
    {
      "id": "410_2",
      "type": "skillLevel",
      "attributes": {
        "name": "Advanced",
        "level": "2"
      },
      "relationships": {
        "skill": {
          "data": {
            "id": "410",
            "type": "skill"
          }
        }
      }
    },
    {
      "id": "410",
      "type": "skill",
      "attributes": {
        "name": "Spreadsheet Analysis"
      }
    }
  ]
}
```

请遵循确切的顺序：

1. 包含小注册&#x200B;**relationship.learningObject.data** ->完整学习对象。
2. 该学习对象的&#x200B;**relationship.skills.data\[]** ->包含完整learningObjectSkill记录。
3. 每个技能标记的&#x200B;**relationship.skillLevel.data** -> skillLevel。
4. 每个级别的&#x200B;**relationship.skill.data** ->技能定义；读取其attributes.name。

此路径有四个关系段。 这些段都不是属性、ID、数据、关系或包括的。 在每个步骤中，将链接的`type`和`id`与`included`中的相应对象进行匹配。 对象的顺序可能会有所不同。

例如，在受支持的管理注册GET上，另一个分支是&#x200B;**include=loInstance，loInstance.badge**。 已配置的徽章不是已获得的奖励；注册的learnerBadge关系（在可用和允许的情况下）会指向实际的userBadge。

#### 更干净的呼叫和有意的添加

```text
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userSkills?page[offset]=0&page[limit]=10
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userSkills?page[offset]=0&page[limit]=10&include=skillLevel,skillLevel.skill

GET https://learningmanager.adobe.com/primeapi/v2/users/48213/skillInterests?filter.skillInterestTypes=ADMIN_DEFINED&page[limit]=10
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/skillInterests?filter.skillInterestTypes=ADMIN_DEFINED&page[limit]=10&include=userSkills,userSkills.skillLevel,userSkills.skillLevel.skill
```

这些对行说明URL更改，而不是单个合并的HTTP请求；使用端点的授权标头和更正学习者自身/管理员上下文。 利息不需要具有已赚取的userSkill，因此userSkills分支可以为空。 用户技能不是技能定义；遵循其技能/技能级别关系。

对于userBadge记录，请在扩展之前检查&#x200B;**attributes.modelType**&#x200B;和&#x200B;**relationship.model.data.type**。 将&#x200B;**model.skill**&#x200B;用于skillLevel模型，或将&#x200B;**model.skills.skillLevel.skill**&#x200B;用于learningObject模型。 与徽章指南的clean/model/deep示例中相同的链接解析度规则同样适用。

#### 当响应具有modelIds但不包含include参数时

通知为消息引用发布&#x200B;**attributes.modelIds**、**modelTypes**&#x200B;和&#x200B;**modelNames**。 这些数组不是泛型JSON:API关系链接，并且此通知GET不发布，包括。 请勿添加include=model或从这些类型构建任意后续URL。 在工作流支持的情况下，将已返回的允许显示数据或单独记录的授权详细信息API用于实际资源系列。

用户的组列表（终结点20）忽略了`include`，并且电子邮件/帐户查找不支持该列表。 对于写操作，请使用它记录在案的有效负载，如果您需要更多相关信息，请按照单独支持的阅读内容进行操作。 不要将`include`添加到等级、点、重置、创建或删除请求，除非终结点列出该参数。

## 资源字段和关系引用

下表介绍了学习者和管理员访问权限的主要响应字段。 可以读取的字段不能自动写入。 处理缺失值或空值，并在发送更改时遵循端点的请求示例。

### 用户配置文件(`user`)

| 属性 | 类型 | 适用于 | 描述 |
| --- | --- | --- | --- |
| `avatarUrl` | 字符串 | 两者 | 用户头像的URL |
| `binUserId` | 字符串 | 两者 | 二进制用户ID |
| `bio` | 字符串 | 两者 | 用户简历 |
| `contentLocale` | 字符串 | 两者 | 用户使用的首选内容语言 |
| `email` | 字符串 | 两者 | 用户的电子邮件ID |
| `enrollOnClick` | 布尔值 | 两者 | 单击模块是否会注册用户并启动学习对象 |
| `fields` | 对象 | 两者 | 每个帐户定义的用户字段集 |
| `gamificationEnabled` | 布尔值 | 两者 | 指示是否为用户启用游戏的布尔值标志 |
| `lastLoginDate` | 字符串 | 两者 | 用户上次登录时间 |
| `metadata` | 对象 | 两者 | 不构成可分组属性的用户属性集 |
| `name` | 字符串 | 两者 | 用户的名称 |
| `pointsEarned` | 整数 | 两者 | 用户获得的点数 |
| `pointsRedeemed` | 整数 | 两者 | 用户到目前为止兑换的点数 |
| `preferredResolution` | 字符串 | 两者 | 用户的首选分辨率。 可能的值为AUTO、1080px、720px、480px、360px、240px、144px |
| `profile` | 字符串 | 两者 | 用户在组织中的配置文件 |
| `roles` | 阵列 | 两者 | Adobe Learning Manager中与用户关联的角色。 响应中可能的值包括“管理员”、“作者”、“经理”、“学习者”和“集成管理员”。 请求接受的角色名称不同；请参阅终结点8 |
| `state` | 字符串 | 两者 | 返回的用户生命周期值，例如“活动”或“已删除”；保留其大小写。 创建时只接受ACTIVE，而PATCH忽略此字段 |
| `timeZoneCode` | 字符串 | 两者 | 在Adobe Learning Manager中注册的用户所在的时区 |
| `uiLocale` | 字符串 | 两者 | 用户用于UI的首选语言 |
| `userType` | 字符串 | 两者 | 内部或外部用户类型 |
| `userUniqueId` | 字符串 | 两者 | 用户唯一Id |

| 关系 | 目标/描述 |
| --- | --- |
| `account` | 帐户：用户的帐户id |
| `manager` | 用户：用户经理的用户id |

### 注册(`learningObjectInstanceEnrollment`)

| 属性 | 类型 | 适用于 | 描述 |
| --- | --- | --- | --- |
| `completionDeadline` | 字符串 | 两者 | 学习对象注册的完成截止日期 |
| `dateCompleted` | 字符串 | 两者 | 完成学习对象注册的日期。 日期采用ISO 8601格式：yyy-MM-ddTHH:mm:ss.fffZ |
| `dateEnrolled` | 字符串 | 两者 | 学习对象注册的注册日期。 日期采用ISO 8601格式：yyy-MM-ddTHH:mm:ss.fffZ |
| `dateStarted` | 字符串 | 两者 | 学习对象注册的开始日期。 日期采用ISO 8601格式：yyy-MM-ddTHH:mm:ss.fffZ |
| `enrollmentSource` | 字符串 | 两者 | 学习对象注册的源。 可能的值为SELF\_ENROLL、ADMIN\_ENROLL、MGR\_ENROLL、MGR\_APPROVAL、AUTO\_ENROLL和LMS\_MIGRATION |
| `hasPassed` | 布尔值 | 两者 | \[enforced]是否通过学习对象注册 |
| `lastAccessDate` | 字符串 | 两者 | 内容可供访问的最后日期（仅适用于课程） |
| `previousExpiryDate` | 字符串 | 两者 | \[强制]认证的先前到期日期 |
| `previousState` | 字符串 | 两者 | \[强制]以前的认证状态 |
| `progressPercent` | 整数 | 两者 | \[enforced]学习对象注册的进度百分比 |
| `purchasedPrice` | 编号 | 两者 | 学习对象的购买价格 |
| `rating` | 编号 | 两者 | \[强制]学习者提供的学习对象评分 |
| `score` | 编号 | 两者 | \[enforced]在该学习对象注册中获得的分数 |
| `state` | 字符串 | 两者 | 学习对象注册的当前状态。 可能的值包括：“已开始”、“已注册”、“正在等待”、“待定\_批准”、“待定\_接受”、“已完成”、“已过期”、“已拒绝”、“已过期” |
| `url` | 字符串 | 两者 | 要作为证明上传的文件的URL。 |

| 关系 | 目标/描述 |
| --- | --- |
| `learner` | 用户：学习对象注册的学习者ID |
| `learnerBadge` | userBadge：与学习对象注册关联的徽章 |
| `learningObject` | learningObject：学习对象注册的学习对象ID |
| `loInstance` | learningObjectInstance：学习对象注册的学习对象实例 |
| `loResourceGrades` | \[enforced] learningObjectResourceGrade：学习对象资源等级ID对此学习对象有效。 仅适用于课程。 |

### 用户徽章(`userBadge`)

| 属性 | 类型 | 适用于 | 描述 |
| --- | --- | --- | --- |
| `assertionUrl` | 字符串 | 两者 | 用户的徽章断言URL |
| `dateAchieved` | 字符串 | 两者 | 用户的徽章获得日期。 日期采用ISO 8601格式：yyy-MM-ddTHH:mm:ss.fffZ |
| `expiryDate` | 字符串 | 两者 | 用户的徽章到期日期。 日期采用ISO 8601格式：yyy-MM-ddTHH:mm:ss.fffZ |
| `modelType` | 字符串 | 两者 | 链接模型的类型 |

| 关系 | 目标/描述 |
| --- | --- |
| `badge` | 徽章：与用户关联的徽章id |
| `learner` | 用户：与徽章关联的学习者姓名 |
| `model` | learningObject\|skillLevel：学习对象或习得此徽章的技能 |

### 技能兴趣(`userSkillInterest`)

| 属性 | 类型 | 适用于 | 描述 |
| --- | --- | --- | --- |
| `dateCreated` | 字符串 | 两者 | 用户的技能兴趣创建日期。 日期采用ISO 8601格式：yyy-MM-ddTHH:mm:ss.fffZ |
| `externalSkillName` | 字符串 | 两者 | 与学习对象关联的外部技能名称 |
| `source` | 字符串 | 两者 | 添加时用户技能兴趣源的描述 |

| 关系 | 目标/描述 |
| --- | --- |
| `skill` | 技能：技能的id |
| `user` | 用户：与此模型关联的学习者 |
| `userSkills` | 用户技能：用户的用户技能ID |

### 用户技能(`userSkill`)

| 属性 | 类型 | 适用于 | 描述 |
| --- | --- | --- | --- |
| `dateAchieved` | 字符串 | 两者 | 用户的技能习得日期。 日期采用ISO 8601格式：yyy-MM-ddTHH:mm:ss.fffZ |
| `dateCreated` | 字符串 | 两者 | 用户的技能兴趣创建日期。 日期采用ISO 8601格式：yyy-MM-ddTHH:mm:ss.fffZ |
| `pointsEarned` | 编号 | 两者 | 用户的技能点数 |

| 关系 | 目标/描述 |
| --- | --- |
| `learnerBadge` | userBadge：与用户技能关联的徽章 |
| `learningObject` | learningObject：用户的课程技能 |
| `skill` | 技能：技能描述 |
| `skillLevel` | skillLevel：用户的技能级别 |
| `user` | 用户：与此模型关联的学习者 |

### 用户通知(`userNotification`)

| 属性 | 类型 | 适用于 | 描述 |
| --- | --- | --- | --- |
| `actionTaken` | 布尔值 | 两者 | 用户是否已执行操作。 如果用户已执行操作，则该值为true |
| `channel` | 字符串 | 两者 | 用户的通信渠道。 目前，它支持管理员注册、自行注册和公告 |
| `dateCreated` | 字符串 | 两者 | 创建通知的日期。 日期采用ISO 8601格式：yyy-MM-ddTHH:mm:ss.fffZ |
| `message` | 字符串 | 两者 | 用户通知消息。 #idX、#typeX、#nameX是变量。 X可以是一个从0开始的数字。 对于每个X，在所有三个数组中都将有一个相应的实体 — modelIds、modelTypes和modelNames。 |
| `metadata` | 对象数组 | 两者 | 带有`id`和`type`的通知元数据条目；不是字符串数组 |
| `modelIds` | 阵列 | 两者 | 消息中引用的模型ID数组 |
| `modelNames` | 阵列 | 两者 | 消息中引用的模型名称数组 |
| `modelTypes` | 阵列 | 两者 | 消息中引用的模型类型数组 |
| `read` | 布尔值 | 两者 | 是否读取通知 |
| `role` | 字符串 | 两者 | 与通知关联的用户角色 |
| `announcement` | 对象 | 两者 | 公告对象：公告元数据 |

### 用户组(`userGroup`)

| 属性 | 类型 | 适用于 | 描述 |
| --- | --- | --- | --- |
| `dateCreated` | 字符串 | 两者 | 用户组的创建日期。 日期采用ISO 8601格式：yyy-MM-ddTHH:mm:ss.fffZ |
| `description` | 字符串 | 两者 | 用户组的说明 |
| `name` | 字符串 | 两者 | 用户组的名称 |
| `readOnly` | 布尔值 | 两者 | 用户组是否为只读；`true`表示该组不可编辑 |
| `state` | 字符串 | 两者 | 用户组的状态。 可能的值为活动值和已删除值 |
| `userCount` | 整数 | 两者 | \[强制]用户组中的用户数 |

### 模块等级(`userModuleGrade`)

| 属性 | 类型 | 适用于 | 描述 |
| --- | --- | --- | --- |
| `completed` | 布尔值 | 管理员 | 已完成 |
| `dateCompleted` | 字符串 | 管理员 | 完成日期 |
| `dateStarted` | 字符串 | 管理员 | 开始日期 |
| `dateSuccess` | 字符串 | 管理员 | 习得的日期 |
| `duration` | 整数 | 管理员 | 持续时间 |
| `highestScore` | 整数 | 管理员 | 最高原始分数 |
| `maxScore` | 整数 | 管理员 | 最高分数 |
| `minScore` | 整数 | 管理员 | 最小分数 |
| `score` | 整数 | 管理员 | 分数 |
| `started` | 布尔值 | 管理员 | 已开始 |
| `success` | 布尔值 | 管理员 | 已获得 |

| 关系 | 目标/描述 |
| --- | --- |
| `course` | 课程：模块级别的课程ID |
| `courseInstance` | 课程实例：模块级别的课程实例ID |
| `learner` | 用户：模块级别的学习者ID |
| `module` | courseModule：模块级别的模块ID |

### 外部游戏负载模型(`externalGamificationPoint`)

| 属性 | 类型 | 适用于 | 描述 |
| --- | --- | --- | --- |
| `eventTime` | 字符串 | 管理员 | 获得点数的时间戳（ISO 8601格式） |
| `points` | 整数 | 管理员 | 获得的点数（1到100000） |
| `source` | 字符串 | 管理员 | 获取点数的源系统（最多128个字符） |
| `userId` | 字符串 | 管理员 | 获得积分的用户的用户ID |

### 发现返回的帐户(`account`)

| 属性 | 类型 | 适用于 | 描述 |
| --- | --- | --- | --- |
| `catalogsVisible` | 布尔值 | 两者 | 学习者是否可以看到目录 |
| `complianceLabelDefaultValueId` | 整数 | 两者 | 为符合性标签设置的默认值ID |
| `currencyCode` | 字符串 | 管理员 | 帐户的币种代码。 学习者回答不返回此值 |
| `customDomain` | 字符串 | 两者 | 帐户自定义域 |
| `dateCreated` | 字符串 | 两者 | 在Adobe Learning Manager中创建帐户的日期。 日期采用ISO 8601格式：yyy-MM-ddTHH:mm:ss.fffZ |
| `disabledApps` | 设置 | 两者 | 此帐户禁用的应用程序集（例如：移动设备） |
| `elthorLocation` | 字符串 | 两者 | Elthor桌面应用程序的下载位置 |
| `enableAiCoach` | 布尔值 | Prime 中的讲师 | 如果启用，学习者将可以看到虚拟引导提示过滤器 |
| `enableCardIcons` | 布尔值 | 两者 | 是否为学习者启用卡片图标 |
| `enableCreditDuration` | 布尔值 | 两者 | 是否为帐户启用信用期限 |
| `enableECommerce` | 布尔值 | 两者 | 是否启用电子商务 |
| `enableEnhancedLp` | 布尔值 | 两者 | 此帐户中是否启用了增强学习计划 |
| `enableExternalLearning` | 布尔值 | 两者 | 是否为帐户启用外部学习 |
| `enableExternalSkills` | 布尔值 | 两者 | 是否启用外部技能 |
| `enableLaunchMode` | 布尔值 | 两者 | \[强制]是否启用启动模式 |
| `enableModulePreview` | 布尔值 | 两者 | 是否启用模块预览 |
| `enableOffline` | 布尔值 | 两者 | 为此帐户启用脱机报告 |
| `enableSidebar` | 布尔值 | 两者 | 是否启用侧边栏 |
| `enableSocialAsHome` | 布尔值 | 两者 | 社交是否为帐户的默认登陆页面 |
| `enableSocialLearning` | 布尔值 | 两者 | 管理员是否已启用社交学习 |
| `evcEnabled` | 布尔值 | Prime 中的讲师 | 如果启用，则学习者可以使用视频通道功能 |
| `expireSubmissionDuration` | 整数 | Prime 中的讲师 | 提交内容将在几天后过期 |
| `exploreSkills` | 布尔值 | 两者 | 是否启用技能探索 |
| `flexLPValidationsEnabled` | 布尔值 | 两者 | 检查是否启用了灵活学习计划验证，例如名额限制和注册截止日期 |
| `gamificationEnabled` | 布尔值 | 两者 | 是否对帐户启用了游戏 |
| `gradebookVisibleLearner` | 布尔值 | 两者 | 学习者是否可以看到gradebook |
| `hasExternalLearningSubmissions` | 布尔值 | Prime 中的讲师 | 学习者之前是否有任何外部学习提交内容 |
| `hideRetiredTrainings` | 布尔值 | 两者 | 是否对学习者隐藏已弃用的培训 |
| `lastSyncedDateCreatedForMagento` | 字符串 | 两者 | 上次同步中为Magento创建的日期 |
| `learnerLayout` | 字符串 | 两者 | 学习者布局类型（经典、沉浸式） |
| `lmsBaseUrl` | 字符串 | 两者 | lms的基本URL |
| `locale` | 字符串 | 两者 | 此帐户的默认区域设置 |
| `loginInBrowser` | 布尔值 | 两者 | 在移动应用程序中强制用户通过Web浏览器登录 |
| `loginUrl` | 字符串 | 两者 | 此帐户的登录URL |
| `logoStyling` | 字符串 | 两者 | 指定帐户的徽标样式 |
| `logoUrl` | 字符串 | 两者 | 此帐户的徽标URL |
| `moduleResetEnabled` | 布尔值 | 两者 | 为此帐户启用模块进度重置 |
| `multiItemCartEnabled` | 布尔值 | 两者 | 如果启用，学习者可以将多个项目添加到购物车并一起购买 |
| `multienrollmentEnabled` | 布尔值 | 两者 | 如果帐户启用了多注册 |
| `name` | 字符串 | 两者 | Adobe Learning Manager帐户名称 |
| `pageSetting` | 字符串 | 两者 | 显示类型的页面设置 |
| `personalizedPathEnabled` | 布尔值 | Prime 中的讲师 | 如果启用，学习者可以创建和管理个性化的学习路径 |
| `recommendationAccountType` | 字符串 | 两者 | 建议帐户类型（常规、CPE、LMS） |
| `reportingUserIdPreference` | 字符串 | 两者 | 在帐户级别定义用户标识符的报告首选项 — 指定在进行LMS报告API调用时使用user\_id、user\_uuid或user\_email |
| `shouldPreReqConsiderPassStatus` | 布尔值 | 两者 | 完成条件是否应考虑通过状态 |
| `showComplianceLabel` | 布尔值 | 两者 | 是否显示符合性标签 |
| `showEffectiveness` | 布尔值 | 两者 | 显示学习对象的有效性 |
| `showLoRatingInPlayer` | 布尔值 | 两者 | 如果需要在播放器中显示学习对象评级 |
| `showRating` | 布尔值 | 两者 | 是否启用学习对象评级 |
| `socialPostApprovalType` | 字符串 | 两者 | 社交帖子内容监管审批类型，即 自动、手动、无 |
| `subdomain` | 字符串 | 两者 | 此帐户的子域 |
| `themeData` | 字符串 | 两者 | 此帐户使用的主题URL数据 |
| `timeZoneCode` | 字符串 | 两者 | 此帐户的默认时区代码 |
| `viewType` | 字符串 | 两者 | 学习者视图类型 |
| `accountTerminologies` | 阵列 | 两者 | accountTerminal对象的数组：用户帐户中使用的术语 |
| `contentLocales` | 阵列 | 两者 | localizationMetadata对象的数组：此帐户支持的内容区域设置 |
| `extensions` | 阵列 | 两者 | \[enforced] nativeExtension对象的数组：已配置的本机扩展 |
| `filterPanelSetting` | 对象 | 两者 | filterPanelSetting对象：滤镜面板的设置 |
| `gamificationLevels` | 阵列 | 两者 | 游戏级别对象数组：此帐户的游戏级别 |
| `learnerHelpLinks` | 阵列 | 两者 | helpLink对象的数组：帐户帮助链接 |
| `prlCriteria` | 对象 | 两者 | prlCriteria对象：是否在帐户中启用PRL条件 |
| `templateResources` | 对象 | 两者 | \[enforced] templateResources对象：管理员为模板设置的学习者自定义插入字段 |
| `timeZones` | 阵列 | 两者 | 时区对象数组：此帐户支持的时区 |
| `uiLocales` | 阵列 | 两者 | localizationMetadata对象的数组：此帐户支持的UI区域设置 |

### 日历会话(`userCalendar`)

| 属性 | 类型 | 适用于 | 描述 |
| --- | --- | --- | --- |
| `course` | 字符串 | Prime 中的讲师 | \[已弃用]会话的课程名称。 使用`courseName` |
| `courseInstanceName` | 字符串 | Prime 中的讲师 | 会话的课程实例名称 |
| `courseName` | 字符串 | Prime 中的讲师 | 会话的课程名称 |
| `courseType` | 字符串 | Prime 中的讲师 | 课程类型：在线、F2F、混合、VC或活动 |
| `dateEnd` | 字符串 | Prime 中的讲师 | 会话的计划结束日期。 日期采用ISO 8601格式：yyy-MM-ddTHH:mm:ss.fffZ |
| `dateStart` | 字符串 | Prime 中的讲师 | 会话的计划开始日期。 日期采用ISO 8601格式：yyy-MM-ddTHH:mm:ss.fffZ |
| `enrolled` | 布尔值 | Prime 中的讲师 | 学习者是否注册了包含会话的课程 |
| `enrolledToCourseInstance` | 布尔值 | Prime 中的讲师 | 学习者是否已注册包含会话的课程实例 |
| `instructorNames` | 阵列 | Prime 中的讲师 | 会话讲师的姓名。 仅适用于VC会话。 讲师可以在Adobe Learning Manager外部 |
| `location` | 字符串 | Prime 中的讲师 | 会话的位置。 当文件室管理可供帐户使用时的文件室名称 |
| `month` | 整数 | Prime 中的讲师 | 会话所属的日历月 |
| `quarter` | 整数 | Prime 中的讲师 | 基于帐户管理员设置中配置的财务开始日期，选择此季度 |
| `sessionName` | 字符串 | Prime 中的讲师 | 会话名称 |

| 关系 | 目标/描述 |
| --- | --- |
| `containerLO` | learningObject：包含其他学习对象的学习对象 |
| `course` | learningObject：会话过程 |
| `instructors` | 用户：会话讲师 |
| `room` | 会议室：会议室。 在为帐户启用会议室管理时填充 |

### 用户设置(`userSetting`)

| 属性 | 类型 | 适用于 | 描述 |
| --- | --- | --- | --- |
| `type` | 字符串 | Prime 中的讲师 | 设置组。 `dnd`是操作返回的唯一组 |
| `dndSetting.blockDirectEmail` | 布尔值 | Prime 中的讲师 | `true`阻止直接电子邮件，`false`取消阻止它们 |
| `dndSetting.blockDirectReportsEmail` | 布尔值 | Prime 中的讲师 | `true`阻止直销电子邮件，`false`取消阻止它们 |
| `dndSetting.blockEscalationEmailToMgr` | 布尔值 | Prime 中的讲师 | `true`阻止升级电子邮件，`false`取消阻止它们 |
| `dndSetting.blockSkipLevelReportsEmail` | 布尔值 | Prime 中的讲师 | `true`阻止跳过级别报告电子邮件，`false`取消阻止它们 |

资源`id`是学习者的用户ID，后跟`_setting`。 那个没有关系。

### 资源等级(`learningObjectResourceGrade`)

| 属性 | 类型 | 适用于 | 描述 |
| --- | --- | --- | --- |
| `completed` | 布尔值 | Prime 中的讲师 | 学习对象资源的评分是否已完成 |
| `dateCompleted` | 字符串 | Prime 中的讲师 | 完成资源登记的日期。 日期采用ISO 8601格式：yyy-MM-ddTHH:mm:ss.fffZ |
| `dateStarted` | 字符串 | Prime 中的讲师 | 资源登记的开始日期。 日期采用ISO 8601格式：yyy-MM-ddTHH:mm:ss.fffZ |
| `dateSuccess` | 字符串 | Prime 中的讲师 | 资源登记的成功日期。 日期采用ISO 8601格式：yyy-MM-ddTHH:mm:ss.fffZ |
| `duration` | 编号 | Prime 中的讲师 | 在资源上花费的时间（秒） |
| `hasPassed` | 布尔值 | Prime 中的讲师 | 是否传递了资源注册 |
| `highestScore` | 编号 | Prime 中的讲师 | 在资源注册中获得的最高分数 |
| `maxScore` | 编号 | Prime 中的讲师 | 资源注册中可达到的最高分数 |
| `progressPercent` | 整数 | Prime 中的讲师 | 资源登记的进度百分比 |
| `score` | 编号 | Prime 中的讲师 | 在资源注册中取得的分数 |

| 关系 | 目标/描述 |
| --- | --- |
| `loResource` | learningObjectResource：级别的学习对象资源（模块） |

### 忽略不安全的假设的解释说明

- 阅读他人个人资料的学习者可能无法收到个人字段，如电子邮件、唯一ID、角色、自定义字段、个人资料或经理。 可用的信息取决于呼叫者和允许的个人资料视图。 读取实际返回的字段和关系；请求相关信息并不授权公开披露。
- 公共用户模型中的活动字段密钥为&#x200B;**字段**。 在JSON负载中发送`fields`，而不是`activeFields`。 `fields`和`metadata`是不同的结构，可能受帐户控制。
- GET/user没有路径ID并解析调用方。 /users/{id}GET上的path ID不会选择“当前用户”，除非它实际上是调用方的ID。
- 注册状态值以大写形式发布，例如ENROLLED、STARTED、COMPLETED、WAITING、PENDING\_APPROVAL和EXPIRED。 它们不是小写学习者搜索过滤器词汇。
- 注册&#x200B;**lastAccessDate**&#x200B;表示访问课程内容的最后日期，而不是最近内容视图的时间戳。 不要将其重新标记为“上次登录”或“上次活动”。
- 不支持通过此处记录的注册PATCH进行任意写入的progressPercent、score、hasPassed、state、完成日期和类似的可读注册字段。
- userBadge.assertionUrl是断言JSON，而不是烘焙的徽章图像或PDF。 读取modelType和链接的模型关系，而不是拆分userBadge ID。 可能缺少到期/断言字段。
- 技能兴趣记录不能包含已获得的userSkill。 用户技能获得的点数不是用户的一般游戏余额，而是技能获得的积分。 当兴趣/进度记录未变成已习得的技能时，userSkill.dateAchieved可能不存在。
- 通知消息可以包含绑定到modelIds/modelTypes/modelNames的索引占位符(#idX、#typeX、#nameX)。 保留信件并转义呈现的文本/链接；请勿将不受信任的通知文本呈现为可执行HTML。
- 在发现期间返回的帐户资源是帐户元数据，而不是重新登录、用户角色、同意或访问每个用户记录的证明。 将帐户关联视为敏感信息，并在之后验证经过身份验证的实际帐户上下文。
- 某些发布的说明是通用的。 使用资源上下文来解释字段，而不是依赖其描述中的单个名词。
- 引用中标记为\[enforced]的字段将排除在响应之外，除非您使用`enforcedFields`查询参数请求这些字段，例如`enforcedFields[learningObjectInstanceEnrollment]=progressPercent`（一种资源类型的字段名称列表，以逗号分隔）。 某些加标签的字段仍然没有被请求返回，因此将它们视为可选字段。 它们也可能不可用、依赖于功能或仅是链接，而不是完全包括的资源。 任何分析器都不应假定在每个响应上填充所有相关资源。
- externalGamificationPoint模型表不会更改终结点的&#x200B;**平面请求正文**；不要仅包装它，因为字段列表渲染了资源模型。

## 端点1

**GET/用户**

阅读通过身份验证的呼叫者的用户个人资料。 这是用于确定与当前令牌相关联的实际用户ID/帐户关系的首选引导调用。

| 上下文 | 权限 | 广告费 |
| --- | --- | --- |
| Prime 中的讲师 | 学习者:read | 15转/分钟 |
| 管理员 | 管理员:read | 未发布 |

### 参数

| 参数 | 位置/类型 | 必需/默认 | 适用于 | 含义/允许的值 |
| --- | --- | --- | --- | --- |
| `include` | 查询/字符串 | 可选 | 两者 | 要返回给用户的相关资源，如`manager`和`account` |

### 行为和依赖关系

没有目标ID或用户ID查询选择器。 这两个角色都可以请求受支持的用户关系，例如经理和帐户。 同一用户在不同帐户中可以具有不同的用户ID或帐户上下文；不要仅通过浏览器提供的电子邮件识别呼叫者。

**成功：**&#x200B;数据下的用户资源，以及请求和可用时包含的资源。 对后续的学习者自学调用使用此返回的标识。 不等于在返回的角色数组中拥有管理员角色与拥有管理OAuth权限的当前请求相等。

**失败/警告：**&#x200B;无效的令牌/有效范围、无效/深度包含、区域/帐户上下文错误、相关记录不可用。 保持自我配置文件数据的私密性；缓存的配置文件/角色更改需要重新验证以适合应用程序。

### 解决请求错误

1. 检查响应状态/消息，并按照[排除错误](#troubleshoot-errors)中的匹配步骤操作。 在重试之前确认终结点权限并请求示例。
2. 让集成管理员确认应用程序权限，然后让管理员确认登录的用户和帐户。
3. 发生个人资料错误或令牌错误，无需更改作者内容。

### 示例

```http
GET https://learningmanager.adobe.com/primeapi/v2/user?include=manager,account
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## 端点2

**GET/userGroups/{userGroupId}/users**

检索一个有效用户组的成员。 这种关系的方向仅供管理员使用；不同于询问学习者所属的组。

| 上下文 | 权限 | 广告费 |
| --- | --- | --- |
| Prime 中的讲师 | 不支持 | 不适用 |
| 管理员 | 管理员:read | 未发布 |

### 参数

| 参数 | 位置/类型 | 必需/默认 | 适用于 | 含义/允许的值 |
| --- | --- | --- | --- | --- |
| `include` | 查询/字符串 | 可选 | 管理员 | 与每个用户一起返回的相关资源，如`manager` |
| `userGroupId` | 路径/字符串 | 必填项 | 管理员 | 必须检索其用户的用户组的ID |
| `page[offset]` | 查询/整数 | 可选；`0` | 管理员 | 要在页面中显示的记录的起始索引 |
| `page[limit]` | 查询/整数 | 可选；`10` | 管理员 | 每页显示的最大记录数。 API引用表示的最大值为10；未使用`include`时，最多可以接受100个 |
| `sort` | 查询/字符串 | 可选；`"id"` | 管理员 | 要应用于结果的排序类型。 允许： `id`，`-id` |

### 行为和依赖关系

- userGroupId必须标识授权帐户中的有效组。 该API拒绝具有BAD\_REQUEST和“Invalid userGroupId”的无效组。
- 偏移分页已发布。 默认排序是id；使用id或 — id。 如果未启用帐户兼容性，则可能会拒绝旧名称排序。
- 包括请求使用用户模型的关系，而不是此用户列表上的虚构用户关系。
- 静态/自定义、规则派生和外部配置文件填充可能会影响成员资格。 成功的组读取不是注册分配，不会更改目录共享。

**成功：**&#x200B;用户资源列表。 **典型失败：**&#x200B;学习者角色、缺少/无效的组ID、错误的页面值、包含错误、已弃用/无效的排序。 没有为此终结点发布任何光标。

### 解决请求错误

1. 检查响应状态/消息，并按照[排除错误](#troubleshoot-errors)中的匹配步骤操作。 在重试之前确认终结点权限并请求示例。
2. 让管理员在管理员UI中确认该组及其成员。 使用为该帐户返回的组ID。
3. 组标识、成员资格或寻呼错误不需要更改作者。

### 示例

```http
GET https://learningmanager.adobe.com/primeapi/v2/userGroups/210/users?page[offset]=0&page[limit]=10&sort=id&include=manager
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## 端点3

**GET/users**

在有效的呼叫者允许的目录/游戏上下文中列出帐户用户。 学习者响应不是完整的管理目录导出。

| 上下文 | 权限 | 广告费 |
| --- | --- | --- |
| Prime 中的讲师 | 学习者:read | 15转/分钟 |
| 管理员 | 管理员:read | 500 rph |

### 参数

| 参数 | 位置/类型 | 必需/默认 | 适用于 | 含义/允许的值 |
| --- | --- | --- | --- | --- |
| `include` | 查询/字符串 | 可选 | 两者 | 与每个用户一起返回的相关资源，如`manager`和`account` |
| `page[offset]` | 查询/整数 | 可选；`0` | 两者 | 要在页面中显示的记录的起始索引。 受偏移上限约束（请参阅下文） |
| `page[limit]` | 查询/整数 | 可选；`10` | 两者 | 每页显示的最大记录数。 API引用表示的最大值为10；未使用`include`时，最多可以接受100个 |
| `page[cursor]` | 查询/字符串 | 可选 | 两者 | 上一页返回的光标。 由具有`sort=id`或`sort=-id`的管理员使用 |
| `sort` | 查询/字符串 | 可选；`"id"` | 两者 | 要应用于结果的排序类型。 允许： `id`，`-id` |
| `filter` | 查询/字符串 | 可选 | 两者 | 选择“`gamification`”以获取`userId`所指定用户周围的10个用户。 选择“`gamificationAll`”获取当前学习者范围内的所有用户。 允许： `gamification`，`gamificationAll` |
| `userId` | 查询/字符串 | 可选 | 两者 | 根据其权限，可检索其关联游戏用户的用户ID。 仅当在`filter`参数中选择了`gamification`时，此字段才有效 |
| `ids` | 查询/数组 | 可选 | 两者（用户ID）；管理员（`email:`和`uuid:`表单） | 逗号分隔的用户标识符。 学习者或管理员可以发送用户ID。 在管理员上下文中，每个值也可以是`email:<email address>` （例如`email:jordan.lee@example.com`）或`uuid:<user unique ID>` （例如`uuid:emp102029`），并且一个请求中可以混合不同形式的值。 学习者令牌无法使用`email:`或`uuid:`表单。 仅当帐户启用了UUID时才使用`uuid:`值。 在非帐户中，`uuid:`值将从查找中删除，响应在其`meta`信息中包含标题为`Failed to load some resources`的警告；它们不会报告为无效ID。 `filter`和`userId`不能用于此字段。 提供此字段时，不遵守`page[offset]`和`page[limit]`。 最大10个值 |

### 筛选规则和可见性

| 查询表单 | 含义/限制 |
| --- | --- |
| 无过滤器 | 当前帐户/角色中的普通可见用户列表 |
| filter=游戏 | 围绕用户玩游戏的邻居/上下文；返回的集合/顺序/分页不是通用的目录子集 |
| filter=gamificationAll | 尽管显示在管理字段列表中，但仅限学习者上下文 |
| userId=`<id>` | 仅允许使用游戏过滤器；它不是普通的“查找一个用户”选择器 |
| ids=\&lt;最多10个值> | 按用户ID直接进行批量查找；管理员也可以使用`email:<email>`或`uuid:<unique ID>`（`uuid:`表单需要启用了UUID的帐户）。 无法在API中与userId或筛选器组合使用 |
| filter=gamificationAll plus userId | 已拒绝 |

对于学习者，API会考虑目录发现是否可通过游戏/社交功能和学习者的用户群进行访问。 外部用户可见性可以由注册配置文件限制。 请勿将其简化为“学习者可以读取所有人”或“学习者只能看到自己”。 成功的空列表可以是刻意的可见性结果，而不是坏标记。 作者/讲师可见性异常适用于`GET /users/{id}`，不适用于此列表。

学习者看到其他用户配置文件时，仍可以删除敏感字段。 游戏保密性和范围设置可以进一步更改可见的排行榜。 请勿通过计数差异推断机密用户，或将限定范围的列表重新发布为全球公共排行榜。

### 分页、排序和响应

- 仅具有偏移的&#x200B;**学习者**&#x200B;页面；学习者不使用光标。
- **管理员**&#x200B;只有在`sort`为`id`或`-id`且未提供`ids`的情况下才能使用光标进行分页。 否则使用offset。
- **偏移上限：**&#x200B;默认最大偏移为500，帐户可以具有不同的值。 较大的偏移量会返回`BAD_REQUEST`，并显示消息“支持的页面偏移量值为N”。 当提供`ids`时，该检查也适用。
- **排序：**&#x200B;当前排序值为`id`和`-id`。 `name`和`-name`被拒绝，除非为帐户启用了旧版名称排序。
- 游戏路径可以有自己的基于点数的排序，不受支持的偏移/滤镜组合可能会显示为元数据警告，而不是干净的仅资源响应。

**成功：**&#x200B;个用户数据数组，可选的包含资源和链接/meta。 将返回的ID与您请求的ID进行比较；直接ID不会免除隐私检查。 **失败：**&#x200B;个ID加上用户ID/过滤器、管理员下的gamificationAll、无过滤器的用户ID、偏移量/限制/ID计数过多、排序/包含无效、角色不足或用户不可用。

### 解决请求错误

1. 检查响应状态/消息，并按照[排除错误](#troubleshoot-errors)中的匹配步骤操作。 在重试之前确认终结点权限并请求示例。
2. 要求管理员确认用户数量、外部个人资料（如适用）和游戏/社交可见性设置。
3. 对于课程作者个人资料，请确认相关课程可供学习者使用；请勿公开隐藏的配对字段。

### 示例

```http
GET https://learningmanager.adobe.com/primeapi/v2/users?page[limit]=10&sort=id&include=manager
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users?filter=gamificationAll&page[limit]=10
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users?ids=48213,48214
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

按唯一ID查找用户（`:`编码为`%3A`）：

```http
GET https://learningmanager.adobe.com/primeapi/v2/users?page[offset]=0&page[limit]=10&sort=id&ids=uuid%3Aemp102029
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

按电子邮件地址查找两个用户（值之间用逗号分隔，编码为`%2C`，`@`编码为`%40`）：

```http
GET https://learningmanager.adobe.com/primeapi/v2/users?page[offset]=0&page[limit]=10&sort=id&ids=email%3Ajordan.lee%40example.com%2Cemail%3Acasey.chen%40example.com
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

在一个请求中查找同时具有用户ID、电子邮件地址和唯一ID的用户：

```http
GET https://learningmanager.adobe.com/primeapi/v2/users?page[offset]=0&page[limit]=10&sort=id&ids=48213%2Cemail%3Acasey.chen%40example.com%2Cuuid%3Aemp102029
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## 端点4

**POST/users**

创建一个内部用户。 这是管理配置写入，而不是匿名自行注册、批量CSV导入或外部个人资料注册。

| 上下文 | 权限 | 广告费 |
| --- | --- | --- |
| Prime 中的讲师 | 不支持 | 不适用 |
| 管理员 | 管理员:write | 未发布 |

### 参数

没有路径或查询参数；请发送下面的JSON正文。

### 必填和可选的有效负载字段

| 位置 | 要求 | 含义 |
| --- | --- | --- |
| 数据 | 所需对象 | JSON:API-style包装器 |
| data.type | 必需；用户 | 选择用户模型 |
| data.id | 必须不存在 | API会分配用户ID；但会拒绝预填充 |
| data.attributes.email | 必填项 | 有效的唯一用户电子邮件；身份策略和现有用户可能导致冲突。 始终发送它：空白电子邮件被拒绝，并显示“用户的电子邮件无效”。 |
| data.attributes.name | 必填项 | 用户显示名称 |
| data.attributes.userType | 必填；**内部**（大写） | EXTERNAL被拒绝。 另一个字母大小写（如`Internal`）中的值也会用HTTP 400拒绝，并显示消息“UserType应仅为INTERNAL”。 响应返回`Internal` |
| data.attributes.state | 忽略“活动”默认值，或提供“活动”值 | 新用户被此API限制为“活动” |
| 支持的配置文件/字段/元数据和经理关系 | 帐户/工作流程相关 | 其他必需的活动字段、标识符策略、经理有效性以及负责这些详细信息的系统的所有权仍适用 |

已发布的基本API引用调用了三个必填属性：email、name、userType。 不要将该最小值描述为保证每个帐户都接受一个用户，而不接受其必需的活动字段/唯一的标识符或连接器策略。 UI的入门/注册/欢迎电子邮件工作流程与API的基本验证不同；仅创建成功并不能证明人员完成了身份验证、电子邮件验证或所有注册步骤。

**成功：** API返回用户资源（通常此处为HTTP 200，而不是假定为通用201）。 保留返回的ID。 不要假定一个请求会自动分配任意管理员角色或在内容中注册用户。

**常见问题：**&#x200B;缺少必需值、电子邮件无效、现有电子邮件或唯一ID、`EXTERNAL`而不是`INTERNAL`、调用方提供的ID或配置文件值不受支持。 重复电子邮件、重复的唯一ID或活动字段中的无效字符都会返回HTTP 400 `ERROR_GENERIC`，其中显示相同消息：“电子邮件ID或UUID已经存在或活动字段中存在无效字符”。因此，请检查所有这些原因。 让管理员确认所需的配置文件和必填字段。 身份冲突返回HTTP 400，而不是HTTP 409。

**重试安全性：**&#x200B;这不是可安全重复的已记录创建或更新请求。 在创建用户后的第二步中附加了角色，因此延迟失败的请求可能会留下没有预期角色存在的用户。 在超时或延迟失败后，先通过授权支持的查找/导出工作流解析用户是否已存在，然后再发出另一个创建请求。 请勿使用帐户发现端点来代替用户授权或完成重复解决方案逻辑。

### 解决请求错误

1. 检查响应状态/消息，并按照[排除错误](#troubleshoot-errors)中的匹配步骤操作。 在重试之前确认终结点权限并请求示例。
2. 要求管理员检查用户>内部、现有电子邮件/唯一ID、必填的活动字段以及配置文件所有者。
3. 无需更改作者内容。 在重试之前确认是否已创建用户。

### 示例

#### 创建内部测试用户

**测试前：**&#x200B;选择&#x200B;**管理员**&#x200B;并授权给`admin:write`。 使用您控制的唯一电子邮件地址替换示例电子邮件。 如果&#x200B;**管理员>用户**&#x200B;需要活动字段、唯一标识符或经理，请使用帐户中的值。 请勿将用户ID添加到正文。

```http
POST https://learningmanager.adobe.com/primeapi/v2/users
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**请求正文示例(JSON)**

```json
{
  "data": {
    "type": "user",
    "attributes": {
      "email": "jordan.lee@example.com",
      "name": "Jordan Lee",
      "userType": "INTERNAL"
    }
  }
}
```

**检查结果：**&#x200B;检查新用户ID的响应。 用于以后的测试。

## 端点5

**GET/users/{email}/accounts**

发现与电子邮件地址关联的ALM帐户。 这是帐户选择元数据发现，而不是用户登录、帐户创建操作或管理用户搜索。

| 上下文 | 权限 | 广告费 |
| --- | --- | --- |
| Prime 中的讲师 | 无特定于角色的范围（API引用声明不需要身份验证检查） | 15转/分钟 |
| 管理员 | 无特定于角色的范围（API引用声明不需要身份验证检查） | 未发布 |

### 参数

| 参数 | 位置/类型 | 必需/默认 | 适用于 | 含义/允许的值 |
| --- | --- | --- | --- | --- |
| `email` | 路径/字符串 | 必填项 | 两者 | 为其请求帐户的用户的电子邮件 |
| `onlyActive` | 查询/布尔值 | 可选；`true` | 两者 | 仅限活动帐户 |
| `socialEnabledAccounts` | 查询/布尔值 | 可选；`false` | 两者 | 已启用社交的帐户 |

### 身份验证和隐私边界

API引用声明此操作不需要身份验证检查，并且不声明作用域。 即便如此，也可应用您自己的网关和网络控件，并且仅将帐户查找用作应用程序支持的帐户选择工作流程的一部分。 下面的示例在没有授权标头的情况下发送；仅当您的网关需要授权标头时才添加授权标头。 返回的帐户关联不是登录或读取该人员配置文件的权限。 从电子邮件枚举Protect查找。

将电子邮件编码为一个路径段：将`+`编码为`%2B`，将`@`编码为`%40`，并保留其他有效字符。 `onlyActive`默认为true；`socialEnabledAccounts`默认为false。 过滤器将选择返回的帐户关联/功能，而不是电子邮件地址是否同意数据泄露。

**成功：**&#x200B;帐户资源列表。 一个人可能具有多个关联；请勿选择第一个帐户，或跨帐户采用相同的用户ID。 在通过支持的登录/OAuth流程进行选择后，重新建立经过身份验证的用户/帐户上下文。

**失败/警告：**&#x200B;电子邮件格式错误或编码不正确、请求值不受支持、网关限制、后端不可用和关联结果为空。 不要假设404或电子邮件存在保证。 Protect可根据帐户/电子邮件枚举进行操作，避免不必要地记录带有电子邮件的URL，并仅披露最低帐户选择信息。

在请求特定于用户的信息之前，请完成支持的登录流程。

### 解决请求错误

1. 检查响应状态/消息，并按照[排除错误](#troubleshoot-errors)中的匹配步骤操作。 在重试之前确认终结点权限并请求示例。
2. 让管理员确认预期的帐户关联和电子邮件，然后使用支持的帐户选择/登录工作流程。
3. 无需更改作者。 帐户关联不会建立已登录用户。

### 示例

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/jordan.lee%2Btraining%40example.com/accounts?onlyActive=true&socialEnabledAccounts=false
Accept: application/vnd.api+json;charset=UTF-8
```

## 端点6

**DELETE/users/{id}**

通过管理生命周期操作删除已识别的ALM用户。 将其视为具有破坏性的帐户 — 用户更改，包括下游注册、报告和身份含义。

| 上下文 | 权限 | 广告费 |
| --- | --- | --- |
| Prime 中的讲师 | 不支持 | 不适用 |
| 管理员 | 管理员:write | 未发布 |

### 参数

| 参数 | 位置/类型 | 必需/默认 | 适用于 | 含义/允许的值 |
| --- | --- | --- | --- | --- |
| `id` | 路径/字符串 | 必填项 | 管理员 | 要删除的用户的ID，受权限约束 |

### 行为和保障

- 将ALM在正确帐户中返回的ID作为目标；不要将电子邮件映射到任意缓存的跨帐户ID。
- 此处未发布JSON正文或删除模式/清除标志。
- 成功删除用户将返回&#x200B;**HTTP 204 No Content**。 接受成功状态，而不尝试将空正文解析为JSON。
- 删除是软删除。 已删除的用户无法再通过API进行更新或注册。
- 此终结点&#x200B;**不是已记录的不可逆的隐私清除**，不是删除人员的Adobe ID，也不是所有历史学习/报告数据消失的证据。 清除是一个独立的管理员步骤；请根据需要使用支持的保留和清除工作流程。
- 与上游身份/HR/连接器所有者协调，以便以后的同步不会重新创建或意外地更改已删除的帐户用户。 在执行前确认保留和审核要求。

**常见问题：**&#x200B;权限不正确、帐户策略阻止操作、持有经理角色的用户（用`INCORRECT_FIELD_VALUE`“无法删除经理”拒绝）或未知用户（HTTP 400“找不到用户。”）。 后两种操作不是临时性的，因此不要在未更改的情况下重试。 如果请求的结果不确定，请在重试之前让管理员检查用户的当前状态。 使用受支持的管理保留/清除流程满足永久擦除要求。

### 解决请求错误

1. 检查响应状态/消息，并按照[排除错误](#troubleshoot-errors)中的匹配步骤操作。 在重试之前确认终结点权限并请求示例。
2. 让管理员确认用户中的正确人员，并与任何连接的身份系统协调计划删除。
3. 无需更改作者内容。 用户删除与不可逆清除是分开的。

### 示例

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/users/48213
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## 端点7

**GET/users/{id}**

按ID读取特定用户。 尽管有一般性的摘要引用了“当前用户”，但路径标识了一个显式目标；GET/user是明确的自配置文件操作。

| 上下文 | 权限 | 广告费 |
| --- | --- | --- |
| Prime 中的讲师 | 学习者:read | 15转/分钟 |
| 管理员 | 管理员:read | 500 rph |

### 参数

| 参数 | 位置/类型 | 必需/默认 | 适用于 | 含义/允许的值 |
| --- | --- | --- | --- | --- |
| `include` | 查询/字符串 | 可选 | 两者 | 要返回给用户的相关资源，如`manager`和`account` |
| `id` | 路径/字符串 | 必填项 | 两者 | 正在请求其数据的用户的ID，受权限约束 |

### 角色和字段可见性

管理员读取操作在授权帐户中进行。 其他用户的学习者读取受用户发现/对等可见性规则的限制，包括相关作者/讲师、内部/外部填充和注册配置文件逻辑。 已知ID不授予访问权限。

当非管理员角色读取其他用户的配置文件时，将删除以下字段： `email`、`userUniqueId`、`timeZoneCode`、`uiLocale`、`contentLocale`、`userType`、`roles`、`fields`、`metadata`、`profile`、`lastLoginDate`和`manager`。 未删除`account`关系。 在API引用的两个角色视图中均会出现相同的广义用户模型，因此不要仅仅因为用户资源本身可见就假定这些字段存在。

**成功：**&#x200B;数据和允许的包含资源下有一个用户资源。 **失败/警告：**&#x200B;帐户/区域错误、不可用或不可见用户、包含无效、作用域不受支持以及部分相关数据不可用。 使用HTTP 400而不是统一的404报告缺失/不可见资源；请使用实际的错误正文和状态。

请勿使用“包含”或“选定”字段作为绕过配对帐户隐私的方法。 缓存键必须包含经过验证的上下文，而不仅仅是目标用户ID。

### 解决请求错误

1. 检查响应状态/消息，并按照[排除错误](#troubleshoot-errors)中的匹配步骤操作。 在重试之前确认终结点权限并请求示例。
2. 让管理员确认目标配置文件和预期的可见性。 学习者查看同事时可能会忽略个人字段。
3. 通常不需要更改作者内容；请使用允许的个人资料信息。

### 示例

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213?include=manager,account
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## 端点8

**PATCH/users/{id}**

修改具有特定于角色的字段权限的现有用户。 负载是JSON:API-style用户资源，不是平面对象并且不是JSON修补程序操作数组。

| 上下文 | 权限 | 广告费 |
| --- | --- | --- |
| Prime 中的讲师 | 学习者:write | 10转/分钟 |
| 管理员 | 管理员:write | 未发布 |

### 参数

| 参数 | 位置/类型 | 必需/默认 | 适用于 | 含义/允许的值 |
| --- | --- | --- | --- | --- |
| `id` | 路径/字符串 | 必填项 | 两者 | 要修改的用户的ID，受权限约束 |

### 所需的负载和身份检查

| 字段 | 规则 |
| --- | --- |
| data.type | 用户 |
| data.id | 必需；必须完全等于路径id |
| data.attributes | 仅预期的支持更改 |
| attributes.email，非空时 | 必须通过电子邮件验证；学习者可编辑性仍受到限制 |
| relationship.manager（如果获得授权/受支持） | 用户资源标识符，而不是经理显示名称 |

此操作从未应用&#x200B;**`state`。** 对于这两个角色，正文中的`state`值都将被忽略，因此PATCH无法激活、挂起或停用用户。 一个保护是无法更新已删除的用户（HTTP 400 `OBJECT_DOESNT_EXIST`“无法更新已删除的用户。”）。 请勿对生命周期更改使用PATCH。

### 学习者与管理员可编辑字段

管理员PATCH **不是学习者PATCH的超集**。 每个角色可以更改一组不同的字段。

| 上下文 | 行为 |
| --- | --- |
| 学习者路径ID不是自己 | 使用HTTP 401 `UNAUTHORIZED_ACCESS`拒绝，“登录用户与请求的用户不同！” |
| 学习者基本首选项 | 学习者可以在自己的配置文件中更新bio、uiLocale、contentLocale、timeZoneCode、enrollOnClick和preferredResolution |
| 学习者字段/元数据 | 根据帐户支持的自我更新行为设置条件；可以异步处理。 不要承诺每个活动字段都可供学习者编辑 |
| 学习者姓名/电子邮件/角色/经理/状态，以及其他已读字段 | API引用中的主要示例不是经过批准的字段列表；不要承诺可通过学习者PATCH编辑此类列表 |
| 管理员 | 可以设置&#x200B;**name**、**email**、**配置文件**、**preferredResolution**、**enrollOnClick**、**userUniqueId**（当唯一ID功能关闭时静默忽略）、**fields**（仅为该帐户启用的字段，否则`INCORRECT_FIELD_VALUE`；值由字段合并）、**元数据**（替换整个映射）、**经理**（必须存在，且不得删除不是用户；对于自行注册、外部注册或root用户，无法更改此项）以及&#x200B;**角色**（请参阅以下段落）。 管理员PATCH忽略bio、uiLocale、contentLocale、timeZoneCode、avatarUrl、userType和state，忽略的属性不会导致错误 |

**请求中的角色。** 使用角色名称`Admin`、`Author`和`Integration Admin`（字母大小写不重要）。 请求中不接受响应中出现的标签`Administrator`和`Integration Administrator`：它们返回标题为`Incorrect field value`的HTTP 400以及消息“某些角色不存在且无法设置”。 一个非空的`roles`列表&#x200B;**替换**&#x200B;这三个角色的集合，因此该用户保留并且您从列表中删除的角色将被删除。 发送`Learner`无效。 添加`Manager`将返回HTTP 400，并显示消息“无法从角色字段添加经理角色。”，并且也无法通过此字段添加`Instructor`。 只能为内部用户授予或撤销管理员。 请始终先阅读用户的当前角色，然后发送您要保留的完整列表。

将字段留出或将其设置为`null`不一定能清除该字段。 更新首选项或活动字段后，再次阅读配置文件以确认新值。 活动字段更改可能需要一些时间才能显示。

**成功：**&#x200B;用户资源；通过适当授权的读回验证预期的可写值。 **失败：**&#x200B;缺少正文/数据/ID、正文/路径ID不匹配、电子邮件/类型/关系无效、学习者身份错误、冲突或活动字段无效、作用域不足、上游验证或在更改后重新加载响应失败。 如果在写入后重新加载失败，请重新读取用户，而不是盲目地重新提交身份更改。 如果电子邮件或唯一ID重复，或者活动字段中的字符无效，则返回HTTP 400 `ERROR_GENERIC`，并显示“电子邮件ID或UUID已经存在或者活动字段中的字符无效”消息。

### 解决请求错误

1. 检查响应状态/消息，并按照[排除错误](#troubleshoot-errors)中的匹配步骤操作。 在重试之前确认终结点权限并请求示例。
2. 要求管理员检查编辑配置文件、帐户状态、必填字段以及管理这些值的系统。
3. 无需更改作者。 在重放配置文件更改之前确认更新结果。

### 示例

#### 更新您的测试学习者配置文件

**测试前：**&#x200B;选择&#x200B;**学习者**&#x200B;并授权给`learner:write`。 对同一已登录学习者运行具有学习者读取访问权限的`GET /user`。 将路径中的`48213`和`data.id`替换为该调用的ID。

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/users/48213
Authorization: Bearer <learner-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**请求正文示例(JSON)**

```json
{
  "data": {
    "id": "48213",
    "type": "user",
    "attributes": {
      "bio": "Learning Manager test profile"
    }
  }
}
```

**检查结果：**&#x200B;再次阅读学习者个人资料以确认简历。

#### 更新测试用户上的帐户定义字段

**测试前：**&#x200B;选择&#x200B;**管理员**&#x200B;并授权给`admin:write`。 使用测试用户。 询问管理员在&#x200B;**管理员>用户**&#x200B;中启用了哪些活动字段，以及他们接受哪些值。 将这两个位置中的`48213`替换为测试用户的ID，将`<enabledFieldName>`和`<value>`替换为启用的字段名称和允许的值。 未为该帐户启用的字段将返回`INCORRECT_FIELD_VALUE`。

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/users/48213
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**请求正文示例(JSON)**

```json
{
  "data": {
    "id": "48213",
    "type": "user",
    "attributes": {
      "fields": {
        "<enabledFieldName>": "<value>"
      }
    }
  }
}
```

**检查结果：**&#x200B;再次使用`GET /users/{id}`读取用户以确认字段值。 对活动字段的更改可能需要一些时间才能显示。

## 端点9

**GET/users/{id}/enrollments**

使用管理读取列出指定用户的学习对象实例注册。 学习者令牌无法使用此端点，即使路径ID是其自己的也是如此。

| 上下文 | 权限 | 广告费 |
| --- | --- | --- |
| Prime 中的讲师 | 不支持 | 不适用 |
| 管理员 | 管理员:read | 500 rph |

### 参数

| 参数 | 位置/类型 | 必需/默认 | 适用于 | 含义/允许的值 |
| --- | --- | --- | --- | --- |
| `include` | 查询/字符串 | 可选 | 管理员 | 每次注册时返回的相关资源，如`learningObject`和`loInstance` |
| `id` | 路径/字符串 | 必填项 | 管理员 | 请求注册的用户的ID，受权限约束 |
| `page[cursor]` | 查询/字符串 | 可选 | 管理员 | 上一页返回的光标 |
| `page[limit]` | 查询/整数 | 可选；`10` | 管理员 | 每页显示的最大记录数。 API引用表示的最大值为10；未使用`include`时，最多可以接受100个 |
| `filter.loTypes` | 查询/数组 | 可选；`"course"` | 管理员 | 根据学习对象的类型进行筛选。 允许： `course`、`learningProgram`、`jobAid`、`certification` |
| `filter.states` | 查询/字符串 | 可选 | 管理员 | 选择活动以仅获取活动注册。 允许的： `active` |
| `sort` | 查询/字符串 | 可选；`"dateEnrolled"` | 管理员 | 要应用于结果的排序类型。 允许： `dateEnrolled`，`-dateEnrolled` |

### 筛选器和结果语义

- filter.loTypes默认为&#x200B;**课程**，而不是所有已注册的学习类型。 当属于预期的报告范围时，明确请求课程、学习计划、认证、工作辅助。
- 已发布的filter.states值为&#x200B;**活动**。 它不是接受每个注册响应状态（如COMPLETED或STARTED ）的常规筛选器。 它仅会缩小课程注册范围。
- 排序支持dateEnrolled和 — dateEnrolled；默认为升序。 这与徽章/技能成就日期排序是分开的。
- 游标继续必须保留相同的用户、学习对象类型、过滤器、包含和排序。 它不是持久的增量注册源。
- learningObject和loInstance对于报告标签/实例上下文非常有用。 注册资源可以公开进度和等级链接；这不会授权对这些字段的任意写入。

**默认情况下，列表漏掉了什么。** 该列表显示了用户自己的直接注册。 其中不包括用户仅作为学习计划或认证注册的一部分参加的课程，也不包括嵌套在其他学习计划中的学习计划。 用户在同一课程的其他实例（使用`allowMultiEnrollment=true`创建）中的其他注册不在此默认列表中。 在创建注册ID并按ID阅读每个ID时，请保持这些注册ID的返回（请参阅终结点10下的课程多个注册）。 工作辅助行由API生成：它们始终显示“已完成”，进度为100%且已通过。 对于没有列出值的状态，注册`state`也可以是`OTHER`。

**成功：** learningObjectInstanceEnrollment数组、可选的包含资源和后续元数据/链接。 不要仅通过学习对象ID将多个实例注册折叠到一行。 **失败：**&#x200B;学习者范围、目标用户不可用、允许的值/页/包含无效、帐户错误以及加载/可见性错误。 成功的空设置并不证明用户没有超出请求类型/状态范围的学习历史记录。

除非单独支持，否则仅使用本指南中发布的参数。

### 解决请求错误

1. 检查响应状态/消息，并按照[排除错误](#troubleshoot-errors)中的匹配步骤操作。 在重试之前确认终结点权限并请求示例。
2. 让管理员确认学习者、目标课程或学习计划实例，以及作者确认内容/实例可用性。
3. 检查请求的学习对象类型；默认选择课程。

### 示例

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments?filter.loTypes=course,learningProgram,certification,jobAid&page[limit]=10&sort=-dateEnrolled&include=learningObject,loInstance
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## 终结点10

**POST/users/{id}/enrollments**

以管理方式在学习对象实例中注册目标用户。 此操作并非单独记录的学习者自助注册工作流程。

| 上下文 | 权限 | 广告费 |
| --- | --- | --- |
| Prime 中的讲师 | 不支持 | 不适用 |
| 管理员 | 管理员:write | 未发布 |

### 参数

| 参数 | 位置/类型 | 必需/默认 | 适用于 | 含义/允许的值 |
| --- | --- | --- | --- | --- |
| `id` | 路径/字符串 | 必填项 | 管理员 | 要注册的用户的ID，受权限约束 |
| `loId` | 查询/字符串 | 必填项 | 管理员 | 学习对象的ID，受权限约束 |
| `loInstanceId` | 查询/字符串 | 必填项 | 管理员 | 学习对象实例的ID |
| `allowMultiEnrollment` | 查询/布尔值 | 必填项 | 管理员 | 应用多注册时是否允许额外注册。 默认值false。 明确发送 |

### 所需的请求形状

| 输入 | 规则 |
| --- | --- |
| 路径ID | 目标ALM用户ID |
| 查询loId | 所需的公共学习对象ID |
| 查询loInstanceId | 属于该学习对象的必需实例 |
| 查询allowMultiEnrollment | 已根据需要发布且默认设置为false；请显式发送它。 此功能适用于课程，且不会绕过帐户策略 |
| 请求正文 | 未发布JSON正文 |

该API在按照课程/学习计划/认证/工作辅助类型调度之前验证学习对象和实例是否对应。 使用由内容/实例读取返回的ID，而不是裸模块ID或猜测的默认实例。 多注册处理在API中特定于课程；请勿假定设置allowMultiEnrollment绕过策略或同样适用于每个学习对象类型。

### 依赖项和结果

在分配学习之前，请确认学习者、内容和所选实例。 帐户规则、席位、日期、批准、前提条件和付费访问权限可能会影响结果。 阅读返回的注册状态，并按照支持的管理员工作流程完成预期的分配。 无法注册已删除的用户。

**成功：**&#x200B;目标用户/实例的注册资源。 公共API引用列表200；不要假定所有创建操作都返回201。 对于已经有效注册的课程，即使注册步骤报告错误，API也可以返回现有注册，因此200不能证明在此请求期间创建了全新注册。

**失败：**&#x200B;无效的LO/实例配对、缺少查询字段、用户/实例/LO不可用、不支持的角色和注册策略错误。 该服务可以将注册、截止日期和名额条件映射到应用程序错误；检查实际诊断，而不是为每个故障发明一种通用状态。

**重试安全性：**&#x200B;在超时后检查用户/学习对象/实例注册的确切情况。 请勿意外启用多注册或通过无限制的重试循环创建重复分配。

### 课程多注册

课程可允许学习者持有多个注册：同一课程的其他实例中的&#x200B;**小注册**&#x200B;和&#x200B;**其他注册**。 这仅适用于课程。 必须为帐户和课程启用多注册。 学习对象开发者指南更详细地描述了这些规则。

仅当所有条件都成立时，才会创建附加注册：

1. 学习者已在课程的其他实例中获得了有效的小注册。
2. 本课程允许多个注册。
3. 请求发送`allowMultiEnrollment=true`。 使用默认`false`，请求被拒绝。
4. 学习者尚未在请求的实例中进行注册。
5. 新注册将立即生效。 将学习者置于轮候表或审批状态的请求遭到拒绝。

| 学习者课程注册 | `allowMultiEnrollment` | 结果 |
| --- | --- | --- |
| 无 | 任何 | 将注册创建为主注册 |
| 请求实例中处于任何状态的注册 | 任何 | 现有注册的成功响应。 未创建任何内容 |
| 另一个实例中的活动小注册，并且该课程允许多个注册 | `true` | 此时会创建额外注册 |
| 小册子注册另外一个，课程允许多个注册 | `false` | HTTP 400， `errorId` `ERROR_LEARNER_ALREADY_ENROLLED` |
| 小学注册仅限其他情况，课程不允许多次注册 | 任何 | HTTP 400， `errorId` `ERROR_CRS_DOESNT_SUPPORT_ME` |
| 另一个非活动实例中的小注册，并且该课程允许多个注册 | `true` | HTTP 400， `errorId` `ERROR_LEARNER_ENROLLED_IN_ANOTHER_INSTANCE` |

这些失败使用标题`Creation failed. Check inputs.`、显示的`errorId`和`source.info`中的消息： `ERROR_CRS_DOESNT_SUPPORT_ME`的`Course doesn't support Multi enrollments`、`ERROR_LEARNER_ALREADY_ENROLLED`的`Learner is already enrolled into this instance`和`ERROR_LEARNER_ENROLLED_IN_ANOTHER_INSTANCE`的`Learner is already enrolled into another instance`。 如果请求由于不处于活动状态而无法创建其他注册，则会立即返回与消息`Given (Course, Learning Path OR Certification) is not available for enrollment.`相同的标题，但不返回`errorId`。

**读取并删除其他注册。** 默认列表（终结点9）仅返回主注册，因此请保留创建请求返回的注册ID，并使用终结点12读取该ID。`DELETE` （终结点11）在注册ID中使用实例。 删除其他注册将保留主注册。 如果在存在其他注册的情况下删除主注册，则会将其中一个升级到主注册，因此请再次列出学习者的注册并替换您存储的ID。

### 解决请求错误

1. 检查响应状态/消息，并按照[排除错误](#troubleshoot-errors)中的匹配步骤操作。 在重试之前确认终结点权限并请求示例。
2. 要求管理员检查学习者的注册、实例名额、截止日期和任何审批工作流程。
3. 让作者检查出版物、注册类型、前提条件和预期实例。

### 示例

#### 在课程实例中注册测试学习者

**测试前：**&#x200B;选择&#x200B;**管理员**&#x200B;并授权给`admin:write`。 从同一帐户获取测试学习者ID和课程ID。 使用`include=instances`阅读课程，并使用针对该课程返回的实例ID。 要求管理员或作者确认实例接受注册，并且可分配学习者。 保留`allowMultiEnrollment=false`以用于初始注册。

```http
POST https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments?loId=course:77341&loInstanceId=course:77341_81401&allowMultiEnrollment=false
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**请求正文：**&#x200B;无。 在API引用的相应字段中输入路径和查询值。

**检查结果：**&#x200B;检查返回的注册和实例。 请使用响应中的注册ID，而不是示例中汇编的ID。

## 终结点11

**DELETE/users/{id}/enrollments/{enrollmentId}**

以管理方式从指定的注册中取消注册目标用户。 此操作不会删除用户或学习对象。

| 上下文 | 权限 | 广告费 |
| --- | --- | --- |
| Prime 中的讲师 | 不支持 | 不适用 |
| 管理员 | 管理员:write | 未发布 |

### 参数

| 参数 | 位置/类型 | 必需/默认 | 适用于 | 含义/允许的值 |
| --- | --- | --- | --- | --- |
| `id` | 路径/字符串 | 必填项 | 管理员 | 要删除其注册的用户的ID，受权限约束 |
| `enrollmentId` | 路径/字符串 | 必填项 | 管理员 | 要删除的注册ID |

### 所有权和学习对象类型规则

路径用户ID必须与与注册标识符关联的用户匹配。 仅由于调用方是管理员，不接受来自其他用户的有效注册；API返回USER\_MISMATCH。 保留ALM返回的注册ID，并在删除前验证应用程序目标。

该API支持课程、学习计划和认证取消注册。 **尽管jobAid在某些注册读取/创建路径中是受支持的类型，但已明确拒绝工作辅助取消注册，显示为BAD\_REQUEST**。 不要将每个注册类型都描述为可对称删除。

**成功：** API返回空的响应正文（公共引用列表200）。 不需要JSON数据对象，或者假定此操作共享DELETE/users/{id}的显式204状态。

在取消注册之前确认帐户、学习者和准确注册。 使用支持的课程、学习计划或认证目标；此处不支持工作辅助取消注册。 取消注册并不保证删除所有学习历史记录。 在模糊超时后，请通过授权管理读取检查当前注册状态，然后再重播。 如果记录已经不存在/不可用，请有意将结果分类，而不是不断重试。

**课程中有多个注册。** 注册ID中的实例会选择删除的内容。 删除其他注册将保留小注册和其他额外注册。 如果在存在其他注册的情况下删除主注册，则其中一个注册会升级为主注册；请重新列出学习者的注册并替换您存储的ID。 请参阅端点10。

### 解决请求错误

1. 检查响应状态/消息，并按照[排除错误](#troubleshoot-errors)中的匹配步骤操作。 在重试之前确认终结点权限并请求示例。
2. 要求管理员确认学习者注册的确切信息以及允许的取消注册操作。
3. 请勿更改内容以解决注册ID不正确或工作辅助删除不受支持的问题。

### 示例

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments/course:77341_81401_48213
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## 端点12

**GET/users/{id}/enrollments/{enrollmentId}**

读取管理上下文中的一个特定目标用户的注册。 这并非用户个人资料读取或课程所有实例的请求。

| 上下文 | 权限 | 广告费 |
| --- | --- | --- |
| Prime 中的讲师 | 不支持 | 不适用 |
| 管理员 | 管理员:read | 500 rph |

### 参数

| 参数 | 位置/类型 | 必需/默认 | 适用于 | 含义/允许的值 |
| --- | --- | --- | --- | --- |
| `include` | 查询/字符串 | 可选 | 管理员 | 与注册一起返回的相关资源，如`learningObject`和`loInstance` |
| `id` | 路径/字符串 | 必填项 | 管理员 | 正在请求注册的用户的ID，受权限约束 |
| `enrollmentId` | 路径/字符串 | 必填项 | 管理员 | 为其请求信息的注册ID |

### 解释和检查

使用为目标用户返回的注册ID。 所有权/帐户检查适用；用户/注册不匹配是一个错误，而不是查找其他用户下的注册。 当消费者需要课程标题和实例标识时，可添加learningObject和loInstance。

**成功：**&#x200B;数据下的learningObjectInstanceEnrollment资源以及选定的相关数据。 state、score、progressPercent、dates和passed/grade字段可以取决于类型或工作流。 lastAccessDate是课程的内容访问结束日期，而不是“上次查看”。

**失败：**&#x200B;学习者/管理员上下文不足、注册/用户不可用、所有权不匹配、标识符格式错误/无效以及包含无效/深层内容。 不要假定缺失的记录始终生成404，或者所有标记的强制字段都是非空值。

对于多个注册，请读取特定返回的注册ID，而不是替换缓存的主注册或从学习对象和用户编号导出ID。

### 解决请求错误

1. 检查响应状态/消息，并按照[排除错误](#troubleshoot-errors)中的匹配步骤操作。 在重试之前确认终结点权限并请求示例。
2. 让管理员确认注册属于目标学习者和所选实例。
3. 仅当错误确定内容/实例可用性时，才要求作者检查该内容/实例可用性。

### 示例

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments/course:77341_81401_48213?include=learningObject,loInstance
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## 端点13

**PATCH/users/{id}/enrollments/{enrollmentId}**

更新&#x200B;**课程注册的内容访问结束日期**。 这不是通用注册状态、分数、进度、完成情况或截止日期编辑API。

| 上下文 | 权限 | 广告费 |
| --- | --- | --- |
| Prime 中的讲师 | 不支持 | 不适用 |
| 管理员 | 管理员:write | 未发布 |

### 参数

| 参数 | 位置/类型 | 必需/默认 | 适用于 | 含义/允许的值 |
| --- | --- | --- | --- | --- |
| `id` | 路径/字符串 | 必填项 | 管理员 | 正在更新其注册的用户的ID，受权限约束 |
| `enrollmentId` | 路径/字符串 | 必填项 | 管理员 | 要更新的注册ID |

### 有效负载和支持的更改

| 位置 | 要求 |
| --- | --- |
| 数据 | 所需的JSON:API-style对象 |
| data.type | learningObjectInstanceEnrollment |
| data.id | 必需；请使用与URL相同的注册ID |
| data.attributes.lastAccessDate | 要求的非空ISO 8601时间戳 |
| 上界 | **2038-01-19T03:14:07.000Z**，包括 |

该API验证时间戳和上限，检查由目标URL注册编码的用户，并更新课程内容访问日期。 它拒绝&#x200B;**学习计划、认证和工作辅助**&#x200B;更新。 它不会建立用于更改progressPercent、state、score、dateCompleted、completionDeadline或其他可读字段的常规API。

使用ALM返回的实际注册ID，并将同一ID放入URL和正文中。 在更改访问日期之前，请先在应用程序中检查此对，以便请求面向预期的学习者注册。

该API不要求将来的日期。 它仅检查该值是否为不超过上限的非空ISO 8601时间戳，因此请在缩短或扩展访问之前应用您自己的业务策略。

**成功：**&#x200B;重新加载了注册资源。 **典型失败：**&#x200B;缺少数据/ID/日期、时间戳无效、日期超过2038年最大值、路径用户不匹配、非课程目标、注册不可用、角色错误或更新/重新加载失败。 不明确的超时需要在另一个访问窗口写入之前进行结果检查。

### 解决请求错误

1. 检查响应状态/消息，并按照[排除错误](#troubleshoot-errors)中的匹配步骤操作。 在重试之前确认终结点权限并请求示例。
2. 要求管理员确认课程注册和批准的内容访问结束日期。
3. 对于无效的时间戳、不匹配的ID或不受支持的目标类型，不需要更改作者内容。

### 示例

#### 更新课程注册的访问结束日期

**测试前：**&#x200B;选择&#x200B;**管理员**&#x200B;并授权给`admin:write`。 使用具有管理员读取访问权限的`GET /users/{id}/enrollments?filter.loTypes=course`。 将`48213`替换为测试用户ID，并在URL和`data.id`中使用返回的注册ID。 将该日期替换为批准访问结束日期（以UTC表示），最迟为`2038-01-19T03:14:07.000Z`。

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/users/48213/enrollments/course:77341_81401_48213
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**请求正文示例(JSON)**

```json
{
  "data": {
    "id": "course:77341_81401_48213",
    "type": "learningObjectInstanceEnrollment",
    "attributes": {
      "lastAccessDate": "2027-12-31T23:59:59.000Z"
    }
  }
}
```

**检查结果：**&#x200B;再次读取相同的注册并检查`lastAccessDate`。 这不会更改完成或进度。

## 端点14

**POST/users/{id}/userRedeemGamificationPoints**

通过管理写入操作为目标用户兑换的记录点。 它不是奖励已获得的点数、购买奖励或直接设置所有点数的终点。

| 上下文 | 权限 | 广告费 |
| --- | --- | --- |
| Prime 中的讲师 | 不支持 | 不适用 |
| 管理员 | 管理员:write | 未发布 |

### 参数

| 参数 | 位置/类型 | 必需/默认 | 适用于 | 含义/允许的值 |
| --- | --- | --- | --- | --- |
| `id` | 路径/字符串 | 必填项 | 管理员 | 受权限约束，其点数将被兑换的用户的ID |

### 平面JSON负载

| 属性 | 要求 | 解释 |
| --- | --- | --- |
| pointsToBeReeded | 必需、非null数值 | 要求兑换的积分 |

提供奖励工作流批准的正`pointsToBeRedeemed`值。 在兑换前检查学习者和奖励记录，处理ALM返回的任何余额或策略错误，并且不要使用此请求来设置或重置用户的总点数。

将奖励授权、履行和兑换日志保留在受信任的服务中。 学习者触发的UI操作不能成为未经身份验证的管理令牌代理。 切勿在超时后盲目地重播兑换：请在发出另一个请求之前确定是否已应用该兑换。

**预期成功：**&#x200B;未返回任何资源正文；引用列表200。 接受一个实际成功的空响应，然后使用回读确认兑换。 **失败：**&#x200B;学习者角色、缺少/正文/值无效、目标用户不可用以及点数/帐户验证。 刷新学习者令牌不会将其转换为管理员:write。

**如果经过验证的学习者收到“UserID未找到”：** HTTP 400，`OBJECT_DOESNT_EXIST`和`source.info`“UserID未找到”。 即使`GET /users/{id}`确认具有`gamificationEnabled=true`和足够可用点的ACTIVE用户，也可能会发生这种情况。 捕获确切的错误并将其升级为服务问题。 请勿将消息视为用户不存在的证据，不应将已验证的ID更改为第一个修复项，也不要将以下示例视为有保证的成功兑换。 确切原因需要Adobe支持团队调查。

### 解决请求错误

1. **已验证用户被拒绝，返回“找不到用户ID”**（所有者：开发人员）：捕获HTTP状态、确切的响应正文/代码、请求方法和路径、帐户区域、请求时间和请求标识符（如果返回）。 将持有者令牌和个人数据标记为密文。 在更改已验证的用户ID之前升级此证据。
2. **帐户检查和升级**（所有者：管理员）：确认用户是否为同一用户，并检查游戏启用情况、适用范围、资格和可用点数。 如果以上问题已通过验证或拒绝仍然存在，请联系Adobe支持部门解决服务问题；请勿仅为避免错误而让其他学习者使用替换方法。
3. **其他请求错误**（所有者：开发人员；权限的集成管理员）：请遵循[错误故障诊断](#troubleshoot-errors)，并在重试之前验证正文、端点、区域和`admin:write`权限。 作者无法修复令牌权限或此用户查找拒绝。
4. **重播前回读**（所有者：开发人员和管理员）：读取同一用户并查看奖励/兑换日志。 将积分总计与请求之前记录的值进行比较。 在重新发送兑换之前，确认是否发生任何兑换。

### 示例

#### 记录兑换测试点数

**测试前：**&#x200B;选择&#x200B;**管理员**&#x200B;并授权给`admin:write`。 将`48213`替换为来自同一帐户的合格测试学习者。 使用管理员读取权限读取`GET /users/{id}`并记录用户状态、游戏资格和点数总计。 要求管理员确认奖励设置、适用的游戏范围和足够的可用点数。 使用学习者有资格兑换的正整数。 有效请求仍可能会遇到上述已验证用户拒绝情况。

```http
POST https://learningmanager.adobe.com/primeapi/v2/users/48213/userRedeemGamificationPoints
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**请求正文示例(JSON)**

```json
{
  "pointsToBeRedeemed": 10
}
```

**检查结果：**&#x200B;成功的响应可以为空。 使用管理员读取权限再次读取`GET /users/{id}`，并将`pointsEarned`和`pointsRedeemed`与记录值进行比较。 向管理员确认奖励/兑换日记帐。 如果发生经过验证的用户拒绝，请捕获并升级请求；请勿报告已完成的兑换，也不要重复请求而不检查结果。

## 端点15

**GET/users/{userId}/learningObjects/{loId}/userBadges**

读取指定用户通过一个学习对象获得的徽章。 这是管理读取，不是已配置的徽章预览或学习者自助服务快捷键。

| 上下文 | 权限 | 广告费 |
| --- | --- | --- |
| Prime 中的讲师 | 不支持 | 不适用 |
| 管理员 | 管理员:read | 未发布 |

### 参数

| 参数 | 位置/类型 | 必需/默认 | 适用于 | 含义/允许的值 |
| --- | --- | --- | --- | --- |
| `include` | 查询/字符串 | 可选 | 管理员 | 使用每个徽章返回的相关资源，如`badge`、`learner`和`model` |
| `page[limit]` | 查询/整数 | 可选；`10` | 管理员 | 每页显示的最大记录数。 API引用表示的最大值为10；未使用`include`时，最多可以接受100个 |
| `page[cursor]` | 查询/字符串 | 可选 | 管理员 | 上一页返回的光标 |
| `sort` | 查询/字符串 | 可选；`"dateAchieved"` | 管理员 | 要应用于结果的排序类型。 允许： `dateAchieved`，`-dateAchieved` |
| `userId` | 路径/字符串 | 必填项 | 管理员 | 正在请求其徽章的用户的ID |
| `loId` | 路径/字符串 | 必填项 | 管理员 | 学习对象&#x200B;**的ID及其类型前缀**，例如`course:77341`（也是`learningProgram:<id>`和`certification:<id>`）。 不带前缀的ID或`jobAid:` ID将返回HTTP 400 |

### 依赖项和响应

使用正确的帐户用户ID和内容API返回的学习对象标识符（包括其类型前缀）。 验证目标用户：无效用户返回HTTP 400“无效用户ID”，而不是空成功。

**成功：**&#x200B;个用户徽章数据数组，可选择包含徽章、学习者和链接模型资源。 **当用户没有该学习对象的奖励时，API返回HTTP 400，并显示消息“给定用户和学习对象组合不存在用户徽章”，而不是空列表。** 为空的ID或`jobAid:` ID返回相同的消息，因此请先检查ID格式。 不要将“无奖励”折叠为“课程未完成”，因为完成和徽章配置/颁发是不同的事实。

管理员角色发布光标分页，而不是页面\[偏移]。 此处没有IDS过滤器。 请求sort=-dateAchieded以获取最新第一个输出（如果适用）。 有意批量用户填充并安排请求；此操作中没有组织范围的多用户徽章调用。

**失败/警告：**&#x200B;学习者令牌（即使是自己）、无效用户、错误的帐户/学习对象标识符、无效的include/sort/page值、资源加载错误，以及学习对象没有奖励的用户。 没有徽章并不表示具备新的API功能来颁发徽章。 断言JSON不是烘焙图像/PDF导出。

### 解决请求错误

1. 检查响应状态/消息，并按照[排除错误](#troubleshoot-errors)中的匹配步骤操作。 在重试之前确认终结点权限并请求示例。
2. 让管理员确认学习者和徽章中的徽章，然后作者确认正确的课程实例和成绩设置。
3. 确认实际完成；返回的奖励与配置的徽章不同。

### 示例

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/learningObjects/course:77341/userBadges?include=badge,model&page[limit]=10&sort=-dateAchieved
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## 端点16

**POST/users/{userId}/moduleResetPost**

根据角色重置/关闭学习者的课程模块尝试，或执行管理模块重置。 这是进度更改，即使发布的范围声明包含读取范围。

| 上下文 | 权限 | 广告费 |
| --- | --- | --- |
| Prime 中的讲师 | 学习者:write，学习者:read | 20转/分钟 |
| 管理员 | 管理员:read，管理员:write | 未发布 |

### 参数

| 参数 | 位置/类型 | 必需/默认 | 适用于 | 含义/允许的值 |
| --- | --- | --- | --- | --- |
| `loId` | 查询/字符串 | 必填项 | 两者 | 需要重置模块的学习对象标识 |
| `loResourceId` | 查询/字符串 | 必填项 | 两者 | 需要重置模块的学习资源ID |
| `userId` | 路径/字符串 | 必填项 | 两者 | 需要在学习对象中重置模块的用户ID |
| `i_qp_reset` | 查询/布尔值 | 学习者请求所需（请参阅下文） | Prime 中的讲师 | 如果为true，则将关闭当前尝试并创建新尝试。 i\_qp\_started\_time将用作当前尝试的结束时间和新尝试的开始时间。 |
| `i_qp_started_time` | 查询/整数 | 学习者请求所需（请参阅下文） | Prime 中的讲师 | 以秒为单位的大纪元时间值 |
| `close` | 查询/布尔值 | 学习者请求所需（请参阅下文） | Prime 中的讲师 | 如果为true，则将关闭当前尝试，并将i\_qp\_started\_time设置为当前尝试的关闭时间。 不会创建新的尝试。 请注意，如果i\_qp\_reset和close均设置为true，则close将优先，这意味着当前尝试将以i\_qp\_started\_time作为结束时间结束，但不会创建新尝试。 |

### 共享的先决条件

loId和loResourceId为必填项。 该API会验证学习对象/资源标识符是否相应，并且仅接受&#x200B;**课程**；学习计划、认证和工作辅助目标均被拒绝。 使用为预期课程实例返回的`learningObjectResource`的ID，例如`course:77341_81401_3532430_1`。 其相关的`resource`对象的ID可以以`_resource`结尾；该相关对象不是此请求的`loResourceId`。 匹配课程详细信息响应中的实例和资源关系，而不是从模块编号构建ID。

### 学习者尝试控件

| 查询字段 | 已发布的描述 | 学习者要求 |
| --- | --- | --- |
| i\_qp\_reset | 关闭当前尝试，如果为true，则开始新尝试 | 尽管在实践中必需（不得为空），但API引用将其标记为可选。 缺少的值返回BAD\_REQUEST “i_qp_reset值无效” |
| i\_qp\_started\_time | 时代时间戳&#x200B;**秒** | 尽管在API引用中标记为可选，但在实践中仍为必需。 缺少的值返回BAD_REQUEST &quot;Invalid i_qp_started_time value&quot; |
| 关闭 | 关闭当前尝试，而不创建另一个 | 尽管在API引用中标记为可选，但在实践中仍为必需。 缺少的值返回BAD_REQUEST &quot;Invalid i_qp_close value&quot;。 当close和i_qp_reset都为true时优先 |

使用公共查询名称`i_qp_reset`、`i_qp_started_time`和`close`发送所有三个学习者控件。 错误可以引用`i_qp_close`，但发布的查询参数是`close`，而不是`i_qp_close`。 不会为管理员请求发布这些控件。

学习者路径`userId`必须是已登录的学习者；否则API返回BAD\_REQUEST “Invalid user id”。 该API还需要为资源注册有效的课程，如果没有，则会返回“未找到给定loResource的注册”。 不要发明时间戳，不小心使用毫秒，或调用reset绕过尝试、锁定或内容规则。

### 管理重置

管理员请求仅发布loId、loResourceId和userId。 API引用指出，仅当课程的多次尝试被禁用或所有尝试用完时，管理员重置才适用，系统会为学习者额外记入一次尝试。 在依赖课程之前，请管理员或作者确认课程的尝试设置。

API按顺序检查这些条件并返回：

| 条件 | 错误 |
| --- | --- |
| 用户未注册该课程 | `FIELD_TYPE_INCORRECT` (`UNENROLLED_COURSE`) |
| 模块ID和版本不在课程的当前模块列表中 | `FIELD_TYPE_INCORRECT` (`COURSE_MODULE_MISMATCH`) |
| 课程注册属于学习计划或认证 | `BAD_REQUEST` (`MODULE_RESET_NON_EXCLUSIVE_COURSE`) |

可通过此路径重新设置可在UI中使用的课程。 重置可用性取决于课程、注册、模块和帐户设置。 要求管理员或作者确认目标学习者的重置和尝试选项。 请使用允许的工作流程并解决任何策略消息，然后重试。

**响应：**&#x200B;终结点返回学习服务的原始正文为HTTP 200，而不是JSON:API数据资源。 其声明的媒体类型为`application/json;charset=UTF-8`和`application/vnd.api+json;charset=UTF-8`；原始正文可以是JSON、错误消息或为空。 不需要`data`或仅将其分类为`text/plain`，因为正文作为文本返回。 阅读响应正文和状态：学习服务拒绝的重置可以在正文中包含其消息。 **失败：**&#x200B;用户错误、学习者控件缺失、注册缺失、课程/资源配对无效、模块/版本错误、课程已取消注册、非课程目标、学习计划或认证课程限制、范围以及学习服务报告的重置失败。 由您的输入导致的故障（如用户不匹配）是不可重试的HTTP 400。

**确认结果：**&#x200B;仅HTTP 200不能证明尝试被重置或完成已被删除。 学习者响应可以是功能元数据，而不是已更改的进度记录。 例如，以下正文报告`canReset=false`；它不是重置发生的证据。 不要推断`attemptsRemaining=-1`的未记录含义。

```json
{
  "canReset": false,
  "canLaunch": true,
  "attemptsRemaining": -1,
  "statusCode": 0
}
```

管理员请求还可以返回带有空正文的HTTP 200，而模块和注册进度保持不变。 记录请求前的注册和模块状态，然后读取相同的注册，并在之后再次检查模块/尝试。 比较返回的`state`、`progressPercent`和`dateCompleted`以及模块或尝试状态。 如果未更改状态，则不会确认重置；不要仅根据状态报告完成情况或自动重放重置。

**重试安全性：**&#x200B;确认每次重置/关闭请求（包括成功的或空的响应）之后的当前尝试和进度。 重新播放重置/关闭请求可能会改变尝试顺序。 使用您自己的测试学习者、课程和尝试值。

### 解决请求错误

1. 检查响应状态/消息，并按照[排除错误](#troubleshoot-errors)中的匹配步骤操作。 在重试之前确认终结点权限并请求示例。
2. 要求管理员检查注册、可用重置操作以及学习计划/认证参与情况。
3. 要求作者检查模块版本并重置/多次尝试设置。

### 示例

#### 重置测试学习者尝试

**测试前：**&#x200B;选择&#x200B;**学习者**&#x200B;并授权批准重置工作流程。 使用目标课程实例中的登录测试学习者ID、课程ID及其当前`learningObjectResource` ID。 要求作者确认测试尝试存在，并且允许重置。 将`{attemptTimeInSeconds}`替换为自1970年1月1日以来的实际重置时间（秒），而不是毫秒。 在此示例中，为`i_qp_reset`输入`true`，为`close`输入`false`。

```http
POST https://learningmanager.adobe.com/primeapi/v2/users/48213/moduleResetPost?loId=course:77341&loResourceId=course:77341_81401_3532430_1&i_qp_reset=true&i_qp_started_time={attemptTimeInSeconds}&close=false
Authorization: Bearer <authorized-learner-write-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**请求正文：**&#x200B;无。 在API引用的相应字段中输入路径和查询值。

**检查结果：**&#x200B;阅读同一登录学习者注册的`GET /enrollments/{id}`，并在学习者播放器中检查模块/尝试。 将结果与请求前记录的状态进行比较。 HTTP 200或`canLaunch=true`未建立重置；具有`canReset=false`的响应不能显示为重置完成。

#### 以管理员身份重置模块

**测试前：**&#x200B;选择&#x200B;**管理员**&#x200B;并授权批准的重置工作流程。 使用课程和实例的注册测试学习者ID和当前资源ID。 请管理员和作者确认课程注册不属于学习计划或认证，并且模块是您打算重置的模块。 请勿发送此示例的学习者尝试字段。

```http
POST https://learningmanager.adobe.com/primeapi/v2/users/48213/moduleResetPost?loId=course:77341&loResourceId=course:77341_81401_3532430_1
Authorization: Bearer <authorized-admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**请求正文：**&#x200B;无。 在API引用的相应字段中输入路径和查询值。

**检查结果：**&#x200B;使用管理员读取权限读取`GET /users/{id}/enrollments/{enrollmentId}`，以便获得准确的学习者和注册。 检查模块/尝试状态以及返回的注册的`state`、`progressPercent`和`dateCompleted`。 空的HTTP 200正文可以伴随未更改的进度。 如果未确认更改，请让管理员和作者在重复请求之前审查重置资格。

## 端点17

**GET/users/{userId}/skillInterests**

读取明确选择的兴趣分类的目标用户的技能兴趣。 兴趣表示学习者对技能感兴趣，而不是对已经习得的技能感兴趣。

| 上下文 | 权限 | 广告费 |
| --- | --- | --- |
| Prime 中的讲师 | 学习者:read | 15转/分钟 |
| 管理员 | 管理员:read | 未发布 |

### 参数

| 参数 | 位置/类型 | 必需/默认 | 适用于 | 含义/允许的值 |
| --- | --- | --- | --- | --- |
| `include` | 查询/字符串 | 可选 | 两者 | 与每个兴趣一起返回的相关资源，如`skill`和`userSkills` |
| `page[offset]` | 查询/整数 | 可选；`0` | 两者 | 要在页面中显示的记录的起始索引 |
| `page[limit]` | 查询/整数 | 可选；`10` | 两者 | 每页显示的最大记录数。 API引用表示的最大值为10；未使用`include`时，最多可以接受100个 |
| `sort` | 查询/字符串 | 可选；`"dateCreated"` | 两者 | 要应用于结果的排序类型。 允许： `dateCreated`，`-dateCreated` |
| `userId` | 路径/字符串 | 必填项 | 两者 | 正在请求其技能兴趣的用户的ID |
| `filter.skillInterestTypes` | 查询/字符串 | 必填项 | 两者 | 选择技能兴趣类型。 支持AdminDefined和IndustryAligned。 允许： `ADMIN_DEFINED`，`INDUSTRY_ALIGNED` |

### 强制类型和角色规则

filter.skillInterestTypes为&#x200B;**必需**，即使对于没有任何其他筛选器的请求也是如此。 使用完全允许的值&#x200B;**ADMIN\_DEFINED**&#x200B;或&#x200B;**INDUSTRY\_ALIGNED**，而不是散文标签AdminDefined/IndustryAligned。

学习者可以阅读自己的兴趣；管理员可以阅读帐户中允许的用户。 业界一致的利益要求启用该功能。 否则，请求将返回`BAD_REQUEST`，并显示`EXTERNAL_SKILLS_UNSUPPORTED`（错误，不是空列表），此检查将在学习者自我检查之前进行。 空列表表示未返回选定类型的兴趣，而不是学习者没有已习得的技能。

### 包括和分页

将发布偏移分页和sort=dateCreated / -dateCreated 。 skill、user和userSkills指关系。 对于管理员定义的兴趣，userSkills可以链接到实际的技能进度/成就记录；不要假定每个兴趣已经有一个或业界公认的兴趣通过完全相同的技能结构来解决。

**成功：**&#x200B;个userSkillInterest数组。 **失败：**&#x200B;缺少所需的兴趣类型/兴趣类型无效、功能不受支持、学习者请求其他用户、用户不可用、包含无效/页/排序无效以及下游错误。 此GET不添加/删除兴趣；本指南之外的其他技能API。

### 解决请求错误

1. 检查响应状态/消息，并按照[排除错误](#troubleshoot-errors)中的匹配步骤操作。 在重试之前确认终结点权限并请求示例。
2. 让管理员确认所选技能类型和可用帐户功能。
3. 如果需要已习得的技能进度，请让作者确认技能/积分分配并阅读userSkills。

### 示例

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/skillInterests?filter.skillInterestTypes=ADMIN_DEFINED&page[offset]=0&page[limit]=10&sort=-dateCreated&include=skill,userSkills
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/skillInterests?filter.skillInterestTypes=INDUSTRY_ALIGNED&page[limit]=10
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## 端点18

**GET/users/{userId}/userBadges**

列出用户的已获得的徽章记录。 这不会返回帐户徽章目录或锁定/未获得的徽章磁贴。

| 上下文 | 权限 | 广告费 |
| --- | --- | --- |
| Prime 中的讲师 | 学习者:read | 21转/分钟 |
| 管理员 | 管理员:read | 未发布 |

### 参数

| 参数 | 位置/类型 | 必需/默认 | 适用于 | 含义/允许的值 |
| --- | --- | --- | --- | --- |
| `include` | 查询/字符串 | 可选 | 两者 | 使用每个徽章返回的相关资源，如`badge`、`learner`和`model` |
| `page[offset]` | 查询/整数 | 可选；`0` | Prime 中的讲师 | 要在页面中显示的记录的起始索引 |
| `page[limit]` | 查询/整数 | 可选；`10` | 两者 | 每页显示的最大记录数。 API引用表示的最大值为10；未使用`include`时，最多可以接受100个 |
| `sort` | 查询/字符串 | 可选；`"dateAchieved"` | 两者 | 要应用于结果的排序类型。 允许： `dateAchieved`，`-dateAchieved` |
| `userId` | 路径/字符串 | 必填项 | 两者 | 正在请求其徽章的用户的ID |
| `ids` | 查询/数组 | 可选 | 两者 | 正在为其请求数据的用户徽章的ID。 最多10个ID |
| `page[cursor]` | 查询/字符串 | 可选 | 管理员 | 上一页返回的光标 |

### 特定于角色的寻呼和所有权

| 上下文 | 目标 | 已发布的后续版本 |
| --- | --- | --- |
| Prime 中的讲师 | 仅限自己的用户ID | 页面\[偏移]；此角色的API引用中没有页面\[光标] |
| 管理员 | 授权帐户目标 | 页面\[光标]；此角色的API引用中没有页面\[偏移] |

默认排序方式为dateAchieded（最早的先排）；最新先排，使用 — dateAchieded。 ID最多可接受10个&#x200B;**userBadge记录ID**，而不是徽章定义ID。 API会检查请求的奖励ID是否属于路径用户：通过其他用户的奖励ID的学习者将收到`INCORRECT_FIELD_VALUE`，而管理员角色不应用该所有权检查。 提供ID时未应用分页参数。

include=badge返回图稿/名称所需的定义；include=model返回学习对象或技能级别；include=learner根据适用的隐私规则请求用户数据。 读取modelType和关系链接，而不是拆分userBadge ID。 它们是复合字符串，而不是用于提取课程/技能ID的序号或公共字段列表。

**成功：**&#x200B;用户徽章列表；对于有效用户，任何奖励都不能是正常的空结果。 空奖励结果不能确定用户存在；在解释之前通过`GET /users/{id}`确认目标。 **失败：** USER\_MISMATCH/INCORRECT\_FIELD\_VALUE条件、不可用的用户/奖励、错误的包含/页面/排序，以及过大的ID批次。

**同步警告：**&#x200B;为计划运行启动新的请求序列，使用实际角色的继续方案，并按奖励ID添加或更新记录并删除重复项。 在不断变化的数据集上，没有持久的游标检查点或保证无跳过/无重复的承诺。 assertionUrl是assertion JSON，而不是批量图像/PDF下载。

### 解决请求错误

1. 检查响应状态/消息，并按照[排除错误](#troubleshoot-errors)中的匹配步骤操作。 在重试之前确认终结点权限并请求示例。
2. 让管理员确认学习者和徽章，并让作者检查预期实例或技能级别成就设置。
3. 使用此端点所列的学习者位移分页或管理员光标分页。

### 示例

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userBadges?include=badge,model&page[offset]=0&page[limit]=10&sort=-dateAchieved
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userBadges?include=badge,model&page[limit]=10&sort=-dateAchieved
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## 端点19

**GET/users/{userId}/userBadges/{id}**

读取一个已获得的用户徽章记录。 路径ID标识用户的奖励记录，而不是基础徽章定义。

| 上下文 | 权限 | 广告费 |
| --- | --- | --- |
| Prime 中的讲师 | 学习者:read | 15转/分钟 |
| 管理员 | 管理员:read | 未发布 |

### 参数

| 参数 | 位置/类型 | 必需/默认 | 适用于 | 含义/允许的值 |
| --- | --- | --- | --- | --- |
| `include` | 查询/字符串 | 可选 | 两者 | 要用徽章返回的相关资源，如`badge`、`learner`和`model` |
| `userId` | 路径/字符串 | 必填项 | 两者 | 正在请求其徽章的用户的ID |
| `id` | 路径/字符串 | 必填项 | 两者 | 要为其请求详细信息的userBadge的ID |

### 授权和响应

学习者呼叫仅供自己使用。 管理员调用方仍必须提供属于目标帐户/用户的记录；根据检查，所有权不匹配可能会报告为USER\_MISMATCH或INCORRECT\_FIELD\_VALUE。 include参数支持徽章、学习者和有效的链接模型关系路径。

**成功：**&#x200B;包含选定包含数据的一个userBadge资源。 modelType可区分learningObject和skillLevel；对于学习对象，所包含模型的loType可区分课程、学习计划和认证。 dateAchieved、expiryDate和assertionUrl不能替代单独的颁发者/提供者支持的有效性/吊销验证过程。

**隐私：**&#x200B;仅包含=徽章无法获取学习者的姓名。 如果经过授权、同意的凭据共享工作流程需要名称，请在受信任的后端上请求学习者，并仅公开批准的显示负载。 切勿发布完整的包含学习者对象，也不要让任意公共用户/奖励ID通过管理令牌进行代理。 ALM API本身不是由公共凭据页匿名的。

**失败：**&#x200B;学习者身份错误、记录/用户不匹配、奖励不可用、包含路径错误、帐户/区域错误以及范围不足。 缺失的记录通常使用400而不是保证的404。 获取assertionUrl时会检索assertion JSON；配置的图稿不一定是学习者特定的烘焙徽章图像。

### 解决请求错误

1. 检查响应状态/消息，并按照[排除错误](#troubleshoot-errors)中的匹配步骤操作。 在重试之前确认终结点权限并请求示例。
2. 让管理员确认奖励是否属于目标学习者和帐户。
3. 只有在未能赢得预期的奖励时，才询问作者是否完成了内容。

### 示例

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userBadges/48213_1067320_COURSE_3750881_4186917?include=badge,learner,model
Authorization: Bearer <authorized-token-for-this-user-context>
Accept: application/vnd.api+json;charset=UTF-8
```

## 端点20

**GET/users/{userId}/userGroups**

列出与指定用户关联的组。 这是仅限管理员的组成员列表的反向，不是将用户添加到组的API。

| 上下文 | 权限 | 广告费 |
| --- | --- | --- |
| Prime 中的讲师 | 学习者:read | 15转/分钟 |
| 管理员 | 管理员:read | 未发布 |

### 参数

| 参数 | 位置/类型 | 必需/默认 | 适用于 | 含义/允许的值 |
| --- | --- | --- | --- | --- |
| `page[offset]` | 查询/整数 | 可选；`0` | 两者 | 要在页面中显示的记录的起始索引 |
| `page[limit]` | 查询/整数 | 可选；`10` | 两者 | 每页显示的最大记录数。 API引用表示最多为10个；最多可以接受100个 |
| `sort` | 查询/字符串 | 可选；`"name"` | 两者 | 要应用于结果的排序类型。 允许： `name`，`-name` |
| `filter.announcedGroupsOnly` | 查询/布尔值 | 可选；`false` | Prime 中的讲师 | 仅过滤管理员宣布的用户组，默认值为false。 |
| `userId` | 路径/字符串 | 必填项 | 两者 | 正在请求其组的用户的ID |

### 角色和筛选规则

学习者请求在当前路径中仅限于其自己的用户ID。 管理员请求在授权帐户内运行。 **仅为学习者上下文**&#x200B;发布filter.declainedGroupsOnly，默认值为false；它不是常规管理组选择参数，尽管发送它的管理请求未被拒绝。

偏移分页和名称/ -name排序在此处发布，与id排序的组成员列表不同。 没有为此操作发布包含参数，且忽略包含值。 不要仅因为其他组相关API支持用户列表/包含/光标选项而将其复制到上。

**成功：**&#x200B;返回组元数据的用户组数据数组，例如名称、状态、只读和userCount。 readOnly设置为true的组不可编辑；查看任何组都不会授权直接成员资格编辑。 公告组筛选不同于所有客户组或所有目录受众。

**依赖项/失败：**&#x200B;配置的组/公告目标、当前成员资格/规则处理、有效用户、正确的角色/帐户、无效的页面/排序或学习者/用户不匹配。 组成员资格更改可能需要单独的目录/分配处理；此读取无法证明特定的注册或可见性权限。

### 解决请求错误

1. 检查响应状态/消息，并按照[排除错误](#troubleshoot-errors)中的匹配步骤操作。 在重试之前确认终结点权限并请求示例。
2. 要求管理员检查用户的当前组成员资格以及管理员UI中任何基于字段的成员资格规则。
3. 用户组成员资格或排序/分页错误不需要更改作者内容。

### 示例

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userGroups?page[offset]=0&page[limit]=10&sort=name&filter.announcedGroupsOnly=true
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userGroups?page[offset]=0&page[limit]=10&sort=name
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## 端点21

**POST/users/{userId}/userModuleGrade**

通过管理写操作提交学习者的模块等级。 “学习者等级”摘要描述谁的等级为书面等级，而非授予学习者令牌提交该等级的权限。

| 上下文 | 权限 | 广告费 |
| --- | --- | --- |
| Prime 中的讲师 | 不支持 | 不适用 |
| 管理员 | 管理员:write | 未发布 |

### 参数

| 参数 | 位置/类型 | 必需/默认 | 适用于 | 含义/允许的值 |
| --- | --- | --- | --- | --- |
| `userId` | 路径/字符串 | 必填项 | 管理员 | 为其提交模块级别的用户的ID，具体取决于权限 |
| `sourceUserId` | 查询/字符串 | 可选 | 管理员 | 更新用户模块级别的用户的可选源用户ID |
| `sourceUserRole` | 查询/字符串 | 可选 | 管理员 | 更新用户模块级别的用户的可选源用户角色。 sourceUserRole的有效值可以是ADMIN、MANAGER、INSTRUCTOR、MIGRATION、CONFIG\_ROLE、SELF |

### 所需的JSON:API-style负载

| 位置 | 要求/含义 |
| --- | --- |
| data.type | **userModuleGrade**；需要选择等级模型。 不使用用户或其他资源类型 |
| relationship.learner | 必需的用户关系；目标必须与路径用户ID匹配 |
| relationship.module | 所需的courseModule关系；使用该资源系列中的实际模块标识符 |
| relationship.course | 必需的课程关系；不是learningObject |
| relationship.courseInstance | 针对多实例注册用例发送它。 API不需要它，在空白时将其忽略，因此忽略它不会为每个帐户建立一个安全的默认值 |
| 属性 | 预期更新的等级标志、分数、持续时间和相应时间戳。 数值必须是完整JSON数字 |
| sourceUserId / sourceUserRole查询对 | 一起可选；只提供一个，则被拒绝。 仅使用受支持的授权源归因；这些不是绕过模拟 |

该示例在每个关系的`data`数组中发送一条记录。 这些单记录链接也接受单个关系对象；发送列表时，仅使用其第一个项，空列表返回`MISSING_PARAM`。 每个请求提交一个学习者、课程和模块；添加多个条目不会创建批量等级更新。

使用`data.type=userModuleGrade`并包括所需的学习者、课程和模块关系。 为多实例注册添加课程实例。 这是模块级请求，不是用户配置文件更新。

### 不是部分更新

包括要保存的所有级别值。 省略的`started`、`completed`和`success`标志将变为`false`，省略的得分值（包括`highestScore`）将变为零。 `duration`和日期字段在省略时保持为空。 准备完整的预期结果，并随后检查已处理的注册或评分。

保持分数、开始/已完成/成功标志、`dateStarted`、`dateCompleted`和`dateSuccess`与学习者的预期结果一致。 在转换值之前，请确认级别工作流所需的持续时间单位。 日期字段使用ISO 8601字符串；学习者重置会改用历时秒。

**读写持续时间警告：**&#x200B;注册或级别读取返回的持续时间可以是小数，例如`621.09`。 `userModuleGrade`POST需要整数的持续时间。 不要将分数GET值直接粘贴到此正文中。 在发送请求之前，使用商定的持续时间单位和您集成的舍入策略将其转换为完整的JSON编号。 数字整数（如`621`）满足字段的类型要求；`621.09`和引用的字符串`"621"`不满足。 小数值可返回HTTP 400“字段类型不正确”，第`source.info`个，共`duration`个。 仅整数类型正确性不会建立模块、实例或等级资格。

### 验证、副作用和响应

学习者关系是必需的，必须与路径匹配，并且必须标识有效的帐户用户。 正文中与路径用户不同的学习者返回HTTP 400 （`ERROR_INTERNAL`，“学习者ID与URL中的ID不匹配。”） 在写入任何内容之前；它是不可重试的，因此请更正请求。 内容/模块/实例有效性、注册状态、完成规则、测验/成绩单行为以及下游成绩处理都会影响实际结果。 成功的评分提交并不是在每次阅读时都能观察到每个课程/徽章/技能/通知的副作用。

**成功：**&#x200B;响应将回显提交的数据，包括API无法识别的任何属性，标识符是从学习者、课程、课程实例和模块ID构建的。 该标识符不是已保存的等级ID，因此不要将其存储为一个等级ID。 阅读处理后的注册或成绩，以确认最终学习结果和任何相关成就。

**失败：**&#x200B;缺少关系、路径/学习者不匹配、学习者无效、源归因不成对、类型/内容/实例无效、范围和等级验证错误。 未建立准确一次/避免重复保证；在不明确的超时后，先读取学习者处理的注册或成绩记录，然后再重新发送更改进度的写入。

### 解决请求错误

1. 持续时间&#x200B;**的**“字段类型不正确”（所有者：开发人员）：检查`data.attributes.duration`。 如果是从读取响应中复制的，则使用商定的单位和舍入策略将任何小数值转换为整数。 发送完整的JSON编号，而不是引用的字符串，并在重试之前检查正文。 管理员或作者设置更改无法修复无效的JSON字段类型。
2. **其他请求错误**（所有者：开发人员；权限的集成管理员）：遵循[错误故障诊断](#troubleshoot-errors)，然后确认端点权限、关系ID并完成预期等级值。
3. **注册检查**（所有者：管理员）：确认学习者选择的课程实例。
4. **内容检查**（所有者：作者）：检查模块版本、完成要求以及适用的传递/分级簿设置。

### 示例

#### 提交测试模块的评分

**测试前：**&#x200B;选择&#x200B;**管理员**&#x200B;并授权给`admin:write`。 在路径中使用相同的学习者ID和`relationships.learner`。 将课程、模块和课程实例的ID用于同一已注册的模块，且与帐户返回的ID完全相同（API会根据给定信息传递ID，因此示例ID仅占位符）。 要求作者确认模块，并由管理员确认注册。 不要将`learningObject`或`loResourceId`粘贴到这些关系中。 将示例标志、分数、持续时间和UTC时间戳替换为测试尝试的值。 使用`duration`的整数；不要直接从GET响应中复制小数持续时间。 此示例记录一次传送的尝试。

```http
POST https://learningmanager.adobe.com/primeapi/v2/users/48213/userModuleGrade
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**请求正文示例(JSON)**

```json
{
  "data": {
    "type": "userModuleGrade",
    "attributes": {
      "score": 100,
      "minScore": 10,
      "maxScore": 100,
      "started": true,
      "completed": true,
      "success": true,
      "duration": 10,
      "dateCompleted": "2025-06-10T11:02:07.000Z",
      "dateSuccess": "2025-06-10T11:02:07.000Z",
      "dateStarted": "2025-06-10T11:02:07.000Z",
      "highestScore": 100
    },
    "relationships": {
      "learner": {
        "data": [
          {
            "id": "48213",
            "type": "user"
          }
        ]
      },
      "module": {
        "data": [
          {
            "id": "3334461_3532430",
            "type": "courseModule"
          }
        ]
      },
      "course": {
        "data": [
          {
            "id": "3334461",
            "type": "course"
          }
        ]
      },
      "courseInstance": {
        "data": [
          {
            "id": "3516053",
            "type": "courseInstance"
          }
        ]
      }
    }
  }
}
```

**检查结果：**&#x200B;检查学习者的注册或成绩报告以确认结果。 仅响应无法确认所有进度和完成详细信息是否已更新。

## 端点22

**GET/users/{userId}/userNotifications**

读取已登录用户的通知。 学习者和管理员请求均必须使用该调用者的用户ID。

| 上下文 | 权限 | 广告费 |
| --- | --- | --- |
| Prime 中的讲师 | 学习者:read | 27转/分钟 |
| 管理员 | 管理员:read | 未发布 |

### 参数

| 参数 | 位置/类型 | 必需/默认 | 适用于 | 含义/允许的值 |
| --- | --- | --- | --- | --- |
| `page[cursor]` | 查询/字符串 | 可选 | 两者 | 上一页返回的光标 |
| `page[limit]` | 查询/整数 | 可选；`10` | 两者 | 每页显示的最大记录数。 最多10个；此终结点使用10个 |
| `read` | 查询/布尔值 | 可选 | 两者 | 对于所有已读通知，请选择true；对于所有未读通知，请选择false。 |
| `announcementsOnly` | 查询/布尔值 | 可选；`false` | 两者 | 选择True将仅获取公告。 |
| `userId` | 路径/字符串 | 必填项 | 两者 | 请求其通知的用户的ID；必须是登录用户 |
| `language` | 查询/字符串 | 可选；`"en_US"` | 两者 | 获取指定语言的通知。 英文缩写en\_US 、 de\_DE 、 fr\_FR 、 es\_ES 、 zh\_CN 、 it\_IT 、 pt\_BR和ja\_JP分别代表美国英语、德语、法语、西班牙语、简体中文、意大利语、葡萄牙语和日语。 |
| `userSelectedChannels` | 查询/数组 | 可选 | 两者 | 从列表中选择一个或多个通知通道。 允许：`jobAid::adminEnrollment`、`certification::adminEnrollment`、`certification::autoEnrollment`、`certification::completed`、`certification::badgeIssued`、`certification::completionReminder`、`certification::expired`、`certification::recurrenceEnrollment`、`certification::republished`、`certification::learnerCertificationApprovalRequestApproved`、`certification::learnerCertificationApprovalRequestDenied`、`certification::deadlineMissed`、`course::adminEnrollment`、`course::autoEnrollment`、`course::badgeIssued`、`course::l1FeedbackPrompt`、`course::deadlineMissed`、`course::completed`、`course::completionReminder`、`course::sessionReminder`、`course::republished`、`course::courseOpenForEnrollment`、`course::learnerEnrollmentRequestApproved`、`course::learnerEnrollmentRequestDenied`、`course::waitListCleared`、`course::learnerNominationRequest`、`learningProgram::adminEnrollment`、`learningProgram::autoEnrollment`、`learningProgram::badgeIssued`、 `learningProgram::republished`、`learningProgram::deadlineMissed`、`learningProgram::completionReminder`、`learningProgram::completed`、`learningProgram::l1Feedback`、`competency::assigned`、`competency::badgeIssued`、`competency::achieved`、`manager::added`、`admin::added`、`author::added`、`integrationAdmin::added`、`social::commentedOnPost`、`social::curationRequest`、`social::commentedOnComment`、`social::postLive`、`social::postRejected`、`social::reportAbuse`、`social::addedAsModerator`、`social::postUploadFailed`、`social::userTaggedOnPostCommentReply`、`announcement::received` |

### 仅自我访问和筛选行为

- 管理员令牌未授权通过此路径读取其他用户的通知；用户ID相等性检查返回USER\_MISMATCH (HTTP 400)，包括用于管理员令牌的通知。
- read=true筛选器读取通知； read=false筛选器未读取通知。 忽略读取与显式选择任一子集是不同的。
- announcementsOnly默认为false。 如果为true，则仅返回公告通知（公告：：received channel），并且您同时发送的userSelectedChannels值不会缩小结果范围，尽管它仍然必须有效。
- userSelectedChannels接受参数表中重现的全部允许值。 空列表或省略列表选择内置的默认通道集；它不是每个历史通知类别的承诺。
- 语言默认值&#x200B;**en\_US**。 使用记录的区域设置值，例如en\_US、de\_DE、fr\_FR、es\_ES、zh\_CN、it\_IT、pt\_BR、ja\_JP；不受支持的值将回退到英语。 这会影响已渲染的通知内容，而不会影响授权边界。

### 分页和响应注意事项

已发布光标分页。 光标是一个整数位置。 非数字的游标被重置为零，因此格式不正确的游标重复第一页而不是完全失败，而负数则被HTTP 400拒绝。 仅当返回的页面已满时，才会发出下一光标，因此完整的最后一页之后可以跟随空页。 没有排序参数，因此不要假定采用最新优先排序。 遵循返回的继续操作，本地验证，检测重复，并且不要将其重新用作时间戳/更改流令牌。

**成功：**&#x200B;用户通知列表。 此GET不会发送通知、将通知标记为已读、确认操作或导出每个用户的收件箱。 此处未发布任何include参数。

消息可以包含引用modelIds/modelTypes/modelNames的索引占位符。 保留信件并退出所有渲染的内容。 属性表中的通道说明比上述允许列表短；请使用允许列表。

**常见问题：**&#x200B;路径用户不是登录用户，通道或页面值无效，或者通知服务无法返回请求的数据。 首先检查用户和过滤器。 通知会反映已启用的事件和渠道；请使用注册或成就记录进行学习历史记录报告。

### 解决请求错误

1. 检查响应状态/消息，并按照[排除错误](#troubleshoot-errors)中的匹配步骤操作。 在重试之前确认终结点权限并请求示例。
2. 要求管理员检查活动受众；仅使用登录用户的通知。
3. 对于课程提醒，请管理员或作者查看实例的通知提醒。

### 示例

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userNotifications?read=false&announcementsOnly=false&language=en_US&page[limit]=10
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userNotifications?announcementsOnly=true&language=fr_FR&page[limit]=10
Authorization: Bearer <token-whose-current-user-is-48213>
Accept: application/vnd.api+json;charset=UTF-8
```

## 端点23

**GET/users/{userId}/userSkills**

列出目标用户的技能进度/成就记录。 这不是所有帐户技能定义的列表，与技能兴趣不完全相同。

| 上下文 | 权限 | 广告费 |
| --- | --- | --- |
| Prime 中的讲师 | 学习者:read | 20转/分钟 |
| 管理员 | 管理员:read | 未发布 |

### 参数

| 参数 | 位置/类型 | 必需/默认 | 适用于 | 含义/允许的值 |
| --- | --- | --- | --- | --- |
| `include` | 查询/字符串 | 可选 | 两者 | 与每个记录一起返回的相关资源，如`skill`、`skillLevel`和`learnerBadge` |
| `page[offset]` | 查询/整数 | 可选；`0` | 两者 | 要在页面中显示的记录的起始索引 |
| `page[limit]` | 查询/整数 | 可选；`10` | 两者 | 每页显示的最大记录数。 API引用表示的最大值为10；未使用`include`时，最多可以接受100个 |
| `restrictPageLimitIncludes` | 查询/布尔值 | 可选；`false` | 两者 | 保留。 它没有效果；保持其未设置状态 |
| `sort` | 查询/字符串 | 可选；`"dateAchieved"` | 两者 | 要应用于结果的排序类型。 允许： `dateAchieved`，`-dateAchieved` |
| `userId` | 路径/字符串 | 必填项 | 两者 | 正在请求其技能的用户的ID |
| `ids` | 查询/数组 | 可选 | 两者 | 为其请求数据的用户技能ID。 最多10个ID |

### 授权和ID

学习者只能请求自己的用户ID。 管理员读取仍在该帐户内运行。 ID最多包含10个&#x200B;**userSkill记录ID**，而不是纯技能定义ID；不属于目标用户的ID将被`INCORRECT_FIELD_VALUE`拒绝（“某些ID不属于用户。”）。

偏移分页已发布。 默认排序为dateAchieved；对于最新的获得记录，请先使用 — dateAchieved。 可能会出现完成日期为空/不存在。 使用10 （移动式），然后使用PAGE\_LIMIT\_OVER\_MAX并回退到10 （移动式）。 可以缓存响应，因此不久前所做的更改可能不会立即显示。

### 阅读技能进度

skill、skillLevel、user、learnerBadge和learningObject为已发布的关系。 用户技能可通过learnerBadge连接到已获得的徽章；徽章定义详细信息可在支持的奖励关系中获取。 `pointsEarned`是该技能获得的积分。 它不是一般的游戏点数余额，没有完成日期也不是自动失败的请求。

**成功：**&#x200B;个包含所选资源的userSkill数组。 **失败：**&#x200B;学习者/用户不匹配、奖励/用户技能ID所有权不匹配、ID过大、包含/排序/页面无效、帐户用户或技能记录不可用以及加载失败。

阅读这些记录不会授予积分或设置熟练程度级别。 使用此GET之外支持的学习/技能工作流程来更改成就；不要从读取字段列表中发明POST/PATCH负载。

### 解决请求错误

1. 检查响应状态/消息，并按照[排除错误](#troubleshoot-errors)中的匹配步骤操作。 在重试之前确认终结点权限并请求示例。
2. 让管理员确认技能和学习者记录。
3. 让作者检查技能级别/积分分配以及相关学习是否已完成。

### 示例

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userSkills?include=skill,skillLevel,learnerBadge&page[offset]=0&page[limit]=10&sort=-dateAchieved
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userSkills?page[offset]=0&page[limit]=10&sort=dateAchieved
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

## 端点24

**GET/users/{userId}/userSkills/{id}**

读取目标用户的一个userSkill记录。 此ID是由userSkills列表返回的特定于学习者的技能记录标识符，而不是技能定义的ID。

| 上下文 | 权限 | 广告费 |
| --- | --- | --- |
| Prime 中的讲师 | 学习者:read | 15转/分钟 |
| 管理员 | 管理员:read | 未发布 |

### 参数

| 参数 | 位置/类型 | 必需/默认 | 适用于 | 含义/允许的值 |
| --- | --- | --- | --- | --- |
| `include` | 查询/字符串 | 可选 | 两者 | 与记录一起返回的相关资源，如`skill`、`skillLevel`和`learnerBadge` |
| `userId` | 路径/字符串 | 必填项 | 两者 | 正在请求其技能记录的用户的ID |
| `id` | 路径/字符串 | 必填项 | 两者 | 为其请求详细信息的用户技能的ID |

### 标识和响应

该API将检查userSkill ID是否属于路径用户，如果是学习者上下文，则检查路径用户是否为调用方。 管理令牌无法避免记录/用户一致性。 将ID视为不透明的字符串；不要通过连接用户和技能ID来构建它。

**成功：**&#x200B;个userSkill资源以及请求的技能/技能级别/学习者徽章数据（如果可用）。 dateAchieved、pointsEarned和关系描述记录，而不是通用的“专家”阈值或游戏钱包余额。

**失败：**&#x200B;用户/路径/记录不匹配、记录无效或不可用、包含无效、帐户/角色错误以及加载失败。 符号USER\_MISMATCH和INCORRECT\_FIELD\_VALUE都可出现在不同的检查中；解析实际错误字段，而不是假定简单错误响应结构。

使用端点23返回的记录ID代替下面的说明性占位符。

### 解决请求错误

1. 检查响应状态/消息，并按照[排除错误](#troubleshoot-errors)中的匹配步骤操作。 在重试之前确认终结点权限并请求示例。
2. 让管理员确认该用户技能ID属于目标学习者。
3. 如果预期成绩缺失，则要求作者检查相关技能/积分配置。

### 示例

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/userSkills/<user-skill-id>?include=skill,skillLevel,learnerBadge
Authorization: Bearer <authorized-token-for-this-user-context>
Accept: application/vnd.api+json;charset=UTF-8
```

## 端点25

**POST/users/externalGamificationPoint**

通过管理写入，将在外部系统中获得的游戏点数添加到已识别学习者的ALM帐户。 这是一种相加的事件工作流，而不是点数总和的一般设置器。

| 上下文 | 权限 | 广告费 |
| --- | --- | --- |
| Prime 中的讲师 | 不支持 | 不适用 |
| 管理员 | 管理员:write | 未发布 |

### 参数

没有路径或查询参数；请发送下面的JSON正文。

### 平面JSON负载和限制

| 属性 | 要求/验证 |
| --- | --- |
| userId | 字符串形式的目标帐户学习者ID。 该API不会检查用户是否存在，因此请先使用用户API确认ID |
| eventTime | 必需：实际外部收入事件的ISO 8601时间戳。 不拒绝不可分析的值；积分记录在1970-01-01。 有效值被截断为整秒 |
| 分值 | 从1到100000的整数 |
| source | 所需字符串，最多&#x200B;**128个字符**。 缺少的值返回“源中最多允许128个字符”；接受空字符串 |

参考文章中列出了“三个强制属性”，但列出了四个。 提供&#x200B;**所有四个**。 此负载中没有JSON:API数据包装，也没有发布的每个事件的外部ID/重复预防密钥属性。

发送有效的ISO 8601 `eventTime`、`points`的JSON整数、`userId`和`source`的字符串值以及128个字符以内的`source`。 发布之前在应用程序中验证这些项。 API不会拒绝键入错误的`eventTime`，因此将在1970-01-01处静默记录点，而非字符串`userId`或`source`或缺少的`points`值将导致常规服务器错误，而不是明确的消息。

### 配置、复制和结果检查

游戏启用、内部/外部学习者设置、范围/保密性和预期的奖励集成决定了帐户中的呈现/资格。 授予点数不会颁发徽章、完成课程、添加技能兴趣或注册学习者。 不要使用端点来模拟所有本机游戏任务规则。

维护您自己的稳定外部事件标识符和持久的处理日志，而不会假装事件密钥已由ALM本机消除重复。 重放请求可能会复制点。 时间戳加源不是记录的防止重复密钥。 过帐后超时是未知的交易结果，而不是证明未应用任何点数。

**成功：** API返回空正文；引用列表200。 不要求用户/积分资源或返回的事务ID。 读取相关的授权总数/报告，以根据支持的奖励工作流程确认结果。 **失败：**&#x200B;角色错误、从1到100000外指向错误、缺少源或源过长、非字符串`userId`或`source`、缺少`points`值和帐户策略错误。 即使在服务器诊断是一般情况下，也应在本地防止无效输入。

### 解决请求错误

1. 检查响应状态/消息，并按照[排除错误](#troubleshoot-errors)中的匹配步骤操作。 在重试之前确认终结点权限并请求示例。
2. 让管理员查看游戏>设置以及学习者的外部活动/奖励记录。
3. 无需更改作者内容。 纠正活动正文并在重新发送前检查以前的成功奖励。

### 示例

#### 从测试学习事件添加点数

**测试前：**&#x200B;选择&#x200B;**管理员**&#x200B;并授权给`admin:write`。 将学习者ID和`eventTime`替换为测试学习者和以UTC表示的实际事件时间。 将`points`作为介于1到100000之间的整数发送，并且使用最多128个字符的`source`。 要求管理员确认预期的游戏设置。

```http
POST https://learningmanager.adobe.com/primeapi/v2/users/externalGamificationPoint
Authorization: Bearer <admin-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**请求正文示例(JSON)**

```json
{
  "userId": "48213",
  "eventTime": "2026-11-20T08:00:00.000Z",
  "points": 10,
  "source": "External Training Portal"
}
```

**检查结果：**&#x200B;成功的响应可以为空。 在重新发送事件之前检查点数是否已应用。

## 端点26

**POST/avatar**

将已登录学习者的头像替换为您通过URL提供的图像。 此操作将作用于拥有令牌的学习者。 路径中没有用户ID。

| 上下文 | 权限 | 广告费 |
| --- | --- | --- |
| Prime 中的讲师 | 学习者:write | 20转/分钟 |
| 管理员 | 不支持 | 不适用 |

### 参数

没有路径或查询参数；请发送下面的JSON正文。

### 请求正文

| 属性 | 类型 | 要求 |
| --- | --- | --- |
| `imageUrl` | 字符串 | 必需。 新头像图像的URL。 API引用将其描述为S3 URL |

发送具有单个属性`imageUrl`的平面JSON对象。 没有JSON:API `data`包装器。 使用HTTP 400、标题`Bad request. Check url, params and headers`和消息`Missing attribute imageUrl in the request body`拒绝没有非空`imageUrl`的正文。

### 结果

**成功：**&#x200B;使用学习者的`user`资源的HTTP 200 （`data.type`为`user`）。 在响应中读取`data.attributes.avatarUrl`，然后用`GET /user`再次读取配置文件以确认存储的头像。 此操作没有`include`参数。

### 解决请求错误

1. 检查响应状态/消息，并按照[排除错误](#troubleshoot-errors)中的匹配步骤操作。 在重试之前确认终结点权限并请求示例。
2. 检查正文是否为具有非空`imageUrl`的JSON对象，并且图像URL是否为服务可以读取的图像URL。
3. 没有管理员或作者设置可以修复丢失的`imageUrl`；请更正请求。 如果响应是HTTP 401，请让集成管理员检查`learner:write`权限。

### 示例

**测试前：**&#x200B;选择&#x200B;**学习者**&#x200B;并授权给`learner:write`。 使用您控制的存储中的图像URL，并替换示例URL。

```http
POST https://learningmanager.adobe.com/primeapi/v2/avatar
Authorization: Bearer <learner-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**请求正文示例(JSON)**

```json
{
  "imageUrl": "https://example-bucket.s3.amazonaws.com/avatars/jordan-lee.png"
}
```

**缩写响应**

```json
{
  "data": {
    "id": "48213",
    "type": "user",
    "attributes": {
      "name": "Jordan Lee",
      "avatarUrl": "https://example.com/avatars/48213.png"
    }
  }
}
```

**检查结果：**&#x200B;确认`data.attributes.avatarUrl`，然后调用`GET /user`。 响应中的`avatarUrl`值是Learning Manager返回的URL；它不必等于您发送的`imageUrl`。

## 端点27

**DELETE/avatar**

删除已登录学习者的头像。 此操作将作用于拥有令牌的学习者。 路径中没有用户ID。

| 上下文 | 权限 | 广告费 |
| --- | --- | --- |
| Prime 中的讲师 | 学习者:write | 15转/分钟 |
| 管理员 | 不支持 | 不适用 |

### 参数

没有路径、查询或正文参数。

### 结果

**成功：**&#x200B;使用学习者的`user`资源的HTTP 200 （`data.type`为`user`）。 该服务将清除头像URL。 更新界面之前，请阅读`GET /user`并确认`avatarUrl`为空。 如果找不到用户，则请求返回HTTP 400，并返回消息`User doesn't exist`。

### 解决请求错误

1. 检查响应状态/消息，并按照[排除错误](#troubleshoot-errors)中的匹配步骤操作。 在重试之前确认终结点权限并请求示例。
2. 别送尸体。 检查令牌是否属于您要删除其头像的学习者，以及令牌是否具有`learner:write`。
3. 管理员或作者设置均不会更改此操作。 管理员令牌无法通过此路径删除其他学习者的头像。

### 示例

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/avatar
Authorization: Bearer <learner-write-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**检查结果：**&#x200B;调用`GET /user`并确认`data.attributes.avatarUrl`为空。

## 端点28

**GET/users/{id}/calendar**

列出学习者日历中的已计划会话。 选择月、季度、包含月的年或当月。 默认情况下，响应仅包含每个课程的最早会话；将`filter.allSessions=true`设置为接收每个会话。

| 上下文 | 权限 | 广告费 |
| --- | --- | --- |
| Prime 中的讲师 | 学习者:read | 12转/分钟 |
| 管理员 | 不支持 | 不适用 |

### 参数

| 参数 | 位置/类型 | 必需/默认 | 适用于 | 含义/允许的值 |
| --- | --- | --- | --- | --- |
| `id` | 路径/字符串 | 必填项 | Prime 中的讲师 | 学习者的用户ID。 使用来自`GET /user`的已登录学习者ID |
| `include` | 查询/字符串 | 可选 | Prime 中的讲师 | 每次会话返回的相关资源。 关系： `course`、`containerLO`、`instructors`、`room` |
| `month` | 查询/整数 | 可选 | Prime 中的讲师 | 列出的月份从1到12 |
| `year` | 查询/整数 | 可选 | Prime 中的讲师 | 列出的年份。 需要`month`。 该窗口最晚可以在当月结束后2年开始 |
| `quarter` | 查询/整数 | 可选 | Prime 中的讲师 | 从第1季度到第4季度。 季度采用管理员为帐户配置的财务起始日期。 不与`month`合并 |
| `currentMonthOnly` | 查询/布尔值 | 可选；`false` | Prime 中的讲师 | `true`仅列出当前月份。 不与`month`、`year`或`quarter`合并 |
| `filter.allSessions` | 查询/布尔值 | 可选；`false` | Prime 中的讲师 | `true`返回每个会话。 `false`仅返回每个课程的最早会话 |
| `filter.catalogIds` | 查询/数组 | 可选 | Prime 中的讲师 | 逗号分隔的目录ID。 将列表限制为学习者可以查看的目录中的课程。 当列表包含帐户的默认目录时，将忽略该过滤器 |

### 窗口规则和验证

- 如果月份为当前月份或更晚月份(UTC)，则没有`year`的`month`将使用当前年份，如果月份早于当前月份，则使用下一年份。
- `year`不含`month`将返回HTTP 400，返回消息`Month must be provided when year is specified.`
- 在当前月份之后超过2年的窗口返回带有消息`Requested date exceeds maximum allowed queryable duration. Maximum allowed is 2 years from current month.`的HTTP 400
- `currentMonthOnly=true`和`month`、`year`或`quarter`返回HTTP 400和消息`currMonthOnly parameter cannot be used with month, year, or quarter parameters.`
- `month`与`quarter`一起返回HTTP 400和消息`Both quarter and month field can not be set.`

这些验证错误使用标题`Bad request. Check url, params and headers`，消息位于`source.info`中。

### 结果

**成功：** `userCalendar`资源的列表，按`dateStart`排序，会话最早在前。 有关这些字段，请参阅[日历会话(`userCalendar`)](#calendar-session-usercalendar)。 条目`id`是不透明的值；请不要将其用作会话、课程或注册ID。 读取`courseType`、`sessionName`、`dateStart`和`dateEnd`以进行显示。 使用`enrolled`和`enrolledToCourseInstance`将学习者自己实例中的会话与同一课程中另一个实例的会话区分开来。

- 使用经理指派的注册方式的课程会话仅会针对学习者注册的实例显示。
- 空`data`数组不能证明学习者没有会话。 无法读取日历会返回空列表，窗口`filter.catalogIds`和学习者注册也会缩小结果范围。
- 该列表没有分页参数。 缩小窗口而不是请求更多记录。

### 解决请求错误

1. 检查响应状态/消息，并按照[排除错误](#troubleshoot-errors)中的匹配步骤操作。 在重试之前确认终结点权限并请求示例。
2. 将窗口参数与上述规则进行比较，一次发送一个窗口。 让管理员确认学习者的注册和目录访问权限，以及帐户的季度财务开始日期。
3. 不需要更改作者内容即可更正窗口。 仅在学习者自己的注册中缺少预期的会话时，才与作者核对课程会话。

### 示例

**测试前：**&#x200B;选择&#x200B;**学习者**&#x200B;并授权给`learner:read`。 将用户ID替换为已登录学习者的ID。

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/calendar?month=11&year=2026&filter.allSessions=true
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/calendar?quarter=4&include=course
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/calendar?currentMonthOnly=true
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**缩写响应**

```json
{
  "data": [
    {
      "id": "userCalendar_48213_90011",
      "type": "userCalendar",
      "attributes": {
        "courseName": "Workplace Safety Essentials",
        "courseInstanceName": "November Cohort",
        "courseType": "F2F",
        "sessionName": "Day 1: Equipment Safety",
        "dateStart": "2026-11-18T09:00:00.000Z",
        "dateEnd": "2026-11-18T12:00:00.000Z",
        "enrolled": true,
        "enrolledToCourseInstance": true,
        "location": "Room 4B",
        "month": 11,
        "quarter": 4
      },
      "relationships": {
        "course": {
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

**检查结果：**&#x200B;为每个会话读取`data[].attributes`。 仅当您请求`include=course`，同时匹配`included`中的`type`和`id`时，才解析`course`链接。

## 端点29

**GET/users/userNotifications/{id}**

按通知的ID读取通知。 使用该选项打开在通知列表中找到的通知（终结点22）。

| 上下文 | 权限 | 广告费 |
| --- | --- | --- |
| Prime 中的讲师 | 学习者:read | 15转/分钟 |
| 管理员 | 不支持 | 不适用 |

### 参数

| 参数 | 位置/类型 | 必需/默认 | 适用于 | 含义/允许的值 |
| --- | --- | --- | --- | --- |
| `id` | 路径/字符串 | 必填项 | Prime 中的讲师 | `GET /users/{userId}/userNotifications`返回的通知ID |
| `language` | 查询/字符串 | 可选；`"en_US"` | Prime 中的讲师 | 通知消息的语言。 允许： `en_US`、`de_DE`、`fr_FR`、`es_ES`、`zh_CN`、`it_IT`、`pt_BR`、`ja_JP` |

### 行为和结果

路径没有用户ID：它是`/users/userNotifications/{id}`。 使用已登录学习者自己的通知列表中的ID。

**成功：**&#x200B;具有一个`userNotification`资源的HTTP 200。 有关这些字段，请参阅[用户通知(`userNotification`)](#user-notification-usernotification)。 消息使用相同的`#idX`、`#typeX`和`#nameX`变量作为列表，并且`modelIds`、`modelTypes`和`modelNames`是属性，而不是关系。 此GET不会将通知标记为已读，并且没有`include`参数。 未知ID返回代码为`OBJECT_DOESNT_EXIST`、ID为`source.info`的HTTP 400。

### 解决请求错误

1. 检查响应状态/消息，并按照[排除错误](#troubleshoot-errors)中的匹配步骤操作。 在重试之前确认终结点权限并请求示例。
2. 从列表响应中复制通知ID，并且不要将用户ID添加到路径。
3. 如果您期望的通知不存在，请让管理员检查活动受众。 无需更改作者内容。

### 示例

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/userNotifications/5403117?language=en_US
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**缩写响应**

```json
{
  "data": {
    "id": "5403117",
    "type": "userNotification",
    "attributes": {
      "actionTaken": false,
      "channel": "course::adminEnrollment",
      "dateCreated": "2026-11-18T08:00:00.000Z",
      "message": "You have been enrolled in #name0.",
      "modelIds": ["course:77341"],
      "modelNames": ["Workplace Safety Essentials"],
      "modelTypes": ["learningObject"],
      "read": false
    }
  }
}
```

## 端点30

**PATCH/users/{userId}/userNotifications/{id}**

设置一个通知的阅读状态，并记录学习者是否执行了通知要求的操作。

| 上下文 | 权限 | 广告费 |
| --- | --- | --- |
| Prime 中的讲师 | 学习者:write | 60转/分钟 |
| 管理员 | 不支持 | 不适用 |

### 参数

| 参数 | 位置/类型 | 必需/默认 | 适用于 | 含义/允许的值 |
| --- | --- | --- | --- | --- |
| `userId` | 路径/字符串 | 必填项 | Prime 中的讲师 | 已登录学习者的用户ID |
| `id` | 路径/字符串 | 必填项 | Prime 中的讲师 | 通知列表返回的通知ID |
| 正文 | 正文/ JSON:API-style对象 | 必填项 | Prime 中的讲师 | 下面描述的`userNotification`正文 |

### 请求正文

| 属性 | 要求/验证 |
| --- | --- |
| `data.id` | 通知Id |
| `data.type` | `userNotification` |
| `data.attributes.read` | 所需的布尔值。 使用HTTP 400拒绝没有`read`的正文 |
| `data.attributes.actionTaken` | 可选布尔值。 `true`条记录学习者执行了操作 |
| `data.attributes.announcement` | 已忽略。 请勿依靠此操作来更改公告数据 |

仅发送`read`，并在需要时发送`actionTaken`。 读取返回的其他通知属性不是编辑属性。

### 结果和错误

**成功：**&#x200B;正文为空的HTTP 204（API引用列表200）。 不要分析JSON正文，然后再次读取通知（终结点29）以确认新状态。

**失败：**&#x200B;不是已登录学习者的`userId`返回HTTP 401，标题为`Unauthorized Access`，消息为`Logged in user is not same as requested user!`。 未知通知ID返回代码为`OBJECT_DOESNT_EXIST`的HTTP 400。

### 解决请求错误

1. 检查响应状态/消息，并按照[排除错误](#troubleshoot-errors)中的匹配步骤操作。 在重试之前确认终结点权限并请求示例。
2. 使用`GET /user`确认已登录学习者的ID，并在路径中使用它。 管理员令牌不会更改其他学习者的通知。
3. 向`Content-Type: application/vnd.api+json;charset=UTF-8`发送包含`data.attributes.read`的正文。 管理员或作者设置均不会更改此操作。

### 示例

**测试前：**&#x200B;选择&#x200B;**学习者**&#x200B;并授权给`learner:write`。 使用您自己的通知列表中的通知ID。

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/users/48213/userNotifications/5403117
Authorization: Bearer <learner-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**请求正文示例(JSON)**

```json
{
  "data": {
    "id": "5403117",
    "type": "userNotification",
    "attributes": {
      "read": true,
      "actionTaken": false
    }
  }
}
```

**检查结果：**&#x200B;成功的响应为空。 阅读`GET /users/userNotifications/5403117`并检查`read`和`actionTaken`。

## 端点31

**PUT/users/{userId}/userNotificationsMarkRead**

在一个请求中将多个通知标记为已读。

| 上下文 | 权限 | 广告费 |
| --- | --- | --- |
| Prime 中的讲师 | 学习者:write | 5转/分钟 |
| 管理员 | 不支持 | 不适用 |

### 参数

| 参数 | 位置/类型 | 必需/默认 | 适用于 | 含义/允许的值 |
| --- | --- | --- | --- | --- |
| `userId` | 路径/字符串 | 必填项 | Prime 中的讲师 | 已登录学习者的用户ID。 另一用户的ID返回`USER_MISMATCH` (HTTP 400) |
| 正文 | body/JSON数组 | 必填项 | Prime 中的讲师 | 标记为已读的通知ID |

### 请求正文

发送通知ID字符串的JSON数组。 此操作不使用`data`对象，它使用的内容类型与本指南中的其他写入操作不同：

```http
Content-Type: application/json;charset=UTF-8
```

参考中列出了5 rpm，这是通知操作中最低的速率，因此在一个请求中标记一批ID，而不是为每个ID发送一个请求。 发送您的应用程序从学习者自己的通知列表中读取的ID。

### 结果和错误

**成功：**&#x200B;正文为空的HTTP 204（API引用列表200）。 请勿解析JSON正文。 使用`read=false`读取通知列表，以确认哪些通知仍然未读。

**失败：**&#x200B;不是已登录学习者的`userId`返回标题为`User mismatch`的HTTP 400。

### 解决请求错误

1. 检查响应状态/消息，并按照[排除错误](#troubleshoot-errors)中的匹配步骤操作。 在重试之前确认终结点权限并请求示例。
2. 检查正文是否为纯JSON数组，并且`Content-Type`是否为`application/json;charset=UTF-8`，而不是JSON:API媒体类型。
3. 管理员或作者设置均不会更改此操作。 使用`GET /user`确认已登录学习者的ID。

### 示例

**测试前：**&#x200B;选择&#x200B;**学习者**&#x200B;并授权给`learner:write`。 使用您自己的列表中的通知ID替换ID。

```http
PUT https://learningmanager.adobe.com/primeapi/v2/users/48213/userNotificationsMarkRead
Authorization: Bearer <learner-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/json;charset=UTF-8
```

**请求正文示例(JSON)**

```json
["5403117", "5403118"]
```

**检查结果：**&#x200B;成功的响应为空。 列出带有`read=false`的通知，并确认不再返回ID。

## 端点32

**GET/userSettings**

阅读已登录学习者的设置。 此操作返回一个设置组：请勿打扰(DND)电子邮件设置。

| 上下文 | 权限 | 广告费 |
| --- | --- | --- |
| Prime 中的讲师 | 学习者:read | 15转/分钟 |
| 管理员 | 不支持 | 不适用 |

### 参数

没有路径、查询或正文参数。 此操作会解析已登录的学习者。

### 结果

**成功：**&#x200B;具有一个`userSetting`资源的HTTP 200。 有关这些字段，请参阅[用户设置(`userSetting`)](#user-setting-usersetting)。 阅读`data.id`（学习者的用户ID后跟`_setting`）和`data.attributes.dndSetting`。 每个DND值都是一个布尔值；`true`阻止此类电子邮件。

### 解决请求错误

1. 检查响应状态/消息，并按照[排除错误](#troubleshoot-errors)中的匹配步骤操作。 在重试之前确认终结点权限并请求示例。
2. 检查令牌是否为具有`learner:read`的学习者令牌。 管理员令牌无法通过此路径读取学习者的设置。
3. 管理员或作者设置均不会更改此操作。

### 示例

```http
GET https://learningmanager.adobe.com/primeapi/v2/userSettings
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**缩写响应**

```json
{
  "data": {
    "id": "48213_setting",
    "type": "userSetting",
    "attributes": {
      "type": "dnd",
      "dndSetting": {
        "blockDirectEmail": false,
        "blockDirectReportsEmail": false,
        "blockEscalationEmailToMgr": false,
        "blockSkipLevelReportsEmail": false
      }
    }
  }
}
```

## 端点33

**PATCH/userSettings**

更改已登录学习者的免打扰(DND)电子邮件设置。 更新是部分更新：仅更改您发送的设置。

| 上下文 | 权限 | 广告费 |
| --- | --- | --- |
| Prime 中的讲师 | 学习者:write | 15转/分钟 |
| 管理员 | 不支持 | 不适用 |

### 参数

没有路径或查询参数；请发送下面的JSON:API-style正文。

### 请求正文

| 属性 | 要求/验证 |
| --- | --- |
| `data.id` | 必需。 `GET /userSettings`返回的`id`：已登录学习者的用户ID后跟`_setting`。 缺少`id`将返回标题为`Data object missing`和消息为`userSetting id not found`的HTTP 400。 另一个用户的`id`返回`USER_MISMATCH` |
| `data.type` | `userSetting` |
| `data.attributes.type` | `dnd` |
| `data.attributes.dndSetting` | 所需对象。 发送一个或多个`blockDirectEmail`、`blockDirectReportsEmail`、`blockEscalationEmailToMgr`和`blockSkipLevelReportsEmail`，每个都作为布尔值。 仅更改您发送的值 |

使用HTTP 400、标题`Bad request. Check url, params and headers`和消息`Either some of the DND settings are not allowed or request payload not provided`拒绝没有受支持DND值的正文。

### 结果

**成功：**&#x200B;已更新`userSetting`资源的HTTP 200。 读取`data.attributes.dndSetting`以确认值。

### 解决请求错误

1. 检查响应状态/消息，并按照[排除错误](#troubleshoot-errors)中的匹配步骤操作。 在重试之前确认终结点权限并请求示例。
2. 读取`GET /userSettings`并将其`data.id`复制到正文中。 将布尔值发送为`true`或`false`，而不是字符串。
3. 管理员或作者设置均不会更改此操作。 管理员令牌无法通过此路径更改学习者的设置。

### 示例

**测试前：**&#x200B;选择&#x200B;**学习者**&#x200B;并授权给`learner:write`。 使用您自己的`GET /userSettings`响应中的`id`。

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/userSettings
Authorization: Bearer <learner-write-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**请求正文示例(JSON)**

```json
{
  "data": {
    "id": "48213_setting",
    "type": "userSetting",
    "attributes": {
      "type": "dnd",
      "dndSetting": {
        "blockDirectEmail": true
      }
    }
  }
}
```

**检查结果：**&#x200B;读取响应或调用`GET /userSettings`，并确认`blockDirectEmail`是`true`，而其他值保持不变。

## 端点34

**GET/loResourceGrades/{id}**

为已登录的学习者读取一个模块级别结果：花费的时间、通过状态、进度以及注册中一个学习对象资源（模块）的分数。

| 上下文 | 权限 | 广告费 |
| --- | --- | --- |
| Prime 中的讲师 | 学习者:read | 15转/分钟 |
| 管理员 | 不支持 | 不适用 |

### 参数

| 参数 | 位置/类型 | 必需/默认 | 适用于 | 含义/允许的值 |
| --- | --- | --- | --- | --- |
| `id` | 路径/字符串 | 必填项 | Prime 中的讲师 | 一个`learningObjectResourceGrade` ID。 从`GET /enrollments/{id}?include=loResourceGrades`的`data.relationships.loResourceGrades.data[]`中阅读该信息（学习对象指南中的学习者注册操作）。 完全按照返回的ID使用 |

### 行为和结果

**成功：**&#x200B;具有一个`learningObjectResourceGrade`资源的HTTP 200。 有关这些字段，请参阅[资源等级(`learningObjectResourceGrade`)](#resource-grade-learningobjectresourcegrade)，并按照`relationships.loResource`说明来标识该模块。 不要从其他ID构建等级ID，也不要通过拆分一个ID来查找其模块。 属于其他用户的级别将返回标题为`User mismatch`和消息为`Requested grade for another user!`的HTTP 400。 此操作没有`include`参数，并且是读取：终结点21中的管理员级别写入是不同的操作。

### 解决请求错误

1. 检查响应状态/消息，并按照[排除错误](#troubleshoot-errors)中的匹配步骤操作。 在重试之前确认终结点权限并请求示例。
2. 使用`include=loResourceGrades`再次阅读学习者的注册，然后从同一学习者令牌复制等级ID。
3. 让管理员确认学习者在目标实例中的注册。 仅当注册没有您期望的模块评分时，才要求作者检查模块。

### 示例

**测试前：**&#x200B;选择&#x200B;**学习者**&#x200B;并授权给`learner:read`。 将占位符替换为学习者自己的注册返回的等级ID。

```http
GET https://learningmanager.adobe.com/primeapi/v2/loResourceGrades/<grade-id-from-enrollment>
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**缩写响应**

```json
{
  "data": {
    "id": "<grade-id-from-enrollment>",
    "type": "learningObjectResourceGrade",
    "attributes": {
      "completed": true,
      "dateCompleted": "2026-11-20T10:15:00.000Z",
      "dateStarted": "2026-11-18T09:05:00.000Z",
      "duration": 2700,
      "hasPassed": true,
      "highestScore": 90,
      "maxScore": 100,
      "progressPercent": 100,
      "score": 90
    }
  }
}
```

## 排除错误

检查响应状态和随请求返回的错误信息。 错误详细信息可能显示在`code`、`title`、`source.info`或`meta`中；并非每个响应都包含相同的字段。 将消息与下面的步骤配对。

请求验证错误通常使用HTTP 400，而API角色检查使用HTTP 401。 服务故障可能返回其他状态，包括HTTP 503；不要将每5xx分类为仅网关响应。 Inspect显示实际的HTTP状态和可用错误字段。

**重要提示：**&#x200B;在重试之前更正可识别的验证失败。 通用HTTP 400本身并不确定原因；检查消息和目标配置，而不是假定每次此类故障都是永久性的。 如果不检查以前的结果，则不要重复积分、等级、重置或注册更改。

### 访问令牌或登录问题(`UNAUTHORIZED_ACCESS`， HTTP 401)

1. 检查请求是否包括`Authorization: Bearer <access-token>`以及令牌是否属于正确的区域帐户。 通过受支持的OAuth流程刷新已到期的令牌。
2. 如果令牌的授予权限与终结点所需的角色不匹配，则令牌也会被HTTP 401拒绝。 要求&#x200B;**集成管理员**&#x200B;打开&#x200B;**应用程序**，选择应用程序，并检查其学习者或管理员权限。 请&#x200B;**管理员**&#x200B;确认授权应用程序的人员具有所需的角色和活动帐户。
3. 在重复原始请求之前，使用令牌调用`GET /user`以确认已登录用户。 作者无需更改课程内容即可解决令牌问题。

### 不允许应用程序使用此操作（HTTP 401或HTTP 403）

1. 检查终结点权限表。 在URL中更改用户ID时，学习者令牌不会成为管理员令牌。
2. 请&#x200B;**集成管理员**&#x200B;检查&#x200B;**应用程序**&#x200B;中的应用程序权限。 请&#x200B;**管理员**&#x200B;确认&#x200B;**用户**&#x200B;中的目标用户角色以及为此集成批准的访问权限。
3. 对该角色使用支持的操作。 不要仅为了避开端点限制而授予更广泛的学习者访问权限。

### 记录不可用(`OBJECT_DOESNT_EXIST`， HTTP 400)

1. 检查区域主机和帐户，然后从授权列表响应中复制ID。 使用完整的ID和正确的资源类型。 缺失或隐藏的记录返回HTTP 400而不是404。
2. 请&#x200B;**管理员**&#x200B;确认帐户中存在该用户或项目，并且学习者具有预期的访问权限。
3. 请&#x200B;**作者**&#x200B;确认内容已发布，并且目标实例可用。 如果记录被有意删除、停用或未与该学习者共享，请使用相应的可用记录，而不是重试同一ID。

### 用户和记录不匹配（`USER_MISMATCH`、`INCORRECT_FIELD_VALUE`或所有权消息）

1. 使用`GET /user`标识当前调用方。 对于仅学习者自访问，使用该用户ID。 对于管理员请求，确认注册、徽章或技能记录属于URL中的用户。
2. 请&#x200B;**管理员**&#x200B;确认&#x200B;**用户**&#x200B;中的预期学习者，并在相关情况下确认该学习者的注册或成就。 从相应的用户特定读取API复制记录ID，而不是构建它们。
3. 请更正用户/记录对，然后重试。 对于通知终结点，即使使用管理员令牌也可使用当前调用方的ID；作者或UI角色更改无法删除该终结点限制。

### 缺少所需信息（`DATA_OBJECT_MISSING`、`FILED_MISSING`、`MISSING_PARAM`或缺少参数）

1. 将该请求与端点示例进行比较。 提供所需的路径/查询值和正确的正文结构。 某些写操作使用`data`对象；点事务使用平面JSON对象。
2. 对于缺少的用户字段，请让&#x200B;**管理员**&#x200B;检查该帐户所需的配置文件和活动字段信息。 如果缺少课程或实例信息，请让&#x200B;**作者**&#x200B;或&#x200B;**管理员**&#x200B;确认预期的内容和实例。
3. 发送更正后的请求。 如果问题只是遗漏的参数或正文字段，则无需更改UI设置。

### 不接受值或数据类型（`FIELD_TYPE_INCORRECT`、`INCORRECT_FIELD_VALUE`或HTTP 400）

1. 检查终结点表中的字段名称、大小写、允许的值和JSON类型。 以数字形式发送数字，以`true`或`false`形式发送布尔值，以字符串形式发送ID。
2. 如果该值来自帐户配置，请让&#x200B;**管理员**&#x200B;确认字段名称和允许的选择。 如果它涉及课程、模块、技能或实例，请让&#x200B;**作者**&#x200B;检查项目是否按预期配置。
3. 通过相应的读取API检索全新ID，并在更正请求后重试。 请勿更改不相关的帐户设置以进行无效的值传递。

### 相关信息路径不可用(`MODEL_PATH_DOESNT_EXIST`)

1. 删除`include`并确认基本调用成功。 检查终结点和角色是否支持`include`。
2. 使用Swagger API参考中的响应关系和模型，一次添加一个关系。 仅使用关系名称，而不是`data`、`included`、属性名称或ID。
3. 如果路径有效但相关值为空，请让&#x200B;**作者**&#x200B;检查适用的技能、徽章、实例或内容关联。 请&#x200B;**管理员**&#x200B;检查访问权限。 配置更改不能使不受支持的关系名称有效。

### 包含路径太长(`TOO_LONG_MODEL_PATH`)

1. 统计每个逗号分隔的包含路径中的点分隔关系名称。 将每个路径保留在七段内。
2. 将长请求拆分为较小的包含和单独支持的详细信息调用。 保持相同的帐户和用户权限。
3. 路径长度不需要更改管理员或作者UI。 如果较短的请求仍然无法检索相关项目，则单独确认访问。

### 提供的ID过多（`BAD_REQUEST`；消息：一次可以传递的最大ID数为10）

1. 对提交的ID计数，包括重复项。 将每个请求最多保留为10个ID，并使用端点所需的确切列表格式。
2. 从逗号分隔的查询列表中删除空条目、括号或引号。 请将实际的JSON数组仅保留在请求体预期的位置。
3. 将较大的查找拆分为批处理。 没有管理员或作者设置会增加此请求限制。

### 请求的页面大小太大(`PAGE_LIMIT_OVER_MAX`)

1. 设置`page[limit]=10`并重试。 任何具有`include`的请求限制为每页10条记录。
2. 在阅读后续页面时，请保持相同的角色、筛选器和支持的连续值。 在使用不含`include`的较大页面之前，请检查Swagger API引用。
3. 管理员或作者无需更改任何内容设置。

### 无法识别所选字段（`INCORRECT_FIELD_KEY`或`INCORRECT_FIELD_VALUE`）

1. 检查Swagger API引用中的`fields[resourceType]`和选定的字段名称。 从`attributes`中读取属性；它不是自动的`include`关系。
2. 如果您使用的是自定义用户字段，请让&#x200B;**管理员**&#x200B;确认其确切名称和允许的值。 对于缺少的平移内容，请让&#x200B;**作者**&#x200B;检查课程或学习计划的语言条目。
3. 更正选择项或将其删除以检查标准回复。 拼写或资源类型错误必须在请求中修复，而不是通过更改学习者的权限修复。

### 不支持所选的排序顺序（`INCORRECT_SORT_FIELD`或`SORT_FIELD_NOT_SUPPORTED`）

1. 使用为终结点和角色列出的排序值之一。 不要假定每一类都支持前导减号。
2. 请&#x200B;**管理员**&#x200B;检查学习者的注册，并请&#x200B;**作者**&#x200B;仅在缺少预期数据时检查相关实例日期；UI更改无法启用未针对终结点列出的排序。
3. 选择其他支持的排序。 更改课程截止日期不会启用该端点或角色无法使用的排序。 在`/users`和组成员列表中，`name`排序被拒绝，除非为帐户启用了旧版名称排序。

### 无法合并筛选器（`INCORRECT_FILTER`、`FILED_UNEXPECTED`或`BAD_REQUEST`）

1. 从基本呼叫开始，一次添加一个筛选器。 请遵循ID、游戏和技能兴趣类型的端点规则。
2. 要求&#x200B;**管理员**&#x200B;检查筛选器使用的帐户值，例如用户组或游戏设置。
3. 对不兼容的选择使用单独的请求。 UI设置不能使不受支持的筛选器组合有效。

### 请求正文、方法或标头不正确（HTTP 400；还可能出现其他HTTP状态）

HTTP 400可以使用`Method Not Supported`、`Unsupported Media Types`、`Missing Parameter`或`Invalid format supplied for attributes/body, please check your input payload`。 根据返回的标题和信息更正请求。

1. 检查HTTP方法、URL、`Accept`标头和终结点的请求示例。 对于JSON正文，请使用所需的内容类型和有效的JSON。
2. 不要将查询参数移到JSON正文中或将`data`包装器添加到平面正文操作。 检查所需的关系类型和路径/正文ID。
3. 不需要更改作者或管理员内容。 请&#x200B;**集成管理员**&#x200B;仅在代理或中间件重写方法、标头或正文时检查它。

### 请求受到限制(HTTP 429)

1. 暂停请求，并在返回时关注`Retry-After`。 检查终结点限制是每分钟还是每小时。
2. 请&#x200B;**集成管理员**&#x200B;检查并行作业、重复轮询和使用相同帐户的其他应用程序。 减少并行请求，并在支持的限制内使用分页或批处理。
3. 以有界延迟重试。 作者无需更改学习内容。 对于结果不确定的写作，请在再次发送之前检查结果。

### 无法完成请求（`ERROR_OTHER`、`ERROR_INTERNAL`、`CREATION_FAILED`或HTTP 5xx）

1. 记录响应状态、错误消息和任何请求ID。 在共享诊断之前，请删除令牌、机密、已签名的URL和个人数据。
2. 对于超时后的HTTP 5xx响应或未知结果，请检查用户、注册、等级、重置或点数的更改是否已在重复它之前生效。 具有一般错误名称的HTTP 400本身不标识原因。 纠正已知的验证失败，然后重试。 例如，删除未知用户（“无法找到用户。”） 以及学习者不同于路径用户的模块级请求。 更正请求，而不是重试未更改的请求。
3. 请&#x200B;**管理员**&#x200B;检查目标记录，并在消息发现内容问题时让&#x200B;**作者**&#x200B;检查相关内容。 如果问题仍然存在，请联系Adobe Learning Manager支持以获得密文请求和响应。

### 用户已存在或所需的配置文件值无效(`ERROR_GENERIC`)

1. 检查电子邮件、`userUniqueId`和必需的自定义字段。 同一消息“电子邮件ID或UUID已存在或活动字段中包含无效字符。”包含重复电子邮件、重复唯一ID和活动字段中无效的字符。 请勿仅为了绕过现有标识而使用其他拼写重试创建。
2. 请&#x200B;**管理员**&#x200B;搜索&#x200B;**用户>内部**&#x200B;和&#x200B;**用户>外部**，检查匹配的配置文件，并确认正确的活动字段值。 在HR、目录、CSV或连接器所有者管理配置文件时与其协调。
3. 酌情使用现有用户和支持的更新。 作者无需更改课程内容。 超时后，在发送另一个创建请求之前确认是否已创建用户。

### 配置文件更新被拒绝或者更改不可见

1. 将`data.id`与调用方支持的URL用户ID和仅发送字段匹配。 学习者可以更新其受支持的首选项，但无法更新配置文件中返回的每个字段，管理员PATCH会更改一组不同的字段（请参阅端点8）。
2. 请&#x200B;**管理员**&#x200B;打开用户的&#x200B;**编辑配置文件**&#x200B;视图，并检查预期值、当前帐户状态、必需的活动字段以及拥有这些详细信息的系统。 PATCH从不更改用户的状态；正文中的`state`值将被忽略。
3. 处理之后再次读取配置文件。 如果上游集成恢复较早的值，请解决数据所有权冲突。 用户配置文件字段或权限错误不需要更改作者。

### 已阻止注册请求

1. 确认目标用户，完成`loId`并匹配`loInstanceId`。 这些用户注册操作需要管理员访问权限；创建操作使用查询参数，而不是JSON正文。
2. 请&#x200B;**管理员**&#x200B;检查学习者在目标课程或学习计划实例上的注册情况，并检查响应中确定的任何名额、截止日期、审批或帐户限制。
3. 要求&#x200B;**作者**&#x200B;检查发布、实例配置、注册类型和先决条件。 确认预期配置后，通过受支持的工作流程重试。 通过更改UI设置，未启用工作辅助取消注册和非课程注册PATCH。

### 课程访问日期更新失败

1. 在URL和正文中使用相同的注册ID。 将不晚于`2038-01-19T03:14:07.000Z`提供`attributes.lastAccessDate`作为有效的ISO 8601时间戳。
2. 请&#x200B;**管理员**&#x200B;确认学习者的课程注册和预期内容访问结束日期。 这不是上次查看的时间戳或常规完成更新。
3. 更正请求中的日期或目标并读回注册。 作者无需更改课程内容即可修复格式错误或不受支持的学习对象类型。

### 模块重置被拒绝

1. 使用课程及其当前`loResourceId`。 在学习者请求中，使用调用者自己的ID（否则`BAD_REQUEST`“无效用户ID”），并在几秒钟内提供`i_qp_reset`、`i_qp_started_time`和`close`。 对于管理员请求，错误名称`UNENROLLED_COURSE`、`COURSE_MODULE_MISMATCH`和`MODULE_RESET_NON_EXCLUSIVE_COURSE`指向缺失的注册、不在课程当前模块列表中的模块以及属于学习计划或认证的课程。
2. 要求&#x200B;**管理员**&#x200B;确认学习者已注册、所选模块属于该课程实例，以及重置操作对该注册可用。 检查课程是学习计划还是认证的一部分，以及多次尝试被禁用或用尽。
3. 要求&#x200B;**作者**&#x200B;确认模块版本和相关重置/多次尝试设置。 请勿仅为了绕过重置限制而更改完成或成员资格。 在重复不确定的重置请求之前检查当前尝试，并读取响应正文，而不只是读取状态。

### 模块等级被拒绝或进度未达到预期

1. 将路径学习者与`learner`关系匹配，并使用正确的`course`、`module`和`courseInstance` ID（对于多实例注册）。 提供完整的预期成绩标志和分数。 正文中与路径用户不同的学习者会在写入任何内容之前返回HTTP 400 (`ERROR_INTERNAL`)；请更正该错误，而不是重试。
2. 请&#x200B;**管理员**&#x200B;确认学习者在所选实例中的注册。 要求&#x200B;**作者**&#x200B;检查模块版本、完成要求、通过条件和gradebook设置（如适用）。
3. 在重试之前，先阅读已处理的等级或注册。 回应中的标识符不是已保存的等级ID，并不意味着已更新每门课程、技能、徽章和通知。 如果使用源属性，请同时提供两个支持的源参数。

### 游戏点数被拒绝、缺失或重复

1. 对于外部点，发送包含`userId`、有效ISO时间戳（位于`eventTime`中）、整数`points`（介于1和100000之间）以及最多`source` 128个字符的平面JSON。 请自行检查`eventTime`，因为API在1970-01-01处记录了一个无法分析的值，而不是将其拒绝。 对于兑换，请在所需的平面正文中发送已批准的`pointsToBeRedeemed`值。
2. 请&#x200B;**管理员**&#x200B;检查&#x200B;**游戏>设置**，包括&#x200B;**游戏功能**、范围和机密性设置，供预期的内部或外部学习者使用。 将学习者的ALM点数与外部奖励记录进行比较。
3. 在重新发送奖励之前，请检查以前的奖励或兑换是否已应用。 保留您自己的活动/兑换参考以防止重复。 作者无需更改学习内容即可修复点数请求格式或奖励授权。

### 缺少技能兴趣或获得的技能

1. 使用`filter.skillInterestTypes=ADMIN_DEFINED`或`INDUSTRY_ALIGNED`表示兴趣，使用呼叫者自己的ID表示学习者请求。 需要成就或进步时，请单独阅读`userSkills`。
2. 请&#x200B;**管理员**&#x200B;检查帐户的技能定义以及学习者是否可以使用业界公认的技能（如果没有，则请求返回`EXTERNAL_SKILLS_UNSUPPORTED`）。 对于已习得的技能，请让&#x200B;**作者**&#x200B;检查技能级别和分配给已完成内容的积分。
3. 确认学习结果后，重复正确阅读。 仅凭兴趣无法授予积分或证明已达到技能水平。

### 通知缺失或错误用户的请求失败

1. 使用`GET /user`并请求该用户ID的通知，包括管理员令牌。 检查`read`、`announcementsOnly`、`language`和所选频道。
2. 请&#x200B;**管理员**&#x200B;查看与事件相关的通知或公告受众。 有关课程提醒时间，请让&#x200B;**管理员**&#x200B;或&#x200B;**作者**&#x200B;查看预期课程实例上的&#x200B;**通知警报**。
3. 使用返回的光标并检查重复页面。 UI角色更改无法使此终结点读取其他用户的收件箱，并且列出的通知不会将他们标记为已读取或发送他们。

### 学习者自助服务请求被拒绝（头像、日历、通知更新、设置或资源等级）

1. 检查操作的主体。 头像上传采用包含`imageUrl`的平面JSON对象。 通知更新获取包含`attributes.read`的JSON:API-style正文。 Mark-read采用带`Content-Type: application/json;charset=UTF-8`的纯JSON数组。 设置更新采用`<userId>_setting`格式的`data.id`和至少具有一个布尔值的`dndSetting`对象。
2. 使用已登录学习者的ID。 不同的用户为通知更新返回`Unauthorized Access`，为标记读取、设置更新和资源等级返回`USER_MISMATCH`。 这些操作不接受管理员令牌。
3. 对于日历，发送一个窗口并遵循其规则： `year`需要`month`，`currentMonthOnly`未与`month`、`year`或`quarter`合并，`month`未与`quarter`合并。 请&#x200B;**管理员**&#x200B;检查学习者的注册、目录访问权限和财务开始日期。 请求格式错误不需要更改作者。

### 响应示例

使用HTTP状态和响应中的所有详细信息来选择相应的故障排除步骤。 以下示例显示了一个错误响应。 成功响应为空不需要分析为JSON。

```json
{
  "status": "BAD_REQUEST",
  "code": "OBJECT_DOESNT_EXIST",
  "title": "Object doesn't exist",
  "source": {"info": "48213"}
}
```

## 重要使用说明

1. 用户操作具有不同的权限。 有些功能仅限管理员使用，有几个学习者操作仅限来电者自己的信息。 在选择应用程序权限之前，请检查每个端点。
2. **管理员不是无限制的数据覆盖。** 即使在Admin:read下，通知也是自助性的；记录/用户所有权检查仍适用于注册、技能和徽章。
3. **重置操作上列出的读取作用域不能使重置安全。** 按更改将其分类，并使用明确授权的工作流程。
4. **读取模型不是写入允许列表。** 无法通过编辑任意返回的PATCH字段来构建学习者个人资料用户。
5. **当前用户与目标用户有关。** /user没有路径目标。 /users/{id}是带有可视性检查的明确目标读取。
6. **内部/外部群体不可互换。** 外部学习者可见性可能受注册个人资料限制，而POST/users只能创建“内部”内容。
7. **用户发现可以有意返回空成功。** 帐户游戏/社会可见性和人口规则可能会限制学习者列表，而不考虑有效的身份验证。
8. **对等用户字段已标记密文。** API参考中的共享字段列表并不保证学习者可以访问其他用户的电子邮件、唯一ID、角色、活动/自定义字段、配置文件、区域设置/时区、上次登录日期或经理。 帐户关系未标记密文。
9. **活动字段是帐户配置。** 字段名称/值、可编辑性、所需标识符和上游所有权不同；一个帐户的有效负载不是另一个帐户的字段列表。
10. **PATCH从不更改状态，两个角色编辑不同的字段。** 忽略`state`值。 管理员PATCH不是学习者PATCH的超集，条件异步字段处理是回读的原因，而不是原子部分更新的假设。
11. **所有五个用户注册路径都是仅限管理员使用的。** 自用户ID不会将其转换为学习者端点。
12. **注册创建使用查询参数。** 从其他API复制的JSON正文可忽略或绑定失败。
13. **注册PATCH仅限课程lastAccessDate。** 该字段是内容访问结束日期，而不是最近的活动、进度、分数或完成状态。
14. **工作辅助注册操作不对称。** 通过通用注册路径列出/创建不支持工作辅助取消注册。
15. **多个实例需要显式标识。** 小学习对象注册不是完整的多实例历史记录。 模块级归因需要courseInstance才能进行多实例注册。 管理员操作需要`allowMultiEnrollment=true`额外注册，该注册具有自己的注册ID，并且不在默认列表中。 删除主注册可以升级其他注册。
16. **模块重置仅针对课程，特定于角色。** 学习者控制实际操作中必须将API引用标记设为可选；管理员重置操作会拒绝学习计划或认证中的课程。
17. **模块等级不是部分等级。** 缺少标志/分数将变为false/zero。 构建完整的预期状态，并使用完全相同的课程/模块/课程实例关系。
18. **等级响应响应响应请求。** 其标识符不是立即可见的已保存等级ID、重新计算的成绩单或每个下游徽章/技能/通知的校样。
19. **兴趣不是成就。** skillInterests和userSkills回答不同的问题；业界公认的支持是相互依赖的，兴趣类型是强制性的。
20. **徽章列表分页因角色而异。** 学习者偏移，管理员光标；每个学习对象徽章仅限管理员使用，并报告“无奖励”为HTTP 400。 任何光标都不应描述为保存位置以供日后同步。
21. **断言不是下载。** assertionUrl指向JSON，而不是烘焙的图像或PDF。 图稿是徽章定义，而不是自动成为特定于学习者的可下载凭据。
22. **通知GET是只读的。** 它不标记已读或发送消息；通知流不是标准的完成/奖励分类帐。
23. **格式错误的通知游标可以重复数据。** 非数字光标重置到第一页；在本地保护并检测重复延续。
24. **作用域/可见性错误可以是400。** 并非每个与授权相邻的条件都使用401，而缺失的记录通常不使用404。
25. **错误响应形状不同。** 处理顶级代码/标题/源、元数据诊断、空写入成功和非JSON网关。
26. **发布的页面上限和实际行为可能不同。** 使用10可移动；某些列表最多可接受100个而不包含，并且任何包含include的请求仅限于10个。 批次ID保持为独立状态。
27. **费率有单位。** 500 rph比500 rpm要紧得多。 不要并行每个用户的导出，因为每个端点共享一个配额。
28. **外部点事件是重复敏感事件。** 此处未建立防止重复密钥/事件ID属性；时间戳/源不是重复数据删除保证。
29. **兑换不是总余额设置者。** 保留奖励批准/履行和处理日志；请勿使用负值/模糊值作为点重置API。
30. **不清除“删除”。** 删除用户是一种软删除，而不是承诺跨身份、报告、历史学习或每个连接的系统进行不可逆的擦除。
31. **创建未完成注册。** 创建的记录不是电子邮件验证、登录、已完成入门培训或自动内容授权的证明。
32. **电子邮件帐户发现不是身份验证。** 帐户关联不建立登录用户或授权读取该人员的个人资料。
33. **配置的奖励和实际获得的奖励不同。** 课程配置中的徽章/技能不能证明用户已获得徽章/技能；编写等级可能会产生受完成规则控制的下游效果。
34. **延迟读取模型需要结果检查。** 帐户字段处理、报告、缓存和成就不需要同时更新；此处不发布通用传播承诺。
35. **学习者自助服务操作仅供学习者使用。** 头像、日历、通知详细信息、通知更新、标记读取、设置和资源级别读取（端点26到34）在管理员上下文中不可用。 管理员令牌无法通过它们代表学习者进行操作。
36. **某些新写入未返回正文。** 通知更新和标记读取返回HTTP 204。 头像上传和移除将返回用户资源，设置更新将返回设置。 不需要从204版开始JSON。
37. **标记读取不是JSON:API。** 它采用具有`application/json`内容类型的纯JSON数组，与本指南中的其他写入操作不同。
38. **日历是窗口，不是源。** 它没有分页；请选择月、季度、包含月的年或当月。 空列表不能证明没有会话。

### UI行为与API行为

| UI观察 | API解释 | 更正操作 |
| --- | --- | --- |
| 管理员可以创建外部注册配置文件 | POST/users仍只接受内部使用 | 使用支持的外部登入工作流程 |
| UI显示同事的姓名 | 学习者个人资料仍可将电子邮件/自定义字段标记为密文 | 呈现可选字段并尊重对等方隐私 |
| 用户可以编辑所选的配置文件首选项 | 学习者PATCH不是任意编辑管理员个人资料 | 使用特定于角色的字段集和配置的自我更新功能 |
| UI提供了许多注册操作 | 这些路径具有管理范围和特定类型的限制 | 使用实际授权操作并验证实例标识 |
| UI显示“上次访问”的活动 | API注册上次访问日期此处表示访问结束日期 | 对于上次查看时间，使用单独支持的活动/报告字段 |
| 学习者看到多次尝试 | 学习者重置控件可管理尝试关闭/新行为 | 使用真实时代秒数并更正接近优先顺序 |
| 管理员有一个重置选项 | 课程注册/模块/版本以及学习计划或认证检查仍然可以拒绝API调用 | 在重置产品之前验证先决条件 |
| UI将某项技能显示为兴趣 | 它可能未实现，也可能没有实现日期 | 单独阅读skillInterests和userSkills |
| UI下载徽章PDF/图像 | userBadge返回断言URL和相关定义 | 请勿将断言JSON替换为UI下载 |
| 管理员可以查看组织数据 | 通知端点仍检查自用户ID | 不构建任意用户收件箱代理 |
| UI更新点数/奖励显示 | 外部奖励和兑换是截然不同的写法 | 保留事件/兑换日志并检查模糊结果的结果 |
| UI具有删除/清除管理 | DELETE用户是软删除，而不是已记录的清除工作流程 | 遵循支持的生命周期/保留操作 |

## 构建常见工作流程

### 经过身份验证的学习者个人资料和信息板

1. 使用/userBootstrap身份并保留实际的调用方/帐户上下文。
2. 使用每个端点的角色特定分页和所需过滤器，检索自徽章、技能兴趣、技能、组和通知数据。
3. 保持兴趣与成就的对比，以及徽章定义与已获得的奖励的对比。
4. 正常呈现缺失/标记为密文的字段和空列表；检查部分加载错误。
5. 使用调用者自己的ID通过PATCH/users/{id}仅更新支持的学习者首选项；重新读取受异步/配置的字段处理影响的值。

**依赖项：**&#x200B;许可的身份验证学习者、帐户功能、配置的兴趣/组/内容。 **避免：**&#x200B;浏览器代码中的管理员凭据、任意用户选择器、随处复制的一个分页方案以及伪造的活动/成就字段。

### 受控的内部用户设置

1. 确定授权身份源以及稳定的集成方人员映射。
2. 构建POST/users，其中不含data.id、必需的INTERNAL/name/email值以及支持的帐户必需字段。
3. 成功后，保留返回的ALM ID。 仅在获得此集成授权并拥有该集成时，才执行单独支持的经理/字段/配置文件更新。
4. 超时后，请解析记录是否已经存在，然后重试。 不要随意将电子邮件/UUID更改为“使创作有效”。
5. 单独验证注册/登录/授权；返回的用户资源未完成所有入门培训任务。

**依赖项：**&#x200B;活动字段/唯一ID策略、有效管理器、标识连接器所有权、OAuth权限。 **避免：**&#x200B;将POST视为添加或更新或外部注册API。

### 行政名册和小组审计

1. 使用管理员用户和组成员读取；将目录和游戏筛选请求分开。
2. 遍历具有实际支持的延续/偏移限制和当前ID排序的页面。
3. 比较组成员资格和用户状态，而不将重复项作为不同的人员求和。
4. 有意处理生命周期更改和已删除/隐藏的记录；不要将读取扫描调用为持久的删除源。
5. 将日志/导出中的个人/自定义字段标记为密文并范围报告访问权限。

**依赖项：**&#x200B;有效的组ID、帐户权限、保留/隐私策略。 **避免：**&#x200B;导出学习者目录、弃用的名称排序假设并将只读组视为直接可编辑。

### 分配课程并验证实际实例注册

1. 通过内容API发现预期课程及其实例。
2. 验证目标用户/帐户和分配策略；明确选择allowMultiEnrollment行为。 仅使用`true`为已在课程中拥有有效小注册的学习者添加第二个实例中的注册。
3. POST管理员注册查询参数。
4. 保留返回的注册ID，用learningObject/loInstance includes将其读回，并检查其实际状态。
5. 在重新发送不明确的分配之前，请检查当前登记。 将课程完成/成绩和内容访问截止日期更改与分配分开。

**依赖项：**&#x200B;发布、实例配置、用户有效性、名额/截止日期/策略、多注册设置。 **避免：**&#x200B;猜测的实例ID，并将200视为全新已完成注册的证明。

### 更改课程访问窗口

1. 阅读正确用户的注册并确认目标是课程注册。
2. 获得对预定内容访问结束日期的批准。
3. 具有匹配的URL/正文ID和在2038上限内的有效ISO时间戳的lastAccessDatePATCH。
4. 读回日期；不推断completionDeadline或上次查看的活动有更改。

**依赖项：**&#x200B;帐户授权和预期访问策略。 **避免：**&#x200B;任意进度/完成字段和非课程目标。

### 外部模块等级引入

1. 将外部学习者、课程、课程实例和模块映射到准确支持的等级资源标识。
2. 读取/构造完整的预期标志/分数/时间戳状态；不发出仅分数部分负载。
3. 提供学习者/模块/课程关系以及多实例注册所需的实例。
4. 仅当需要两个受支持的源参数时，才发布具有授权的源属性。
5. 处理后检查注册/等级/报告；响应负载/ID不是授权重新计算的转录。

**依赖项：**&#x200B;注册、正确的内容版本、完成/分级簿规则、写入权限。 **避免：**&#x200B;盲重试、错误的实例，并将级别引入视为徽章颁发快捷键。

### 安全重置支持工作流程

1. 验证学习者/注册、课程资源/模块版本、当前尝试次数和允许的重置策略。
2. 将学习者尝试关闭/新控件与管理重置区分开来。
3. 对于学习者流程，请提供真实的历时秒和明确的布尔值；了解紧密的优先级。
4. 对于管理流程，请检查学习计划/认证课程限制和尝试设置（多次尝试被禁用或耗尽）。
5. 在任何重播之前确认进度/尝试结果；保留已批准重置意图的密文审核跟踪。

**依赖项：**&#x200B;仅课程目标、有效注册、帐户/内容重置/尝试配置。 **避免：**&#x200B;将重置视为只读，因为其读取范围和伪造的时间戳。

### 外部游戏事件桥

1. 在您自己的系统中使用稳定的外部事件ID验证受信任的外部事件。
2. 维护持久的重复数据消除/处理日志；记录准确的学习者、时间、点和来源。
3. 发送包含所有四个字段、整数点1..100000、源&lt;=128个字符以及您已自己验证的有效事件时间戳（API接受不可分析的时间）的平面JSON。
4. 在结果检查中标记不确定结果，而不是立即重现。
5. 积分奖励与兑换、本机任务评分、技能、徽章和学习完成情况分开。

**依赖项：**&#x200B;奖励授权、帐户游戏配置、有效的目标学习者。 **避免：**&#x200B;假设source+timestamp是服务器支持的防止重复密钥。

### 授权奖励赎回

1. 在受信任的后端对请求者进行身份验证/授权并奖励选择。
2. 检查支持的余额/帐户策略，并创建您自己的兑换意图记录。
3. 在admin:write下提交所需的pointsToBeRedeeded字段。
4. 接受成功的空响应；通过受支持的工作流程检查履行情况并点明结果。
5. 在超时后从不进行两次兑换，而不检查是否应用了上一个操作。

**依赖项：**&#x200B;奖励/平衡策略、安全管理、记录保留和隐私要求。 **避免：**&#x200B;客户端提供的任意用户ID、负点技巧或返回的总期望值不在API引用中。

### 无公开用户目录的凭据共享

1. 使用授权自身/管理员读取解析实际的用户徽章和定义。
2. 仅在需要并允许提供同意姓名时，才添加include=learner 。
3. 将共享引用绑定到一个授权学习者/奖励；仅发布批准的显示字段。
4. 支持过期/吊销并使用颁发者/提供者验证的有效性。
5. 不要公开匿名管理员令牌代理或普通学习者订阅源；请确认支持预期的外部共享。

**依赖项：**&#x200B;同意、合法裁决、隐私控制、提供程序验证。 **避免：**&#x200B;完整的包含用户信息披露、断言为PDF假设和无限制的公开奖励ID。

### 处理学习者的通知

1. 列出已登录学习者（端点22）的通知，例如`read=false`，并保留返回的ID。
2. 当应用程序需要完整消息及其引用时，按其ID（端点29）打开一个通知。
3. 当学习者读取它或对其执行操作时，将与`read`一起发送`PATCH`（终结点30），如果相关，则发送`actionTaken`。 要清除批处理，请发送一个具有ID的JSON数组的`PUT`（终结点31）。
4. 再次列出带有`read=false`的通知以确认结果。 将HTTP 204视为成功，不解析正文。

**依赖项：**&#x200B;具有`learner:read`和`learner:write`的学习者令牌以及来自`GET /user`的已登录学习者ID。 **避免：**&#x200B;管理员令牌、通知详细信息路径中的用户ID和每个通知一个标记读取请求。

## 解决问题并准备启动

### 疑难解答表

| 症状 | 可能的解释/操作 |
| --- | --- |
| 即使有自己的ID，学习者注册请求也会失败 | 这五个用户注册路径仅限管理员使用 |
| 其他用户管理员通知失败 | 仅自我检查适用于这两个角色 |
| /users返回空的学习者列表 | 可见性可能取决于游戏/社交和用户数量；不会自动出现令牌故障 |
| 缺少其他用户的电子邮件/角色/经理 | 学习者对等字段密文；共享字段列表不保证这些值 |
| ids用户查询失败 | 大于10的批处理或与滤镜/用户ID组合；将直接查找与游戏视图分开。 每个值都必须是一个用户ID，电子邮件：<address> 或uuid：<unique ID>，使用：在URL中编码为%3A |
| 以管理员身份全部玩游戏失败 | 尽管显示在管理字段列表中，但它仅在学习者上下文中可用 |
| 名称排序失败 | 默认情况下被拒绝；发布时使用id/-id |
| 大偏移失败 | /users偏移上限（默认为500，每个帐户可以不同）；管理员使用游标分页并设置sort=id |
| 用户创建失败，出现外部 | 仅限内部使用；使用支持的外部用户引导 |
| 最小用户创建仍然失败 | 帐户必需的活动字段、UUID、身份冲突、管理器或上游策略 |
| 配置文件更改稍后消失 | 其他HR/目录/连接器源可以拥有并覆盖字段 |
| 学习者PATCH会忽略复制的管理字段 | 窄的可编辑子集；可读模型不是写批准的字段列表 |
| PATCH未更改用户状态 | PATCH忽略状态；无法使用此操作更改状态 |
| 更新的活动字段未立即反映出来 | 条件异步处理/缓存；重新读取而不假定固定延迟 |
| DELETE用户成功，但JSON分析失败 | API中明确的204/无内容 |
| DELETE用户返回400“无法找到用户。” | 未知的用户ID；条件不是临时的，因此请更正ID |
| 取消注册不会返回任何数据 | 成功的空正文可能是正常的；不需要JSON:API数据 |
| 工作辅助取消注册失败 | 此API明确不支持 |
| 管理员注册列表缺少课程 | 默认情况下，它隐藏通过学习计划或认证注册获取的课程，以及嵌套在另一个中的学习计划；使用allowMultiEnrollment=true创建的额外注册也可能会丢失 |
| 分数/进度的注册PATCH不起作用 | 支持的更改仅限课程lastAccessDate |
| lastAccessDate看起来与UI上次活动不同 | 这意味着内容访问结束日期，而不是上次查看时间 |
| 注册PATCH日期被拒绝 | 所需的ISO格式/上界2038-01-19T03:14:07.000Z |
| 重置失败，无学习者布尔值/时间 | API引用将其标记为可选，但学习者请求需要它们 |
| “重置”会拒绝可见课程 | 注册/模块/版本、非课程目标或学习计划/认证限制 |
| 重置后尝试计时错误 | 发送纪元毫秒，而不是秒、捏造的时间或错误的关闭优先级 |
| 技能兴趣列表失败 | 所需的ADMIN\_DEFINED/INDUSTRY\_ALIGNED筛选器缺失或功能已禁用 |
| 存在兴趣，但没有技能获得日期 | 兴趣不是习得的技能；单独检查用户技能 |
| 徽章列表分页因令牌而异 | 学习者位移与管理员光标 |
| Per-LO徽章调用返回400“不存在用户徽章……” | 用户对该学习对象没有奖励，或者loId缺少其类型前缀（例如，课程：77341） |
| 徽章断言下载JSON | 应为；它不是烘焙的图像/PDF |
| 管理员拒绝的用户技能/徽章ID | 记录必须仍属于目标用户/帐户 |
| 通知首页重复 | 非数字光标重置为零；验证和检测重复 |
| 日历请求返回400 | `year`需要`month`；`currentMonthOnly`未与`month`、`year`或`quarter`合并；`month`未与`quarter`合并；已超过2年的窗口将被拒绝 |
| 日历列表为空 | 空列表不能证明没有会话：请检查窗口、`filter.catalogIds`、`filter.allSessions`和学习者注册 |
| 头像上传返回400和`Missing attribute imageUrl in the request body` | 发送带有非空`imageUrl`的平面JSON对象 |
| NotificationPATCH或mark-read不返回正文 | HTTP 204是成功响应；请勿分析JSON |
| 由于用户不匹配，已拒绝标记读取或设置更新 | 使用已登录学习者的ID；对于设置，`data.id`为`<userId>_setting` |
| 未创建其他注册 | 管理员POST需要`allowMultiEnrollment=true`、另一个实例中的活动小注册、允许多注册的课程以及使注册立即处于活动状态的实例 |
| 通知事件不存在 | 渠道/配置/生成/过滤器/历史记录并非完整的学习历史记录保证 |
| 等级写入会意外重置标志/分数 | 省略了映射为false/zero的字段；构建完整的预期状态 |
| 等级返回了ID，但下游完成情况不同 | 响应响应响应请求；检查实际处理的登记/等级/报表 |
| 应用于错误上下文的多实例等级 | 课程实例或模块标识缺失/不正确 |
| 已兑换/已复制外部点 | 在不进行结果检查的情况下重播不明确的请求；在API引用中未建立重复防止 |
| 外部点数显示1970年日期 | API接受不可分析的eventTime并将其记录为1970-01-01；强制执行严格的本地输入验证 |
| 外部点正文被拒绝 | 平面形状、所有四个字段、整数1..100000、源&lt;=128、字符串userId和源 |
| 空的成功被误认为错误 | 没有响应正文的终结点；仅在非空时解码正文 |
| 使用了400个，而不是预期的404/409 | 应用程序错误映射；检查可用代码/标题/源/meta |
| 非JSON网关错误崩溃客户端 | 在分析假设之前保留状态/已标记为密文的诊断 |
| 管理员快速导出限制 | 检查rph与rpm以及共享配额；空间请求 |

### 上线之前

在代表您预期学习者和管理员工作流程的测试帐户中使用以下清单。

- [ ]正确的区域帐户、OAuth权限/有效角色和已许可的学习者使用情况。
- [ ]分隔内部和外部学习者，包括不同的外部个人资料，以及与可见性相关的作者/讲师示例。
- [ ]个人资料、允许的对等个人资料、隐藏的对等个人资料、管理员个人资料和敏感字段密文检查。
- [ ]个有效/无效组、规则派生/只读组、面向公告的组和至少两页用户/成员。
- [ ]按用户ID查找具有ID的用户，电子邮件：<address> 和uuid：<unique ID>，包括混合列表和未知值。
- [ ]用户使用必需的活动字段/标识符、重复标识、无效的电子邮件、禁止提供的ID和外部拒绝创建。
- [ ]管理员与学习者PATCH批准字段列表对比、路径/正文ID不匹配、确认PATCH未更改状态、上游同步所有权以及回读行为。
- [ ]DELETE一次性夹具中的用户，预期处理量为204，清除/保留策略明确分开。
- [ ]课程/学习计划/认证/工作辅助注册读取显式学习对象类型；已验证默认课程行为。
- [ ]有效和不匹配的学习对象/实例ID；确切的用户/注册所有权；多实例注册选择。
- [ ]注册DELETE课程与不受支持的jobAid；空 — 成功响应处理。
- [ ] Course lastAccessDate更新、格式无效、超过2038限制、正文/URL等同验证以及拒绝非课程目标。
- [ ]学习者重置为所需的布尔值/秒、关闭优先顺序、无效注册、正确的模块/版本以及管理员学习计划/认证限制。
- [ ] ADMIN\_DEFINED和enabled/disabled INDUSTRY\_ALIGNED兴趣查询、自我限制和兴趣与已习得技能的区别。
- [ ]学习者徽章偏移和管理员徽章光标；有效且所有者错误的奖励/技能批次；具有前缀loId且有奖励和无奖励的每个LO徽章调用。
- [ ]在两种角色、频道过滤器、本地化、无效/重复游标和空终端页面下通知自身行为与其他用户行为的比较。
- [ ]学习者自助服务操作：头像上传和移除、日历窗口和空列表案例、通知详细信息、更新和标记读取（204，纯数组正文）、DND设置部分更新，以及呼叫者和另一用户的资源等级。
- [ ]多个注册：管理员`allowMultiEnrollment=true`和`false`、请求实例中的现有注册、删除额外注册和小注册，并在之后重新列出ID。
- [ ]模块级别资源/关系类型、所需实例、完整标志/分数、配对源归因和下游结果检查。
- [ ]外部点1和100000边界；零/负/字符串/浮点/过大点、无法分析的时间（记录在1970-01-01）、缺少源、超过128个源和重复事件恢复。
- [ ]点兑换验证/平衡工作流、防止重复、空响应和模糊超时结果检查。
- [ ]包含/深度/页面上限、可选的较大不包含模式、严格的本地筛选器验证和部分加载诊断。
- [ ]配额调整、重试后、网络失败、空成功、非JSON错误以及没有自动写入重放。
- [ ]在客户端捆绑包、日志、URL、分析或公共共享中无持有者令牌/客户端密钥/完整个人对象。

## 常见问题解答

**管理员能否为每个用户调用每个终结点？**
数字 即使对于管理员:read，通知列表也是自定的；记录/帐户所有权和其他终结点检查仍然适用。 帐户发现不要求身份验证检查；这并非一揽子管理员功能。

**如何为学习者注册同一课程的第二个实例？**
将管理员注册操作（终结点10）与其他实例的ID和`allowMultiEnrollment=true`一起使用。 课程必须允许多重注册，学习者的小注册必须处于活动状态。 默认列表不返回附加注册，因此请保留请求返回的ID。

**我的应用程序能否更改学习者的头像或通知设置？**
是，仅在学习者令牌中。 将`POST /avatar`与`imageUrl`、`DELETE /avatar`和`PATCH /userSettings`一起使用，用于不要打扰电子邮件设置。 这些操作不接受管理员令牌。

**日历操作是否会返回学习者注册的每个会话？**
默认情况下不需要。 它会返回所选窗口中每个课程的最早会话，除非您设置`filter.allSessions=true`。 选择月、季度、带月的年或当月，因为操作没有分页。

**学习者是否可以使用这里的注册路径进行自助注册？**
数字 /users/{id}/enrollments操作仅供管理员使用。 请改用单独记录的学习者注册工作流程。

**/users/{id}是否始终表示当前用户？**
数字 /user解析当前调用方。 /users/{id}标识可视性的显式目标主体，而/users/{id}PATCH具有特定于角色的权限。

**能否按电子邮件地址或唯一ID而不是用户ID查找用户？**
是。 在GET/users上，`ids`中的每个值都可以是用户ID `email:<email address>`或`uuid:<unique ID>`，并且可以在一个最多包含10个值的请求中混合窗体。 在URL中将`:`编码为`%3A`，`,`编码为`%2C`，`@`编码为`%40`（请参阅终结点3中的示例）。

**为什么学习者可以看到同事的名字，但看不到电子邮件或经理？**
某些个人配置文件字段在另一个用户的学习者视图中不可用。 显示API返回的允许字段，并将私人信息隐藏在公共页面之外。

**POST/users能否创建外部学习者？**
不是此操作。 它需要userType=INTERNAL。 外部注册/配置使用受支持的单独工作流程/配置。

**三字段用户创建示例是否足以用于每个帐户？**
提供`name`、`email`和`userType=INTERNAL`以及您的帐户所需的任何其他配置文件值。 让管理员确认所需的活动字段、唯一标识符和经理信息。

**配置文件PATCH是JSON Patch数组还是任意返回的用户编辑？**
都不是。 使用用户数据/ID/类型/属性有效负载，匹配路径ID，并接受角色的可编辑字段。 未知/只读字段和空值不能保证使用“set/clear”命令。

**PATCH能否更改用户的状态？**
数字 正文中的`state`值被忽略，因此通过此操作无法激活、挂起或停用用户。

**注册PATCH是否可以将课程标记为已完成？**
此处未建立一般完成写入。 该API仅更改课程lastAccessDate（内容访问结束日期），并附带规定的上限。

**为什么某些成功的写入没有数据对象？**
多个操作不返回正文或原始服务正文，而返回JSON:API资源，并且DELETE用户显式返回204。 这些操作的通用JSON:API响应要求错误。

**为什么moduleResetPost列表读取权限？**
操作仍会更改进度。 使用批准的重置工作流程，并在应用程序中启用之前，让集成管理员确认应用程序权限。

**学习者重置布尔值是否可选？**
API引用将其标记为可选，但学习者请求需要i\_qp\_reset、i\_qp\_started\_time并关闭。 该时间为历时秒，关闭优先于开始新尝试。

**userModuleGrade是否保留省略的值？**
不安全。 API将忽略的标志默认为false，将忽略的得分默认为0。 它不是部分等级PATCH；准备并验证完全预期状态。

**我应该使用哪种请求格式来进行模块评分？**
将`type=userModuleGrade`用于示例中的学习者、课程和模块关系。 包含`courseInstance`用于多实例注册。

**为什么skillInterests和userSkills不同？**
一个表示感兴趣，另一个跟踪特定用户的技能进步/成就。 兴趣无需具有已习得的技能记录/日期。

**是否可以重复使用昨晚的光标来仅获取新记录？**
启动新同步运行的全新扫描，或使用单独支持的更改/同步工作流程。 使用返回的游标继续当前的请求序列，而不是作为以后运行的保证保存的起点。

**assertionUrl是下载PDF还是证明凭据当前有效？**
数字 它标识断言JSON。 使用受支持的下载和颁发者/提供商验证工作流程；公开共享需要同意和授权。

**服务器是否阻止复制具有相同源和eventTime的外部点？**
别以为会的。 请保持您自己的稳定事件ID/日志并检查不确定结果的结果；有效负载没有既定的重复预防密钥。

**400是否表示我的JSON始终格式不正确？**
数字 这可能意味着输入验证、用户/记录不匹配、不可用/隐藏数据、不支持的操作或一般故障。 Inspect实际诊断字段和状态。

**DELETE用户是否为GDPR清理API？**
并无作出该等担保。 DELETE是软删除。 使用支持的帐户/用户保留和清除工作流程满足不可逆的擦除要求。

**电子邮件帐户查找是否会验证某人的身份？**
数字 它返回帐户关联，而不是向其他用户的个人资料提供身份证明或授权。

## 其他资源

继续构建与以下Adobe Learning Manager资源的集成：

- [开发人员手册：身份验证、API模型、参数和示例](https://experienceleague.adobe.com/zh-hans/docs/learning-manager/using/integration/developer-manual)。
- [按区域划分的Swagger API引用](#test-in-the-swagger-api-reference)。 选择与您的应用程序匹配的角色。
- [添加和管理用户](https://experienceleague.adobe.com/zh-hans/docs/learning-manager/using/admin/user-management/add-users-user-groups)。
- [设置目录和共享](https://experienceleague.adobe.com/zh-hans/docs/learning-manager/using/admin/catalogs)。
- [创建课程并配置实例](https://experienceleague.adobe.com/zh-hans/docs/learning-manager/using/authors/courses)。
- [设置游戏](https://experienceleague.adobe.com/zh-hans/docs/learning-manager/using/admin/gamification)。

对于持久错误，请联系Adobe Learning Manager支持，并提供端点、受影响的帐户/记录ID、响应状态和标记密文的错误详细信息。 绝不要包含访问令牌或客户端密钥。
