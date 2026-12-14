---
title: Adobe Learning Manager技能API — 开发人员指南
description: 在应用程序中阅读技能定义和级别、跟踪学习者技能进度并管理学习者技能兴趣。
product: Adobe Learning Manager
api_version: primeapi/v2
api_tag: skill
endpoint_count: 8
http_methods:
  - GET
  - POST
  - DELETE
source-git-commit: ec9f7b8592f2b85937b45ed504c2c1465c9f8977
workflow-type: tm+mt
source-wordcount: '10727'
ht-degree: 1%
---

# Adobe Learning Manager技能API — 开发人员指南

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

将Adobe Learning Manager技能引入您自己的应用程序。 使用技能API，您可以显示公司定义的技能、显示每个学习者技能级别的进度，并允许学习者记录想要发展的技能，以便您的体验可以推荐相关的学习。

本指南介绍了API参考的&#x200B;**技能**&#x200B;组中适用于学习者和管理员访问权限的八项操作。 对于每项操作，您都可以找到权限、参数、请求和响应示例、可以向`include`请求的相关信息、设置要求以及故障排除步骤。

**开始之前：**&#x200B;注册您的应用程序并获取具有所需权限的访问令牌。 在测试帐户中添加或删除技能兴趣的请求，然后再用于学习者数据。

