---
title: Adobe Learning Manager Managed Office API — 开发人员指南
description: 配置商店字段，发现托管办公室，并维护经理到办公室的分配。
product: Adobe Learning Manager
api_version: primeapi/v2
api_tag: managed office
document_version: v3
endpoint_count: 6
http_methods:
  - GET
  - POST
  - DELETE
source-git-commit: d532865971673541bf5dc2d36bc0307bd01e1f9b
workflow-type: tm+mt
source-wordcount: '9040'
ht-degree: 1%
---

# Adobe Learning Manager Managed Office API

**区域请求URL：**&#x200B;本指南中的请求示例使用美国地区。 确认您帐户的区域，并使用相应的区域请求URL。 这些示例是在美国地区账户中测试的，没有在其他地区单独测试。

**适用于本指南中每个操作的响应和限制**

- **格式错误。** API错误响应包含HTTP状态、英文版`title`以及包含详细信息的`source.info`消息。 仅针对“对象不存在”错误返回`code`字段。 状态与`title`匹配。
- **意外失败。** 意外的服务器端失败返回标题为`Generic Error. Check your input.`的HTTP 400
- **访问令牌被拒绝。** 具有无效、过期或作用域不足访问令牌的请求在达到API之前被具有HTTP 401和标题`Execution Error`的授权服务拒绝。
- **请求过多。** API引用中显示的请求速率是信息标签。 强制执行率由Adobe Learning Manager配置，并且可能因帐户、应用程序或用户而异。 没有自身速率的操作可以为每个用户和HTTP方法共享一个请求预算。 超过该限制的请求被拒绝，HTTP 429和正文`{"message":"429 Too many requests"}`不遵循上述错误格式。 响应包括`Retry-After` （等待的秒数）、`x-rate-limit` （配置的速率）和`x-burst` （配置的突发）。 等待`Retry-After`，然后使用较低的并发性更慢地重试。

将Office和商店管理与Adobe Learning Manager工作流程相关联。 使用托管Office API配置帐户的存储字段，列出办公室及其用户，以及添加或删除用户的办公室管理分配。

本指南涵盖六个操作：管理员权限、请求格式、响应、分页和故障排除。 这些操作在学习者上下文中不可用。 支持用户API读取将单独识别，它们可帮助您发现ID或确认更改。

**开始之前：**&#x200B;使用所需的OAuth授权注册您的应用程序。 使用测试帐户进行配置和分配更改。 办公室分配可以更改目标用户的“经理”角色；在每次更改后确认产生的办公室和角色。

