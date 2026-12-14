---
title: Adobe Learning Manager Catalog API — 开发人员指南
description: 帮助学习者发现相关学习并将您的应用程序与ALM目录和内容相关联。
product: Adobe Learning Manager
api_version: primeapi/v2
api_tag: catalog
endpoint_count: 7
http_methods:
  - GET
  - POST
source-git-commit: 1d7ceca0f955199c48a1511f3cf96b0f8c34d916
workflow-type: tm+mt
source-wordcount: '17049'
ht-degree: 1%
---

# Adobe Learning Manager目录API

**区域请求URL：**&#x200B;本指南中的请求示例使用美国地区。 确认您帐户的区域，并使用相应的区域请求URL。 这些示例是在美国地区账户中测试的，没有在其他地区单独测试。

**适用于本指南中每个操作的响应和限制**

* **格式错误。** API错误响应包含HTTP状态、英文版`title`以及包含详细信息的`source.info`消息。 仅针对“对象不存在”错误返回`code`字段。 状态与`title`匹配。
* **意外失败。** 意外的服务器端失败返回标题为`Generic Error. Check your input.`的HTTP 400
* **访问令牌被拒绝。** 具有无效、过期或作用域不足访问令牌的请求在达到API之前被具有HTTP 401和标题`Execution Error`的授权服务拒绝。
* **请求过多。** API引用中显示的请求速率是信息标签。 强制执行率由Adobe Learning Manager配置，并且可能因帐户、应用程序或用户而异。 没有自身速率的操作可以为每个用户和HTTP方法共享一个请求预算。 超过该限制的请求被拒绝，HTTP 429和正文`{"message":"429 Too many requests"}`不遵循上述错误格式。 响应包括`Retry-After` （等待的秒数）、`x-rate-limit` （配置的速率）和`x-burst` （配置的突发）。 等待`Retry-After`，然后使用较低的并发性更慢地重试。

**本指南中使用的错误名称。** 本指南使用大写错误名称时，请在响应中查找匹配的`title`。 一些错误没有英文文本，并且返回大写名称本身作为标题（例如`FORBIDDEN`）。

| 本指南中使用的名称 | `title`在响应中 |
| --- | --- |
| `UNAUTHORIZED_ACCESS` | `Unauthorized Access` (HTTP 401) |
| `OBJECT_DOESNT_EXIST` | `Object doesn't exist` （也作为`code`返回） |
| `PAGE_LIMIT_OVER_MAX` | `Page limit exceeded` |
| `INCORRECT_FIELD_VALUE` | `Incorrect field value` |
| `FIELD_TYPE_INCORRECT` | `Field Type incorrect` |
| `BAD_REQUEST` | `Bad request. Check url, params and headers` |
| `ERROR_INTERNAL`, `ERROR_OTHER` | `An internal error occurred` |
| `MODEL_PATH_DOESNT_EXIST` | `Model path doesn't exist` |
| `TOO_LONG_MODEL_PATH` | `Model path too long` |

帮助学习者在日常使用的应用程序中找到正确的学习。 Adobe Learning Manager Catalog API可让您显示目录、浏览可用课程和学习计划，并将学习内容与您的门户或业务应用程序相关联。

使用本指南可以准备目录和内容、选择学习者或管理员访问权限、检索与`include`相关的信息以及排除请求故障。 它涵盖七个目录和学习对象操作，包括只读学习对象查询。

**开始之前：**&#x200B;请确认内容已发布、目录已启用并与目标受众共享，并且您的应用程序具有终结点所需的权限。

