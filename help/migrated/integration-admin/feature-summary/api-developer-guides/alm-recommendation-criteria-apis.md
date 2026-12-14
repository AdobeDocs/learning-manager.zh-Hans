---
title: Adobe Learning Manager推荐标准API — 开发人员指南
description: 将产品、角色和级别首选项与个性化的学习者体验相关联。
product: Adobe Learning Manager
api_version: primeapi/v2
api_tag: recommendation criteria
guide_version: v3
endpoint_count: 8
http_methods:
  - GET
  - POST
  - PATCH
  - DELETE
source-git-commit: d532865971673541bf5dc2d36bc0307bd01e1f9b
workflow-type: tm+mt
source-wordcount: '13761'
ht-degree: 1%
---

# Adobe Learning Manager推荐标准API

**区域请求URL：**&#x200B;本指南中的请求示例使用美国地区。 确认您帐户的区域，并使用相应的区域请求URL。 这些示例是在美国地区账户中测试的，没有在其他地区单独测试。

**适用于本指南中每个操作的响应和限制**

- **格式错误。** API错误响应包含HTTP状态、英文版`title`以及包含详细信息的`source.info`消息。 仅针对“对象不存在”错误返回`code`字段。 状态与`title`匹配。
- **意外失败。** 意外的服务器端失败返回标题为`Generic Error. Check your input.`的HTTP 400
- **访问令牌被拒绝。** 具有无效、过期或作用域不足访问令牌的请求在达到API之前被具有HTTP 401和标题`Execution Error`的授权服务拒绝。
- **请求过多。** API引用中显示的请求速率是信息标签。 强制执行率由Adobe Learning Manager配置，并且可能因帐户、应用程序或用户而异。 没有自身速率的操作可以为每个用户和HTTP方法共享一个请求预算。 超过该限制的请求被拒绝，HTTP 429和正文`{"message":"429 Too many requests"}`不遵循上述错误格式。 响应包括`Retry-After` （等待的秒数）、`x-rate-limit` （配置的速率）和`x-burst` （配置的突发）。 等待`Retry-After`，然后使用较低的并发性更慢地重试。

在学习者体验中引入产品、角色和级别首选项。 使用推荐标准API加载可用标准、管理已登录学习者的首选项以及在学习者的推荐忽略列表中添加或删除培训。

本指南涵盖八项操作。 所有这八项都需要学习者访问权限。 管理员在管理员应用程序中配置推荐标准；这些API不会创建或删除帐户范围的产品或角色定义。

**开始之前：**&#x200B;注册应用程序，获取所需的学习者权限，并使用测试帐户进行首选项和忽略列表更改。 POST替换现有的产品和角色首选项；PATCH更新提供的选项；DELETE删除选定的选项。