[打开帐户区域的API引用](#authentication-and-regions)。

## 目录

1. [范围和资源](#scope-and-resources)
2. [快速参考和权限](#quick-reference-and-permissions)
3. [管理员和集成设置](#administrator-and-integration-setup)
4. [身份验证和区域](#authentication-and-regions)
5. [请求和分页约定](#request-and-pagination-conventions)
6. [资源字段和标识符](#resource-fields-and-identifiers)
7. [包含和相关信息](#include-and-related-information)
8. [终结点1：GET/managedOffice](#endpoint-1)
9. [终结点2：POST/managedOffice/配置](#endpoint-2)
10. [终结点3： /managedOffice/{id}/usersGET](#endpoint-3)
11. [终结点4：GET/users/{id}/managedOffice](#endpoint-4)
12. [终结点5：POST/users/{id}/managedOffice](#endpoint-5)
13. [终结点6：DELETE/users/{id}/managedOffice](#endpoint-6)
14. [排除错误](#troubleshoot-errors)
15. [构建常见工作流程](#build-common-workflows)
16. [常见问题解答](#frequently-asked-questions)
17. [其他资源](#additional-resources)

## 范围和资源

`managed office`标记对帐户用户管理的办公室或商店的操作进行分组。 它不是注册、内容或常规用户管理API。

| 术语 | 含义 | 重要区别 |
| --- | --- | --- |
| 托管办公室 | 与帐户配置的商店字段关联的Office或商店 | 其公共资源类型为`managedOffice`。 保留其完整的返回ID。 |
| 存储字段 | 为办公室/商店管理选择的活动字段 | 字段名称是字符串，不是Office ID。 配置该字段不会创建每个指定的办公室。 |
| Office用户 | 与办公室关联的用户 | 列出这些用户不会分配经理或在办公室之间移动用户。 |
| 办公室经理 | 分配用于管理办公室的内部用户 | 该分配与用户配置文件上的直接经理关系不同。 |
| 直接经理 | `relationships.manager.data`在用户API响应中标识的用户 | 此关系不会列出所有办公室经理。 |
| OAuth授权 | 应用程序权限，如`admin:read`或`admin:write` | 授权不是帐户角色。 在引用中选择角色不会向令牌授予权限。 |

### 公共操作边界

此系列支持办公室发现、办公室用户发现、存储字段配置和个别经理到办公室分配更改。 不发布办公室重命名、创建或删除单个办公室、单个办公室详细信息GET、PATCH操作或批量分配操作。

分配DELETE删除用户和办公室之间的关系。 它不会删除用户、删除Office、删除Office成员或清除存储字段配置。

## 快速参考和权限

所有路径都是相对于您的区域主机，后跟`/primeapi/v2`。 路径和查询名称区分大小写。 为特定操作选择令牌的有效角色和OAuth授权；管理员访问权限不是ALM API系列中学习者访问权限的常规超集。

| # | 方法和路径 | 目的 | 学习者上下文 | 管理上下文 | 成功响应 |
| --- | --- | --- | --- | --- | --- |
| 1 | `GET /managedOffices` | 列出帐户的托管办公室 | 不支持 | `admin:read` | 200；`data`个托管办公室阵列 |
| 2 | `POST /managedOffices/configuration` | 配置帐户的存储字段 | 不支持 | `admin:write` | 204；无答复机构 |
| 3 | `GET /managedOffices/{id}/users` | 列出与办公室关联的用户 | 不支持 | `admin:read` | 200； `data`个用户数组 |
| 4 | `GET /users/{id}/managedOffices` | 列出用户的办公室管理分配 | 不支持 | `admin:read` | 200；`data`个托管办公室阵列 |
| 5 | `POST /users/{id}/managedOffices` | 将现有办公室分配给用户 | 不支持 | `admin:write` | 201；无答复机构 |
| 6 | `DELETE /users/{id}/managedOffices` | 删除一个办公室管理分配 | 不支持 | `admin:write` | 204；无答复机构 |

学习者令牌无法通过替换学习者自己的ID来使用这些路径。 担任经理角色本身并不提供所需的管理API授权。

**费率：** API引用未列出这六个操作中任何操作的特定于操作的数字管理费率。 不要将此解释为无限制访问。 检查与速率相关的响应标头，在提供时遵循`Retry-After`，并对适当的限制或暂时性失败使用限制重试。 请参阅[速率限制和暂时性失败](#rate-limiting-and-transient-failures)。

## 管理员和集成设置

### 分配明确的所有权

| 所有者 | 设置或检查 | API影响 |
| --- | --- | --- |
| 集成管理员 | 在&#x200B;**应用程序**&#x200B;下注册OAuth应用程序并授予必要的管理读/写权限 | 应用程序只能调用授权其令牌和帐户的操作。 |
| 管理员 | 检查&#x200B;**用户>活动字段**、存储字段名称及其单值或多值设置 | 配置必须使用兼容的字段和值模式。 |
| 管理员 | 检查存储字段值以及与这些值关联的用户 | 办公室必须存在，您才能检索其ID并分配经理。 |
| 管理员 | 检查&#x200B;**用户>内部**&#x200B;下的目标，包括帐户、状态和角色 | 分配要求在同一帐户中有一个内部的、未删除的用户。 |
| 管理员和集成所有者 | 同意哪个UI、CSV导入或连接器拥有商店值和用户数据 | 稍后导入可能会影响应用程序读取的数据。 与该所有者协调更改。 |
| 作者 | 无托管Office配置或权限覆盖 | 内容创作权限不授权这些操作。 |

有关记录的UI步骤，请参阅[活动字段](https://experienceleague.adobe.com/zh-hans/docs/learning-manager/using/admin/user-management/active-fields)和[在Adobe Learning Manager中添加用户](https://experienceleague.adobe.com/zh-hans/docs/learning-manager/using/admin/user-management/add-users-user-groups)。

### 在启用管理之前规划商店字段

1. 要求管理员确认预期的活动字段名称，以及用户应保留一个或多个商店值。
2. 在&#x200B;**用户>活动字段**&#x200B;中，检查现有字段及其&#x200B;**可分组**&#x200B;和&#x200B;**多值**&#x200B;设置。 使用&#x200B;**查看值**&#x200B;通过支持的UI工作流程检查或维护批准的值。
3. 检查帐户是否已经使用其他存储字段。 配置操作将启用选定字段；它不会使用其他名称替换现有已配置的字段。
4. 如果该字段已存在，请使用相同的单值或多值模式。 请勿将此操作用作字段类型转换。
5. 与管理员和所有者导入或连接器协调办公室价值和会员资格。 在值建立之后，使用`GET /managedOffices`查找实际办公室。

配置使用内部用户活动字段。 这不会使外部用户有资格进行办公室经理分配。 使用有效的内部测试用户进行初始测试，同时保持API的资格规则不同：目标必须是内部目标而不是删除的。

### 了解角色更改

如果目标用户尚未拥有办公室，则为其分配经理角色，并且ALM会将提交更改后发送的新经理通知排入队列。 删除分配仅在用户未管理其他办公室且没有活动报告组时删除该角色。 在执行Office分配回读后，通过`GET /users/{id}`单独检查角色。

任何操作都不会更改学习者配置文件上的`relationships.manager`。 办公室管理和直接报告是不同的关系。

## 身份验证和区域

使用帐户分配的区域性主机发出授权和API请求。 如果不确定，请让管理员确认所在区域。 下面的区域链接是API引用的入口点，不是将一个帐户的令牌发送到另一个区域的原因。

| 帐户区域 | Swagger API参考 | API主机 |
| --- | --- | --- |
| 美国 | [打开美国API引用](https://learningmanager.adobe.com/docs/primeapi/v2/) | `https://learningmanager.adobe.com` |
| 欧盟 | [打开EU API引用](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | `https://learningmanagereu.adobe.com` |
| 亚太地区 | [打开APAC API引用](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | `https://learningmanagerapac.adobe.com` |
| 法国 | [打开France API引用](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | `https://learningmanagerfr.adobe.com` |

美国角色定义也可作为[管理员Swagger JSON](https://learningmanager.adobe.com/docs/primeapi/v2/swagger.json?role=ROLE_ADMIN)和[学习者Swagger JSON](https://learningmanager.adobe.com/docs/primeapi/v2/swagger.json?role=ROLE_LEARNER)提供。

### Swagger API参考中的测试

1. 打开您帐户所在地区的参考。 在&#x200B;**选择角色**&#x200B;中，为托管办公室操作选择&#x200B;**管理员**。 选择“**学习者**”无法启用这些操作。
2. 选择&#x200B;**授权**&#x200B;并对预期测试帐户使用授权。 角色选择器会更改显示的引用，而不是现有令牌的权限。
3. 展开&#x200B;**托管办公室**&#x200B;并选择操作。 将示例路径ID、办公室ID和字段名称替换为测试帐户中的值。
4. 对于配置，请填写查询参数并发送&#x200B;**无正文**。 对于分配POST或DELETE，请输入端点部分中显示的单独平面JSON正文。
5. 选择&#x200B;**试用！**。 Inspect **请求URL**&#x200B;以确认区域主机、路径和编码的查询值。 生成的&#x200B;**卷曲**&#x200B;值是请求的表示形式；检查它是否有意外的参数，而不共享身份验证材料。
6. Inspect响应状态和正文。 此系列中成功的201或204写入响应没有资源主体。 按照端点的回读步骤确认预期结果。

**重要提示：**&#x200B;试用！ 发出一个真正的请求。 使用测试帐户进行配置、分配和删除。 在共享请求或响应之前，将令牌、个人数据和敏感响应字段标记为密文。

### 请求标头

读数：

```http
Accept: application/vnd.api+json;charset=UTF-8
Authorization: Bearer <access-token>
```

对于任务POST和DELETE，同时发送：

```http
Content-Type: application/vnd.api+json;charset=UTF-8
```

将令牌保留在受信任的后端，并仅授予工作流所需的权限。 办公室成员结果可能包含个人数据，包括电子邮件地址、个人资料字段和经理关系。 将保留、响应共享和记录限制为批准用途。

## 请求和分页约定

### 请求正文和响应形状

| 操作 | 请求正文 | 响应形状 |
| --- | --- | --- |
| 三个GET操作 | 无正文 | 具有`data`数组的JSON |
| `POST /managedOffices/configuration` | 无正文；仅查询参数 | 204无正文 |
| `POST /users/{id}/managedOffices` | 顶级具有`id`和`type`的平面JSON | 201年无正文 |
| `DELETE /users/{id}/managedOffices` | 相同的平坦JSON形状 | 204无正文 |

不将`data`包装器应用于两个分配主体。 不要将整个托管办公室响应对象（包括`attributes`）粘贴到分配请求中。 该机构选择一个现有办公室；它不是office更新。

**API引用说明：**&#x200B;该引用列出了三个写入操作的200个，并描述了用于分配和删除的资源响应。 使用本指南中显示的状态代码和空主体处理。 引用还根据需要标记`isMultiValued`；省略的值应用为`true`。 明确提供该选项以明确配置意图。

### 页面大小和ID批处理

| 设置 | 在此系列中使用 |
| --- | --- |
| `page[offset]` | 默认为0。 使用非负整数偏移。 |
| `page[limit]` | 默认为10。 对于没有`include`的清理列表请求，请使用1到100之间的正值。 |
| 页面大小为零 | 已接受，但避免这样做，因为它不会进行扫描。 |
| `ids` | 仅发布在两个办公室名单上。 最多传递10个以逗号分隔的完整办公室ID。 重复的ID会计入限制。 |
| `include` | 未发布这些操作。 未声明的非空值将页面大小验证限制减小到10；它不建立支持的扩展。 |
| `page[cursor]` | 此系列没有已发布的分页参数。 |

参考的页面描述最多为10页。 接受大于100的空白页面。 从10开始，除非您的工作流程需要更大的页面。 较大的页面不会提高10-ID批处理的限制。

使用`ids`进行小查找，而不是分页导出。 使用`ids`时保持未设置`page[offset]`和`page[limit]`。 在组合这些参数时，不依赖于相同的寻呼行为。

### 后续和订购

使用下面特定于终结点的分页步骤。 Office列表可在完整的未筛选页面上返回基于偏移的`links.next`。 显式ID查找不提供正常的连续链接。

对于office-member操作，显式前进`page[offset]`：即使页已满，它的第一个响应也可以忽略`links.next`。 该响应上缺少的下一个链接不是完成信号。

不要假设ID按数字排序。 保留`sort=id`用于可重复的Office列表扫描，并且不使用按用户降序的Office页作为可靠的全局降序扫描。 Office成员读取不发布排序参数。 删除对`(type, id)`的重复项，并记录扫描期间成员资格的更改。

从支持API返回的连续值不是持久的同步检查点。 为以后的同步启动一次新的扫描，在每次扫描期间保持帐户和请求设置的一致性，并防止出现重复链接或非提前偏移。 这些列表操作不是删除源或稳定快照。

### 重试前确认更改

分配POST和DELETE以异步方式处理。 发送响应之前，仅运行验证检查。 后续处理中的故障不会返回给调用方，因此201或204无法证明已应用更改。 在请求后阅读`GET /users/{id}/managedOffices`，如果经理角色对您的工作流程很重要，请阅读`GET /users/{id}`。

在批量运行中，使用`GET /users/{id}/managedOffices`确认每次写入，仅在需要检查经理角色时才读取`GET /users/{id}`。 呼叫越少，越能减少HTTP 429响应的机会。

在超时或意外响应后，请在重复写入之前检查当前关系。 分配存在后重复POST可能返回`User already manages the office`。 删除后重复DELETE可能会返回`User does not manage the office`。 这也不是无限期再试的理由。

## 资源字段和标识符

示例使用虚拟ID、名称和电子邮件地址。 将其替换为帐户返回的值。 简短的响应示例显示结构，而不是每个字段或保证的实时结果。

### 托管办公室

| JSON键 | 类型 | 含义 |
| --- | --- | --- |
| `data[index].id` | 字符串 | 完整办公室ID，如`managedOffice:41001` |
| `data[index].type` | 字符串 | `managedOffice` |
| `data[index].attributes.name` | 字符串 | 办公室/商店名称 |

托管办公室资源没有已发布的关系。 其名称不是分配操作的输入。

### 成员操作返回的用户字段

成员操作返回`user`个资源。 实际存在只读字段，并处理省略的字段或空字段。 可读用户字段不能通过托管办公室操作自动写入。

| `data[index]`下的JSON项 | 类型 | 含义 |
| --- | --- | --- |
| `id` | 字符串 | ALM用户ID |
| `type` | 字符串 | `user` |
| `attributes.name` | 字符串 | 显示名称 |
| `attributes.email` | 字符串 | 电子邮件地址；个人数据 |
| `attributes.userUniqueId` | 字符串 | 客户定义的用户标识符；不是路径用户ID |
| `attributes.binUserId` | 字符串 | 二进制形式的用户标识符；不能替代路径ID |
| `attributes.userType` | 字符串 | 内部或外部用户分类 |
| `attributes.state` | 字符串 | 当前用户状态；请勿从办公室会员资格推断出来 |
| `attributes.profile` | 字符串 | 职务配置文件或职务；不是外部配置文件ID |
| `attributes.roles` | 字符串数组 | 用户的帐户角色 |
| `attributes.fields` | 对象 | 活动字段的名称和值；值可以是字符串或数组 |
| `attributes.metadata` | 对象 | 其他用户元数据 |
| `attributes.bio` | 字符串 | 用户简历 |
| `attributes.avatarUrl` | 字符串 | 头像位置 |
| `attributes.uiLocale` | 字符串 | 首选界面区域设置 |
| `attributes.contentLocale` | 字符串 | 首选内容区域设置 |
| `attributes.timeZoneCode` | 字符串 | 已注册的时区代码 |
| `attributes.lastLoginDate` | 字符串 | 返回时的上次登录日期 |
| `attributes.enrollOnClick` | 布尔值 | 用户启动/注册首选项 |
| `attributes.preferredResolution` | 字符串 | 用户解析首选项 |
| `attributes.gamificationEnabled` | 布尔值 | 用户游戏设置 |
| `attributes.pointsEarned` | 整数 | 返回时获得的点数 |
| `attributes.pointsRedeemed` | 整数 | 退货时兑换的积分 |
| `relationships.account.data` | 资源标识符 | 与`type=account`和ID的帐户链接 |
| `relationships.manager.data` | 资源标识符 | 与`type=user`和ID的直接经理链接 |

`attributes.fields`是普通字段数据，不是要扩展的关系。 账户和直接经理的联系没有列出办公室管理任务。

### 从何处获取每个ID

| ID或值 | 从以下位置发现 | 在何处使用它 |
| --- | --- | --- |
| 托管办公室ID | `GET /managedOffices`或`GET /users/{id}/managedOffices`，位于`data[index].id` | Office用户路径， office列表`ids`筛选器，分配/删除正文 |
| 目标经理的用户ID | `GET /users`，位于`data[index].id`；请与`GET /users/{id}`确认 | 用户管理的办公室GET、POST和DELETE路径 |
| 办公室成员的用户ID | `GET /managedOffices/{id}/users`，在`data[index].id` | 授权支持`GET /users/{id}` |
| 直接经理的用户ID | `relationships.manager.data.id`在授权用户响应中 | 已读取支持用户详细信息，具体取决于权限 |
| 当前呼叫者的用户ID | `GET /user`，在`data.id` | 呼叫者标识；它不是自动指定的分配目标 |
| 帐户 ID | `GET /account`、`data.id`或用户`relationships.account.data.id` | 帐户确认；这六项操作不使用帐户ID参数 |
| 商店字段名称 | 管理员的&#x200B;**用户>活动字段**&#x200B;配置 | `storeAttributeName`查询参数，不是ID参数 |

在此处的管理工作流程中，支持`GET /users`、`GET /users/{id}`、`GET /user`和`GET /account`的人员使用`admin:read`。 其单独记录的学习者读取使用`learner:read`，并保留其自己的可见性规则。

课程、学习路径、认证、模块、注册和外部个人资料ID均不输入此托管办公室系列。 请勿将其替换为办公室或用户ID。

## 包含和相关信息

### 按操作和角色提供的支持

没有托管办公室操作发布`include`。 不要仅根据出现在参照中的模型添加包含。 缺少已发布的参数并不意味着每个未声明的值都会产生相同的拒绝。

| 操作 | 学习者包含支持 | 管理员包括支持 | 支持的后续步骤 |
| --- | --- | --- | --- |
| `GET /managedOffices` | 操作不可用 | 未发布 | 读取返回的Office属性；对成员使用Office用户终结点。 |
| `POST /managedOffices/configuration` | 操作不可用 | 未发布；响应为空 | 检查管理员UI中的字段，然后阅读Office列表。 |
| `GET /managedOffices/{id}/users` | 操作不可用 | 未发布 | 通过支持用户API读取选定用户的详细信息。 |
| `GET /users/{id}/managedOffices` | 操作不可用 | 未发布 | 读取办公室属性或单独获取办公室的用户。 |
| `POST /users/{id}/managedOffices` | 操作不可用 | 未发布；响应为空 | 读回用户的托管办公室和用户角色。 |
| `DELETE /users/{id}/managedOffices` | 操作不可用 | 未发布；响应为空 | 读回用户的托管办公室和用户角色。 |

对于这六种操作，没有受支持的文档包含深度设置或多态办公室关系。 不发明`include=users`、`include=managedOffices`或泛型`model`关系。

### 从干净的家庭通话开始

```http
GET https://learningmanager.adobe.com/primeapi/v2/managedOffices?page[offset]=0&page[limit]=10
```

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/managedOffices?page[offset]=0&page[limit]=10"
  },
  "data": [
    {
      "id": "managedOffice:41001",
      "type": "managedOffice",
      "attributes": {
        "name": "Office East"
      }
    }
  ]
}
```

读取`data[index].id`、`data[index].type`和`data[index].attributes.name`。 此资源没有经理、用户或学习对象关系。 要获取用户，请使用您找到的实际办公室ID发送单独的`GET /managedOffices/managedOffice:41001/users`。

### 通过支持端点丰富用户

`GET /users/{id}`是支持的用户API操作，不是六个托管办公室操作之一。 它将为学习者和管理员读取发布`include`。 以下演练使用了授权的`admin:read`访问权限。 学习者访问权限仍受用户API的可见性规则约束，并且不授权托管Office调用。

首先通过`GET /users`或办公室成员响应发现用户ID。 阅读该用户的详细信息，而不包括：

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213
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
          "type": "user",
          "id": "48001"
        }
      },
      "account": {
        "data": {
          "type": "account",
          "id": "1010"
        }
      }
    }
  }
}
```

这种联系确定了相关资源，但并不是它们的全部内容。 从一个已发布的关系开始：

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213?include=manager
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
          "type": "user",
          "id": "48001"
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

将`data.relationships.manager.data`与`included`中的条目匹配，同时匹配`type=user`和`id=48001`。 读取匹配对象的`attributes.name`；请勿按位置使用第一个包含的条目。

要请求兄弟关系，请添加`account`。 若要继续处理经理关系，请添加`manager.manager`：

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213?include=manager,account
GET https://learningmanager.adobe.com/primeapi/v2/users/48213?include=manager,account,manager.manager
```

当关系可用时，对嵌套请求的简写响应可能如下所示：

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
          "type": "user",
          "id": "48001"
        }
      },
      "account": {
        "data": {
          "type": "account",
          "id": "1010"
        }
      }
    }
  },
  "included": [
    {
      "id": "1010",
      "type": "account"
    },
    {
      "id": "48001",
      "type": "user",
      "attributes": {
        "name": "Casey Chen"
      },
      "relationships": {
        "manager": {
          "data": {
            "type": "user",
            "id": "47001"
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

两个完全管理器对象停留在平面、顶层`included`阵列中。 此处将帐户条目缩短为其标识。 第二个经理的ID来自第一个匹配经理的`relationships.manager.data.id`，而不是来自托管办公室ID。

### 读取确切的键和关系类型

| 问题 | JSON密钥或规则 |
| --- | --- |
| 主要列表记录位于何处？ | `data[index]` |
| 主要用户详细信息记录位于何处？ | `data` |
| 平常的价值在哪里？ | 所选资源上的`attributes` |
| 关系链接在哪里？ | `relationships.<name>.data` |
| 扩展的资源位于何处？ | 顶级`included[index]` |
| 如何解决链接？ | 同时匹配`type`和`id`，从不单独ID或数组位置。 |
| “包含”中点是什么意思？ | 遵循下一个关系，如`manager.manager`。 |
| 逗号是什么意思？ | 请求其他路径，如`manager,account`。 |
| 这些关系是否具有多态性？ | 数字 用户`manager`指向`user`，`account`指向`account`。 不要引入泛型`model`形状。 |

使用关系名称，而不是响应容器键或属性。 `data.relationships.manager`、`included.manager`和`manager.attributes.name`不包含路径。

省略的关系不是不存在相关记录的通用语句。 没有匹配的包含对象的当前链接是不可解析的；不要构建其属性。 尊重空数据、忽略数据或受限数据。 支持的用户API扩展不允许披露人员的经理链，也不允许将此家族转变为学习者API。

## 端点1

**GET/managedOffice**

### 目的和访问

`GET /managedOffices`列出了帐户已配置存储字段的托管办公室。 使用它可以在读取Office用户或分配管理员之前发现Office ID。

| 项目 | 要求或行为 |
| --- | --- |
| 学习者可用性 | 不支持 |
| 管理员的可用性 | 支持`admin:read` |
| 比率 | 未列出特定于操作的数字管理费率；遵循观察到的限制和`Retry-After`。 |
| 请求正文 | 无正文 |
| 成功 | 200，具有`managedOffice`资源的`data`数组 |
| 包括 | 未发布；无托管办公室关系 |

### 参数

| 参数 | 位置 | 必填项 | 默认 | 允许的值和使用 |
| --- | --- | --- | --- | --- |
| `page[offset]` | 查询 | 否 | 0 | 未筛选页的非负整数 |
| `page[limit]` | 查询 | 否 | 10 | 使用1到100，不使用`include`；避免使用0。 |
| `sort` | 查询 | 否 | `id` | `id`或`-id`；不采用数字ID排序。 |
| `ids` | 查询 | 否 | 未设置 | 来自以前办公室列表响应的最多10个逗号分隔办公室ID |

`include`和`page[cursor]`不是发布的参数。 对相关的用户信息使用单独的请求。

### 清理请求和响应

```http
GET https://learningmanager.adobe.com/primeapi/v2/managedOffices?page[offset]=0&page[limit]=10&sort=id
```

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/managedOffices?page[offset]=0&page[limit]=10&sort=id"
  },
  "data": [
    {
      "id": "managedOffice:41001",
      "type": "managedOffice",
      "attributes": {
        "name": "Office East"
      }
    },
    {
      "id": "managedOffice:41002",
      "type": "managedOffice",
      "attributes": {
        "name": "Office West"
      }
    }
  ]
}
```

存储`data[index].id`与返回完全相同。 不从`attributes.name`派生ID。

使用已发现的ID进行小型查找：

```http
GET https://learningmanager.adobe.com/primeapi/v2/managedOffices?ids=managedOffice:41001,managedOffice:41002
```

不设置此查找的分页参数。 与可用办公室不匹配的格式正确的ID可以从结果中忽略；空的200列表不是404样式的存在检查。

### 分页、排序和注意事项

从偏移量0开始。 对于未筛选的列表，在返回时遵循基于偏移的`links.next`；否则，在响应调用其他页面时按请求的页面大小前进。 使用终止保护，并在扫描期间列表发生变化时检查重复记录。

在整个扫描过程中保留`sort=id`。 按ID排序，而不是按办公室名称、推荐或业务顺序排序。 不依赖所有Office读取的相同数字顺序。 显式ID查找不是连续序列。

空列表可能表示没有与筛选器匹配的Office或没有可用的存储配置。 让管理员检查&#x200B;**用户>活动字段**、批准的存储区值和配置的存储区字段工作流。 请勿推断已删除所有Office数据。

### 错误数

| 失败 | HTTP状态 | 故障排除 |
| --- | --- | --- |
| Office-ID筛选器格式不正确 | 400 | [无效的办公室ID](#invalid-office-ids) |
| 提供的ID超过10个 | 400 | [ID过多](#too-many-ids) |
| 页面值无效或过大 | 400 | [页值](#page-values) |
| 不支持的排序值 | 400 | [排序和字段选择](#sort-and-field-selection) |
| 错误的授权上下文 | 401 | [授权](#authorization) |

## 端点2

**POST/managedOffice/configuration**

### 目的和访问

`POST /managedOffices/configuration`配置帐户的活动字段以进行office/store管理。 这是帐户设置操作，而不是创建办事处或分配经理。

| 项目 | 要求或行为 |
| --- | --- |
| 学习者可用性 | 不支持 |
| 管理员的可用性 | 支持`admin:write` |
| 比率 | 未列出特定于操作的数字管理费率；遵循观察到的限制和`Retry-After`。 |
| 请求正文 | **无正文**；仅查询参数 |
| 成功 | 204无响应正文 |
| 分页和排序 | 不适用 |
| 包括 | 未发布；没有要扩展的资源响应 |

### 参数

| 参数 | 位置 | 必填项 | 默认 | 允许的值和使用 |
| --- | --- | --- | --- | --- |
| `storeAttributeName` | 查询 | 是 | 无 | 管理员同意非空活动字段名称 |
| `isMultiValued` | 查询 | 否；明确提供 | `true` | 多个存储区值的`true`或单个值的`false` |

引用标记`isMultiValued`为必填，并列出200个成功项。 使用此处显示的显式查询值和204空正文处理。

### 要替换的权限、前提条件和值

- 将管理上下文令牌与`admin:write`一起使用。
- 要求管理员检查&#x200B;**用户>活动字段**、预期字段名称及其值模式。
- 将示例中的`Store`替换为预期的字段名称。 它是虚拟字段名称，不是Office ID。
- 如果该字段存在，请匹配其单值模式或多值模式。 如果已配置存储字段，请勿尝试将其替换为其他字段名称。
- 创建多值字段之前，请检查其他多值字段的帐户容量。 保持授权字段值和导入所有权的协调。

### 方法和路径

```http
POST https://learningmanager.adobe.com/primeapi/v2/managedOffices/configuration?storeAttributeName=Store&isMultiValued=true
```

**请求正文：无正文。** 不要发送空JSON对象或将这些值移到`attributes`中。 如果字段名称包含空格或其他保留字符，请对查询值进行编码。

对于商定的单值字段：

```http
POST https://learningmanager.adobe.com/primeapi/v2/managedOffices/configuration?storeAttributeName=Store&isMultiValued=false
```

### 响应

```http
HTTP/1.1 204 No Content
```

没有要分析的返回办公室ID、字段资源或`data`对象。 重复使用相同的已配置字段和兼容值模式不会创建第二个存储区配置。

### 确认结果

1. 让管理员检查&#x200B;**用户>活动字段**&#x200B;下的字段，包括其名称、**可分组**&#x200B;和&#x200B;**多值**&#x200B;设置。
2. 通过所有者用户界面或导入工作流程确认批准的存储值以及与之关联的用户。
3. 发送`GET /managedOffices`并保留它返回的实际办公室ID。
4. 如果Office列表为空，请检查是否已建立商店值和Office成员资格。 仅靠字段配置不能证明存在指定的办公室。

### 错误和注意事项

| 失败 | HTTP状态 | 故障排除 |
| --- | --- | --- |
| 缺少`storeAttributeName`查询参数 | 400 | [缺少参数](#missing-parameters) |
| 不兼容的字段名称或值模式、字段容量或其他配置失败 | 400 | [配置失败](#configuration-failure) |
| 查询值或请求格式的格式不正确 | 400 | [请求格式](#request-format) |
| 错误的授权上下文 | 401 | [授权](#authorization) |

配置失败可报告为`Error`和`Unable to create store configuration`。 对于每个不兼容的字段或帐户设置，不要期望出现不同的公共错误消息。 作者无法解决存储区或OAuth权限问题。

## 端点3

**GET/managedOffice/{id}/users**

### 目的和访问

`GET /managedOffices/{id}/users`列出与托管办公室关联的用户。 请使用office-list操作返回的office ID，而不是office名称或用户ID。

| 项目 | 要求或行为 |
| --- | --- |
| 学习者可用性 | 不支持 |
| 管理员的可用性 | 支持`admin:read` |
| 比率 | 未列出特定于操作的数字管理费率；遵循观察到的限制和`Retry-After`。 |
| 请求正文 | 无正文 |
| 成功 | 200，具有`user`资源的`data`数组 |
| 排序 | 未发布排序参数。 不要假定成员顺序稳定。 |
| 包括 | 未发布；通过支持的用户API丰富个人用户。 |

### 参数

| 参数 | 位置 | 必填项 | 默认 | 允许的值和使用 |
| --- | --- | --- | --- | --- |
| `id` | 路径 | 是 | 无 | 来自`GET /managedOffices`或`GET /users/{id}/managedOffices`的完整托管办公室ID |
| `page[offset]` | 查询 | 否 | 0 | 非负整数 |
| `page[limit]` | 查询 | 否 | 10 | 使用1到100，不使用`include`；避免使用0。 |

没有为此操作发布`ids`、用户状态筛选器、`sort`、`include`或`page[cursor]`参数。 不要从`GET /users`或办公室列表中复制这些参数。

### 请求和缩写响应

```http
GET https://learningmanager.adobe.com/primeapi/v2/managedOffices/managedOffice:41001/users?page[offset]=0&page[limit]=10
```

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/managedOffices/managedOffice:41001/users?page[limit]=10"
  },
  "data": [
    {
      "id": "48213",
      "type": "user",
      "attributes": {
        "name": "Jordan Lee",
        "email": "jordan.lee@example.com",
        "state": "ACTIVE",
        "userType": "Internal",
        "fields": {
          "Store": [
            "Office East"
          ]
        }
      },
      "relationships": {
        "account": {
          "data": {
            "type": "account",
            "id": "1010"
          }
        },
        "manager": {
          "data": {
            "type": "user",
            "id": "48001"
          }
        }
      }
    }
  ]
}
```

主ID是成员的用户ID。 `Store`字段具有说明性；请使用实际的帐户字段名称。 用户示例是缩写的，并不保证每个响应都包含所有这些字段。

### 分页和相关阅读

1. 以`page[offset]=0`和固定的正页面大小（如10）开始。
2. 阅读返回的用户及其实际状态。 此操作不发布状态选择过滤器。
3. 当需要另一页时，按请求的页面大小（例如0、10、20）前进偏移。 不要等待可能缺少的第一页`links.next`。
4. 比较用户ID以删除重复项并检测不前进的结果。 如果寻呼时办公室成员资格发生变化，请重新检查扫描。
5. 如果读取不完整或不一致，请检查任何响应元数据，并通过`GET /users/{id}`确认相关用户。 不要将已中断的扫描视为已完成的导出。

有关选定用户的详细信息，请先发送支持的`GET /users/{id}`，而不包含。 仅添加该终结点的已发布关系，如[包含和相关信息](#include-and-related-information)中所示。

### 错误和注意事项

| 失败 | HTTP状态 | 故障排除 |
| --- | --- | --- |
| 办公室ID格式不正确 | 400 | [无效的办公室ID](#invalid-office-ids) |
| Office在帐户配置的办公室中缺失或不可用 | 400 | [Office不可用](#office-not-available) |
| 页面值无效或过大 | 400 | [页值](#page-values) |
| 错误的授权上下文 | 401 | [授权](#authorization) |

办公室经理指派和办公室会员资格不是一回事。 此列表未标识每个管理办公室的用户，检索成员无权将该成员分配为管理员。 单独使用分配前提条件。

## 端点4

**GET/users/{id}/managedOffice**

### 目的和访问

`GET /users/{id}/managedOffices`列出了明确选定用户的office-management分配。 它不是用户作为成员所属办公室的列表。

| 项目 | 要求或行为 |
| --- | --- |
| 学习者可用性 | 不受支持，包括自我请求 |
| 管理员的可用性 | 支持`admin:read` |
| 比率 | 未列出特定于操作的数字管理费率；遵循观察到的限制和`Retry-After`。 |
| 请求正文 | 无正文 |
| 成功 | 200，具有`managedOffice`资源的`data`数组 |
| 包括 | 未发布；无托管办公室关系 |

### 参数

| 参数 | 位置 | 必填项 | 默认 | 允许的值和使用 |
| --- | --- | --- | --- | --- |
| `id` | 路径 | 是 | 无 | 数值ALM用户ID来自`GET /users`；请通过`GET /users/{id}`确认 |
| `page[offset]` | 查询 | 否 | 0 | 未筛选页的非负整数 |
| `page[limit]` | 查询 | 否 | 10 | 使用1到100，不使用`include`；避免使用0。 |
| `sort` | 查询 | 否 | `id` | `id`或`-id`；使用`id`进行扫描。 |
| `ids` | 查询 | 否 | 未设置 | 来自办公室列表响应的办公室ID最多为10个，而不是用户ID |

### 请求和响应

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/managedOffices?page[offset]=0&page[limit]=10&sort=id
```

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/users/48213/managedOffices?page[offset]=0&page[limit]=10&sort=id"
  },
  "data": [
    {
      "id": "managedOffice:41001",
      "type": "managedOffice",
      "attributes": {
        "name": "Office East"
      }
    }
  ]
}
```

要在更改后检查一组已知的小型办公室，请执行以下操作：

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/48213/managedOffices?ids=managedOffice:41001
```

要获得剩余分配的完整确认，请同时阅读未筛选的办公室列表。 不要将`ids`与页面参数合并。

### 分页、排序和身份检查

对于未筛选的扫描，请保留`sort=id`和相同的页面大小。 选择一个基于偏移的下一个链接，该链接会返回并防止出现重复的页面。 不要将具有多个页面的`sort=-id`用作可靠的全局降序序列；返回的页面顺序不能保证整体扫描顺序。

此列表不是用户存在性检查或用户状态检查。 没有分配的数字ID可以返回200和空数组。 通过`GET /users/{id}`独立确认目标，并要求管理员在写入前检查&#x200B;**“用户”>“内部”**。 不要推断返回的分配使已删除的用户或其他不适当的用户有资格获得新的分配。

帐户办事处列表是当前配置的办事处的源。 在分配或删除办公室之前确认该办公室；仅用户的分配列表不能替代该检查。

### 错误数

| 失败 | HTTP状态 | 故障排除 |
| --- | --- | --- |
| 非数字路径用户ID | 400 | [无效的用户ID](#invalid-user-ids) |
| Office-ID筛选器格式不正确 | 400 | [无效的办公室ID](#invalid-office-ids) |
| 提供的ID超过10个 | 400 | [ID过多](#too-many-ids) |
| 页面或排序值无效 | 400 | [页值](#page-values)和[排序和字段选择](#sort-and-field-selection) |
| 错误的授权上下文 | 401 | [授权](#authorization) |

## 端点5

**POST/users/{id}/managedOffice**

### 目的和访问

`POST /users/{id}/managedOffices`将一个现有办公室添加到指定用户的办公室管理分配中。 它会将经理角色授予还没有该角色的合格内部用户。

| 项目 | 要求或行为 |
| --- | --- |
| 学习者可用性 | 不支持 |
| 管理员的可用性 | 支持`admin:write` |
| 比率 | 未列出特定于操作的数字管理费率；遵循观察到的限制和`Retry-After`。 |
| 请求正文 | 必需；平面JSON，未包装在`data`中 |
| 成功响应 | 201，无正式；单独确认分配结果。 |
| 分页、排序和包含 | 不适用；这些功能没有已发布的查询控件 |

### 参数和正文字段

| 姓名 | 位置 | 必填项 | 值和源 |
| --- | --- | --- | --- |
| 路径中的`id` | 路径 | 是 | 目标用户的数字ALM ID，来自`GET /users` |
| 正文中的`id` | JSON，顶层 | 是 | 来自`GET /managedOffices`的现有办公室ID |
| `type` | JSON，顶层 | 推荐，如图所示 | 使用`managedOffice`，如API引用中所示。 |

两个ID标识不同的资源。 路径选择用户；主体选择办公室。 不要求分数、日期、用户配置文件字段或办公室属性。 提供名称不会重命名或创建办公室。

### 权限和先决条件

1. 将管理上下文令牌与`admin:write`一起使用。 使用`admin:read`进行支持确认读取。
2. 通过`GET /users`和`GET /users/{id}`发现并确认目标用户。 请让管理员检查该用户是否属于同一帐户、是否为内部用户以及是否未被删除。
3. 通过`GET /managedOffices`发现办公室。 Office必须处于活动状态并且可在帐户配置的商店字段下使用。
4. 读取`GET /users/{id}/managedOffices`并确认用户尚未管理办公室。
5. 与管理员同意经理角色效果。 现有经理状态不是前提条件；此分配可以授予该状态。

### 方法和路径

将`48213`替换为上面搜索到的实际用户ID。

```http
POST https://learningmanager.adobe.com/primeapi/v2/users/48213/managedOffices
Content-Type: application/vnd.api+json;charset=UTF-8
```

### 粘贴就绪JSON正文

将`managedOffice:41001`替换为同一帐户返回的现有Office ID。 这些虚拟ID不保证请求成功。

```json
{
  "id": "managedOffice:41001",
  "type": "managedOffice"
}
```

### 响应和确认

```http
HTTP/1.1 201 Created
```

没有返回的托管办公室对象或操作ID。 请勿从此响应中解析JSON正文，或将其单独视为关系已持续的确认。

1. 使用实际ID和`admin:read`访问权限读取`GET /users/48213/managedOffices?ids=managedOffice:41001`。
2. 确认在`data`中显示预期的办公室。 如果未出现，请使用有界后续读取；不要立即重复POST。
3. 阅读`GET /users/48213`，如果经理角色是预期结果的一部分，则检查`data.attributes.roles`。 管理员还可以检查&#x200B;**用户>内部**&#x200B;下的用户角色。
4. 如果仍未显示分配，请确认帐户、办公室可用性、目标资格以及其他集成是否更改了数据。 升级与标记密文的请求和响应详细信息永久不匹配的问题。

### 错误数

| 失败 | HTTP状态 | 故障排除 |
| --- | --- | --- |
| 缺少、无法读取或包装的主体 | 400 | [任务正文](#assignment-body) |
| Office-ID格式无效 | 400 | [无效的办公室ID](#invalid-office-ids) |
| Office不适用于帐户 | 400 | [Office不可用](#office-not-available) |
| 目标用户无效或缺少用户资格 | 400 | [用户资格](#user-eligibility) |
| 用户已管理办公室 | 400 | [分配已存在](#assignment-already-exists) |
| 错误的授权上下文 | 401 | [授权](#authorization) |

请求可在稍后处理完成之前返回。 确认信息读取是工作流程的一部分，包括超时后。 这不是批量操作或直接经理配置文件更新。

## 端点6

**DELETE/users/{id}/managedOffice**

### 目的和访问

`DELETE /users/{id}/managedOffices`从指定的用户删除一个office-management分配。 办事处本身及其成员得到保留。

| 项目 | 要求或行为 |
| --- | --- |
| 学习者可用性 | 不支持 |
| 管理员的可用性 | 支持`admin:write` |
| 比率 | 未列出特定于操作的数字管理费率；遵循观察到的限制和`Retry-After`。 |
| 请求正文 | 必需；平面JSON，未包装在`data`中 |
| 成功响应 | 204，无正式；单独确认分配结果。 |
| 分页、排序和包含 | 不适用；这些功能没有已发布的查询控件 |

### 参数和正文字段

| 姓名 | 位置 | 必填项 | 值和源 |
| --- | --- | --- | --- |
| 路径中的`id` | 路径 | 是 | 目标用户的数字ALM ID，来自`GET /users` |
| 正文中的`id` | JSON，顶层 | 是 | `GET /managedOffices`的Office ID和用户的分配列表 |
| `type` | JSON，顶层 | 推荐，如图所示 | 使用`managedOffice`，如API引用中所示。 |

DELETE需要此正文。 请不要将其替换为未记录的Office查询参数，或者假定在未提供Office ID时删除了所有分配。

### 权限和先决条件

1. 使用具有`admin:write`和`admin:read`访问权限的管理上下文令牌进行确认读取。
2. 通过支持`GET /users/{id}`确认用户。 该用户必须是内部用户，不得被删除，而且必须位于同一帐户中。
3. 通过`GET /managedOffices`确认办公室，并通过`GET /users/{id}/managedOffices`验证现有分配。
4. 让管理员评估角色影响。 如果没有保留活动报告组，则删除最终托管办公室可以删除经理角色。
5. 确认要删除的项。 这与删除办公室或移动其用户是分开的。

### 方法和路径

用上面发现的用户ID替换虚拟路径用户ID。

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/users/48213/managedOffices
Content-Type: application/vnd.api+json;charset=UTF-8
```

### 粘贴就绪JSON正文

将office ID替换为要从此用户的分配列表中删除的实际office。 此示例不保证使用虚拟值成功。

```json
{
  "id": "managedOffice:41001",
  "type": "managedOffice"
}
```

### 响应和确认

```http
HTTP/1.1 204 No Content
```

没有JSON资源正文。 空身体响应是正常的，但预期的关系更改仍需要确认。

1. 使用实际ID阅读`GET /users/48213/managedOffices?ids=managedOffice:41001`，并确认办公室不再出现。
2. 读取未筛选的分配列表以确认其余办公室。 如果目标办公室仍然出现，请在确定删除是否失败之前使用有限制的后续读取。
3. 读取`GET /users/48213`并检查`data.attributes.roles`。 如果经理角色仍然存在，请让管理员检查剩余的受管办事处和有效的报告关系。
4. 超时后，请在重复DELETE之前检查分配。 如果该文件已不存在，请协调工作流程，而不是重复发送删除文件。

### 错误和注意事项

| 失败 | HTTP状态 | 故障排除 |
| --- | --- | --- |
| 缺少正文、无法读取正文，或者缺少正文ID | 400 | [任务正文](#assignment-body) |
| Office ID无效或办公室不可用 | 400 | [Office ID无效](#invalid-office-ids)和[Office不可用](#office-not-available) |
| 目标用户无效或不符合条件 | 400 | [用户资格](#user-eligibility) |
| 用户不管理办公室 | 400 | [分配不存在](#assignment-does-not-exist) |
| 错误的授权上下文 | 401 | [授权](#authorization) |

删除一个办公室不一定删除经理角色。 它不会修改另一个用户配置文件上的直接经理链接，也不会删除Office成员资格或存储字段。

## 排除错误

在解释正文之前，请阅读HTTP状态。 在操作到达其业务检查之前，请求可能会失败，更正一个输入可以公开下一个问题。 不要假定每个错误都使用相同的JSON形状，或者同时返回所有验证失败。

缩写的400响应可使用此形状：

```json
{
  "status": "BAD_REQUEST",
  "title": "Bad request. Check url, params and headers",
  "source": {
    "info": "Supplied managedOffice Id is invalid"
  }
}
```

读取`title`和`source.info`（如果存在）。 其他响应可以忽略`source`或使用其他正文。 HTTP状态仍为主要状态指示。 请勿从错误响应中发布令牌、个人数据或诊断材料。

### 错误引用

| HTTP状态 | 标题 | 详细信息或条件 | 步骤 |
| --- | --- | --- | --- |
| 401 | `Unauthorized Access` | 不接受管理上下文或授权 | [授权](#authorization) |
| 400 | `Missing Parameter` | `storeAttributeName` | [缺少参数](#missing-parameters) |
| 400 | `Invalid format supplied for attributes/body, please check your input payload` | 缺少分配正文或分配正文无法读取 | [任务正文](#assignment-body) |
| 400 | `Bad request. Check url, params and headers` | `office id can not be null` | [任务正文](#assignment-body) |
| 400 | `Bad request. Check url, params and headers` | `Supplied managedOffice Id is invalid` | [无效的办公室ID](#invalid-office-ids) |
| 400 | `Bad request. Check url, params and headers` | `Some of managedOffice Ids supplied are invalid` | [无效的办公室ID](#invalid-office-ids) |
| 400 | `Bad request. Check url, params and headers` | `Invalid office id supplied` | [Office不可用](#office-not-available) |
| 400 | `Invalid User IDs.` | 用户 — 办公室GET上的非数字用户ID | [无效的用户ID](#invalid-user-ids) |
| 400 | `Bad request. Check url, params and headers` | `Either user is not valid or User has no required privilege` | [用户资格](#user-eligibility) |
| 400 | `Bad request. Check url, params and headers` | `User already manages the office` | [分配已存在](#assignment-already-exists) |
| 400 | `Bad request. Check url, params and headers` | `User does not manage the office` | [分配不存在](#assignment-does-not-exist) |
| 400 | `Bad request. Check url, params and headers` | `Max number of ids that can be passed at a time is 10` | [ID过多](#too-many-ids) |
| 400 | `Page limit exceeded` | 适用的页面大小限制，如`100`或`10` | [页值](#page-values) |
| 400 | `Bad request. Check url, params and headers` | 负页面值 | [页值](#page-values) |
| 400 | `Field Type incorrect` | 不支持的`sort`值；详细信息标识允许的值 | [排序和字段选择](#sort-and-field-selection) |
| 400 | `Incorrect field key`或`Incorrect field value` | 无效的额外字段选择输入 | [排序和字段选择](#sort-and-field-selection) |
| 400 | `Error` | `Unable to create store configuration` | [配置失败](#configuration-failure) |
| 400 | `Unsupported Media Types` | 不支持的媒体标头 | [请求格式](#request-format) |
| 400 | `Generic Error. Check your input.` | 查询转换、分配用户ID转换无效或其他请求失败 | [请求格式](#request-format) |
| 400 | `Method Not Supported`或`Invalid Url` | 方法或请求路径不正确 | [请求格式](#request-format) |
| 429 | 正文可以与资源错误形状不同 | 已达到速率限制；请检查`Retry-After` | [速率限制和暂时性失败](#rate-limiting-and-transient-failures) |

消息措辞和大小写可能会因响应而异。 同时使用条件、HTTP状态和可用详细信息；不要对一个通用错误包进行硬编码。 空200列表需要单独的结果检查，如[空或不完整结果](#empty-or-incomplete-results)中所述。

### Authorization

**所有者：**&#x200B;应用程序授予和令牌颁发的集成管理员；请求标头的应用程序开发人员。 作者无法授予管理API访问权限。

1. 确认正确的区域主机以及是否存在授权标头。 请勿将令牌粘贴到日志、共享请求URL或屏幕截图中。
2. 让集成管理员检查&#x200B;**应用程序**&#x200B;下的应用程序、应用程序的管理读/写授权以及令牌的有效角色。 引用的角色选择器不会更改标记。
3. 确认令牌属于预期帐户，并且尚未过期或撤销。 如果需要，请通过批准的OAuth工作流程获取有效令牌。
4. 重试正确授权的请求。 在这六个操作中，不要将学习者或经理上下文令牌替换为管理员上下文令牌。

没有针对格式错误或过期的令牌的活动字段或作者UI修复。 应用程序授权与目标用户的“经理”角色是分开的。

### 缺少参数

**所有者：**&#x200B;应用程序开发人员。 管理员确认仅与选择存储字段名称有关，与修复缺少的查询密钥无关。

1. 若要进行配置，请将`storeAttributeName`添加到具有确切拼写和非空值的查询字符串。
2. 让管理员在&#x200B;**“用户”>“活动字段”**&#x200B;下确认该值。 请勿将其替换为Office ID或配置文件名称。
3. 显式提供`isMultiValued=true`或`isMultiValued=false`以匹配预期的字段模式。 “省略”默认为true；它不是单独的missing-parameter案例。
4. 重新发送没有正文的仅查询POST并确认配置结果。

### 任务正文

**所有者：**&#x200B;应用程序开发人员。 管理员或作者设置均无法修复无效的JSON或缺少的顶级ID。

1. 对于分配POST或DELETE，请从终结点部分发送单独的平面JSON示例。 这两种方法都需要正文。
2. 将完整办公室ID放在顶层`id`中。 包装在`data`中的正文或仅放置在`attributes`中的ID不提供该顶级值。
3. 如图所示，使用`type=managedOffice`、ID的JSON字符串和记录的`Content-Type`。 从正文中删除不相关的响应字段。
4. 通过`GET /managedOffices`发现实际的办公室ID。 管理员可以在更正格式后确认Office可用性，但UI检查不是JSON修复。
5. 仅在检查以前的请求是否已创建或删除分配后重试。

### 办公室ID无效

**所有者：**&#x200B;应用程序开发人员，用于设置格式；管理员，用于确认预期的办公室。

1. 从`GET /managedOffices`或`GET /users/{id}/managedOffices`获取ID。 保持完整的`managedOffice:`前缀后跟返回的数字。
2. 请勿使用空数字ID、办公室名称、用户ID或其他资源的ID。 删除多余的空格并保持大小写不变。
3. 对于`ids`，请使用逗号分隔的办公室ID，不含空条目或格式不正确的条目，最多可使用10个提供的值。
4. 如果您无法重新发现Office，请让管理员在&#x200B;**用户>活动字段**&#x200B;下确认存储字段和预期值。
5. 重新发送更正后的请求。 语法有效的Office ID仍需要以下帐户可用性检查。

### Office不可用

**所有者：**&#x200B;存储字段配置和值的管理员；用于选择相同帐户ID的应用程序开发人员。 作者不能提供办公室。

1. 使用与失败的请求相同的帐户和授权上下文读取`GET /managedOffices`。
2. 确认已返回目标办公室。 不要仅依赖保存的ID或用户的历史分配列表。
3. 让管理员检查&#x200B;**用户>活动字段**、已配置的存储字段名称、批准的值，以及相关的办公室是否仍然有效且可用。
4. 如果在上游管理存储值或连接器关联，则与导入或用户所有者进行协调。 不要只是为了重复使用旧ID而创建外观相似的办公室。
5. 使用新重新发现的有效办公室ID或升级与密文请求详细信息的不匹配。 在重试写入之前检查分配。

### 用户ID无效

**所有者：**&#x200B;用于选择ID的应用程序开发人员；用于确认预期目标用户的管理员。

1. 通过`GET /users`发现目标，并在用户办公室路径中使用其字符串`data[index].id`。
2. 不要使用本指南中的电子邮件地址、`userUniqueId`、二进制UUID、办公室ID或虚拟ID。
3. 阅读`GET /users/{id}`以确认目标人员和帐户。 返回空数组的用户 — 办公室列表不是身份检查。
4. 在分配或删除之前，请管理员检查&#x200B;**“用户”>“内部”**&#x200B;下的目标。 如果ID有效但写入被拒绝，请使用以下资格程序。
5. 使用正确的数字ALM ID重新发送。 无效的分配路径ID可能显示为一般请求错误，而不是`Invalid User IDs.`。

### 用户资格

**所有者：**&#x200B;用户类型、状态和帐户的管理员；调用方授权的集成管理员。

1. 通过`GET /users/{id}`确认目标，并检查请求是否使用了预期的帐户。
2. 让管理员检查&#x200B;**用户>内部**。 分配和移除需要内部用户而不是删除用户；不得替换外部用户。
3. 让集成管理员验证调用者的管理上下文并在&#x200B;**应用程序**&#x200B;下授予`admin:write`权限。 目标的“经理”角色不是调用方的OAuth权限。
4. 不要将额外角色指定为推测性修复。 符合条件的分配不需要现有经理状态。
5. 检查办公室和当前分配，然后仅使用符合条件的目标和正确的授权重试。 作者对这些检查没有覆盖。

### 分配已存在

**所有者：**&#x200B;用于协调的应用程序开发人员；用于确认预期办公室和管理关系的管理员。

1. 读取`GET /users/{id}/managedOffices`并按完整ID查找办公室。
2. 如果存在预期的赋值，则将其视为当前状态。 请勿重复执行POST以获取其他响应。
3. 要求管理员确认&#x200B;**用户>内部**&#x200B;下的目标和预期办公室。 如果角色结果很重要，请检查`GET /users/{id}`。
4. 如果需要其他分配，请更正该用户或Office ID。 不要仅为了重新创建而删除有效的分配。
5. 使已协调的结果与应用程序的操作记录保持一致，尤其是在超时或重试之后。

### 分配不存在

**所有者：**&#x200B;用于协调的应用程序开发人员；用于确认删除目标的管理员。

1. 使用相同的用户和帐户上下文读取`GET /users/{id}/managedOffices`。
2. 如果办公室不在，则删除可能已经反映出来。 不要一直重复DELETE。
3. 重新发现办公室并独立确认目标用户。 办公室失踪和分配失踪是不同的情况。
4. 如果经理角色仍然存在，请让管理员检查&#x200B;**用户>内部**&#x200B;和剩余的办公室/报告责任。
5. 协调缺少的分配或更正目标ID。 不要仅为了成功完成删除请求而添加分配。

### ID过多

**所有者：**&#x200B;应用程序开发人员。 管理员或作者设置均不会更改此请求的已发布批量使用。

1. 在`ids`中计算每个逗号分隔值。 重复值计入10-ID限制。
2. 将查找分开到最多10个ID的批中。 仅保留从办公室列表中发现的完整办公室ID。
3. 对于这些小型查找，请保持未设置分页参数。 包含100条记录的页面不会增加ID上限。
4. 如果所选办公室不明确，请让管理员确认在&#x200B;**“用户”>“活动字段”**&#x200B;下的预期值；不要让他们提高批处理限制。
5. 重试较小的查找并通过`(type, id)`对返回的资源进行协调。

### 页面值

**所有者：**&#x200B;应用程序开发人员。 页面格式和页面大小错误没有修复活动字段或作者UI。

1. 发送非负整数偏移和正页面大小。 从`page[offset]=0`和`page[limit]=10`开始。
2. 对于这些清理列表调用，请使用不大于100的页面大小。 避免使用零、负值、小数和非数字字符串。
3. 删除未声明的`include`参数。 非空include将页大小验证减小到10，但不支持扩展。
4. 不要将`ids`与页面参数合并。 对于办公室成员阅读，请明确使用“提前偏移”，而不依赖第一个回复的下一个链接。
5. 重新发送更正后的读取。 如果结果看起来仍然不完整，请让管理员检查办公室或用户数据；该检查不会修复无效的分页值。

### 排序和字段选择

**所有者：**&#x200B;应用程序开发人员。 管理员的参与仅限于确认数据或活动字段名称，而不会启用任意排序值。

1. 对于两个办公室列表，仅使用`id`或`-id`。 在扫描期间保留`sort=id`。
2. 从`GET /managedOffices/{id}/users`中移除排序参数；该参数未在该处发布。
3. 请勿请求对这些操作进行名称或推荐分数排序。 对用户 — 办公页面进行降序扫描不是可靠的全局降序扫描。
4. 从失败的系列请求中删除额外的字段选择输入，并重复该清理示例。 如果现有集成将字段选择添加到其他位置，请检查支持的端点和模型，而不是猜测字段名称。
5. 仅当数据需要澄清时，才要求管理员确认&#x200B;**用户>活动字段**&#x200B;下的实际值。 作者无法启用不支持的排序或更正格式错误的字段键。

### 配置失败

**所有者：**&#x200B;字段设置和现有存储配置的管理员；调用方授权的集成管理员；显式查询值的应用程序开发人员。

1. 检查`storeAttributeName`并显式提供预期的`isMultiValued`值。 保持仅调用查询而不使用正文。
2. 让管理员检查&#x200B;**用户>活动字段**，并比较现有字段的单值或多值模式。 请勿尝试通过此操作进行模式转换。
3. 确认是否已配置其他存储字段。 此请求不会替换其他已配置的字段名称；重新使用兼容的现有字段是另一种情况。
4. 检查其他多值字段的容量，并与现有导入或连接器所有者进行协调。 请勿删除作为推测性恢复操作的字段或配置。
5. 如果授权有疑问，请让集成管理员确认管理员上下文和&#x200B;**应用程序**&#x200B;下的`admin:write`。
6. 重新检查当前配置，然后再进行另一次写入。 如果使用兼容设置仍出现一般故障，请联系Adobe Learning Manager支持以了解密文请求、状态和响应详细信息。

一般配置错误不能确定哪项设置失败。 作者无法替换配置、转换字段或提供缺少的OAuth授权。

### 请求格式

**所有者：**&#x200B;应用程序开发人员。 集成管理员的参与适合进行授权检查，而不是作为语法的UI修复。

1. 将该方法和路径与六运算矩阵进行比较。 包括正确的`/primeapi/v2`基本路径和预期帐户的区域主机。
2. 发送记录的`Accept`标头。 对于分配POST和DELETE，请发送记录的JSON `Content-Type`和可读的平面JSON正文。
3. 对于配置，发送指定的查询参数，不发送正文。 有意使用布尔值`true`或`false`，并在分配路径中使用数字ALM用户ID。
4. 删除未声明的查询参数和不相关的JSON字段。 在要求管理员更改帐户设置之前更正格式问题。
5. 如果清除请求仍然失败，请让集成管理员确认应用程序的角色、授权和帐户。 仅当错误指向Office或用户资格时，让管理员确认目标数据。 保留密文细节以供支持。

### 速率限制和暂时性故障

**所有者：**&#x200B;应用程序开发人员，用于请求调度；集成管理员，用于协调应用程序通信。 没有用于修复单个受限请求的作者或活动字段设置。

1. 在HTTP 429上，检查`Retry-After`并在提供指示间隔时暂停请求。 速率限制响应可能与资源错误示例不同。
2. 返回Inspect `x-rate-limit`和`x-burst`。 不要从其他API复制示例配额，或者将缺少的数字声明解释为不限次数的使用。
3. 减少并发，对适当的读取失败使用有界重试。 与集成管理员和其他应用程序协调共享通信。
4. 在出现暂时性故障或超时后重试分配或删除之前，请读取关系。 即使未收到原始响应，也可能存在预期的更改。
5. 对于持久性服务失败，请停止自动重试并使用密文方法、路径、状态和响应详细信息联系支持人员。 请勿将令牌或个人数据作为故障排除材料发送。

### 结果为空或不完整

**所有者：**&#x200B;用于扫描验证的应用程序开发人员；用于Office配置和用户数据的管理员；用于上游更改的导入或连接器所有者。

1. 使用相同的帐户、角色和正页面大小重复清晰的第一页阅读。 在调查意外的空列表时，删除筛选器和未声明的参数。
2. 对于办公室列表，请让管理员检查&#x200B;**用户>活动字段**、已配置的存储区字段和已批准的办公室值。 可以在命名办公室可用之前配置字段。
3. 对于用户办公室列表，请通过`GET /users/{id}`和&#x200B;**用户>内部**&#x200B;分别确认用户。 空的工作分配列表不能证明用户存在或符合条件。
4. 对于办公室成员，请勿使用缺少的第一页`links.next`作为完成信号。 检查显式偏移进度、实际用户状态和指示部分负载的任何元数据。
5. 与上游所有者协调成员资格变更。 记录重复项、中断的扫描项和未解析的资源，而不是以静默方式将部分结果视为完全导出。
6. 写入后，在重复该操作之前，请使用有限制的回读检查。 在确认帐户、ID、配置和预期关系后，升级持久的不匹配。

## 构建常见工作流程

### 配置、发现和分配

1. 集成管理员会注册应用程序并安排所需的管理读/写授权。
2. 管理员在&#x200B;**用户>活动字段**&#x200B;下选择存储字段名称和值模式，并确认其值和用户关联的所有权。
3. 发送具有预期字段名称和显式值模式的仅查询配置POST。 处理空的204响应。
4. 通过支持的UI或拥有导入工作流程建立批准的存储值和用户关联。 阅读`GET /managedOffices`以发现Office ID。
5. 阅读`GET /users`和`GET /users/{id}`以选择符合条件的内部用户。 在分配另一个办公室之前，请读取其当前管理的办公室。
6. 发送包含POST用户ID和平板正文办公室ID的分配用户。 处理空201响应，然后确认Office分配和用户角色。

不要通过合并字段名称和办公室名称来创建Office ID。 配置和分配响应不提供要提取的新ID。

### 生成办公室成员报告

1. 通过`GET /managedOffices`发现办公室，并保留每个资源的完整ID和名称。
2. 使用显式偏移和固定的正页面大小为每个选定的办公室读取`GET /managedOffices/{id}/users`。
3. 保留实际返回的用户状态并在请求之外应用报告的资格规则；此操作没有已发布的用户状态过滤器。
4. 仅在需要时通过支持`GET /users/{id}`解决其他用户详细信息。 使用其已发布的关系并将个人数据保持为已批准的报告目的。
5. 按资源标识删除重复记录，说明成员资格更改，并在应用程序的报告工作流程中标记已中断或部分扫描。

此工作流程不会替换完整的帐户 — 用户导出，也无法证明列出的每个用户都有资格进行办公室经理分配。

### 删除或转移办公室管理责任

1. 读取当前用户的托管办公室并确认要移除的办公室。
2. 如果其他人应承担责任，请单独发现并确认该用户的ID、帐户和资格。
3. 让管理员决定预期的分配顺序并评估经理角色的影响。 添加到一个用户并从另一个用户删除是单独的请求，而不是一个原子传输。
4. 使用相应的平整JSON正文执行每项批准的分配或删除。 在每次请求之后确认结果，然后再继续。
5. 阅读用户的剩余办公室和角色。 在重试之前协调任何超时或部分结果。

此工作流不移动办公室会员资格和直接下属。

## 常见问题解答

**学习者能否列出其自己管理的办公室？**
不是通过这六次行动。 需要管理员上下文和相关管理OAuth授权，即使路径ID是调用方自己的ID也是如此。

**管理令牌是否可与学习者令牌互换？**
数字 范围是OAuth授权，而不是帐户角色，并且管理员不是ALM API中学习者的通用超集。 使用有效角色并为每个操作发布的授权。

**配置是否创建每个办公室？**
数字 它将配置帐户的存储字段。 通过支持的设置或导入工作流程建立批准值和用户关联，然后通过`GET /managedOffices`发现生成的办公室。

**为什么分配正文与用户API正文不同？**
分配POST和DELETE使用顶级`id`和`type`。 不要将它们包装在`data`中或复制用户API创建/更新正文。

**DELETE是否删除每个托管办公室？**
数字 它需要的JSON机构选择一个办公室管理任务。 此操作不会删除办公室或清除帐户配置。

**目标是否在分配之前需要经理角色？**
合格的内部非删除目标不需要现有经理角色。 分配可以授予该角色；之后检查。 调用方仍需要管理员上下文和`admin:write`。

**201或204响应是否足以将更改标记为完成？**
数字 正常处理空响应，然后读取目标用户的托管办公室。 当角色效果很重要时，请单独检查用户角色。

**是否可以将已保存的游标用作下一个同步检查点？**
此系列不发布游标分页。 支持API返回的游标是请求序列的延续，而不是持久的同步检查点或删除源。

**我可以扩展Office用户或经理是否包含？**
这六种操作没有发布include参数。 对成员使用单独的office用户读取，对允许的`manager`和`account`扩展使用支持的用户API详细信息读取。

**空200列表是否证明办公室或用户有效？**
数字 根据`GET /managedOffices`检查办公室，确认用户为`GET /users/{id}`，并检查相关的管理员UI设置。 空的筛选列表和身份检查用于不同的目的。

**如果API引用显示不同的成功状态，我应该怎么做？**
处理配置为204，分配为201，删除为204，但主体为空。 不要期望在引用中为这些写入操作显示托管办公室响应对象。 使用端点的确认步骤。

## 其他资源

- [Adobe Learning Manager开发人员手册](https://experienceleague.adobe.com/zh-hans/docs/learning-manager/using/integration/developer-manual)
- [美国参考中的托管Office API](https://learningmanager.adobe.com/docs/primeapi/v2/#!/managed_office)
- [美国Swagger API参考](https://learningmanager.adobe.com/docs/primeapi/v2/)
- [欧盟Swagger API参考](https://learningmanagereu.adobe.com/docs/primeapi/v2/)
- [亚太地区Swagger API参考](https://learningmanagerapac.adobe.com/docs/primeapi/v2/)
- [法国Swagger API参考](https://learningmanagerfr.adobe.com/docs/primeapi/v2/)
- [配置活动字段](https://experienceleague.adobe.com/zh-hans/docs/learning-manager/using/admin/user-management/active-fields)
- [添加用户和管理用户角色](https://experienceleague.adobe.com/zh-hans/docs/learning-manager/using/admin/user-management/add-users-user-groups)

对您的帐户区域使用API参考，使用批准的测试数据测试更改，并在将工作流应用于生产用户之前确认生成的办公室和角色。
