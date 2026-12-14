---
title: Adobe Learning Manager其他API — 开发人员指南
description: 将搜索、公告、数据过滤器、工作辅助报告和批量导入工具与您的应用程序相关联。
product: Adobe Learning Manager
api_version: primeapi/v2
api_tag: misc
endpoint_count: 18
http_methods:
  - GET
  - POST
source-git-commit: d532865971673541bf5dc2d36bc0307bd01e1f9b
workflow-type: tm+mt
source-wordcount: '11455'
ht-degree: 3%
---

# Adobe Learning Manager其他API — 开发人员指南

**区域请求URL：**&#x200B;本指南中的请求示例使用美国地区。 确认您帐户的区域，并使用相应的区域请求URL。 这些示例是在美国地区账户中测试的，没有在其他地区单独测试。

**适用于本指南中每个操作的响应和限制**

- **格式错误。** API错误响应包含HTTP状态、英文版`title`以及包含详细信息的`source.info`消息。 仅针对“对象不存在”错误返回`code`字段。 状态与`title`匹配。
- **意外失败。** 意外的服务器端失败返回标题为`Generic Error. Check your input.`的HTTP 400
- **访问令牌被拒绝。** 具有无效、过期或作用域不足访问令牌的请求在达到API之前被具有HTTP 401和标题`Execution Error`的授权服务拒绝。
- **请求过多。** API引用中显示的请求速率是信息标签。 强制执行率由Adobe Learning Manager配置，并且可能因帐户、应用程序或用户而异。 没有自身速率的操作可以为每个用户和HTTP方法共享一个请求预算。 超过该限制的请求被拒绝，HTTP 429和正文`{"message":"429 Too many requests"}`不遵循上述错误格式。 响应包括`Retry-After` （等待的秒数）、`x-rate-limit` （配置的速率）和`x-burst` （配置的突发）。 等待`Retry-After`，然后使用较低的并发性更慢地重试。

利用Adobe Learning Manager其他API，将学习发现和实用工作流程工具带入您的应用程序。 帮助学习者查找包含搜索和建议、显示适时公告、构建过滤器菜单、记录工作辅助下载以及运行支持的批量导入任务的正确内容。