[打开帐户区域的API引用](#test-in-the-swagger-api-reference)。

## 目录

1. [范围和资源图](#scope-and-resource-map)
2. [快速参考和角色列表](#quick-reference-and-role-matrix)
3. [管理员、作者和集成设置依赖项](#admin-author-and-integration-setup-dependencies)
4. [身份验证、区域、隐私和写入安全](#authentication-regions-privacy-and-write-safety)
5. [约定、有效负载、分页和相关信息](#conventions-payloads-pagination-and-related-information)
6. [资源字段和关系引用](#resource-field-and-relationship-reference)
7. [终结点1：GET/recommendationProducts](#endpoint-1)
8. [终结点2：GET/recommendationRoles](#endpoint-2)
9. [终结点3：GET/users/{userId}/recommendationPreferences](#endpoint-3)
10. [终结点4：POST/users/{userId}/recommendationPreferences](#endpoint-4)
11. [终结点5：PATCH/users/{userId}/recommendationPreferences](#endpoint-5)
12. [终结点6：DELETE/users/{userId}/recommendationPreferences](#endpoint-6)
13. [终结点7：POST/recommendationPreferences/learningObjects/{loId}/ignore](#endpoint-7)
14. [终结点8：DELETE/recommendationPreferences/learningObjects/{loId}/ignore](#endpoint-8)
15. [排除错误](#troubleshoot-errors)
16. [重要使用说明](#important-usage-notes)
17. [构建常见工作流程](#build-common-workflows)
18. [准备启动](#prepare-for-launch)
19. [常见问题解答](#faq)
20. [其他资源](#additional-resources)

有关干净的调用和准确的响应键，请参阅[包括支持和相关信息](#include-support-and-related-information)。

## 范围和资源图

| 面积 | 操作 | 您可以执行的操作 |
| --- | --- | --- |
| 产品条件 | GET /recommendationProducts | 阅读帐户中可用的活动产品或主题条件 |
| 角色条件 | GET /recommendationRoles | 读取活动的业务角色条件；这些不是帐户权限角色 |
| 学习者首选项 | GET、POST、PATCH、DELETE/users/{userId}/recommendationPreferences | 阅读、替换、更新或删除已登录学习者的产品和角色选择 |
| 建议忽略列表 | POST，DELETE/recommendationPreferences/learningObjects/{loId}/ignore | 为已登录学习者添加或删除一门课程、学习路径或认证 |

### 重要术语

- **产品条件：**&#x200B;管理员配置的产品或主题。 可以重命名UI标签；API继续使用`products`和`recommendationProduct`。
- **角色条件：**&#x200B;商业角色或其他配置的兴趣类别。 它不会授予学习者、管理员、作者或集成管理员权限。
- **级别：** `BEGINNER`、`INTERMEDIATE`或`ADVANCED`之一。 帐户配置将级别与产品或角色相关联。
- **学习者首选项：**&#x200B;已登录学习者的选定条件和相关级别。 此资源不包含学习者的忽略列表。
- **学习对象：**&#x200B;忽略操作使用的课程、学习路径或认证。 学习路径保留API名称`learningProgram`。 这些忽略操作不支持工作辅助。
- **忽略列表：**&#x200B;学习者特定的推荐排除。 不是删除培训、取消注册操作或帐户范围的内容限制。

### 查找所需的ID

示例中的所有ID都是虚构的。 请使用为您的帐户返回的ID替换它们。 将标识符保留为字符串并保留其完整前缀。

| 标识信息 | 示例 | 从何处获取 | 使用位置 |
| --- | --- | --- | --- |
| 已登录学习者的用户ID | 89701 | GET/user： data.id，使用学习者:read | 所有四个首选项操作的userId路径参数 |
| 学习者首选项资源ID | userRecommendationPreferences：89701 | GET/users/89701/recommendationPreferences： data.id | POST和PATCH正文中的data.id |
| 产品条件ID | recommendationProduct：2101 | GET/recommendationProducts： data[].id | 产品查找ID、正文属性。产品[].id和首选项DELETEID |
| 角色条件ID | recommendationRole：3101 | GET/recommendationRoles： data[].id | 角色查找ID、body attributes.roles[].id和首选项DELETEID |
| 课程学习对象ID | 课程：4101 | GET/learningObjects？filter.loTypes=course： data[].id | 两个忽略操作的loId |
| 学习路径学习对象ID | learningProgram：4201 | GET/learningObjects？filter.loTypes=learningProgram&amp;filter.ignoreEnhancedLP=false： data[].id | 两个忽略操作的loId |
| 认证学习对象ID | 认证：4301 | GET/learningObjects？filter.loTypes=certification： data[].id | 两个忽略操作的loId |
| 可选页面关系ID | 使用返回的标识符 | GET/recommendationProducts或GET/recommendationRoles： data[].relationship.pages.data[].id（如果存在） | 查找响应中的相关页面链接；不是首选项或忽略输入 |

GET/user和学习对象发现端点也具有:read个管理版本。 但是，管理上下文发现调用不会授权推荐条件操作。 对于学习者工作流程，获取调用者的用户ID和带有该学习者令牌的首选项ID。

使用/learningObjects/{id}GET检查从发现列表中选择的学习对象。 此列表默认显示课程，因此请明确选择所需的学习对象类型：

```http
GET https://learningmanager.adobe.com/primeapi/v2/learningObjects?filter.loTypes=course,learningProgram,certification&filter.ignoreEnhancedLP=false
```

不要通过多元化资源类型或将标识符缩短为其数字后缀来构建后续端点。 从其GET响应获取首选项资源ID，包括在第一个首选项写入之前。

## 快速参考和角色列表

所有路径都是相对于您帐户的区域主机，后跟`/primeapi/v2`。 路径、查询名称、资源类型和允许的值区分大小写。

| # | 操作 | 学习者OAuth授予 | 管理上下文 | 成功的响应 | 请求正文 |
| --- | --- | --- | --- | --- | --- |
| 1 | GET /recommendationProducts | 学习者:read | 不支持 | 200，资源阵列 | 无正文 |
| 2 | GET /recommendationRoles | 学习者:read | 不支持 | 200，资源阵列 | 无正文 |
| 3 | GET/users/{userId}/recommendationPreferences | 学习者:read；仅自己 | 不支持 | 200，一个偏好资源 | 无正文 |
| 4 | POST/users/{userId}/recommendationPreferences | 学习者:write；仅自己 | 不支持 | 202年接受，无正文 | JSON |
| 5 | PATCH/users/{userId}/recommendationPreferences | 学习者:write；仅自己 | 不支持 | 202年接受，无正文 | JSON |
| 6 | DELETE/users/{userId}/recommendationPreferences | 学习者:write；仅自己 | 不支持 | 204无内容 | 无正文；需要ids查询 |
| 7 | POST/recommendationPreferences/learningObjects/{loId}/ignore | 学习者:write；调用者的忽略列表 | 不支持 | 202年接受，无正文 | 无正文 |
| 8 | DELETE/recommendationPreferences/learningObjects/{loId}/ignore | 学习者:write；调用者的忽略列表 | 不支持 | 202年接受，无正文 | 无正文 |

**管理员不是学习者访问权限的超集。** 具有多个帐户角色的人员仍必须对这些操作使用适当的学习者上下文令牌。 更改API参考中的角色选择器不会更改令牌的权限。

每个操作发布的支持的速率为每分钟&#x200B;**15个请求**。 写入操作需要学习者:write；ID发现和首选项回读也需要学习者:read。 不要将权限标签视为自动包含在另一个权限中的授权。

## 管理员、作者和集成设置依赖项

### 配置推荐体验

按照[Adobe Learning Manager中的Recommendations](https://experienceleague.adobe.com/zh-hans/docs/learning-manager/using/introduction/recommendations-adobe-learning-manager)进行操作，完成帐户设置工作流程。

1. **管理员：**&#x200B;在管理员应用程序中打开Recommendations。 在适用的情况下，使用“升级并继续”工作流程，然后配置帐户所需的产品、角色和级别标准。
2. **管理员：**&#x200B;添加预期的条件值并检查其活动状态。 文档中介绍的产品设置至少从两个产品开始。 这不同于每个已启用系列的学习者POST要求（至少选择一个选项）；请遵循帐户的角色标准设置工作流程来设置角色值。
3. **管理员和客户成功：**&#x200B;使用记录的CSV工作流程准备推荐用户和培训数据，并协调所需上传。
4. **作者：**&#x200B;映射产品、角色和培训设置中的适用级别。 检查培训的发布和预期建议映射。
5. **管理员：**&#x200B;请先查看准备好的配置和数据，然后再选择“启用”。
6. **集成管理员：**&#x200B;为应用程序注册必要的学习者权限。 确认目标学习者授权应用程序。
7. **开发人员：**&#x200B;在提交更改之前，先使用全新的产品、角色和自喜好设置GET调用。

>[!IMPORTANT]
>
>首选项DELETE操作不会还原帐户的推荐设置。 使用批准的帐户设置流程和测试帐户进行集成更改。

在FedRAMP授权的环境中，产品、角色和级别推荐功能不可用。

### 配置到API的依赖关系映射

| 所有者和用户界面检查 | API效果 | 检查内容 |
| --- | --- | --- |
| 管理员：Recommendations配置并上线 | 受保护建议操作的可用性 | 仅配置并不等于启用该功能 |
| 管理员：启用的产品和角色系列 | 适用哪些列表和负载系列 | POST要求每个启用的系列选择非空；不要发送已禁用的系列 |
| 管理员：级别关联 | 级别是属于产品还是角色 | 仅发送相关系列的级别，每个选择最多允许一个值 |
| 管理员：有效的产品和角色值 | 哪些条件会显示在API读取中，且可以选择 | 值可以在UI中存在，但不处于活动状态；启用后新添加的值将处于非活动状态 |
| 管理员：目录访问权限和学习者可见的标准配置 | 默认产品和角色查找结果 | 查看学习者的可用目录以及预期条件可见性 |
| 作者：培训设置和推荐映射 | 哪些产品、角色和级别描述了培训 | 确认预期的映射，而不是更改学习者首选项来补偿不正确的培训设置 |
| 集成管理员：应用程序和OAuth权限 | 读取和写入授权 | 选择学习者权限；管理员权限并不授权这些端点 |
| 学习者：Recommendations设置 | 学习者选择的产品、角色和级别 | 个人选择不同于帐户范围的标准定义 |
| 学习者：不建议这样做 | 学习者特定培训排除 | 保存培训和忽略推荐是不同的操作 |

### UI与API边界

管理员管理全局建议配置和条件值。 作者管理培训映射。 学习者自行选择首选项和推荐排除项。

这八个API不会创建全局条件、重命名条件、更改帐户级别关联、发布培训、授予帐户角色或公开管理员的批量首选项 — 编辑界面。 只读管理学习对象发现仍是一个单独的API功能。

## 身份验证、区域、隐私和写入安全

### Swagger API参考中的测试

打开您的帐户所在地区的参考。 使用同一区域主机处理OAuth授权和API请求。

| 区域 | Swagger API参考 | API主机 |
| --- | --- | --- |
| 美国 | [打开美国API引用](https://learningmanager.adobe.com/docs/primeapi/v2/) | https://learningmanager.adobe.com |
| 欧盟 | [打开EU API引用](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | https://learningmanagereu.adobe.com |
| 亚太地区 | [打开APAC API引用](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | https://learningmanagerapac.adobe.com |
| 法国 | [打开France API引用](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | https://learningmanagerfr.adobe.com |

1. 在&#x200B;**选择角色**&#x200B;中，选择&#x200B;**学习者**。 推荐条件组在“管理员”下不可用。
2. 选择&#x200B;**授权**&#x200B;并为预期的学习者和帐户授权应用程序。 OAuth范围是应用程序授权，而不只是用户配置文件中显示的角色。
3. 展开&#x200B;**推荐条件**&#x200B;并选择操作。 输入所需的路径和查询值。 对于POST或PATCH首选项，请替换示例ID并将JSON正文粘贴到正文字段中。
4. 选择&#x200B;**试用！**。 这会发送真正的请求。 对首选项和忽略列表更改使用测试帐户。
5. Inspect **请求URL**、生成的&#x200B;**卷曲**&#x200B;值、HTTP状态和响应。 在诊断负载问题之前，请检查区域主机和完整路径。
6. 在共享令牌、个人数据和敏感返回URL之前，请从请求URL、卷曲和响应详细信息中移除它们。 对于本指南中列出的成功写入操作，空白正文是正常的。

生成的Curl值可用于检查所发送的引用。 本指南使用HTTP和JSON示例，而不是命令行示例。

### 标头

使用具有所需权限的有效学习者访问令牌。 以下标题值是占位符：

```http
Authorization: Bearer <learner-access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

对于首选项POST和PATCH请求，还使用：

```http
Content-Type: application/vnd.api+json;charset=UTF-8
```

忽略POST和两个DELETE操作都有&#x200B;**无请求正文**。 请勿将其路径或查询输入转换为JSON负载。

### 隐私和最低权限

- 为完全注册、已登录的学习者使用单个令牌。 请勿使用共享的学习者令牌为匿名用户提供服务。
- 在应用程序中保留授权检查。 调用方提供的用户ID不允许编辑其他学习者的首选项。
- 仅提取工作流所需的信息。 首选项选择可以显示个人的兴趣或业务上下文。
- 请勿公开日志或支持示例中的持有者令牌、应用密钥、完整的用户配置文件或敏感响应诊断信息。
- 根据您应用程序的批准来源策略，处理返回的图像和相关资源的URL。 请勿将学习者凭据附加到任意返回的URL。

### 写安全

在提交更改之前，记录目标学习者、选定的ID和操作。 在替换POST之前阅读当前首选项。 保留学习者打算保留在替换正文中的选项。

写入首选项后，将/users/{userId}/recommendationPreferencesGET与“学习者:read”一起使用，以比较返回的ID和级别与预期结果。 202响应不是更新的资源正文。 在不确定的网络结果之后重复写入之前，请检查相关的当前状态，并避免盲目地重复操作。

区分删除个人首选项、从个人忽略列表中删除以及更改全局帐户条件。 它们是具有不同所有者的不同工作流。

## 约定、有效负载、分页和相关信息

### 资源信封和标识符

产品和角色查找返回位于`data`的数组。 首选项读取在`data`返回一个对象。 在解释属性之前，请先阅读`type`和`id`。

| 资源 | 资源类型 | 标识符示例 | 普通价值 |
| --- | --- | --- | --- |
| 乘积准则 | recommendationProduct | recommendationProduct：2101 | 数据[索引].attributes.name，描述， imageUrl |
| 角色标准 | recommendationRole | recommendationRole：3101 | 数据[索引].attributes.name，描述， imageUrl |
| 学习者首选项 | userrecommendationPreferences | userRecommendationPreferences：89701 | data.attributes.products和data.attributes.roles |

首选项资源ID与其路径中的用户ID不同。 从GET/user复制用户ID，从GET自行首选项复制首选项ID。 使用相应的产品或角色列表返回的条件ID。

示例使用虚构ID和缩短的回复。 在发送请求之前，请将值替换为帐户返回的标识符和配置。

### 替换、更新和删除偏好设置

| 操作 | 操作 | 如何保留其他选择 |
| --- | --- | --- |
| 替换学习者的产品和角色选择 | POST首选项 | 包括学习者希望为每个已启用的家庭保留的每个选择 |
| 添加或更新特定选择 | PATCH首选项 | 提供添加或更新选项；省略的或空的系列数组使其他选项保持不变 |
| 删除所选条件 | 带id的DELETE首选项 | 指定要删除的产品或角色ID；其余选择将保持不变 |
| 排除此学习者的培训（“不推荐”） | POST忽略 | 仅更改该学习对象的调用方排除；由`POST /learningObjects/query`使用`filter.excludeIgnoredRecommendations=true`应用 |
| 移除该排除 | DELETE忽略 | 使用相同的完整学习对象ID |

POST和PATCH接受JSON正文。 两个忽略操作和首选项DELETE均不忽略。

当提供的条件支持级别时，请特意包括级别。 在PATCH上省略或清空其`levels`数组不会保留以前的级别：将清除存储的级别，当为该系列启用级别时，将使用`ADVANCED`读取首选项。

### 分页和排序

这八个操作不支持`page[limit]`、`page[offset]`、`page[cursor]`或`sort`。 产品和角色查找返回适用的集合；将`ids`用于已知条件的聚焦批处理，而不是作为页面光标。

请勿添加来自其他API系列的分页参数。 不受支持的页面参数仍然可以触发请求验证，而不会限制此集合。 此系列没有要实现的页面大小默认值、支持的偏移上限或延续游标。

对于通过其他API发现ID，请遵循该端点的分页说明。 来自其他API的游标是其读取序列的连续值，而不是持久的同步检查点。

### 批次限制和费率

- 产品查找、角色查找和首选项DELETE每次调用最多接受&#x200B;**10个逗号分隔的查询ID**。 重复的ID仍会计入查询限制。
- 产品查找仅接受产品ID；角色查找仅接受角色ID。 首选项DELETE可以将产品和角色ID合并到同一查询中。
- 10-ID限制不是对前10个帐户条件的请求，也不是更大的页面设置。 不要将无关的API系列限制应用于这些调用。
- 每个操作每分钟发布&#x200B;**15个请求**。 在请求预算中包括ID发现、首选项读取和有意写入确认。

### 字段选择

三个GET操作支持通过`fields[resourceType]`选择字段。 此参数未列在API参考的操作参数表中。 字段名称是模型的API名称，而不是重命名的UI标签。

```http
GET https://learningmanager.adobe.com/primeapi/v2/recommendationProducts?fields[recommendationProduct]=name,description,imageUrl
GET https://learningmanager.adobe.com/primeapi/v2/recommendationRoles?fields[recommendationRole]=name,description,imageUrl
GET https://learningmanager.adobe.com/primeapi/v2/users/89701/recommendationPreferences?fields[userRecommendationPreferences]=products,roles
```

使用列出的模型字段名称，而不是JSON容器路径（如data.attributes.name）。 字段选择不会添加缺少的字段、展开相关资源或授予其他权限。 诊断缺失值时启动而不启动它。 如果在嵌入的条件模型上选择字段，请保留其`id`以供后续匹配。

### 包括支持和相关信息

**这八个操作中都不支持扩展。** 列出关系的模型无法使`include`在其终结点上可用。 首选项产品和角色是嵌入的属性，而不是包含的关系图形。

| # | 操作 | 学习者包括 | 管理操作并包括 | 读取相关信息的支持方式 |
| --- | --- | --- | --- | --- |
| 1 | GET /recommendationProducts | 不支持 | 不支持 | 读取查找属性和任何返回的页面链接；通过此操作不会扩展页面 |
| 2 | GET /recommendationRoles | 不支持 | 不支持 | 读取查找属性和任何返回的页面链接；通过此操作不会扩展页面 |
| 3 | GET/users/{userId}/recommendationPreferences | 不支持 | 不支持 | 读取嵌入的产品/角色，然后在单独的查找端点中使用其ID |
| 4 | POST/users/{userId}/recommendationPreferences | 不支持 | 不支持 | 使用GET自行首选项进行阅读；然后执行重点产品/角色查找 |
| 5 | PATCH/users/{userId}/recommendationPreferences | 不支持 | 不支持 | 使用GET自行首选项进行阅读；然后执行重点产品/角色查找 |
| 6 | DELETE/users/{userId}/recommendationPreferences | 不支持 | 不支持 | 使用GET自行首选项阅读剩余选项 |
| 7 | POST/recommendationPreferences/learningObjects/{loId}/ignore | 不支持 | 不支持 | 通过单独的学习对象Inspect培训并查看学习者推荐体验 |
| 8 | DELETE/recommendationPreferences/learningObjects/{loId}/ignore | 不支持 | 不支持 | 使用之前捕获的学习对象ID；不返回忽略列表资源 |

不要发送`include=products`、`include=roles`或`include=pages`期望扩展。 此系列中没有受支持的嵌套包含路径。 添加不受支持的查询不是授权相关信息的方法。

#### 步骤A：首先阅读干净的首选项

此示例假定产品和角色已启用，并且级别与角色关联。

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/89701/recommendationPreferences
```

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/users/89701/recommendationPreferences"
  },
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {
      "products": [
        {
          "id": "recommendationProduct:2101",
          "name": "Data Platform"
        },
        {
          "id": "recommendationProduct:2102",
          "name": "Workflow Tools"
        }
      ],
      "roles": [
        {
          "id": "recommendationRole:3101",
          "name": "Data Analyst",
          "levels": [
            "INTERMEDIATE"
          ]
        }
      ]
    }
  }
}
```

请阅读确切的密钥：

| 信息 | JSON路径 | 含义 |
| --- | --- | --- |
| 首选项标识 | data.type和data.id | userRecommendationPreferences及其完整的返回标识符 |
| 所选产品 | data.attributes.products | 嵌入的产品选择对象 |
| 产品标识符 | data.attributes.products[索引].id | 后续产品查找的ID |
| 产品显示名称 | data.attributes.products[索引].name | 附加到该选项的名称 |
| 所选角色 | data.attributes.roles | 嵌入的角色选择对象 |
| 角色标识符 | data.attributes.roles[索引].id | 用于后续角色查找的ID |
| 所选角色级别 | data.attributes.roles[索引].levels[0] | 启用角色级别时，一个有效的偏好设置级别 |

此示例中没有顶级`included`数组，并且没有要遍历的`data.relationships.products`或`data.relationships.roles`。 不要将嵌入对象移动到请求正文中的关系链接中。

#### 步骤B：在单独的呼叫中读取所选产品

从`data.attributes.products`复制产品ID并查询产品终结点，最多使用十个ID：

```http
GET https://learningmanager.adobe.com/primeapi/v2/recommendationProducts?ids=recommendationProduct:2101,recommendationProduct:2102
```

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/recommendationProducts?ids=recommendationProduct:2101,recommendationProduct:2102"
  },
  "data": [
    {
      "id": "recommendationProduct:2101",
      "type": "recommendationProduct",
      "attributes": {
        "name": "Data Platform",
        "description": "Data preparation and analytics",
        "imageUrl": "https://example.com/images/data-platform.png"
      }
    },
    {
      "id": "recommendationProduct:2102",
      "type": "recommendationProduct",
      "attributes": {
        "name": "Workflow Tools",
        "description": "Process design and automation"
      }
    }
  ]
}
```

对于每个所选产品，请将其准确ID与查找对象（其`type`为`recommendationProduct`）匹配。 例如，ID为`recommendationProduct:2102`的选择与具有相同ID和类型的产品资源匹配。 读取匹配对象的`attributes.description`或`attributes.imageUrl`（如果存在）。

此对是&#x200B;**(type， id)**。 嵌入的产品选择不需要自己的类型属性： `products`字段标识所需的查找类型。 不要将`data[0]`视为每个选择，或使用数字后缀作为标识。

#### 步骤C：分别读取所选角色

```http
GET https://learningmanager.adobe.com/primeapi/v2/recommendationRoles?ids=recommendationRole:3101
```

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/recommendationRoles?ids=recommendationRole:3101"
  },
  "data": [
    {
      "id": "recommendationRole:3101",
      "type": "recommendationRole",
      "attributes": {
        "name": "Data Analyst",
        "description": "Business analysis and reporting"
      }
    }
  ]
}
```

使用所需的类型`recommendationRole`和确切的选择ID查找角色资源。 其说明属于`data[index].attributes.description`。 学习者的选定级别属于嵌入的首选参数；请勿将其替换为角色查找中提供的假定级别。

#### 嵌套键、页面链接和缺少值

- `data.attributes.roles[index].levels[0]`是要读取的JSON响应路径，不是包含值。
- 如果产品或角色查找包含`data[index].relationships.pages.data`，请读取每个作为页面链接返回的`type`和`id`。 这些标识符来自查询响应。 它们不是整页内容，并且此系列不随“包含”扩展它们。
- 响应中没有页面链接不能证明不存在任何页面。 没有图像URL不是创建图像URL的指令。
- 如果选定的条件未显示在其活动条件查找中，请将其保持未解决状态并与管理员一起查看活动条件。 请勿创建属性或将它连接到其他ID。
- 没有返回选择的学习者仍可以拥有空属性的首选项资源。 缺少`products`或`roles`并不意味着缺少首选项资源本身。

#### 学习对象类型

首选项和条件响应具有固定的主要资源类型。 对于学习对象发现，主要类型为`learningObject`，而`attributes.loType`用于区分课程、学习路径或认证：

```json
{
  "data": [
    {
      "id": "course:4101",
      "type": "learningObject",
      "attributes": {
        "loType": "course"
      }
    },
    {
      "id": "learningProgram:4201",
      "type": "learningObject",
      "attributes": {
        "loType": "learningProgram"
      }
    },
    {
      "id": "certification:4301",
      "type": "learningObject",
      "attributes": {
        "loType": "certification"
      }
    }
  ]
}
```

对于忽略调用，复制返回的完整`id`，如`learningProgram:4201`。 不要将`learningObject`替换为其前缀ID。 “忽略”操作接受此处显示的三种培训类型，而非工作辅助。

## 资源字段和关系引用

### 产品和角色查找字段

| JSON密钥或字段 | 类型 | 说明和用法 |
| --- | --- | --- |
| data[].id | 字符串 | 完整条件ID；从匹配的产品或角色GET获取 |
| data[].type | 字符串 | recommendationProduct或recommendationRole；将其与id一起使用 |
| data[].attributes.name | 字符串 | 条件的显示名称 |
| data[].attributes.description | 字符串，如果存在 | 条件描述 |
| data[].attributes.imageUrl | 字符串，如果存在 | 返回的图像URL；本指南中的example.com URL具有说明性 |
| 色阶 | API参考中显示的数组字段 | 产品/角色查找响应不会提供学习者选择的级别；请阅读有关该信息的首选项资源 |
| data[].relationship.pages.data | 标识符数组（如果存在） | 具有返回类型和ID的页面链接；不支持在这些操作中包含扩展 |
| links.self | 字符串 | 当前资源请求URL |

不要通过假定产品或角色查找将返回`levels`来生成级别选择器。 使用允许的级别名称和帐户的级别关联。 这些查找操作不配置该关联。

### 首选项读取字段

| JSON键 | 类型 | 说明和用法 |
| --- | --- | --- |
| data.id | 字符串 | 完成userRecommendationPreferences ID；将其复制到首选项POST/PATCH正文中 |
| data.type | 字符串 | userrecommendationPreferences |
| data.attributes.products | 嵌入的对象数组（如果存在） | 学习者的可用产品选择 |
| data.attributes.products[].id | 字符串 | GET/recommendationProducts中的产品ID |
| data.attributes.products[].name | 字符串，如果存在 | 所选产品的显示名称 |
| data.attributes.products[].levels | 字符串数组（如果适用） | 如果启用了产品级别，则提供一个有效的偏好设置级别 |
| data.attributes.roles | 嵌入的对象数组（如果存在） | 学习者的有效角色选择 |
| data.attributes.roles[].id | 字符串 | GET/recommendationRoles中的角色ID |
| data.attributes.roles[].name | 字符串，如果存在 | 所选角色的显示名称 |
| data.attributes.roles[].levels | 字符串数组（如果适用） | 如果启用了角色级别，则提供一个有效的偏好设置级别 |

只有关联的系列使用级别。 如果该系列有一个没有存储级别的选择，则其首选项读取使用`ADVANCED`。 选择并不证明学习者可以访问与该条件关联的每个培训。

### 首选项请求字段

| JSON键 | 类型 | POST要求 | PATCH使用情况 |
| --- | --- | --- | --- |
| 数据 | 对象 | 必填项 | 必填项 |
| data.id | 字符串 | 必需；使用自首选项GET的data.id | 必需；使用相同的学习者首选项ID |
| data.type | 字符串 | 必需；userRecommendationPreferences | 必需；userRecommendationPreferences |
| data.attributes | 对象 | 提供启用的标准系列 | 提供添加或更新选项 |
| data.attributes.products | 对象数组 | 启用产品条件时为非空 | 省略/空使产品选项保持不变 |
| data.attributes.products[].id | 字符串 | 每种产品选择都需要；从产品查找中复制 | 每个提供的产品选项都需要 |
| data.attributes.products[].levels | 字符串数组 | 仅当级别属于产品时才可选；最多一个值 | 提供的没有级别的选择将清除其存储级别 |
| data.attributes.roles | 对象数组 | 启用角色条件时为非空 | 省略/空使角色选择保持不变 |
| data.attributes.roles[].id | 字符串 | 每个角色选择都需要；从角色查找复制 | 每个提供的角色选择都需要 |
| data.attributes.roles[].levels | 字符串数组 | 仅当级别属于角色时才可选；最多一个值 | 提供的没有级别的选择将清除其存储级别 |

请勿发送全局条件名称、说明、图像或页面关系以通过首选项写入更改其定义。 仅使用此处显示的选择字段。 这些记录不会更新技能或推荐分数。

## 端点1

**GET/recommendationProducts**

为学习者的首选项选择加载产品或主题条件。 使用重点ID查找来读取学习者已选择条件的元数据。

**学习者：**&#x200B;学习者:read。 **管理员：**&#x200B;不受支持。 **支持的速率：**&#x200B;每分钟15个请求。 **请求正文：**&#x200B;无正文。

### 前提条件和参数

为了获得干净列表，推荐体验必须处于活动状态，并且必须启用产品标准。 管理员拥有推荐配置和活动值；学习者的默认结果还取决于配置的可见性、目录访问权限和培训映射。

| 参数 | 位置和类型 | 必填项 | 默认值或允许的值 | 使用情况 |
| --- | --- | --- | --- | --- |
| ids | 查询；逗号分隔的字符串ID | 否 | 省略；最多10个 | 使用此终结点数据[].id中的完整recommendationProduct ID；此处不接受角色ID |
| filter.showAllRecommendationCriteria | 查询；布尔值 | 否 | false； true或false | 如果没有ID，true会读取帐户的所有活动产品条件，而不是应用学习者目录筛选 |
| 字段[recommendationProduct] | 查询；用逗号分隔的字段名称 | 否 | 省略；ID、名称、描述、imageUrl、页面、级别 | 可选的字段选择；它未列在此操作的API引用参数表中 |

当ids存在时，它会直接选择请求的条件；show-all参数将被忽略。 显式ID查找仍仅限于帐户中的活动产品条件，但不会运行默认的可见ID发现步骤。 首先进行干净的调用，以检查产品可用性，而不是使用ID作为功能配置检查。

### 清理请求和响应

```http
GET https://learningmanager.adobe.com/primeapi/v2/recommendationProducts
```

**200 OK**，缩短的响应：

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/recommendationProducts"
  },
  "data": [
    {
      "id": "recommendationProduct:2101",
      "type": "recommendationProduct",
      "attributes": {
        "name": "Data Platform",
        "description": "Data preparation and analytics",
        "imageUrl": "https://example.com/images/data-platform.png"
      }
    },
    {
      "id": "recommendationProduct:2102",
      "type": "recommendationProduct",
      "attributes": {
        "name": "Workflow Tools",
        "description": "Process design and automation"
      }
    }
  ]
}
```

读取每个对象的`data[index].id`并确认`data[index].type = recommendationProduct`。 在产品选择或后续查找中使用完整ID。 说明性值小于`attributes`。

### 重点查找和全部活动查找

从产品列表中复制ID：

```http
GET https://learningmanager.adobe.com/primeapi/v2/recommendationProducts?ids=recommendationProduct:2101,recommendationProduct:2102
```

要在没有学习者目录筛选的情况下检索活动帐户产品条件，请省略ID并使用公共查询参数：

```http
GET https://learningmanager.adobe.com/primeapi/v2/recommendationProducts?filter.showAllRecommendationCriteria=true
```

API引用描述提到了recommendationCriteria筛选器。 此操作不需要此类附加参数；请直接使用showAllRecommendationCriteria，如上所示。 它不包括非活动或已弃用的值，并且不授予培训访问权限。

### 分页、排序、包含和警告

- 不支持分页、排序或包含扩展。 10-ID上限是查询批处理限制，而不是最大未筛选集合大小。
- 拒绝格式错误的ID。 结果中遗漏缺失、非活动或来自其他帐户的格式正确的ID；查找可能返回`data: []`，值为200。
- 不要假定通告级别模型字段已由此查找填充。 从学习者首选项中读取选定的级别，并使用帐户的级别关联。
- 全局产品定义在管理员应用程序中管理。 首选项写入选定产品；它们不会重命名或编辑它们。
- 仅在存在可选页面链接时读取它。 页面关系不添加include参数。

### 错误和故障排除

| HTTP结果 | 条件 | 故障排除 |
| --- | --- | --- |
| 401 | 凭据或管理员上下文无效 | [凭据和有效角色](#credentials-and-effective-role) |
| 400 | 产品条件在干净列表中不可用 | [已禁用查找条件系列](#disabled-lookup-criterion-family) |
| 400 | 格式不正确的产品ID | [格式错误的查找条件ID](#malformed-lookup-criterion-ids) |
| 400 | 超过10个查询ID | [查询ID限制](#query-id-limit) |
| 400 | 字段选择器无效 | [字段选择器键](#incorrect-field-selector-key)和[值](#incorrect-field-selector-value)不正确 |
| 200，数据为空 | 此结果中没有匹配的有效条件 | [空条件查找](#empty-criterion-lookup) |

有关标头错误，请参阅[不支持的媒体类型](#unsupported-media-types)。

## 端点2

**GET/recommendationRoles**

为学习者的偏好设置选择加载业务角色条件。 推荐角色可以在UI中重命名，但不是ALM帐户权限角色。

**学习者：**&#x200B;学习者:read。 **管理员：**&#x200B;不受支持。 **支持的速率：**&#x200B;每分钟15个请求。 **请求正文：**&#x200B;无正文。

### 前提条件和参数

对于干净的列表，推荐体验必须处于活动状态，并且必须启用角色标准。 “管理员”控制已启用的系列、活动值和学习者可见性。 作者维护相关的培训映射。

| 参数 | 位置和类型 | 必填项 | 默认值或允许的值 | 使用情况 |
| --- | --- | --- | --- | --- |
| ids | 查询；逗号分隔的字符串ID | 否 | 省略；最多10个 | 使用此终结点数据[].id中的完整recommendationRole ID；此处不接受产品ID |
| filter.showAllRecommendationCriteria | 查询；布尔值 | 否 | false； true或false | 如果没有ID，true会读取帐户的所有活动角色条件，而不是应用学习者目录筛选 |
| 字段[recommendationRole] | 查询；用逗号分隔的字段名称 | 否 | 省略；ID、名称、描述、imageUrl、页面、级别 | 可选的字段选择；它未列在此操作的API引用参数表中 |

当ids存在时，将忽略show-all参数。 显式查找仍将结果限制为帐户中的活动角色条件，但会绕过默认的可见ID发现步骤及其角色启用检查。 检查配置时使用清空列表调用。

### 清理请求和响应

```http
GET https://learningmanager.adobe.com/primeapi/v2/recommendationRoles
```

**200 OK**，缩短的响应：

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/recommendationRoles"
  },
  "data": [
    {
      "id": "recommendationRole:3101",
      "type": "recommendationRole",
      "attributes": {
        "name": "Data Analyst",
        "description": "Business analysis and reporting"
      }
    },
    {
      "id": "recommendationRole:3102",
      "type": "recommendationRole",
      "attributes": {
        "name": "Integration Specialist",
        "description": "Connecting business applications"
      }
    }
  ]
}
```

读取`data[index].id`和`data[index].type = recommendationRole`。 在`attributes.roles`中使用这些ID写入首选项，而不是作为用户帐户角色分配。

### 重点查找和全部活动查找

从角色列表中复制角色ID：

```http
GET https://learningmanager.adobe.com/primeapi/v2/recommendationRoles?ids=recommendationRole:3101,recommendationRole:3102
GET https://learningmanager.adobe.com/primeapi/v2/recommendationRoles?filter.showAllRecommendationCriteria=true
```

请使用这些选项作为单独的替代项。 第二个调用会忽略ID，并在没有学习者目录筛选的情况下检索活动帐户角色条件。 即使API引用描述提到了过滤器，也不需要额外的recommendationCriteria过滤器。

### 分页、排序、包含和警告

- 不支持分页、排序或包含扩展。 未筛选的收藏集不是包含十条记录的页面。
- 格式错误的角色ID验证失败。 格式完好的缺失、非活动或跨帐户ID将被忽略，这可能会留出一个空的200阵列。
- 代码不提供学习者选择的角色级别。 当级别与角色相关联时，首选项读取将带有选定的级别。
- 如果级别属于产品，则不要将级别附加到POST或PATCH中的角色选择。
- 所选角色不会授予培训访问权限，也不会授予以管理员、作者或其他用户身份执行操作的权限。

### 错误和故障排除

| HTTP结果 | 条件 | 故障排除 |
| --- | --- | --- |
| 401 | 凭据或管理员上下文无效 | [凭据和有效角色](#credentials-and-effective-role) |
| 400 | 角色条件在清除列表中不可用 | [已禁用查找条件系列](#disabled-lookup-criterion-family) |
| 400 | 角色ID格式不正确 | [格式错误的查找条件ID](#malformed-lookup-criterion-ids) |
| 400 | 超过10个查询ID | [查询ID限制](#query-id-limit) |
| 400 | 字段选择器无效 | [字段选择器键](#incorrect-field-selector-key)和[值](#incorrect-field-selector-value)不正确 |
| 200，数据为空 | 此结果中没有匹配的有效条件 | [空条件查找](#empty-criterion-lookup) |

有关标头错误，请参阅[不支持的媒体类型](#unsupported-media-types)。

## 端点3

**GET/users/{userId}/recommendationPreferences**

阅读已登录学习者的当前产品和角色偏好设置。 在替换POST之前使用此调用并确认支持的首选项更改。

**学习者：**&#x200B;学习者:read；仅自己。 **管理员：**&#x200B;不受支持。 **支持的速率：**&#x200B;每分钟15个请求。 **请求正文：**&#x200B;无正文。

### 前提条件和参数

推荐体验必须处于活动状态。 使用相同的学习者令牌获取来电者的用户ID：

```http
GET https://learningmanager.adobe.com/primeapi/v2/user
```

简短的身份验证响应方式：

```json
{
  "data": {
    "id": "89701",
    "type": "user",
    "attributes": {
      "name": "Jordan Lee"
    }
  }
}
```

| 参数 | 位置和类型 | 必填项 | 源值或允许的值 | 使用情况 |
| --- | --- | --- | --- | --- |
| userId | 路径；字符串 | 是 | GET/user： data.id | 必须确定令牌的学习者 |
| 字段[userRecommendationPreferences] | 查询；用逗号分隔的字段名称 | 否 | id、产品、角色 | 可选的字段选择；省略以得到干净的响应 |

此终结点上没有任意用户读取权限。 管理员令牌无法通过此路径读取其他人的首选项。

### 清理请求和响应

```http
GET https://learningmanager.adobe.com/primeapi/v2/users/89701/recommendationPreferences
```

**200良好**，对于与角色关联的级别的帐户的响应缩短：

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/users/89701/recommendationPreferences"
  },
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {
      "products": [
        {
          "id": "recommendationProduct:2101",
          "name": "Data Platform"
        },
        {
          "id": "recommendationProduct:2102",
          "name": "Workflow Tools"
        }
      ],
      "roles": [
        {
          "id": "recommendationRole:3101",
          "name": "Data Analyst",
          "levels": [
            "INTERMEDIATE"
          ]
        }
      ]
    }
  }
}
```

为同一学习者的POST或PATCH正文复制`data.id`。 路径使用`89701`，而正文使用返回的`userRecommendationPreferences:89701`标识符。

如果未返回任何选项，则首选项资源仍然存在：

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/users/89701/recommendationPreferences"
  },
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {}
  }
}
```

使用此GET可在学习者首次编写之前获取首选项资源ID。 不要将空属性视为缺少的用户或缺少的首选项资源。

### 分页、排序、包含和警告

- 这是单资源读取，没有分页或排序参数。
- 不支持包含扩展。 在`data.attributes.products`和`data.attributes.roles`中嵌入了产品和角色。
- 对于说明或图像，请在单独的产品或角色GET调用中使用其完整ID，如[相关信息演练](#include-support-and-related-information)中所述。
- 仅活动条件作为产品和角色选择返回。 不要将缺少的选择等同于缺少的全球定义。
- 当某个系列启用了级别时，没有级别的已存储选择将读取为`ADVANCED`。 对于无级别关联的系列，将省略级别。
- 此响应不会列出忽略的培训，也不是推荐结果订阅源。

### 错误和故障排除

| HTTP结果 | 条件 | 故障排除 |
| --- | --- | --- |
| 401 | 凭据或管理员上下文无效 | [凭据和有效角色](#credentials-and-effective-role) |
| 400 | userId与令牌的学习者不同 | [仅自己用户和首选项ID](#self-only-user-and-preference-ids) |
| 400 | 推荐体验未启用 | [推荐功能未启用](#recommendation-feature-not-live) |
| 400 | 字段选择无效 | [字段选择器键](#incorrect-field-selector-key)和[值](#incorrect-field-selector-value)不正确 |
| 400 | 接受标头不正确 | [不支持的媒体类型](#unsupported-media-types) |

在管理员或作者UI中，如果现有自助首选项资源的属性为空，则会成功读取，而不会出现修复错误。

## 端点4

**POST/users/{userId}/recommendationPreferences**

创建或重新创建学习者的产品和角色偏好设置。 **这是替换操作：**&#x200B;以前的产品和角色选择将被删除并由提供的集合替换。

**学习者：**&#x200B;学习者:write；仅自己。 **管理员：**&#x200B;不受支持。 **支持的速率：**&#x200B;每分钟15个请求。 **请求正文：**&#x200B;需要JSON。 还可使用学习者:read进行ID发现和回读。

### 要替换的先决条件和ID

1. **开发人员：**&#x200B;将/userGET与学习者的令牌结合使用以获取userId。 读取GET/users/{userId}/recommendationPreferences并复制其data.id作为正文。
2. **管理员：**&#x200B;确认推荐体验是否有效，并确定每个已启用的条件系列。
3. **管理员：**&#x200B;对于以下主要示例，必须同时启用产品和角色，并使用与角色关联的级别。
4. **开发人员：**&#x200B;从/recommendationProductsGET获取活动产品ID，从/recommendationRoles获取活动GETID。 用这些帐户值替换所有示例ID。
5. **学习者和开发人员：**&#x200B;查看现有选择和建议的替换。 包括学习者要保留的所有产品和角色选择；每个已启用系列至少需要一种选择。

| 采样值 | 替换为 |
| --- | --- |
| 路径用户ID89701 | /user：已登录学习者的data.idGET |
| 正文userRecommendationPreferences：89701 | GET自行首选项：同一学习者的data.id |
| recommendationProduct：2101 | GET/recommendationProducts返回的产品ID |
| recommendationRole：3101 | /recommendationRoles返回的GETID |
| 中级 | 对于启用了角色级别的帐户，学习者预期允许的角色级别 |

首选项写入根据活动帐户条件检查提供的产品和角色ID。 他们不会根据姓名或ID创建新定义，也不会授予相关培训的访问权限。

### 参数

| 参数 | 位置和类型 | 必填项 | 使用情况 |
| --- | --- | --- | --- |
| userId | 路径；字符串 | 是 | 学习者自己的用户ID （来自GET/user） |
| 正文 | 正文； JSON对象 | 是 | 具有返回的首选项ID、type=userRecommendationPreferences和product/role choice属性的数据包装 |

使用详细的[请求字段引用](#preference-request-fields)。 API引用摘要模型未列出每个偏好设置属性；请保留完整的数据包装和属性数组，如下所示。

### 方法、路径和粘贴准备体

```http
POST https://learningmanager.adobe.com/primeapi/v2/users/89701/recommendationPreferences
Content-Type: application/vnd.api+json;charset=UTF-8
```

在将此JSON粘贴到请求正文字段之前，请替换示例ID并确认先决条件：

```json
{
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {
      "products": [
        {
          "id": "recommendationProduct:2101"
        }
      ],
      "roles": [
        {
          "id": "recommendationRole:3101",
          "levels": [
            "INTERMEDIATE"
          ]
        }
      ]
    }
  }
}
```

此示例用一个产品和一个INTERMEDIATE级别的角色替换所选内容。 它不是向现有集合附加这些选项的指令。

### 成功的响应和确认

```http
HTTP/1.1 202 Accepted
```

**没有响应正文**。 API引用为此操作列出了200；成功的响应为“202已接受”。 不从此响应分析更新的首选项资源。

1. 使用学习者:read调用/users/89701/recommendationPreferencesGET。
2. 将返回的产品和角色ID与预期替换进行比较。 替换中遗漏的选项将不会保留。
3. 检查相关系列的返回级别。 对说明和图像使用单独的产品或角色查找。

替换后的示例选区形状，缩写为：

```json
{
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {
      "products": [
        {
          "id": "recommendationProduct:2101",
          "name": "Data Platform"
        }
      ],
      "roles": [
        {
          "id": "recommendationRole:3101",
          "name": "Data Analyst",
          "levels": [
            "INTERMEDIATE"
          ]
        }
      ]
    }
  }
}
```

### 其他帐户配置的正文

仅使用与帐户的已启用系列和级别关联匹配的变量。 下面的每个JSON对象都是&#x200B;**替换正文**，而不是增量更新。 上述方法、自限权限、路径、ID替换步骤和回读过程适用于每个变体。

#### 仅具有产品级别的产品

**先决条件：**&#x200B;启用产品条件、禁用角色条件以及与产品关联的级别。 从/recommendationProductsGET获取产品ID。

```json
{
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {
      "products": [
        {
          "id": "recommendationProduct:2101",
          "levels": [
            "BEGINNER"
          ]
        }
      ]
    }
  }
}
```

#### 仅具有角色级别的角色

**先决条件：**&#x200B;启用角色条件、禁用产品条件以及与角色关联的级别。 从/recommendationRolesGET获取角色ID。

```json
{
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {
      "roles": [
        {
          "id": "recommendationRole:3101",
          "levels": [
            "INTERMEDIATE"
          ]
        }
      ]
    }
  }
}
```

#### 无级别的产品和角色

**前提条件：**&#x200B;两个系列均已启用；两个系列均未使用级别。 从各自的查找端点获取两个ID。

```json
{
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {
      "products": [
        {
          "id": "recommendationProduct:2101"
        }
      ],
      "roles": [
        {
          "id": "recommendationRole:3101"
        }
      ]
    }
  }
}
```

#### 产品和角色（含产品级别）

**先决条件：**&#x200B;同时启用两个系列；级别与产品相关，而不是与角色相关。 从各自的查找端点获取两个ID。

```json
{
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {
      "products": [
        {
          "id": "recommendationProduct:2101",
          "levels": [
            "ADVANCED"
          ]
        }
      ],
      "roles": [
        {
          "id": "recommendationRole:3101"
        }
      ]
    }
  }
}
```

对于没有级别的单个启用的系列，从该系列的选择对象中省略级别成员。 不要发送已禁用的系列来满足为其他配置编写的示例。

### 分页、排序、包含和警告

- 此写入不支持分页、排序或包含参数。 回读和元数据查找是单独的请求。
- 每个已启用的POST系列必须至少有一个选择。 空数组不能跳过已启用的系列。
- 对每个条件ID使用一个条目。 最多只能接受一个层级，并且仅接受相关家庭。
- 将名称、描述、图像URL和页面链接保留在写入正文之外。 它们不是全局定义更新。
- 替换首选项不会清除学习者的推荐忽略列表或更改帐户推荐设置。

### 错误和故障排除

| HTTP结果 | 条件 | 故障排除 |
| --- | --- | --- |
| 401 | 凭据或有效角色错误 | [凭据和有效角色](#credentials-and-effective-role) |
| 400 | 路径或首选项正文ID不是调用方的 | [仅自己用户和首选项ID](#self-only-user-and-preference-ids) |
| 400 | 推荐体验未启用 | [推荐功能未启用](#recommendation-feature-not-live) |
| 400 | POST中缺少已启用的系列 | [必需的POST选择](#required-post-selections) |
| 400 | 已禁用提供的系列 | [已禁用负载条件系列](#disabled-payload-criterion-family) |
| 400 | 映射到错误系列的级别 | [与错误的系列对应的级别](#levels-on-the-wrong-family) |
| 400 | 选定的ID无效 | [所选产品或角色ID无效](#invalid-selected-product-or-role-ids) |
| 400 | 多个或无效的级别值 | [多个级别](#multiple-levels-for-one-choice)和[无效的级别值](#invalid-level-value) |
| 400 | 一个ID的条目发生冲突 | [重复选择冲突](#conflicting-duplicate-choices) |
| 400 | 无效的正文包装、类型或JSON | [缺少数据对象](#missing-data-object)、[属性类型](#incorrect-attribute-type)和[JSON正文](#invalid-json-body) |

有关内容类型和资源类型错误，请参阅[不支持的媒体类型](#unsupported-media-types)和[无法识别的首选项资源类型](#unrecognized-preference-resource-type)。

## 端点5

**PATCH/users/{userId}/recommendationPreferences**

添加或更新选定的产品或角色选择，而无需替换学习者的其他选择。 更新具有所提供ID的现有条目；可以添加新的活动条件。

**学习者：**&#x200B;学习者:write；仅自己。 **管理员：**&#x200B;不受支持。 **支持的速率：**&#x200B;每分钟15个请求。 **请求正文：**&#x200B;需要JSON。 使用学习者:read进行发现和确认。

### 前提条件和参数

1. **开发人员：**&#x200B;从GET/user获取调用者的用户ID，从GET自行首选项获取正文首选项ID。
2. **管理员：**&#x200B;确认推荐体验有效，并且正在更改的系列已启用。
3. **管理员：**&#x200B;主要示例需要与角色关联的级别。
4. **开发人员：**&#x200B;从/recommendationRoles复制recommendationRole：3101，将GET替换为预期的活动帐户ID。 在正文中使用实际返回的自首选项ID。
5. **学习者和开发人员：**&#x200B;查看预期的更改。 在保留或更改以前选择的级别时包括一个显式级别。

| 参数 | 位置和类型 | 必填项 | 使用情况 |
| --- | --- | --- | --- |
| userId | 路径；字符串 | 是 | 来自GET/user的来电者身份 |
| 正文 | 正文； JSON对象 | 是 | 具有调用方首选项ID、type=userRecommendationPreferences和提供的选项的数据包装 |

PATCH不要求提供所有已启用的系列。 省略或空的产品或角色阵列将使该系列的现有选择保持不变。

### 方法、路径和粘贴准备体

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/users/89701/recommendationPreferences
Content-Type: application/vnd.api+json;charset=UTF-8
```

**必需的设置：**&#x200B;角色已启用；与角色关联的级别。 使用上述发现端点替换用户ID、首选项ID和角色ID。

```json
{
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {
      "roles": [
        {
          "id": "recommendationRole:3101",
          "levels": [
            "ADVANCED"
          ]
        }
      ]
    }
  }
}
```

这会将提供的角色选择更改为ADVANCED。 其他角色和产品不会因省略而被删除。

### 成功的响应和确认

```http
HTTP/1.1 202 Accepted
```

**没有响应正文**。 API参考列出200；成功的响应为“已接受202”。

1. 向学习者:read阅读/users/89701/recommendationPreferencesGET。
2. 在data.attributes.roles下按角色的完整ID查找更新的角色。
3. 确认其级别为“高级”，并将其他选择与更改前首选项进行比较。

回读响应的角色部分被缩短；未显示其他选择：

```json
{
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {
      "roles": [
        {
          "id": "recommendationRole:3101",
          "name": "Data Analyst",
          "levels": [
            "ADVANCED"
          ]
        }
      ]
    }
  }
}
```

### 产品更新示例

**必需的设置：**&#x200B;已启用产品且与产品关联的级别。 这是主角色级别示例的替代配置。 从GET/recommendationProducts获取recommendationProduct：2102；保留相同的调用者和自偏好标识。

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/users/89701/recommendationPreferences
Content-Type: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {
      "products": [
        {
          "id": "recommendationProduct:2102",
          "levels": [
            "BEGINNER"
          ]
        }
      ]
    }
  }
}
```

通过GET自行首选项确认所选产品的级别。 其他产品和角色选择将保留，除非通过DELETE明确删除。

### 默认提供的角色级别

**必需的设置：**&#x200B;已启用角色以及与角色关联的级别。 仅当学习者希望使用默认级别而不是保留以前级别时，才使用此身体。 从GET/recommendationRoles获取角色ID，从GET自行首选项获取首选项ID。

```http
PATCH https://learningmanager.adobe.com/primeapi/v2/users/89701/recommendationPreferences
Content-Type: application/vnd.api+json;charset=UTF-8
```

```json
{
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {
      "roles": [
        {
          "id": "recommendationRole:3101"
        }
      ]
    }
  }
}
```

对于此提供的选项，省略级别将清除存储的级别；在启用角色级别时，首选项GET使用ADVANCED。 这不会删除角色选择。 要保留以前的级别，请显式发送允许的值。

### 分页、排序、包含和警告

- PATCH不支持分页、排序或包含扩展。
- 空系列数组不会删除选项。 使用具有所选删除条件ID的DELETE。
- 提供的选择级别不是部分子字段更新：忽略级别不会保留存储的级别。
- 根据提供的条件，最多只能接受一个允许级别。 级别必须与帐户的家族关联相匹配。
- 在正文中使用唯一的标准ID并仅发送选择字段，而不发送全局元数据。

### 错误和故障排除

| HTTP结果 | 条件 | 故障排除 |
| --- | --- | --- |
| 401 | 凭据或有效角色错误 | [凭据和有效角色](#credentials-and-effective-role) |
| 400 | 路径或正文首选项ID不是调用方的 | [仅自己用户和首选项ID](#self-only-user-and-preference-ids) |
| 400 | 推荐体验未启用 | [推荐功能未启用](#recommendation-feature-not-live) |
| 400 | 已禁用提供的系列 | [已禁用负载条件系列](#disabled-payload-criterion-family) |
| 400 | 映射到错误系列的级别 | [与错误的系列对应的级别](#levels-on-the-wrong-family) |
| 400 | 选定的ID无效 | [所选产品或角色ID无效](#invalid-selected-product-or-role-ids) |
| 400 | 多个级别或级别无效 | [多个级别](#multiple-levels-for-one-choice)和[无效的级别值](#invalid-level-value) |
| 400 | 重复的选项有冲突 | [重复选择冲突](#conflicting-duplicate-choices) |
| 400 | 无效的正文包装、属性类型或JSON | [缺少数据](#missing-data-object)、[属性类型](#incorrect-attribute-type)和[JSON正文](#invalid-json-body) |

“缺失启用系列”POST规则不适用于PATCH。 有关标头或资源类型错误，请参阅[不支持的媒体类型](#unsupported-media-types)和[无法识别的首选项资源类型](#unrecognized-preference-resource-type)。

## 端点6

**DELETE/users/{userId}/recommendationPreferences**

从已登录的学习者中删除选定的产品或角色偏好设置。 此操作将删除个人选择，而不是帐户的全局条件定义。

**学习者：**&#x200B;学习者:write；仅自己。 **管理员：**&#x200B;不受支持。 **支持的速率：**&#x200B;每分钟15个请求。 **请求正文：**&#x200B;无正文。 IDS查询是必需的。

### 前提条件和参数

1. 从具有相同学习者令牌的GET/user中获取学习者的用户ID。
2. 阅读GET/users/{userId}/recommendationPreferences以确定要删除的所选产品和角色ID。 产品ID也来自GET/recommendationProducts；角色ID来自GET/recommendationRoles。
3. 确认删除操作是学习者的预期操作。 推荐体验必须处于活动状态。
4. 为每个请求最多准备10个完整的标准ID。 之后，使用学习者:read检查结果。

| 参数 | 位置和类型 | 必填项 | 使用情况 |
| --- | --- | --- | --- |
| userId | 路径；字符串 | 是 | 来自GET/user的来电者自己的用户ID |
| ids | 查询；逗号分隔的字符串ID | 是 | 来自首选项选择或匹配条件查找的产品或角色ID；最多10个；这两种类型都可以组合 |

使用完整的字符串，包括recommendationProduct或recommendationRole前缀。 提供名称、数字后缀或首选项资源ID不能替代条件ID。

### 请求和响应

在使用此无体请求之前，请替换示例用户ID和条件ID：

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/users/89701/recommendationPreferences?ids=recommendationProduct:2101,recommendationRole:3101
```

```http
HTTP/1.1 204 No Content
```

**没有请求正文并且没有响应正文**。 API引用为此操作列出了200；成功删除将返回204 No Content。

### 确认结果

1. 使用学习者:read阅读/users/89701/recommendationPreferencesGET。
2. 检查返回的选择中是否不再包含预期的标准ID。
3. 确认学习者要保留的其他选项仍然存在。

如果未返回活动选项，则缩短的响应可能为：

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/users/89701/recommendationPreferences"
  },
  "data": {
    "id": "userRecommendationPreferences:89701",
    "type": "userRecommendationPreferences",
    "attributes": {}
  }
}
```

首选项资源可以保持为空属性。 不要期望DELETE删除用户或全局产品或角色资源。

### 分页、排序、包含和警告

- 不支持分页、排序或包含扩展。
- 所需的ids查询是选定的删除列表，而不是返回集合的页面或过滤器。
- 删除条件偏好设置也会删除其级别选择；此处没有特定于级别的DELETE参数。
- 在204版本中，删除已移除的选项仍可成功。 此状态不能证明删除了全局标准。
- 请勿使用空ID值来清除整个首选项资源。 获取所需的标准ID并发送显式批处理。
- 此调用不会清除被忽略的培训或更改全局推荐配置。

### 错误和故障排除

| HTTP结果 | 条件 | 故障排除 |
| --- | --- | --- |
| 401 | 凭据或有效角色错误 | [凭据和有效角色](#credentials-and-effective-role) |
| 400 | 用户ID不是来电者的学习者 | [仅自己用户和首选项ID](#self-only-user-and-preference-ids) |
| 400 | 推荐体验未启用 | [推荐功能未启用](#recommendation-feature-not-live) |
| 400 | 缺少IDS查询 | [缺少DELETEID](#missing-delete-ids) |
| 400 | ID不包含可用值 | [空白DELETEID](#blank-delete-ids) |
| 400 | 产品或角色ID格式无效 | [格式错误的DELETE标准ID](#malformed-delete-criterion-ids) |
| 400 | 超过10个查询ID | [查询ID限制](#query-id-limit) |

## 端点7

**POST/recommendationPreferences/learningObjects/{loId}/ignore**

将一个学习对象添加到已登录学习者的推荐忽略列表。 将此选项用于学习者个人请勿推荐此工作流程，不得从帐户中删除培训。

**学习者：**&#x200B;学习者:write；调用者自己的忽略列表。 **管理员：**&#x200B;不受支持。 **支持的速率：**&#x200B;每分钟15个请求。 **请求正文：**&#x200B;无正文。

### 前提条件和参数

1. 使用目标学习者的令牌和启用了推荐体验的帐户。
2. 选择学习者希望更改其排除规则的现有测试培训。
3. 使用适当的filter.loTypes值，从/learningObjectsGET获取其完整ID。 使用/learningObjects/{id}GET检查所选培训。 [查找所需的ID](#find-the-ids-you-need)部分列出了每个接受类型的发现调用。
4. 接受的类型包括课程、学习计划和认证。 请勿提交工作辅助或重命名学习路径的API ID前缀。

| 参数 | 位置和类型 | 必填项 | 源表单和已接受表单 |
| --- | --- | --- | --- |
| loId | 路径；字符串 | 是 | 学习对象发现/详细信息的完整ID：课程：4101、学习计划：4201或认证：4301 |

该操作没有userId参数。 访问令牌确定已更改其忽略列表。

### 无体请求和响应

将课程：4101替换为所选课程的完整返回ID：

```http
POST https://learningmanager.adobe.com/primeapi/v2/recommendationPreferences/learningObjects/course:4101/ignore
```

```http
HTTP/1.1 202 Accepted
```

不要发送JSON正文。 API引用为此操作列出了200；成功的响应为&#x200B;**已接受202，没有正文**。

该请求仅检查ID是否格式正确，类型是否为课程、学习路径或认证（不是工作辅助），以及为帐户启用推荐标准；否则，它将返回HTTP 400。 它&#x200B;**不**&#x200B;检查培训是否存在。 格式良好但未知的ID也会返回202，因此HTTP 202确认请求已被接受，而不是确认培训已被找到。

对于学习路径或认证，请在同一路径中使用自己的完整标识符，例如learningProgram：4201或认证：4301。 这些ID可从相应的学习对象发现调用中获取，而无需更改课程ID的前缀。

### 确认接受并查看学习者体验

1. 检查202响应，并在应用程序的操作记录中保留完整的学习对象ID。
2. 要检查排除情况，请使用`POST /learningObjects/query`和`filter.excludeIgnoredRecommendations=true`查询同一学习者的学习对象（请参阅目录API指南）。 仅在该查询应用忽略列表，并且仅在筛选器为`true`时应用；默认值为`false`。 它适用于`filter.loTypes`中的学习对象类型（默认`course`），在提供`ids`时已跳过。 `GET /learningObjects`不应用忽略列表，因此不要使用它来确认更改。 本指南未记录对`GET /recommendations`的忽略列表的任何效果。
3. 如果学习者之后选择移除排除项，请对同一忽略路径和ID使用DELETE。

此八操作系列中没有忽略列表GET操作。 “GET自己”偏好设置包含产品和角色选项，而不包含忽略的学习对象。

### 分页、排序、包含和警告

- 每个调用处理一个学习对象。 没有批次ID查询、分页、排序或包含扩展。
- 该操作仅更改呼叫者的个人排除。 但不会删除或弃用课程、删除注册或更改目录访问权限。
- 添加现有忽略条目不会为同一学习者和学习对象创建第二个排除。
- 使用为目标帐户和学习者工作流程返回的学习对象ID。 请先阅读培训，然后再更改其排除规则。
- 全局标准配置和培训映射仍归管理员和作者所有。

### 错误和故障排除

| HTTP结果 | 条件 | 故障排除 |
| --- | --- | --- |
| 401 | 凭据或有效角色错误 | [凭据和有效角色](#credentials-and-effective-role) |
| 400 | 学习对象ID的格式不正确 | [学习对象ID格式](#invalid-learning-object-id-format)无效 |
| 400 | 不支持的类型，包括jobAid | [不支持的学习对象类型](#unsupported-learning-object-type) |
| 400 | 推荐体验未启用 | [推荐功能未启用](#recommendation-feature-not-live) |

没有管理员或作者设置可使jobAid成为这些忽略操作的接受类型。

## 端点8

**DELETE/recommendationPreferences/learningObjects/{loId}/ignore**

从已登录学习者的推荐忽略列表中删除学习对象。 这删除了个人排除；它不是培训发布、注册或强制推荐操作。

**学习者：**&#x200B;学习者:write；调用者自己的忽略列表。 **管理员：**&#x200B;不受支持。 **支持的速率：**&#x200B;每分钟15个请求。 **请求正文：**&#x200B;无正文。

### 前提条件和参数

1. 在提供推荐体验的帐户中使用目标学习者的令牌。
2. 重复使用为先前的“忽略”操作捕获的完整学习对象ID。 其原始源为GET/learningObjects或GET/learningObjects/{id}；[查找所需的ID](#find-the-ids-you-need)部分提供特定于类型的发现调用。
3. 确认学习者想要移除排除项。 接受的类型包括课程、学习计划和认证。

| 参数 | 位置和类型 | 必填项 | 使用情况 |
| --- | --- | --- | --- |
| loId | 路径；字符串 | 是 | 从学习对象发现/详细信息中获取并保留以供忽略操作的完整课程、学习路径或认证ID |

没有任意用户参数，也没有请求正文。

### 无体请求和响应

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/recommendationPreferences/learningObjects/course:4101/ignore
```

```http
HTTP/1.1 202 Accepted
```

API引用列出了200；成功的响应为&#x200B;**202 Accepted，没有正文**。 请勿将此响应与首选项DELETE返回的204混淆。

### 确认接受并查看学习者体验

1. 使用预期的完整学习对象ID检查对202请求的响应。
2. 更新该学习者排除动作的应用程序记录。
3. 若要检查结果，请使用`POST /learningObjects/query`和`filter.excludeIgnoredRecommendations=true`查询同一学习者的学习对象。 其他查询筛选器和学习者的可见性仍然适用；删除排除不会强制将培训导入结果。

没有返回的ignore-list资源可供分析。 /users/{userId}/recommendationPreferencesGET不公开此排除状态。

### 分页、排序、包含和警告

- 不支持分页、排序、包含扩展或批次ID参数。
- 删除已移除的ignore项仍可返回202 Accepted。 删除不存在的ID也会返回202。
- 请求不会更改学习者的产品或角色选择、全局条件、培训发布或注册。
- 请使用与识别被忽略的训练相同的完整标识符。 请勿替换标题或数字后缀。

### 错误和故障排除

| HTTP结果 | 条件 | 故障排除 |
| --- | --- | --- |
| 401 | 凭据或有效角色错误 | [凭据和有效角色](#credentials-and-effective-role) |
| 400 | 学习对象ID的格式不正确 | [学习对象ID格式](#invalid-learning-object-id-format)无效 |
| 400 | 不支持的类型，包括jobAid | [不支持的学习对象类型](#unsupported-learning-object-type) |
| 400 | 推荐体验未启用 | [推荐功能未启用](#recommendation-feature-not-live) |

## 排除错误

首先使用HTTP状态，然后在存在时读取返回的`title`和`source.info`。 API引用中的常规错误模型显示`meta.error`和`meta.detail`；这些操作的验证响应使用诸如`status`、`title`和`source`之类的字段。 不需要`data`资源或一个通用错误包装来读取诊断。

以下是&#x200B;**响应片段**，不是完整的错误信封：

```json
{
  "title": "Bad request. Check url, params and headers",
  "source": {
    "info": "User different from requested user Id"
  }
}
```

对匹配条件应用已排序的步骤。 更正应用程序中的请求格式问题。 仅使用管理员、作者或集成管理员UI检查该角色拥有的设置。 作者无法覆盖令牌权限、仅自行访问或不支持的标识符类型。

具有`[...]`的消息指示诊断中值的变量列表。 排除故障时保留实际返回的文本；带引号消息中的异常拼写不是负载字段名称。

### 凭据和有效角色

**HTTP：** 401。 由于角色不匹配，**错误标题：** `Unauthorized Access`。

**适用于：**&#x200B;所有八个操作。

1. 开发人员：检查授权是否包含有效的学习者访问令牌，以及请求是否使用帐户分配的区域主机。
2. 集成管理员：在“应用程序”中，检查应用程序的学习者对此操作的读取或写入权限。 管理员授权不能替代学习者访问权限。
3. 开发人员与集成管理员：向目标学习者授予所需的授权。 在API参考中选择“学习者”会更改文档视图，而不是令牌。

**UI所有者和检查：**&#x200B;集成管理员>应用程序拥有应用程序权限。 管理员或作者帐户设置不会修复无效的令牌，也不会覆盖仅自定规则。

### 自定用户和首选项ID

**HTTP：** 400。 **错误标题：** `Bad request. Check url, params and headers`。

**诊断文本或值：**

- `User different from requested user Id`

**适用于：**&#x200B;所有四个首选项操作；POST/PATCH还检查正文首选项ID。

1. 开发人员：使用相同的学习者令牌调用GET/user，并在路径中将其data.id用作userId。
2. 开发人员：调用GET自行偏好设置并将其data.id复制到POST/PATCH正文中。 请勿使用其他用户的ID或普通用户ID作为首选项资源ID。
3. 集成管理员：确认目标学习者授权了应用程序。 更正调用方上下文，而不是转发管理令牌下的任意目标。

**UI所有者和检查：**&#x200B;集成管理员>应用程序是适用的授权检查。 管理员/作者无法授权通过这些端点编辑其他学习者。

### 推荐功能未启用

**HTTP：** 400。 **错误标题：** `Bad request. Check url, params and headers`。

**诊断文本或值：**

- `Recommendation Criteria not enabled for the account`
- `Recommendation Criteria not enabled for the account!`

**适用于：** GET/DELETE首选项使用第一条消息；POST/PATCH首选项和忽略操作使用第二条消息。

1. 管理员：在Recommendations中，将已完成的配置与上线区分开来。 在做出任何永久激活决定之前，请查看帐户设置和数据。
2. 管理员和客户成功：根据需要完成记录的建议数据准备和帐户设置工作流程。 请勿要求作者更改帐户激活状态。
3. 开发人员：在帐户准备就绪后，重试相应的全新学习者GET，然后使用当前ID和配置的系列准备写入。

**UI所有者并检查：**&#x200B;管理员> Recommendations拥有Go Live。 启用是永久性的；通过首选项DELETE不进行API回滚。

### 已禁用查找条件系列

**HTTP：** 400。 **错误标题：** `Bad request. Check url, params and headers`。

**诊断文本或值：**

- `Product criteria is not enabled for account!`
- `Role criteria is not enabled for account!`

**适用于：**&#x200B;没有显式ID的产品或角色查找。

1. 管理员：检查Recommendations的实时功能以及失败端点对应的已启用产品或角色系列。
2. 开发人员：对已启用的系列使用查找。 请勿仅添加ID或无文档过滤器，以成功执行清理配置检查。
3. 管理员：如果家庭旨在提供学习者体验，请在重复通话之前查看其有效值和配置。

**UI所有者和检查：**&#x200B;管理员> Recommendations控件启用的系列和活动条件。 作者培训映射不启用禁用的帐户系列。

### 查找标准ID格式不正确

**HTTP：** 400。 **错误标题：** `Incorrect field value`。

**诊断文本或值：**

- `Invalid product ids: [...]`
- `Invalid role ids: [...]`

**适用于：** GET/recommendationProducts和带有ID的GET/recommendationRoles。

1. 开发人员：从匹配查找终结点的data[].id中读取ID。 将每个完整的recommendationProduct或recommendationRole标识符保留为字符串。
2. 开发人员：请勿在产品查找中混合角色ID，或在角色查找中混合产品ID。 删除名称、数字后缀和格式不正确的值。
3. 管理员：如果无法重新发现预期值，请在Recommendations中检查其活动状态。 这与更正ID格式是分开的。

**UI所有者和检查：**&#x200B;开发人员修复了格式错误的输入。 管理员> Recommendations仅与预期标准是否处于活动状态有关；任何UI设置都不会更改接受的标识符格式。

### 查询ID

**HTTP：** 400。 **错误标题：** `Bad request. Check url, params and headers`。

**诊断文本或值：**

- `Max number of ids that can be passed at a time is 10`

**适用于：**&#x200B;产品查找、角色查找和首选项DELETEid查询。

1. 开发人员：将ID拆分为最多十个逗号分隔值的批。
2. 开发人员：在发送前删除空白或重复值；重复值仍会计入提交的查询限制。
3. 开发人员：将下一个批作为单独的请求进行处理，并保持在发布的请求速率内。 请勿添加页面参数来增加ID上限。

**UI所有者和检查：**&#x200B;管理员/作者UI设置未引发此查询限制。 这是开发人员所有的请求更正。

### 所需POST选择

**HTTP：** 400。 **错误标题：** `Bad request. Check url, params and headers`。

**诊断文本或值：**

- `Product criterias missing in payload, but is enabled in account!`
- `Role criterias missing in payload, but is enabled in account!`

**仅适用于：**&#x200B;首选项POST。 上面的措辞是诊断文本。

1. 管理员：确认在Recommendations中启用了哪些条件系列。
2. 开发人员和学习者：对于替换POST中每个已启用的系列，至少包括一个预期的有效选择。 从GET/recommendationProducts获取产品ID，从GET/recommendationRoles获取角色ID。
3. 开发人员：当预期操作是更新选定选项而不替换完整选项集时，请改用PATCH。 不要将POST中的空已启用系列数组视为可选。

**UI所有者和检查：**&#x200B;管理员> Recommendations创建已启用的系列。 开发人员更正了替换正文；帐户的全球产品设置最低要求不是两个学习者选项的要求。

### 禁用负载标准系列

**HTTP：** 400。 **错误标题：** `Bad request. Check url, params and headers`。

**诊断文本或值：**

- `Product criteria not enabled for account`
- `Role criteria not enabled for account`

**适用于：**&#x200B;提供禁用系列时的首选项POST或PATCH。

1. 管理员：确定Recommendations中启用的产品/角色配置。
2. 开发人员：从正文中删除已禁用的系列，然后使用特定于匹配的配置的示例。 对于启用的系列，保留开机自检所需的选择。
3. 管理员：如果需要其他配置，请先查看支持的帐户设置。 请勿要求作者通过培训映射启用家庭。

**UI所有者并检查：**&#x200B;管理员> Recommendations拥有系列配置。 开发人员不得仅因禁用系列出现在其他配置的示例中而发送禁用系列。

### 与错误家庭相处的层级

**HTTP：** 400。 **错误标题：** `Bad request. Check url, params and headers`。

**诊断文本或值：**

- `Levels must not be mapped to products!`
- `Levels must not be mapped to roles!`

**适用于：**&#x200B;如果在没有级别关联的系列上提供了级别，则首选项POST/PATCH。

1. 管理员：检查级别是否与Recommendations中的产品、角色关联，或者既没关联。
2. 开发人员：从无关联的系列中删除级别。 在启用级别的情况下，最多为每个提供的选项发送BEGINNER、INTERMEDIATE或ADVANCED中的一个。
3. 作者：在管理员确认关联后，查看目标配置的培训推荐映射。 这不会授权其他负载关联。

**UI所有者和检查者：**&#x200B;管理员> Recommendations拥有级别关联；作者培训设置拥有培训映射。 不要同时向两个家庭发送级别。

### 所选产品或角色ID无效

**HTTP：** 400。 **错误标题：** `Bad request. Check url, params and headers`。

**诊断文本或值：**

- `Invalid product id(s) supplied : [...]`
- `Invalid role id(s) supplied : [...]`

**适用于：**&#x200B;当提供的选择不在活动PATCH条件中时，首选项的POST/帐户。

1. 开发人员：通过与学习者帐户上下文匹配的产品或角色GET，重新发现ID。 使用全部活动选项时，省略ID并使用filter.showAllRecommendationCriteria=true。
2. 管理员：在Recommendations中，检查每个预期条件是否有效，而不仅仅显示为非活动或已停用值。 投入使用后新添加的值开始处于非活动状态。
3. 开发人员：替换过时或错误的帐户ID，阻止自首选项ID进入GET，并仅发送预期的活动选区。 不要从条件名称创建ID。

**UI所有者和检查：**&#x200B;管理员> Recommendations拥有活动的全局值。 作者培训映射不会使非活动全局条件可由此写入选择。

### 多个级别供一个选择

**HTTP：** 400。 **错误标题：** `Bad request. Check url, params and headers`。

**诊断文本或值：**

- `More than one levels supplied : [...]`

**当提供的选择具有多个级别时适用于：**&#x200B;首选项POST/PATCH。

1. 开发人员和学习者：为条件选择一个预期级别，并发送一个单元素级别数组。
2. 管理员：确认级别与要更改的系列关联。 此设置不会增加每个首选项选择的级别数。
3. 开发人员：在更正后的写入操作后回读首选项，以检查选定的条件ID和级别。

**UI所有者和检查：**&#x200B;管理员> Recommendations是级别关联检查。 没有管理员/作者UI设置会使多级别首选项数组在此处有效。

### 级别值无效

**HTTP：** 400。 **错误标题：** `Bad request. Check url, params and headers`。

**诊断文本或值：**

- `Invalid level supplied : [...]`

**当提供的级别值无效时适用于：**&#x200B;首选项POST/PATCH。

1. 开发人员：在级别数组中完全使用区分大小写的值BEGINNER、INTERMEDIATE或ADVANCED，而不是平移的显示标签或自定义标签。
2. 管理员：检查该系列是否具有级别关联；如果尚未为该系列配置级别，请删除这些级别。
3. 开发人员：发送更正后的正文，并通过GET自行首选项确认有效级别。

**UI所有者和检查：**&#x200B;管理员> Recommendations拥有关联。 管理员和作者均无法通过重命名的UI标签添加任意新API级别文字。

### 重复的选项有冲突

**HTTP：** 400。 **错误标题：** `Bad request. Check url, params and headers`。

**诊断文本或值：**

- `Conflicting product preferences supplied [...]`
- `Conflicting role preferences supplied [...]`

**适用于：**&#x200B;具有相同条件项冲突的首选项POST/PATCH。

1. 开发人员：比较每个提供的标准ID，并保留每个ID的一个选择对象。
2. 开发人员和学习者：发送前解决同一ID的不同级别。 从写入中删除描述性元数据；仅发送选择ID和适用级别。
3. 开发人员：重新构建预期的替换或更新正文，然后使用首选项GET确认结果。

**UI所有者并检查：**&#x200B;重复的请求条目不需要管理员/作者UI更改。 开发人员与学习者解决预期选择。

### 缺少数据对象

**HTTP：** 400。 **错误标题：** `Data object missing`。

**在缺少所需的数据包装时适用于：**&#x200B;首选项POST/PATCH。

1. 开发人员：将完整的独立JSON示例用于顶级数据对象，而不仅仅是产品/角色或仅属性。
2. 开发人员：将ID、类型和属性放在数据中。 从GET自身首选项中获取首选项ID，然后使用type=userRecommendationPreferences。
3. 开发人员：确认请求已作为具有记录的Content-Type的JSON发送，然后重试更正的正文。

**UI所有者并检查：**&#x200B;管理员/作者UI设置没有修复缺失的JSON包装器。 这是开发人员拥有的有效负载校正。

### 属性类型不正确

**HTTP：** 400。 **错误标题：** `Field Type incorrect`。

**当分析的属性具有不正确的类型时，适用于：**&#x200B;首选项POST/PATCH。

1. 开发人员：将用户和条件ID保留为字符串。 将产品/角色作为选择对象数组发送，将级别作为字符串数组发送，而不是作为标量级别字符串发送。
2. 开发人员：将正文与[首选项请求字段](#preference-request-fields)部分进行比较，并删除仅响应元数据。 其他格式错误的正文形状可能会产生一般输入错误，因此不要仅通过某个字段名称进行诊断。
3. 开发人员：重试更正的JSON正文，并检查返回的HTTP状态和诊断信息。

**UI所有者和检查：**&#x200B;管理员/作者UI设置没有更改JSON字段类型。 开发人员修复了请求格式。

### 无效的JSON正文

**HTTP：** 400。 **错误标题：** `Invalid format supplied for attributes/body, please check your input payload`。

**适用于：**&#x200B;首选项POST/PATCH的JSON不可读或格式不正确。

1. 开发人员：使用完整的粘贴就绪正文。 检查双引号的属性名称和字符串、平衡的大括号/括号以及尾部没有逗号。
2. 开发人员：检查内容类型，并确定正文是JSON格式，而不是引用的JSON文档或表单字段。
3. 开发人员：将示例ID替换为帐户返回的字符串ID，然后提交更正后的请求。

**UI所有者和检查：**&#x200B;管理员/作者UI更改未修复JSON语法。 集成管理员仅对单独的凭据或权限问题需要介入。

### 缺少DELETEID

**HTTP：** 400。 **错误标题：** `Missing Parameter`。

**诊断文本或值：**

- `ids`

**当所需的ID查询不存在时，适用于：**&#x200B;首选项DELETE。

1. 开发人员：读取当前的偏好设置，并识别要删除的所选产品/角色ID。
2. 开发人员：添加一个非空ID查询，其中最多包含10个完整的逗号分隔标准ID。
3. 开发人员：不发送JSON正文，并使用GET自行首选项确认剩余的选择。

**UI所有者和检查：**&#x200B;管理员/作者UI设置没有替换缺失的请求参数。 开发人员提供查询。

### 空白DELETEID

**HTTP：** 400。 **错误标题：** `Bad request. Check url, params and headers`。

**诊断文本或值：**

- `No valid criteria Ids supplied!`

**当查询不包含非空白的条件ID时，应用于：**&#x200B;首选项DELETE。

1. 开发人员：不要发送空的id值作为清除首选项的快捷键。
2. 开发人员和学习者：从GET的自行首选项中选择所需的现有选项；如果没有要删除的选择，则不需要删除请求。
3. 开发人员：以最多十个为单位批量提交显式非空白ID，然后读回首选项。

**UI所有者和检查：**&#x200B;空白查询值不需要管理员/作者UI更改。 开发人员准备实际的selected-removal请求。

### DELETE标准ID格式不正确

**HTTP：** 400。 **错误标题：** `Bad request. Check url, params and headers`。

**诊断文本或值：**

- `Invalid criteria Ids supplied : [...]`

**当ID不是产品或角色条件DELETE时，适用于：**&#x200B;首选项标识符。

1. 开发人员：从自偏好设置或匹配查找中复制完整的推荐产品或推荐角色ID。
2. 开发人员：请勿将用户ID、首选项资源ID、学习对象ID或条件名称放入此查询。
3. 开发人员：发送更正后的逗号分隔ID，而不使用请求正文，并在之后检查其余选项。

**UI所有者和检查：**&#x200B;管理员/作者UI设置未更改条件ID语法。 仅当无法重新发现预期的全局值时，才使用“管理员”>“Recommendations” 。

### 学习对象ID格式无效

**HTTP：** 400。 **错误标题：** `Bad request. Check url, params and headers`。

**诊断文本或值：**

- `Either LO id is blank or not as per public api specification`

**适用于：**&#x200B;忽略这两个操作。

1. 开发人员：使用适当的类型过滤器从/learningObjectsGET获取完整的学习对象ID，然后使用/learningObjects/{id}对其进行检查GET。
2. 开发人员：使用loId中返回的课程、学习计划或认证ID。 请勿使用标题、空号或更改的前缀。
3. 管理员和作者：如果在发现过程中找不到预期的培训，请查看其目录访问权限和培训发布。 这些检查不会修复格式错误的字符串；开发人员仍提供正确的返回ID。

**UI所有者和检查：**&#x200B;开发人员更正了ID格式。 管理员拥有目录访问权限；作者拥有预期的培训和出版物，但未设置覆盖权限。

### 不支持的学习对象类型

**HTTP：** 400。 **错误标题：** `Bad request. Check url, params and headers`。

**诊断文本或值：**

- `Lo type supplied is not valid`

**适用于：**&#x200B;忽略这两个操作，包括使用jobAid的请求。

1. 开发人员：针对此受支持的忽略工作流程选择课程、学习路径或认证。
2. 开发人员：通过GET/learningObjects及其显式filter.loTypes值发现适当的ID，并保留实际返回的前缀。
3. 管理员和作者：将工作辅助保留在此忽略工作流之外。 请勿重命名其ID或更改帐户权限，以尝试使此终结点接受它们。

**UI所有者和检查：**&#x200B;管理员/作者的UI设置不支持这两个操作的jobAid。

### 字段选择器键不正确

**HTTP：** 400。 **错误标题：** `Incorrect field key`。

**适用于：**&#x200B;当字段选择器使用无效的资源键时，三个GET操作。

1. 开发人员：使用字段[recommendationProduct]、字段[recommendationRole]或字段[userRecommendationPreferences]进行适当读取。
2. 开发人员：保留确切的资源类型拼写，而不是重命名的UI类别或多元化的终结点名称。
3. 开发人员：如果不需要选择字段，请删除选择器并做出干净的GET。

**UI所有者和检查：**&#x200B;管理员/作者UI无更改可更正API资源密钥。 这是开发人员拥有的查询更正。

### 字段选择器值不正确

**HTTP：** 400。 **错误标题：** `Incorrect field value`。

**适用于：**&#x200B;当请求的字段名称无效时，执行三个GET操作。

1. 开发人员：使用终结点参数表中为该模型列出的字段名称。 请勿使用完整的data.attributes路径作为字段名称。
2. 开发人员：在执行后续类型与ID匹配时，保留嵌入的条件ID。
3. 开发人员：在诊断缺失值时省略为干净响应选择的字段。

**UI所有者和检查：**&#x200B;重命名UI条件不会添加新的API字段。 无管理员/作者设置会修复无效的字段名称。

### 不支持的媒体类型

**HTTP：** 400。 **错误标题：** `Unsupported Media Types`。

**适用于：**&#x200B;不接受其媒体标头的请求。

1. 开发人员：使用Accept： application/vnd.api+json；charset=UTF-8作为响应。
2. 开发人员：对于首选项POST/PATCH，请发送包含Content-Type的JSON正文： application/vnd.api+json；charset=UTF-8。 不要将JSON正文添加到仅路径忽略调用或首选项DELETE中。
3. 开发人员：Inspect在API引用中请求URL、方法、标头和正文，并已将机密标记为密文。

**UI所有者和检查：**&#x200B;管理员/作者UI设置未修复媒体标头。 开发人员更正了HTTP请求；集成管理员仅针对单独的授权失败检查权限。

### 在不支持的分页上进行页面验证

**HTTP：** 400。 **错误标题：** `Page limit exceeded`超出提供的限制；`Bad request. Check url, params and headers`为负页值。

**诊断文本或值：**

- `10`超出提供的页数限制。

**适用于：**&#x200B;不受支持的页面参数仍可能验证失败；这些操作不实现分页。

1. 开发人员：删除页面[限制]，页面[偏移]，页面[光标]，并从这八项操作中进行排序，而不是减小页面大小并假定响应已分页。
2. 开发人员：最多使用10个ID进行重点条件查找或首选项移除。 对于其他API的发现列表，请遵循其自己的分页规则。
3. 开发人员：创建一个干净的请求，并使用正确的列表或单个资源包络检查结果。

**UI所有者和检查：**&#x200B;管理员/作者的UI设置不允许在此系列中使用分页功能，也不允许使用负页面值。

### 无法识别的首选项资源类型

**HTTP：** 400。 **错误标题：** `Model path doesn't exist`。

**适用于：**&#x200B;首选项正文中无法识别的data.type。 不同的注册资源类型可能会生成一般性的输入错误。

1. 开发人员：将data.type=userRecommendationPreferences用于拼写检查。
2. 开发人员：从GET的自行首选项中复制同一学习者的首选项ID，并将产品/角色保留在data.attributes中。
3. 开发人员：将为其他API系列准备的正文替换为独立首选项示例，然后使用正确的学习者权限重试。

**UI所有者并检查：**&#x200B;管理员/作者UI设置未添加新的首选项资源类型。 显影者校正身体。

### 一般输入错误

**HTTP：** 400。 **错误标题：** `Generic Error. Check your input.`。

**适用于：**&#x200B;其他无效的输入形状或转换没有提供更具体的诊断。

1. 开发人员：对照此操作示例检查方法、区域主机、路径ID、查询名称和必需的JSON数据/ID/类型结构。
2. 开发人员：删除不支持的参数和仅响应正文字段。 使用字符串ID和记录的数组重新生成正文。
3. 开发人员：编写相关的干净GET以检查来电者和条件。 如果需要帮助，请共享方法/路径、状态和已标记密文的诊断，而不是凭据或完整的用户响应。

**UI所有者和检查：**&#x200B;开发人员更正了请求形状。 管理员> Recommendations与帐户配置相关；集成管理员>应用程序与单独的授权问题相关。 它们都不是有效输入的替代品。

### 空条件查找

**HTTP：** 200。 **结果：**&#x200B;成功收集了空集合；不应有错误标题。

**响应形状：** `data`是空数组。

**适用于：**&#x200B;产品或角色查找，未返回任何条件。

1. 开发人员：删除ID和字段选择以尝试清理列表。 确认相同的学习者/帐户上下文，而不是将空ID查找解释为全局清单。
2. 管理员：查看Recommendations中的实时功能、已启用的系列和活动值。 对于默认的学习者筛选，还应检查学习者的目录访问权限。
3. 作者：在需要目录链接条件的情况下，检查目标培训的产品或角色映射。
4. 开发人员：当工作流需要活动帐户条件而不是默认的学习者筛选集时，请使用不带ID的filter.showAllRecommendationCriteria=true。 保持未解析缺失的匹配，而不是发明元数据。

**UI所有者和检查：**&#x200B;管理员拥有推荐配置、活动值和目录；作者拥有培训映射。 200空数组不是令牌格式问题，并且无法证明不存在全局条件。

## 重要使用说明

| 主题 | 要记住的内容 |
| --- | --- |
| 个人数据与全球数据 | 首选项写入会更改学习者的选择。 管理员管理全局产品/角色值和帐户配置 |
| 角色和OAuth授予 | 推荐角色是兴趣类别，而不是帐户角色或OAuth权限 |
| POST安全 | POST取代产品和角色集；包括打算保留的所有选择 |
| PATCH安全 | 省略的或空的系列阵列不删除选项。 提供的选项上省略的级别确实会清除存储的级别 |
| 有效级别 | 当某个系列启用了级别时，首选项读取将使用“高级”来处理没有存储级别的选择 |
| 删除 | 首选项DELETE需要显式标准ID。 “忽略”DELETE需要一个学习对象ID。 两者均不删除全局培训或帐户条件 |
| 活动值 | 启动后新添加的条件处于非活动状态；仅存在于管理员UI中是不够的 |
| 空读取 | 可以忽略缺失、非活动或超出范围的查找ID。 请勿使用空结果作为全局删除的证明 |
| 相关信息 | 产品/角色是嵌入的首选项属性。 通过单独的查找来阅读说明和图像，不包括 |
| 继续 | 这八个操作没有分页或光标界面。 其他API使用的游标不是持久的同步检查点 |
| 成功正文 | 首选项POST/PATCH和两个忽略操作都返回空202；首选项DELETE返回空204 |

在出现网络结果的不确定情况后重复更改之前，请检查相关状态和预期的学习者。 明确区分替换选择、删除选择和删除培训排除。

## 构建常见工作流程

### 设置学习者首选项屏幕

1. **管理员和作者：**&#x200B;完成实时推荐设置、活动条件值和预期培训映射。
2. **集成管理员：**&#x200B;注册一个具有此工作流所需的学习者读写权限的应用程序。
3. **开发人员：**&#x200B;调用/userGET并保留登录学习者的data.id for userId。
4. **开发人员：**&#x200B;调用GET自行首选项，并为POST正文保留其data.id，即使当前属性为空。
5. **开发人员：**&#x200B;加载已启用系列的产品和角色列表。 使用适用于偏好设置屏幕的默认学习者可见列表或已记录的所有活动选项。
6. **学习者：**&#x200B;为相关系列选择产品、角色和一个允许的级别。
7. **开发人员：**&#x200B;从终结点4提交适用的替换正文，并通过GET自行偏好设置比较返回的选项。

如果UI使用主题或区域等标签，请保持API密钥和资源类型不变。 从其列表响应获取条件ID；不要从显示名称中派生条件ID。

### 更改一个首选项而不失去其他选择

1. 读取当前自偏好设置资源，并通过其完整ID确定要更改的选择。
2. 如果需要重新发现，则从匹配的产品或角色列表中获取该条件ID。
3. 请使用相关PATCH示例。 忽略不相关的选择，而不是发送替换POST。
4. 在提供的启用级别的选项上明确包括预期的有效级别。
5. 读回首选项资源，比较已更改的选项和要保留的选项。

PATCH中的空族数组不是删除命令。 请改用selected-removal工作流程。

### 批量删除所选选项

1. 阅读GET自行首选项，并确定学习者要删除的产品/角色ID。
2. 请使用最多十个完整（以逗号分隔）ID的首选项DELETE，仅在需要的情况下混合使用产品和角色ID。
3. 检查空204是否成功，并再次阅读首选项资源。
4. 要进行更多移除，请从剩余的预期ID中形成下一个显式批。
5. 完成预期移除后停止。 不发送空ID查询或为此系列实现游标循环。

此工作流程会删除个人选择。 管理员的标准定义仍然独立。

### 忽略建议并在稍后删除排除项

1. 为学习者工作流程选择所需的现有培训，并通过[查找所需的ID](#find-the-ids-you-need)部分中的相关学习对象发现调用获取其ID。
2. 使用/learningObjects/{id}Inspect所选培训，并保留准确返回的ID和类型上下文。
3. 使用学习者的令牌添加/recommendationPreferences/learningObjects/{loId}/ignorePOST为排除项，不显示请求正文。
4. 检查空的202响应。 要确认排除，请为具有`filter.excludeIgnoredRecommendations=true`的同一学习者运行`POST /learningObjects/query`。
5. 如果学习者删除了排除，请使用同一路径上的DELETE和完整ID，同样不使用正文。

应用程序的操作记录和学习者UI独立于首选项GET。 该GET不会公开忽略的训练列表。 删除排除项不是发布、注册培训或强制推荐培训的命令。

### 阅读更丰富的首选项元数据

1. 从不使用字段选择或包含的GET自首选项开始。
2. 读取data.attributes下的嵌入式产品和角色ID。
3. 将产品ID和角色ID分别分组为最多十个批。
4. 将/recommendationProducts？ids=...GET和/recommendationRoles？ids=...GET为实际复制的ID。
5. 按预期的资源类型及其完整ID匹配每个选择。 读取匹配的查找对象的属性以获取其说明或图像URL。
6. 保持缺失匹配未解析，并与Admin检查活动条件，而不是按数组位置附加其他资源的元数据。

有关完整请求和JSON示例，请参阅[包括支持和相关信息](#include-support-and-related-information)。 它们是单独的读取调用，而不是嵌套的包含扩展。

### 在编辑期间保留预期的级别

1. 阅读帐户相关系列的当前首选项选择及其有效级别。
2. 在更改选择之前，请确认学习者的预期级别。
3. 在需要保留时，使用提供的选项显式发送级别。
4. 仅当学习者希望使用默认级别时，才使用仅IDPATCH变体。
5. 读回所选内容并比较其级别。 不要将清除级别与删除条件选择混淆。

## 准备启动

- **管理员：**&#x200B;确认实时推荐体验和支持的帐户环境。 将Go Live视为永久的客户决策。
- **管理员：**&#x200B;确认启用的系列、活动值和产品/角色级别关联。 查看新添加的非活动值，然后再在学习者选择流中公开它们。
- **作者：**&#x200B;检查预期的培训映射和发布；**管理员**&#x200B;检查相关的目录访问权限。
- **集成管理员：**&#x200B;检查应用程序的学习者对预期学习者/帐户的读写权限和授权。
- **开发人员：**&#x200B;将用户ID、首选项ID、产品ID、角色ID和学习对象ID保持不同。 从[查找所需的ID](#find-the-ids-you-need)部分中列出的发现终结点获取它们。
- **开发人员：**&#x200B;考虑使用替换POST；对选定的更改使用PATCH，对选定的删除使用DELETE。
- **开发人员：**&#x200B;在更新启用级别的选择时，显式保留预期的有效级别。
- **开发人员：**&#x200B;处理空的202和204成功响应，而不需要JSON资源。 适用时，使用单独的首选项回读。
- **开发人员：**&#x200B;最多使用10个查询ID，并保持在发布的速率内。 请勿添加不支持的分页、排序或包含参数。
- **开发人员：**&#x200B;按类型和ID匹配相关元数据，而不是按数组索引、名称或数字后缀匹配。 处理缺少的可选字段，而不创建值。
- **开发人员和集成管理员：**&#x200B;将令牌和个人数据保留在日志、共享卷曲输出、屏幕截图和支持示例之外。 使用帐户分配的地区主机。
- **学习者和开发人员：**&#x200B;在将工作流程用于学习者数据之前，使用测试数据练习预期的替换、更新、删除和忽略工作流程。

## 常见问题解答

**管理员令牌是否可以读取或更改学习者的推荐首选项？**
数字 该系列中的所有八项操作均仅限学习者使用。 首选项读取和写入操作只能自行完成；忽略操作使用令牌自己的学习者。 管理员访问其他API系列并不授权这些调用。

**推荐角色是否与ALM帐户角色相同？**
数字 推荐角色是已配置的兴趣类别，如数据分析员。 它不分配学习者、管理员、作者或集成管理员权限，并且不是OAuth授权。

**在哪里可以获取第一个POST的首选项ID？**
从GET/user获取调用方的用户ID，然后调用GET/users/{userId}/recommendationPreferences。 从该响应中复制data.id 。 即使没有选项，也可以返回首选项资源。

**我应该使用POST还是PATCH？**
使用POST可有意识地完全替换产品和角色选择。 使用PATCH可添加或更新提供的选项，同时保留未提及的选项。 使用带有条件ID的DELETE删除所选选项。

**为什么空roles或products数组不删除PATCH中的选项？**
省略的或空的系列数组将保留该系列现有的选择不变。 删除操作使用首选项DELETE和显式条件ID执行。 POST中某个空的已启用系列未通过所需的选择检查。

**为什么级别更改为“高级”？**
提供的选项没有PATCH中的级别，则会清除存储的级别。 当该系列启用了级别时，读取的首选项将使用ADVANCED进行选择，而不使用存储级别。 显式发送预期的级别以保留它。

**一个选定条件是否可以有多个级别？**
数字 根据提供的标准，最多只能接受一个级别。 允许的值是BEGINNER、INTERMEDIATE和ADVANCED，与此处显示的完全相同。

**产品和角色是否可以在同一负载中具有级别？**
数字 帐户将级别与产品或角色相关联。 仅发送相关系列的级别；使用管理员配置选择正确的正文变体。

**为什么查找中缺少条件？**
返回的列表取决于活动值，如果是默认发现，则取决于学习者筛选和目录上下文。 重点ID查找会忽略缺失、非活动或跨帐户ID。 管理员检查Recommendations和活动值；作者检查相关培训映射。

**为什么显式ID查找与干净列表不同？**
显式ID直接选择请求的活动帐户条件，而不是使用默认的可见ID发现。 使用ID忽略show-all参数。 使用空白列表检查启用的系列及其默认的学习者可见结果。

**学习者是否可以选择默认筛选列表之外的条件？**
首选项写入使用活动帐户条件。 不带身份证的已记录“显示全部”选项可检索活动帐户条件，而不是默认的目录过滤集。 选择标准不会授予对每项相关培训的访问权限。

**管理员UI中存在值。 为什么无法进行选择？**
检查其活动状态，而不仅仅是是否存在。 启动后添加的新条件值处于非活动状态。 管理员管理它们的可用性；首选项POST不创建或激活全局值。

**当模型显示关系时，为什么包括不受支持？**
包括是端点能力，而不是具有关系模型的自动结果。 这八项扩展操作均不包括路径。 产品和角色是首选项中的嵌入属性；可选页是查找响应中的链接。 为其他元数据使用单独的条件读取。

**我可以分页产品或角色列表吗？**
这些操作中不支持分页或排序参数。 十ID限制适用于重点查询批处理，不适用于未筛选集合的页面。 请勿从其他API系列导入页面行为。

**GET首选项是否显示忽略的培训或推荐结果？**
数字 它将返回具有适用级别的产品和角色选择。 忽略操作不返回ignore-list资源。 在评估该工作流程时，单独回顾学习者推荐体验。

**我是否可以忽略具有这些端点的工作辅助？**
数字 他们接受课程、学习计划和认证ID。 工作辅助已被拒绝，并且管理员/作者没有设置使jobAid成为此处接受的类型。

**能否在UI中将产品重命名为主题？**
可以，可以在管理员UI中重命名帐户的条件标签。 保持API密钥products/roles、资源类型recommendationProduct/recommendationRole和返回的ID字符串不变。

**首选项DELETE撤消是否可上线？**
数字 直播是永久性的。 首选项DELETE会删除选定的学习者选项；它不会恢复帐户推荐配置。

**为什么API引用列表200而写入返回202或204？**
处理本指南中为该操作列出的成功状态：首选项POST/PATCH和两个忽略操作都返回空202 Accepted；首选项DELETE返回空204 No Content。 通过GET读取首选项，而不是在写入响应中期望有JSON资源。

## 其他资源

| 资源 | 涵盖的内容 |
| --- | --- |
| [Adobe Learning Manager Developer Manual](https://experienceleague.adobe.com/zh-hans/docs/learning-manager/using/integration/developer-manual) | 应用程序注册、OAuth权限、API约定和常规开发人员工作流程 |
| [Adobe Learning Manager中的Recommendations](https://experienceleague.adobe.com/zh-hans/docs/learning-manager/using/introduction/recommendations-adobe-learning-manager) | 管理员设置、数据准备、上线、作者映射和学习者推荐工作流程 |
| [基于AI的推荐概述](https://experienceleague.adobe.com/zh-hans/docs/learning-manager/using/admin/ai-based-recommendations) | AI推荐体验的背景；对本指南中基于标准的工作流程使用适当的帐户配置 |
| [US Swagger API引用](https://learningmanager.adobe.com/docs/primeapi/v2/) | 为这八项操作选择“学习者”；仅将美国主机用于分配给该区域的帐户 |
| [欧盟Swagger API引用](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | 欧盟帐户的区域角色选择器和终结点引用 |
| [APAC Swagger API引用](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | APAC帐户的区域角色选择器和端点引用 |
| [法国Swagger API引用](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | 法国帐户的区域角色选择器和终结点引用 |

请始终使用帐户分配的地区主机进行授权和请求。 在使用其他帐户配置中的JSON正文之前，请查看已启用系列的先决条件。