[打开您的帐户区域的Swagger API引用](#test-in-the-swagger-api-reference)。

## 目录

1. [范围和资源图](#scope-and-resource-map)
2. [快速参考和角色列表](#quick-reference-and-role-matrix)
3. [管理员、作者和集成设置依赖项](#admin-author-and-integration-setup-dependencies)
4. [身份验证、区域、隐私和写入安全](#authentication-regions-privacy-and-write-safety)
5. [惯例、标识符、分页和限制](#conventions-identifiers-pagination-and-limits)
6. [资源字段和关系引用](#resource-field-and-relationship-reference)
7. [端点1：GET/技能](#endpoint-1)
8. [终结点2： /skills/{id}GET](#endpoint-2)
9. [端点3：GET/skillInterest/search](#endpoint-3)
10. [终结点4：GET/users/{userId}/skillInterests](#endpoint-4)
11. [终结点5：POST/users/{userId}/skillInterest/{id}](#endpoint-5)
12. [终结点6：DELETE/users/{userId}/skillInterest/{id}](#endpoint-6)
13. [终结点7：GET/users/{userId}/userSkills](#endpoint-7)
14. [终结点8：GET/users/{userId}/userSkills/{id}](#endpoint-8)
15. [排除错误](#troubleshoot-errors)
16. [重要使用说明](#important-usage-notes)
17. [构建常见工作流程](#build-common-workflows)
18. [解决问题并准备启动](#resolve-issues-and-prepare-for-launch)
19. [常见问题解答](#faq)
20. [其他资源](#additional-resources)

有关准确的JSON密钥和相关信息的分步扩展，请参阅[使用include检索相关信息](#use-include-to-retrieve-related-information)。

## 范围和资源图

API引用中的&#x200B;**技能**&#x200B;组汇集了三种信息。 在应用程序中将它们分开，因为每个都会回答不同的问题。

| 面积 | 操作 | 问它答案 |
| --- | --- | --- |
| 技能定义 | `GET /skills`, `GET /skills/{id}` | 公司定义了哪些技能和级别，每个级别需要什么？ |
| 技能兴趣 | `GET /skillInterest/search`、`GET /users/{userId}/skillInterests`、`POST`和`DELETE /users/{userId}/skillInterest/{id}` | 学习者想要培养哪些技能？ |
| 用户技能 | `GET /users/{userId}/userSkills`, `GET /users/{userId}/userSkills/{id}` | 学习者达到技能水平的进度如何，以及达到的水平如何？ |

### 重要术语

- **技能(`skill`)**：管理员创建的技能定义，例如“数据可视化”。 它具有名称、可选说明、状态以及一个或多个级别。 技能定义不会记录任何学习者的进度。
- **技能级别(`skillLevel`)**：技能的一个级别，包括名称、级别编号、习得该技能所需的积分(`maxCredits`)和可选徽章。 在“管理员”应用程序中，一项技能最多可以有三个级别。
- **用户技能(`userSkill`)**：学习者一个技能级别的记录。 它显示学习者获得的积分(`pointsEarned`)、记录创建时间以及达到级别的时间。 学习者会通过其注册的学习或管理员分配的技能与技能相关联。
- **技能兴趣(`userSkillInterest`)**：学习者表示要开发的技能。 感兴趣内容不授予积分、不为学习者注册任何内容，也不表明其已习得技能。
- **管理员定义的技能(`ADMIN_DEFINED`)**：在Adobe Learning Manager帐户中定义的技能，包括从内容提供商导入到帐户技能列表的技能。
- **业界公认的技能(`INDUSTRY_ALIGNED`)**：Adobe Learning Manager用于技能兴趣和推荐的行业技能列表中的技能。 它不是帐户技能定义的一部分，因此它从未出现在`GET /skills`中。 您必须先为帐户启用业界公认的技能，然后才能使用它们。
- **积分**：学习者通过完成映射到技能级别的学习而获得的技能积分。 技能积分不是游戏点数。

## 快速参考和角色列表

所有路径相对于区域主机，后跟&#x200B;**/primeapi/v2**。 路径和参数名称区分大小写。 “未发布”表示API引用未列出该角色的速率。 这并不意味着操作是无限的。

| # | 操作 | 学习者上下文 | 管理上下文 | 学习者比率 | 主要限制 |
| --- | --- | --- | --- | --- | --- |
| 1 | `GET /skills` | 学习者:read | 管理员:read | 50转/分钟 | 返回定义，而非学习者的技能 |
| 2 | `GET /skills/{id}` | 学习者:read | 管理员:read | 20转/分钟 | 技能必须存在于帐户中且至少有一个级别 |
| 3 | `GET /skillInterest/search` | 学习者:read | 管理员:read | 15转/分钟 | 所需兴趣类型；仅活动技能；光标分页 |
| 4 | `GET /users/{userId}/skillInterests` | 学习者:read | 管理员:read | 15转/分钟 | 所需的兴趣类型；学习者只能阅读自己的兴趣类型 |
| 5 | `POST /users/{userId}/skillInterest/{id}` | 学习者:write | 管理员:write | 15转/分钟 | 仅查询参数，无正文；学习者只能添加自己的参数 |
| 6 | `DELETE /users/{userId}/skillInterest/{id}` | 学习者:write | 管理员:write | 15转/分钟 | 仅查询参数，无正文；使用读取确认结果 |
| 7 | `GET /users/{userId}/userSkills` | 学习者:read | 管理员:read | 20转/分钟 | 学习者只能阅读自己的代码；ID必须属于路径用户 |
| 8 | `GET /users/{userId}/userSkills/{id}` | 学习者:read | 管理员:read | 15转/分钟 | 用户技能ID必须属于路径用户 |

API引用仅发布学习者费率。 没有为这些操作发布管理员费率。 帐户、应用程序和网关限制仍然适用。

### 非明显的授权规则

- **每个操作都会列出这两个角色，但管理员角色不是学习者角色的超集。** 将分别检查每个角色。 学习者令牌无法使用管理员权限调用操作，并且管理员令牌不会解锁仅学习者行为。
- 对于技能兴趣和用户技能，**学习者呼叫仅供自助**。 路径中的`userId`必须是登录学习者自己的用户ID。 使用`GET /user`查找它。
- **管理员调用可以针对帐户**&#x200B;中的任何用户，但您传递的记录ID仍必须属于路径中的用户。
- `GET /skills`上的&#x200B;**`filter.excludeSkillInterest`始终使用调用方自己的兴趣。** 使用管理员令牌时，它是指管理员的利益，而不是您正在处理的学习者的利益。
- **作用域是授予您的应用程序的OAuth权限，而不是帐户角色。** 在管理员应用程序中拥有管理员角色的人仍需要具有管理员范围的访问令牌以进行管理员呼叫。

## 管理员、作者和集成设置依赖项

### 技能设置

1. **管理员：**&#x200B;在管理员应用中，选择左侧窗格中的&#x200B;**技能**。 使用&#x200B;**添加>添加技能**&#x200B;创建每项技能，为其指定名称和描述，最多添加三个级别，为每个级别设置积分，并根据需要为每个级别选择徽章。 这些API不会返回没有级别的技能。
2. **管理员：**&#x200B;使用“技能”页面上的&#x200B;**活动**&#x200B;和&#x200B;**已弃用**&#x200B;选项卡来管理技能生命周期。 在重新发布技能之前，无法将其与新课程或工作辅助相关联，也无法将其分配给学习者。 现有关联不受影响。 只能删除未关联学习者、课程或工作辅助的已弃用技能。
3. **作者：**&#x200B;为课程和其他学习对象分配技能级别和积分。 在课程中，使用&#x200B;**设置>课程技能**。 学习者在完成与技能级别对应的学习时，可以获得技能积分。
4. **管理员：** （可选）从“技能”页面中直接将技能分配给学习者或用户组。
5. **管理员：**&#x200B;如果从内容提供商导入技能（**设置>常规>技能导入**），则导入的技能将添加到帐户管理员定义的技能中。 他们不是业界公认的技能。
6. **管理员：**&#x200B;在应用程序提供`INDUSTRY_ALIGNED`兴趣类型之前，确认是否为该帐户启用了业界公认的技能。 如果您不确定，请联系您的Adobe Learning Manager支持代表。
7. **集成管理员：**&#x200B;仅使用所需的范围注册应用程序：学习者:read和学习者:write可获得面向学习者的体验，管理员:read和管理员:write可获得受信任的管理后端。

### 配置到API的依赖关系映射

| 所有者/设置 | API影响 | 集成规则 |
| --- | --- | --- |
| 管理员：技能和级别 | 在`/skills`中显示哪些技能、级别、积分和徽章 | 从API中读取定义，而不是对其进行硬编码；不会返回没有级别的技能 |
| 管理员：活动/已停用状态 | `GET /skills`将返回已弃用的技能，除非您发送`filter.activeSkillsOnly=true` | 向学习者提供选项时，筛选为现用技能 |
| 管理员：级别徽章 | `skillLevel.relationships.badge`和学习者的收入`userBadge` | 已配置的徽章不是已获得的奖励 |
| 作者：课程技能和积分 | 学习者赚取`userSkill.pointsEarned`的积分 | 当学习者未达到级别时，请作者检查积分 |
| 管理员：向学习者分配的技能 | 学习者拥有哪些`userSkill`记录 | 在获得任何积分之前，用户技能可以存在 |
| 管理员：业界公认的技能支持 | `INDUSTRY_ALIGNED`请求是否成功 | 禁用后，每个`INDUSTRY_ALIGNED`请求都会返回错误，包括读取 |
| 管理员：从内容提供商导入技能 | 导入的技能的行为与管理员定义的技能相同 | 使用`ADMIN_DEFINED`学习这些技能 |
| 集成管理员：应用程序范围 | 令牌可以调用哪个角色的操作 | 仅请求应用程序所需的范围 |

### UI与API边界

这些API会读取技能定义和学习者技能记录，并管理技能兴趣。 他们不会创建、编辑、弃用或删除技能，不会更改级别或积分，也不会将技能分配给学习者或授予积分。 使用管理员应用程序和作者应用程序处理这些任务。

## 身份验证、区域、隐私和写入安全

本指南中的每个操作都使用OAuth持有者令牌。 读取操作需要学习者:read或管理员:read，兴趣添加和删除操作需要学习者:write或管理员:write，如每个端点所示。 您在API参考中选择的角色将更改显示的操作和说明；它不会更改现有令牌的权限。

### Swagger API参考中的测试

打开托管Adobe Learning Manager帐户的地区的参考。 使用同一区域主机进行授权并处理API请求。 如果不确定要使用哪个区域，请让您的管理员确认您帐户的登录区域。

| 帐户区域 | Swagger API参考 | API主机 |
| --- | --- | --- |
| 美国 | [打开美国Swagger API引用](https://learningmanager.adobe.com/docs/primeapi/v2/) | `https://learningmanager.adobe.com` |
| 欧盟 | [打开EU Swagger API引用](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | `https://learningmanagereu.adobe.com` |
| 亚太地区 | [打开APAC Swagger API引用](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | `https://learningmanagerapac.adobe.com` |
| 法国 | [打开France Swagger API引用](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | `https://learningmanagerfr.adobe.com` |

技能操作、参数和模型在所有三个区域中都是相同的。

1. 在&#x200B;**选择角色**&#x200B;中，根据为终结点指定的选择&#x200B;**学习者**&#x200B;或&#x200B;**管理员**。 选择&#x200B;**授权**&#x200B;并登录到匹配的帐户。 在API引用中选择一个角色将更改显示的端点；它不会向您的应用程序授予附加权限。
2. 展开&#x200B;**技能**&#x200B;并打开要测试的终结点。 输入所需的路径和查询值。 所有技能操作都不接受JSON请求正文。
3. 选择&#x200B;**试用！** 发送请求。 在同一页面上检查&#x200B;**请求URL**、生成的&#x200B;**卷边**&#x200B;值以及响应状态和正文。 确认请求URL使用您帐户的地区主机。
4. 在共享访问令牌和个人数据之前，请将其从请求URL、滚动值或响应中删除。

**重要提示：**&#x200B;使用测试帐户和测试学习者进行POST和DELETE操作。 **试用！** 发送真实请求并更改学习者的技能兴趣。

### 标头

```http
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

此组中的任何操作都不会发送请求正文，因此您不需要`Content-Type`标头。

### 隐私和最低权限

- 对已登录学习者使用学习者令牌，并单独保留每个学习者的访问权限。 请勿使用一个共享的学习者令牌为他人提供数据。
- 将管理员令牌保留在受信任的后端。 不要公开接受任何用户ID并将其转发给管理员令牌的端点。
- 学习者的技能、进度和兴趣都是个人信息。 仅向学习者和您组织授权的人显示这些日志，并将日志保留在最小限度。
- 错误响应可包含`source.debugInfo`中的请求URL。 在共享诊断之前，请删除用户ID和令牌。

### 安全处理更改

添加或删除技能兴趣会更改学习者的个人资料，并可以更改其推荐。

- 两个请求都没有防止重复密钥。 将同一兴趣添加两次会返回错误（“已为用户添加此技能兴趣”），删除不存在的兴趣也会返回错误。
- 在超时或结果不明确后，请先用`GET /users/{userId}/skillInterests`阅读学习者的兴趣，然后再发送更改。
- 成功的DELETE返回带有空正文的HTTP 200，但是该响应本身不能证明兴趣已被删除。 请始终通过读取确认结果。
- HTTP 400响应描述请求或数据的问题。 请在再次发送请求之前更正它。

## 惯例、标识符、分页和限制

### 标识符和资源信封

完全按照API返回字符串的方式使用字符串ID。 技能资源使用以下ID表单：

| 资源 | ID表单 | 示例 |
| --- | --- | --- |
| `skill` （管理员定义） | 数字字符串 | `"41002"` |
| `skill` （与业界一致，关系内部） | `external:`后跟一个数字 | `"external:903417"` |
| `skillLevel` | 技能ID和级别，加上下划线 | `"41002_1"` |
| `userSkill` | 用户ID、技能ID和级别，用下划线连接 | `"10234567_41002_1"` |
| `userSkillInterest` | 技能的ID，不带前缀 | `"41002"`或`"903417"` |
| `skillInterestSearchResult` | 搜索返回的技能ID | `"41002"` |
| `learningObject` （在用户 — 技能关系中） | 键入前缀和数字 | `"course:5503321"`, `"learningProgram:88012"` |

从响应中复制ID，而不是构建它们。 特别是，用于添加或删除兴趣的路径`{id}`是裸技能号。 请勿添加`external:`前缀；该API会为业界公认的技能添加该前缀。

典型的单一资源响应如下所示：

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/skills/41002"
  },
  "data": {
    "id": "41002",
    "type": "skill",
    "attributes": {
      "name": "Data Visualization",
      "description": "Present data clearly with charts and dashboards.",
      "state": "Active"
    },
    "relationships": {
      "levels": {
        "data": [
          {"id": "41002_1", "type": "skillLevel"},
          {"id": "41002_2", "type": "skillLevel"}
        ]
      }
    }
  }
}
```

列表响应返回`data`作为数组。 没有值的属性会从响应中排除，而不是返回为`null`，因此将每个属性视为可选。

### 请求正文

8个操作中均不接受JSON请求正文。

| 操作 | 请求格式 | 重要规则 |
| --- | --- | --- |
| `POST /users/{userId}/skillInterest/{id}` | 路径值和一个查询参数； **无正文** | 需要`filter.skillInterestTypes` |
| `DELETE /users/{userId}/skillInterest/{id}` | 路径值和一个查询参数； **无正文** | 需要`filter.skillInterestTypes` |
| 所有GET操作 | 路径值和查询参数； **无正文** | 不要将查询参数移动到正文中 |

### 分页

| 列表 | 继续 | 默认排序 | 备注 |
| --- | --- | --- | --- |
| `GET /skills` | `page[offset]`和`page[limit]` | `name` | `ids`返回请求的技能而不进行分页 |
| `GET /skillInterest/search` | `page[cursor]`和`page[limit]` | 由搜索服务设置（无`sort`参数） | 从`links.next`传递回光标 |
| `GET /users/{userId}/skillInterests` | `page[offset]`和`page[limit]` | `dateCreated` | 所需利息类型 |
| `GET /users/{userId}/userSkills` | `page[offset]`和`page[limit]` | `dateAchieved` | `ids`返回请求的记录，但不进行分页 |

该组中的每个列表中的学习者和管理员令牌的分页方案相同。

- **偏移量列表：**&#x200B;在存在`links.next`时跟随。 每当页面已满时返回`next`链接，因此当总计是页面大小的精确倍数时，最后的`next`链接将返回空页面。 将空的`data`数组视为结尾。 发送`ids`时，未返回`next`链接。
- **光标列表（搜索）：**&#x200B;跟随`links.next`或传递回其`page[cursor]`值，但保持不变。 光标不透明；不要构建或编辑它。
- 在阅读其余页面时保持相同的过滤器、排序、包含路径和页面大小，如果更改任何页面，则从第一页重新开始。
- **光标或偏移不是已保存的同步位置。** 为每个计划运行启动刷新序列，按资源类型和ID删除重复项，并且不假定更改列表只返回一次每个记录。 如果两次返回相同的游标或`next`链接，则停止。

### 页面限制、批限制和比率单位

- API引用声明`page[limit]`的默认值和最大值为10。 使用`page[limit]=10`作为标准页面大小。
- 如果未使用`include`，此组中的偏移列表还接受每页最多100条记录。 与`include`的任何请求仅限于10个。 较大的值返回`PAGE_LIMIT_OVER_MAX`（“超过页面限制”）。 对于搜索操作，请保留为10，因为尚未确认较大的页面。
- `page[offset]`和`page[limit]`不得为负数。 没有为这些列表发布固定的偏移上限，但保持扫描有界。
- `ids`在`GET /skills`和`GET /users/{userId}/userSkills`上最多接受10个逗号分隔的值。 重复值再次计数。 较大的批处理返回“一次可以传递的最大ID数为10”。 较大的页面大小不会提高此限制。
- 每个`include`路径最多可以有7个点分隔段。
- `GET /users/{userId}/userSkills`上的`restrictPageLimitIncludes`无效。 保持未设置状态。
- 允许的值区分大小写。 `ADMIN_DEFINED`个工作；`admin_defined`被拒绝。

每个端点部分都会列出其学习者比率。 **rpm**&#x200B;表示每分钟请求数。 没有已发布的管理员费率并不意味着无限制使用。 返回时遵循`Retry-After`，减少并发，并使用限制回退进行限制。

### 包括相关信息

在`include`中使用关系名称。 技能具有`levels`；技能级别具有`skill`和`badge`；用户技能具有`skill`、`skillLevel`、`learningObject`、`learnerBadge`和`user`；技能兴趣具有`skill`、`user`和`userSkills`。

```text
/skills/41002?include=levels
/skills?page[limit]=10&include=levels,levels.badge
/users/10234567/userSkills?page[limit]=10&include=skill,skillLevel
/users/10234567/skillInterests?filter.skillInterestTypes=ADMIN_DEFINED&page[limit]=10&include=skill,userSkills
```

每行仅显示更改的URL。 每个请求仍需要授权标头和正确的学习者或管理员上下文。

### 使用include来检索相关信息

**注意：**&#x200B;示例使用示例ID和缩短的响应。 将ID替换为帐户中的值。 您收到的字段和相关信息取决于呼叫者的权限和帐户设置。

#### 添加包含之前要读取的JSON键

| 问题 | 单一资源响应 | 列表响应 |
| --- | --- | --- |
| 主要资源在哪里？ | **数据** | **data[]**； data[0]中的每个条目只是一个示例，而不是整个结果 |
| 这是什么资源？ | **data.type** | **数据[索引].类型** |
| 它的ID在哪里？ | **data.id** | **数据[索引].id** |
| 普通字段值在哪里？ | **data.attribute** | **数据[索引].属性** |
| 关系之间的联系在哪里？ | `data.relationships.<relationship>.data` | `data[index].relationships.<relationship>.data` |
| 完全相关的资源在哪里？ | 顶级&#x200B;**已包含[]** | 相同的顶级&#x200B;**包含[]**，由所有主要记录共享 |
| 下一页在哪里？ | 不适用 | **links.next**（如果存在） |

关系的`data`可以是一个`{type, id}`对象、此类对象的数组或缺少此类对象。 链接对象不是完全相关的资源。 若要读取相关资源的字段，请在`included`中查找其&#x200B;**类型和ID均与**&#x200B;链接匹配的条目，然后读取其`attributes`。 不依赖`included`中条目的位置。

#### 从干净的电话开始，然后有意扩展

1. 在不包含&#x200B;**的情况下调用终结点**，并确认角色、主要`data.type`、所需的属性以及返回的关系链接。
2. 检查终结点的参数表，以确认它接受您角色的`include`。
3. 添加&#x200B;**一个**&#x200B;关系名称，例如`include=levels`某项技能。 保留现有过滤器、排序和页面大小。 在URL没有查询字符串时使用`?include=`，在URL已有查询字符串时使用`&include=`。
4. 读取主资源上的`relationships.<name>.data`，通过&#x200B;**(type， id)**&#x200B;将每个链接与`included`匹配，并读取匹配资源的`attributes`。
5. 若要更进一步，请查看匹配的资源自己的关系，并用点和&#x200B;**下一个关系名称**&#x200B;扩展路径，例如`levels.badge`。 仅使用关系名称，从不使用类型、ID或属性名称。
6. 仅对所需信息重复此步骤。 每条路径最多可以有七段。

响应保持&#x200B;**平坦**：较深的路径会向同一顶级`included`数组添加更多条目。 技能级别不会嵌套在其技能中。

#### 路径语法：仅关系名称

| 包含值 | 含义 |
| --- | --- |
| **级别** | 返回技能的技能级别 |
| **levels，levels.badge** | 返回级别以及为每个级别配置的徽章 |
| **技能，技能级别** | 用户技能中的两个兄弟关系 |
| **skillLevel.badge** | 根据用户技能，依次遵循级别和级别配置的徽章 |
| **learnerBadge.badge** | 在用户技能中，遵循学习者的已获得徽章，然后遵循其徽章定义 |
| **userSkills.skillLevel** | 从技能兴趣中，关注学习者的用户技能，然后关注每个级别 |
| **data.relationship.levels** | 错误：响应键不包括段 |
| **levels.attributes.maxCredits** | 错误： `maxCredits`是在解析级别后要读取的属性 |
| **技能等级** | 错误：技能上的关系名为`levels` |

逗号表示“Also include this separate path”（也包括此分隔路径）。 点表示“继续这种关系”。

#### 包括支持所有8种技能操作

| # | 操作 | 包含接受的对象 | 第一次和更深度的扩张 | 用于检查的JSON链接 |
| --- | --- | --- | --- | --- |
| 1 | GET/技能 | 学习者和管理员 | `levels`；然后`levels.badge` | data[].relationship.levels.data[] |
| 2 | /skills/{id}GET | 学习者和管理员 | `levels`；然后`levels.badge` | data.relationship.levels.data[] |
| 3 | GET/skillInterest/search | 未接受任一角色 | 不包括；每个结果只包含`id`、`type`和`name` | data[].attributes.name |
| 4 | GET/users/{userId}/skillInterests | 学习者（自己）和管理员 | `skill`，`userSkills`；然后`userSkills.skillLevel`，`skill.levels` | data[].relationship.skill.data和userSkills.data[] |
| 5 | POST/users/{userId}/skillInterest/{id} | 未接受 | 不包括；成功响应为空 | 使用操作4读取结果 |
| 6 | DELETE/users/{userId}/skillInterest/{id} | 未接受 | 不包括；成功响应为空 | 使用操作4读取结果 |
| 7 | /users/{userId}/userSkillsGET | 学习者（自己）和管理员 | `skill`、`skillLevel`、`learningObject`、`learnerBadge`；然后`skillLevel.badge`、`learnerBadge.badge` | data[].relationship.skillLevel.data |
| 8 | /users/{userId}/userSkills/{id}GET | 学习者（自己）和管理员 | 与操作7相同 | data.relationships.skillLevel.data |

在搜索操作中，将忽略`include`值，而不是将其拒绝。 不要依赖它。

#### 技能示例A：全新的技能阅读

```http
GET https://learningmanager.adobe.com/primeapi/v2/skills/41002
Authorization: Bearer <learner-or-admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

响应是[标识符和资源信封](#identifiers-and-resource-envelopes)中显示的技能。 读取&#x200B;**data.type = skill**&#x200B;和&#x200B;**data.attributes.name**。 级别仅在&#x200B;**data.relationship.levels.data[]**&#x200B;中作为链接列出，因此您尚无法读取其积分。

#### 技能示例B：解析级别

```http
GET https://learningmanager.adobe.com/primeapi/v2/skills/41002?include=levels
Authorization: Bearer <learner-or-admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "41002",
    "type": "skill",
    "attributes": {
      "name": "Data Visualization",
      "state": "Active"
    },
    "relationships": {
      "levels": {
        "data": [
          {"id": "41002_1", "type": "skillLevel"},
          {"id": "41002_2", "type": "skillLevel"}
        ]
      }
    }
  },
  "included": [
    {
      "id": "41002_1",
      "type": "skillLevel",
      "attributes": {
        "level": "1",
        "name": "Beginner",
        "maxCredits": 10
      },
      "relationships": {
        "skill": {"data": {"id": "41002", "type": "skill"}},
        "badge": {"data": {"id": "7701", "type": "badge"}}
      }
    },
    {
      "id": "41002_2",
      "type": "skillLevel",
      "attributes": {
        "level": "2",
        "name": "Proficient",
        "maxCredits": 25
      },
      "relationships": {
        "skill": {"data": {"id": "41002", "type": "skill"}}
      }
    }
  ]
}
```

对于&#x200B;**data.relationship.levels.data[]**&#x200B;中的每个条目，找到&#x200B;**type = skillLevel**&#x200B;和相同&#x200B;**id**&#x200B;的`included`条目，然后读取`attributes.name`和`attributes.maxCredits`。 级别2没有`badge`关系，因为没有为其配置徽章。

#### 技能示例C：添加已配置的徽章

```http
GET https://learningmanager.adobe.com/primeapi/v2/skills/41002?include=levels,levels.badge
Authorization: Bearer <learner-or-admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

响应将具有&#x200B;**type = badge**&#x200B;和&#x200B;**id = 7701**&#x200B;的项添加到`included`，这些项具有`name`、`imageUrl`和`state`等属性。 按照链&#x200B;**技能→级别→徽章**，在每个步骤匹配（类型、ID）。 此徽章是级别配置的徽章。 这并不意味着任何学习者都获得了该积分；学习者的积分徽章是与用户技能有关的`learnerBadge`关系。

#### 用户技能示例：解决级别和学习

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/10234567/userSkills?page[offset]=0&page[limit]=10&include=skillLevel,skillLevel.skill,learningObject
Authorization: Bearer <learner-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

1. 对于每个&#x200B;**数据[]**&#x200B;条目（类型`userSkill`），请读取`attributes.pointsEarned`和`attributes.dateAchieved`。
2. 在`included`中关注&#x200B;**relationship.skillLevel.data**&#x200B;到`skillLevel`，并阅读`maxCredits`以比较进度。
3. 从该级别开始，关注&#x200B;**relationship.skill.data**&#x200B;到`skill`并阅读`name`。
4. **relationship.learningObject.data**&#x200B;是`learningObject`个链接的数组。 不同类型的学习共享此类型，因此ID前缀（`course:`或`learningProgram:`）和包含的资源`attributes.loType`将告诉您每种学习的种类。

#### 技能兴趣示例：同一技能关系的两个形状

兴趣上的`skill`关系指向两个兴趣类型中的`skill`资源，但资源看起来不同：

| 利息类型 | `relationships.skill.data.id` | `include=skill`返回的内容 |
| --- | --- | --- |
| `ADMIN_DEFINED` | `"41002"` | 具有`name`、`description`、`state`和`levels`的帐户技能 |
| `INDUSTRY_ALIGNED` | `"external:903417"` | 仅具有`name`的技能；它没有级别，也不是帐户技能 |

按（类型、id）匹配链接，并检查存在哪些属性，而不是采用管理员定义的形状。 仅针对管理员定义的兴趣返回`userSkills`。

#### 缺少数据且不支持包含

- 没有`included`键的干净响应是正常的。
- 未知关系名称返回`MODEL_PATH_DOESNT_EXIST`（“模型路径不存在”）。 超过7个线段的路径返回`TOO_LONG_MODEL_PATH`（“模型路径太长”）。
- 任何具有`include`的请求限制为每页10条记录。
- 如果无法加载相关资源，则响应仍然可以成功。 它可以省略该链接，或者保留链接而不包含`included`项，然后添加`meta.errors`项（`FEW_RESOURCE_LOAD_FAILED`，“无法加载某些资源”）。 在依赖`included`之前，将每个链接与其进行比较。
- 有效的include路径不授予额外权限。 例如，`include=user`仍然遵循呼叫者的角色和隐私规则。

## 资源字段和关系引用

学习者和管理员令牌的资源模型相同。 模型中列出的字段在特定响应中可能仍然不存在，因此将每个属性都视为可选项。 这些字段均无法通过技能API进行更改。

### 技能(`skill`)

| 属性 | 类型 | 适用于 | 描述 |
| --- | --- | --- | --- |
| `name` | 字符串 | 两者 | 技能的名称 |
| `description` | 字符串 | 两者 | 技能描述；技能没有描述时缺席 |
| `state` | 字符串 | 两者 | 技能的当前状态，包括保留定义的活动、已停用或已删除。 提供技能以供选择之前，请检查返回的状态 |

| 关系 | 目标/描述 |
| --- | --- |
| `levels` | skillLevel[]：为技能定义的级别 |

### 技能级别(`skillLevel`)

| 属性 | 类型 | 适用于 | 描述 |
| --- | --- | --- | --- |
| `level` | 字符串 | 两者 | 字符串形式的级别编号，例如`"1"` |
| `name` | 字符串 | 两者 | 技能级别的名称 |
| `maxCredits` | 编号 | 两者 | 达到该级别所需的积分。 可以是小数值 |
| `type` | 字符串 | 两者 | 已在API引用中列出，但当前未返回 |

| 关系 | 目标/描述 |
| --- | --- |
| `skill` | 技能：此级别所属的技能 |
| `badge` | 徽章：为此级别配置的徽章（如果有） |

### 用户技能(`userSkill`)

| 属性 | 类型 | 适用于 | 描述 |
| --- | --- | --- | --- |
| `pointsEarned` | 编号 | 两者 | 用户在此级别获得的技能积分。 非游戏点数 |
| `dateCreated` | 字符串 | 两者 | 创建用户技能记录时，采用ISO 8601格式。 API引用将其描述为“技能兴趣创建日期”，但它属于用户技能 |
| `dateAchieved` | 字符串 | 两者 | 用户达到该级别时，采用ISO 8601格式。 未达到水平时缺席 |

| 关系 | 目标/描述 |
| --- | --- |
| `skill` | 技能：技能 |
| `skillLevel` | skillLevel：此记录跟踪的级别 |
| `user` | 用户：记录所属的用户 |
| `learningObject` | learningObject[]：课程和学习计划与用户注册的此技能级别映射 |
| `learnerBadge` | userBadge：此级别用户获得的徽章（如果有） |

### 技能兴趣(`userSkillInterest`)

| 属性 | 类型 | 适用于 | 描述 |
| --- | --- | --- | --- |
| `dateCreated` | 字符串 | 两者 | 添加兴趣时，采用ISO 8601格式 |
| `externalSkillName` | 字符串 | 两者 | 业界公认的技能名称。 仅针对`INDUSTRY_ALIGNED`个兴趣返回，并不总是针对管理员令牌返回；使用`include=skill`作为后备 |
| `source` | 字符串 | 两者 | 如何添加兴趣。 将其显示为已返回；未发布允许的值 |

| 关系 | 目标/描述 |
| --- | --- |
| `skill` | 技能：感兴趣的技能（业界公认技能的`external:`个前缀） |
| `user` | 用户：感兴趣的学习者 |
| `userSkills` | userSkill[]：学习者此技能的用户技能。 仅限管理员定义的兴趣；可以为空 |

### 技能兴趣搜索结果(`skillInterestSearchResult`)

| 属性 | 类型 | 适用于 | 描述 |
| --- | --- | --- | --- |
| `name` | 字符串 | 两者 | 匹配技能的名称 |

此资源没有关系。 添加兴趣时，使用其`id`作为`{id}`路径值。

### 解释说明

- **技能定义不是学习者记录。** `GET /skills`列出了帐户中每位呼叫者（包括学习者）的技能。 它不会显示学习者具备哪些技能。 使用`userSkills`实现此目的。
- **进度与成就。** 将`userSkill.pointsEarned`与级别的`maxCredits`进行比较以显示进度。 当前`dateAchieved`表示已达到该级别。
- **兴趣不是成就。** 管理员定义的利益可以具有空的`userSkills`关系，而业界一致的利益永远不会具有空的关系。
- **已配置的徽章不是已获得的徽章。** `skillLevel.badge`是级别的徽章定义。 `userSkill.learnerBadge`是学习者获得的奖励。
- **已停用和已删除的定义仍可见。** 默认情况下，`GET /skills`不排除这些状态。 使用`filter.activeSkillsOnly=true`进行选择；可读定义不一定符合新兴趣的条件。

## 端点1

**GET/技能**

列出帐户中的技能定义及其请求级别。 使用它可以构建技能目录、筛选器和兴趣选择器。

| 上下文 | 权限 | 广告费 |
| --- | --- | --- |
| Prime 中的讲师 | 学习者:read | 50转/分钟 |
| 管理员 | 管理员:read | 未发布 |

### 参数

| 参数 | 位置/类型 | 必需/默认 | 适用于 | 含义/允许的值 |
| --- | --- | --- | --- | --- |
| `include` | 查询/字符串 | 可选 | 两者 | 要返回的相关资源，如`levels`和`levels.badge` |
| `page[offset]` | 查询/整数 | 可选；`0` | 两者 | 要返回的记录的起始索引 |
| `page[limit]` | 查询/整数 | 可选；`10` | 两者 | 每页的记录数。 API引用表示最多10个；最多接受100个，但没有`include` |
| `sort` | 查询/字符串 | 可选；`name` | 两者 | 允许： `name`，`-name` |
| `ids` | 查询/数组 | 可选 | 两者 | 多达10个技能ID。 发送`ids`时未应用分页 |
| `filter.excludeSkillInterest` | 查询/布尔值 | 可选 | 两者 | `true`忽略&#x200B;**调用方**&#x200B;标记为兴趣的技能 |
| `filter.activeSkillsOnly` | 查询/布尔值 | 可选；`false` | 两者 | `true`仅返回活动技能，不包括已停用和已删除的技能 |

### 行为和依赖关系

- 这两个角色收到的帐户技能定义相同。 学习者令牌不仅限于学习者自己的技能。
- **默认情况下可以包括已弃用和已删除的技能。** 当您提供选择技能时发送`filter.activeSkillsOnly=true`。 当您发送`ids`时，筛选器也适用。 使用返回的`state`（而非名称）确定技能是否处于活动状态。
- **仅返回具有至少一个级别的技能。**
- **未返回业界公认的技能。** 将`GET /skillInterest/search`与`INDUSTRY_ALIGNED`结合使用以查找它们。
- **`filter.excludeSkillInterest=true`使用调用方自己的兴趣。** 使用学习者令牌时，它会显示“我尚未选择的技能”，对于利息选择器非常有用。 使用管理员令牌时，它会使用管理员的兴趣，因此要为另一个学习者构建选取器，请阅读该学习者的兴趣并在应用程序中筛选列表。 发送`ids`时未应用此筛选器。
- **`ids`：**&#x200B;未知ID、非数字ID、来自其他帐户的ID以及没有级别的技能将从结果中排除，而不会出现错误。 响应可以是空数组。 结果按名称排序。
- API参考中提及了按推荐分数对某些学习对象进行排序。 这不适用于技能；只有`name`和`-name`可用。

**成功：**&#x200B;当页面已满时，具有`skill`数组、`links.self`和`links.next`的HTTP 200。 **典型失败：**&#x200B;页面大小超过限制、超过10个ID、不支持的排序值、无效的包含路径或令牌没有所需的范围。

### 解决请求错误

1. 检查响应状态和消息，并按照[排除错误](#troubleshoot-errors)中的匹配步骤操作。
2. 如果缺少预期的技能，请让&#x200B;**管理员**&#x200B;检查&#x200B;**技能**&#x200B;页面上的技能：确认此帐户中是否存在该技能、该技能是否至少有一个级别，以及它是否位于&#x200B;**已弃用**&#x200B;选项卡中。
3. 列出技能定义无需更改作者。

### 示例

```http
GET https://learningmanager.adobe.com/primeapi/v2/skills?page[offset]=0&page[limit]=10&sort=name&filter.activeSkillsOnly=true&include=levels
Authorization: Bearer <learner-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/skills?ids=41002,41017&filter.activeSkillsOnly=false
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**示例响应（缩短）**

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/skills?page[offset]=0&page[limit]=2&sort=name",
    "next": "https://learningmanager.adobe.com/primeapi/v2/skills?page[offset]=2&page[limit]=2&sort=name"
  },
  "data": [
    {
      "id": "41002",
      "type": "skill",
      "attributes": {"name": "Data Visualization", "state": "Active"},
      "relationships": {"levels": {"data": [{"id": "41002_1", "type": "skillLevel"}]}}
    },
    {
      "id": "41017",
      "type": "skill",
      "attributes": {"name": "Negotiation", "state": "Retired"},
      "relationships": {"levels": {"data": [{"id": "41017_1", "type": "skillLevel"}]}}
    }
  ]
}
```

## 端点2

**GET/技能/{id}**

阅读技能定义。 添加`include=levels`以读取级别名称、积分和配置的徽章。

| 上下文 | 权限 | 广告费 |
| --- | --- | --- |
| Prime 中的讲师 | 学习者:read | 20转/分钟 |
| 管理员 | 管理员:read | 未发布 |

### 参数

| 参数 | 位置/类型 | 必需/默认 | 适用于 | 含义/允许的值 |
| --- | --- | --- | --- | --- |
| `id` | 路径/字符串 | 必填项 | 两者 | 技能ID，例如`41002` |
| `include` | 查询/字符串 | 可选 | 两者 | 要返回的相关资源，如`levels`和`levels.badge` |

### 行为和依赖关系

- 此操作没有仅活动的筛选器，可以返回保留的、已停用或删除的定义。 在提供返回的技能以供选择之前检查`state`。
- 未知ID、来自其他帐户的ID、非数字ID或没有级别的技能将返回带有`code` `OBJECT_DOESNT_EXIST`的HTTP 400（“对象不存在”）。 它不返回404或空`data`。
- 使用空数字ID。 业界公认的技能（`external:`个ID）不是帐户技能，无法使用此操作进行读取。

**成功：**&#x200B;具有一个`skill`资源的HTTP 200，请求时为`included`。

### 解决请求错误

1. 对于`OBJECT_DOESNT_EXIST`，请从同一区域帐户的`GET /skills`响应中复制ID，然后重试。
2. 让&#x200B;**管理员**&#x200B;在&#x200B;**技能**&#x200B;页面上确认技能存在、至少有一个级别且尚未删除。
3. 对于其他错误，请执行[错误故障诊断](#troubleshoot-errors)。

### 示例

```http
GET https://learningmanager.adobe.com/primeapi/v2/skills/41002?include=levels,levels.badge
Authorization: Bearer <learner-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

有关示例响应，请参阅[技能示例B](#skill-example-b-resolve-the-levels)。

## 端点3

**GET/skillInterest/search**

按名称搜索活动技能，以便学习者选择要添加为兴趣的技能。

| 上下文 | 权限 | 广告费 |
| --- | --- | --- |
| Prime 中的讲师 | 学习者:read | 15转/分钟 |
| 管理员 | 管理员:read | 未发布 |

### 参数

| 参数 | 位置/类型 | 必需/默认 | 适用于 | 含义/允许的值 |
| --- | --- | --- | --- | --- |
| `filter.skillInterestTypes` | 查询/字符串 | 必填项 | 两者 | 允许： `ADMIN_DEFINED`，`INDUSTRY_ALIGNED` |
| `nameStartsWith` | 查询/字符串 | 可选 | 两者 | 要在技能名称中搜索的文本 |
| `page[cursor]` | 查询/字符串 | 可选 | 两者 | 来自上一页的`links.next`的光标 |
| `page[limit]` | 查询/整数 | 可选；`10` | 两者 | 每页的记录数。 使用10个或更少 |

### 行为和依赖关系

- 对于这两种兴趣类型，仅返回&#x200B;**活动**&#x200B;技能。 不显示已弃用的技能。
- `ADMIN_DEFINED`搜索帐户的技能。 `INDUSTRY_ALIGNED`搜索行业技能列表，并要求为帐户启用业界公认的技能；否则，该请求会返回HTTP 400，并显示“未为此帐户启用业界公认的技能。 请联系您的管理员。” （拼写为返回）。
- API引用将匹配描述为包含文本的名称，而参数名为`nameStartsWith`。 匹配由搜索服务执行，因此请使用您自己的技能名称进行测试，并始终发送至少几个字符，而不是依赖空搜索的结果。
- 结果只有`id`、`type` (`skillInterestSearchResult`)和`name`。 没有`include`参数。
- 继续使用`links.next`。 仅在搜索服务报告其他页面时返回`next`链接。 光标不透明。
- 对于`ADMIN_DEFINED`个结果，`id`是帐户技能ID。 对于`INDUSTRY_ALIGNED`个结果，将返回的`id`完全按照返回的结果传递给添加操作，并在测试帐户中生成之前确认格式。

**成功：**&#x200B;具有`skillInterestSearchResult`数组的HTTP 200，可以为空。 **典型失败：**&#x200B;缺少兴趣类型或兴趣类型拼写错误、未启用业界公认的技能或令牌没有所需的范围。

### 解决请求错误

1. 对于“缺少参数”或`FIELD_TYPE_INCORRECT`，以大写形式发送`filter.skillInterestTypes=ADMIN_DEFINED`或`INDUSTRY_ALIGNED`。
2. 对于业界公认的消息，请让&#x200B;**管理员**&#x200B;确认已为帐户启用业界公认的技能。 使用`ADMIN_DEFINED`，直到它们变为原样。
3. 如果未找到预期的管理员定义的技能，请让&#x200B;**管理员**&#x200B;检查该技能在&#x200B;**技能**&#x200B;页面上是否处于活动状态。

### 示例

```http
GET https://learningmanager.adobe.com/primeapi/v2/skillInterest/search?filter.skillInterestTypes=ADMIN_DEFINED&nameStartsWith=Data&page[limit]=10
Authorization: Bearer <learner-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**示例响应**

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/skillInterest/search?filter.skillInterestTypes=ADMIN_DEFINED&nameStartsWith=Data&page[limit]=10"
  },
  "data": [
    {"id": "41002", "type": "skillInterestSearchResult", "attributes": {"name": "Data Visualization"}},
    {"id": "41055", "type": "skillInterestSearchResult", "attributes": {"name": "Data Governance"}}
  ]
}
```

## 端点4

**GET/users/{userId}/skillInterests**

列出用户选择作为兴趣的技能，一次只列出一种兴趣类型。

| 上下文 | 权限 | 广告费 |
| --- | --- | --- |
| Prime 中的讲师 | 学习者:read | 15转/分钟 |
| 管理员 | 管理员:read | 未发布 |

### 参数

| 参数 | 位置/类型 | 必需/默认 | 适用于 | 含义/允许的值 |
| --- | --- | --- | --- | --- |
| `userId` | 路径/字符串 | 必填项 | 两者 | 您想要其兴趣的用户。 学习者必须使用自己的ID |
| `filter.skillInterestTypes` | 查询/字符串 | 必填项 | 两者 | 允许： `ADMIN_DEFINED`，`INDUSTRY_ALIGNED` |
| `include` | 查询/字符串 | 可选 | 两者 | 相关资源，如`skill`、`userSkills`和`userSkills.skillLevel` |
| `page[offset]` | 查询/整数 | 可选；`0` | 两者 | 要返回的记录的起始索引 |
| `page[limit]` | 查询/整数 | 可选；`10` | 两者 | 每页的记录数。 API引用表示最多10个；最多接受100个，但没有`include` |
| `sort` | 查询/字符串 | 可选；`dateCreated` | 两者 | 允许： `dateCreated`（最早的在前），`-dateCreated`（最新的在前） |

### 行为和依赖关系

- **每个请求一个类型。** 由管理员定义和业界公认的利益绝不能混杂在一起。 要同时显示两者，请发送两个请求。
- `INDUSTRY_ALIGNED`类型要求为帐户启用业界公认的技能。 此检查在任何其他检查之前进行，因此即使学习者阅读其自身兴趣，请求也会失败。
- **学习者令牌仅供自己使用。** 另一用户的ID返回`USER_MISMATCH` （“用户不匹配”）。
- **管理员令牌：**&#x200B;未知或非活动用户ID未报告为错误；响应为空数组。 在意外出现空结果时，使用用户API确认用户。
- 记录`id`为技能ID。 `relationships.skill.data.id`是管理员定义的兴趣的帐户技能ID，是业界公认的兴趣的`external:<number>`。
- 对退休技能的兴趣依然存在。 如果需要隐藏，请用`include=skill`检查技能的`state`。
- `userSkills`链接学习者对同一技能的用户技能。 仅针对管理员定义的兴趣返回，当学习者尚无进展时可以为空。
- 为学习者响应中符合业界标准的兴趣返回`externalSkillName`，但管理员响应中可能缺少该信息。 使用`include=skill`并读取所包含技能的`name`作为备用。
- API参考中提及了按推荐分数对某些学习对象进行排序。 这在这里不适用。

**成功：**&#x200B;具有`userSkillInterest`数组的HTTP 200，可以为空。 **典型失败：**&#x200B;缺少兴趣类型、未启用业界公认的技能、另一个用户的带有学习者令牌的ID、页面大小或包含错误。

### 解决请求错误

1. 对于“缺少参数”或`FIELD_TYPE_INCORRECT`，请添加`filter.skillInterestTypes=ADMIN_DEFINED`或`INDUSTRY_ALIGNED`。
2. 对于`USER_MISMATCH`，请使用相同的学习者令牌调用`GET /user`，然后使用该ID。
3. 对于业界公认的消息，请让&#x200B;**管理员**&#x200B;确认已为帐户启用业界公认的技能。
4. 如果管理员结果意外为空，请让&#x200B;**管理员**&#x200B;确认&#x200B;**用户**&#x200B;中的用户，学习者已添加此类型的兴趣。

### 示例

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/10234567/skillInterests?filter.skillInterestTypes=ADMIN_DEFINED&page[offset]=0&page[limit]=10&sort=-dateCreated&include=skill,userSkills
Authorization: Bearer <learner-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/10234567/skillInterests?filter.skillInterestTypes=INDUSTRY_ALIGNED&page[limit]=10&include=skill
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**示例响应（管理员定义，缩短）**

```json
{
  "data": [
    {
      "id": "41002",
      "type": "userSkillInterest",
      "attributes": {
        "dateCreated": "2026-03-04T09:15:00.000Z"
      },
      "relationships": {
        "skill": {"data": {"id": "41002", "type": "skill"}},
        "user": {"data": {"id": "10234567", "type": "user"}},
        "userSkills": {"data": [{"id": "10234567_41002_1", "type": "userSkill"}]}
      }
    }
  ],
  "included": [
    {
      "id": "41002",
      "type": "skill",
      "attributes": {"name": "Data Visualization", "state": "Active"}
    },
    {
      "id": "10234567_41002_1",
      "type": "userSkill",
      "attributes": {"pointsEarned": 4, "dateCreated": "2026-02-11T08:00:00.000Z"}
    }
  ]
}
```

**示例响应（业界一致，缩短）**

```json
{
  "data": [
    {
      "id": "903417",
      "type": "userSkillInterest",
      "attributes": {
        "dateCreated": "2026-05-20T14:02:11.000Z",
        "externalSkillName": "Cloud Security"
      },
      "relationships": {
        "skill": {"data": {"id": "external:903417", "type": "skill"}},
        "user": {"data": {"id": "10234567", "type": "user"}}
      }
    }
  ]
}
```

## 端点5

**POST/users/{userId}/skillInterest/{id}**

将技能添加至用户兴趣。 学习者可以为自己添加兴趣；管理员可以为帐户中的用户添加兴趣。

| 上下文 | 权限 | 广告费 |
| --- | --- | --- |
| Prime 中的讲师 | 学习者:write | 15转/分钟 |
| 管理员 | 管理员:write | 未发布 |

### 参数

| 参数 | 位置/类型 | 必需/默认 | 适用于 | 含义/允许的值 |
| --- | --- | --- | --- | --- |
| `userId` | 路径/字符串 | 必填项 | 两者 | 要为其添加兴趣的用户。 学习者必须使用自己的ID |
| `id` | 路径/字符串 | 必填项 | 两者 | 无前缀的空数字技能ID`external:` |
| `filter.skillInterestTypes` | 查询/字符串 | 必填项 | 两者 | 允许： `ADMIN_DEFINED`，`INDUSTRY_ALIGNED`。 必须与`id`中的技能类型匹配 |

**请求正文：无。** 此POST使用路径值和一个查询参数。 不要发送JSON正文。

### 验证顺序

以下检查按此顺序运行。 第一个失败的错误决定错误。

1. **必需的查询参数：**&#x200B;缺少的`filter.skillInterestTypes`返回“缺少参数”。
2. **权限和允许的值：**&#x200B;没有所需作用域的标记返回`UNAUTHORIZED_ACCESS` (HTTP 401)。 不属于允许值的利息类型返回`FIELD_TYPE_INCORRECT`。
3. **已启用业界公认的技能：**&#x200B;仅适用于`INDUSTRY_ALIGNED`。 错误：“此帐户未启用业界公认的技能。 请联系您的管理员。”
4. **学习者自检：**&#x200B;使用另一个用户的ID的学习者令牌返回`USER_MISMATCH`。
5. **已添加：**“已为用户添加此技能兴趣”。
6. **存在技能：**&#x200B;当该ID不是帐户（管理员定义）或行业技能列表（业界公认）中的技能时，“技能ID无效”。
7. **处理：**&#x200B;如果无法保存兴趣，则响应为“不允许用户添加技能兴趣”、“向给定用户注册技能兴趣时出现内部错误”、“未向用户添加此技能兴趣”或带有“未授权用户注册技能兴趣”（拼写为返回）的HTTP 401。

除了返回HTTP 401的权限错误外，所有这些错误都返回HTTP 400。

### 行为和依赖关系

- **无法将“已弃用”和“已删除”的管理员定义的技能添加为新兴趣。** 请求被拒绝，HTTP为400。 从`GET /skillInterest/search`或`GET /skills?filter.activeSkillsOnly=true`中选择活动ID。
- 使用您用于查找技能的相同兴趣类型。 管理员定义的技能ID与`INDUSTRY_ALIGNED`一起发送时，会改为根据行业技能列表进行检查，可能会失败或推荐其他技能。
- 该API不会单独确认管理员的目标用户存在且处于活动状态。 在添加用户API的兴趣之前，请使用这些API确认用户。
- 不存在防止重复的密钥，而且请求也不是幂等的：成功返回“已添加”后再次发送。

**成功：**&#x200B;具有&#x200B;**空正文**&#x200B;的HTTP 200。 这些回应并未包含新的兴趣。

### 为测试学习者添加兴趣

**测试之前：**

- **角色和权限：**&#x200B;为学习者自己的ID选择带学习者:write令牌的&#x200B;**学习者**&#x200B;或带管理员:write令牌的&#x200B;**管理员**。
- **要替换的ID：**&#x200B;将`10234567`替换为测试学习者的用户ID（学习者令牌的用户ID为`GET /user`），将`41002`替换为来自`GET /skillInterest/search`的有效技能ID。
- **先决条件：**&#x200B;技能在帐户中处于活动状态，学习者还没有此兴趣，对于`INDUSTRY_ALIGNED`，管理员已确认已启用业界公认的技能。

示例ID是占位符，不会按照书面形式在您的帐户中使用。

```http
POST https://learningmanager.adobe.com/primeapi/v2/users/10234567/skillInterest/41002?filter.skillInterestTypes=ADMIN_DEFINED
Authorization: Bearer <learner-write-token>
Accept: application/vnd.api+json;charset=UTF-8
```

无请求正文。

**确认结果：**&#x200B;调用`GET /users/10234567/skillInterests?filter.skillInterestTypes=ADMIN_DEFINED&sort=-dateCreated&page[limit]=10`并检查其`id`为`41002`的条目。 对于业界公认的兴趣，请使用`filter.skillInterestTypes=INDUSTRY_ALIGNED`并查找`relationships.skill.data.id` `external:<id>`。

### 解决请求错误

1. 对于“已添加”，请参阅学习者的兴趣；该兴趣已存在，无需更改。
2. 对于“无效的技能ID”，请使用相同的兴趣类型从`GET /skillInterest/search`复制ID。 请&#x200B;**管理员**&#x200B;确认此帐户中存在管理员定义的技能。
3. 对于`USER_MISMATCH`，请使用学习者自己的`GET /user`ID。
4. 对于业界公认的消息，请让&#x200B;**管理员**&#x200B;确认已为帐户启用业界公认的技能。
5. 对于标题为“FORBIDDEN”且`source.info`“不允许用户添加技能兴趣”的HTTP 400，请让&#x200B;**管理员**&#x200B;检查是否为学习者兴趣选择启用了“探索技能”。 对于HTTP 401处理消息，请&#x200B;**集成管理员**&#x200B;检查应用程序的权限。
6. 对于标题为“发生内部错误”和`source.info`“未向用户添加此技能兴趣”的HTTP 400，请检查所选的管理员定义的技能是否处于活动状态；不要重试未更改的已弃用或已删除的技能。 对于其他处理失败，请先阅读学习者的兴趣，然后再决定是否重试。

## 端点6

**DELETE/users/{userId}/skillInterest/{id}**

从用户兴趣中删除技能。

| 上下文 | 权限 | 广告费 |
| --- | --- | --- |
| Prime 中的讲师 | 学习者:write | 15转/分钟 |
| 管理员 | 管理员:write | 未发布 |

### 参数

| 参数 | 位置/类型 | 必需/默认 | 适用于 | 含义/允许的值 |
| --- | --- | --- | --- | --- |
| `userId` | 路径/字符串 | 必填项 | 两者 | 从中删除兴趣的用户。 学习者必须使用自己的ID |
| `id` | 路径/字符串 | 必填项 | 两者 | 无前缀的空数字技能ID`external:` |
| `filter.skillInterestTypes` | 查询/字符串 | 必填项 | 两者 | 允许： `ADMIN_DEFINED`，`INDUSTRY_ALIGNED` |

**请求正文：无。**

### 验证顺序

1. 缺少`filter.skillInterestTypes`：“缺少参数”。
2. 权限和允许的值： `UNAUTHORIZED_ACCESS` (HTTP 401)或`FIELD_TYPE_INCORRECT`。
3. 已启用业界公认的技能（仅限`INDUSTRY_ALIGNED`）。
4. 学习者自检： `USER_MISMATCH`。
5. 兴趣存在：“未为用户添加此技能兴趣”表示用户没有此兴趣。
6. 技能存在：“无效的技能ID”。

### 行为和依赖关系

- 删除兴趣不会更改学习者的用户技能、积分、徽章或注册。
- **检查通过后，即使之后无法完成删除，也返回具有空正文的HTTP 200。** 请始终通过读取确认结果。
- 成功删除后再次发送请求会返回“未为用户添加此技能兴趣”。

### 为测试学习者删除兴趣

**测试之前：**&#x200B;使用与添加操作相同的角色、权限和ID规则。 将`10234567`替换为测试学习者的ID，将`41002`替换为来自`GET /users/{userId}/skillInterests`的兴趣ID。

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/users/10234567/skillInterest/41002?filter.skillInterestTypes=ADMIN_DEFINED
Authorization: Bearer <learner-write-token>
Accept: application/vnd.api+json;charset=UTF-8
```

无请求正文。

**确认结果：**&#x200B;使用相同的兴趣类型阅读学习者的兴趣，并检查`41002`是否不再列出。 如果它仍然列在列表中，请稍等片刻，重新阅读，然后再重复DELETE。

### 解决请求错误

1. 对于“此技能兴趣不是为用户添加的”，请阅读学习者的兴趣。 利息不存在，因此不需要更改；还要检查是否使用了正确的利息类型。
2. 对于“无效技能ID”，请从学习者的兴趣列表中复制该ID。
3. 对于`USER_MISMATCH`或业界公认的消息，请执行与添加操作相同的步骤。

## 端点7

**GET/users/{userId}/userSkills**

列出用户的技能记录（每个技能级别一个），包括获得的积分和完成日期。

| 上下文 | 权限 | 广告费 |
| --- | --- | --- |
| Prime 中的讲师 | 学习者:read | 20转/分钟 |
| 管理员 | 管理员:read | 未发布 |

### 参数

| 参数 | 位置/类型 | 必需/默认 | 适用于 | 含义/允许的值 |
| --- | --- | --- | --- | --- |
| `userId` | 路径/字符串 | 必填项 | 两者 | 需要其技能的用户。 学习者必须使用自己的ID |
| `include` | 查询/字符串 | 可选 | 两者 | 相关资源，如`skill`、`skillLevel`、`learningObject`和`learnerBadge` |
| `page[offset]` | 查询/整数 | 可选；`0` | 两者 | 要返回的记录的起始索引 |
| `page[limit]` | 查询/整数 | 可选；`10` | 两者 | 每页的记录数。 API引用表示最多10个；最多接受100个，但没有`include` |
| `sort` | 查询/字符串 | 可选；`dateAchieved` | 两者 | 允许： `dateAchieved`（最早的在前），`-dateAchieved`（最新的在前） |
| `ids` | 查询/数组 | 可选 | 两者 | 属于路径用户的用户技能ID最多为10个。 发送`ids`时未应用分页 |
| `restrictPageLimitIncludes` | 查询/布尔值 | 可选；`false` | 两者 | 没有效果。 保持未设置状态 |

### 行为和依赖关系

- **学习者令牌仅供自己使用。** 另一用户的ID返回`USER_MISMATCH` （“用户不匹配”）。
- 对于这两个角色，**`ids`中的每个ID都必须以路径用户的ID**&#x200B;开头。 否则，请求返回`INCORRECT_FIELD_VALUE`，并显示“某些ID不属于用户”。 具有右侧用户但不存在的ID将被忽略，而不会出现错误。
- **每个技能级别一条记录。** 用户尚无任何积分或完成日期的级别记录。 在已过日期的记录之后列出没有`dateAchieved`的记录。
- **管理员令牌：**&#x200B;对于不在帐户中的用户，管理员列表请求可以返回`OBJECT_DOESNT_EXIST`。 具有`ids`的请求不检查该用户。
- API参考中提及了按推荐分数对某些学习对象进行排序。 这在这里不适用。

**成功：**&#x200B;具有`userSkill`数组的HTTP 200，对于没有技能的用户，该数组可以为空。 **典型失败：**&#x200B;另一个用户的ID带有学习者令牌、属于其他用户的ID、超过10个ID、页面大小或包含错误。

### 解决请求错误

1. 对于`USER_MISMATCH`，请使用学习者令牌调用`GET /user`并使用该ID。
2. 对于“某些ID不属于用户。”，请从此用户自己的列表响应中复制ID。
3. 如果缺少预期的技能，请让&#x200B;**管理员**&#x200B;检查是否已将技能分配给学习者或映射至学习者已注册的学习项目，并让&#x200B;**作者**&#x200B;检查课程上的&#x200B;**设置>课程技能**。

### 示例

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/10234567/userSkills?page[offset]=0&page[limit]=10&sort=-dateAchieved&include=skill,skillLevel
Authorization: Bearer <learner-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/10234567/userSkills?ids=10234567_41002_1,10234567_41002_2
Authorization: Bearer <admin-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

**示例响应（缩短）**

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/users/10234567/userSkills?page[offset]=0&page[limit]=10&sort=-dateAchieved&include=skill,skillLevel"
  },
  "data": [
    {
      "id": "10234567_41002_1",
      "type": "userSkill",
      "attributes": {
        "pointsEarned": 10,
        "dateCreated": "2026-02-11T08:00:00.000Z",
        "dateAchieved": "2026-04-02T16:45:10.000Z"
      },
      "relationships": {
        "skill": {"data": {"id": "41002", "type": "skill"}},
        "skillLevel": {"data": {"id": "41002_1", "type": "skillLevel"}},
        "user": {"data": {"id": "10234567", "type": "user"}},
        "learningObject": {"data": [{"id": "course:5503321", "type": "learningObject"}]}
      }
    },
    {
      "id": "10234567_41002_2",
      "type": "userSkill",
      "attributes": {
        "pointsEarned": 6.5,
        "dateCreated": "2026-04-02T16:45:10.000Z"
      },
      "relationships": {
        "skill": {"data": {"id": "41002", "type": "skill"}},
        "skillLevel": {"data": {"id": "41002_2", "type": "skillLevel"}},
        "user": {"data": {"id": "10234567", "type": "user"}},
        "learningObject": {"data": [{"id": "learningProgram:88012", "type": "learningObject"}]}
      }
    }
  ],
  "included": [
    {"id": "41002", "type": "skill", "attributes": {"name": "Data Visualization", "state": "Active"}},
    {"id": "41002_1", "type": "skillLevel", "attributes": {"level": "1", "name": "Beginner", "maxCredits": 10}},
    {"id": "41002_2", "type": "skillLevel", "attributes": {"level": "2", "name": "Proficient", "maxCredits": 25}}
  ]
}
```

第一个记录具有`dateAchieved`，因此达到级别1。 第二个已获得Level 2所需的25个积分中的6.5，并且没有`dateAchieved`，因此正在进行中。

## 端点8

**GET/users/{userId}/userSkills/{id}**

读取一个用户技能记录。

| 上下文 | 权限 | 广告费 |
| --- | --- | --- |
| Prime 中的讲师 | 学习者:read | 15转/分钟 |
| 管理员 | 管理员:read | 未发布 |

### 参数

| 参数 | 位置/类型 | 必需/默认 | 适用于 | 含义/允许的值 |
| --- | --- | --- | --- | --- |
| `userId` | 路径/字符串 | 必填项 | 两者 | 记录所属的用户。 学习者必须使用自己的ID |
| `id` | 路径/字符串 | 必填项 | 两者 | 用户技能ID，例如`10234567_41002_1` |
| `include` | 查询/字符串 | 可选 | 两者 | 相关资源，如`skill`、`skillLevel`、`learningObject`和`learnerBadge` |

### 行为和依赖关系

- `id`的第一部分必须是路径`userId`。 否则，对于管理员令牌，请求也会返回`USER_MISMATCH`。
- 学习者令牌只能读取自己的记录。 另一用户的ID返回`USER_MISMATCH`。
- 此用户不存在格式正确的ID返回带有`code` `OBJECT_DOESNT_EXIST`的HTTP 400。
- 从列表响应中复制ID。 除非您确认该记录存在，否则不要根据技能和级别ID构建该记录。

**成功：**&#x200B;具有一个`userSkill`资源的HTTP 200，请求时为`included`。

### 解决请求错误

1. 对于`USER_MISMATCH`，请检查ID是否以与路径相同的用户ID开头；对于学习者令牌，请检查ID是否是来自`GET /user`的调用者ID。
2. 对于`OBJECT_DOESNT_EXIST`，列出用户的技能并复制现有ID。
3. 如果学习者应具有此级别，请让&#x200B;**管理员**&#x200B;检查学习者的技能分配，让&#x200B;**作者**&#x200B;检查分配给相关学习的积分。

### 示例

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/10234567/userSkills/10234567_41002_1?include=skillLevel,skillLevel.badge,learnerBadge
Authorization: Bearer <learner-read-token>
Accept: application/vnd.api+json;charset=UTF-8
```

当学习者已获得级别徽章时，`data.relationships.learnerBadge.data`会链接`userBadge`。 通过`included`读取并保留其ID与返回的一样。 `skillLevel.badge`返回已配置的徽章定义，无论学习者是否已经获得该定义，它都存在。

## 排除错误

检查响应状态和错误详细信息。 错误返回带有`status`、`title`且通常为`source.info`的JSON对象。 只有`OBJECT_DOESNT_EXIST`还设置`code`。 来自API前面的网关的响应可能具有不同的正文，或者根本没有JSON。

对于除权限和登录问题之外的每个错误，API都会返回HTTP 400，而这些问题会返回HTTP 401。 状态（如403、404、405、406、415、429和5xx）来自网关。

**重要提示：** 400响应描述了请求或数据的问题。 再次发送它而不更改，将返回相同的结果。 请先更正请求，对于POST或DELETE，请先阅读学习者的兴趣，然后再重试。

### 访问令牌或权限问题(`UNAUTHORIZED_ACCESS`， HTTP 401)

1. 请检查请求是否发送了`Authorization: Bearer <access-token>`，令牌是否尚未过期，以及令牌是否针对您正在调用的帐户和区域发放。
2. 检查终结点的权限表。 学习者令牌不能使用管理员权限调用操作，而管理员令牌不能使用学习者权限调用操作。 仅授予读取范围的令牌不能添加或删除兴趣。
3. 请&#x200B;**集成管理员**&#x200B;打开&#x200B;**应用程序**，选择您的应用程序，并确认其学习者或管理员范围。 请&#x200B;**管理员**&#x200B;确认授权该应用程序的人员具有所需的角色和有效的帐户。
4. 使用令牌呼叫`GET /user`以确认登录者。 无需更改作者。

### 缺少所需的兴趣类型（缺少参数）

1. 添加`filter.skillInterestTypes=ADMIN_DEFINED`或`filter.skillInterestTypes=INDUSTRY_ALIGNED`。 在搜索、兴趣列表、添加和删除操作中必须执行此操作。 参数名称出现在`source.info`中。
2. 无需更改管理员或作者UI。

### 值不是允许的值(`FIELD_TYPE_INCORRECT`)

1. 读取`source.info`，其中显示已发送的参数和值。
2. 在相同的字母大小写下，完全使用终结点表中允许的值：对于兴趣类型，使用`ADMIN_DEFINED`和`INDUSTRY_ALIGNED`；对于排序，使用`name`/`-name`、`dateCreated`/`-dateCreated`或`dateAchieved`/`-dateAchieved`。
3. 无UI更改可以启用未列出的值。

### 未启用业界公认的技能（“此帐户未启用业界公认的技能……”）

1. 暂时使用`ADMIN_DEFINED`，或在应用程序中隐藏业界公认的选项。
2. 请&#x200B;**管理员**&#x200B;确认是否为该帐户启用了业界公认的技能。 如果需要，管理员可以联系Adobe Learning Manager支持团队。
3. 在管理员确认更改后重试该请求。 API引用的帐户模型还列出了`enableExternalSkills`，这可以帮助您的应用程序决定是否显示选项。

### 用户不匹配(`USER_MISMATCH`)

1. 对于学习者令牌，请调用`GET /user`并在路径中使用该ID。 学习者对兴趣和用户技能的要求只能自行满足。
2. 对于`GET /users/{userId}/userSkills/{id}`，对于两个角色，检查ID是否以相同的用户ID作为路径开始。
3. 请&#x200B;**管理员**&#x200B;在&#x200B;**用户**&#x200B;中确认预期的学习者。 无需更改作者。

### 某些ID不属于用户(`INCORRECT_FIELD_VALUE`)

1. 从同一用户的列表响应中复制用户技能ID。 每个都必须以路径用户的ID开头。
2. 删除其他用户的ID并再次发送请求。 无需更改用户界面。

### 记录不可用(`OBJECT_DOESNT_EXIST`， HTTP 400)

1. 检查区域主机和帐户，然后从授权列表响应中复制ID。 缺少的记录返回HTTP 400，而不是404。
2. 对于技能，请让&#x200B;**管理员**&#x200B;在&#x200B;**技能**&#x200B;页面上确认该技能存在于该帐户中，至少有一个级别，且尚未删除。
3. 对于用户技能，列出用户的技能并检查该记录是否存在。 对于管理员列表请求，请&#x200B;**管理员**&#x200B;确认&#x200B;**用户**&#x200B;中的用户。

### 技能无效（“无效技能ID”）

1. 使用空数字ID和您用于查找技能的相同兴趣类型。 不要发送`external:`前缀。
2. 从`GET /skillInterest/search`中复制ID以添加内容，或从学习者兴趣列表中复制ID以删除内容。
3. 请&#x200B;**管理员**&#x200B;确认此帐户中存在管理员定义的技能。 非数字ID也可以返回“一般错误。 检查您的输入。”；请更正ID而不是重试。

### 兴趣已存在或不存在

1. “已为用户添加此技能兴趣”表示不需要添加。 移除时“此技能兴趣不是为用户添加的”表示兴趣不存在，或者您使用了不同的兴趣类型。
2. 阅读每个兴趣类型的学习者兴趣以确认当前状态。
3. 无需更改用户界面。

### 无法保存兴趣（“不允许用户添加技能兴趣”、“向给定用户注册技能兴趣时出现内部错误”或“未授权用户注册技能兴趣”）

1. 阅读学习者的兴趣以确认兴趣是否已保存。
2. 请&#x200B;**集成管理员**&#x200B;确认应用程序的写入范围，并请&#x200B;**管理员**&#x200B;确认目标用户在帐户中处于活动状态。
3. 如果内部错误消息针对有效的、活动的用户和技能持续出现，请联系Adobe Learning Manager支持以获得密文请求和响应。

### 页面大小过大(`PAGE_LIMIT_OVER_MAX`)

1. 设置`page[limit]=10`并重试。 具有`include`的请求限制为10个；没有`include`的请求在偏移列表中最多接受100个。
2. 管理员或作者变更均不得提高此限制。

### ID过多（BAD_REQUEST，“一次可以传递的最大ID数为10”）

1. 每个请求最多发送10个以逗号分隔的ID，统计重复值。
2. 将较大的查找拆分为批处理。 没有UI设置会提高此限制。

### 负页值(BAD_REQUEST，“错误的请求。 检查url、参数和标题”)

1. 对`page[offset]`和`page[limit]`使用大于或等于零的整数。
2. 如果您的工具更改了`page[offset]`和`page[limit]`中括号的URL编码，请检查URL编码。

### 包含路径无效（`MODEL_PATH_DOESNT_EXIST`或`TOO_LONG_MODEL_PATH`）

1. 删除`include`并确认基本呼叫有效。
2. 使用[包含对所有8个技能操作的支持](#include-support-for-all-8-skill-operations)中的名称，一次添加一个关系名称。 使用`levels`而不是`skillLevels`的技能。
3. 将每条路径保留为七段或更少。 如果有效路径未返回任何相关数据，请让&#x200B;**管理员**&#x200B;检查技能的级别和徽章。

### 请求受到限制（来自网关的HTTP 429）

1. 暂停，并在返回时跟随`Retry-After`。 学习率是每分钟。
2. 请&#x200B;**集成管理员**&#x200B;检查并行作业和其他使用相同帐户的应用程序。
3. 以有界延迟重试。 再次发送更改之前，请先阅读学习者的POST和DELETE信息。

### 无法完成请求（HTTP 5xx、`ERROR_INTERNAL`或`ERROR_OTHER`）

1. 记录状态、消息和请求时间。 在共享诊断之前，请删除令牌和个人数据。
2. 在POST和DELETE中，阅读学习者的兴趣以了解更改是否在重复之前生效。
3. 如果问题仍然存在，请联系Adobe Learning Manager支持以获得密文请求和响应。

### 结果为空或缺少技能

1. 对于`GET /skills`，请选中`filter.activeSkillsOnly`和`filter.excludeSkillInterest`。 绝不会列出业界公认的技能和没有等级的技能。
2. 对于利息，请检查利息类型；每个请求仅返回一种类型。 对于管理员请求，请确认用户ID，因为未知用户返回空列表。
3. 如需了解用户技能，请让&#x200B;**管理员**&#x200B;检查学习者的技能分配，让&#x200B;**作者**&#x200B;检查&#x200B;**设置>课程技能**&#x200B;中分配的积分。 如果学习者已完成课程但没有达到某个级别，例如在“学习者成绩单”报告中，将获得的积分与级别所需的积分进行比较。

### 响应示例

```json
{
  "status": "BAD_REQUEST",
  "code": "OBJECT_DOESNT_EXIST",
  "title": "Object doesn't exist",
  "source": {
    "info": "41099",
    "debugInfo": "RequestId : <request-id> : RequestUrl : <request-url>"
  }
}
```

成功的POST和DELETE响应中包含空正文。 不要将其解析为JSON。

## 重要使用说明

1. **定义、进度和兴趣是不同的资源。** 使用`skills`表示定义，`userSkills`表示进展和成就，`skillInterests`表示学习者要开发的内容。
2. **管理员角色不是学习者角色的超集。** 每个操作分别检查调用方的角色和路径中的用户。
3. 为兴趣和用户技能，**学习者呼叫仅供自助**。 使用`GET /user`获取呼叫者ID。
4. **在`GET /skills`和`GET /skills/{id}`中默认返回**&#x200B;弃用的技能，可将其添加为兴趣。 使用`filter.activeSkillsOnly=true`进行筛选或使用搜索操作，此操作仅返回活动技能。
5. 任何技能操作均不会返回&#x200B;**无级别的技能**。
6. **业界公认的技能不是帐户技能。** 它们从不出现在`/skills`中，在关系中使用`external:` ID，并且需要帐户设置。
7. **从内容提供商导入的技能是管理员定义的技能。**
8. **`filter.excludeSkillInterest`使用调用方的兴趣**，在发送`ids`时忽略它。
9. **发送裸技能ID**&#x200B;以添加或删除兴趣。 该API将添加`external:`前缀。
10. **成功的DELETE不是删除的证明。** 通过阅读确认。
11. **兴趣没有防止重复密钥。** 在结果不明确后读取当前状态。
12. **`pointsEarned`是技能积分，**&#x200B;不是学习者的游戏点数。
13. 在达到该级别之前，**`dateAchieved`不存在。**
14. **级别徽章不是已获得的徽章。** 将`learnerBadge`用于所获奖励。
15. **页面大小：**&#x200B;使用10。 在没有`include`的情况下，最多可有100个在偏移量列表中工作；任何include将页数限制为10。
16. **批处理ID：**&#x200B;每个请求最多10个。
17. **游标和偏移不是同步检查点。**
18. **缺失的记录返回HTTP 400**，而不是404，并且`meta`中并不总是有错误。
19. **管理员为未知用户读取的内容可能会返回空列表**，而不是错误。

### 有关API引用的说明

| 主题 | API参考文本 | 实际行为 |
| --- | --- | --- |
| 最大`page[limit]` | 10 | 包含`include`的10个；在偏移列表中最多100个，不包含`include` |
| 搜索匹配 | “包含输入查询名称” | 参数是`nameStartsWith`；匹配由搜索服务完成 |
| `filter.excludeSkillInterest` | 不包括技能兴趣 | 排除调用方自己的兴趣；已使用`ids`忽略 |
| 技能状态筛选 | 未描述 | 已弃用的技能将返回，除非`filter.activeSkillsOnly=true` |
| 无级别的技能 | 未描述 | 从未返回 |
| `restrictPageLimitIncludes` | 占位符描述 | 无效果 |
| `userSkill.dateCreated` | 技能兴趣创建日期 | 用户技能记录的创建日期 |
| `externalSkillName` | “与学习对象相关联” | 感兴趣的业界公认技能的名称 |
| `skillLevel.type` | 已列出 | 未返回 |
| 排序说明 | 提及推荐得分 | 仅适用列出的日期或名称排序 |
| 误差模型 | `meta.error`和`meta.detail` | 顶级`status`、`title`、`source`，有时是`code` |
| DELETE成功 | 200 | 200，正文为空，也无法在删除时完成 |

### UI行为与API行为

| UI观察 | API解释 | 更正操作 |
| --- | --- | --- |
| “技能”页面具有“活动”和“已弃用”选项卡 | 默认情况下，`GET /skills`返回两者 | 将`filter.activeSkillsOnly=true`用于活动技能 |
| 学习者看到“进行中”和“10项中有2项已实现” | `pointsEarned`与`maxCredits`相比，没有`dateAchieved` | 从这两个值计算进度 |
| 级别显示徽章图像 | `skillLevel.badge`是已配置的徽章 | 使用`userSkill.learnerBadge`作为已获得的徽章 |
| “技能”页面上会显示导入的LinkedIn学习或Go1技能 | 这些是管理员定义的技能 | 使用`ADMIN_DEFINED` |
| 管理员应用程序可以创建、弃用和删除技能 | 技能API对于定义而言是只读的 | 在管理员应用程序中进行定义更改 |

## 构建常见工作流程

### 学习者技能信息板

1. 使用学习者的令牌调用`GET /user`并保留返回的用户ID。
2. 呼叫`GET /users/{userId}/userSkills?page[limit]=10&sort=-dateAchieved&include=skill,skillLevel`并关注`links.next`，直到到达空页面。
3. 对于每个记录，通过（类型、ID）解析`included`中的`skillLevel`和`skill`。 针对`maxCredits`显示技能名称、级别名称和`pointsEarned`。
4. 仅在存在`dateAchieved`时将级别标记为“已达到”。
5. 若要显示相关学习，请将`learningObject`添加到“包含”中，并从`included`中读取每个学习对象的名称和类型。

**依赖项：**&#x200B;具有级别和积分的技能、映射到技能级别的学习以及学习者注册。 **避免：**&#x200B;将游戏点数视为技能积分，或将`GET /skills`列为学习者自己的技能。

### 学习者兴趣选择器

1. 针对您支持的每种类型读取学习者的当前兴趣： `ADMIN_DEFINED`，并且仅在为帐户启用此类型时读取`INDUSTRY_ALIGNED`。
2. 作为学习者类型，使用`nameStartsWith`和所选类型调用`GET /skillInterest/search`。 隐藏学习者已有的结果。
3. 当学习者选择结果时，使用结果的`id`和相同类型调用`POST /users/{userId}/skillInterest/{id}`。 没有发送任何尸体。
4. 再次阅读感兴趣的内容以确认更改并刷新屏幕。
5. 要删除兴趣，请用兴趣的`id`和类型呼叫`DELETE`，然后再次阅读以确认。

对于管理员定义的简单选取器，学习者令牌还可使用`GET /skills?filter.activeSkillsOnly=true&filter.excludeSkillInterest=true`列出学习者尚未选择的活动技能。

**依赖项：**&#x200B;活动技能和`INDUSTRY_ALIGNED`的业界公认设置。 **避免：**&#x200B;发送`external:`前缀、发送正文或假设DELETE响应表示兴趣已被删除。

### 管理技能报告

1. 在受信任的后端上具有管理员令牌，将技能定义与`GET /skills?page[limit]=10&include=levels`一起列出。
2. 对于范围内的每个用户，列出具有`page[limit]=10`和include的用户技能，或每个页面最多100个用户的技能，而不含include以及步骤1中单独的级别查找。
3. 通过`relationships.skillLevel.data.id`将用户技能加入级别，通过`relationships.skill.data.id`加入技能。
4. 为每个计划运行启动一次新的扫描，按类型和ID删除重复项，并处理请求。
5. 限制可以查看报告并从日志中删除个人数据的人员。

**依赖项：**&#x200B;管理员:read，来自用户API的用户列表。 **避免：**&#x200B;将偏移保存为同步位置，并将后端公开为任意用户ID。

### 从管理后端为学习者植入兴趣

1. 使用用户API确认目标用户，并确认批准的技能列表。
2. 阅读学习者当前的兴趣，以便仅添加缺失的兴趣。
3. 对管理员:write的每项技能呼叫一次POST操作。 将“已添加”视为不需要更改。
4. 再次阅读利益诉求并记录结果。

**依赖项：**&#x200B;已批准的业务原因，管理员:write，活动技能。 **避免：**&#x200B;在弃用的技能中添加兴趣，或在超时后重试，无需先阅读。

## 解决问题并准备启动

### 疑难解答表

| 症状 | 可能的解释/操作 |
| --- | --- |
| 学习者无法阅读其他学习者的技能 | 兴趣和用户技能仅供学习者令牌使用 |
| 选取器中会显示已弃用的技能 | 发送`filter.activeSkillsOnly=true`或使用搜索操作 |
| 技能存在于管理员应用程序中，但未返回 | 它没有等级，已被删除，或者是一项与业界公认的技能 |
| `GET /skills/{id}`返回有效外观ID为400 | 技能没有级别、属于另一个帐户或不存在 |
| `excludeSkillInterest`不会隐藏学习者对管理员的兴趣 | 它使用呼叫者的兴趣；在您的应用程序中筛选 |
| `excludeSkillInterest`对`ids`无效 | 发送`ids`时忽略此项 |
| 每个业界公认的请求都会失败 | 帐户未启用业界公认的技能 |
| 添加利息将返回“无效的技能ID” | 利息类型错误，已发送`external:`前缀，或者技能不在帐户或行业列表中 |
| 添加利息回报“已添加” | 这种兴趣是存在的，不需要改变 |
| DELETE返回200，但利息仍在列表中 | 无法完成删除；请再次读取并重试一次 |
| 业界公认的利益没有`externalSkillName` | 使用`include=skill`并阅读包含技能的名称 |
| 兴趣没有`userSkills` | 学习者对该技能尚无任何进展，或者兴趣符合行业 |
| 用户技能有积分，但无`dateAchieved` | 正在进行该级别 |
| 学习者完成了课程，但没有达到水平 | 所得积分低于该级别所需的积分 |
| 具有`include`的`PAGE_LIMIT_OVER_MAX` | 具有`include`的请求限制为10个 |
| 最后`next`个链接返回一个空页面 | 当总计是页面大小的倍数时为预期值 |
| 管理员兴趣列表为空 | 用户ID可能错误；没有为未知用户返回错误 |
| 空POST或DELETE响应中断JSON分析 | 成功响应没有正文 |

### 上线之前

在代表学习者和管理员工作流程的测试帐户中使用以下清单。

- [ ]更正区域主机、每个角色的应用程序范围和每个测试学习者的学习者令牌。
- [ ]具有一个、两个和三个级别的技能；弃用技能；以及具有级别徽章的技能。
- [ ] `GET /skills` （含或不含`filter.activeSkillsOnly`）、`ids` （包括未知ID）和`include=levels,levels.badge`。
- [ ] `GET /skills/{id}`表示活动技能、已弃用技能以及未知ID。
- [ ]同时搜索感兴趣的类型、较短和较长的文本以及至少两个页面。
- [ 每种类型的]兴趣列表，包括学习者自己的ID和其他用户的ID，以及管理员对未知用户的请求。
- [ ]添加和删除两种类型的兴趣；添加两次；删除两次；通过读取确认每个更改。
- [ ]启用和禁用设置且符合行业标准的请求（如果两种状态均可用）。
- [ ]具有已实现和正在进行的级别的用户技能、`ids`具有其他用户ID的批处理，以及ID不匹配的详细信息操作。
- [ ]包含`include`的页面大小10、不包含`include`的较大页面、空白的最后页面和重复链接检测。
- [ ]处理HTTP 400和401主体的错误、没有JSON的网关错误、空白的成功主体和`Retry-After`。
- [ ]在客户端代码、日志、URL或分析中无令牌、客户端机密或学习者数据。

## 常见问题解答

**`GET /skills`是否返回分配给学习者的技能？**
数字 它会返回帐户针对任何呼叫者的技能定义。 使用`GET /users/{userId}/userSkills`学习者的技能。

**为什么我的结果中包含弃用的技能？**
默认情况下会返回弃用的技能。 发送`filter.activeSkillsOnly=true`，或使用搜索操作，此操作仅返回活动技能。

**为什么缺少管理员应用程序中的技能？**
不返回没有级别的技能，业界公认的技能决不属于`/skills`。 让管理员检查技能的级别和状态。

**`ADMIN_DEFINED`和`INDUSTRY_ALIGNED`之间有何区别？**
管理员定义的技能是帐户的技能，包括从内容提供商导入的技能。 业界公认的技能来自行业技能列表，需要帐户设置，并在关系中用`external:`前缀标识。

**我能否使用JSON正文或批量添加兴趣？**
数字 每个POST使用path值和必需的查询参数添加一个兴趣，而不使用正文。

**添加兴趣是为学习者提供积分还是为其注册？**
数字 兴趣不会更改积分、注册、用户技能或徽章。

**为何DELETE返回200个但兴趣仍然存在？**
检查通过后，即使无法完成删除，也会返回成功响应。 请再次阅读感兴趣的内容，并根据需要重试一次。

**管理员是否可以为学习者使用`filter.excludeSkillInterest`？**
数字 它总是使用来电者自己的兴趣。 阅读学习者的兴趣并在应用程序中筛选。

**如何显示级别的进度？**
将`userSkill.pointsEarned`与级别的`maxCredits`进行比较。 当存在`dateAchieved`时达到该级别。

**是学习者的游戏点数吗？`pointsEarned`**
数字 这是该级别获得的技能积分。

**如何查找学习者获得的级别徽章？**
在用户技能中包括`learnerBadge`（定义包括`learnerBadge.badge`）。 `skillLevel.badge`只是已配置的徽章。

**我可以自己创建用户技能ID吗？**
从响应中复制ID。 此ID将用户、技能和级别结合在一起，但只有在该用户拥有该级别时，才会存在记录。

**是否可以使用光标或偏移量仅获取自上次运行以来的更改？**
数字 对每次运行启动一次新的扫描，并按类型和ID删除重复项。

**为什么对于丢失的记录，我获取HTTP 400而不是404？**
该API将缺失的记录报告为包含`code` `OBJECT_DOESNT_EXIST`的HTTP 400。

## 其他资源

继续构建与以下Adobe Learning Manager资源的集成：

- [开发人员手册：身份验证、API模型、参数和示例](https://experienceleague.adobe.com/zh-hans/docs/learning-manager/using/integration/developer-manual)。
- [按区域划分的Swagger API引用](#test-in-the-swagger-api-reference)。 选择与您的应用程序匹配的角色。
- [创建和修改技能和级别](https://experienceleague.adobe.com/zh-hans/docs/learning-manager/using/admin/skills-levels)。
- [学习者的技能和级别](https://experienceleague.adobe.com/zh-hans/docs/learning-manager/using/learner/skills-levels)。
- [从外部源导入技能](https://experienceleague.adobe.com/zh-hans/docs/learning-manager/using/admin/import-skills-external-sources)。
- [完成课程后无法获取技能](https://experienceleague.adobe.com/zh-hans/docs/learning-manager/using/knowledge-base/skill-not-achieved)。

对于持久错误，请联系Adobe Learning Manager支持，并提供端点、受影响的帐户和记录ID、响应状态和标记密文的错误详细信息。 绝不要包含访问令牌或客户端密钥。