本指南介绍了18项Misc API操作，包括学习者和管理员访问、请求示例、寻呼、包含、设置要求和故障排除。 使用[快速参考和角色矩阵](#quick-reference-and-role-matrix)部分中的角色矩阵选择每个任务所需的访问权限。

**开始之前：**&#x200B;注册您的应用程序并获取访问令牌，其中每个操作都列出作用域。 测试完成刷新、工作辅助下载报告和测试帐户中的批量导入运行，然后才用于实时学习者或帐户数据。

[打开您的帐户区域的Swagger API引用](#test-in-the-swagger-api-reference)。

## 目录

1. [范围和资源图](#scope-and-resource-map)
2. [快速参考和角色列表](#quick-reference-and-role-matrix)
3. [管理员、作者和集成设置依赖项](#admin-author-and-integration-setup-dependencies)
4. [身份验证、区域和写入安全](#authentication-regions-and-write-safety)
5. [惯例、分页、排序和限制](#conventions-pagination-sorting-and-limits)
6. [资源字段和关系引用](#resource-field-and-relationship-reference)
7. [终结点1：GET/帐户](#endpoint-1)
8. [终结点2：GET/go](#endpoint-2)
9. [终结点3：POST/jobAid/{jobAidId}/jobAidDownloaded](#endpoint-3)
10. [终结点4：POST/learningObjects/{loId}/instances/{loInstanceId}/refreshCompletion](#endpoint-4)
11. [端点5：GET/公告](#endpoint-5)
12. [终结点6：GET/announcements/{id}](#endpoint-6)
13. [终结点7：GET/数据](#endpoint-7)
14. [终结点8：GET/data/filters](#endpoint-8)
15. [终结点9：GET/search](#endpoint-9)
16. [终结点10：POST/search/query](#endpoint-10)
17. [端点11：GET/search/suggestions](#endpoint-11)
18. [端点12：GET/social/search](#endpoint-12)
19. [终结点13：GET/uploadInfo](#endpoint-13)
20. [端点14：GET/uploadSignature](#endpoint-14)
21. [终结点15：GET/elthor/check](#endpoint-15)
22. [端点16：GET/bulkimport/cansync](#endpoint-16)
23. [终结点17：GET/bulkimport/runStatus](#endpoint-17)
24. [端点18：POST/bulkimport/startrun](#endpoint-18)
25. [排除错误](#troubleshoot-errors)
26. [重要使用说明](#important-usage-notes)
27. [构建常见工作流程](#build-common-workflows)
28. [解决问题并准备启动](#resolve-issues-and-prepare-for-launch)
29. [常见问题解答](#faq)
30. [其他资源](#additional-resources)

有关分页、包含和响应结构的详细信息，请参阅[约定、分页、排序和限制](#conventions-pagination-sorting-and-limits)。

## 范围和资源图

**杂项**&#x200B;标记将不属于一个资源系列的操作分组。 它们涵盖帐户上下文、无需登录的链接助手、学习者搜索、公告、过滤器列表、工作辅助报告、内容上传助手、桌面应用程序检查以及管理员批量导入任务。 这些操作不共享一个授权边界，因此请检查每个任务的角色矩阵。

| 面积 | 操作 | 主要问题 |
| --- | --- | --- |
| 帐户和链接 | `GET /account`; `GET /go` | 令牌的帐户上下文；指向不需要登录的ALM页面的链接 |
| 学习活动 | `POST /jobAid/{jobAidId}/jobAidDownloaded`; `POST refreshCompletion` | 记录工作辅助下载或刷新学习者的完成状态 |
| 公告 | `GET /announcements`; `GET /announcements/{id}` | 分配给学习者的公告 |
| 筛选列表 | `GET /data`; `GET /data/filters` | 生成选取器和滤镜菜单的值 |
| 搜索 | `GET /search`; `POST /search/query`; `GET /search/suggestions`; `GET /social/search` | 跨学习内容和社交讨论区和帖子发现学习者 |
| 内容上传助手 | `GET /uploadInfo`; `GET /uploadSignature` | 上传工具的内容更新信息和签名 |
| 桌面应用程序 | `GET /elthor/check` | 桌面应用程序的版本支持检查 |
| 批量导入 | `GET /bulkimport/cansync`; `GET /bulkimport/runStatus`; `POST /bulkimport/startrun` | 管理员检查、运行启动和运行状态 |

### 重要术语

- **公共ID**：前缀标识符，如course：77341或jobAid：12345。 使用ALM返回的确切值，并且不要添加或删除前缀。
- **学习对象(LO)**：课程、学习计划（学习计划，也称为学习路径）、认证或工作辅助。
- **实例**：学习对象的特定传递。 从内容API文档获取实例ID。
- **公告**：管理员分配给学习者的刊头消息。
- **筛选器**：用于缩小搜索或数据列表范围的值。 学习者只能看到其帐户设置允许的值。
- **搜索结果**：与搜索匹配的学习对象、技能、徽章、目录、讨论区、帖子或用户。 其关系指向相关资源。
- **迁移项目并运行**：为您的帐户配置了批量导入项目，并且在该项目内运行了一个导入项目。

## 快速参考和角色列表

所有路径相对于区域主机，后跟&#x200B;**/primeapi/v2**。 路径和参数名称区分大小写。 “不受支持”表示未在该角色的API引用中列出该操作。 速率是API参考中显示的每分钟请求数。

| # | 操作 | 学习者上下文 | 管理上下文 | 主要限制 |
| --- | --- | --- | --- | --- |
| 1 | `GET /account` | 学习者:read（每分钟15分钟） | 管理员:read | 返回链接到令牌的帐户 |
| 2 | `GET /go` | 未列出任何登录（每分钟15次） | 未列出任何登录 | 打开ALM页面；响应是重定向 |
| 3 | `POST /jobAid/{jobAidId}/jobAidDownloaded` | 学习者:read（每分钟15分钟） | 管理员:read | 虽然作用域是读取作用域，但记录下载 |
| 4 | `POST /learningObjects/{loId}/instances/{loInstanceId}/refreshCompletion` | 学习者:write（每分钟10个） | 不支持 | 学习者自己的课程或学习计划实例注册 |
| 5 | `GET /announcements` | 学习者:read（每分钟15分钟） | 不支持 | 分配给学习者的公告 |
| 6 | `GET /announcements/{id}` | 学习者:read（每分钟15分钟） | 不支持 | 与列表相同的分配规则 |
| 7 | `GET /data` | 学习者:read（每分钟12个） | 不支持 | 每个请求一个过滤器参数 |
| 8 | `GET /data/filters` | 学习者:read（每分钟15分钟） | 不支持 | 类型为必填；结果取决于帐户设置 |
| 9 | `GET /search` | 学习者:read（每分钟10个） | 不支持 | 查询参数；游标分页 |
| 10 | `POST /search/query` | 学习者:read（每分钟20个） | 不支持 | JSON正文中的过滤器；URL中的分页和排序 |
| 11 | `GET /search/suggestions` | 学习者:read（每分钟20个） | 不支持 | learnerHistory或accountHistory |
| 12 | `GET /social/search` | 学习者:read（每分钟15分钟） | 不支持 | 每个请求一种社交类型 |
| 13 | `GET /uploadInfo` | 学习者:read（每分钟15分钟） | 不支持 | 内容更新信息 |
| 14 | `GET /uploadSignature` | 学习者:read（每分钟15分钟） | 不支持 | 需要to_sign和datetime |
| 15 | `GET /elthor/check` | 不支持 | 管理员:read | 版本必须是四个点分隔的数字 |
| 16 | `GET /bulkimport/cansync` | 不支持 | 管理员:write | 在复制文件以供同步之前进行检查 |
| 17 | `GET /bulkimport/runStatus` | 不支持 | 管理员:write | 需要三个整数ID |
| 18 | `POST /bulkimport/startrun` | 不支持 | 管理员:write | 仅查询参数；无请求正文 |

### 非明显的授权规则

- 批量导入检查和状态操作（`GET /bulkimport/cansync`和`GET /bulkimport/runStatus`）需要admin:write，而不是admin:read。 仅将其用于已运行导入的应用程序。
- 工作辅助下载报告是使用读取作用域（学习者:read或管理员:read）的POST。 仅当实际发生下载时才调用它。
- 刷新完成需要学习者:write。 仅包含学习者:read的令牌无法调用它。
- 搜索查询使用POST，但仅读取数据，因此`POST /search/query`需要学习者:read，而不是写入作用域。
- 搜索、公告、数据和社交搜索仅针对学习者上下文列出。 管理员令牌不会将其转换为管理员列表。
- `GET /account`仅返回令牌所属的帐户。 它不接受帐户ID。

## 管理员、作者和集成设置依赖项

### 设置核对清单

1. 仅使用每个操作列出的范围注册集成。 将管理令牌保留在受信任的后端。
2. 确认您的应用程序调用的地区帐户（美国、欧盟或APAC），并在每次请求时使用该地区主机。
3. 让管理员确认[配置到API依赖关系映射](#configuration-to-api-dependency-map)部分中影响您的应用程序所显示功能的帐户设置。
4. 让作者发布学习者应找到的学习内容。 未发布或隐藏的内容不会出现在学习者结果中。
5. 通过学习者测试帐户和管理员测试帐户，可分别测试学习者和管理员令牌。

### 配置到API的依赖关系映射

| 所有者和设置 | API影响 | 集成规则 |
| --- | --- | --- |
| 管理员：公告分配和启用日期 | 学习者只能看到已分配的实时公告 | 空的公告列表是有效结果 |
| 管理员：学习者的目录标签可见性 | `GET /data/filters`中的catalogLabel结果 | 如果学习者看不到目录标签，过滤器列表为空 |
| 管理员：结构化位置设置 | 在搜索中，`GET /data/filters`和location filters中出现structuredLocations | 如果不使用此设置，则请求将返回400错误 |
| 管理员：推荐功能 | recommendationCriteria生成`GET /data` | 产品、角色和级别条件需要启用匹配功能 |
| 管理员：社交学习和讨论区会员资格 | `GET /social/search`的结果 | 学习者只能看到自己可以访问的讨论区和帖子 |
| 管理员：学习者可见性和用户组 | 搜索、建议和发布结果 | 结果遵循可见性规则，因此搜索不是导出工具 |
| 作者：内容发布和实例设置 | 搜索结果、工作辅助下载和完成刷新 | 必须发布内容，且实例对学习者而言必须有效 |
| 管理员：注册和完成策略 | 完成刷新结果 | 学习者必须注册，并且项目必须符合完成规则 |
| 管理员：迁移项目 | 批量导入操作 | 项目必须存在并准备就绪。 当您的帐户有多个项目时提供migrationProjectId |
| 桌面应用程序版本所有者 | `GET /elthor/check` | 使用学习者所安装版本的版本字符串 |

### 内容、注册和导入先决条件

- 在完成刷新之前，请确认学习者已注册该实例，该实例是否为最新，以及作者是否已发布课程或学习计划。
- 在报告工作辅助下载之前，请确认工作辅助已发布且可供学习者使用。
- 在开始批量导入运行之前，请与管理员确认迁移项目和任何目标目录。 首先运行检查操作。

### UI与API边界

管理员UI和作者UI管理公告、帐户设置、内容发布、注册策略和迁移项目。 其他API会读取数据或触发本指南中支持的工作流。 他们不会创建公告、更改帐户设置、发布内容或创建迁移项目。

## 身份验证、区域和写入安全

大多数操作将OAuth持有者令牌用于学习者:read、学习者:write、管理员:read或管理员:write，如每个端点所示。 `GET /go`不需要令牌。 API引用中的角色选择器会更改显示的操作。 这不会更改令牌的权限。

### Swagger API参考中的测试

| 帐户区域 | Swagger API参考 | API主机 |
| --- | --- | --- |
| 美国 | [US Swagger API引用](https://learningmanager.adobe.com/docs/primeapi/v2/) | `https://learningmanager.adobe.com` |
| 欧盟 | [欧盟Swagger API引用](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | `https://learningmanagereu.adobe.com` |
| 亚太地区 | [APAC Swagger API引用](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | `https://learningmanagerapac.adobe.com` |
| 法国 | [法国Swagger API引用](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | `https://learningmanagerfr.adobe.com` |

请使用您的帐户所在地区的参考，并使用同一地区主机发出授权和API请求。 如果不确定您的帐户使用的区域，请咨询管理员。

1. 在&#x200B;**选择角色**&#x200B;中，为要测试的操作选择&#x200B;**学习者**&#x200B;或&#x200B;**管理员**。 选择&#x200B;**授权**，并使用匹配的测试帐户登录。
2. 展开&#x200B;**杂项**&#x200B;组并打开操作。 输入所需的路径和查询值。 对于`POST /search/query`，在替换示例值后粘贴[终结点10](#endpoint-10)中的示例正文。
3. 选择&#x200B;**试用！** 发送请求。 在同一页面上，检查&#x200B;**请求URL**、**卷边**&#x200B;值以及响应状态和正文。 确认请求URL使用了您帐户的地区主机。
4. 在共享访问令牌和个人数据之前，请将其从请求URL、滚动值和响应中移除。

**重要提示：**&#x200B;使用测试帐户批量导入运行、完成刷新和工作辅助报告。 **试用！** 发出一个真正的请求。

### 标头

```http
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

对于`POST /search/query`，同时发送：

```http
Content-Type: application/vnd.api+json;charset=UTF-8
```

POST并不总是表示请求正文。 `POST /jobAid/{jobAidId}/jobAidDownloaded`、`POST refreshCompletion`和`POST /bulkimport/startrun`仅使用路径或查询值。

### 隐私和最低权限

- 使用每个学习者自己的令牌调用学习者操作。 不要在多个学习者之间共享一个学习者令牌。
- 在转发请求之前，在后端强制执行授权。 请勿接受浏览器中的用户ID并发送带有管理员令牌的用户ID。
- 搜索文本和搜索结果可能包含个人信息或敏感信息。 限制查询文本和结果内容的日志记录。
- 批量导入状态可包含指向错误文件的链接。 请将这些链接视为敏感链接，不要在共享渠道中发布它们。
- 请勿发布访问令牌、客户端密钥或完整管理员响应正文。

### 安全处理更改

- 完成刷新、工作辅助下载报告以及批量导入开始更改记录或开始处理。 记录请求时间、您发送的ID以及应用程序中的结果。
- API引用不描述这些操作的防止重复密钥。 超时后，请在ALM中检查结果，然后再发送请求。
- 批量导入开始时将开始运行。 在开始另一个运行之前，请检查`GET /bulkimport/cansync`和`GET /bulkimport/runStatus`。
- HTTP 400响应表示请求需要更正。 请修复请求，然后再重新发送。

## 惯例、分页、排序和限制

### 标识符和响应结构

- 使用与返回完全一致的ID。 公共ID带有前缀，如course：、learningProgram：、certification：或jobAid：。
- 对路径和查询值进行编码。 页面[限制]等名称中的括号可以发送为%5B和%5D。
- 示例使用美国主机learningmanager.adobe.com。 在每项请求中将其替换为您帐户的地区主机。
- 大多数响应都使用JSON:API格式，即数据对象或数据数组。 每个资源都有一个id和一个类型。 属性和关系出现在资源包含它们的位置。 有些操作返回其他格式，如每一节中所述。
- 仅当使用include参数请求相关资源时，它们才会出现在包含的数组中。

```json
{
  "data": {
    "id": "course:77341",
    "type": "searchResult",
    "attributes": {
      "modelType": "learningObject",
      "modelSubType": "course",
      "name": "Example course name"
    },
    "relationships": {
      "model": {
        "data": {"id": "course:77341", "type": "learningObject"}
      }
    }
  }
}
```

上述值是示例。 测试帐户中的ID和名称会有所不同。

- 属性描述资源本身，如名称或日期。 关系按类型和ID链接到其他资源。
- 缺少关系不能证明相关对象不存在。 这可能意味着您的角色看不到该关系或者未请求该关系。

### 分页

| 操作 | 分页样式 | 参数 | 如何获取下一页 |
| --- | --- | --- | --- |
| `GET /announcements` | 位移 | 页面[偏移]（默认0）；页面[限制]（默认10） | 将页面[限制]添加到页面[偏移]。 例如，偏移0，然后偏移10，然后偏移20 |
| `GET /search`, `POST /search/query`, `GET /social/search` | 光标 | 第[页，光标]；第[页，限制] （默认10） | 从响应中的下一个链接发送页面[光标]值 |
| `GET /search/suggestions` | 仅限限制 | 限制（默认为10） | 未分页；请更改限制 |
| 其他操作 | 未分页 | 无 | 不适用 |

光标可使您浏览一个结果集。 不要将游标存储为用于同步的长期检查点。 结果在调用之间可能会发生变化，并且游标不能保证是持久的。

每个响应的links对象都包含自身，如果存在另一个页面，则包含下一个。 即使没有结果，整页也可以返回下一个链接。 当响应没有下一个链接或数据列表为空时停止。

### 页面限制

- 默认页面大小为10。
- API引用声明，公告、搜索和社会搜索最多包含10个。
- API引用对accountHistory建议表示最多10个，对learnerHistory建议表示最多200个。
- 对于这些操作，请将应用程序中的页数[限制]保持在10或更小。

### “Includes”

- 支持： `GET /search`、`POST /search/query`和`GET /social/search`。
- 不支持：所有其他在API引用中没有包含参数的Misc操作。
- 不包括，启动每个呼叫。 然后一次添加一个包含，并验证每个添加。
- 用逗号分隔多个包含值。

### 排序

- 公告： `liveDate`（升序）或`-liveDate`（降序，默认值）。 API引用仅列出这两个值。
- 搜索（GET和POST）：相关性（默认）、名称、-name、-date、rating、-rating、effectiveness、dateCreated和 — dateCreated。
- 社交搜索：仅相关性。

### 速率限制

- 每个操作部分都显示了API参考中每分钟请求数的值。 这些值是信息标签，而不是强制限制，它们可能因帐户、应用程序或用户而异（请参阅本指南顶部有关请求限制的注释）。
- 如果超出强制限制，服务将返回HTTP 429，其中包含正文`{"message":"429 Too many requests"}`和标头`Retry-After`、`x-rate-limit`和`x-burst`。 等待`Retry-After`，然后更慢地重试。

## 资源字段和关系引用

### 搜索结果（键入searchResult）

| 姓名 | 类型 | 备注 |
| --- | --- | --- |
| ID | 资源标识符 | 匹配资源的公共ID。 使用返回的值 |
| attributes.modelType | 属性 | 匹配资源的类型。 对于课程、学习计划、认证和工作辅助，其值为learningObject。 其他结果使用自己的类型，如目录、技能、徽章、讨论区、帖子或用户 |
| attributes.modelSubType | 属性 | 对于学习对象，提供特定类型：课程、学习计划、认证或工作辅助。 对于其它结果类型，它与modelType具有相同的值 |
| attributes.name | 属性 | 显示名称 |
| attributes.description | 属性 | 说明文本（如果提供） |
| attributes.state | 属性 | ALM为资源提供的状态值 |
| attributes.skillType | 属性 | 搜索结果的技能类型 |
| attributes.completionDeadline | 属性 | 学习者注册的完成截止日期（如果有） |
| attributes.progressPercent | 属性 | 学习者注册的进度百分比（如果有） |
| attributes.imageUrl | 属性 | 搜索模型的缩览图URL（如果有） |
| attributes.actionUrl | 属性 | 搜索模型的操作链接（如果有） |
| attributes.effectivityIndex | 属性 | 学习对象效果索引（如果可用） |
| attributes.retireOn | 属性 | 停用学习对象的日期（如已设置） |
| attributes.snippets | 嵌入的属性 | 高亮显示时匹配文本片段 |
| attributes.email | 属性 | 用户的电子邮件地址。 API引用不说明哪些上下文返回它 |
| relationship.model | 关系 | 链接的资源。 其类型遵循modelType，例如，课程的learningObject。 这是搜索结果的唯一关系，每个包含路径必须以模型开头 |

当服务返回counts时，顶级元对象包括formalCount和informalCount。

### 数据（类型数据）

- **id**：此数据响应的标识符。 API引用不描述其构建方式，因此可在返回时使用它。
- **attributes.names**：此数据集的文本值列表。 API引用不描述顺序，因此不要依赖技能或标记列表的顺序。

### 数据筛选器（类型dataFilter）

- **id**：此筛选器响应的标识符。
- **attributes.filters**：筛选器对象的列表。 每个过滤器都有一个ID和一个名称。 目录标签过滤器返回值中的单个文本值。 结构化位置筛选器返回值中的位置对象列表。
- 结构化位置筛选器使用id locationId。 在搜索中，将其发送为filter.lo.locationId，并在表单国家/地区、国家/地区或国家/地区|省/市/自治区中具有位置路径。 在URL中，对 |字符为%7C。

### 其他响应类型

- **公告**&#x200B;在API引用中使用adminAnnouncement类型名称。 引用未在此视图中列出公告属性名称，因此请在测试帐户中映射响应中的字段。
- **帐户**&#x200B;使用帐户类型。 数据ID是您的帐户ID。 此视图中的引用未列出帐户属性名称。
- **搜索建议**&#x200B;使用searchSuggestion类型。 引用未在此视图中列出其属性名称。
- **上载信息**&#x200B;响应可以是空对象或上载详细信息。 引用不定义字段，因此不要对其进行硬编码。
- **上传签名**&#x200B;响应包含包含包含签名值的顶级签名字段。

### 包含的资源

- 只有在使用include请求包含资源时，才会显示包含的资源。 每个包含的项目都有一个类型和一个标识。
- 按类型和ID将必备件与关系匹配。 按数组中的位置不匹配。

## 端点1

**GET/account**

**目的。** 返回链接到访问令牌的帐户，包括帐户资源及其ID。 在调用其他操作之前，请使用它来确认令牌所属的帐户和区域。

**访问。** 学习者上下文：学习者:read。 管理上下文： admin:read。

**速率。** 学习者上下文：每分钟15个请求。 管理上下文：未列出。

**包含。** 不支持。

**参数。** 无查询参数。

**请求示例。**

```http
GET https://learningmanager.adobe.com/primeapi/v2/account HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

将该主机替换为您帐户的地区主机。

**响应。**

```json
{
  "data": {
    "id": "<your-account-id>",
    "type": "account",
    "attributes": {}
  }
}
```

API引用未在此视图中列出帐户属性名称。 从测试响应中读取字段。

**对此操作进行疑难解答。**

1. **401未经授权**（所有者：开发人员，然后集成管理员）：确认令牌是最新的，并且令牌是为您的请求所在的同一区域主机颁发的。 确认应用程序具有用于学习者呼叫的学习者:read或用于管理员呼叫的管理员:read。 让集成管理员检查授予该应用程序的权限。 作者无法覆盖这些权限。
2. **400错误的请求** （所有者：开发人员）：删除API引用未为此操作列出的任何查询参数。
3. **返回错误的帐户**（所有者：开发人员）：确认令牌的区域及帐户，并使用与您的帐户匹配的区域主机。

## 端点2

**GET/go**

**目的。** 通过链接打开ALM页面。 在电子邮件、通知或应用程序中的按钮中使用它向学习者发送课程、学习计划、认证、工作辅助或学习者页面。 响应是重定向到请求的页面，而不是JSON。

**访问。** 此操作将由登录的学习者在浏览器中打开。 它使用学习者的ALM浏览器会话，而不是OAuth访问令牌，并且不使用API范围。 该API引用不列出学习者上下文或管理员上下文的登录。

**速率。** 此API引用显示每分钟15个请求。 将此视为信息标签。

**包含。** 不适用。

**参数。**

| 姓名 | 必填项 | 类型 | 默认 | 描述 |
| --- | --- | --- | --- | --- |
| objectType | 否 | 字符串 | 课程 | 对象类型，例如课程、认证、工作辅助或学习计划 |
| 对象ID | 否 | 字符串 | 无 | 由objectType命名的对象的ID。 使用该对象的ID ALM返回 |
| deepLink | 否 | 布尔值 | 无 | 仅对认证有效。 如果为true，则打开适用于学习者的认证版本。 API引用未完全描述其他值 |
| resumeContent | 否 | 布尔值 | false | 恢复学习对象。 需要objectType和objectId |
| showEnrollmentPage | 否 | 布尔值 | 无 | 显示对象的注册页面。 需要objectType。 objectId是可选的 |
| showLearnerCatalog | 否 | 布尔值 | 无 | 显示学习者目录。 objectType是可选的 |
| showLearnerBadges | 否 | 布尔值 | 无 | 显示学习者的徽章页面 |
| showlearnergamification | 否 | 布尔值 | 无 | 显示学习者的游戏页面 |
| showLearnerSkills | 否 | 布尔值 | 无 | 显示学习者的技能页面 |
| showLearnerNotifications | 否 | 布尔值 | 无 | 显示学习者的通知页面 |
| showLearnerPage | 否 | 布尔值 | 无 | 显示学习者的页面 |

**请求示例。**

```http
GET https://learningmanager.adobe.com/primeapi/v2/go?objectType=course&objectId=<course-id>&resumeContent=true HTTP/1.1
Host: learningmanager.adobe.com
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/go?showLearnerGamification=true HTTP/1.1
Host: learningmanager.adobe.com
```

**响应。** 操作通过HTTP 302重定向到请求的页面进行响应。 它不返回JSON。 如果请求具有无法合并的参数，则返回HTTP 400。 在拥有已登录学习者会话的浏览器中打开请求，可使用测试学习者帐户对其进行测试。

**对此操作进行疑难解答。**

1. **页面要求登录**（所有者：学习者）：学习者登录到该区域的ALM帐户。 如果链接在其他区域主机上打开，请将该主机用于学习者帐户（所有者：开发人员）。
2. **打开错误的对象**（所有者：开发人员）：检查objectType和objectId，并使用该对象的ID ALM返回。
3. **认证会打开意外版本**（所有者：作者）：确认测试帐户中的认证版本，然后向测试学习者测试deepLink。
4. **400错误的请求** （所有者：开发人员）：删除冲突的参数，如没有objectId的resumeContent。
5. 即使未列出任何登录（所有者：开发人员），仍显示&#x200B;**401**：删除任何意外的授权标头，然后重试。 如果错误仍然存在，请与您的ALM支持团队联系。

## 端点3

**POST/jobAid/{jobAidId}/jobAidDownloaded**

**目的。** 记录工作辅助的下载报告。 当学习者或管理员下载工作辅助时，请调用该按钮，以便下载的内容会显示在工作辅助报告中。

**访问。** 学习者上下文：学习者:read。 管理上下文： admin:read。 此操作会记录活动，但在API引用中使用读取范围。

**速率。** 学习者上下文：每分钟15个请求。 管理上下文：未列出。

**包含。** 不适用。

**参数。**

| 姓名 | 在 | 必填项 | 类型 | 描述 |
| --- | --- | --- | --- | --- |
| jobAidId | 路径 | 是 | 字符串 | 工作辅助的公共ID，包括jobAid前缀，如jobAid：12345 |

**请求正文。** 无。 此操作仅使用路径。

**请求示例。**

```http
POST https://learningmanager.adobe.com/primeapi/v2/jobAid/jobAid:<job-aid-id>/jobAidDownloaded HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**响应。** 此API参考描述了一个包含空对象的成功响应。 将HTTP 200视为成功。

**确认结果。** 让管理员检查测试帐户中的工作辅助报告。 新下载内容应出现在呼叫之后。

**对此操作进行疑难解答。**

1. **400错误的请求，或ID被拒绝** （所有者：开发人员）：发送带有jobAid前缀的公共ID。 没有前缀的值可能会失败。
2. **学习者无法访问工作辅助**（所有者：作者，然后管理员）：确认工作辅助已发布并分配给学习者的受众。
3. **报告未显示下载**（所有者：管理员）：确认呼叫返回成功，且测试下载发生在呼叫之后。
4. **401未经授权**（所有者：开发人员，然后集成管理员）：按照[终结点1](#endpoint-1)中的令牌和权限步骤进行操作。

## 端点4

**POST/learningObjects/{loId}/instances/{loInstanceId}/refreshCompletion**

**目的。** 回退自适应课程或自适应学习计划实例的已登录学习者的完成情况。 它会清除该实例的完成和通过结果，即对学习者记录的更改，而非只读刷新。 对于课程，它还会将学习者的非活动模块注册返回到活动或等待状态，发送进度通知，并触发依赖于该模块的任何替代完成操作的回滚。 仅当应用程序希望重置完成时才使用它。

**访问。** 学习者上下文：学习者:write。 管理上下文：不受支持。

**速率。** 每分钟10个请求。

**包含。** 不适用。

**参数。**

| 姓名 | 在 | 必填项 | 类型 | 描述 |
| --- | --- | --- | --- | --- |
| loId | 路径 | 是 | 字符串 | 课程或学习计划的公共ID，例如course：77341或learningProgram：9102 |
| loInstanceId | 路径 | 是 | 字符串 | 该课程或学习计划实例的公共ID。 从内容API文档获取 |

**规则。** loId和loInstanceId必须是同一类型。 仅支持自适应课程和自适应学习计划。 非自适应课程或学习计划会被HTTP 400和标题`An internal error occurred`拒绝。

**请求正文。** 无。 此操作仅使用路径。

**请求示例。**

```http
POST https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:<course-id>/instances/<instance-id>/refreshCompletion HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <learner-access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**响应。** API引用描述了200 OK响应，并在成功时显示空正文。

**API引用中列出的错误。** 所有返回400：ERROR_NOT_ENROLLED、ERROR_NOT_COMPLETED、ERROR_NOT_ELIGIBLE_FOR_ROLLBACK、ERROR_NOT_FOUND和ERROR_BAD_REQUEST。 这些名称源自API参考。 在响应中，被拒绝的请求可能会显示标题`An internal error occurred`，因此与HTTP状态以及您收到的`title`和`source.info`匹配，而不是与大写名称匹配。

**确认结果。** 通话后，在测试帐户中检查课程或学习计划的学习者完成状态。

**对此操作进行疑难解答。**

1. **ERROR_NOT_ENROLLED**（所有者：管理员）：确认学习者已注册此实例。 此操作不会注册学习者。
2. **ERROR_NOT_COMPLETED**（所有者：作者）：确认课程或学习计划的完成要求，并在再次致电之前确认学习者已符合要求。
3. **ERROR_NOT_ELIGIBLE_FOR_ROLLBACK** （所有者：管理员或作者）：实例策略不允许此刷新。 不要试图强迫它。 让所有者确认策略。
4. **ERROR_NOT_FOUND**（所有者：开发人员，然后作者）：检查两个ID，确认实例属于课程或学习计划，并确认实例处于活动状态。
5. **ERROR_BAD_REQUEST**（所有者：开发人员）：确认loId和loInstanceId属于同一类型，并且对象是自适应课程或自适应学习计划。
6. **401使用学习者令牌未授权**（所有者：集成管理员）：确认应用程序具有学习者:write。 仅具有学习者:read的令牌无法调用此操作。
7. **429个请求过多**（所有者：开发人员）：请稍等片刻，然后重试。 限制为每分钟10个请求。

## 端点5

**GET/公告**

**目的。** 列出分配给学习者的刊头公告，以便您的应用程序显示当前消息。

**访问。** 学习者上下文：学习者:read。 管理上下文：不受支持。

**速率。** 每分钟15个请求。

**包含。** 不支持。

**参数。**

| 姓名 | 必填项 | 类型 | 默认 | 允许的值 | 描述 |
| --- | --- | --- | --- | --- | --- |
| 页面[偏移] | 否 | 整数 | 0 | 整数，0或更大 | 要返回的第一条记录的位置 |
| 第[页限制] | 否 | 整数 | 10 | 最多10 | 每页的记录数 |
| 排序 | 否 | 字符串 | -liveDate | liveDate， -liveDate | 按实时日期排序。 liveDate为升序，-liveDate为降序 |

**请求示例。**

```http
GET https://learningmanager.adobe.com/primeapi/v2/announcements?page[offset]=0&page[limit]=10&sort=-liveDate HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**响应。** 数据阵列包含公告资源。 API引用未在此视图中列出公告属性名称，因此请映射测试响应中的字段。

**分页。** 通过将页面限制添加到偏移量来在结果中移动。 例如，请求限制为10的偏移0，然后请求限制为10的偏移10。

**对此操作进行疑难解答。**

1. **列表为空**（所有者：管理员）：请确认已将公告分配给学习者所属的组，并且已超过启用日期。
2. 对页[限制&#x200B;]&#x200B;**的** 400个错误的请求（所有者：开发人员）：使用10个或更少。
3. **400个错误的排序请求**（所有者：开发人员）：仅使用liveDate或 — liveDate，即API引用列出的值。
4. **在页面之间重复公告**（所有者：开发人员）：确认您的偏移每次都会增加到页面限制。

## 端点6

**GET/公告/{id}**

**目的。** 返回一个分配给学习者的公告。 学习者从列表中选择项目后，将其用于详细信息视图。

**访问。** 学习者上下文：学习者:read。 管理上下文：不受支持。

**速率。** 每分钟15个请求。

**包含。** 不支持。

**参数。**

| 姓名 | 在 | 必填项 | 类型 | 描述 |
| --- | --- | --- | --- | --- |
| ID | 路径 | 是 | 字符串 | 公告的ID，取自列表响应。 必须将公告分配给学习者 |

**请求示例。**

```http
GET https://learningmanager.adobe.com/primeapi/v2/announcements/<announcement-id> HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**响应。** 数据对象包含一个公告资源。 API引用未在此视图中列出公告属性名称。

**对此操作进行疑难解答。**

1. **400个错误的请求，代码为OBJECT_DOESNT_EXIST**（所有者：开发人员，然后管理员）：确认该ID来自同一学习者和地区的列表。 让管理员确认公告存在且已分配给学习者所在组。
2. **400个错误的请求，没有代码** （所有者：开发人员）：检查路径。 请勿添加API引用未列出的查询参数。
3. **401未经授权**（所有者：开发人员，然后集成管理员）：按照[终结点1](#endpoint-1)中的令牌和权限步骤进行操作。

## 端点7

**GET/数据**

**目的。** 为过滤器或选取器返回一个值列表，如技能名称、标签名称、城市名称或推荐标准。 每个请求返回一个列表。

**访问。** 学习者上下文：学习者:read。 管理上下文：不受支持。

**速率。** 每分钟12个请求。

**包含。** 不支持。

**参数。**

| 姓名 | 必填项 | 类型 | 默认 | 允许的值 | 描述 |
| --- | --- | --- | --- | --- | --- |
| filter.skillName | 否 | 布尔值 | 无 | true或false | 返回技能名称。 API引用将此列表限制为100个技能名称 |
| filter.enrolled.skillName | 否 | 布尔值 | 无 | true或false | 返回学习者注册的技能名称。 API引用将此列表限制为100个技能名称 |
| filter.tagName | 否 | 布尔值 | 无 | true或false | 返回标记名称 |
| filter.cityName | 否 | 布尔值 | 无 | true或false | 返回城市名 |
| filter.recommendationCriteria | 否 | 字符串 | 无 | 产品、角色、级别 | 返回所选类型的建议标准名称 |
| filter.showAllRecommendationCriteria | 否 | 布尔值 | false | true或false | 显示所有推荐标准，无论学习者是否可见。 只能将其与filter.recommendationCriteria一起使用 |

**规则。**

- 每个请求仅发送一个选择器。 对于布尔值选择器，请将其设置为`true`并省略其他选择器参数，而不是将其设置为`false`。 `filter.showAllRecommendationCriteria`是`filter.recommendationCriteria`的选项，而不是第二个选择器。
- 与另一个选择器组合的选定布尔值筛选器可以返回HTTP 400“不正确的筛选器”，包括设置为`false`的第二个布尔值选择器。 不要假定每对参数都被拒绝： `filter.tagName=false&filter.cityName=false`可以返回带有空`names`列表的HTTP 200。
- 对于单个布尔值选择器，请使用`true`获取其列表；`false`可以返回空列表。 不带查询字符串的请求可以返回带有“一般错误”的HTTP 400。 请检查您的输入。” 不相关的非空查询可以返回带有空列表的HTTP 200，因此无论是空响应还是HTTP 200都不能确定使用了支持的选择器。
- 当您发送其他筛选器时，filter.showAllRecommendationCriteria不起作用。

**请求示例。**

```http
GET https://learningmanager.adobe.com/primeapi/v2/data?filter.tagName=true HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**响应。**

```json
{
  "data": {
    "id": "<identifier-for-this-query>",
    "type": "data",
    "attributes": {
      "names": ["Example tag one", "Example tag two"]
    }
  }
}
```

**对此操作进行疑难解答。**

1. **400个“筛选器不正确”的错误请求** （所有者：开发人员）：删除所有其他选择器参数，包括设置为`false`的布尔值选择器。 发送一个受支持的选择器，例如`filter.tagName=true`，并检查确切的请求URL，然后再重试。
2. **400，带有“一般错误。 检查您的输入。” 在无查询请求** （所有者：开发人员）上：检查请求URL是否没有查询字符串。 添加一个受支持的选择器并单独发送。 不要将此错误泛化到所有无法识别的非空查询；这些查询可能会返回空HTTP 200响应。 管理员或作者配置未更改是修复缺少选择器的方法。
3. **对recommendationCriteria**&#x200B;的400个错误的请求（所有者：管理员）：确认为该帐户启用了推荐功能，并且开启了请求的条件类型。
4. 级别&#x200B;**的** 400个错误的请求（所有者：管理员）：确认已为帐户启用级别条件。
5. **空名称**（所有者：开发人员，然后管理员）：确认存在一个支持的选择器，并在适用的情况下其布尔值值为`true`。 然后要求管理员确认帐户中具有该选择器的数据，例如已发布的技能或标签。
6. **缺少预期的技能名称**（所有者：作者）：确认技能附加到学习者可以查看的已发布学习内容。

## 端点8

**GET/data/filters**

**目的。** 返回目录标签或结构化位置的筛选器值。 使用值来构建用于搜索的筛选器菜单。

**访问。** 学习者上下文：学习者:read。 管理上下文：不受支持。

**速率。** 每分钟15个请求。

**包含。** 不支持。

**参数。**

| 姓名 | 必填项 | 类型 | 允许的值 | 描述 |
| --- | --- | --- | --- | --- |
| 类型 | 是 | 字符串 | catalogLabel、structuredLocations | 要返回的筛选器类型 |
| 区域设置 | 否 | 字符串 | 您的帐户支持的区域设置代码 | 结构化位置名称的语言。 如果省略，则使用默认区域设置。 它不会更改目录标签结果 |

**规则。**

- catalogLabel返回学习者可看到的标签。 如果帐户不允许学习者查看目录标签，过滤器列表为空。
- structuredLocations需要帐户的结构化位置设置。 如果没有该属性，请求将返回400错误。

**请求示例。**

```http
GET https://learningmanager.adobe.com/primeapi/v2/data/filters?type=structuredLocations&locale=<locale-code> HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**响应。**

```json
{
  "data": {
    "id": "<identifier-for-this-response>",
    "type": "dataFilter",
    "attributes": {
      "filters": [
        {
          "id": "locationId",
          "name": "Locations",
          "value": [
            {
              "id": "<location-id>",
              "countryId": "<country-id>",
              "countryStateId": "<country-state-id>",
              "countryStateCityId": "<country-state-city-id>",
              "country": "<country-name>",
              "state": "<state-name>",
              "city": "<city-name>"
            }
          ]
        }
      ]
    }
  }
}
```

目录标签过滤器返回值中的单个文本值。 结构化位置筛选器返回值中的位置对象列表。 对于结构化位置，过滤器ID为locationId。 在搜索中将其用作filter.lo.locationId。 countryId、countryStateId和countryStateCityId字段在每个区域设置中均保持不变。 国家/地区、州和城市字段使用您请求的区域设置，如果省略区域设置，则使用默认区域设置。

**对此操作进行疑难解答。**

1. **类型**&#x200B;的400个错误请求（所有者：开发人员）：请完全按照写入方式使用catalogLabel或structuredLocations。
2. 对于structuredLocations **&#x200B;**&#x200B;400个错误的请求 （所有者：管理员）：请让管理员确认为该帐户启用了结构化位置。 本指南中的操作不会更改帐户设置。
3. catalogLabel **的**&#x200B;空筛选器（所有者：管理员）：确认目录标签存在，并且学习者在帐户设置中可见。
4. **位置名称未使用预期的语言**（所有者：开发人员，然后管理员）：测试其他区域设置代码。 确认位置名称能以该语言提供用于帐户。

## 端点9

**GET/search**

**目的。** 使用查询参数搜索已登录学习者的学习内容、技能、徽章、目录和标签。 可用于简单的搜索页面。 对于大型筛选器集，请使用[终结点10](#endpoint-10)。

**访问。** 学习者上下文：学习者:read。 管理上下文：不受支持。

**速率。** 此API引用显示每分钟10个请求。 将此视为信息标签。

**包含。** 支持。 搜索结果的唯一关系是`model`，因此每个包含路径都必须以`model`开头。 用逗号分隔多个路径。

**参数。** 对于数组参数，使用逗号分隔多个值。

| 姓名 | 必填项 | 类型 | 默认 | 允许的值或格式 | 描述 |
| --- | --- | --- | --- | --- | --- |
| 包括 | 否 | 字符串 | 无 | `model`，或以`model`开头的路径 | 将匹配的资源添加到包含的阵列。 不以`model`开头的值（如`course`）返回标题为`Model path doesn't exist`的HTTP 400 |
| 页面[光标] | 否 | 字符串 | 无 | 上一个下一个链接的光标 | 获取结果的下一页 |
| 第[页限制] | 否 | 整数 | 10 | 最多10 | 每页的记录数 |
| 查询 | 否 | 字符串 | 无 | 任何搜索文本 | 搜索文本 |
| filter.loType | 否 | 阵列 | 课程 | 课程，学习计划，工作辅助，认证，徽章，技能，目录，标签 | 要返回的结果类型 |
| filter.catalogIds | 否 | 阵列 | 无 | 目录ID | 将结果限制为列出的目录 |
| filter.learnerState | 否 | 阵列 | 无 | 已注册、已完成、已开始、未注册 | 要返回的学习者状态 |
| filter.snippetType | 否 | 阵列 | 无 | 以下一项或多项： catalogName、catalogDescription、courseName、courseDescription、courseOverview、courseTag、badgeName、skillName、skillDescription、moduleName、moduleDescription、lpOverview、jobAidName、jobAidDescription、jobAidTag、certificationName、certificationDescription、note、discussion、embedEmbedLpLpLpTag、embleEmbleEmbage、embedEmbed certificationTag、lpTag、recProductName、recRoleName、loMetadata | 要搜索的字段 |
| 排序 | 否 | 字符串 | 相关性 | 相关性、名称、-name、-date、评分、-rating、效果、dateCreated、-dateCreated | 排序顺序 |
| filter.skillName | 否 | 阵列 | 无 | 确切的技能名称 | 将结果限制为列出的技能 |
| filter.skill.level | 否 | 阵列 | 无 | 确切的技能级别名称 | 将结果限制到列出的技能级别 |
| filter.tagName | 否 | 阵列 | 无 | 确切的标签名称 | 将结果限制为列出的标签 |
| 语言 | 否 | 阵列 | 无 | 语言代码，如en、fr或ja | 要包含的语言 |
| filter.skill.type | 否 | 字符串 | 无 | 技能类型 | 将技能结果限制为一种技能类型 |
| filter.skill.external.all | 否 | 布尔值 | 无 | true或false | 如果此项为true，则包括所有外部技能 |
| filter.duration.range | 否 | 阵列 | 无 | 范围，例如0-200,300-1200 | 要包括的持续时间范围 |
| filter.loFormat | 否 | 阵列 | 无 | 活动、混合、教室、自学、虚拟教室 | 要包含的交付格式 |
| filter.ignoreHigherOrderLOEnrollment | 否 | 布尔值 | false | true或false | 如果此项为true，则在学习者注册时列出属于高阶学习对象的课程 |
| filter.ignoreEnhancedLP | 否 | 布尔值 | true | true或false | 如果为false，则包括增强学习计划 |
| filter.priceRange | 否 | 阵列 | 无 | 范围，例如0-200,300-1200 | 要包含的价格范围 |
| filter.cityName | 否 | 阵列 | 无 | 确切的城市名称 | 将结果限制在上市城市 |
| filter.lo.locationId | 否 | 阵列 | 无 | 具有一个、两个或三个级别的位置路径：国家/地区、国家和州，或者国家/地区、州和城市 | 按位置筛选学习对象。 从类型为structuredLocations的/data/filtersGET中获取ID。 用竖条字符分隔级别。 在URL中，将竖条编码为%7C |
| filter.declainedGroups | 否 | 阵列 | 无 | 公告组ID | 将结果限制为列出的组 |
| filter.price | 否 | 字符串 | 无 | 免费或付费 | 免费或付费学习对象 |
| matchType | 否 | 字符串 | 短语 | phrase_and_match， phrase， match， bool | 查询词的匹配方式。 当模式为advanceSearch时，只接受phrase_and_match |
| 模式 | 否 | 字符串 | classicSearch | advanceSearch、classicSearch | 搜索模式。 advanceSearch需要matchType=phrase_and_match。 使用默认matchType（短语），请求将返回HTTP 400并显示“高级搜索不支持短语匹配类型”消息。 另一个值返回标题为`Field Type incorrect`的HTTP 400 |
| autoCompleteMode | 否 | 布尔值 | true | true或false | 自动完成模式切换。 在advanceSearch模式下，服务始终将其设置为true |
| persistSearchHistory | 否 | 布尔值 | true | true或false | 保存查询，以便它可以提供搜索建议 |
| 词干 | 否 | 布尔值 | false | true或false | 匹配时使用词干 |
| highlightResults | 否 | 布尔值 | true | true或false | 高亮显示片段中匹配的文本 |
| sortLanguage | 否 | 阵列 | 无 | 最多4个语言代码 | 与名称排序一起使用的语言顺序 |
| filter.creationDate.range | 否 | 阵列 | 无 | 起始和结束范围为ISO 8601格式 | 创建日期范围 |
| filter.excludeAdaptiveLps | 否 | 布尔值 | 无 | true或false | 如果为true，则不包括自适应学习计划 |
| filter.alternateCompleteLo.mode | 否 | 字符串 | 无 | 并集，交集 | union包含具有正常结果的替代完成物料。 交叉点仅返回替代完成项 |
| filter.alternateCompleteLo.exclude | 否 | 字符串 | 无 | completed | 要从替代完成结果中排除的学习者状态 |

**请求示例。**

```http
GET https://learningmanager.adobe.com/primeapi/v2/search?query=data%20privacy&filter.loTypes=course,learningProgram&filter.learnerState=notenrolled&sort=name&page[limit]=10 HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**响应。**

```json
{
  "data": [
    {
      "id": "course:77341",
      "type": "searchResult",
      "attributes": {
        "modelType": "learningObject",
        "modelSubType": "course",
        "name": "Example course name",
        "description": "Example description",
        "state": "<state>",
        "snippets": []
      },
      "relationships": {
        "model": {
          "data": {"id": "course:77341", "type": "learningObject"}
        }
      }
    }
  ],
  "meta": {
    "formalCount": 1,
    "informalCount": 0
  },
  "links": {
    "self": "<current-request-link>",
    "next": "<next-link-with-page-cursor>"
  }
}
```

当服务返回元对象时，元对象包括formalCount和informalCount。 links对象包含自身，如果可能存在另一个页面，则包含下一个。 使用下一个链接中的page[光标]值加载下一页。 即使没有保留结果，整页也可以返回下一个链接，因此当页返回空数据列表或没有下一个链接时停止。

**对此操作进行疑难解答。**

1. **结果较少或没有结果**（所有者：作者）：确认内容已发布且学习者可见。 （所有者：管理员）：确认目录和学习者可见性设置。 （所有者：开发人员）：一次删除一个筛选器，以查找将结果范围太窄的筛选器。
2. 对值&#x200B;**（所有者：开发人员）的** 400个错误请求：完全按照写入的方式使用允许的值，包括大小写，如notenrolled。
3. **下一页将提前重复或停止**（所有者：开发人员）：使用最新的下一链接。 不要使用其他查询重复使用旧游标。
4. **包含不添加任何内容**（所有者：开发人员，然后管理员）：开始不包含，然后一次添加一个包含。 让管理员确认学习者可以看到相关资源。
5. 标题模型路径为&#x200B;**400不存在**（所有者：开发人员）：包含路径必须以`model`开头。 使用`include=model`，而不是类型名称，如`course`。
6. 模式为advanceSearch **时** 400 （所有者：开发人员）：使用`mode=advanceSearch`发送`matchType=phrase_and_match`。 在此模式下，默认匹配类型被拒绝。
7. **429请求过多**（所有者：开发人员）：请等待`Retry-After`值，然后重试。 API参考中显示的速率为每分钟10个请求，强制执行的限制可能会有所不同。

## 终结点10

**POST/search/query**

**目的。** 运行与[终结点9](#endpoint-9)相同的搜索，并在JSON正文中使用搜索文本和筛选器。 当您有多个筛选器值或要发送结构化筛选器列表时，请使用它。

**访问。** 学习者上下文：学习者:read。 管理上下文：不受支持。

**速率。** 每分钟20个请求。

**包含。** 支持。 在URL中设置包含。

**每个设置的位置。** 设置include、page[光标]、page[limit]以及仅在URL中排序。 此服务会将正文中这四种设置的任何值替换为URL值（或默认值），因此这些设置的正文值无效。 在正文中设置搜索文本和过滤器。

**URL参数。**

| 姓名 | 必填项 | 类型 | 默认 | 描述 |
| --- | --- | --- | --- | --- |
| 包括 | 否 | 字符串 | 无 | 逗号分隔相关模型 |
| 页面[光标] | 否 | 字符串 | 无 | 上一个下一个链接的光标 |
| 第[页限制] | 否 | 整数 | 10 | 每页的记录数。 最多10 |
| 排序 | 否 | 字符串 | 相关性 | 与GET搜索操作相同的允许值 |

**请求正文（准备粘贴）。** 主体是可选的。 这是一个扁平的JSON对象。 在发送请求之前替换示例值。

```json
{
  "query": "data privacy",
  "filter.loTypes": ["course", "learningProgram"],
  "filter.learnerState": ["notenrolled"],
  "filter.loFormat": ["Self Paced", "Virtual Classroom"],
  "language": ["en"],
  "matchType": "phrase_and_match",
  "highlightResults": true
}
```

**正文字段。** 正文包含搜索文本和过滤器。 将每个字段放在JSON对象的最上层，如示例所示。 不要将数据或属性对象中的字段换行，即使API引用中的searchQuery模型显示该结构也是如此。 字段名称与[终结点9](#endpoint-9)中的参数名称匹配，但上述四项仅URL设置除外。 API参考在正文模型中列出了建议、可用性和会话过滤器，但没有说明，因此本指南不会记录这些过滤器。 先测试您在测试帐户中使用的每个字段，然后再将其投入使用。

- 搜索文本：查询
- 类型和目录： filter.loTypes、filter.catalogIds
- 学习者状态：filter.learnerState
- 要搜索的字段： filter.snippetTypes
- 技能和标签：filter.skillName、filter.skill.level、filter.skill.type、filter.skill.external.all、filter.tagName
- 语言：语言、排序语言
- 持续时间和价格： filter.duration.range、filter.priceRange、filter.price
- 传递和注册： filter.loFormat， filter.ignoreHigherOrderLOEnrollment， filter.ignoreEnhancedLP， filter.excludeAdaptiveLps
- 位置和组： filter.cityName、filter.lo.locationId、filter.declainedGroups
- 创建日期： filter.creationDate.range
- 替代完成： filter.alternateCompleteLo.mode， filter.alternateCompleteLo.exclude
- 匹配和显示：matchType、词干、highlightResults、persistSearchHistory

**请求示例(URL)。**

```http
POST https://learningmanager.adobe.com/primeapi/v2/search/query?page[limit]=10&sort=name HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

然后发送上面显示的粘贴就绪正文。

**响应。** 响应与[终结点9](#endpoint-9)匹配：搜索结果的数据数组，其中具有元计数，当存在更多结果时具有下一个链接。

**确认结果。** 检查结果是否与您发送的查询和筛选相匹配。 在您的测试帐户中，将一个结果与学习者体验中的相同搜索进行比较。

**对此操作进行疑难解答。**

1. 正文值&#x200B;**（所有者：开发人员）的** 400个错误请求：检查filter.loTypes、filter.learnerState、filter.loFormat和matchType的允许值。 在再次发送请求之前更正值。
2. **正文中的页面大小或排序不适用**（所有者：开发人员）：将页面[限制]、页面[光标]、包含和排序移至URL。
3. **结果不反映您的筛选器**（所有者：开发人员）：确认正文是有效的JSON，字段名称与上面的列表相匹配，数组使用JSON数组语法。
4. **空结果**（所有者：作者，管理员）：遵循与[终结点9](#endpoint-9)相同的检查。
5. **429个请求过多**（所有者：开发人员）：请稍等片刻，然后重试。 限制为每分钟20个请求。

## 终结点11

**GET/search/suggestions**

**目的。** 返回搜索框的搜索建议。 使用learnerHistory可根据学习者自己的搜索提出建议，使用accountHistory可在整个帐户中进行热门搜索。

**访问。** 学习者上下文：学习者:read。 管理上下文：不受支持。

**速率。** 每分钟20个请求。

**包含。** 不支持。

**参数。**

| 姓名 | 必填项 | 类型 | 默认 | 允许的值 | 描述 |
| --- | --- | --- | --- | --- | --- |
| 限制 | 否 | 整数 | 10 | accountHistory最多为10。 API引用针对learnerHistory最多列出200个 | 要返回的建议数 |
| suggestionType | 否 | 字符串 | learnerHistory | learnerHistory、accountHistory | 建议来源 |
| 查询 | 否 | 字符串 | 无 | 任何搜索文本 | 要匹配的文本。 API引用表明此操作仅适用于accountHistory |
| 语言 | 否 | 阵列 | 无 | 语言代码，如en、fr或ja。 用逗号分隔多个值 | 要考虑的语言 |

**请求示例。**

```http
GET https://learningmanager.adobe.com/primeapi/v2/search/suggestions?suggestionType=accountHistory&query=data%20privacy&limit=10&language=en HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**响应。** 数据数组包含searchSuggestion资源。 API引用未列出其属性名称，因此请确认测试响应中的字段。

**对此操作进行疑难解答。**

1. **learnerHistory未返回任何建议** （所有者：开发人员）：请检查您的搜索调用是否保存了查询。 在[Endpoint 9](#endpoint-9)或[Endpoint 10](#endpoint-10)中，使用默认值persistSearchHistory=true。 然后选择一个已运行搜索的学习者进行测试。
2. **accountHistory未返回任何建议** （所有者：管理员）： accountHistory在帐户中使用热门搜索。 确认帐户具有搜索活动，然后尝试更短的查询。
3. 对限制&#x200B;**的** 400个错误的请求（所有者：开发人员）：对accountHistory使用10或更少。 请将200或更低值用于learnerHistory。
4. **查询文本无效** （所有者：开发人员）：通过查询发送suggestionType=accountHistory。 API引用表明查询仅适用于accountHistory。
5. **401未经授权**（所有者：开发人员，然后集成管理员）：按照[终结点1](#endpoint-1)中的令牌和权限步骤进行操作。
6. **429个请求过多**（所有者：开发人员）：请稍等片刻，然后重试。 限制为每分钟20个请求。 取消键入回弹，以便每个击键不发送请求。

## 端点12

**GET/social/search**

**目的。** 在社交学习板和帖子中搜索已登录的学习者。 可用于社区搜索页面。

**访问。** 学习者上下文：学习者:read。 管理上下文：不受支持。

**速率。** 每分钟15个请求。

**包含。** 支持。 用逗号分隔多个值。

**参数。**

| 姓名 | 必填项 | 类型 | 默认 | 允许的值 | 描述 |
| --- | --- | --- | --- | --- | --- |
| 包括 | 否 | 字符串 | 无 | 逗号分隔的模型名称 | 将相关资源添加到包含的阵列 |
| 页面[光标] | 否 | 字符串 | 无 | 上一个下一个链接的光标 | 获取结果的下一页 |
| 第[页限制] | 否 | 整数 | 10 | 最多10 | 每页的记录数 |
| 查询 | 否 | 字符串 | 无 | 任何搜索文本 | 搜索文本 |
| filter.socialType | 否 | 阵列 | 展示板 | 讨论区，帖子 | 社交结果的类型。 为每个请求发送一个值 |
| filter.snippetType | 否 | 阵列 | 无 | API引用未列出此操作的允许值 | 要搜索的字段 |
| 排序 | 否 | 字符串 | 相关性 | 相关性 | 仅提供相关性排序 |
| 语言 | 否 | 阵列 | 无 | 语言代码，如en | 要考虑的语言 |
| restrictedScopeWrite | 否 | 布尔值 | false | true或false | 将搜索应用于学习者具有“写入”权限的讨论区，如API参考中所述 |
| boardId | 否 | 字符串 | 无 | 讨论区ID | 将搜索限制在一个讨论区。 仅在filter.socialTypes发布时起作用 |

**请求示例。**

```http
GET https://learningmanager.adobe.com/primeapi/v2/social/search?query=onboarding&filter.socialTypes=post&boardId=<board-id>&page[limit]=10 HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**响应。** 结果使用searchResult类型，如[终结点9](#endpoint-9)。 API引用未说明社交结果包含哪些属性，因此请检查测试响应中的字段。

```json
{
  "data": [
    {
      "id": "<board-or-post-id>",
      "type": "searchResult",
      "attributes": {
        "modelType": "board",
        "name": "<board-name>"
      },
      "relationships": {
        "model": {
          "data": {"id": "<board-or-post-id>", "type": "board"}
        }
      }
    }
  ]
}
```

上述值是示例。

**对此操作进行疑难解答。**

1. **帖子未显示**（所有者：开发人员）：确认filter.socialTypes为帖子。 为每个请求发送一个filter.socialTypes值。
2. **boardId被忽略**（所有者：开发人员）： boardId仅在filter.socialTypes为post时有效。 在讨论区搜索中将其删除。
3. **讨论区或帖子缺失**（所有者：管理员）：请检查学习者是否有权在管理员设置中访问该讨论区。 此API引用不描述讨论区的访问规则。
4. **restrictedScopeWrite**&#x200B;出现意外结果（所有者：管理员）：确认学习者对哪些讨论区具有写入权限。 然后分别使用和不使用参数进行测试。
5. 有效查询的&#x200B;**结果为空**（所有者：开发人员，管理员）：请删除语言和片段筛选器，然后一次添加一个。 确认讨论区或帖子内容已发布，且学习者可看到。
6. **401未经授权**（所有者：开发人员，然后集成管理员）：按照[终结点1](#endpoint-1)中的令牌和权限步骤进行操作。
7. **429个请求过多**（所有者：开发人员）：请稍等片刻，然后重试。 限制为每分钟15个请求。

## 端点13

**GET/uploadInfo**

**目的。** 返回内容更新信息。 API引用不定义响应字段，因此请在构建响应字段之前在测试帐户中确认这些字段。

**访问。** 学习者上下文：学习者:read。 管理上下文：不受支持。

**速率。** 每分钟15个请求。

**包含。** 不支持。

**参数。** 无查询参数。

**请求示例。**

```http
GET https://learningmanager.adobe.com/primeapi/v2/uploadInfo HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**响应。** 响应是空对象或一组上载详细信息。 API引用不定义上传详细信息字段，因此不要对其进行硬编码。

**对此操作进行疑难解答。**

1. **返回了空对象**（所有者：开发人员）：空对象是API引用中的有效响应。 不要把它本身视为错误。 在依赖测试帐户之前，请确认测试帐户中的预期行为。
2. **401未经授权**（所有者：开发人员，然后集成管理员）：按照[终结点1](#endpoint-1)中的令牌和权限步骤进行操作。
3. **429个请求过多**（所有者：开发人员）：请稍等片刻，然后重试。 限制为每分钟15个请求。

## 端点14

**GET/uploadSignature**

**目的。** 为您发送的to_sign值返回签名。 当您的内容上传流程需要签名值时使用此选项。

**访问。** 学习者上下文：学习者:read。 管理上下文：不受支持。

**速率。** 每分钟15个请求。

**包含。** 不支持。

**参数。**

| 姓名 | 必填项 | 类型 | 允许的值 | 描述 |
| --- | --- | --- | --- | --- |
| to_sign | 是 | 字符串 | 任意字符串 | 要签名的to_sign值。 API引用未描述其格式 |
| 日期时间 | 是 | 字符串 | 任意字符串 | 请求的日期和时间值。 API引用未描述其格式 |

**请求示例。** 对两个值都进行URL编码。

```http
GET https://learningmanager.adobe.com/primeapi/v2/uploadSignature?to_sign=<url-encoded-to-sign-value>&datetime=<url-encoded-datetime-value> HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**响应。** 签名字段位于响应的顶层。 响应未包装在数据对象中。

```json
{
  "Signature": "<signature-value>"
}
```

**对此操作进行疑难解答。**

1. **400错误的请求**（所有者：开发人员）： to_sign和datetime都是必需的。 检查参数名称，并对这两个值进行URL编码。
2. 响应&#x200B;**中缺少**&#x200B;签名（所有者：开发人员）：确认响应是上面的签名对象，并且您正在调用uploadSignature路径而不是uploadInfo。
3. **使用签名后，上载被拒绝**（所有者：开发人员）： API引用未说明签名的有效期或上载目标如何检查签名。 请为每次上传尝试请求一个新签名，而不是重复使用旧签名。
4. **401未经授权**（所有者：开发人员，然后集成管理员）：按照[终结点1](#endpoint-1)中的令牌和权限步骤进行操作。
5. **429个请求过多**（所有者：开发人员）：请稍等片刻，然后重试。 限制为每分钟15个请求。

## 端点15

**GET/elthor/check**

**目的。** 检查是否支持某个版本的桌面应用程序(elthor)。 响应返回ok值true或false。

**访问。** 学习者上下文：不受支持。 管理上下文： admin:read。

**速率。** API引用未列出此操作的速率限制。

**包含。** 不支持。

**参数。**

| 姓名 | 必填项 | 类型 | 允许的值 | 描述 |
| --- | --- | --- | --- | --- |
| 版本 | 是 | 字符串 | 四个用句点分隔的整数，如1.0.1.325 | 要检查的桌面应用程序版本 |

**请求示例。** 此操作没有请求正文。

```http
GET https://learningmanager.adobe.com/primeapi/v2/elthor/check?version=1.0.1.325 HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <admin-access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**响应。** 响应是一个平面对象。 它没有包装在数据对象中。

```json
{
  "ok": true
}
```

**结果意味着什么。** API引用未定义ok值背后的规则。 不要将此结果用作唯一的版本检查。 在依赖之前，请与ALM联系人确认预期行为。

**对此操作进行疑难解答。**

1. **400错误的请求**（所有者：开发人员）：版本必须正好有四个用句点分隔的整数，如1.0.1.325。 删除字母、空格和前缀，例如v.
2. **对于您预期要传递的版本** （所有者：开发人员），ok为false：确认版本字符串与桌面应用程序报告的版本匹配。 然后，向您的ALM联系人确认预期行为，如上所述。
3. **401未经授权**（所有者：开发人员，然后集成管理员）：此操作需要具有管理员:read的管理员上下文令牌。 按照[终结点1](#endpoint-1)中的令牌和权限步骤进行操作。 作者无法授予此范围。

## 端点16

**GET/bulkimport/cansync**

**目的。** 检查批量导入运行现在是否可以接受内容或元数据文件。 在将文件复制到FTP文件夹之前，请调用此操作。 API引用说明仅在成功获得结果后复制这些文件。

**访问。** 学习者上下文：不受支持。 管理上下文： admin:write。 此操作使用GET请求，但需要admin:write作用域。

**速率。** API引用未列出此操作的速率限制。

**包含。** 不支持。

**参数。**

| 姓名 | 必填项 | 类型 | 允许的值 | 描述 |
| --- | --- | --- | --- | --- |
| migrationProjectId | 否 | 整数 | 您的迁移项目ID | 当帐户中启用了多个API迁移项目或您要以特定项目为目标时，需要使用此选项 |

**请求示例。** 此操作没有请求正文。

```http
GET https://learningmanager.adobe.com/primeapi/v2/bulkimport/cansync?migrationProjectId=<migration-project-id> HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <admin-access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**响应。** 结果带有结果代码，并且两个结果都使用[排除错误](#troubleshoot-errors)中描述的错误格式。

- **成功：** HTTP 200，代码为BULKIMPORT_CAN_SYNC_NOW。 仅在获得此结果后复制文件。
- **未就绪：**&#x200B;代码为BULKIMPORT_ERROR_CANNOT_SYNC的错误以及说明原因的详细消息。

阅读代码，而不仅仅是HTTP状态。 API引用将成功响应列为空对象，因此请使用代码区分结果。

**对此操作进行疑难解答。**

1. **返回BULKIMPORT_ERROR_CANNOT_SYNC** （所有者：开发人员）：请阅读详细信息以找出原因。 然后，请管理员确认帐户的批量导入设置正确无误（所有者：管理员）。 请在管理员确认后重试。
2. **已启用多个API迁移项目**（所有者：开发人员）：将migrationProjectId添加到请求。
3. **在成功结果**&#x200B;之前复制了文件（所有者：开发人员）：从FTP文件夹中删除复制的文件，再次调用此操作，然后仅在BULKIMPORT_CAN_SYNC_NOW之后复制文件。
4. **401未经授权**（所有者：开发人员，然后集成管理员）：令牌需要管理员:write范围。 学习者令牌不适用于此操作。 按照[终结点1](#endpoint-1)中的令牌和权限步骤进行操作。

## 端点17

**GET/bulkimport/runStatus**

**目的。** 返回批量导入运行的状态。 当作业具有错误文件时，响应将包含该作业的临时下载链接。

**访问。** 学习者上下文：不受支持。 管理上下文： admin:write。

**速率。** API引用未列出此操作的速率限制。

**包含。** 不支持。

**参数。**

| 姓名 | 必填项 | 类型 | 允许的值 | 描述 |
| --- | --- | --- | --- | --- |
| migrationProjectId | 是 | 整数 | 您的迁移项目ID | 拥有运行的API迁移项目 |
| sprintId | 是 | 整数 | 迁移项目的Sprint ID | 包含运行的冲刺 |
| sprintRunId | 是 | 整数 | 该Sprint的运行ID | 要检查的运行 |

**请求示例。** 此操作没有请求正文。

```http
GET https://learningmanager.adobe.com/primeapi/v2/bulkimport/runStatus?migrationProjectId=<migration-project-id>&sprintId=<sprint-id>&sprintRunId=<sprint-run-id> HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <admin-access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**响应。** 成功的响应的标题为MIGRATION_STATUS_RETRIEVED_SUCCESSFULLY和一个migrationStatusResponse对象。 API引用未定义migrationStatusResponse内的字段。

```json
{
  "status": "<status-value>",
  "title": "MIGRATION_STATUS_RETRIEVED_SUCCESSFULLY",
  "migrationStatusResponse": {
    "jobList": [
      {
        "errorCsvLink": "<temporary-download-link>",
        "errorLogLink": "<temporary-download-link>"
      }
    ]
  }
}
```

**下载链接。** errorCsvLink和errorLogLink值是临时链接。 它们将在生成响应后7天过期。 如果某个作业的链接字段缺失或为空，则响应没有该作业的下载链接。

**对此操作进行疑难解答。**

1. **400个错误的请求** （所有者：开发人员）：需要所有三个ID。 使用属于同一运行的迁移项目、Sprint和Sprint运行ID。
2. **下载链接已过期或访问被拒绝**（所有者：开发人员）：请再次调用此操作以获取新链接。 立即下载文件，因为链接将在7天后过期。
3. **没有作业的下载链接** （所有者：开发人员）：检查jobList条目中您期望的作业。 链接字段缺失或空表示响应没有该作业的链接。
4. **401未经授权**（所有者：开发人员，然后集成管理员）：令牌需要管理员:write范围。 按照[终结点1](#endpoint-1)中的令牌和权限步骤进行操作。

## 端点18

**POST/bulkimport/startrun**

**目的。** 启动批量导入运行。 典型的顺序是检查具有[终结点16](#endpoint-16)的文件，将文件复制到FTP文件夹，在此处开始运行，然后检查[终结点17](#endpoint-17)的进度。

**访问。** 学习者上下文：不受支持。 管理上下文： admin:write。

**速率。** API引用未列出此操作的速率限制。

**包含。** 不支持。

**参数。** 所有参数都是查询参数。 此操作没有请求正文。

| 姓名 | 必填项 | 类型 | 默认 | 允许的值 | 描述 |
| --- | --- | --- | --- | --- | --- |
| 锁定帐户 | 否 | 布尔值 | false | true或false | 设置为true可在运行开始时锁定帐户。 默认false不锁定帐户 |
| catalogid | 否 | 整数 | -1 | 目录ID | 此运行的目标目录。 API参考中列出了默认值–1 |
| migrationProjectId | 否 | 整数 | 无 | 您的迁移项目ID | 在帐户中启用多个API迁移项目时或要启动特定项目时需要 |

**请求示例。** 此操作没有请求正文。

```http
POST https://learningmanager.adobe.com/primeapi/v2/bulkimport/startrun?lockaccount=false&migrationProjectId=<migration-project-id> HTTP/1.1
Host: learningmanager.adobe.com
Authorization: Bearer <admin-access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**响应。** 成功的响应具有标题BULKIMPORT_RUN_INITIATED_SUCCESSFULLY和源对象。 migrationInfo对象包含运行详细信息。 API引用不定义其字段。

```json
{
  "status": "<status-value>",
  "title": "BULKIMPORT_RUN_INITIATED_SUCCESSFULLY",
  "source": {
    "info": "Success",
    "migrationInfo": {}
  }
}
```

**使用测试帐户。** 启动运行会更改内容。 将lockaccount设置为true还会在运行开始时锁定帐户。 首先在测试帐户中测试这两个设置。

**对此操作进行疑难解答。**

1. **运行未启动**（所有者：开发人员）：读取错误中的详细信息消息。 然后调用[终结点16](#endpoint-16)以确认文件可以同步，然后重试。
2. **已启用多个API迁移项目**（所有者：开发人员）：将migrationProjectId添加到请求。
3. **运行开始后帐户被锁定** (Owner： Admin)： lockaccount=true在运行开始后锁定帐户。 除非需要锁，否则请使用false。 在更改帐户之前，请管理员在管理员UI中确认帐户的锁定状态。
4. **看不到运行的进度**（所有者：开发人员）：使用Sprint和Sprint运行ID调用[Endpoint 17](#endpoint-17)以运行。 API引用未说明可在何处找到这些ID，因此请与您的管理员（所有者：管理员）确认。
5. **401未经授权**（所有者：开发人员，然后集成管理员）：令牌需要管理员:write范围。 按照[终结点1](#endpoint-1)中的令牌和权限步骤进行操作。

## 排除错误

每个错误响应都包含一个HTTP状态代码。 正文也可以包含错误名称、标题或详细消息。 正文格式可能因操作而异，因此请在更改请求之前阅读整个正文。

某些成功响应还返回结果代码，如[终结点16](#endpoint-16)、[终结点17](#endpoint-17)和[终结点18](#endpoint-18)中的批量导入结果。 随状态一起阅读代码。

### HTTP状态代码

| 状态 | 这意味着什么 | 从何处开始 | 所有者 |
| --- | --- | --- | --- |
| 200正常 | 请求成功。 某些操作还会在正文中返回结果标题或代码。 | 阅读标题或代码的正文。 | 开发人员 |
| 400错误的请求 | 缺少参数、路径值或正文值、无效或不允许。 某些操作还返回一个命名错误。 | 按照[针对任何400个错误的请求的步骤](#steps-for-any-400-bad-request)部分中有关400个错误的步骤进行操作。 | 当错误命名数据条件时，依次为“开发人员”、“作者”或“管理员” |
| 401未授权 | 令牌缺失、已过期或者与操作所需的角色或范围不匹配。 | 按照[步骤中任何401未经授权的](#steps-for-any-401-unauthorized)部分中有关401错误的步骤进行操作。 | 依次选择“开发人员”、“集成管理员”或“管理员” |
| 429请求过多 | 操作的请求超出API参考中的限制。 | 稍等，然后以较慢的速率重试。 | 开发人员 |
| 500及更高版本 | ALM无法完成请求。 | 请稍后重试。 如果错误仍然存在，请联系ALM支持并提供时间和端点。 | 开发人员，然后提供ALM支持 |

### 命名错误

在响应正文中查找名称。 操作故障排除步骤中列出了每个名称的所有者。

| 姓名 | 状态 | 显示位置 |
| --- | --- | --- |
| INCORRECT_FILTER | 400 | [终结点7](#endpoint-7) |
| OBJECT_DOESNT_EXIST | 400 | [终结点6](#endpoint-6) |
| ERROR_NOT_ENROLLED | 400 | [终结点4](#endpoint-4) |
| ERROR_NOT_COMPLETED | 400 | [终结点4](#endpoint-4) |
| ERROR_NOT_ELIGIBLE_FOR_ROLLBACK | 400 | [终结点4](#endpoint-4) |
| ERROR_NOT_FOUND | 400 | [终结点4](#endpoint-4) |
| ERROR_BAD_REQUEST | 400 | [终结点4](#endpoint-4) |
| BULKIMPORT_ERROR_CANNOT_SYNC | 错误响应 | [终结点16](#endpoint-16) |

成功结果也使用结果代码。 将这些代码视为成功，而非错误。

| 代码 | 显示位置 | 含义 |
| --- | --- | --- |
| BULKIMPORT_CAN_SYNC_NOW | [终结点16](#endpoint-16) | 检查通过，现在可以开始同步。 与HTTP 200一起返回。 |
| MIGRATION_STATUS_RETRIEVED_SUCCESSFULLY | [终结点17](#endpoint-17) | 已返回运行状态。 |
| BULKIMPORT_RUN_INITIATED_SUCCESSFULLY | [终结点18](#endpoint-18) | 运行已开始。 |

### 处理任何400个错误请求的步骤

1. 阅读响应正文中的错误名称或详细消息。 （所有者：开发人员）
2. 将该请求与该操作的“参数”表进行比较。 检查每个名称的拼写、所需值、允许值和每个值的类型。 （所有者：开发人员）
3. 检查路径值和ID。 确认每个ID的类型正确，对象存在，并且属于您登录到的帐户。 确认您致电该帐户的区域主机。 （所有者：开发人员）
4. 删除可选参数并再次调用该操作。 然后一次添加一个旧版本，以查找导致错误的原因。 （所有者：开发人员）
5. 如果错误命名了数据条件（如注册、完成或设置），请在管理员或作者UI中检查该条件。 使用操作步骤中列出的所有者。 格式或类型错误没有UI修复，因此请更正请求。 （所有者：管理员或作者）
6. 如果请求有效且错误仍然存在，请联系ALM支持。 包括时间、端点、参数名称和错误名称或详细消息。 删除令牌和个人数据。 （所有者：开发人员）

### 处理未经授权的401的步骤

1. 确认该请求包含带有持有者令牌的授权标头，并且该令牌尚未过期。 切勿将令牌粘贴到票证、文档或日志中。 （所有者：开发人员）
2. 确认区域主机。 针对每个请求，使用帐户的区域主机进行授权和。 （所有者：开发人员）
3. 确认角色上下文。 使用学习者令牌进行学习者操作，使用管理员令牌进行管理员操作，如每个部分中的访问行所示。 （所有者：开发人员）
4. 确认范围。 令牌必须包含操作所需的范围：学习者:read、学习者:write、管理员:read或管理员:write。 范围是OAuth授权，而不是帐户角色，因此作者无法添加它们。 让集成管理员确认授权。 请参阅[管理员、作者和集成设置依赖关系](#admin-author-and-integration-setup-dependencies)。 （所有者：集成管理员）
5. 确认用户的角色。 管理员操作需要具有管理员角色的用户。 作者无法覆盖权限。 让管理员确认管理员UI中的角色。 （所有者：管理员）
6. 通过位于Swagger API参考中的“选择角色和授权”或通过您的OAuth流程，使用正确的角色和范围再次授权。 然后再次调用该操作。 （所有者：开发人员）
7. 如果错误仍然存在，请联系ALM支持，并提供时间、端点和响应正文。 忽略令牌。 （所有者：开发人员，然后按ALM支持）

## 重要使用说明

- **更改数据之前先测试。** 将测试帐户用于更改数据或记录活动的操作，如`refreshCompletion`、`jobAidDownloaded`、`startrun`和任何管理员更改。
- **读取结果代码。** 批量导入操作可能会在正文中返回成功或错误。 阅读代码和HTTP状态。 请参阅[排除错误](#troubleshoot-errors)。
- **检查GET操作的范围。** 某些GET操作需要写入范围。 `GET /bulkimport/cansync`和`GET /bulkimport/runStatus`使用管理员:write。 检查每个部分的“Access（访问）”行。
- **以逗号分隔列表的形式发送多个值。** 例如：课程，learningProgram。 API引用不显示重复的参数格式，因此请在测试帐户中测试每个数组过滤器。
- **使用链接对象中的光标。** 光标可使您浏览一个结果集。 不要将它们存储为用于同步的检查点。 请参阅[惯例、分页、排序和限制](#conventions-pagination-sorting-and-limits)。
- **下载链接预计会过期。** `GET /bulkimport/runStatus`返回的下载链接将在生成响应7天后过期。
- **保持令牌私密。** 仅在授权标头中发送令牌。 将它们置于URL、日志、屏幕截图和支持票证之外。
- **遵守速率值。** 每个操作部分列出其每分钟请求数。 API引用未详细描述实施方式，因此请添加延迟并重试您的应用程序。
- **需要一些不同的响应形状。** 大多数响应使用JSON:API格式。 桌面应用程序检查、上传签名和批量导入操作返回更简单的对象，`GET /go`返回重定向。 每个部分都显示字段。
- **使用ISO 8601日期。** 日期过滤器和日期字段使用每个部分中显示的ISO 8601格式。
- **Protect学习者数据。** 某些结果包括个人数据，如电子邮件地址。 仅存储您的应用程序所需的内容。

## 构建常见工作流程

以下工作流程显示了各项操作如何相互配合。 首先在测试帐户中测试每个帐户。

### 学习者搜索页面

1. 调用`GET /search`以查询和筛选条件、页面限制以及页面所需的排序顺序。 如果您希望将相同的搜索发送为JSON正文，请使用`POST /search/query`。
2. 学习者键入时，使用键入的文本呼叫`GET /search/suggestions`。 使用limit参数控制建议的数量。
3. 显示第一页。 对于下一页，从links对象发送页面[光标]值。 当未返回下一个链接或数据列表为空时停止。
4. 学习者更改查询或过滤器时，可在没有光标的情况下重新开始。
5. 要恢复学习者的上次搜索，请在应用程序中存储查询和筛选值。 不要使用光标作为恢复点。

### 公告横幅

1. 呼叫`GET /announcements`，页数[限制]不大于10，排序设置为`-liveDate`，以便首先显示最新的公告。
2. 在您的横幅或面板中显示列表。 若要加载更多，请每次将页面[偏移]增加页面限制。
3. 当学习者选择某个项目时，使用列表响应中的ID调用`GET /announcements/{id}`。

### 完成刷新

1. 首先在课程或学习计划实例中注册学习者。 此操作不会注册学习者。
2. 使用具有学习者:write范围的学习者令牌调用`POST /learningObjects/{loId}/instances/{loInstanceId}/refreshCompletion`。
3. 成功响应的正文为空。 如果响应命名错误，请按照[终结点4](#endpoint-4)中的步骤操作。
4. 在测试帐户中检查学习者的完成状态。

### 工作辅助下载

1. 当学习者实际下载工作辅助时，请致电`POST /jobAid/{jobAidId}/jobAidDownloaded`进行下载。 对于没有开始下载的点击操作，不要调用此项。
2. 当ALM返回工作辅助ID时，使用包含jobAid前缀的工作辅助ID。
3. 释放更改之前，请在测试帐户中测试呼叫。

### 批量导入序列（管理员）

1. 使用具有管理员角色的用户和作用域为:write的令牌呼叫`GET /bulkimport/cansync`。 仅在结果代码为BULKIMPORT_CAN_SYNC_NOW时继续。
2. 在开始运行之前，按照导入过程描述准备并复制迁移文件。
3. 呼叫`POST /bulkimport/startrun`。 结果代码BULKIMPORT_RUN_INITIATED_SUCCESSFULLY表示运行已开始。
4. 呼叫`GET /bulkimport/runStatus`以检查进度。 读取每个响应中的状态，并在延迟后再次检查。
5. 如果响应包括错误文件链接，请在7天内下载这些链接。

### 桌面应用程序版本检查

1. 使用[Endpoint 15](#endpoint-15)描述的版本调用`GET /elthor/check`您的应用程序报告。
2. 阅读ok结果。 API引用不描述决策规则，因此请在您使用结果阻止学习者或显示提示之前通过ALM支持确认该规则。

## 解决问题并准备启动

上线前请使用此清单。 每个项目都会链接到解释它的部分。

- [ ]确认您的应用程序使用帐户的区域主机进行授权和每个请求。 请参阅[身份验证、区域和写入安全](#authentication-regions-and-write-safety)。
- [ ]为每个角色授权其操作所需的作用域。 请参阅[管理员、作者和集成设置依赖关系](#admin-author-and-integration-setup-dependencies)。
- [ ]测试测试帐户中使用的每个操作，包括[排除错误](#troubleshoot-errors)中的400和401案例。
- [ ]测试搜索筛选器、排序选项和使用测试学习者帐户进行分页。 确认未返回下一个链接时光标循环停止。
- [ ]测试公告列表和详细信息调用。 确认页数限制为10或更少。
- [ ]注册测试学习者，致电`refreshCompletion`并确认完成状态。
- [ ]首先在测试帐户中运行批量导入检查`GET /bulkimport/cansync`和`GET /bulkimport/runStatus`。 仅在获得管理员批准的情况下，才在生产中使用lockaccount=true。
- [ ]安全地存储令牌，并使其不显示在日志、URL和票证中。
- [ ]处理HTTP 429，延迟并重试。 将每个调用保留在其部分中的每分钟请求数值内。
- [ ]确认您使用的Swagger链接指向您的帐户使用的区域。

## 常见问题解答

**为什么我的请求正文中的页面限制不适用？**
URL值将替换正文中的页面[限制]、页面[光标]、包含和排序值。 如果URL不包括页面限制，则应用默认值：10表示页面限制，10表示排序相关性。 发送URL中的值。

**refreshCompletion是否注册学习者？**
数字 首先注册学习者。 当学习者未注册时，此操作返回ERROR_NOT_ENROLLED。

**为什么Cansync检查返回HTTP 200以确认成功？**
成功使用带有代码BULKIMPORT_CAN_SYNC_NOW的HTTP 200。 阅读代码以判断成功与失败。

**为何API引用显示空对象以便批量导入成功？**
引用将成功响应作为空对象列出。 正文中的结果代码仍显示结果。

**为什么我的runStatus下载链接停止工作？**
下载链接将在生成响应7天后过期。 再次调用`GET /bulkimport/runStatus`以获取新链接。

**作者是否可以调用管理操作？**
数字 管理员操作需要一个具有管理员角色的用户和一个具有管理员范围的令牌。 作者无法覆盖权限。

**为什么我的搜索会返回没有更多结果的页面上的下一个链接？**
即使没有结果，整页也可以包含下一个链接。 当响应没有下一个链接或数据列表为空时停止。

**为什么/go链接会要求学习者登录？**
学习者登录到打开链接的区域的ALM帐户。 如果该链接在其他区域主机上打开，请将该主机用于学习者帐户。

**为什么桌面应用程序检查与我的预期不匹配？**
API引用不描述决策规则。 在依赖该规则之前，请与ALM支持人员确认该规则。

## 其他资源

- Swagger API参考，美国： [learningmanager.adobe.com](https://learningmanager.adobe.com/docs/primeapi/v2/)
- Swagger API引用，EU： [learningmanagereu.adobe.com](https://learningmanagereu.adobe.com/docs/primeapi/v2/)
- Swagger API参考，亚太地区： [learningmanagerapac.adobe.com](https://learningmanagerapac.adobe.com/docs/primeapi/v2/)
- Swagger API引用，法国： [learningmanagerfr.adobe.com](https://learningmanagerfr.adobe.com/docs/primeapi/v2/)
- [Learning Manager开发人员手册](https://experienceleague.adobe.com/zh-hans/docs/learning-manager/using/integration/developer-manual)
- 相关指南：ALM Badge API开发人员指南、ALM Catalog API开发人员指南和ALM User API开发人员指南。