[打开您的帐户区域的Swagger API引用](#test-in-the-swagger-api-reference)。

## 目录

1. [快速参考和角色列表](#quick-reference-and-role-matrix)
2. [目录和学习对象代表什么](#what-catalogs-and-learning-objects-represent)
3. [管理员和作者设置依赖项](#admin-and-author-setup-dependencies)
4. [身份验证、区域和公共用途边界](#authentication-regions-and-public-use-boundaries)
5. [请求、响应、ID、分页和限制](#requests-responses-ids-pagination-and-limits)
6. [资源字段和关系](#resource-fields-and-relationships)
7. [端点1：GET/目录](#endpoint-1-get-catalogs)
8. [终结点2：GET/catalogs/{id}](#endpoint-2-get-catalogsid)
9. [端点3：GET/learningObjects](#endpoint-3-get-learningobjects)
10. [终结点4：GET/learningObjects/{id}](#endpoint-4-get-learningobjectsid)
11. [端点5：GET/learningObjects/{id}/relatedLO](#endpoint-5-get-learningobjectsidrelatedlos)
12. [端点6：GET/learningObjects/isMemberOfVisibleCatalogs](#endpoint-6-get-learningobjectsismemberofvisiblecatalogs)
13. [端点7：POST/learningObjects/query](#endpoint-7-post-learningobjectsquery)
14. [排除错误](#troubleshoot-errors)
15. [重要使用说明](#15-important-usage-notes)
16. [构建常见工作流程](#build-common-workflows)
17. [解决问题并准备启动](#resolve-issues-and-prepare-for-launch)
18. [常见问题解答](#faq)
19. [其他资源](#additional-resources)

有关准确的JSON密钥和清理调用扩展步骤，请参阅[使用include检索相关信息](#use-include-to-retrieve-related-information)。

## 快速参考和角色列表

以下所有路径相对于区域主机，后跟&#x200B;**/primeapi/v2**。 路径和参数名称区分大小写。 使用&#x200B;**/catalogs**，而非/Catalogs和&#x200B;**/learningObjects/{id}**，包括ID之前的斜杠。

| # | 方法和路径 | 学习者范围 | 管理员范围 | 目的 | 分页 |
| --- | --- | --- | --- | --- | --- |
| 1 | GET/目录 | 学习者:read | 管理员:read | 调用方上下文中可用的目录定义 | 位移 |
| 2 | GET/catalogs/{id} | 学习者:read | 管理员:read | 一个目录定义，具体取决于可见性 | 无 |
| 3 | GET /learningObjects | 学习者:read | 管理员:read | 浏览/查询学习对象；筛选器和数据因角色而异 | 光标 |
| 4 | /learningObjects/{id}GET | 学习者:read | 管理员:read | 一个学习对象；包括允许的角色特定字段 | 无 |
| 5 | /learningObjects/{id}/relatedLOsGET | 学习者:read | 不支持 | Recommendations、相关学习计划或当前学习者的源替代字 | Top-N limit， not cursor paging（前N个限制，非光标分页） |
| 6 | GET/learningObjects/isMemberOfVisibleCatalogs | 学习者:read | 不支持 | 仅课程批量目录成员资格检查 | 无；最多请求10个ID |
| 7 | POST /learningObjects/query | 学习者:read | 不支持 | JSON正文中包含筛选器的只读学习者查询 | 光标 |

### 管理员和学习者之间的差异

| 顾虑 | 学习者上下文 | 管理上下文 |
| --- | --- | --- |
| 谁的透视？ | 经过身份验证的学习者；这些路径不接受目标用户ID | 管理帐户清单，而非任意的学习者透视 |
| 目录可见性 | 适用目录共享和学习者可见性规则 | 管理访问权限不同；不要假定结果会重现学习者的目录列表 |
| 学习对象列表 | 学习者可见内容、个人注册/书签上下文和更广泛的过滤器集合 | 管理列表；较窄的已发布过滤器集 |
| 个人注册关系 | 在适用的学习者模型中显示 | 不在管理员学习对象模型中 |
| duration / creditDuration | 在学习者模型中发布 | 未在管理员学习对象模型中发布 |
| authorDetails / analysisLaunchUrl / isAlternateComplete | Swagger API参考中的仅学习者模型字段 | 未在管理员模型中发布 |
| adaptiveConfigs | 未在学习者模型中发布 | 仅限管理员的模型字段 |
| 相关学习对象、可见目录成员资格、POST查询 | 支持 | 不支持；请使用授权正确的学习者工作流程，而不是假定使用的管理员覆盖 |

>[!IMPORTANT]
>
>用户的UI角色、OAuth应用程序被授予的作用域以及用于API请求的有效角色是相关但不同的。 使用学习者上下文令牌的管理员仍可获取学习者语义。 不要仅从帐户的所有者推断出有效的API上下文。

## 目录和学习对象代表什么

**目录**&#x200B;是受管理学习内容的集合，与受众共享。 它不是学习者注册，本身也不是课程。 一个学习对象可能属于多个目录。

**learningObject**&#x200B;是以下对象的共享公共资源表示形式：

| 公共loType | 典型的UI术语 | 公共ID示例 |
| --- | --- | --- |
| 课程 | 课程 | 课程：77341 |
| learningProgram | 学习计划（学习路径） | learningProgram：9102 |
| 认证 | 认证 | 认证：2201 |
| jobAid | 工作辅助 | 工作辅助：8801 |

该API将名称&#x200B;**学习计划**&#x200B;用于学习计划（在某些产品文本中还称为“学习路径”）。 请勿将其替换为ID或过滤器中的learningPath。 本指南将“学习计划”用于同一目的。

### 四个问题不能混为一谈

1. **目录成员资格：**&#x200B;是目录中的课程对该学习者可见？
2. **学习对象可见性：**&#x200B;此调用方是否可以检索此学习对象？
3. **注册资格：**&#x200B;此学习者现在可以注册特定实例吗？
4. **使用情况/完成：**&#x200B;学习者是否可以启动模块，以及是否已完成模块？

对第一个问题的积极回答并不能确定其他三个问题。 发布/停用政策、先决条件、注册类型、截止日期、名额、批准、付费访问和实例配置可能仍然很重要。

### 这七项操作不配置目录

使用管理员或作者应用程序，或单独支持的API来创建和配置目录及学习内容。 此处的7个操作读取目录/内容信息；`POST /learningObjects/query`运行查询但不创建学习对象。

## 管理员和作者设置依赖项

### 通过身份验证的学习者目录的最小设置

1. **创作学习内容。** 在作者应用程序中，创建课程或其他学习对象；添加模块、本地化名称/描述、技能、标签和相关设置。
2. **Publish它。** 无法发布保存草稿。 学习者API不是创作预览，也不是草稿内容导出。
3. **配置可用实例。** 检查实例状态、日期、截止日期、名额限制、会话详细信息和注册策略。 已发布的课程和打开的实例不是可互换的概念。
4. **创建或选择目录。** 在管理员应用程序中，打开&#x200B;**目录**&#x200B;并选择/创建相应的目录。
5. **添加内容。** 在目录的&#x200B;**内容**&#x200B;区域下，添加相关课程、学习计划、认证或工作辅助并保存。
6. **启用目录。** 创建和添加内容本身并不能为学习者启用该功能。
7. **与预期受众分享。** 使用&#x200B;**内部共享**&#x200B;和相应的用户组。 确认测试学习者的实际组成员资格，包括任何外部用户填充规则。
8. **检查默认目录。** 默认情况下，帐户创建的默认目录与学习者共享内容。 如果访问必须是选择性访问，则还要检查该路由；仅限制自定义目录不足以证明所有替代访问已被删除。
9. **测试目标学习者的授权上下文。** 将管理员UI视图与学习者API响应进行比较不是有效的权限测试。

### 设置到API的依赖关系映射

| 配置所有者/区域 | 要验证的内容 | API效果/集成结果 |
| --- | --- | --- |
| 管理员：目录 | 内容会员资格、启用/禁用状态、共享 | 更改可发现的目录/内容集；仅存在目录本身不可见 |
| 管理员：用户组和活动字段 | 学习者当前的受众会员资格 | 正确的目录ID不会授予共享受众之外的学习者访问权限 |
| 管理员：默认目录 | 其可见性策略及其提供的备用访问路径 | 解释在您更改的自定义目录之外仍可访问课程的原因 |
| 管理员：目录演示 | isListable、isInternallySearchable、图像、本地化元数据 | 呈现/列出/搜索标志与完全授权决定不是同义词 |
| 作者：出版物/生命周期 | 草稿与已发布；停用和重新发布 | 确定学习者的可用性以及返回元数据的新鲜度/状态 |
| 管理员： **弃用**&#x200B;设置 | 已注册的学习者是否仍可访问已弃用的内容 | 不要硬编码每个退休学习对象不是对每个人都可见，就是对每个人都不可见 |
| 作者/管理员：注册类型 | 自助注册、经理批准、经理指派、自动注册 | 可见性不授权直接自助注册 |
| 作者/管理员：实例配置 | 注册/完成截止日期、名额、会话时间、实例状态 | 可见学习对象可能没有当前可注册的实例 |
| 作者：前提条件和顺序 | 必需的必备学习对象；子学习对象/模块订单 | 使用先决条件学习对象和执行字段；渲染内容不会放弃要求 |
| 作者：本地化元数据 | 实际创作的翻译 | language和sortLanguage不平移缺少的内容 |
| 作者：标签、技能、积分 | 确切的标签/技能名称和级别分配 | 推动相应的筛选器和技能关系；无法从课程标题推断出缺失标记 |
| 管理员：目录标签 | 是否显示目录标签（**设置>常规>显示目录标签**）以及在&#x200B;**设置>目录标签**&#x200B;下定义的标签 | 当标签不存在或标签未使用时，标签过滤器可能会失败 |
| 管理员/作者：推荐标准 | 配置的推荐产品/角色/级别和合适的学习内容 | 推荐筛选器和推荐分数排序需要相关功能/数据 |
| 管理员：商务设置；作者：价格 | 连接器/配置和付费/免费内容 | 仅在配置了商业内容的情况下，价格过滤器才有用；不要从可见性推断付款权限 |
| 管理员/作者：教室位置 | 有效的帐户位置层次结构和会话分配 | 使用有效的城市/位置筛选器值；位置ID是层次结构值，而不是任意文本 |
| 作者/管理员：学习计划 | 增强/自适应配置和组成学习对象 | 默认的ignoreEnhancedLP设置省略了增强计划；子内容可能需要父级学习计划或认证处理 |
| 管理员：外部目录共享 | 接受的共享、过期、注册上限、接收帐户配置 | 接收帐户学习者无法自动使用源帐户目录 |
| 作者/管理员：徽章 | 附加到相应学习对象实例或技能级别的徽章 | instances.badge是配置；earned badgs是单独的userBadges问题 |

### 外部共享不是匿名访问

公共产品文档描述了ALM帐户之间的目录共享：接收帐户管理员接受共享。 目录既可以在内部共享，也可以在外部共享，但不能同时进行共享，并且默认目录不能在外部共享。 共享可能有注册上限和过期日期。 已获取内容的所有权、编辑限制和更新传播各不相同。 过期/取消共享会淘汰已获取的学习对象并阻止新注册，而不会影响现有学习者的相同行为。

使用令牌发出请求的帐户中返回的ID。 对于已获取的目录，请让接收帐户的管理员确认共享、接受和内容可用性。 在更改配置后重复相关读取；连接的帐户可能不会完全同时更新。

### 内置的学习者UI具备这些端点不具备的功能

ALM UI将目录与主页配置、注册数据、推荐、实例/会话可用性、商务、品牌推广和其他服务相结合。 API列表不是完整UI页面的序列化副本。 首先将UI/API不匹配视为配置/上下文调查，而不是自动视为缺失记录错误。

## 身份验证、区域和公共用途边界

所有七个操作都需要有效的OAuth持有者令牌。 使用权限最低的受支持范围： **学习者:read**&#x200B;用于学习者体验，**管理员:read**&#x200B;用于受支持的管理读取。 必须为正确的帐户、应用程序权限和区域部署颁发令牌。

### Swagger API参考中的测试

打开托管Adobe Learning Manager帐户的地区的参考。 使用同一区域主机处理授权和API请求。 如果您不确定要使用哪个区域，请让您的管理员确认您帐户的登录区域。

| 帐户区域 | Swagger API参考 | API主机 |
| --- | --- | --- |
| 美国 | [打开美国Swagger API引用](https://learningmanager.adobe.com/docs/primeapi/v2/) | `https://learningmanager.adobe.com` |
| 欧盟 | [打开EU Swagger API引用](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | `https://learningmanagereu.adobe.com` |
| 亚太地区 | [打开APAC Swagger API引用](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | `https://learningmanagerapac.adobe.com` |
| 法国 | [打开France Swagger API引用](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | `https://learningmanagerfr.adobe.com` |

1. 在&#x200B;**选择角色**&#x200B;中，根据为终结点指定的选择&#x200B;**学习者**&#x200B;或&#x200B;**管理员**。 选择&#x200B;**授权**&#x200B;并登录到匹配的帐户。 在API引用中选择一个角色将更改显示的端点；它不会向您的应用程序授予附加权限。
2. 展开&#x200B;**目录**&#x200B;并打开要测试的终结点。 输入所需的路径和查询值。 对于接受JSON正文的端点，在将示例值替换为测试帐户详细信息后，将示例正文粘贴到请求正文字段中。
3. 选择&#x200B;**试用！** 发送请求。 您可以尝试适用于您的角色和帐户的端点。 在同一页面上检查&#x200B;**请求URL**、生成的&#x200B;**卷边**&#x200B;值以及响应状态和正文。 确认请求URL使用您帐户的地区主机。
4. 在共享任何访问令牌和个人数据之前，请将其从请求URL、滚动值或响应中删除。

`POST /learningObjects/query`检索数据而不更改它。 在正文字段中粘贴筛选器JSON，并在查询字段中输入`include`、排序和分页值。

### 经过身份验证的学习者，而不是公共匿名目录源

该引用会明确将学习者API限制为涉及具有有效用户令牌的完全许可/注册学习者的工作流程。 这些资源不能按原样重复用于匿名访客、未登录用户或共享用户访问。 可公开读取的开发人员指南&#x200B;**不会**&#x200B;使该API在不经过身份验证的情况下可公开读取。

防止管理员令牌和OAuth客户端机密泄露浏览器代码、移动应用程序捆绑包、URL、分析、屏幕截图和示例。 后端代理本身不授权重新发布受限制的内容，也不会为不相关的访问者使用某个学习者的令牌。 确认相应的支持非登录产品功能，并Adobe该用例。

### 标头

```http
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

对于POST查询，同时发送：

```http
Content-Type: application/vnd.api+json;charset=UTF-8
```

GET请求没有请求正文。 使用适合您应用程序的OAuth设置；在文档的角色选择器中选择“管理员”将更改显示的API参考，而不是现有令牌的权限。

## 请求、响应、ID、分页和限制

### 公共标识符

- 目录ID是字符串，通常具有数字外观，如&#x200B;**123**。 使用API返回的ID，而不是合成别名。
- 学习对象ID包含其公共类型前缀，如&#x200B;**course：77341**&#x200B;或&#x200B;**learningProgram：9102**。 裸数据库编号不是公共学习对象ID。
- 在JSON响应中，资源类型仍为&#x200B;**learningObject**。 这不是课程；特定种类在&#x200B;**attributes.loType**&#x200B;中。
- 学习对象实例、注册、技能级别和资源ID是单独的标识符。 不要从另一个派生实例或向LO端点传递实例ID。
- 将每个ID视为字符串，并使用URL构建器对路径/查询值进行编码。 保留服务返回的准确ID。

### JSON:API-style资源结构

目录和学习对象GET/查询响应将记录放在&#x200B;**数据**&#x200B;下。 标量业务字段在&#x200B;**属性**&#x200B;之下，相关资源链接在&#x200B;**关系**&#x200B;之下。 包含的资源通常放在顶级&#x200B;**包含**&#x200B;集合中。

```json
{
  "data": {
    "id": "course:77341",
    "type": "learningObject",
    "attributes": {
      "loType": "course",
      "state": "Published",
      "localizedMetadata": [
        {
          "locale": "en_US",
          "name": "Cloud Security Fundamentals",
          "description": "Core security practices"
        }
      ]
    },
    "relationships": {
      "instances": {
        "data": [
          {
            "id": "course:77341_81401",
            "type": "learningObjectInstance"
          }
        ]
      }
    }
  }
}
```

这是有意缩短的说明性详细回复，而不是详尽无遗的现场保证。 列表返回数据中的数组。 单记录读取成功时返回一个资源。 必须处理缺少的可选属性/关系和null值。

**异常：** isMemberOfVisibleCatalogs返回直接&#x200B;**ID到布尔型JSON对象**，而不是数据/资源。 不要将其馈送到通用JSON:API列表解码器。

按&#x200B;**(type， id)**&#x200B;解析包含的记录，而不是仅按数组位置或ID解析。 包含请求相关的资源，而不是额外的标量列；localizedMetadata是属性，而不是关系包含。

### 按端点分页

| 端点 | 初始请求 | 继续 | 不要假定 |
| --- | --- | --- | --- |
| /catalogs | 页面\[偏移]=0和页面\[限制]=10 | 如果存在，则按照提供的下一个链接进行操作；否则，按请求的页面大小提前偏移，直到出现空的终端页面 | 光标支持；一个页面就是整个目录清单 |
| GET /learningObjects | 在第一个请求上省略页面\[光标] | 将返回的下一个光标/链接与相同的角色、过滤器、包含和排序一起使用 | 页面\[偏移]支持、数字光标、稳定快照或保存位置以便稍后同步 |
| POST /learningObjects/query | 无光标的第一个POST | 使用相同的正文和查询选项重复POST，添加返回的页面\[光标] | 返回的链接可安全地作为GET跟随；POST正文未在下一个链接中编码 |
| /relatedLO | limit=5（默认） | 无已发布的游标/偏移延续 | meta.count表示所有结果都可以通过页面访问 |
| 单一记录和会员资格操作 | 无分页 | 不适用 | 添加页面参数会扩大其范围 |

短页不一定表示扫描已完成：可见性或资源加载可以减少返回的记录。 希望使用实际的下一个光标/链接。 防止出现重复的游标、重复的ID和无限循环。 游标是特定于请求上下文的；请勿跨角色或更改的筛选器拆分、修改或重用它们。

对于计划的完整清单，在每次运行时启动一个新的请求序列，并按（类型、ID）添加或更新。 这七项操作不会建立保存的更改流或删除源。 不要保存运行结束游标，而是将下次运行描述为保证增量同步。

### 页面大小和请求限制

| 限制 | 已发布引用/保守的集成设置 | 使用说明 |
| --- | --- | --- |
| 默认页面大小 | 10 | 在省略page\[limit]时适用 |
| 包含非空的页面大小 | 最多使用10个 | 使用PAGE\_LIMIT\_OVER\_MAX拒绝较大的值 |
| 页面大小（不包括） | API参考文本最多描述10个 | 当include不存在或为空时，列表和查询操作也接受最多100个。 将此视为使用说明，而不是无条件的可移植限制 |
| 目录/学习对象ID批处理 | 最多10个 | 显式ID读取使用ID查找路径；列表分页不是增加此上限的方法 |
| 会员ID批处理 | 必需；最多提交10个ID | 对输出键进行重复数据消除；提交的ID以逗号分隔，因此重复项不值得发送更大的请求 |
| 每个点线都包含路径 | 最多7个片段 | 端点按逗号分隔的路径排列 |
| sortLanguage | 最多4个值 | 超过的值将被拒绝 |
| 高级标记/标签表达式 | 请参阅POST查询 | 每行最多10行和，每行最多20个或替代项 |
| 相关建议/学习计划 | 限制默认为5 | 该API将这两个结果模式的上限设置为10 |

对于便携示例，本指南使用&#x200B;**页\[limit]=10**。 如果操作允许页面大小为100，则该大小仅在请求没有include时适用。 包含的最大值为10，较大的值返回PAGE\_LIMIT\_OVER\_MAX （标题`Page limit exceeded`）。 此规则内置于API中，不会因帐户或区域而有所不同。 因此，将包含添加到以前处理的大页面请求会使其无效。 不要推断100条记录的页面允许100个ID。

### 播发请求率

下面的比率是每个操作和角色的API参考中显示的值。 它们是Adobe Learning Manager配置的信息标签，而不是强制限制，并且可能因帐户、应用程序或用户而异（请参阅本指南顶部有关请求限制的注释）。 **rpm**&#x200B;表示每分钟请求数；**rph**&#x200B;表示每小时请求数。 保守地调整集成节奏，并遵守HTTP 429。

| 操作 | 学习者参考 | 管理员参考 |
| --- | --- | --- |
| GET/目录 | 10转/分钟 | 此视图中未发布任何每道工序产出率 |
| GET/catalogs/{id} | 15转/分钟 | 此视图中未发布任何每道工序产出率 |
| GET /learningObjects | 70转/分钟 | 500 rph |
| /learningObjects/{id}GET | 15转/分钟 | 500 rph |
| /learningObjects/{id}/relatedLOsGET | 15转/分钟 | 不支持 |
| GET/learningObjects/isMemberOfVisibleCatalogs | 15转/分钟 | 不支持 |
| POST /learningObjects/query | 70转/分钟 | 不支持 |

缺少已发布的编号不是无限访问。 没有自身限制的操作会为每个用户和HTTP方法共享一个请求预算，因此对使用相同方法的不同端点的调用会计算在相同的限制之下。 在提供时遵循Retry-After，并使用带限回退和抖动进行限制。 当列表结果和目标包含足够时，避免对每个信息卡进行单独的每条记录详细信息调用。

### 包括路径和字段

学习对象端点接受关系包括&#x200B;**实例**、**skills.skillLevel.skill**、**作者**&#x200B;和&#x200B;**必备学习对象**。 学习者详细信息请求也可以使用&#x200B;**注册**。 根据相关资源模型和当前角色验证更深入的路径。

示例：

```text
include=instances,skills.skillLevel.skill
include=instances.badge
include=prerequisiteLOs,subLOs
include=enrollment
```

对于学习对象&#x200B;**列表和POST查询**&#x200B;操作，**loResources**&#x200B;路径被标记为已弃用/不可访问；使用它（包括将其用作instances.loResources等嵌套路径）可能会被拒绝。 改为获取相应的详细信息/实例资源，并验证终结点的包含API引用。 不要仅因为图形中的其他地方存在模块关系，就承诺支持列出所有课程模块。

目录列表/详细信息请求发布&#x200B;**不包含参数**，即使目录字段列表公开页面关系也是如此。 不要仅仅因为包含出现在资源模型中就假定它已被接受。

需要选定字段时使用`fields[learningObject]=loType,localizedMetadata`。 检查Swagger API参考中的字段名称，并安全地处理其他值或不可用的值。 选择字段不会更改调用方的访问权限。

### 使用include来检索相关信息

> **注意：**&#x200B;示例使用示例ID和缩短的响应。 将ID替换为帐户中的值。 可用字段和相关信息取决于呼叫者的权限和帐户设置。

#### 添加包含之前要读取的JSON键

| 问题 | 单一资源响应 | 列表响应 |
| --- | --- | --- |
| 主要资源在哪里？ | **数据** | **data\[]**； data\[0]中的每个条目只是一个示例，而不是整个结果 |
| 这是什么资源？ | **data.type** | **data\[index].type** |
| 它的ID在哪里？ | **data.id** | **data\[index].id** |
| 普通字段值在哪里？ | **data.attribute** | **数据\[索引].特性** |
| 关系之间的联系在哪里？ | `data.relationships.<relationship>.data` | `data[index].relationships.<relationship>.data` |
| 哪些地方完全包括相关资源？ | 顶级&#x200B;**包含\[]** | 相同的顶级&#x200B;**包含\[]**，由所有主记录共享 |
| 学习对象的显示名称在哪里？ | **data.attributes.localizedMetadata\[].name** | **data\[index].attributes.localizedMetadata\[].name** |

关系的数据可以是&#x200B;**{type，id}**&#x200B;对象、此类对象的数组或null/空。 type/id链接对象不是完全相关的对象。 返回时，通过匹配included中的&#x200B;**类型和id**&#x200B;找到其完整属性，而不是使用included\[0]。 learningObject使用诸如技能、实例、作者和子学习对象之类的关系；localizedMetadata是一个属性，因此无法用`include`扩展。

#### 从干净的电话开始，然后有意扩展

1. 在不包含&#x200B;**的情况下调用支持的终结点**，并确认角色/帐户、主要数据类型、所需的属性以及实际返回的任何关系链接。
2. 如果所需关系不存在，不要立即得出不存在相关记录的结论。 某些默认/部分响应忽略链接。 在&#x200B;**相同角色**&#x200B;下Inspect引用中的资源模型，并确认终结点发布的包含。
3. 请求一个有效的关系名称，例如learningObject上的include=instances。 保持现有过滤器、排序、页面大小和角色不变。 如果没有查询参数，请使用&#x200B;**？include=...**；如果查询字符串已存在，请使用&#x200B;**\&amp;include=...**。
4. 读取主要资源的`relationships.<name>.data`。 通过对&#x200B;**(type，id)**&#x200B;解析所包含的平面数组的每个链接，然后读取匹配资源的属性。
5. Inspect匹配资源自己的关系或其字段列表。 使用点和&#x200B;**下一个关系名称**&#x200B;扩展原始包含路径，而不是其类型、ID或属性名称。
6. 仅对您实际需要的信息重复此操作。 包括路径深度上限为七段；语法有效的路径仍然不会覆盖权限、不可用数据、端点限制或功能配置。

这些示例会明确列出父路径和较深的路径，以提高可读性。 不要依赖包含的假定顺序。 较深的复合响应保持&#x200B;**在包括的最高级别平坦**；ALM不必将完整的技能对象嵌套在完整的skillLevel对象中。

#### 路径语法：仅关系名称

| 包含值 | 解释 |
| --- | --- |
| **实例，作者** | 主学习对象的两个同级关系 |
| **skills.skillLevel.skill** | 依次遵循学习对象技能、学习对象技能、技能级别和技能级别 |
| **实例。徽章** | 关注学习对象实例，然后关注每个实例的徽章关系 |
| **data.relationship.instances** | 错误： JSON响应容器键不包含 — 路径段 |
| **instances.attributes.state** | 错误：状态是在解析相关对象后要读取的属性 |
| **included.instances** | 错误：包含的是响应容器，而不是关系 |

逗号是指“也包括这个分隔的路径”。 点意味着“沿着这条关系链继续”。

#### 添加includes而不更改请求

添加`include`时保留原始筛选器、排序和页面大小。 更改包含路径时从第一页开始，并在阅读其余页面时保持相同的路径。

对于`POST /learningObjects/query`，将`include`添加到URL。 保持POST方法和JSON筛选器正文不变。

#### 缺少数据且不支持包含

- 干净响应上未包含正常键。 在干净的回应中，不存在任何关系联系，这并非一种普遍的“无关系”保证。
- 如果关系显式为null/空，则在此上下文中可能没有关联的记录。 如果存在有效链接但其完整对象缺失，请将其处理为未解析，而不是假定其属性存在。
- 具有关系的模型本身无法证明&#x200B;**此终结点/角色**&#x200B;支持的包含。 首先检查端点参数表。
- 不要通过多元化类型或拆分ID来构建后续端点。 仅对返回的资源系列和允许的角色或支持的相关链接使用单独记录的详细信息API。 在将持有者令牌发送到返回的URL之前，请强制执行已批准的原点和授权策略。
- 无效关系名称会生成MODEL\_PATH\_DOESNT\_EXIST；过深的路径会生成TOO\_LONG\_MODEL\_PATH。 其他端点限制可能会因BAD\_REQUEST而失败。 Inspect实际错误字段，而不是假设每个响应都具有平面错误属性。
- “包含”可以将允许的大页面减少到正常的10记录上限。 从page\[limit]=10开始并保留正常分页；包括相关集合不证明返回的每个相关记录都没有其自身的限制。
- 这些是只读形式的演练，不是已完成学习的证明、已获得的凭据、当前资格或公开公开数据的权限。

#### 目录API包含支持图

| 操作 | 包括已发布的对象 | Clean call / first expansion（清洁呼叫/首次扩展） | 有用的更深层路径或替代方案 |
| --- | --- | --- | --- |
| GET/目录 | 这两个角色都不是 | GET/catalogs？page\[limit]=10 | 读取目录属性；使用filter.catalogIds查询learningObjects以获取内容 |
| GET/catalogs/{id} | 这两个角色都不是 | GET/catalogs/123 | 其字段列表中的页关系不创建包含参数 |
| GET /learningObjects | 学习者和管理员 | 将include=skills添加到允许列表 | skills.skillLevel.skill； instances.badge；遵守列表限制 |
| /learningObjects/{id}GET | 学习者和管理员 | 将include=instances添加到学习对象详细信息 | instances.badge； skills.skillLevel.skill |
| /learningObjects/{id}/relatedLOsGET | 仅限学习者 | 将include=skills添加到相关列表 | skills.skillLevel.skill，具体取决于可见性 |
| GET/learningObjects/isMemberOfVisibleCatalogs | 这两个角色都不是 | 课程ID查询；直接布尔映射 | 不是JSON:API资源列表，并且不包含include参数 |
| POST /learningObjects/query | 仅限学习者 | 将包含添加到URL，而不是筛选器正文 | skills.skillLevel.skill；保持方法和过滤体为连续状态 |

学习对象的&#x200B;**目录**&#x200B;和&#x200B;**localizedMetadata**&#x200B;是属性，而不是要包含的关系。 请勿发送include=catalogs或include=localizedMetadata来请求目录定义/翻译。 读取attributes.localizedMetadata，并在需要目录定义时使用单独记录的目录读取。 即使端点模型包含一些关系，它也必须支持include。

#### 目录示例A：清除学习对象列表

本示例显示授权角色可见课程的一页。 所有值都具有说明性；默认输出可以不同。 主要资源类型是learningObject，而attributes.loType显示course。

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.loTypes=course&page[limit]=10&sort=name
```

```json
{
  "data": [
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
      }
    }
  ]
}
```

读取&#x200B;**data\[index].attributes.localizedMetadata\[]**，然后选择所需的区域设置以获取显示名称。 读取已存在的属性不需要包含。 简短的回应故意没有技能上的联系。 检查learningObject模型：其&#x200B;**技能**&#x200B;关系面向learningObjectSkill，而不是直接面向技能。

#### 目录示例B：包含技能标签记录

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.loTypes=course&page[limit]=10&sort=name&include=skills
```

```json
{
  "data": [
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
    }
  ],
  "included": [
    {
      "id": "course:77341_410",
      "type": "learningObjectSkill",
      "attributes": {
        "credits": 10
      }
    }
  ]
}
```

路径&#x200B;**data\[0].relationship.skills.data\[0]**&#x200B;标识learningObjectSkill记录。 Match type=learningObjectSkill和id=course：77341_410 included。 其&#x200B;**attributes.credits**&#x200B;描述了学习对象的贡献；它不是技能的名称。 要查找级别和技能定义，请遵循该资源的&#x200B;**skillLevel**&#x200B;关系，然后遵循skillLevel的&#x200B;**skill**&#x200B;关系。

#### 目录示例C：展开级别和技能定义

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.loTypes=course&page[limit]=10&sort=name&include=skills,skills.skillLevel,skills.skillLevel.skill
```

```json
{
  "data": [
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
    }
  ],
  "included": [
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

| 自 | 关系链接 | 匹配完整对象 | 读取值 |
| --- | --- | --- | --- |
| 每个主要学习对象 | relationship.skills.data\[] | learningObjectSkill，匹配ID | attributes.credits |
| 每个匹配的技能标记 | relationship.skillLevel.data | 技能级别，匹配ID | attributes.name / level |
| 每个匹配级别 | relationship.skill.data | 技能，匹配ID | attributes.name |

没有完整的技能对象嵌套在data\[0].relationship.skills.data\[0].skillLevel.skill中。 这些数据项是&#x200B;**标识符**，完整的对象在包含中保持平坦。

对每个学习对象和每个链接的技能标记重复这些步骤。 如果某个项目不在`included`中，则将其详细信息显示为不可用。 不要将缺失值视为零积分或缺失技能。

#### 另一个分支：学习对象实例上已配置的徽章

| 开始 | 首次扩展 | 更深入的扩展 | 含义 |
| --- | --- | --- | --- |
| 学习对象详细信息 | include=instances | include=instances，instances.badge | 实例配置及其配置的徽章定义 |
| 学习者学习对象详细信息 | include=enrollment | Inspect在扩展之前的仅学习者注册模式 | 个人注册，而不是帐户范围的花名册 |
| 学习对象列表/查询 | include=skills | include=skills，skills.skillLevel，skills.skillLevel.skill | 与技能级别对应的技能标签；仍存在列表限制 |

已配置的实例徽章不能证明学习者已获得这些徽章。 为获得的奖励使用相应的用户徽章阅读。 管理学习对象模型不发布仅学习者注册关系；请勿仅因为URL看起来相同而将学习者路径复制到管理员包含中。

**重要提示：**&#x200B;请勿在学习对象列表或POST查询中使用`loResources`或`instances.loResources`。 在需要模块信息时使用支持的详细信息或实例请求，并在Swagger API参考中检查其允许的关系。

#### 展开POST查询而不更改正文形状

干净的只读查询在平面JSON对象中具有筛选器，展开的查询添加包含在URL中。 下面是展开的窗体；要使其成为干净的窗体，请仅删除include查询参数，并保持方法/主体不变。

```http
POST https://learningmanager.adobe.com/primeapi/v2/learningObjects/query?page[limit]=10&sort=name&include=skills,skills.skillLevel,skills.skillLevel.skill
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

**请求正文示例(JSON)**

```json
{
  "filter.loTypes": [
    "course"
  ],
  "filter.catalogIds": [
    "123"
  ]
}
```

不要将include放在data.attributes中，或者将筛选器正文转换为JSON:API资源响应结构。 遵循返回的POST查询游标时，保留相同的正文/方法、角色、排序和包含。

## 资源字段和关系

以下字段表是两个已发布角色模型的快照。 **两者**&#x200B;表示在两个模型中都发布该字段，而不是每个学习对象都有一个非null值。 特征相关、学习对象类型特定、缺少和空值是正常值。

### 目录

资源具有顶级ID （字符串）、类型（目录）、属性和任何返回的关系链接。 目录状态词汇是&#x200B;**已启用/已禁用**，与学习对象的&#x200B;**已发布/已过期**&#x200B;词汇不同。

| 属性 | 类型 | 含义 |
| --- | --- | --- |
| `contentImageUrl` | 字符串 | 目录的内容图像URL |
| `dateCreated` | 字符串 | 创建目录的日期。 日期采用ISO 8601格式：yyy-MM-ddTHH:mm:ss.fffZ |
| `dateUpdated` | 字符串 | 目录的修改日期。 日期采用ISO 8601格式：yyy-MM-ddTHH:mm:ss.fffZ |
| `description` | 字符串 | 目录说明 |
| `imageUrl` | 字符串 | 目录的缩览图Url |
| `isDefault` | 布尔值 | 是默认目录吗？ |
| `isInternallySearchable` | 布尔值 | 是否可以在内部搜索目录？ |
| `isListable` | 布尔值 | 它是否可用于显示目的 |
| `name` | 字符串 | 目录名称 |
| `state` | 字符串 | 目录的当前状态。 可能的值为“已启用”和“已禁用” |
| `localizedMetadata` | 阵列 | localizationMetadata对象的数组：目录的本地化元数据 |

目录模型还公开&#x200B;**页**&#x200B;关系。 发布的目录操作都不包括。 目录资源是元数据，而不是其所包含每个课程的嵌入式列表。 要获取内容，请查询&#x200B;**/learningObjects？filter.catalogIds=...**&#x200B;并显式请求所需的学习对象类型。

不要将isListable、isInternallySearchable、isDefault和state视为可互换状态。 仅此一项不建立注册资格。 首选与显示区域设置和已记录应用程序回退相匹配的本地化元数据；目录名称和说明也以平面属性形式出现在已发布的模型中。

### 学习对象字段

顶级ID是带公共前缀的学习对象ID；类型为learningObject。 此表介绍了Swagger API参考中学习者属性和管理属性的并集。 嵌套对象有自己的字段列表；字段不会拼合到主页中。

| 属性 | 类型 | 角色 | 描述 |
| --- | --- | --- | --- |
| `adaptiveConfigs` | 阵列 | 管理员 | \[enforced] adaptiveConfig对象的数组：课程的每个（模块、用户 — 组）自适应规则的简单列表。 每个条目都使用必填标志将loResource绑定到用户组。 仅限管理员。 |
| `analysisLaunchUrl` | 字符串 | Prime 中的讲师 | 仅工作辅助，并且仅当loSubType为AI\_COACH时：LTI重新启动URL以查看以前生成的AI指导分析，或者空字符串（如果尚不存在） |
| `authorDetails` | 阵列 | Prime 中的讲师 | 作者对象数组：学习对象作者的详细信息 |
| `authorNames` | 阵列 | 两者 | 学习对象的作者名称。 还包括旧版作者 |
| `bannerUrl` | 字符串 | 两者 | 学习对象的横幅URL |
| `catalogLabels` | 阵列 | 两者 | \[enforced] catalogLabel对象的数组：与给定学习对象关联的目录标签 |
| `catalogs` | 阵列 | 两者 | \[强制]学习对象所属的目录 |
| `completionDateSameAsApprovalDate` | 布尔值 | 两者 | 完成日期是否与审批日期相同 |
| `creditDuration` | 编号 | Prime 中的讲师 | 学习对象的积分持续时间。 原始数值，其单位由帐户命名法定义。 |
| `dateCreated` | 字符串 | 两者 | 学习对象的创建日期。 日期采用ISO 8601格式：yyy-MM-ddTHH:mm:ss.fffZ |
| `datePublished` | 字符串 | 两者 | 学习对象的发布日期。 日期采用ISO 8601格式：yyy-MM-ddTHH:mm:ss.fffZ |
| `dateUpdated` | 字符串 | 两者 | 学习对象的修改日期。 日期采用ISO 8601格式：yyy-MM-ddTHH:mm:ss.fffZ |
| `downloadable` | 布尔值 | 两者 | 学习对象是否可下载。 |
| `duration` | 整数 | Prime 中的讲师 | 学习对象的持续时间（秒）。 目前，此字段表示课程中所有自学模块的总持续时间。 |
| `effectiveModifiedDate` | 字符串 | 两者 | 修改学习对象时的上次日期。 |
| `effectivenessData` | 字符串 | 两者 | \[实施]学习对象的效果数据 |
| `effectivenessIndex` | 整数 | 两者 | 学习对象效果指标 |
| `enrollmentType` | 字符串 | 两者 | 学习对象的注册类型。 自助注册、经理指派、经理审批和自动注册 |
| `extensionOverrides` | 阵列 | 两者 | \[enforced] nativeExtension对象的数组：学习对象中的扩展覆盖 |
| `externalSkillNames` | 阵列 | 两者 | 与学习对象关联的外部技能名称 |
| `gracePeriod` | 整数 | 两者 | 认证的宽限期 |
| `gradebookAllModules` | 布尔值 | 两者 | gradebook是否适用于课程中的所有模块 |
| `gradebookEnabled` | 布尔值 | 两者 | 是否为该课程启用gradebook |
| `gradebookPassingScore` | 整数 | 两者 | 为课程分级簿配置的及格分数 |
| `gradebookVisibleLearner` | 布尔值 | 两者 | 课程学习者是否看见Gradebook |
| `hasOptionalLoResources` | 布尔值 | 两者 | 给定学习对象的学习对象是否具有任何可选模块 |
| `hasPreview` | 布尔值 | 两者 | 学习对象是否包含预览模块 |
| `imageUrl` | 字符串 | 两者 | 学习对象的缩略图URL |
| `instanceSwitchEnabled` | 布尔值 | 两者 | 如果帐户启用了实例切换 |
| `isAdaptive` | 布尔值 | 两者 | 学习对象是否自适应 |
| `isAlternateComplete` | 布尔值 | Prime 中的讲师 | 该学习对象是否已被另一个学习对象完成 |
| `isBookmarked` | 布尔值 | 两者 | 学习对象是否已添加书签。 |
| `isEnhancedLP` | 布尔值 | 两者 | 学习计划是否为增强学习计划 |
| `isExternal` | 布尔值 | 两者 | 学习对象是内部还是外部 |
| `isMqaEnabled` | 布尔值 | 两者 | 是否启用多次测试尝试 |
| `isPrerequisiteEnforced` | 布尔值 | 两者 | 预修学习对象的顺序是否在学习对象中强制执行 |
| `isSubLoOrderEnforced` | 布尔值 | 两者 | 子学习对象的顺序是否在学习对象中强制执行 |
| `localizedMetadata` | 阵列 | 两者 | localizationMetadata对象的数组：所有本地化的字符串，如名称、说明、概述 |
| `loFormat` | 字符串 | 两者 | 学习对象的交付类型，例如在线/混合/F2F/活动/VC |
| `loResourceCompletionCount` | 整数 | 两者 | 完成课程所需消耗的最少loResource数量 |
| `loSubType` | 字符串 | 两者 | 学习对象的类型，例如基于联机、F2F、混合、VC或活动 |
| `loType` | 字符串 | 两者 | 学习对象的类型，例如课程、学习计划、认证、工作辅助 |
| `moduleResetEnabled` | 布尔值 | 两者 | 为此帐户启用模块进度重置 |
| `modulesMandatory` | 布尔值 | 两者 | 认证的必修模块 |
| `multienrollmentEnabled` | 布尔值 | 两者 | 如果帐户启用了多注册 |
| `prequisiteConstraints` | 阵列 | 两者 | \[enforced]先决条件对象数组：先决条件是可选的还是必需的。 API字段名称拼写为prequisiteConstraints |
| `price` | 编号 | 两者 | 学习对象的价格 |
| `products` | 阵列 | 两者 | \[已弃用] \[已强制]推荐产品对象数组：学习对象的推荐产品 |
| `rating` | 对象 | 两者 | rating object（评级对象）：学习对象的评级 |
| `recurred` | 布尔值 | 两者 | 认证是否已重复出现 |
| `recurringMonths` | 整数 | 两者 | 认证的重复月份 |
| `recurVersion` | 整数 | 两者 | 认证的重复版本 |
| `retireOn` | 字符串 | 两者 | 停用学习对象的日期。 日期采用ISO 8601格式：yyy-MM-ddTHH:mm:ss.fffZ |
| `roles` | 阵列 | 两者 | \[已弃用] \[已强制]推荐角色对象数组：学习对象的推荐角色 |
| `rootCertificationId` | 字符串 | 两者 | 这是链的根证书的ID。 此属性仅适用于认证loType |
| `sections` | 阵列 | 两者 | \[enforced]章节对象数组：学习计划中的章节 |
| `showAggregatedResources` | 布尔值 | 两者 | 显示在学习计划级别汇总的组成课程资源 |
| `state` | 字符串 | 两者 | 学习对象的当前状态。 可能的值为“已发布”和“已过期” |
| `tags` | 阵列 | 两者 | 与学习对象关联的标签 |
| `unenrollmentAllowed` | 布尔值 | 两者 | 是否允许学习者自行取消注册 |
| `uniqueId` | 字符串 | 两者 | 作者/管理员为学习对象分配的唯一ID |
| `whoShouldTake` | 阵列 | 两者 | 有关学习对象适用对象的说明。 目前仅限于课程 |

### 学习对象关系

| 关系 | 角色 | 目标/发布的含义 |
| --- | --- | --- |
| `alternateCompletions` | Prime 中的讲师 | learningObject：此学习对象替代完成的学习对象。 仅返回最新的此类学习对象。 |
| `authors` | 两者 | 用户：学习对象的作者 |
| `enrollment` | Prime 中的讲师 | learningObjectInstanceEnrollment：用户此学习对象的主要注册ID。 |
| `instances` | 两者 | \[enforced] learningObjectInstance：与学习对象关联的实例 |
| `prerequisiteLOs` | 两者 | \[enforced] learningObject：学习对象的先决条件 |
| `recommendationProducts` | 两者 | recommendationProduct：学习对象的推荐产品 |
| `recommendationRoles` | 两者 | recommendationRole：学习对象的建议角色 |
| `skills` | 两者 | learningObjectSkill：与学习对象关联的技能。 对于学习计划或认证，它会提供所有Sub-LO技能。 |
| `subLOs` | 两者 | \[enforced] learningObject：此学习对象包含的子学习对象。 |
| `supplementaryLOs` | 两者 | \[enforced] learningObject：学习对象的补充工作辅助内容 |
| `supplementaryResources` | 两者 | \[强制]资源：学习对象的补充内容 |

**重要解释说明：**

- learningObject **上没有**&#x200B;平面名称属性。 读取localizedMetadata\[].name。 选择所需的区域设置，然后选择应用程序/帐户备用；不要假定数组位置零始终与学习者的语言匹配。
- `catalogLabels`描述标签，而`catalogs`描述目录成员资格信息。 也没有理由添加`include=catalogs`。 当您需要目录定义的详细信息时，可通过支持的目录端点检索目录定义。
- duration为秒，目前描述为组合的自定进度模块持续时间。 对于课堂/混合学习来说，它不能保证全天候持续。 creditDuration具有帐户定义的命名单位；如果未检查该配置，请不要将其标记为seconds。
- 注册是学习者的主要注册关系，不是组织范围的花名册，也不是完整的多实例注册历史记录。 对于多注册工作流程，请参阅单独的实例/注册API。
- isExternal对于学习对象而言是出于学习对象的外部性质；它不是学习者的内部/外部用户分类。
- API拼写&#x200B;**prequisiteConstraints**&#x200B;是已发布的字段名称。 请将其完全保持为已发布，不要在您自己的代码中将其重命名为prerequisiteConstraints。
- 引用标记了多个属性/关系&#x200B;**\[强制]**。 除非使用`enforcedFields`查询参数请求强制字段，例如`enforcedFields[learningObject]=catalogLabels`（一种资源类型的字段名称列表，以逗号分隔），否则该字段将保留在响应之外。 某些加标签的字段仍然没有被请求返回，因此将它们视为可选字段。 不要推断每个引用的关系在包含中始终有一个完整对象，或者每个数组都被填充。 防御性地分析。
- 产品和角色在引用中标记为已弃用。 偏好新集成的recommendationProducts和recommendationRoles关系。
- “成绩单”字段描述课程配置。 可见的gradebookEnabled字段不是学习者等级报告；学习者显示还取决于课程和帐户可见性设置。
- extensionOverrides和启动相关的URL取决于功能。 不要将任意返回的文本/HTML作为代码执行，也不要将存储的启动URL视为永久公共URL。

### 示例使用的支持资源

| 资源 | 关键属性/关系 | 为什么它很重要 |
| --- | --- | --- |
| 学习对象实例 | startDate、enrollmentDeadline、completionDeadline、unenrollmentDeadline、seatLimit、state、timeZoneCode、locale、localizedMetadata；徽章、learningObject、loResources、subLoInstances | 课程定义未包含每个可操作的会话/实例详细信息 |
| learningObjectSkill | 积分、学习对象ID、类型、技能级别 | 学习对象与其贷记技能级别之间的链接 |
| 技能级别 | 名称、级别、最大积分；技能、徽章 | 可让您解析技能名称/级别和配置的技能徽章 |
| 技能 | 通过skills.skillLevel.skill获得的技能定义 | 技能筛选使用配置值，而不是推断出的课程标题关键字 |
| 用户 | 作者用户通过作者联系 | 作者姓名和用户记录不必与所有旧版/外部作者表示相同 |
| learningObjectInstanceEnrollment | 学习者注册/进度呈现 | 与学习对象分开的资源；仅在学习者学习对象关系上下文中发布 |
| 徽章 | 已通过实例或技能级别达到已配置的徽章定义 | 配置不证明当前学习者已获得配置 |
| 目录标签 | name、description、mandatory、values、catalogLabelValueIds | 标签定义/值不同于目录成员资格 |

## 端点1：GET/目录

**用途：**&#x200B;列出目录定义。 **角色：**&#x200B;学习者:read和管理员:read。 **返回：**&#x200B;目录资源的数据数组。 **包含：**&#x200B;未发布。 **请求正文：**&#x200B;无。

### 参数

| 参数 | 类型 | 必需/默认 | 角色 | 含义/允许的值 |
| --- | --- | --- | --- | --- |
| `page[offset]` | 整数 | 可选；`0` | 两者 | 要在页面中显示的记录的起始索引 |
| `page[limit]` | 整数 | 可选；`10` | 两者 | 每页显示的最大记录数。 API引用最多声明了10页；未使用`include`时，可以接受较大的页面（最多100页） |
| `sort` | 字符串 | 可选；`"name"` | 两者 | 要应用于结果的排序类型。 允许： `name`、`-name`、`dateCreated`、`-dateCreated`、`dateUpdated`、`-dateUpdated` |
| `ids` | 阵列 | 可选 | 两者 | 正在为其请求数据的目录的ID。 最多10个ID |

一般排序描述提到了推荐分数，但目录排序仅限于上面允许的实际目录值。 请勿在此处发送 — recommendationScore。

### 学习者与管理员

学习者请求与该学习者可见的目录相交；ID不会绕过此检查。 管理请求使用管理上下文，可能与学习者结果不同。 不要将此端点描述为每个令牌的无限制帐户范围目录列表。 不应将目录的“已禁用”状态或演示文稿标志与学习者的权限结果混淆。

### 解决请求错误

1. 检查响应状态/消息，并按照[排除错误](#troubleshoot-errors)中的匹配步骤操作。 在重试之前确认终结点权限并请求示例。
2. 让管理员确认学习者组的目录状态、内容和内部共享。
3. 仅当问题涉及目录中的内容时，才要求作者检查出版物。

### 示例

```http
GET https://learningmanager.adobe.com/primeapi/v2/catalogs?page[offset]=0&page[limit]=10&sort=name
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/catalogs?ids=123,124&sort=-dateUpdated
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### 说明性回复

```json
{
  "data": [
    {
      "id": "123",
      "type": "catalog",
      "attributes": {
        "name": "Engineering Learning",
        "description": "Engineering courses and paths",
        "state": "Enabled",
        "isDefault": false,
        "isListable": true,
        "isInternallySearchable": true,
        "dateCreated": "2026-10-01T10:00:00.000Z",
        "dateUpdated": "2026-11-10T09:00:00.000Z"
      }
    }
  ]
}
```

此缩写响应省略了可选字段和分页元数据。 没有匹配可见目录的学习者可能会收到一个空的成功列表。 批处理筛选器返回的记录可能少于请求的记录；将返回的ID与您请求的ID进行比较，而不是假定位置对应关系。

### 错误的请求和警告

使用支持的排序、非负页面值，并且不超过10个ID。 允许列表之外的`sort`值返回`FIELD_TYPE_INCORRECT`。 从`page[limit]=10`开始，尤其是在添加`include`时。 按照终结点的分页说明检索其他结果。

## 终结点2：检索一个目录的元数据。

**GET/目录/{id}**

**目的：**&#x200B;检索一个目录的元数据。 **角色：**&#x200B;学习者:read和管理员:read。 **返回：**&#x200B;数据下的一个目录资源。 未为此操作发布&#x200B;**include/pagination/sort/body：**。

| 参数 | 位置 | 类型 | 必填项 | 含义 |
| --- | --- | --- | --- | --- |
| ID | 路径 | 字符串 | 是 | 从API获取的目录ID |

学习者和管理员令牌均可检索目录详细信息。 学习者访问权限遵循目录的共享规则。 知道目录ID不会授予对该目录的访问权限。

```http
GET https://learningmanager.adobe.com/primeapi/v2/catalogs/123
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

管理员请求使用相同的路径和管理员:read令牌。 “成功”返回相同的目录模型，但访问上下文可能不同。

**错误警告：**&#x200B;不承诺对未知或不可访问的目录使用统一的404。 对于学习者，不可见或未知的目录返回HTTP 400，并出现一般错误，如`ERROR_INTERNAL`或`ERROR_OTHER`。 此条件不是临时的，因此请更正ID或目录的共享，而不是重试同一请求。 对缺失目录的一般管理员详细信息请求会返回标题为`Object doesn't exist`的HTTP 400 `OBJECT_DOESNT_EXIST`。 学习者可见性失败使用标题为`An internal error occurred`的HTTP 400 `ERROR_INTERNAL`；这些是不同的条件。 在响应提供足够信息的地方处理未授权(401)、格式错误的输入、不可访问/丢失的数据和一般故障。 希望通过学习者的/catalogs列表进行发现，而不是探测ID。

要列出属于此目录的内容，请使用/learningObjects和filter.catalogIds；此详细信息调用不会嵌入每个学习对象。

### 解决请求错误

1. 检查响应状态/消息，并按照[排除错误](#troubleshoot-errors)中的匹配步骤操作。 在重试之前确认终结点权限并请求示例。
2. 请让管理员确认目录及其目标受众。
3. 使用该角色的目录列表返回的ID；不要通过扩大共享范围来修复猜测的ID。

## 端点3：GET/learningObjects

**用途：**&#x200B;列出/查询学习对象。 **角色：**&#x200B;学习者:read和管理员:read，筛选器和结果截然不同。 **返回：**&#x200B;包含learningObject资源、可选包含资源和提供的分页/元的数据数组。 **默认学习对象类型：仅限**&#x200B;课程。 **正文：**&#x200B;无。

### 完成已发布的查询参数矩阵

| 参数 | 类型 | 必需/默认 | 角色 | 含义/允许的值 |
| --- | --- | --- | --- | --- |
| `include` | 字符串 | 可选 | 两者 | 要随每个学习对象返回的其他相关资源（请参阅[使用include检索相关信息](#use-include-to-retrieve-related-information)） |
| `page[cursor]` | 字符串 | 可选 | 两者 | 上一页返回的光标，用于继续同一请求 |
| `page[limit]` | 整数 | 可选；`10` | 两者 | 每页显示的最大记录数。 API引用最多声明了10页；未使用`include`时，可以接受较大的页面（最多100页） |
| `filter.loTypes` | 阵列 | 可选；`"course"` | 两者 | 根据学习对象的类型进行筛选。 允许： `course`、`learningProgram`、`jobAid`、`certification` |
| `filter.catalogIds` | 阵列 | 可选 | 两者 | 筛选结果的目录ID |
| `filter.learnerState` | 阵列 | 可选 | Prime 中的讲师 | 根据学习者状态进行筛选。 允许： `enrolled`、`completed`、`started`、`notenrolled` |
| `filter.bookmarks` | 布尔值 | 可选 | 两者 | 是否根据书签进行筛选。 选择此项时，除了`page[limit]`、`page[cursor]`和`include`之外，其他筛选器或字段均不适用 |
| `sort` | 字符串 | 可选；`"name"` | 两者 | 要应用于结果的排序类型。 学习者： `name`、`date`、`dateCreated`、`dateEnrolled`、`-name`、`-date`、`dueDate`、`-dateCreated`、`-dateEnrolled`、`effectiveness`、`rating`、`-rating`、`-recommendationScore`；管理员： `name`、`date`、`-name`、`-date`、`dueDate`、`effectiveness`、`rating`、`-rating` |
| `filter.cityName` | 阵列 | 可选 | Prime 中的讲师 | 用于筛选结果的确切城市名称 |
| `filter.lo.locationId` | 阵列 | 可选 | Prime 中的讲师 | 按位置ID（帐户默认区域设置）筛选学习对象。 接受一个或多个分层路径值：仅限国家/地区、国家/地区或国家/地区、国家/地区、城市。 Id由/data/filters？type=structuredLocations返回。 |
| `filter.announcedGroups` | 阵列 | 可选 | Prime 中的讲师 | 用于筛选结果的公告组ID |
| `filter.skillName` | 阵列 | 可选 | Prime 中的讲师 | 用于筛选结果的确切技能名称 |
| `filter.skill.level` | 阵列 | 可选 | Prime 中的讲师 | 用于筛选结果的确切技能级别 |
| `filter.tagName` | 阵列 | 可选 | Prime 中的讲师 | 用于筛选结果的准确标签名称 |
| `language` | 阵列 | 可选 | Prime 中的讲师 | 要考虑的语言，例如en、fr、ja |
| `ids` | 阵列 | 可选 | 两者 | 为其请求数据的学习对象ID。 提供此字段时，不遵守`page[limit]`和`page[offset]`。 最多10个ID |
| `filter.duration.range` | 阵列 | 可选 | Prime 中的讲师 | 以逗号分隔的持续时间范围，例如`filter.duration.range=0-200,300-1200` |
| `filter.priceRange` | 阵列 | 可选 | Prime 中的讲师 | 以逗号分隔的价格范围，例如`filter.priceRange=0-200,300-1200` |
| `filter.price` | 字符串 | 可选 | Prime 中的讲师 | 设置`filter.price=paid`仅获取付费学习对象，或设置`filter.price=free`获取免费学习对象。 允许： `free`，`paid` |
| `filter.loFormat` | 阵列 | 可选 | Prime 中的讲师 | 一个或多个要应用为过滤器的传递类型。 允许： `Activity`、`Blended`、`Classroom`、`Self Paced`、`Virtual Classroom` |
| `filter.jobAidType` | 字符串 | 可选 | Prime 中的讲师 | 按工作辅助类型筛选学习对象（仅适用于筛选工作辅助时）。 允许的： `AI_COACH` |
| `filter.ignoreHigherOrderLOEnrollment` | 布尔值 | 可选 | Prime 中的讲师 | 设置`filter.ignoreHigherOrderLOEnrollment=true`以列出学习者注册的高阶学习对象中的课程。 默认值为false：对于属于高阶学习对象（学习者未注册）的课程，系统不会列出这些课程 |
| `filter.ignoreEnhancedLP` | 布尔值 | 可选；`true` | 两者 | 设置`filter.ignoreEnhancedLP=false`以列出增强的学习计划；默认值为true |
| `sortLanguage` | 阵列 | 可选 | 两者 | 搜索结果应按语言排序的顺序。 与name等排序参数一起使用。 最多可以传递4个值 |
| `filter.creationDate.range` | 阵列 | 可选 | 两者 | CreationDate时间范围筛选器。 只能传递一个时间范围，作为数组[startTime、endTime]；开始时间和结束时间都必须采用ISO 8601格式 |
| `filter.excludeAdaptiveLps` | 布尔值 | 可选 | 两者 | 从搜索结果中排除自适应学习计划 |
| `filter.alternateCompleteLo.mode` | 字符串 | 可选 | 两者 | 根据替代完成状态筛选学习对象。 允许： `union`（包括正常结果的备用完整学习对象）、`intersection` （仅返回备用完整学习对象） |
| `filter.alternateCompleteLo.exclude` | 字符串 | 可选 | 两者 | 从替代完成结果中排除学习者状态。 仅在设置`filter.alternateCompleteLo.mode`时适用。 允许的： `completed` |

数组查询值通常以逗号分隔。 使用URL编码器；不要在id中发送JSON数组文本。 POST查询改用真正的JSON数组。

### 选择排序顺序

| 排序 | Prime 中的讲师 | 管理员 |
| --- | --- | --- |
| name / -name | 支持；本地化名称行为可以使用sortLanguage | 已发布/受支持；请勿假定学习者语言排名行为 |
| 日期/ — 日期 | 已发布的日期排序别名 | 按上次更新日期排序；不要替换文字的dateUpdated排序令牌，因为它不在学习对象列表的允许值中 |
| dateCreated / -dateCreated | 已发布；当loTypes中包含jobAid时拒绝 | 不在管理员排序允许的值中 |
| dueDate | 需要明确learnerState子集为enrolled/started/completed | 虽然显示在API参考中，但管理员不支持它；响应在其元数据中报告SORT\_FIELD\_NOT\_SUPPORTED，因此它不是可用的管理员到期日期顺序 |
| dateEnrolled / -dateEnrolled | 需要明确learnerState子集为enrolled/started/completed | 不在管理员排序允许的值中 |
| 有效性 | 已发布 | 已发布 |
| rating / -rating | 已发布 | 已发布 |
| -recommendationScore | 仅限学习者；需要相关推荐功能/数据 | 未发布 |

不要为每个排序依据约定添加减号： **-dueDate**&#x200B;和&#x200B;**-effectiveness**&#x200B;未列出。 对于dueDate或enrollment-date排序，省略learnerState是不够的；隐式状态集包括notenrolled，并可以触发INCORRECT\_FIELD\_VALUE。 使用filter.learnerState=enrolled，started，completed。 允许列表之外的排序值返回FIELD\_TYPE\_INCORRECT。

### 特定于角色的筛选注意事项

- 学习者搜索尊重学习者可见性。 它不会仅仅因为提供了filter.catalogIds或id而公开所有帐户内容。
- 在管理员学习对象列表请求中，面向学习者的筛选器为&#x200B;**被忽略，而不是被拒绝**。 对于管理员令牌，`filter.tagName`、`filter.skillName`、`filter.learnerState`、`filter.cityName`、`filter.priceRange`、`filter.duration.range`、`filter.loFormat`和`language`不会缩小结果范围，因此依赖于它们的导出将返回未使用HTTP 200进行筛选。 只有角色表中的管理员参数（如`filter.loTypes`、`filter.catalogIds`、`ids`、`sort`和分页）生效。 将其他过滤器应用于应用程序中返回的记录。 即使筛选器无效，仍使用HTTP 400拒绝某些无效值： `filter.learnerState`、`filter.loFormat`或`filter.price`无效（标题`Field Type incorrect`）和`filter.duration.range`格式不正确（消息“范围无效”）。 接受并忽略格式错误的`filter.tagName`、`filter.skillName`、`filter.cityName`、`filter.priceRange`或`language`值。
- **重要提示：**&#x200B;不要依赖`sortLanguage`、`filter.creationDate.range`、`filter.excludeAdaptiveLps`或`filter.alternateCompleteLo.mode` / `filter.alternateCompleteLo.exclude`来缩小管理员学习对象列表结果的范围。 使用支持的管理员过滤器或过滤应用程序中的授权结果。 在不需要这些选项时，从管理员请求中删除这些选项，因为无效值（例如，格式不正确的`filter.creationDate.range`或超过四个`sortLanguage`值）仍会用HTTP 400拒绝，即使该选项无效。
- filter.ignoreEnhancedLP默认为true，并且适用于这两个角色。 要请求增强的学习计划，请发送filter.loTypes=learningProgram和filter.ignoreEnhancedLP=false。 这仍然不会覆盖帐户权限或功能可用性。
- filter.ignoreHigherOrderLOEnrollment是组成课程的学习者搜索控件。 如果父级学习计划或认证学习对象中嵌入的课程缺失，请检查父级注册情况和此设置；请勿将其视为访问权限。
- filter.bookmarks=true选择单独的个人书签路径，并且不限于一个角色。 请勿与其他滤镜合并。 该API拒绝与目录、learnerState、技能、标签、语言、id、持续时间、价格、交付类型、父学习计划或认证注册以及自适应排除过滤器(`INCORRECT_FIELD_VALUE`)的组合。 其他参数（如`filter.loTypes`、`sort`和`filter.ignoreEnhancedLP`）将被静默忽略，而不是拒绝。 此路径上的光标是一个数字，并且页面可以是短页或空页，因此继续直到不返回光标。 公共描述的页面\_偏移措辞是一般性的；此操作将发布页面\[光标]。
- ids选择直接查找路径。 这不是要求过滤后的搜索交叉点的方法；会绕过多个搜索过滤器/排序路径。 最多提取10个已知ID，然后检查返回的ID和错误。 不要假定响应顺序等于输入顺序。 对于学习者而言，会在结果中自动保留未知或错误ID，而不会报告这些ID。 对于管理员，不会根据学习者可见性检查ID，也不会返回光标。
- 此操作中没有自由文本q/query参数。 当需要全文搜索时，请使用单独记录的Search API；按照记录的字段POST/learningObjects/query过滤器，而不是自由文本搜索。

### 筛选语法和依赖项

| 滤镜系列 | 正确解释 | 常见错误 |
| --- | --- | --- |
| filter.loType | 课程，学习计划，认证，工作辅助；默认课程 | 假设默认情况下返回所有这四个参数，或者使用learningPath |
| filter.learnerState | 已注册、已开始、已完成、未注册 | 使用UI文本，如“进行中”或“未注册” |
| filter.duration.range | 数字范围的数组/列表，例如0-200,300-1200；学习对象持续时间以秒为单位。 负边界变为0且反向边界被交换；非数值返回BAD\_REQUEST“无效范围” | 传递时间戳或将实时会话壁钟长度视为与自定节奏持续时间相同 |
| filter.priceRange | 确切的参数拼写；数字范围 | 使用拼写错误的表单filter.price.range |
| filter.price | 免费或付费 | 将可见的付费项目视为已购买或可自动注册 |
| filter.loFormat | 活动、混合、教室、自学、虚拟教室 | 假定输出loFormat值是发布的允许输入值 |
| filter.skillName / filter.tagName | 配置确切的名称 | 需要姓名的通过技能ID |
| filter.skill.level | 已配置的级别值 | 假设级别编号本身标识一个全局技能级别 |
| filter.cityName | 有效的帐户城市值 | 发明城市；拒绝未知值 |
| filter.lo.locationId | 帐户 — 默认 — 区域设置层次结构值：国家/地区、国家/地区\|州、国家/地区\|州\|城市 | 传递教室名称或发明数字位置ID；通过/data/filters？type=structuredLocations发现值 |
| filter.declainedGroups | 此学习者可用的公告组ID | 将其视为对任何任意帐户用户组的过滤器 |
| 语言 | 学习者搜索考虑的语言，例如en、fr | 假定它平移元数据或更改授权 |
| sortLanguage | 语言排序首选项，最多4个；示例：fr-FR。 拒绝不支持的值 | 将其与本地化的Metadata区域设置字符串（如fr\_FR）混淆，或假定它创建转换 |
| filter.creationDate.range | 在一个范围内恰好两个ISO 8601时间戳 | 超过两个值、无效时间戳、反向边界或将其用作自修改筛选器 |
| filter.jobAidType | AI\_COACH；对jobAid查询有意义 | 希望课程查询变成AI指导工作辅助 |
| filter.alternateCompleteLo.mode | 替代完成结果与正常结果的并集或交集 | 将此视为完成更改 |
| filter.alternateCompleteLo.exclude | 仅发布completed；还必须设置模式 | 提供无模式排除 |

使用非负值、格式良好的范围边界并在本地对其进行验证。 某些格式不正确的值将被拒绝，而某些筛选器值可能规范化或未应用，具体取决于角色/路径。 仅HTTP 200不能证明拼写错误/不受支持的过滤器按预期限制数据。

### 学习者示例

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.catalogIds=123&filter.loTypes=course,learningProgram,certification,jobAid&filter.ignoreEnhancedLP=false&page[limit]=10&include=instances,skills.skillLevel.skill&sort=name
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.loTypes=course&filter.learnerState=enrolled,started,completed&sort=dueDate&page[limit]=10
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.bookmarks=true&page[limit]=10&include=instances
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

要读取列出的课程中学习者的个人注册，请在学习对象详细信息请求（端点4）上使用`include=enrollment`。

### 管理员示例

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.catalogIds=123&filter.loTypes=course,learningProgram,certification,jobAid&filter.ignoreEnhancedLP=false&sort=-date&page[limit]=10
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?ids=course:77341,learningProgram:9102&include=instances
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

管理员请求不是学习者特定的可用性审核，不会返回仅学习者注册关系。 对该问题使用相关学习者上下文或单独记录的管理注册/报告操作。

### 响应和空结果

每个列表元素使用第5节中的学习对象结构。 包含的资源通过类型和ID连接。 学习者结果可能包括一个计数；不要假定每个管理列表都包含一个相同的计数或始终等于data.length。 成功创建空页面可能表示没有匹配的可访问内容，而不是坏标记。

### 典型故障

允许的值错误、ID无效、ID过多、分页无效/负值、包含路径错误、已弃用/无法访问的loResources路径、城市/公告筛选器无效、书签不兼容、四种以上排序语言、日期范围无效、没有适当learnerState的截止/注册日期排序以及不支持的工作辅助创建日期排序。 请参阅第14节中的错误表和错误请求示例。

### 解决请求错误

1. 检查响应状态/消息，并按照[排除错误](#troubleshoot-errors)中的匹配步骤操作。 在重试之前确认终结点权限并请求示例。
2. 让管理员检查目录>内容和共享。
3. 让作者确认出版物、实例可用性、标签/技能和请求的语言条目。

## 终结点4：获取一个学习对象定义和选定的相关资源

**GET/learningObjects/{id}**

**目的：**&#x200B;一个学习对象定义和选定的相关资源。 **角色：**&#x200B;学习者:read和管理员:read。 本指南涵盖这两个权限。 此处不涉及API定义中显示的其他角色范围，并不意味着这些角色可以调用其他六个操作。

| 参数 | 位置 | 必填项 | 含义 |
| --- | --- | --- | --- |
| ID | 路径 | 是 | 公共学习对象ID，例如课程：77341 |
| 包括 | 查询 | 否 | 有效职责的有效学习对象关系路径 |

没有为此操作发布列表过滤器、排序或分页。 无法通过添加用户ID将详细阅读转换为特定于学习者的管理员阅读。

### 学习者示例

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341?include=instances,instances.badge,skills.skillLevel.skill,enrollment,prerequisiteLOs
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### 管理员示例

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341?include=instances,instances.badge,skills.skillLevel.skill,prerequisiteLOs
Authorization: Bearer <admin-token>
Accept: application/vnd.api+json;charset=UTF-8
```

已检查学习者访问权限的可见性。 不可见学习对象可能会报告为OBJECT\_DOESNT\_EXIST，而不是公开是否存在隐藏记录。 管理员读取操作仍在授权帐户内进行，而不是跨帐户进行，并且不会仅通过包含这些字段来获取仅学习者字段。

使用此操作可在列表之后加载选定的详细信息页，而不是为每个列表卡发出一个详细信息调用。 要检查已配置的徽章，请遵循instances.badge；要检查&#x200B;**已获得**&#x200B;徽章，请使用不属于此系列的userBadge端点。

### 典型故障

裸数字ID、错误的前缀/大小写、错误的学习对象ID、无效的包含路径、包含过深、错误的帐户/区域、未知或不可访问的学习对象以及角色/范围不足。 缺少/不可见学习对象错误通常将HTTP 400与OBJECT\_DOESNT\_EXIST一起使用，而不是REST样式404。 有关实际错误响应结构的警告，请参见第14节。

### 解决请求错误

1. 检查响应状态/消息，并按照[排除错误](#troubleshoot-errors)中的匹配步骤操作。 在重试之前确认终结点权限并请求示例。
2. 要求管理员确认学习者有权访问所需的目录/内容。
3. 让作者检查出版物、生命周期以及所选课程或学习计划实例。

## 端点5：检索已验证学习者的相关学习对象

**GET/learningObjects/{id}/relatedLOs**

**目的：**&#x200B;检索经过身份验证的学习者的相关学习对象。 **范围：仅限**&#x200B;学习者:read。 Swagger API引用不支持&#x200B;**管理员：**。 **返回：**&#x200B;学习对象列表，可选包括资源和meta.count。

### 参数

| 参数 | 类型 | 必需/默认 | 角色 | 含义/允许的值 |
| --- | --- | --- | --- | --- |
| `include` | 字符串 | 可选 | Prime 中的讲师 | 要随每个学习对象一起返回的其他相关资源 |
| `limit` | 整数 | 可选；`5` | Prime 中的讲师 | 将返回的相关学习对象数量的上限 |
| `id` | 字符串 | 必填项 | Prime 中的讲师 | 为其请求数据的学习对象的ID，取决于学习者的权限 |
| `type` | 字符串 | 可选；`"recommendations"` | Prime 中的讲师 | 要获取的相关学习对象的类型。 `recommendations`返回推荐的学习对象，而`learningPrograms`返回相关的学习计划。 允许： `recommendations`，`learningPrograms`，`sourceAlternateLOs` |

### 关系模式

| 类型 | 含义 | 依赖项/注意事项 |
| --- | --- | --- |
| recommendations | 建议的相关学习对象；默认 | 推荐数据必须存在。 候选学习者是学习者可以看到且开放注册的学习对象；已包含在源学习计划或认证中的课程，以及嵌入在另一个学习计划中的学习计划将被删除 |
| 学习计划 | 相关学习计划 | 取决于实际配置的关系和学习者可见性；不是推荐内容的同义词 |
| sourceAlternateLOs | 可完成目标学习对象的可见源替代学习对象 | 仅接受课程和学习计划目标。 必须存在替代完成配置。 最多考虑50个可见替代字 |

### 解决请求错误

1. 检查响应状态/消息，并按照[排除错误](#troubleshoot-errors)中的匹配步骤操作。 在重试之前确认终结点权限并请求示例。
2. 让管理员确认学习者可见性和相关推荐功能。
3. 让作者检查已发布的项目、技能/标签分配以及适用的学习计划或替代完成设置。

### 示例

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/course:77341/relatedLOs?type=recommendations&limit=5&include=instances
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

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

### 计数、限制和空结果

- **limit**，而不是页\[limit]，控制top-N结果。 默认值为5。
- 即使请求更大的限制，API也会将推荐和learningPrograms结果限制为10。 此操作没有已发布的游标/偏移请求序列。
- sourceAlternateLOs最多考虑50个可见替代项，并且不受同一无条件10个结果上限的限制。 本指南未建立可移植的较大上限；请使用较小的正限制，并确认目标部署（如果需要较大的替代列表）。
- meta.count是在将结果剪切到极限之前计算的；它可以超过data.length。 对于源备用，它不能证明整个帐户的计数是详尽的。
- 没有相关的候选者或看不到候选者可以成功生成计数为0的空列表。 这本身不是身份验证失败。 `limit=0`返回空数据列表，而`meta.count`仍报告候选者数。
- 返回的项目仍需要其自己的实例/注册检查。 推荐不是注册、已完成的先决条件或购买权利。
- 源备用学习对象与&#x200B;**备用完成情况**&#x200B;不同，后者描述了学习者在学习对象上的实际备用完成关系。

### 错误请求

学习对象ID格式错误、类型值未知、源ID无效、包含路径无效以及类型为=sourceAlternateLOs且不受支持的认证/jobAid目标可能会失败。 替代目标错误使用BAD\_REQUEST并解释替代仅支持课程和学习计划。 未知源学习对象ID为type=recommendations返回HTTP 400“无效的LoId”。 使用正整数限制；当候选对象存在且不支持请求所有结果时，负限制会返回通用HTTP 400。 不接受管理令牌，仅因为其所有者在UI中还具有学习者角色。

## 端点6：GET/learningObjects/isMemberOfVisibleCatalogs

**用途：**&#x200B;对于一批公共&#x200B;**课程ID**，请报告每个课程是否都是经过身份验证的学习者可见的目录的成员，或者直接在共享的已启用目录中或通过帐户默认目录的成员。

**范围：仅限**&#x200B;学习者:read。 不支持&#x200B;**管理员：**。 **这是仅限成员资格，不是完整的学习对象权限或注册检查。**

| 参数 | 位置 | 类型 | 必填项 | 规则 |
| --- | --- | --- | --- | --- |
| ids | 查询 | 逗号分隔的公共课程ID | 是 | 非空；最多提交10个ID；每个都必须具有有效的课程： `<id>`格式 |

不发布include、sort、pagination、body或target userId。

### 请求

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects/isMemberOfVisibleCatalogs?ids=course:77341,course:77342
Authorization: Bearer <learner-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### 响应：直接映射

```json
{
  "course:77341": true,
  "course:77342": false
}
```

这不是目录资源、学习对象资源或数据阵列。 键的顺序没有意义。

### 精确解释

- 每个唯一且格式良好的请求课程ID将保留为结果键；重复的折叠为一个键。
- 有效的格式ID不是成员、未找到或属于到&#x200B;**false**&#x200B;的其他帐户映射。 当未找到成员资格结果时，API返回false，而不是删除密钥或返回null。
- 这种故意的歧义意味着false **不能证明该课程不存在全局性**。
- true不证明课程已发布、当前可注册、可自行注册、已付费、有名额、开放注册截止日期、符合前提条件，或者可由此学习者启动。
- 这不是用于learningProgram、认证或jobAid的常规批处理可见性API。 即使其他学习对象端点支持这些前缀，这些前缀也会被拒绝。

### 验证顺序和常见错误请求

1. 缺少ID会因必需参数错误而被拒绝。 ids=被明确拒绝为无效/空输入。
2. API会先删除重复的值，然后再检查每个ID的格式和类型。 格式错误的令牌或非课程前缀在批处理大小验证之前被拒绝。
3. ID上限对提交的以逗号分隔的ID进行计数。 将&#x200B;**提交的列表**&#x200B;保持在10或以下（包括重复项）；请勿依靠重复数据删除来绕过上限。
4. 然后，调用者的帐户和学习者上下文中才会解析目录成员资格。

| 不正确的请求 | 为什么它错了 |
| --- | --- |
| ？ids=\[&quot;course：77341&quot;，&quot;course：77342&quot;] | JSON数组语法不是query-list格式；括号/引号将变为格式错误的标记 |
| ？ids=77341 | 缺少公共课程前缀 |
| ？ids=learningProgram：9102 | 其他地方的有效学习对象系列，但此仅限课程的端点不支持该系列 |
| ？ids=course：77341，，course：77342 | 令牌为空/格式不正确；不生成双逗号 |
| 超过10个提交的值 | 即使存在重复项，批处理封顶 |
| Add userId=someoneElse | 未发布target-user参数；此参数不会更改经过身份验证的学习者 |

使用URL/查询生成器，并用逗号连接已验证的ID。 将整个请求400视为输入错误，而不是所有课程都应标记为false的地图。 切勿将失败的调用替换为伪造的成功错误映射。

### 解决请求错误

1. 检查响应状态/消息，并按照[排除错误](#troubleshoot-errors)中的匹配步骤操作。 在重试之前确认终结点权限并请求示例。
2. 让管理员确认学习者的目录成员资格、启用状态、共享和默认目录路由。
3. 确认课程标识；成员资格不能保证发布或注册可用性。

## 端点7：POST/learningObjects/query

**目的：**&#x200B;运行JSON正文中包含筛选器的只读学习者学习对象查询。 对于复杂的过滤器和有效负载，如果它们对于GETURL来说尴尬或太长，则此选项非常有用。 它返回与学习者GET列表相同的学习对象资源系列，而不是新创建的资源。

**范围：仅限**&#x200B;学习者:read。 不支持&#x200B;**管理员：**。 对于支持的管理员查询，请使用/learningObjectsGET和管理员参数集。 不要向此操作发送管理员令牌，并且需要管理员导出。

### URL参数与正文字段

| 其中 | 名称 | 规则 |
| --- | --- | --- |
| URL查询 | include、page\[光标]、page\[限制]、sort | 将这些控件放在URL中。 URL中的值将替换正文中的任何匹配值 |
| JSON身体 | 平面点线筛选器键、ids、语言、sortLanguage、支持的复杂筛选器 | 请使用实际的JSON数组/布尔值/对象，而不是逗号分隔的字符串，除非字段本身是字符串 |
| 标头 | 授权、接受、内容类型 | 使用第4部分中的介质类型 |

**正文是平面JSON对象，而不是JSON:API数据/类型/属性响应结构。** 名为filter.catalogIds的属性是一个文本键；不要将其转换为嵌套的滤镜对象。

在API中，正文是可选的；无过滤器表示默认值，包括课程作为默认学习对象类型。 不依赖于被拒绝的未知正文密钥。 拼写错误的字段或包装错误的正文可能会以静默方式无法在某些部署上应用预期的过滤器。

将学习对象查询作为平面JSON对象发送，如示例所示。 将`include`、`sort`、`page[cursor]`和`page[limit]`放入URL中。 不要使用`data.attributes`包装器或名为`pageLimit`的正文字段来控制此查询。

### 主筛选器字段

共享的学习者GET过滤器保留第9节中描述的含义和约束。 主要JSON表单包括：

| 正文键 | JSON类型 | 值/规则 |
| --- | --- | --- |
| filter.loType | 字符串数组 | 课程，学习计划，认证，工作辅助；默认为课程 |
| filter.catalogIds | 字符串数组 | 学习者帐户/上下文中的目录ID |
| filter.learnerState | 字符串数组 | 已注册、已开始、已完成、未注册 |
| filter.bookmarks | 布尔值 | 如果为true，则选择单独的书签路径；请勿与其他滤镜组合 |
| filter.cityName | 字符串数组 | 有效的帐户城市名称 |
| filter.lo.locationId | 字符串数组 | 结构化位置中的分层位置值 |
| filter.declainedGroups | 字符串数组 | 此学习者可用的公告组ID |
| filter.skillName | 字符串数组 | 准确配置的技能名称 |
| filter.skill.level | 字符串数组 | 技能级别，例如\[“2”] |
| filter.tagName | 字符串数组 | 准确配置的标记名称 |
| 语言 | 字符串数组 | 搜索语言值，例如\[&quot;en&quot;，&quot;fr&quot;] |
| ids | 字符串数组 | 最多10个公共学习对象ID；直接查找而不是任意搜索交叉点 |
| filter.duration.range | 字符串数组 | 数字持续时间范围，例如\[&quot;0-200&quot;，&quot;300-1200&quot;] |
| filter.priceRange | 字符串数组 | 数字价格范围，例如\[“0-200”] |
| filter.price | 字符串 | 免费或付费 |
| filter.loFormat | 字符串数组 | 活动、混合、教室、自学、虚拟教室 |
| filter.jobAidType | 字符串 | AI\_COACH；对jobAid有意义 |
| filter.ignoreHigherOrderLOEnrollment | 布尔值 | 控制父级学习计划或认证中的课程是否显示在学习者搜索中 |
| filter.ignoreEnhancedLP | 布尔值 | 默认值true；false表示包括增强学习计划 |
| filter.excludeAdaptiveLps | 布尔值 | 在支持的学习者搜索中排除自适应学习计划 |
| filter.excludeIgnoredRecommendations | 布尔值 | 排除学习者忽略的建议学习对象 |
| filter.creationDate.range | 恰好两个时间戳字符串的数组 | ISO 8601开始/结束；这是创建时间，而不是增量修改日期检查点 |
| sortLanguage | 字符串数组 | 最多四个语言顺序值 |
| filter.alternateCompleteLo.mode | 字符串 | 并集或交集 |
| filter.alternateCompleteLo.exclude | 字符串 | 仅完成；需要模式 |

### 复杂的筛选器和依赖关系

| 正文键 | 形状 | 规则/注意事项 |
| --- | --- | --- |
| filter.authors | 具有authorId和authorType的对象数组 | 使用“内部”或“外部”。 发送作者对象，而不是字符串列表。 API拒绝在一个请求中混用内部和外部作者(INCORRECT\_FILTER) |
| filter.recommendationProducts | 产品对象的数组 | 公共示例使用名称和级别；需要有效的配置标准 |
| filter.recommendationRoles | 角色对象的数组 | 公共示例使用名称和级别；需要有效的配置标准 |
| filter.advanced.catalogLabel | 目录标签值标识符的数组 | OR位于行中，AND跨行；标签必须存在且正在使用 |
| filter.advanced.tagName | 精确标记字符串的数组 | OR位于行中，OR跨行 |
| filter.availability | 字符串数组 | seatAvailable和/或waitlistAvailable；最多两个值。 可用性不是预留席位或注册事务 |
| filter.session.range | 字符串数组 | 在ISO 8601中，每个值都使用下划线(startTime_endTime)连接开始时间和结束时间。 结束时间必须在开始之后，开始时间不能在过去，并且两个时间之间最多可以相隔365天；否则，请求返回BAD\_REQUEST。 在依赖测试帐户之前，请在测试帐户中确认准确的时间戳格式。 |

高级标记/标签验证最多允许&#x200B;**10行**&#x200B;和&#x200B;**20行**&#x200B;中的OR值。 使用非空行；外部数组对条件进行分组，而不是对目录进行分组。 例如，\[\[A，B]，\[C，D]]表示&#x200B;**（A或B）和（C或D）**。

请不要使用`filter.effectiveModifiedDate.fromDate`和`filter.effectiveModifiedDate.toDate`作为学习者同步快捷键。 它们已被接受，但不适用于学习者查询，因此它们不仅检索更改的记录。 使用全新扫描或独立支持的同步工作流程。

仅使用针对终结点和角色描述的参数。 检查Swagger API参考或联系Adobe Learning Manager支持团队，然后再使用未指定格式的过滤器。

### 查找课程

在[区域Swagger API引用](#test-in-the-swagger-api-reference)的&#x200B;**学习者**&#x200B;视图中开始使用此请求。 以注册学习者身份授权。 在查询字段中输入`page[limit]`和`sort`，然后仅将JSON粘贴到正文字段中。 第一个查询不需要目录ID、标记或其他帐户特定的值。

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

响应中列出了该学习者可用的课程。 空列表表示没有与学习者匹配的课程或学习者可用的课程。 要测试筛选后的查询，请将`"filter.catalogIds": ["123"]`添加到同一JSON对象，并将`123`替换为`GET /catalogs`为同一学习者返回的ID。

### 高级和/或标签

其余示例使用相同的POST端点和学习者访问权限。 一次粘贴一个JSON正文。 将示例标签、标签ID和作者ID替换为来自同一帐户的值。

```json
{
  "filter.loTypes": ["course"],
  "filter.advanced.tagName": [
    ["Security", "Privacy"],
    ["Foundation", "Intermediate"]
  ]
}
```

这需要根据学习者的可见性选择课程匹配（安全或隐私）和（基础或中级）。 但不会创建标签或修改课程。

### 高级目录标签

```json
{
  "filter.loTypes": ["course", "learningProgram"],
  "filter.ignoreEnhancedLP": false,
  "filter.advanced.catalogLabel": [
    ["catalogLabel:1934_3990", "catalogLabel:1934_3991"],
    ["catalogLabel:1934_3992"]
  ]
}
```

以上标签标识符在公共示例中说明了格式，而不是您的帐户中的现有ID。 发现有效值，并确保已配置和使用目录标签。 即使学习者可以通过其他方式检索课程，标签查询也会失败。

### 作者和空闲时间示例

若要按作者进行筛选，请使用实际的作者ID和匹配的`authorType`。 将所有作者保留在同一类型的请求中。

```json
{
  "filter.loTypes": ["course"],
  "filter.authors": [
    {"authorId": "123", "authorType": "Internal"},
    {"authorId": "124", "authorType": "Internal"}
  ]
}
```

```json
{
  "filter.loTypes": ["course"],
  "filter.loFormat": ["Classroom", "Virtual Classroom"],
  "filter.availability": ["seatAvailable", "waitlistAvailable"]
}
```

单独使用可用性示例。 让管理员或作者确认学习者可以访问教室或虚拟教室课程（提供名额或轮候表）。 有效请求不能返回匹配项。

### POST查询的分页

保留每个页面的原始过滤器正文并保留相同的排序/包含设置。 从响应的下一个链接中提取光标；使用该光标重新构建POSTURL。 请勿跟随某个链接作为GET，否则会意外失去身体。

存储结果时，按类型和ID匹配记录，检查响应错误，避免同一记录存储两次。 根据需要重新检查更改的数据集；分页不会提供永久快照，也不会确保每个记录准确显示一次。

### 典型故障

角色/范围错误、JSON格式错误、正文形状错误、JSON值类型错误、允许的学习对象类型/状态/价格/传递值无效、ID批过多、包含路径错误、已弃用的资源路径、无效的城市/公告过滤器、混合的作者类型、无法访问标签、超大的AND/OR表达式、排序语言过多、日期/会话范围无效、可用性值无效和不兼容的书签过滤器。

### 解决请求错误

1. 检查响应状态/消息，并按照[排除错误](#troubleshoot-errors)中的匹配步骤操作。 在重试之前确认终结点权限并请求示例。
2. 请让管理员检查查询使用的目录访问权限、标签、位置和公告组。
3. 让作者确认目标内容的标签、技能、出版物和语言设置。

## 排除错误

检查HTTP状态和请求返回的错误信息。 错误响应包含HTTP状态、`title`和包含详细信息的`source.info`消息。 仅在标题为`Object doesn't exist`时返回`code`字段，一些响应会添加`meta`或`errors`详细信息。 将状态和`title`与以下步骤匹配。

请求验证错误通常使用HTTP 400，而API角色检查使用HTTP 401。 服务故障可能返回其他状态，包括HTTP 503；不要将每5xx分类为仅网关响应。 Inspect显示实际的HTTP状态和可用错误字段。

>[!IMPORTANT]
>
>在重试之前更正可识别的验证失败。 通用HTTP 400本身并不确定原因；检查消息和目标配置，而不是假定每次此类故障都是永久性的。

### 访问令牌或登录问题（HTTP 401；标题`Unauthorized Access`或`Execution Error`）

1. 检查请求是否包括`Authorization: Bearer <access-token>`以及令牌是否属于正确的区域帐户。 通过受支持的OAuth流程刷新已到期的令牌。
2. 要求&#x200B;**集成管理员**&#x200B;打开&#x200B;**应用程序**，选择应用程序，并检查其学习者或管理员权限。 请&#x200B;**管理员**&#x200B;确认授权应用程序的人员具有所需的角色和活动帐户。
3. 在重复原始请求之前，使用令牌调用`GET /user`以确认已登录用户。 作者无需更改课程内容即可解决令牌问题。

### 不允许应用程序使用此操作（HTTP 401或HTTP 403）

1. 检查终结点权限表。 在URL中更改用户ID时，学习者令牌不会成为管理员令牌。 权限与终结点所需的角色不匹配的令牌将被HTTP 401拒绝。
2. 请&#x200B;**集成管理员**&#x200B;检查&#x200B;**应用程序**&#x200B;中的应用程序权限。 请&#x200B;**管理员**&#x200B;确认&#x200B;**用户**&#x200B;中的目标用户角色以及为此集成批准的访问权限。
3. 对该角色使用支持的操作。 请勿仅为了规避端点限制而授予更广泛的学习者访问权限或更改目录共享。

### 记录不可用（HTTP 400；标题`Object doesn't exist`）

1. 检查区域主机和帐户，然后从授权列表响应中复制ID。 使用完整的ID和正确的资源类型。 缺失或隐藏的记录返回HTTP 400而不是404。
2. 请&#x200B;**管理员**&#x200B;确认帐户中存在该用户或项目，并且学习者具有预期的访问权限。 对于目录内容，请检查&#x200B;**目录>内容**、目录状态以及&#x200B;**内部共享**&#x200B;与正确的用户组。
3. 请&#x200B;**作者**&#x200B;确认内容已发布，并且目标实例可用。 如果记录被有意删除、停用或未与该学习者共享，请使用相应的可用记录，而不是重试同一ID。

### 缺少所需信息（标题`Data object missing`、`Field Missing`、`Missing Param`或`Missing Parameter`）

1. 将该请求与端点示例进行比较。 提供所需的路径/查询值，对于`POST /learningObjects/query`，提供简单的JSON正文。
2. 如果缺少课程或实例信息，请让&#x200B;**作者**&#x200B;或&#x200B;**管理员**&#x200B;确认预期的内容和实例。
3. 发送更正后的请求。 如果问题只是遗漏的参数或正文字段，则无需更改UI设置。

### 不接受值或数据类型（标题`Field Type incorrect`或`Incorrect field value`，或其他HTTP 400）

1. 检查终结点表中的字段名称、大小写、允许的值和JSON类型。 以数字形式发送数字，以`true`或`false`形式发送布尔值，以字符串形式发送ID。
2. 如果该值来自帐户配置，请让&#x200B;**管理员**&#x200B;确认字段名称和允许的选择。 如果它涉及课程、模块、技能或实例，请让&#x200B;**作者**&#x200B;检查项目是否按预期配置。
3. 通过相应的读取API检索全新ID，并在更正请求后重试。 请勿更改不相关的帐户设置以进行无效的值传递。

### 相关信息路径不可用（标题`Model path doesn't exist`）

1. 删除`include`并确认基本调用成功。 检查终结点和角色是否支持`include`。
2. 使用Swagger API参考中的响应关系和模型，一次添加一个关系。 仅使用关系名称，而不是`data`、`included`、属性名称或ID。
3. 如果路径有效但相关值为空，请让&#x200B;**作者**&#x200B;检查适用的技能、徽章、实例或内容关联。 请&#x200B;**管理员**&#x200B;检查访问权限。 配置更改不能使不受支持的关系名称有效。

### 包含路径太长（标题`Model path too long`）

1. 统计每个逗号分隔的包含路径中的点分隔关系名称。 将每个路径保留在七段内。
2. 将长请求拆分为较小的包含和单独支持的详细信息调用。 保持相同的帐户和用户权限。
3. 路径长度不需要更改管理员或作者UI。 如果较短的请求仍然无法检索相关项目，则单独确认访问。

### 提供的ID过多（标题`Bad request. Check url, params and headers`； `source.info`：一次可以传递的最大ID数为10）

1. 对提交的ID计数，包括重复项。 将每个请求最多保留为10个ID，并使用端点所需的确切列表格式。
2. 从逗号分隔的查询列表中删除空条目、括号或引号。 请将实际的JSON数组仅保留在请求体预期的位置。
3. 将较大的查找拆分为批处理。 没有管理员或作者设置会增加此请求限制。

### 请求的页面大小太大（标题`Page limit exceeded`）

1. 设置`page[limit]=10`并重试。 任何具有`include`的请求限制为每页10条记录。
2. 在阅读后续页面时，请保持相同的角色、筛选器和支持的连续值。 在使用不含`include`的较大页面之前，请检查Swagger API引用。
3. 管理员或作者无需更改任何内容设置。

### 无法识别所选字段（标题`Incorrect field key`或`Incorrect field value`）

1. 检查Swagger API引用中的`fields[resourceType]`和选定的字段名称。 从`attributes`中读取属性；它不是自动的`include`关系。
2. 对于缺少的平移内容，请让&#x200B;**作者**&#x200B;检查课程或学习计划的语言条目。
3. 更正选择项或将其删除以检查标准回复。 拼写或资源类型错误必须在请求中修复，而不是通过更改学习者的权限修复。

### 不支持所选的排序顺序（标题`Incorrect sort field`、`Sort field not supported`、`Incorrect field value`或`Field Type incorrect`）

1. 使用为终结点和角色列出的排序值之一。 允许列表之外的排序值将返回标题`Field Type incorrect`。 不要假定每个排序都支持前导减号，或者适用于每个学习对象类型。
2. `dueDate`或`dateEnrolled`如果没有注册/已开始/已完成`filter.learnerState`，则返回标题`Incorrect field value`，`dateCreated`和`jobAid`一起返回标题`Incorrect sort field`。 对于支持的学习者到期日或注册日期排序，请使用相应的注册/开始/完成过滤器。 请&#x200B;**管理员**&#x200B;检查学习者的注册，如果&#x200B;**作者**&#x200B;缺少预期日期，则检查相关实例日期。
3. 为不受支持的组合选择其他受支持的排序。 更改课程截止日期不会启用该端点或角色无法使用的排序。

### 无法合并筛选器或筛选器值被拒绝（标题`Incorrect filter`、`Field Unexpected`、`Incorrect field value`或`Bad request. Check url, params and headers`）

1. 从基本呼叫开始，一次添加一个筛选器。 遵循ID、书签、作者类型和学习者状态的端点规则。 标题告知您区域：混合的内部和外部作者返回`Incorrect filter`；`filter.availability`且超过四个`sortLanguage`值返回`Incorrect field value`；未知城市、公告组、标签、标记、格式不正确的持续时间、ID问题、负分页值或无效的日期范围返回`Bad request. Check url, params and headers`。
2. 请&#x200B;**管理员**&#x200B;检查筛选器使用的帐户值，例如用户组、公告受众或标签。 请&#x200B;**作者**&#x200B;确认相关的标签、技能或作者指派。
3. 对不兼容的选择使用单独的请求。 UI设置不能使不受支持的筛选器组合有效。

### 请求正文、方法或标头不正确（HTTP 400；还可能出现其他HTTP状态）

HTTP 400可以使用`Method Not Supported`、`Unsupported Media Types`、`Missing Parameter`或`Invalid format supplied for attributes/body, please check your input payload`。 根据返回的标题和信息更正请求。

1. 检查HTTP方法、URL、`Accept`标头和终结点的请求示例。 对于POST查询，请使用所需的内容类型和有效的JSON。
2. 不要将查询参数移到JSON正文中或将`data`包装器添加到POST查询的平面正文中。
3. 不需要更改作者或管理员内容。 请&#x200B;**集成管理员**&#x200B;仅在代理或中间件重写方法、标头或正文时检查它。

### 请求受到限制(HTTP 429)

1. 暂停请求，并在返回请求时按照`Retry-After` （等待的秒数）进行操作。 受限请求返回正文`{"message":"429 Too many requests"}`和标头`Retry-After`、`x-rate-limit`和`x-burst`的HTTP 429；它不使用标准错误格式。 [播发请求速率](#advertised-request-rates)中的速率是引用标签，强制的限制可以不同。
2. 请&#x200B;**集成管理员**&#x200B;检查并行作业、重复轮询和使用相同帐户的其他应用程序。 减少并行请求，并在支持的限制内使用分页或批处理。
3. 以有界延迟重试。 作者无需更改学习内容。

### 无法完成请求（标题`An internal error occurred`或HTTP 5xx）

1. 记录响应状态、错误消息和任何请求ID。 在共享诊断之前，请删除令牌、机密、已签名的URL和个人数据。
2. 对于HTTP 5xx响应，请在短暂有限等待后重试。 对于标题为`An internal error occurred`的HTTP 400（例如，学习者请求不可见或不明的目录），请更正ID或共享设置；重复未更改的请求没有帮助。 意外失败还可能返回标题为`Generic Error. Check your input.`的HTTP 400
3. 请&#x200B;**管理员**&#x200B;检查目标记录，并在消息发现内容问题时让&#x200B;**作者**&#x200B;检查相关内容。 如果问题仍然存在，请联系Adobe Learning Manager支持以获得密文请求和响应。

### 学习者结果中缺少目录或课程

1. 向`GET /user`确认呼叫者。 从简单的查询开始，请求预期的`filter.loTypes`，并在需要增强的学习计划时使用`filter.ignoreEnhancedLP=false`。
2. 请&#x200B;**管理员**&#x200B;检查&#x200B;**目录>内容**，确认已启用目录，并检查&#x200B;**内部共享**，了解学习者的实际组。 还要检查默认目录以及提供访问权限的任何其他目录。
3. 请&#x200B;**作者**&#x200B;确认课程或学习计划已发布，并且目标实例可用。 保存预期设置后，重复学习者请求；管理员结果不是学习者预览。

### 无法注册可见的课程

1. 阅读预期课程和实例。 `true`的目录成员资格结果并不确认注册可用。
2. 请&#x200B;**管理员**&#x200B;检查学习者的现有注册、实例可用性、名额限制、截止日期以及任何付费访问或审批工作流程。
3. 请&#x200B;**作者**&#x200B;检查课程设置中的注册类型和必需的先决条件。 对这些设置使用支持的注册流程；请勿尝试通过目录或可见性调用绕过它们。

### 目录标签、位置或公告过滤器被拒绝

1. 使用帐户中可用的值。 在测试时检查准确的滤镜名称并删除不相关的滤镜。 对于高级标签/标签，保持在10个AND组内，每个组有20个选择。
2. 请&#x200B;**管理员**&#x200B;确认配置的目录标签（**设置>目录标签**）以及是否显示标签（**设置>常规>显示目录标签**），或确认与请求相关的教室位置和公告受众。
3. 对于标签或技能过滤器，请让&#x200B;**作者**&#x200B;检查分配给内容的标签和技能。 更正请求中的未知值；更改课程不会启用不受支持的过滤器。

### 响应示例

使用HTTP状态和响应中的所有详细信息来选择相应的故障排除步骤。 以下示例显示了一个错误响应。 成功响应为空不需要分析为JSON。

```json
{
  "status": "BAD_REQUEST",
  "code": "OBJECT_DOESNT_EXIST",
  "title": "Object doesn't exist",
  "source": {"info": "course:77341"}
}
```

## &#x200B;15. 重要使用说明

1. **目录标记对操作进行分组，而不是一个统一的权限模型。** 四个支持学习者和管理员；三个仅支持学习者。 更改令牌时重新检查角色矩阵。
2. **默认学习对象查询仅返回课程。** 明显不完整的目录通常缺少filter.loTypes值。
3. **学习计划是学习路径的API名称。** UI命名不会重命名ID、允许的参数值或资源的loType（仍为learningProgram）。
4. **已知ID未授予访问权限。** 学习者ID查询经过可视性过滤，并且详细信息读取会将隐藏的学习对象报告为不存在。
5. **成员资格、可见性、资格和使用情况是单独的检查。** 从不将membership=true用作启用注册或启动的唯一原因。
6. **会员资格仅供课程使用，故意对false不明确。** 未知帐户和其他帐户ID不会显示课程是否存在。
7. **管理员响应不是学习者预览。** 在管理员模型中未发布个人注册和多个学习者字段。
8. **发布不是实例可用性。** 注册截止日期、弃用政策、名额、批准、付费访问、先决条件和课程实例状态仍适用。
9. **目录可见性可以有多个路由。** 默认目录、其他共享目录和现有学习者注册在更改自定义目录后可以解释差异。
10. **可配置停用。** 公共UI文档描述了&#x200B;**弃用**&#x200B;设置，该设置控制已注册的学习者是否保留访问权限。
11. **目录标志不可互换。** “已启用”、“可列出”、“可内部搜索”和“默认”选项分别描述不同的内容；不要从一个布尔值生成授权。
12. **未隐含任何翻译。** 必须为区域设置创建元数据；语言筛选和sortLanguage不会平移元数据。
13. **学习对象名称是本地化属性。** 即使目录具有平面名称，对学习对象使用平面attributes.name查找也是错误的。
14. **发布的页面大小文本与实际行为不同。** 使用10个可移植页面；较大的非包含页面（最多100个）需要在您的帐户上进行验证并需要备用。 添加include可能会使以前有效的页面大小失败。
15. **批次ID的上限仍然为10。** 较大的不包含页不是较大的批查找允许量。
16. **显式ID查找不等于筛选搜索。** 不要依赖其他所有过滤器，或遵循该路径的其他过滤器。
17. **光标是延续令牌，不是订阅。** 它们不会建立持久的增量同步、稳定的快照或帐户范围的删除馈送。
18. **POST分页必须保留POST正文。** 下一个链接不是原始过滤器有效负载的替代品。
19. **相关学习对象是前N个，而不是分页目录。** 计数可能超过返回的数组；结果取决于相关数据和可见性。
20. **缺少值或空值是正常值。** 检查缺少的字段、空的字段或空字段以及未解析的相关记录，包括标记为&#x200B;**\[强制]**&#x200B;的字段。
21. **无法无区别地将学习对象资源包含在列表中。** loResources路径在该位置已弃用/无法访问；请使用受支持的目标操作。
22. **某些管理参数已播发，但未应用为筛选器。** 在使用它们声明完整的报告之前，请参阅第9.3节；无效值仍然被拒绝。
23. **HTTP 200不是完整的成功条件。** Inspect元数据/资源错误、下一个链接和缺少请求的ID。
24. **HTTP 400的语法不仅格式不正确。** 它可以表示隐藏/缺失的资源或一般故障。 错误响应形状不统一。
25. **图像/启动链接可以是受保护的，也可以是临时的。** 某些媒体URL已签名。 请勿将其永久保留为公共资源或去除查询签名。
26. **列表和详细信息读取可以在不同时间更改。** 内容更新、组更改、索引和缓存会导致临时不匹配。 重新阅读详细信息并比较结果；此处不发布固定的新鲜度承诺。
27. **只读API并不意味着无限制地重复使用数据。** 缓存/导出时尊重学习者许可、受众可见性、隐私和内容权利。
28. **内容读取不是写入API。** POST查询不会创建、注册、发布、共享、奖励或完成任何内容。

### UI行为与API行为

| UI观察 | API解释 | 正确的集成响应 |
| --- | --- | --- |
| 管理员可以看到课程，但学习者列表看不到 | 不同的上下文、发布/共享、实例/停用策略或搜索新鲜度 | 向目标学习者进行测试，然后检查配置 |
| 课程即会显示在目录中 | 成员资格建立在该视图中，不一定是自助注册权限 | Inspect学习对象/实例/注册策略 |
| 学习计划在UI中可见，但在默认查询中缺失 | 默认loTypes=course和ignoreEnhancedLP=true可隐藏预期类型/变体 | 显式设置loTypes和增强程序行为 |
| 该UI在课程中提供已配置的徽章 | 存在徽章定义/实例配置 | 读取配置的instances.badge；所获记录的userBadges |
| UI以法语显示，但API首先显示英语元数据 | 元数据包含区域设置条目；数组顺序不是区域设置选择器 | 有意选择正确的本地化元数据条目并进行回退 |
| 作者可以使用该UI编辑或预览草稿 | 创作工作流程不是学习者发现 | 请勿将学习者目录API用作草稿预览/导出 |
| 课程有多个实例/注册 | 一个学习对象定义和主要学习者注册并不代表每次尝试 | 使用实例/注册API完成工作流 |
| 学习者看不到新目录 | 内容存在，但启用/共享/组成员资格可能不完整 | 检查所有设置步骤，而不是无限期地重试同一请求 |
| 外部共享目录意外更改 | 所有者更新、本地编辑、共享接受/到期或限制会影响已获得内容 | 验证帐户的共享设置和读取接收帐户ID |
| 目录列表和相关列表不一致 | 不同目的：浏览清单与可见的top-N关系 | 不要期望获得相同的覆盖范围或订购 |

## 构建常见工作流程

### 学习者目录浏览器

1. 对许可学习者进行身份验证并调用GET/catalogs。
2. 仅渲染体验的相应目录条目；请勿将演示标志重新解释为许可决定。
3. 在选择目录时，使用filter.catalogIds和显式loTypes调用/learningObjectsGET。 决定是否应包含增强学习计划。
4. 呈现本地化的元数据、图稿和可用的摘要字段。 按类型/ID解析目标包含。
5. 继续使用返回的光标，直到没有下一页剩下，使用重复光标和重复记录保护。
6. 在选择项目时，先获取详细信息和相关实例/注册信息，然后再决定要提供的操作。

**依赖项：**&#x200B;目录已启用/共享；目标受众中的学习者；已发布内容；可用的实例和配置的功能。 **避免：**&#x200B;在学习者外观的UI后面有一个管理员令牌、每个卡片的详细请求并将会员资格显示为注册资格。

### 管理目录清单

1. 在支持的目录和学习对象GET端点上使用admin:read。
2. 枚举具有偏移分页的目录和具有光标分页的学习对象，请求每种计划的学习对象类型。
3. 按（类型、ID）规范化记录；一个学习对象可能出现在一个以上的目录中，因此不要将每个目录的学习对象计数合计为不同的学习对象计数。
4. 保留目录状态、学习对象状态、区域设置条目和任何返回的警告。 不要创建缺少的仅学习者字段，例如持续时间。
5. 在后续运行中启动新的请求序列，并按（类型、id）添加或更新记录；仅这些端点不能保证自上次运行以来的更改/删除。

**依赖项：**&#x200B;支持的管理上下文和适用的帐户访问权限。 **避免：**&#x200B;对管理员、仅限学习者筛选条件的POST查询，假定管理员记录证明特定学习者可以查看该记录。

### 学习者小组件的课程成员资格预检

1. 在本地验证候选ID作为公共课程ID。
2. 在本地删除重复的ID，然后最多为每个请求批处理10个。
3. 调用isMemberOfVisibleCatalogs并将每个返回的键映射到预期的候选项。
4. 使用这些结果可以仅检查目录成员资格。 使用支持的详细信息和注册工作流检查可见性、注册或启动可用性。
5. 请求失败时，显示不可用/错误状态，而不是将每个项目都视为false。

**依赖项：**&#x200B;有效的授权学习者上下文。 **避免：**&#x200B;将此端点应用于认证、工作辅助或学习计划。

### 以技能为导向的学习探索

1. 使用准确配置的技能名称/级别或支持的POST复杂过滤器查询学习者学习对象。
2. 包括skills.skillLevel.skill可解析实际技能图形。
3. 对于学习计划和认证，学习对象技能关系记录为汇总子学习对象技能；避免盲目行走每个孩子仅仅是为了重建相同集合。
4. 当您需要个人积分/进度而不是内容技能标签时，请在本指南之外使用专门的用户技能API。

**依赖项：**&#x200B;编写的技能关联和有效级别。 **避免：**&#x200B;将已配置的技能徽章与已获得的徽章混淆。

### 增强的学习计划发现

1. 请求filter.loTypes=learningProgram。
2. 当需要增强程序时，设置filter.ignoreEnhancedLP=false。
3. 读取返回的isEnhancedLP、sections、subLO和订购/先决条件字段。
4. 单独调查组成课程的可见性；父级“学习计划”或“认证学习者”搜索控件会影响是否列出组成课程。

**依赖项：**&#x200B;帐户功能、创作的程序配置、发布和共享。 **避免：**&#x200B;将learningProgram替换为API语法中的learningPath。

### 相关内容面板

1. 对于选定的学习对象，调用具有明确类型和适度限制的相关学习对象。
2. 在没有可见的相关结果时，正常渲染空状态。
3. 在产品逻辑中将推荐、相关学习计划和源备用学习对象分开处理。
4. 显示替代完成选项时，请使用支持的目标类型。 检索替代项不会完成目标学习对象。

**依赖项：**&#x200B;相关/推荐/替代数据和学习者可见性。 **避免：**&#x200B;从top-N关系终结点生成批量目录导出。

### 高级标记或标签多面浏览

1. 发现有效的已配置值，并确认目录标签已配置且正在使用中。
2. 将POST筛选器正文构建为带有用于布尔值表达式的嵌套数组的文本点线键。
3. 每行保持10行和20行或20行。
4. 在URL中发送排序、包含和分页；保留每个延续POST的筛选器正文。
5. 确认已知的排除/包含项的行为与预期一样；200响应不能替代检查筛选器语义。

**依赖项：**&#x200B;创作的标记/标签和相关学习者功能访问权限。 **避免：**&#x200B;空行、猜测的标识符、混合的作者类型和静默嵌套的筛选器对象。

### 完成前徽章预览和完成后凭据确认

1. 在学习对象详细信息上，阅读instances.badge或相关技能级别徽章以显示配置的奖励。
2. 实际学习者完成后，使用单独记录的徽章API权限查询学习者的用户徽章。
3. 将已获得的徽章加入其定义/学习者/模型关系；不要解析学习对象ID的用户ID。

**依赖项：**&#x200B;以正确的实例/技能级别配置的徽章以及实际获得的基础成就。 **避免：**&#x200B;将徽章附件视为颁发证明，或将断言JSON URL视为现成的烘焙图像/PDF下载。

## 解决问题并准备启动

### 疑难解答表

| 症状 | 可能的解释 | 检查内容 |
| --- | --- | --- |
| POST查询时管理令牌失败 | 此操作没有管理范围 | 使用支持的管理员GET或正确的学习者工作流程 |
| 管理员看到的内容比学习者更多/不同 | 不同的角色/可见性语义 | 学习者受众、目录共享、发布和实际学习者令牌 |
| 学习计划/认证/工作辅助缺失 | 默认loTypes=course | 显式设置所需的类型 |
| 缺少增强程序 | ignoreEnhancedLP缺省值为true | 设置false并确认功能/可见性 |
| 目录存在，但学习者无法检索它 | 共享/启用/组规则 | 学习者/目录列表和管理目录设置 |
| 更改自定义目录后，课程仍然可见 | 默认或其他目录/现有注册路由 | 所有适用的访问路由和停用策略 |
| 无法注册可见的课程 | 可见性不符合资格 | 注册类型、经理批准/提名、先决条件、截止日期、席位、价格/权利、实例状态 |
| 对于已知ID，成员资格返回false | 此帐户/上下文中不是可见的目录成员，或者缺少/其他帐户 | 正确的学习者、帐户、地区、公共课程ID；不要推断全球不存在 |
| 会员提供400个 | ID为空/格式不正确/不受支持，或者请求过大 | 仅限逗号分隔的课程ID，最多10个 |
| 成员资格响应没有数据字段 | 预期的直接映射响应 | 将响应读取为ID到布尔映射 |
| 仅显示一页 | 客户端未实现分页 | 目录的偏移量；学习对象列表的游标 |
| POST的下一页变为未筛选状态 | 客户端随后作为GET或丢失正文 | 使用原始主体和提取的光标重复POST |
| 添加include后，较大的页面失败 | 有效包括上限为10 | 减小页面大小并使批次ID保持分开 |
| 筛选器似乎被忽略 | 不支持的角色/路径、拼写错误、ids查找分支、包装的正文或播发但未应用的管理员参数 | 将确切的角色API参考与已知内容进行比较和验证 |
| 书签请求因其他过滤器而失败 | API路径互不兼容 | 运行独立书签查询 |
| dueDate/dateEnrolled排序失败 | 未隐式或显式包含未滚动 | 将learnerState子集设置为enrolled/started/completed |
| 管理员到期日期返回警告或异常顺序 | 已播发，但在管理路径中无意义 | 使用支持的顺序；检查元警告 |
| jobAid的dateCreated排序失败 | 不支持的排序/类型组合 | 选择其他已发布的排序 |
| 包含失败 | 用作关系的属性、路径/大小写无效、深度过多、无法访问的loResources | 检查每个关系链和端点/角色 |
| 管理员无持续时间/注册 | 仅限学习者模型字段 | 不要按角色采用相同的响应字段 |
| 此时会显示徽章预览，但没有已获得的徽章 | 配置与奖励 | 检查实际完成情况和用户徽章记录 |
| 语言错误 | 缺少创作的翻译、区域设置选择错误或排序/筛选器混淆 | 本地化元数据区域设置选择和回退 |
| 混合作者查询失败 | 学习者查询中不能混合使用内部/外部作者 | 按authorType拆分请求 |
| 高级标签失败 | 标签不存在、标签未使用或表达式过大 | 帐户设置，配置值，10 x 20边界 |
| 更改后出现暂时列表/详细信息不一致 | 不同的搜索/缓存刷新时间 | 重新读取和比较；不要假定立即完全一致 |
| 非JSON错误正文 | 网关/身份验证/基础设施响应 | 保留状态和标记密文的诊断；在没有上下文的情况下，不会导致JSON分析失败 |
| 外部共享内容已弃用/不可用 | 共享在本地不被接受、过期、取消共享、设置上限或修改 | 来源帐户和接收帐户目录配置 |
| 请求意外限制 | 每小时与分钟配额或共享限制 | 确切的广告单元、如何共享限制、并发/回退 |

### 上线之前

在启动集成之前，在测试帐户中使用此清单。 包括表示您计划支持的工作流程的用户和内容。

- [ ]正确的区域主机、OAuth应用程序权限、有效的学习者/管理员上下文和已许可的学习者使用情况。
- [ ]共享受众中的学习者可以看到预期的目录；该受众之外的第二个学习者无法通过猜测的ID获得访问权限。
- [ 在测试限制时，将考虑]默认目录路由和替代目录路由。
- [ ]查询所有预期学习对象类型；增强学习计划的行为符合预期。
- [ ]至少遍历两个目录页和两个LO页，而不会删除或无限期重复记录。
- [ ]POST延续保留正文、角色、排序和包含。
- [ ] Page size 10 with intended include；任何可选的较大不包含模式均经过验证，并具有后备功能。
- [ ] 11-ID批处理完全失败；ID的本地批处理为10。
- [ ]成员资格保留每个格式良好的唯一课程键，并将错误结果与请求失败区分开来。
- [ ]缺失/隐藏的学习对象、ID格式不正确、调用角色错误、包含无效和令牌过期都会生成相应的面向用户的状态。
- [ ]无效的过滤器形状/拼写错误无法以静默方式扩大敏感导出；已知“包含”/“排除”示例已测试。
- [ ]仅限管理员和仅限学习者字段在共享响应模型中为可选字段，且不是虚构的。
- [ ]本地化的名称、缺少的翻译、null/缺少的关系和空列表可以正确呈现。
- [ ]注册/启动控件使用相关的受支持资格工作流，而不是仅使用目录成员资格。
- [ ]限制限制和临时故障策略；凭据和已签名的URL将标记密文。
- [ ]所选的缓存/导出策略尊重可见性更改、隐私和内容许可。

## 常见问题解答

**管理员是否可以调用所有七个端点？**
数字 公共角色API引用支持管理员读取目录列表/详细信息以及学习对象列表/详细信息。 相关学习对象、可见目录课程成员资格和POST查询均仅限学习者使用。

**在API引用中选择“管理员”是否会授权我的现有令牌？**
数字 此时会更改显示的API参考。 令牌/权限/有效角色仍控制实际请求。

**为什么使用POST进行读取？**
在身体中携带复杂滤镜。 此操作不会创建学习对象、注册学习者或保留查询。

**是否将POST筛选器包装在data.attributes中？**
数字 将平面JSON对象与文字点线键结合使用，如第13节所示。 在URL中添加包含、排序和分页功能。

**能否通过添加用户ID代表任何学习者查询目录？**
这些路径不行。 学习者语义是指经过身份验证的学习者。 管理员清单调用不等于该学习者的视图。

**如何获取目录中的所有课程？**
将/learningObjects与filter.catalogIds、filter.loTypes=course和光标请求序列结合使用。 /catalogs/{id}是目录元数据，不是嵌入的完整内容列表。

**为什么缺少学习计划？**
显式请求learningProgram并检查filter.ignoreEnhancedLP（缺省为true）。 然后验证发布、共享和学习者可见性。

**最大页面大小是10还是100？**
使用10作为标准页面大小，特别是与`include`一起使用。 某些列表/查询请求最多可允许100个请求，而没有`include`。 检查Swagger API参考中的端点，并在使用前测试较大的请求。 ID批仍限制为10。

**能否保存最终光标以仅获取明天的新对象？**
为每个计划运行启动新的扫描，或使用支持的更改/同步工作流程。 “创建日期”过滤器不会提供以后更改或删除的完整记录。

**membership=true是否意味着我应该显示“注册”按钮？**
而不是它本身。 仅表明课程属于学习者可见的目录。 检查实例可用性和支持的注册/资格工作流程。

**为什么membership=false不返回missing-object错误？**
该端点有意将非成员、缺失和其他帐户课程ID映射为false，从而保留请求的键而不显示其他位置是否存在课程。

**我是否可以将成员资格操作用于学习计划？**
数字 它只接受公共课程ID。

**为什么管理员和学习者字段不同？**
所发布的模型是特定于角色的。 例如，学习对象注册关系和持续时间仅供学习者使用；adaptiveConfigs在Swagger API参考中仅供管理员使用。

**为什么已知缺失学习对象返回400？**
该API通常使用HTTP 400报告缺失或不可见的对象。 Inspect响应详细信息和任何代码；不要仅依赖404。

**是否每个错误都只是错误和细节？**
数字 参考和实际误差形状不同。 处理实际状态和可用的顶级代码/标题/源或元诊断，并容许网关/非JSON错误。

**我是否可以使用一个学习者令牌向匿名网站访问者显示目录？**
public reference明确指出，学习者API不用于非登录/共享用户访问，不按现状使用。 使用适当支持的产品/工作流程，并通过Adobe确认许可/安全要求。

**语言或sortLanguage是否平移课程名称？**
数字 作者工作流程必须提供翻译。 您的UI会选择一个已本地化的Metadata条目并应用一个精心设计的回退功能。

**能否从返回的图像下载所有内容或启动URL？**
返回的URL不是重新分发内容的一揽子权限，并且某些媒体/启动URL可能已签名或为临时的。 请遵循相关内容/播放器API和许可规则。

**获取sourceAlternateLO是否完成目标学习对象？**
数字 它可以发现已配置的替代项；完成是单独的学习者学习成果工作流程。

**目录共享和课程创作是否可通过这七项操作进行配置？**
数字 它们读取发现/查询数据。 使用相关的管理员/作者UI或单独记录的支持的API进行更改。

## 其他资源

继续构建与以下Adobe Learning Manager资源的集成：

- [开发人员手册：身份验证、API模型、参数和示例](https://experienceleague.adobe.com/zh-hans/docs/learning-manager/using/integration/developer-manual)。
- [按区域划分的Swagger API引用](#test-in-the-swagger-api-reference)。 选择与您的应用程序匹配的角色。
- [添加和管理用户](https://experienceleague.adobe.com/zh-hans/docs/learning-manager/using/admin/user-management/add-users-user-groups)。
- [设置目录和共享](https://experienceleague.adobe.com/zh-hans/docs/learning-manager/using/admin/catalogs)。
- [创建课程并配置实例](https://experienceleague.adobe.com/zh-hans/docs/learning-manager/using/authors/courses)。
- [设置游戏](https://experienceleague.adobe.com/zh-hans/docs/learning-manager/using/admin/gamification)。

对于持久错误，请联系Adobe Learning Manager支持，并提供端点、受影响的帐户/记录ID、响应状态和标记密文的错误详细信息。 绝不要包含访问令牌或客户端密钥。
