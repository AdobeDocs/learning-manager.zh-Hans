---
title: Adobe Learning Manager外部学习API — 开发人员指南
description: 捕获在Adobe Learning Manager之外完成的学习并帮助学习者管理其提交内容。
product: Adobe Learning Manager
api_version: primeapi/v2
api_tag: external learning
endpoint_count: 5
http_methods:
  - GET
  - POST
  - PUT
source-git-commit: d01a03e81ca961e40458be16fa0fcc6425e382dc
workflow-type: tm+mt
source-wordcount: '10794'
ht-degree: 1%
---

# Adobe Learning Manager外部学习API

**区域请求URL：**&#x200B;本指南中的请求示例使用美国地区。 确认您帐户的区域，并使用相应的区域请求URL。 这些示例是在美国地区账户中测试的，没有在其他地区单独测试。

**适用于本指南中每个操作的响应和限制**

- **格式错误。** API错误响应包含HTTP状态、英文版`title`以及包含详细信息的`source.info`消息。 仅针对“对象不存在”错误返回`code`字段。 状态与`title`匹配。
- **意外失败。** 意外的服务器端失败返回标题为`Generic Error. Check your input.`的HTTP 400
- **访问令牌被拒绝。** 具有无效、过期或作用域不足访问令牌的请求在达到API之前被具有HTTP 401和标题`Execution Error`的授权服务拒绝。
- **请求过多。** API引用中显示的请求速率是信息标签。 强制执行率由Adobe Learning Manager配置，并且可能因帐户、应用程序或用户而异。 没有自身速率的操作可以为每个用户和HTTP方法共享一个请求预算。 超过该限制的请求被拒绝，HTTP 429和正文`{"message":"429 Too many requests"}`不遵循上述错误格式。 响应包括`Retry-After` （等待的秒数）、`x-rate-limit` （配置的速率）和`x-burst` （配置的突发）。 等待`Retry-After`，然后使用较低的并发性更慢地重试。

将已在Adobe Learning Manager之外完成的学习带入学习者的外部学习提交历史记录。 使用这些API读取帐户的提交字段、捕获外部学习体验并向学习者显示其提交和审阅状态。

本指南涵盖五个外部学习API操作。 这五个帐户均使用学习者访问权限，并在已登录学习者的帐户中运行。 管理设置和审阅责任不会将这些端点设置为管理员API。

**开始之前：**&#x200B;注册您的应用程序并获得所需的学习者权限。 使用测试帐户创建或更新提交。 示例ID、UUID、名称、时间戳和URL具有说明性；用帐户中的值替换它们。 使用示例值或其他字段配置时，示例不能保证成功。

[选择您所在区域的Swagger API引用](#test-in-the-swagger-api-reference)。

## 目录

1. [范围和资源图](#scope-and-resource-map)
2. [快速参考和角色列表](#quick-reference-and-role-matrix)
3. [管理员和集成设置依赖项](#admin-and-integration-setup-dependencies)
4. [身份验证、区域、隐私和写入安全](#authentication-regions-privacy-and-write-safety)
5. [惯例、分页和包括支持](#conventions-pagination-and-include-support)
6. [资源字段和允许的值](#resource-fields-and-allowed-values)
7. [端点1：GET/externalLearningSettings](#endpoint-1)
8. [终结点2：GET/externalLearnings](#endpoint-2)
9. [终结点3：POST/externalLearnings](#endpoint-3)
10. [终结点4：GET/externalLearnings/{id}](#endpoint-4)
11. [终结点5：PUT/externalLearnings/{id}](#endpoint-5)
12. [排除错误](#troubleshoot-errors)
13. [重要使用说明](#important-usage-notes)
14. [构建常见工作流程](#build-common-workflows)
15. [准备启动](#prepare-for-launch)
16. [常见问题解答](#faq)
17. [其他资源](#17-additional-resources)

## 范围和资源图

**外部学习** API系列支持学习者自己的提交内容。 它与外部用户注册以及注册或进度操作是分开的，后者用于通过Adobe Learning Manager交付的培训。

| 资源或任务 | 它代表什么 | 此处支持 |
| --- | --- | --- |
| 外部学习设置 | 帐户核心和自定义提交字段的启用状态和定义 | 读取 |
| 外部学习提交 | 一个学习者提交的字段、可选附件URL和审阅信息 | 挂起时列出、创建、读取、更新 |
| 字段定义 | 字段的ID、标签、类型、启用状态、必填状态和任何下拉选项 | 在设置内阅读 |
| 字段答案 | 带有ID、可选类型和值的答案 | 在提交内容中发送 |
| 审核人 | 链接可用时审阅提交的用户 | 读取链接；单独授权的用户查找 |
| 批准、拒绝或设置更改 | 帐户管理和审阅任务 | 此公共API系列中没有写入操作 |

### 重要术语

- **外部学习**&#x200B;表示通过此家庭提交的学习体验。 这并不意味着外部用户或外部注册个人资料。
- **提交**&#x200B;是主要资源，JSON类型为`externalLearning`。 新创建的提交内容正在等待审核，没有自动获得批准。
- **设置**&#x200B;使用JSON类型`externalLearningSettings`。 设置资源ID可标识帐户；它不是提交ID。
- **核心字段**&#x200B;是平台定义的提交字段。 **自定义字段**&#x200B;是帐户定义的字段。 使用为帐户返回的定义，而不是假定已启用每个字段。
- **字段类型**&#x200B;描述了答案的值，如`TEXT`或`DROPDOWN`。 它不是JSON:API相关的资源类型。
- **学习者上下文**&#x200B;是指使用其自己的访问权限的已验证注册学习者。 同时具有管理员或经理角色的人员仍需要这些通话的学习者上下文令牌。

### 从何处获取标识符

| 已使用或显示的标识符 | 从以下位置获取 | 在哪里阅读 | 使用方式 |
| --- | --- | --- | --- |
| 提交Id | `POST /externalLearnings`或`GET /externalLearnings` | 创建`data.id`或列表`data[].id` | 在`GET`或`PUT /externalLearnings/{id}`中使用未更改的项 |
| 设置/帐户ID | `GET /externalLearningSettings` | `data.id` | 标识返回的设置；这五个操作中没有帐户ID参数 |
| 核心或自定义字段ID | `GET /externalLearningSettings` | `data.attributes.coreFields[].id`或`data.attributes.customFields[].id` | 作为答案`id`发送；不生成新的UUID |
| 下拉选项ID | `GET /externalLearningSettings` | 所选定义的`options[].option_id` | 作为该下拉答案的`value`发送，而不是其标签 |
| 当前学习者用户ID | `GET /user`，带有`learner:read` | `data.id` | 确认令牌的学习者上下文；它不是这些提交的目标参数 |
| 审阅者用户ID | `GET /externalLearnings/{id}` | 返回时`data.relationships.reviewerUserId.data.id` | 在单独授权的`GET /users/{id}`中使用；用户可见性仍然适用 |

将所有ID视为字符串并完全保留。 示例中的UUID和数字ID是虚拟值，而不是在生产请求中使用的ID。

## 快速参考和角色列表

所有路径相对于帐户的区域主机，后跟&#x200B;**/primeapi/v2**。 路径和字段名称区分大小写。

| # | 操作 | 目的 | 学习者权限 | 管理上下文 | 成功的响应 |
| --- | --- | --- | --- | --- | --- |
| 1 | `GET /externalLearningSettings` | 阅读帐户的提交配置 | `learner:read` | 不支持 | 200，一个设置资源 |
| 2 | `GET /externalLearnings` | 列出已登录学习者提交的内容 | `learner:read` | 不支持 | 200，资源阵列 |
| 3 | `POST /externalLearnings` | 为已登录学习者创建提交内容 | `learner:write` | 不支持 | **201已创建**，一次提交 |
| 4 | `GET /externalLearnings/{id}` | 阅读学习者自己的提交内容 | `learner:read` | 不支持 | 200，一次提交 |
| 5 | `PUT /externalLearnings/{id}` | 更新学习者自己待处理的提交 | `learner:write` | 不支持 | 200，一次提交 |

API引用为每个支持的操作列出了&#x200B;**每分钟15个请求**。 该值是信息标签，而不是强制限制（请参阅本指南顶部有关请求限制的注释）。 在内部保持良好的读写通信量，遵循HTTP 429和`Retry-After`，并处理服务返回的实际响应。

**管理员不是学习者访问权限的超集。** 在API参考中选择“管理员”或使用管理员上下文令牌时，不会授权此系列。 此标记下没有公共批准、拒绝、删除、管理列表或设置更新操作。

## 管理员和集成设置依赖项

### 准备应用程序和帐户

1. **集成管理员：**&#x200B;打开&#x200B;**应用程序**，注册应用程序，然后选择工作流程所需的学习者权限。 读取设置和检查提交需要`learner:read`；创建或更新需要`learner:write`。 同时提供这两种授权的工作流程需要同时获得这两种授权。
2. **管理员：**&#x200B;确认外部学习可用于帐户并查看帐户的外部学习设置。 确定哪些字段已启用，哪些是必填字段，包括附件字段和下拉选项。
3. **开发人员：**&#x200B;使用学习者令牌阅读`GET /externalLearningSettings`。 从`coreFields`和`customFields`生成提交表单，包括返回的字段和选项ID。
4. **学习者：**&#x200B;在其已注册的学习者上下文中提交自己的学习体验。 请勿为多人使用共享学习者令牌。
5. **经理或指定的审阅人：**&#x200B;通过帐户的审阅工作流程审阅提交内容。 这五项公共行动不进行这项审查。
6. **开发人员：**&#x200B;稍后阅读提交内容，以显示其当前状态和可用的审阅信息。

### 配置到API的依赖关系映射

| 所有者或设置 | API影响 | 检查内容 |
| --- | --- | --- |
| 集成管理员：应用程序授权和学习者授权 | 访问支持的读和写 | 应用程序的学习者读取/写入权限和令牌的有效学习者上下文 |
| 管理员：外部学习已启用状态 | 新提交内容需要启用该功能 | `GET /externalLearningSettings`和帐户的外部学习设置 |
| 管理员：已启用字段和必填字段 | 接受的字段ID、必需的回答和更新数组完整性 | 当前`coreFields`和`customFields`定义 |
| Administrator：下拉选项 | 接受的下拉回答值 | 当前`options[].option_id`；标签是显示文本 |
| 管理员：附件字段 | 是否接受新URL以及是否需要创建URL | `attachments`定义的`enabled`和`mandatory`值 |
| 学习者和审阅者：提交状态 | 待处理的提交内容可以编辑；批准或拒绝的提交内容不能 | 提交的`attributes.status` |
| 作者 | 此系列没有课程创作先决条件或权限覆盖 | 请勿通过更改课程发布、模块或级别来修复外部学习请求 |

### UI和API责任

帐户管理可确定字段配置，而学习者API会读取该配置并管理学习者提交的内容。 通过受支持的管理工作流程配置设置，而不是通过人工创建的`PUT /externalLearningSettings`调用。

API令牌不会仅因为其所有者是UI中的经理而授予审阅权限。 同样，作者也不能覆盖提交内容所有权或审阅状态限制。 在写入之前检查实际学习者上下文和当前提交内容。

## 身份验证、区域、隐私和写入安全

OAuth范围是向应用程序授予的权限；它们不仅仅是个人配置文件上列出的角色。 使用帐户分配的区域主机处理授权和API请求。 管理员凭据不得在面向学习者的应用程序中公开。

### Swagger API参考中的测试

| 帐户区域 | Swagger API参考 | API主机 |
| --- | --- | --- |
| 美国 | [打开美国Swagger API引用](https://learningmanager.adobe.com/docs/primeapi/v2/) | `https://learningmanager.adobe.com` |
| 欧盟 | [打开EU Swagger API引用](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | `https://learningmanagereu.adobe.com` |
| 亚太地区 | [打开APAC Swagger API引用](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | `https://learningmanagerapac.adobe.com` |
| 法国 | [打开France Swagger API引用](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | `https://learningmanagerfr.adobe.com` |

1. 打开帐户区域的参考。 在&#x200B;**选择角色**&#x200B;中，为此系列选择&#x200B;**学习者**。 角色选择器会更改显示的引用；它不会授予权限或更改现有令牌。
2. 选择“**授权**”并授权对匹配帐户和学习者上下文的访问权限。 在授权不足时，请让集成管理员确认应用程序的授权。
3. 展开&#x200B;**外部学习**&#x200B;并打开操作。 读取其权限和参数要求。 从创建提交内容之前阅读的设置开始。
4. 输入实际路径/查询值。 对于POST或PUT，在替换示例字段ID和值并满足帐户先决条件后，粘贴完整的JSON请求正文。
5. 选择&#x200B;**试用！**。 它发出一个真正的请求。 Inspect **请求URL**、生成的&#x200B;**卷边**&#x200B;值以及响应状态和正文。 确认请求URL使用帐户分配的主机。
6. 在共享访问令牌、签名信息、个人数据和敏感附件URL之前，请将其从请求URL、卷曲和响应中移除。

使用测试帐户进行写入。 不要仅为了检查示例语法分析而发送生产更改。

集成管理员可以使用&#x200B;**开发人员资源>用于测试和开发的访问令牌**&#x200B;进行开发访问。 保持测试令牌的私密性，并对应用程序的部署工作流使用支持的OAuth流。

### 请求标头

```http
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

对于POST和PUTJSON正文，请同时发送：

```http
Content-Type: application/vnd.api+json;charset=UTF-8
```

GET请求&#x200B;**没有正文**。 该家族中的两种突变都使用JSON体；没有仅供查询的突变来替代它们。

### 隐私和安全更改

- 这些API仅适用于经过身份验证的注册学习者工作流程。 不要将一个学习者令牌公开为匿名或共享提交源。
- 提交、附件、审阅注释和审阅者链接可以包含个人信息。 将访问、记录和保留限制到预期的工作流程。
- 审阅者ID无权显示该人员用户配置文件的每个字段。 应用单独授权的用户API的可见性规则。
- 在写入前记录要提交的内容和字段。 这些操作不提供记录的防止重复密钥或条件更新参数。
- 在超时或出现不确定错误后，请在重复POST之前检查学习者的提交内容。 在进行更改后返回资源时可能会出错。
- 即使没有实质性值更改，PUT也可以前进`modifiedAt`。 避免定期无更改写入。

## 惯例、分页和包括支持

### JSON资源导航

| 信息 | 单一资源 | 列表 |
| --- | --- | --- |
| 主要资源 | `data` | `data[]`的每个成员 |
| 资源类型和Id | `data.type`, `data.id` | `data[index].type`, `data[index].id` |
| 普通价值 | `data.attributes` | `data[index].attributes` |
| 字段答案 | `data.attributes.fields[]` | 每个资源的`attributes.fields[]` |
| 审阅者链接 | `data.relationships.reviewerUserId.data`（如果存在） | 每个资源的对应关系（如果存在） |
| 相关资源的扩展方式包括 | 此系列不支持 | 此系列不支持 |
| 分页 | 不适用于详细信息/设置 | 提交列表中的顶级`links.self`和`links.next` |

字段回答有`id`、可选的`type`和`value`。 将其ID与相应的帐户字段定义匹配。 不要将这些应答项视为`included`数组中的资源。

可以省略Null属性或审阅者链接。 缺少审阅者本身并不能确定未发生审阅：例如，用户生命周期更改可能会删除标识审阅者信息。 使用可用状态和查看时间戳。

### 分页、排序和限制

仅`GET /externalLearnings`已分页。

| 参数或控件 | 行为 |
| --- | --- |
| `page[offset]` | 默认值0；小于5000的非负整数 |
| `page[limit]` | 默认值10；最大100个，不包括；使用正值 |
| 较大限制 | 因页面限制错误而被拒绝，未以静默方式减少 |
| 限制0 | 可以接受为数值，但可能会生成不前进的下一个链接；请勿将其用于扫描 |
| 固定排序 | 最近修改的优先；不依赖等时间戳的二级排序 |
| `sort`, `filter`, `ids`, `page[cursor]` | 此列表不支持 |
| ID批量限制 | 不适用：没有支持的ID批处理查询 |
| 包含深度 | 不适用：包含不受支持 |

1. 以`page[offset]=0&page[limit]=10`开头，并且没有不支持的查询参数。
2. 读取`data`中的所有条目，而不仅仅是第一个条目。 保持请求的正页面大小不变。
3. 在检查`links.next`是否提前并保留在批准的地区来源以及偏移上限以下后，在可用时按照进行操作。
4. 在空结果上或不存在连续项时停止。 完整的最后一页仍然可以提供返回空结果的下一个链接。
5. 在请求偏移5000或更大之前停止，即使下一个链接指向该处也是如此。 请勿使用发明的光标或ID批替换偏移。
6. 对于以后的扫描，请开始刷新序列，并按资源类型和ID比较记录。 修改或审阅时，提交内容可以在列表中移动，因此偏移分页不是稳定的快照或持久的同步检查点。

不要假定可以使用这些参数在偏移上限之外检索每个用户的整个历史记录。 避免不支持的查询密钥：包括更改页限制验证，而ids查询可以禁止生成下一个链接，而不成为支持的过滤器。

### 选择响应字段

常见的响应字段选择可以减少返回的属性。 它不会更改权限、选择其他学习者或更改接受的写字段。

```http
GET https://learningmanager.adobe.com/primeapi/v2/externalLearnings?page[offset]=0&page[limit]=10&fields[externalLearning]=title,status,modifiedAt
Authorization: Bearer <access-token>
```

使用`fields[externalLearningSettings]`作为设置资源，使用`fields[externalLearning]`作为提交响应。 用逗号分隔名称，并使用确切的资源名称和字段名称。 在需要可用的链接时，在选定名称中包括`reviewerUserId`。 无效的资源键或字段名称可能会返回400字段选择错误。

### 包括按操作和角色提供的支持

| 操作 | 学习者包括 | 管理员包括 | 干净呼叫和支持的替代项 |
| --- | --- | --- | --- |
| `GET /externalLearningSettings` | 不支持 | 操作不受支持 | 不包括，读取设置；定义是属性 |
| `GET /externalLearnings` | 不支持 | 操作不受支持 | 读取分页列表，而不包含；检查每个资源 |
| `POST /externalLearnings` | 不支持 | 操作不受支持 | 使用JSON创建；在详细阅读中使用返回的提交ID |
| `GET /externalLearnings/{id}` | 不支持 | 操作不受支持 | 阅读详细信息；使用授权用户查找来查找审阅者信息 |
| `PUT /externalLearnings/{id}` | 不支持 | 操作不受支持 | 使用JSON更新；检查返回的资源，并在需要时进行回读 |

这些操作没有受支持的一级或嵌套包含路径。 资源模型中的审阅者关系不添加include参数。 添加`include=reviewerUserId`不会扩展审阅人。 在列表中，非空的include查询也将页限制的最大值减小到10；省略它。

### 开始清理，然后检索所需的其他信息

在以下详细请求之前，从创建或学习者列表中获取提交ID。 下面的数字ID是虚拟值。

```http
GET https://learningmanager.adobe.com/primeapi/v2/externalLearnings/86002
Authorization: Bearer <access-token>
```

一个缩写的reviewed-submission示例：

```json
{
  "data": {
    "id": "86002",
    "type": "externalLearning",
    "attributes": {
      "title": "Data visualization clinic",
      "status": "APPROVED",
      "reviewedAt": "2026-05-18T12:00:00.000Z",
      "reviewerComment": "Completion evidence accepted."
    },
    "relationships": {
      "reviewerUserId": {
        "data": {
          "id": "48201",
          "type": "user"
        }
      }
    }
  }
}
```

1. 从`data`中读取提交内容。 确认`type=externalLearning`和返回的提交ID。
2. 读取`data.attributes`下的显示值。 不要查找泛型`model`关系。
3. 如果存在审阅者链接，请读取`data.relationships.reviewerUserId.data`。 其`type=user`和`id=48201`标识一个用户，而不是另一个提交。
4. 要检索允许的用户详细信息，请在下方发送单独授权的呼叫。 学习者上下文用户读取需要`learner:read`；批准的管理查找需要`admin:read`。 这两项授权均不提供管理性外部学习读取。

   ```http
   GET https://learningmanager.adobe.com/primeapi/v2/users/48201
   Authorization: Bearer <access-token-with-required-user-read-permission>
   ```

5. 按&#x200B;**类型和id**&#x200B;匹配用户响应，然后读取其返回的属性。 不要假设学习者看到电子邮件或其他私人字段。
6. 如果不存在链接或用户查找不可用，请保留提交的可用状态和评论，而不生成审阅者详细信息。 没有更深入的外部学习包含路径可以代替。

字段答案中的`value`在形状上也是可变的：它可以是文本值、数字、布尔值、下拉选项ID或结构化对象。 从字段定义中选择其解释，对于下面的系统字段，选择字段ID。 这是值导航，而不是相关资源扩展。

## 资源字段和允许的值

### 外部学习提交

| JSON位置 | 值 | 读取/写入行为 |
| --- | --- | --- |
| `data.id` | 提交ID字符串 | 创建/列表/详细信息时返回；PUT以路径ID为目标，而不是正文ID |
| `data.type` | `externalLearning` | 在请求主体中使用此确切类型 |
| `attributes.title` | 提交标题 | ID为`title`的答案的只读投影；将答案写入`fields` |
| `attributes.submissionUrl` | 附件URL（如果可用） | 条件写入；创建/更新URL规则不同 |
| `attributes.fields` | 应答对象的数组 | 创建时必需；更新时可选；提供的数组替换存储的答案 |
| `attributes.creationSource` | 创建源 | 创建集`LEARNER`；此处不可写入 |
| `attributes.status` | `PENDING`、`APPROVED`或`REJECTED` | 创建集挂起；审阅状态在此处不可写入 |
| `attributes.createdAt` | 创建时间戳 | 服务器分配，只读 |
| `attributes.modifiedAt` | 修改时间戳 | 服务器维护，只读 |
| `attributes.reviewedAt` | 查看时间戳（如果可用） | 只读；可以省略 |
| `attributes.reviewerComment` | 可用时提供审阅者注释 | 只读；可以省略 |
| `relationships.reviewerUserId.data` | 用户类型/ID链接（如果可用） | 只读；不包括扩展 |

### 设置和字段定义

| “设置”属性 | 含义 |
| --- | --- |
| `enabled` | 是否为帐户启用新的外部学习提交 |
| `coreFields` | 包含帐户配置的核心字段定义 |
| `customFields` | 帐户定义的字段定义 |
| `updatedAt` | 设置更新时间戳（如果有） |

| 字段定义键 | 集成的含义 |
| --- | --- |
| `id` | 用于提交答案的稳定字段ID |
| `label`, `description` | 对于核心字段，本地化密钥字符串，如`text.externallearning.title`和`text.externallearning.title.desc`；这不是区域设置映射。 对于自定义字段，区域设置到文本映射可用于显示字段 |
| `type` | 值类型；使用它选择适当的输入和JSON值 |
| `enabled` | 只有启用的定义接受提交的答案 |
| `mandatory` | 提供字段数组时，必须存在已启用的必填字段；附件是单独处理的 |
| `editable` | 定义是否可通过管理进行配置；学习者无权更改设置 |
| `default` | 表示核心/默认定义，而不是帐户创建的字段 |
| `order` | 字段演示顺序 |
| `options` | 包含`option_id`和标签信息的下拉条目 |

数组包含对象，而不是纯字符串。 如果API引用将这些数组显示为字符串列表，请使用此处显示的对象形状和确切的密钥。

### 允许的字段值

| 类型 | 要发送的值 | 重要规则 |
| --- | --- | --- |
| `TEXT` | 非空字符串 | 在POST和PUT时，使用HTTP 400和“字段”拒绝了`TEXT`答案（包括核心`title`和`description_notes`字段）<fieldId>如果&#39;&#39;包含下列任何序列，则它的值无效&#39;&#39;，而不考虑大小写： `<script`、`javascript:`、`--`、`/*`、`*/`、`; drop `或后跟空格、`or`和空格的单引号或双引号。 这是一个被拒绝序列的固定列表，而不是普通消毒器。 发送简单、准确的学习信息 |
| `NUMBER` | 与整数兼容的值 | 保持在整数范围内；此标量类型与结构化分数字段不同 |
| `CHECKBOX` | JSON `true`或`false` | 还接受规范化的true/false字符串；yes/no和1/0不是等效值 |
| `DROPDOWN` | 已选择`option_id`字符串 | 使用设置返回的选项ID，而不是标签 |
| `TIMESTAMP` | 标量定义的ISO 8601时间戳 | 将UTC值与Z一起使用；系统日期字段改用对象 |
| `FILE_UPLOAD` | `attributes.submissionUrl`中的附件URL | 不要在`fields`中放入文件上传答案 |
| `JSON_OBJECT` | 结构化系统值 | 用于分数、日期和持续时间；不是任意自定义对象答案 |

可以省略答案的`type`。 为普通字段提供时，它必须与定义匹配。 结构化系统字段`score`、`date`和`duration`也接受其旧的有效类型标签，但其值仍使用下面的对象结构。 首选由设置返回的当前类型。

### 结构化系统字段

以下是&#x200B;**个单独的应答条目**，未完成POST或PUT正文。 从`GET /externalLearningSettings`获取每个字段ID，确认其已启用，并在完整提交中包含其他必填答案。

**持续时间**&#x200B;使用`timeSpan`和`period`：

```json
{
  "id": "duration",
  "type": "JSON_OBJECT",
  "value": {
    "timeSpan": 6,
    "period": "HOURS"
  }
}
```

`timeSpan`必须是正整数。 允许的时段值为&#x200B;**MINUTES、HOURS、DAYS、WEEKS、MONTHS、YEARS**，完全大写。

**日期**&#x200B;使用`start_date`和`end_date`：

```json
{
  "id": "date",
  "type": "JSON_OBJECT",
  "value": {
    "start_date": "2026-05-15T09:00:00Z",
    "end_date": "2026-05-15T15:00:00Z"
  }
}
```

在需要或填充日期应答时提供至少一个时间戳。 开始日期不得早于&#x200B;**1900-01-01T00:00:00Z**。 如果提供了这两个日期，则开始日期必须早于或等于结束日期。 此日期规则不会拒绝将来的开始日期，因此应应用学习工作流程的准确性检查。 将删除空的内部日期值，而不是将其保留为时间戳。

**分数**&#x200B;使用`max_score`和`achieved_score`：

```json
{
  "id": "score",
  "type": "JSON_OBJECT",
  "value": {
    "max_score": 100,
    "achieved_score": 88
  }
}
```

在填充时，两个分数值都必须是整数。 最高分不能为负数，获得的分数不能超过此值。 将集成中的已实现分数设置为非负值；相同的负最大值检查不会明确拒绝已实现负分数。

省略的答案中不会填写任何默认分数、学习日期或持续时间。 可选的结构化答案可以为空，但在没有值可供记录时最好省略可选答案。 所需的定义和值规则仍然适用。

### 请求字段比响应字段窄

仅接受`submissionUrl`和`fields`作为提交写入属性。 不要将GET响应直接复制到写操作中。 特别是，不要将`attributes.title`、状态、创建源、时间戳、审阅注释或审阅者关系作为更改发送。

已知不可写值可返回&#x200B;**意外字段**，而未知属性可忽略。 忽略的属性不是支持更新的证明。 在两个写示例中省略`data.id`：创建操作会分配一个ID，而PUT操作会使用路径ID。

在PUT上，`fields`为null或省略时保留现有答案不变。 提供的数组将替换它们。 空值、省略值或空的`submissionUrl`不会删除现有附件。 此系列中没有公共附件删除操作。

## 端点1

**GET/externalLearningSettings**

### 目的和访问

在提交表单或准备写入之前，请先阅读帐户的外部学习配置。 响应提供其他操作所需的实际字段ID、启用/强制值、值类型和下拉选项ID。

| Prime 中的讲师 | 管理员 | 权限 | 比率 | 成功 |
| --- | --- | --- | --- | --- |
| 学习者帐户支持 | 不支持 | `learner:read` | 15个请求/分钟 | 200； `externalLearningSettings`资源 |

管理员配置帐户的功能并不通过管理员上下文令牌授权此GET。

### 参数和请求

| 参数 | 位置 | 必填项 | 默认或含义 |
| --- | --- | --- | --- |
| 无用于帐户选择 | 路径/查询 | 不适用 | 帐户来自经过身份验证的学习者上下文 |
| `fields[externalLearningSettings]` | 查询 | 否 | 可选的返回字段选项；否则为非Null字段 |

**无正文。** 最明确的要求是：

```http
GET https://learningmanager.adobe.com/primeapi/v2/externalLearningSettings
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

### 响应和字段发现

帐户有六个默认核心字段： `title`、`description_notes`、`date`、`score`、`duration`和`attachments`。 默认情况下，只有`title`是必需的，无法编辑`title`。 管理员可以更改其他核心字段的启用设置和强制设置，以便在生成提交内容之前阅读当前定义。 以下缩写的&#x200B;**帐户配置示例**&#x200B;根据需要显示`title`，其他列出的核心字段为可选字段，并且显示可选的自定义下拉列表。 它忽略`description_notes`核心字段。 这些示例标志和UUID不是通用默认值。

```json
{
  "data": {
    "id": "51001",
    "type": "externalLearningSettings",
    "attributes": {
      "enabled": true,
      "updatedAt": "2026-05-01T09:00:00.000Z",
      "coreFields": [
        {
          "id": "title",
          "label": "text.externallearning.title",
          "description": "text.externallearning.title.desc",
          "type": "TEXT",
          "enabled": true,
          "mandatory": true,
          "editable": false,
          "default": true,
          "order": 0
        },
        {
          "id": "duration",
          "label": "text.externallearning.duration",
          "description": "text.externallearning.duration.desc",
          "type": "JSON_OBJECT",
          "enabled": true,
          "mandatory": false,
          "editable": true,
          "default": true,
          "order": 1
        },
        {
          "id": "date",
          "label": "text.externallearning.date",
          "description": "text.externallearning.date.desc",
          "type": "JSON_OBJECT",
          "enabled": true,
          "mandatory": false,
          "editable": true,
          "default": true,
          "order": 2
        },
        {
          "id": "score",
          "label": "text.externallearning.score",
          "description": "text.externallearning.score.desc",
          "type": "JSON_OBJECT",
          "enabled": true,
          "mandatory": false,
          "editable": true,
          "default": true,
          "order": 3
        },
        {
          "id": "attachments",
          "label": "text.externallearning.attachments",
          "description": "text.externallearning.attachments.desc",
          "type": "FILE_UPLOAD",
          "enabled": true,
          "mandatory": false,
          "editable": true,
          "default": true,
          "order": 4
        }
      ],
      "customFields": [
        {
          "id": "11111111-2222-4333-8444-555555555555",
          "label": {
            "en_US": "Learning category"
          },
          "type": "DROPDOWN",
          "enabled": true,
          "mandatory": false,
          "editable": true,
          "default": false,
          "order": 0,
          "options": [
            {
              "option_id": "aaaaaaaa-bbbb-4ccc-8ddd-eeeeeeeeeeee"
            },
            {
              "option_id": "bbbbbbbb-cccc-4ddd-8eee-ffffffffffff"
            }
          ]
        }
      ]
    }
  }
}
```

将`data.id`作为设置/帐户标识符读取。 对于每个提交的字段，请从`coreFields`或`customFields`复制其`id`。 对于示例下拉列表，将返回的`options[].option_id`复制到答案的`value`中。 对于自定义字段或下拉选项，从其区域设置映射中解析要显示的标签。 对于核心字段，`label`和`description`是本地化关键字，例如`text.externallearning.title`，不显示文本，也不显示区域设置映射；不将它们解析为映射，并且显示您自己的核心字段文本。 绝不要用标签替换字段的`id`。

如果未配置帐户设置记录，设置资源仍可以与`enabled=false`、默认核心定义和`customFields=[]`一起返回。 `updatedAt`可以不存在。 默认架构不能证明已启用创建。

### 分页、排序和包含

有一个设置资源，没有分页或排序控件。 包含不支持学习者调用；管理员调用完全不受支持。 核心和自定义定义是属性，不包括资源。

### 错误和检查

| 条件 | 对检查的响应 | 下一检查 |
| --- | --- | --- |
| 错误的有效角色 | 401; `Unauthorized Access` | 集成管理员检查应用程序授权；开发人员使用学习者上下文 |
| 稀疏字段键或值无效 | 400； `Incorrect field key`或`Incorrect field value` | 开发人员更正了查询；这不是帐户字段配置更改 |
| 内部请求失败 | 错误标题/详细信息，其中可能包括400内部错误标题 | 按照[内部失败步骤](#troubleshoot-errors)进行操作 |

`enabled=false`响应是配置数据，而不是失败的GET。 在提交新文档之前，请管理员查看可用性和字段设置。

## 端点2

**GET/externalLearnings**

### 目的和访问

显示已登录学习者的提交历史记录和当前审阅状态。 该列表不能针对其他用户，也不能转变为管理帐户导出。

| Prime 中的讲师 | 管理员 | 权限 | 比率 | 成功 |
| --- | --- | --- | --- | --- |
| 令牌帐户中自己的提交 | 不支持 | `learner:read` | 15个请求/分钟 | 200； `data`数组 |

### 参数

| 参数 | 位置 | 必填项 | 默认 | 允许使用 |
| --- | --- | --- | --- | --- |
| `page[offset]` | 查询 | 否 | 0 | 小于5000的非负整数 |
| `page[limit]` | 查询 | 否 | 10 | 不包含时的最大值为100；使用正限制 |
| `fields[externalLearning]` | 查询 | 否 | 可用的非空字段 | 用逗号分隔的响应字段名称 |

没有受支持的用户ID、状态过滤器、ID批处理、排序或光标参数。 不添加：它不会扩展结果，并将页数限制验证降低到10。

### 清理请求和分页示例

**无正文。** 开始时不添加查询：

```http
GET https://learningmanager.adobe.com/primeapi/v2/externalLearnings
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

演示小页面：

```http
GET https://learningmanager.adobe.com/primeapi/v2/externalLearnings?page[offset]=0&page[limit]=2
Authorization: Bearer <access-token>
```

一个缩写为“双记录”的页面，仅以美国主机为例：

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/externalLearnings?page[offset]=0&page[limit]=2",
    "next": "https://learningmanager.adobe.com/primeapi/v2/externalLearnings?page[offset]=2&page[limit]=2"
  },
  "data": [
    {
      "id": "86001",
      "type": "externalLearning",
      "attributes": {
        "title": "Project facilitation workshop",
        "creationSource": "LEARNER",
        "status": "PENDING",
        "createdAt": "2026-05-18T14:20:00.000Z",
        "modifiedAt": "2026-05-18T14:20:00.000Z",
        "fields": [
          {
            "id": "title",
            "type": "TEXT",
            "value": "Project facilitation workshop"
          }
        ]
      }
    },
    {
      "id": "86002",
      "type": "externalLearning",
      "attributes": {
        "title": "Data visualization clinic",
        "creationSource": "LEARNER",
        "status": "APPROVED",
        "createdAt": "2026-05-18T10:00:00.000Z",
        "modifiedAt": "2026-05-18T12:00:00.000Z",
        "reviewedAt": "2026-05-18T12:00:00.000Z",
        "reviewerComment": "Completion evidence accepted.",
        "fields": [
          {
            "id": "title",
            "type": "TEXT",
            "value": "Data visualization clinic"
          },
          {
            "id": "duration",
            "type": "JSON_OBJECT",
            "value": {
              "timeSpan": 2,
              "period": "HOURS"
            }
          }
        ]
      },
      "relationships": {
        "reviewerUserId": {
          "data": {
            "id": "48201",
            "type": "user"
          }
        }
      }
    }
  ]
}
```

记录按修改时间排序，而不是按标题或创建日期排序。 读取每个数组成员并保留每个`data[].id`以获取详细信息或更新调用。 在继续操作时，请使用帐户自己的区域主机。

空结果是成功的响应，例如：

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/externalLearnings?page[offset]=2&page[limit]=2"
  },
  "data": []
}
```

### 分页、排序和包含

遵循[分页保障](#conventions-pagination-and-include-support)，包括正限制、重复链接检查和偏移上限。 下一个链接并不保证会有其他记录。 偏移扫描不是持久的增量检查点。

排序方式已修复为最近修改的优先排序。 学习者不支持“包括”；管理员操作不受支持。 审阅者链接的存在不会扩展用户配置文件。

### 错误和检查

| 条件 | http/title | 下一检查 |
| --- | --- | --- |
| 负偏移量或限制 | 400；错误的请求标题 | 开发人员更正数值查询 |
| 限制超过最大值 | 400; `Page limit exceeded` | 开发人员使用100或更低版本且不包含；删除不支持的包含 |
| 位移5000或更大 | 400; `Page limit exceeded` | 开发人员停止在受支持的顶点；没有光标替代 |
| 非整数查询值 | 400；输入错误标题 | 开发人员提供整数 |
| 角色或令牌访问错误 | 401；授权错误 | 集成管理员检查授权；开发人员使用学习者上下文 |
| 内部请求失败 | 错误标题/详细信息 | 执行[故障排除](#troubleshoot-errors) |

没有匹配项返回`data=[]`，不是未找到错误。 管理员无法通过将用户ID查询添加到此端点来显示其他学习者提交的内容。

## 端点3

**POST/externalLearnings**

### 目的和访问

为经过身份验证的学习者创建新提交内容。 每个成功的POST都会创建一个新记录。 新记录以`PENDING`状态开始，状态为`creationSource=LEARNER`。

| Prime 中的讲师 | 管理员 | 权限 | 比率 | 成功 |
| --- | --- | --- | --- | --- |
| 创建自己的提交 | 不支持 | `learner:write` | 15个请求/分钟 | **201已创建**；一个`externalLearning`资源 |

当工作流读取设置、准备上载信息或确认结果时，也可以使用`learner:read`。 此系列中没有用户ID路径/查询参数，也没有管理代表创建。

### 参数和有效负载

| 参数或JSON密钥 | 位置 | 必填项 | 含义 |
| --- | --- | --- | --- |
| `data.type` | JSON身体 | 是 | 精确值`externalLearning` |
| `data.attributes.fields` | JSON身体 | 是 | 应答数组；包括所有启用的强制非附件字段 |
| `data.attributes.submissionUrl` | JSON身体 | 条件 | 支持的S3上传URL；当启用附件且附件为必需时，创建时需要此项 |
| `fields[externalLearning]` | 查询 | 否 | 可选的响应字段选择；不会改变负载验证 |

请勿发送`data.id`、学习者关系、状态、时间戳、顶级标题更改或审阅者信息。 将标题答案放在`fields`中。

### 要替换的先决条件和值

1. **集成管理员：**&#x200B;确认`learner:write`和学习者上下文；为读取/确认工作流授予`learner:read`。
2. **管理员和开发人员：**&#x200B;读取当前设置并确认`enabled=true`。 确认已启用/强制字段和附件定义。
3. **开发人员：**&#x200B;从`GET /externalLearningSettings`获取所有字段ID和下拉选项ID。 替换所选示例中的虚拟UUID和学习值。
4. **学习者：**&#x200B;确认提交的体验、日期、持续时间、分数和证据描述了他们自己的学习。
5. **开发人员：**&#x200B;如果包含附件，请在发送POST之前完成支持的上传，并将虚拟S3 URL替换为实际上传文件的URL。

选择以下示例之一；它们是替代项，而不是两个请求序列。 发送这两份文档将创建两个提交。

### 示例A：仅标题提交，无附件

**方法/路径：** `POST https://learningmanager.adobe.com/primeapi/v2/externalLearnings`。

**所需权限：** `learner:write`。

**帐户前提条件：** `title`定义已启用，并且是唯一强制性的非附件字段；附件是可选的或禁用的。 这符合示例设置中的必填字段假设。 如果帐户具有其他必填字段或必填附件，则此正文部分是不够的。

**替换：**&#x200B;学习标题。 根据返回的设置确认字段ID `title`。

```http
POST https://learningmanager.adobe.com/primeapi/v2/externalLearnings
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

粘贴就绪JSON正文：

```json
{
  "data": {
    "type": "externalLearning",
    "attributes": {
      "fields": [
        {
          "id": "title",
          "type": "TEXT",
          "value": "Project facilitation workshop"
        }
      ]
    }
  }
}
```

### 示例B：字段和完成证据

**方法/路径：** `POST https://learningmanager.adobe.com/primeapi/v2/externalLearnings`。

**所需权限：** `learner:write`；上载信息和设置读取另外需要`learner:read`。

**帐户先决条件：**&#x200B;标题、持续时间、日期、分数、选定的自定义下拉列表和附件已启用。 包括帐户配置的所有其他必填字段。 该示例的可选/强制标志不是通用默认值。

**替换：** S3 URL、自定义字段UUID、选项UUID、标题、日期、持续时间和分数。 字段/选项UUID来自`GET /externalLearningSettings`；附件URL来自已完成的支持上传，而不是来自构造的CDN路径。

```http
POST https://learningmanager.adobe.com/primeapi/v2/externalLearnings
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

粘贴就绪JSON正文：

```json
{
  "data": {
    "type": "externalLearning",
    "attributes": {
      "submissionUrl": "https://example-upload-bucket.s3.us-east-1.amazonaws.com/external-learning/33333333-4444-4555-8666-777777777777/workshop.pdf",
      "fields": [
        {
          "id": "title",
          "type": "TEXT",
          "value": "Project facilitation workshop"
        },
        {
          "id": "duration",
          "type": "JSON_OBJECT",
          "value": {
            "timeSpan": 6,
            "period": "HOURS"
          }
        },
        {
          "id": "date",
          "type": "JSON_OBJECT",
          "value": {
            "start_date": "2026-05-15T09:00:00Z",
            "end_date": "2026-05-15T15:00:00Z"
          }
        },
        {
          "id": "score",
          "type": "JSON_OBJECT",
          "value": {
            "max_score": 100,
            "achieved_score": 88
          }
        },
        {
          "id": "11111111-2222-4333-8444-555555555555",
          "type": "DROPDOWN",
          "value": "aaaaaaaa-bbbb-4ccc-8ddd-eeeeeeeeeeee"
        }
      ]
    }
  }
}
```

此URL是虚拟存储示例，无法识别上传的文件。 `attachments`字段由`submissionUrl`表示；请不要在`fields`中同时放置`FILE_UPLOAD`个答案。

### 支持上传API

这些支持的是&#x200B;**杂项**&#x200B;操作，而不是外部学习标记下的其他操作。

| 支持读取 | 学习者权限 | 参数 | 返回的信息 |
| --- | --- | --- | --- |
| `GET /uploadInfo` | `learner:read` | 无；无正文 | 包含密钥`awsKey`、`bucket`、`key`、`region`的纯对象上载信息 |
| `GET /uploadSignature` | `learner:read` | 必需的查询`to_sign`和`datetime`；无正文 | 纯对象`Signature`值 |

使用帐户支持的上传者及其上传信息和签名要求。 请勿发布上传凭据、签名输入、签名或敏感文件URL。 外部学习POST会发送已上传文件的URL和提交字段，而不是二进制文件内容。

提供的创建URL必须是受支持的S3 HTTPS URL。 任意网站、本地文件路径或返回的CDN URL不能替代该创建输入。 服务将接受的证据转移到其内容传递位置，因此返回的`submissionUrl`可能与提交的S3 URL不同。

### 响应和确认

例如A，说明性成功为&#x200B;**已创建201**：

```json
{
  "data": {
    "id": "86001",
    "type": "externalLearning",
    "attributes": {
      "title": "Project facilitation workshop",
      "creationSource": "LEARNER",
      "status": "PENDING",
      "createdAt": "2026-05-18T14:20:00.000Z",
      "modifiedAt": "2026-05-18T14:20:00.000Z",
      "fields": [
        {
          "id": "title",
          "type": "TEXT",
          "value": "Project facilitation workshop"
        }
      ]
    }
  }
}
```

1. 读取返回的`data.id`和`data.type`。 保留响应分配的提交ID；如果未发现真实记录，请勿使用示例ID作为输入。
2. 确认标题和应答数组。 对于附件提交，检查返回的`submissionUrl`，而不是假定它等于S3输入。
3. 确认`status=PENDING`。 创作成功并不意味着证据获得批准，也不意味着获得了其他学习成就。
4. 在需要确认时，使用相同的学习者上下文和实际返回的ID阅读`GET /externalLearnings/{id}`。 该列表还提供了提交ID。
5. 如果请求超时或返回不确定的错误，请在再次发送POST之前检查列表。 返回结果可能会在更改后失败，并且其他POST可能会创建重复提交。

API引用响应面板可以列出要创建的200个；处理此操作的&#x200B;**201 Created**&#x200B;资源响应。 不需要与审阅者建立关系，也不需要审阅待处理记录上的注释。 通知传递不是创建成功的标准。

### 分页、排序、包含和错误

创建响应是一个资源，而不是分页列表。 没有排序或包含控件。 不支持管理员创建和管理包含。

| 条件 | 公开回复 | 恢复 |
| --- | --- | --- |
| 缺少数据或必填字段数组 | 400；缺少数据/字段标题 | 更正完整的JSON正文 |
| 已禁用的功能 | 403; `ERROR_NO_PERMISSION` | 管理员会检查外部学习已启用状态 |
| 缺少/禁用/无效的字段或答案 | 400； `ERROR_BAD_REQUEST`，带有字段详细信息 | 刷新设置和正确的ID、所需答案和值 |
| 附件URL不允许或无效 | 400； `ERROR_BAD_REQUEST`，包含URL详细信息 | 检查附件设置和实际的S3上传URL |
| 只读负载值 | 400; `Field Unexpected` | 删除仅响应更改 |
| 令牌角色/访问权限错误 | 401；授权错误 | 检查学习者上下文和授权 |
| 传输、内部或回放失败 | 错误详细信息；内部失败可能为400 | 在重复创建之前检查现有状态 |

请使用[错误故障诊断](#troubleshoot-errors)中特定于所有者的有序步骤。

## 端点4

**GET/externalLearnings/{id}**

### 目的和访问

阅读经过身份验证的学习者自己的提交内容，包括可用字段和审阅信息。 使用它确认写入或显示一次提交的状态。

| Prime 中的讲师 | 管理员 | 权限 | 比率 | 成功 |
| --- | --- | --- | --- | --- |
| 令牌帐户中自己的提交 | 不支持 | `learner:read` | 15个请求/分钟 | 200；一个`externalLearning`资源 |

### 参数和请求

| 参数 | 位置 | 必填项 | 含义 |
| --- | --- | --- | --- |
| `id` | 路径 | 是 | POST或学习者列表返回的提交ID |
| `fields[externalLearning]` | 查询 | 否 | 可选的响应字段选择 |

**无正文。** 将虚拟ID替换为同一学习者上下文中从`POST /externalLearnings`或`GET /externalLearnings`获取的实际ID。

```http
GET https://learningmanager.adobe.com/primeapi/v2/externalLearnings/86002
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
```

approved-submission的缩写示例：

```json
{
  "data": {
    "id": "86002",
    "type": "externalLearning",
    "attributes": {
      "title": "Data visualization clinic",
      "creationSource": "LEARNER",
      "status": "APPROVED",
      "createdAt": "2026-05-18T10:00:00.000Z",
      "modifiedAt": "2026-05-18T12:00:00.000Z",
      "reviewedAt": "2026-05-18T12:00:00.000Z",
      "reviewerComment": "Completion evidence accepted.",
      "fields": [
        {
          "id": "title",
          "type": "TEXT",
          "value": "Data visualization clinic"
        },
        {
          "id": "duration",
          "type": "JSON_OBJECT",
          "value": {
            "timeSpan": 2,
            "period": "HOURS"
          }
        }
      ]
    },
    "relationships": {
      "reviewerUserId": {
        "data": {
          "id": "48201",
          "type": "user"
        }
      }
    }
  }
}
```

### 阅读回复

- `data.id`和`data.type`标识提交。
- `data.attributes.fields`包含应答条目。 按字段ID将每个条目与设置匹配，然后使用定义/系统字段规则解释其`value`。
- 可以忽略`reviewedAt`、`reviewerComment`和`relationships.reviewerUserId`。 它们的缺席并不是一种普遍的无审查保证。
- 当存在审阅者链接时，可以在授权的`GET /users/{id}`中使用其`type=user`和ID。 请参阅[清理调用演练](#conventions-pagination-and-include-support)；此终结点未返回包含的用户配置文件。

### 分页、排序、包含和错误

这是单资源读取，没有分页或排序。 学习者不支持“包含”和“嵌套包含”路径；不支持管理员操作。

缺失、外来或非数字的提交ID返回&#x200B;**400**，具有`code=OBJECT_DOESNT_EXIST`且标题&#x200B;**对象不存在**。 这不是空的成功详细信息响应。 相比之下，学习者列表可以成功返回空数组。

| 条件 | 对检查的响应 | 下一检查 |
| --- | --- | --- |
| 学习者无法提交内容 | 400; `OBJECT_DOESNT_EXIST` | 从列表中重新发现自己的提交ID；保留令牌/帐户上下文 |
| 角色/访问权限错误 | 401；授权错误 | 集成管理员检查授权；开发人员使用学习者上下文 |
| 所选字段无效 | 400；字段选择标题 | 更正响应字段查询 |
| 内部故障 | 错误标题/详细信息 | 遵循[错误故障诊断](#troubleshoot-errors) |

管理员无法通过提供从其他学习者帐户或提交内容复制的ID来授权此阅读。

## 端点5

**PUT/externalLearnings/{id}**

### 目的和访问

更新学习者自己的待提交内容。 此操作使用PUT，但省略的写入属性保持不变。 提供的`fields`数组将替换所有存储的答案；它不是仅包含编辑条目的合并。

| Prime 中的讲师 | 管理员 | 权限 | 比率 | 成功 |
| --- | --- | --- | --- | --- |
| 自己待处理的提交 | 不支持 | `learner:write` | 15个请求/分钟 | 200；更新了`externalLearning`资源 |

无法使用此操作编辑已批准和已拒绝的提交。 当帐户禁用新的外部学习提交时，现有待处理的提交内容可保持可编辑状态。 所有权和字段/值检查仍然适用。

### 参数和有效负载

| 参数或JSON密钥 | 位置 | 必填项 | 含义 |
| --- | --- | --- | --- |
| `id` | 路径 | 是 | 从POST或学习者列表/详细信息中获取自己的提交ID |
| `data.type` | JSON身体 | 是 | `externalLearning` |
| `data.attributes.fields` | JSON身体 | 否 | 如果提供，则使用已启用的必填字段完成替换应答数组 |
| `data.attributes.submissionUrl` | JSON身体 | 否 | 更新受支持的S3 URL以替换附件；实际返回的CDN URL不会被替换 |
| `fields[externalLearning]` | 查询 | 否 | 可选的响应字段选择 |

请求是&#x200B;**JSON正文PUT**，不是仅查询调用或PATCH。 不包括`data.id`：路径标识目标，并且正文ID未用作相等或并发检查。

### 要替换的先决条件和值

1. **集成管理员：**&#x200B;确认`learner:write`和学习者上下文，以及`learner:read`进行准备和确认。
2. **开发人员：**&#x200B;从POST或`GET /externalLearnings`获取实际的提交ID，然后使用相同的学习者上下文阅读其详细信息。
3. **学习者和开发人员：**&#x200B;确认`status=PENDING`。 ID为86002的批准示例仅用于只读示例；更新示例以假挂起的ID86001为目标。
4. **管理员和开发人员：**&#x200B;查看当前字段定义。 在替换答案时包括所有已启用的必填字段，并保留所有必须保持存储的可选答案。
5. **开发人员：**&#x200B;替换所有示例ID/UUID和值。 对于新附件，请使用实际完成的S3上传，并确认附件接受新URL。

### 示例A：替换应答数组，保留附件

**方法/路径：** `PUT https://learningmanager.adobe.com/primeapi/v2/externalLearnings/86001`。

**所需权限：** `learner:write`。

**先决条件：**&#x200B;实际目标归学习者所有并挂起。 列出的所有五个回答定义均已启用；正文包含每个已启用的必填字段。 必须将虚拟下拉字段和选项ID替换为`GET /externalLearningSettings`中的值。

**替换：**&#x200B;来自创建/列表的路径提交ID、来自设置的下拉UUID和学习值。 省略`submissionUrl`后，任何存储的附件均保持不变。

```http
PUT https://learningmanager.adobe.com/primeapi/v2/externalLearnings/86001
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

粘贴就绪JSON正文：

```json
{
  "data": {
    "type": "externalLearning",
    "attributes": {
      "fields": [
        {
          "id": "title",
          "type": "TEXT",
          "value": "Project facilitation workshop - completed"
        },
        {
          "id": "duration",
          "type": "JSON_OBJECT",
          "value": {
            "timeSpan": 6,
            "period": "HOURS"
          }
        },
        {
          "id": "date",
          "type": "JSON_OBJECT",
          "value": {
            "start_date": "2026-05-15T09:00:00Z",
            "end_date": "2026-05-15T15:00:00Z"
          }
        },
        {
          "id": "score",
          "type": "JSON_OBJECT",
          "value": {
            "max_score": 100,
            "achieved_score": 92
          }
        },
        {
          "id": "11111111-2222-4333-8444-555555555555",
          "type": "DROPDOWN",
          "value": "aaaaaaaa-bbbb-4ccc-8ddd-eeeeeeeeeeee"
        }
      ]
    }
  }
}
```

如果标题或其他字段为必填字段，不要将此正文单独减少到分数条目。 提供的替换数组中省略的可选答案不会自动保留。

### 示例B：仅替换附件

**方法/路径：** `PUT https://learningmanager.adobe.com/primeapi/v2/externalLearnings/86001`。

**所需权限：** `learner:write`；设置/上传读取需要`learner:read`。

**先决条件：**&#x200B;自己的挂起目标和受支持的已完成S3上传；附件接受新URL。 未提供应答数组，因此现有应答保持不变。

**替换：**&#x200B;来自创建/列表的路径ID和包含实际上传的S3 URL的虚拟URL。

```http
PUT https://learningmanager.adobe.com/primeapi/v2/externalLearnings/86001
Authorization: Bearer <access-token>
Accept: application/vnd.api+json;charset=UTF-8
Content-Type: application/vnd.api+json;charset=UTF-8
```

粘贴就绪JSON正文：

```json
{
  "data": {
    "type": "externalLearning",
    "attributes": {
      "submissionUrl": "https://example-upload-bucket.s3.us-east-1.amazonaws.com/external-learning/88888888-9999-4aaa-8bbb-cccccccccccc/workshop-updated.pdf"
    }
  }
}
```

示例URL不是实际上传。 请勿通过编辑CDN URL或重新发送其他返回的CDN URL来更改附件：识别的CDN输入将被忽略以便替换。 URL为Null、缺失或空时也不会清除附件。

### 响应和确认

例如A，说明性&#x200B;**200 OK**&#x200B;资源是：

```json
{
  "data": {
    "id": "86001",
    "type": "externalLearning",
    "attributes": {
      "title": "Project facilitation workshop - completed",
      "creationSource": "LEARNER",
      "status": "PENDING",
      "createdAt": "2026-05-18T14:20:00.000Z",
      "modifiedAt": "2026-05-18T14:30:00.000Z",
      "fields": [
        {
          "id": "title",
          "type": "TEXT",
          "value": "Project facilitation workshop - completed"
        },
        {
          "id": "duration",
          "type": "JSON_OBJECT",
          "value": {
            "timeSpan": 6,
            "period": "HOURS"
          }
        },
        {
          "id": "date",
          "type": "JSON_OBJECT",
          "value": {
            "start_date": "2026-05-15T09:00:00Z",
            "end_date": "2026-05-15T15:00:00Z"
          }
        },
        {
          "id": "score",
          "type": "JSON_OBJECT",
          "value": {
            "max_score": 100,
            "achieved_score": 92
          }
        },
        {
          "id": "11111111-2222-4333-8444-555555555555",
          "type": "DROPDOWN",
          "value": "aaaaaaaa-bbbb-4ccc-8ddd-eeeeeeeeeeee"
        }
      ]
    }
  }
}
```

1. 确认`data.id`是预期的路径目标和`data.type=externalLearning`。
2. 将返回的应答数组与您想要的完全替换进行比较。 通过其`title`答案及其只读标题投影检查标题。
3. 对于附件替换，检查返回的`submissionUrl`和允许的证据显示/下载工作流。 可以是内容交付URL，而不是提交的S3 URL。
4. 需要确认时，使用相同的学习者上下文阅读`GET /externalLearnings/{id}`。 不要只将空更新或更改的`modifiedAt`视为忽略的属性已更改的证明。
5. 在重试不确定的写操作之前，请检查记录。 不要将重复的PUT请求用作状态刷新机制；请使用GET。

### 分页、排序、包含和错误

响应是一个资源，没有分页、排序或包含。 不支持管理员更新和管理员包含。

| 条件 | HTTP/公共详细信息 | 恢复 |
| --- | --- | --- |
| 启用功能时缺少数字目标 | 404; `ERROR_NOT_FOUND` | 重新发现自己的目标ID和帐户上下文 |
| 其他所有者 | 403; `ERROR_NO_PERMISSION` | 使用正确的学习者上下文；请勿添加用户ID查询 |
| 已批准/已拒绝 | 409; `ERROR_UPDATE_CONFLICT` | 读取状态并使用审阅/新提交工作流，而不是再次尝试编辑 |
| 没有符合条件的待处理目标的禁用功能 | 403; `ERROR_NO_PERMISSION` | 管理员检查已启用状态；开发人员确认实际目标 |
| 应答数组不完整/无效 | 400; `ERROR_BAD_REQUEST` | 刷新设置并发送完整的预期替换内容 |
| 不允许的新URL/URL无效 | 400; `ERROR_BAD_REQUEST` | 检查附件并完成S3上传 |
| 只读值或格式错误的正文 | 400；有效负载标题/详细信息 | 更正JSON；不要复制完整的GET资源 |
| 角色/访问权限错误 | 401；授权错误 | 检查学习者上下文和授权 |
| 内部/回读失败 | 错误详细信息 | 重复更改之前的Inspect状态 |

验证可以首先报告以前失败的先决条件；具有不可用目标的禁用帐户请求不能保证达到与启用的帐户请求相同的未找到检查。 使用[排除错误](#troubleshoot-errors)中的有序步骤。

## 排除错误

首先阅读&#x200B;**HTTP状态**，然后阅读可用的`code`、`errorId`、`title`和`source.info`。 不要为此系列假定单个`meta.error`结构。 并非每个错误都同时包含代码和errorId。

缩写的冲突响应可能如下所示：

```json
{
  "errorId": "ERROR_UPDATE_CONFLICT",
  "title": "An internal error occurred",
  "source": {
    "info": "Submission cannot be updated as it is already APPROVED"
  }
}
```

特定的errorId和信息可能比常规标题更有用。 下表按顺序&#x200B;**列出了故障排除步骤**。 将消息占位符（如`<fieldId>`、`<type>`和`<submissionId>`）替换为实际响应中报告的值。

**UI所有权：**&#x200B;集成管理员拥有&#x200B;**应用程序**&#x200B;中的应用程序权限和授权设置。 管理员拥有帐户外部学习字段配置。 经理/指定的审阅人负责审阅决定。 作者不会通过更改课程设置来修复令牌格式、字段应答JSON、所有权或审阅锁定。 在不应用UI更改的情况下，开发人员会更正请求；不要发明配置解决方法。

### 身份验证和角色错误

| 响应或条件 | 有序故障排除步骤 |
| --- | --- |
| 401； `Unauthorized Access`、错误的有效角色或令牌访问失败 | &#x200B;1. **开发人员：**&#x200B;检查区域主机和持有者授权；使用登录学习者的令牌，而不是管理上下文。<br>2。 **集成管理员：**&#x200B;查看应用程序中的应用程序学习者读/写授权以及授权帐户/用户上下文。 必须通过OAuth而不是作者/管理员功能设置更正格式错误或过期的令牌。<br>3。 **开发人员：**&#x200B;使用更正后的学习者授权重试所需的读取或写入；不要将API引用选择器更改为授权修复。 |

对于无效令牌，请使用受支持的OAuth续订/重新授权工作流程。 切勿将客户机密或刷新令牌发送到公共学习者界面，也不要将其包含在支持示例中。

### 请求主体、参数和响应字段

| 公共职务或条件 | 有序故障排除步骤 |
| --- | --- |
| 400; `Data object missing` | &#x200B;1. **开发人员：**&#x200B;将顶级`data`对象和精确的`type=externalLearning`添加到JSON正文。<br>2。 **开发人员：**&#x200B;请比较完整的POST/PUT示例。 没有管理员或作者UI设置可以修复信封。<br>3. **开发人员：**&#x200B;在测试帐户中重新发送更正的正文并检查返回的资源。 |
| 400； `Field Missing`，正在创建`source.info=fields` | &#x200B;1. **开发人员：**&#x200B;提供一个非null `data.attributes.fields`数组。<br>2。 **管理员和开发人员：**&#x200B;审阅已启用的必填字段定义；数组还必须满足这些帐户要求。 请勿删除强制设置来补偿丢失的JSON成员。<br>3。 **开发人员：**&#x200B;发送完整的创建正文并确认201响应中的答案。 |
| 400; `Field Unexpected` | &#x200B;1. **开发人员：**&#x200B;删除已知的仅响应更改，如状态、时间戳、`attributes.title`或审阅者关系；只有字段和submissionUrl是写入属性。<br>2。 **开发人员：**&#x200B;使用写入示例，而不是复制的GET资源。 没有管理员/作者UI权限可在此处写入这些成员。<br>3。 **开发人员：**&#x200B;重试，并确认预期的支持更改。 |
| 400; `Field Type incorrect` | &#x200B;1. **开发人员：**&#x200B;检查命名属性的JSON类型；字段是数组，submissionUrl是字符串。<br>2。 **管理员和开发人员：**&#x200B;对于应答值，请比较帐户的字段定义；没有UI更改可修复数组/字符串封套不匹配。<br>3。 **开发人员：**&#x200B;发送正确类型的值并检查生成的字段数组。 |
| 400； `Allowed fields`或无效的正文/属性格式标题 | &#x200B;1. **开发人员：**&#x200B;还原完整的数据/类型/属性形状，并仅使用允许的写入属性。<br>2。 **开发人员：**&#x200B;不仅检查引用的响应模型，还要检查有效的JSON和实际正文。 管理员/作者UI更改不适用于格式错误的JSON。<br>3. **开发人员：**&#x200B;使用实际POST值重新发送相应的PUT或帐户示例。 |
| 400; `Incorrect field key` | &#x200B;1. **开发人员：**&#x200B;将`fields[externalLearning]`或`fields[externalLearningSettings]`用于实际的响应类型。<br>2。 **开发人员：**&#x200B;更正查询密钥；这不是在管理UI中更改帐户字段定义的请求。<br>3。 **开发人员：**&#x200B;先在不选择字段的情况下重试，然后添加更正后的选择。 |
| 400； `Incorrect field value`用于响应选择 | &#x200B;1. **开发人员：**&#x200B;使用完全相同的资源属性/关系名称，如title、status或reviewerUserId。<br>2。 **开发人员：**&#x200B;从自定义应答ID中选择单独的响应；管理员/作者字段配置不是修复拼写错误的响应字段查询的方法。<br>3。 **开发人员：**&#x200B;重试干净的调用，然后更正查询。 |
| 400；负/非整数分页或常规数字输入错误 | &#x200B;1. **开发人员：**&#x200B;使用整数；偏移必须为非负数，限制应为正数。<br>2。 **开发人员：**&#x200B;删除不支持的查询密钥。 管理员/作者UI更改未修复数字查询语法。<br>3。 **开发人员：**&#x200B;重试偏移量0/限制为10，然后正常前进。 |
| 400； `Page limit exceeded`，因为限制太大 | &#x200B;1. **开发人员：**&#x200B;使用100或更少（不含包含）；删除不支持的包含。 非空包含查询的上限为10.<br>2。 **开发人员：**&#x200B;更正页面大小，而不是更改帐户或作者设置。<br>3。 **开发人员：**&#x200B;使用有效的正限制重新开始页面序列。 |
| 400； `Page limit exceeded`的偏移量为5000或更大 | &#x200B;1. **开发人员：**&#x200B;在天花板前停止；不要跟踪它之外的下一个链接。<br>2。 **开发人员：**&#x200B;请勿引入ID批处理或光标来绕过限制。 此终结点不包含管理员/作者UI覆盖。<br>3。 **开发人员：**&#x200B;使用重复/重复链接保护机制从第一页重新启动稍后扫描。 |
| 400; `Unsupported Media Types` | &#x200B;1. **开发人员：**&#x200B;发送“JSON API接受”标头，以及本指南中显示的“JSON Content-Type”以进行POST/PUT。<br>2。 **开发人员：**&#x200B;检查实际的请求标头和正文。 无管理员/作者UI设置更改格式错误的媒体请求。<br>3。 **开发人员：**&#x200B;请用更正的标头重试支持的方法/路径。 |
| 400; `Method Not Supported` | &#x200B;1. **开发人员：**&#x200B;在终结点PATCH中使用方法；提交更新PUT，而不是Matrix。<br>2。 **开发人员：**&#x200B;请勿在这些路径下添加审阅、删除或设置写入方法。 UI中的角色更改不会创建缺少的公共操作。<br>3。 **开发人员：**&#x200B;重试支持的请求。 |

也可以忽略未知属性，而不是拒绝未知属性。 成功的响应不是无文档字段发生更改的证据；请阅读支持的结果字段。

### 目标、所有权、审查状态和可用性

| 响应和消息 | 有序故障排除步骤 |
| --- | --- |
| GET详细信息： 400； `code=OBJECT_DOESNT_EXIST`，标题`Object doesn't exist` | &#x200B;1. **开发人员：**&#x200B;从POST或学习者列表中获取自己的提交ID；不要猜测ID或使用其他学习者ID。<br>2 **管理员/学习者：**&#x200B;确认预期帐户和学习者上下文。 管理员UI访问不会覆盖此仅学习者API的可见性。<br>3。 **开发人员：**&#x200B;在同一授权学习者下重试详细信息；无需创建数据即可处理不可用的记录。 |
| PUT： 404； `ERROR_NOT_FOUND`；ID为“”的外部学习提交<submissionId>&#39;未找到 | &#x200B;1. **开发人员：**&#x200B;从学习者列表中重新发现数字提交ID并检查区域/帐户上下文。<br>2。 **管理员/学习者：**&#x200B;确认预期的学习者和记录；不要将管理令牌视为备用目标阅读器。<br>3。 **开发人员：**&#x200B;仅更新现有自己的待处理记录。 在禁用该功能时，早期的可用性检查可能会产生不同的故障。 |
| PUT： 403； `ERROR_NO_PERMISSION`；提交不属于指定的用户 | &#x200B;1. **开发人员：**&#x200B;停止跨所有者请求并确认正在使用哪个学习者的令牌。<br>2。 **管理员/集成管理员：**&#x200B;查看预期的用户/帐户授权；作者设置或管理上下文API授权均未在此处授权其他学习者的提交编辑。<br>3。 **开发人员：**&#x200B;使用授权自己的记录工作流，而不是添加的用户ID查询。 |
| PUT： 409； `ERROR_UPDATE_CONFLICT`；无法更新提交内容，因为它已被批准或拒绝 | &#x200B;1. **开发人员：**&#x200B;读取同一编辑的当前状态并停止重试。<br>2。 **经理/指定的审阅人：**&#x200B;检查记录的审阅决定。 没有管理员/作者权限切换可使已关闭的记录通过此PUT进行编辑。<br>3。 **学习者：**&#x200B;如果需要新学习记录且启用了帐户创建，请使用适当的新提交工作流程；不要覆盖审阅状态。 |
| 创建或不符合条件的更新： 403； `ERROR_NO_PERMISSION`；此帐户未启用外部学习功能 | &#x200B;1. **开发人员：**&#x200B;读取设置并读取/标识要更新的自身记录。<br>2。 **管理员：**&#x200B;查看外部学习启用状态和预期帐户。 集成授予或作者课程设置不会启用禁用功能。<br>3. **开发人员：**&#x200B;仅在启用时创建；现有自己的待处理记录有资格进行更新，但这不是常规的所有权、审阅状态或字段检查。 |

### 字段定义和普通值

这些业务字段失败使用&#x200B;**400**、`errorId=ERROR_BAD_REQUEST`和`source.info`中的详细消息。

| 消息 | 有序故障排除步骤 |
| --- | --- |
| 缺少必填字段： <fieldIds> | &#x200B;1. **开发人员：**&#x200B;读取设置并包括每个报告的已启用强制非附件字段。<br>2。 **管理员：**&#x200B;查看强制/启用的字段配置。 在PUT时，确认预期的替换项包含所需的答案，而不仅仅是已更改的条目。<br>3。 **开发人员：**&#x200B;重新发送完整的预期字段数组，并检查返回的答案。 |
| ID为“ ”的字段<fieldId>未在帐户设置中定义&#39; | &#x200B;1. **开发人员：**&#x200B;将猜测的/过期的ID替换为coreFields/customFields中返回的ID。<br>2。 **管理员：**&#x200B;查看帐户配置的字段定义；不要在请求中创建UUID。<br>3。 **开发人员：**&#x200B;使用完全相同的当前ID和正确的值形状重试。 |
| 字段&#39;<fieldId>&#39;未启用 | &#x200B;1. **开发人员：**&#x200B;从请求中删除已禁用的答案，除非预期的帐户配置发生更改。<br>2。 **管理员：**&#x200B;查看该字段的启用状态；启用必须是深思熟虑的策略决定，而不是格式设置解决方法。<br>3。 **开发人员：**&#x200B;刷新设置并重新发送相应的完整数组。 |
| 字段&#39;<fieldId>&#39;类型不匹配：应为&#39;<type>&#39; | &#x200B;1. **开发人员：**&#x200B;使用返回的定义的类型或省略应答类型；请保持正确键入的值。<br>2。 **管理员：**&#x200B;查看配置的字段类型和预期的表单控件。 作者不会通过发布课程内容来更改此设置。<br>3。 **开发人员：**&#x200B;使用正确的定义/值重试；系统分数/日期/持续时间仍需要其对象形状。 |
| 字段&#39;<fieldId>”的值无效 | &#x200B;1. **开发人员/学习者：**&#x200B;提供一个有效值；强制回答不能为null，`TEXT`回答不能包含[允许的字段值](#allowed-field-values).<br>2中列出的拒绝序列。 **管理员：**&#x200B;查看定义的类型、启用状态和强制状态。 请勿通过不相关的UI设置覆盖权限或内容检查。<br>3。 **开发人员：**&#x200B;发送更正后的值，并在响应中确认。 |
| 字段&#39;<fieldId>”值必须是整数范围内的数字 | &#x200B;1. **开发人员：**&#x200B;在整数范围内发送整数兼容的标量，而不是发送无法分析的对象或分数/字符串形式的值。<br>2。 **管理员：**&#x200B;确认预期的定义是标量NUMBER，而不是结构化分数字段。<br>3。 **开发人员：**&#x200B;用更正的数值答案重试。 |
| 字段&#39;<fieldId>&#39;值必须是布尔值(true/false) | &#x200B;1. **开发人员：**&#x200B;发送JSON为true或false；不要使用yes/no或1/0。<br>2。 **管理员：**&#x200B;确认该字段为CHECKBOX并且集成使用了正确的控件。<br>3. **开发人员：**&#x200B;重试并检查布尔值。 |
| 字段&#39;<fieldId>”值不是有效选项 | &#x200B;1. **开发人员：**&#x200B;从该字段的选项发送当前的option_id，而不是发送显示标签。<br>2。 **管理员：**&#x200B;查看配置的下拉菜单及其选项ID；开发人员在选项更改后刷新设置。<br>3。 **开发人员：**&#x200B;使用所选字段自己的选项ID重试。 |
| 字段&#39;<fieldId>&#39;值必须是有效的ISO 8601 UTC时间戳 | &#x200B;1. **开发人员：**&#x200B;发送带有Z的有效UTC ISO 8601时间戳；详细消息包括示例时间戳。<br>2。 **管理员：**&#x200B;确认预期的标量TIMESTAMP定义。 对于系统日期字段，开发人员改用日期对象。 无UI更改将修复无效的时间戳字符串。<br>3。 **开发人员：**&#x200B;重试正确形状的值，然后将其读回。 |
| 字段&#39;<fieldId>&#39;的类型不受支持 | &#x200B;1. **开发人员：**&#x200B;使用支持的定义/值组合；JSON_OBJECT用于结构化系统字段，而不是任意自定义对象。<br>2。 **管理员：**&#x200B;查看字段的配置类型；不要重新解释客户端中禁用或不兼容的定义。<br>3。 **开发人员：**&#x200B;刷新设置并提交支持的答案形状。 |

### 分数、日期和持续时间失败

这些失败也会使用&#x200B;**400 ERROR_BAD_REQUEST**。 空的可选结构化答案不会创建默认学习值。

| 消息或条件 | 有序故障排除步骤 |
| --- | --- |
| score字段必须包含数字max_score和achided_score | &#x200B;1. **开发人员：**&#x200B;发送带有两个填充键的score对象；如果答案为可选且未知，则将其省略。<br>2。 **管理员：**&#x200B;查看分数是否启用和必填。 没有作者分级设置会填充外部学习分数。<br>3。 **开发人员：**&#x200B;重试完整分数并确认其存储值。 |
| score字段max_score和achieve_score必须是整数 | &#x200B;1. **开发人员：**&#x200B;使用整数值，而不是分数字或非数字字符串。<br>2。 **管理员：**&#x200B;确认结构化分数定义；无UI设置将修复数字JSON。<br>3。 **开发人员：**&#x200B;使用有效整数重试。 |
| max_score不能为负数 | &#x200B;1. **开发人员/学习者：**&#x200B;将最大分数更正为非负数整数，并确保学习数据准确无误。<br>2。 **管理员：**&#x200B;查看分数字段要求，而不是不相关的课程等级。<br>3。 **开发人员：**&#x200B;发送更正后的分数；同时在集成中保持已实现的分数非负数。 |
| achieded_score不能超过max_score | &#x200B;1. **开发人员/学习者：**&#x200B;根据实际结果更正已习得或最大分数。<br>2。 **管理员：**&#x200B;查看分数定义；权限更改不是数字修复。<br>3。 **开发人员：**&#x200B;重试并检查两个分数值。 |
| 日期字段值必须是至少提供了start_date或end_date之一的JSON对象 | &#x200B;1. **开发人员：**&#x200B;使用本指南中显示的日期对象，并在需要/填充时包括有效的start_date或end_date；完整的错误文本还包括对象示例。<br>2。 **管理员：**&#x200B;审阅日期已启用/强制配置。 没有作者模块设置提供此值。<br>3。 **开发人员：**&#x200B;重试形状正确的日期条目。 |
| 字段“start_date”或“end_date”值必须是有效的ISO 8601 UTC时间戳 | &#x200B;1. **开发人员：**&#x200B;更正日期对象内的命名时间戳字符串。<br>2。 **管理员：**&#x200B;确认日期字段要求；没有UI更改会使无效的时间戳字符串有效。<br>3。 **开发人员：**&#x200B;重试有效的UTC值并确认字段[].value下的日期导航。 |
| start_date必须早于或等于end_date | &#x200B;1. **开发人员/学习者：**&#x200B;更正时间顺序以反映实际学习体验。<br>2。 **管理员：**&#x200B;查看日期定义；对于反转的日期，没有作者/权限覆盖。<br>3。 **开发人员：**&#x200B;重试并检查返回的两个日期。 |
| start_date不得早于1900-01-01T00:00:00Z | &#x200B;1. **开发人员/学习者：**&#x200B;将无效的历史值更正为准确的支持开始日期。<br>2。 **管理员：**&#x200B;查看日期要求；不要仅为了绕过验证而伪造日期。<br>3。 **开发人员：**&#x200B;发送更正后的支持值。 |
| duration字段值必须是同时提供timeSpan和期间的JSON对象 | &#x200B;1. **开发人员：**&#x200B;提供完整的持续时间对象；完整的消息包括一个timeSpan/period示例。<br>2。 **管理员：**&#x200B;已启用审阅持续时间/强制配置。 没有作者课程持续时间设置填充此外部答案。<br>3. **开发人员：**&#x200B;使用这两个值重试，并检查结果。 |
| duration timeSpan必须是正整数 | &#x200B;1. **开发人员/学习者：**&#x200B;提供准确的正整数持续时间；请勿使用零、负值或小数值。<br>2。 **管理员：**&#x200B;确认预期的持续时间定义；无UI设置会修复无效的数字。<br>3。 **开发人员：**&#x200B;重试并读取持续时间值。 |
| 持续时间必须是分钟、小时、天、周、月、年之一（区分大小写） | &#x200B;1. **开发人员：**&#x200B;请使用这些精确的大写值之一。<br>2。 **开发人员：**&#x200B;正确的请求格式；字母大小写不需要管理员/作者UI更改。<br>3。 **开发人员：**&#x200B;重试完整的持续时间对象。 |

### 附件失败

这些失败使用&#x200B;**400 ERROR_BAD_REQUEST**，除非其他先决条件以前失败。

| 消息或条件 | 有序故障排除步骤 |
| --- | --- |
| submissionUrl为必填 | &#x200B;1. **开发人员：**&#x200B;完成支持的上传，并在创建时包括实际的S3 URL。<br>2。 **管理员：**&#x200B;审阅附件已启用/强制配置。 仅在有意的情况下更改策略，不要跳过所需的证据。<br>3. **开发人员：**&#x200B;重试完整的创建正文并检查返回的附件URL。 |
| 禁用附件字段时，不接受submissionUrl | &#x200B;1. **开发人员：**&#x200B;在不允许附件时，从请求中删除新URL。<br>2。 **管理员：**&#x200B;查看预期附件已启用状态。 授权或作者设置不会绕过它。<br>3. **开发人员：**&#x200B;刷新设置并重新发送相应的请求。 |
| submissionUrl必须是有效的S3 URL | &#x200B;1. **开发人员：**&#x200B;使用已完成的受支持S3 HTTPS上传URL，而不是本地路径、任意站点或CDN示例URL。<br>2。 **集成管理员/开发人员：**&#x200B;检查学习者对支持上载信息/签名调用的读取权限；管理员检查是否接受附件。 无UI设置修复格式错误的URL。<br>3。 **开发人员：**&#x200B;使用实际上载的文件URL重试，并确认结果。 |
| 字段&#39;<fieldId>必须以submissionUrl的形式提供FILE_UPLOAD类型的&#39;，而不是在字段中 | &#x200B;1. **开发人员：**&#x200B;将附件处理移动到attributes.submissionUrl并删除FILE_UPLOAD答案。<br>2。 **管理员：**&#x200B;查看附件配置；不要更改值类型以假装文件内容为文本。<br>3。 **开发人员：**&#x200B;发送形状正确的正文。 |
| 无法从S3下载提交，或无法将提交上传到CDN | &#x200B;1. **开发人员：**&#x200B;检查实际支持的上载是否存在并且URL是否完整；从诊断示例中删除机密。<br>2。 **集成管理员/开发人员：**&#x200B;检查上载工作流的授权；管理员确认附件配置。 传输/服务失败未通过作者课程设置修复。<br>3。 **开发人员：**&#x200B;在重试创建之前Inspect现有提交；升级持久传输失败，请求详细信息已标记密文。 |

可以忽略PUT上已识别的现有CDN URL，而不会出现错误。 从返回的存储的URL确认附件替换，而不是仅从成功状态确认。

### 内部故障和不确定结果

1. **开发人员：** Inspect状态、errorId/code、title和source.info已标记密文。 某些内部或资源返回失败使用400和&#x200B;**发生了内部错误**；不要认为每400个都是JSON格式错误。
2. **开发人员：**&#x200B;阅读学习者的列表/详细信息，以确定在重复变异之前是否发生了预期的更改。 保持目标ID和预期值可用。
3. **集成管理员：**&#x200B;确认应用程序授权仍然有效。 **管理员：**&#x200B;确认预期的帐户和配置。 角色和作者都不应更改不相关的设置来隐藏服务失败。
4. **开发人员/支持：**&#x200B;当故障为暂时性时，重试具有限制延迟的适当读取。 升级具有方法/路径、HTTP状态、相关错误字段和已标记密文的配置/ID的永久性错误。 请勿包含令牌、机密、签名值、敏感证据URL或内部诊断。

## 重要使用说明

- **未批准Pending。** POST创建待定记录。 无论创建成功还是上传证书，均不意味着审阅已完成。
- **此处仅公开学习者自己的记录。** 此系列中没有受支持的用户ID筛选器或管理列表/创建/更新路由。
- **PUT不是完全资源替换。** 省略的写属性保持不变，而提供的字段数组将替换存储的应答数组。 省略了数组中的可选答案，不会自动合并回来。
- **此处没有删除/清除操作。** Null、missing或empty submissionUrl不会删除附件；返回的CDN URL不是新的附件输入。
- **只读字段保持只读状态。** 将标题作为字段答案发送，而不是attributes.title。 状态、创建源、时间戳和审阅者信息无法通过这些写入进行编辑。
- **路径ID控制PUT。** 正文ID不是身份相等、防止复制或并发检查。 省略。
- **功能禁用不会关闭现有挂起记录。** 拥有的待处理提交仍可进行更新。 禁用后，这些编辑的核心字段验证将遵循默认的核心定义，而不是假定存储的核心覆盖保持活动状态；如果字段验证与显示的存储配置不同，请与管理员核对所需的核心答案。
- **未填充任何人工值。** 省略分数、持续时间或学习日期不会成为默认的学习成绩或完成日期。 服务器创建/修改的时间戳与提交的学习日期是分开的。
- **缺勤不是不存在证明。** 可忽略空属性和审阅人链接；用户生命周期更改可删除标识审阅信息，而不会擦除审阅状态。
- **分页不是更改源。** 修改的记录可以在偏移页之间移动；此处没有支持的游标、修改后的查询、持久的检查点或删除流。
- **无法保证存在下一个链接。** 这可能导致空白页或超出偏移上限。 可靠的页面遍历需要正限制、原点检查和重复链接保护。
- **不依赖于忽略的输入。** 未知属性和不受支持的查询键不是添加功能的方法。 不受支持的包含影响列表限制，而ID可能会影响下一个链接生成，而无需选择受支持的批。
- **这些提交是单独的学习记录。** 请勿假定此系列会为学习者注册培训、更新课程进度或颁发ALM奖等副作用。

## 构建常见工作流程

### 构建配置驱动型提交表单

1. 获取学习者对预期工作流程的读/写授权。
2. 阅读GET/externalLearningSettings。 创建产品之前检查已启用状态；禁用新提交时，仍然可以显示现有自己的记录。
3. 使用返回的标签、值类型、顺序和必填值显示启用的核心/自定义字段。 对布尔值使用复选框，对下拉值使用实际选项ID。
4. 将附件输入与普通答案分开。 确定附件字段是接受还是需要上传。
5. 保留表单响应中的字段ID和选项ID。 在配置更改后发送过期表单之前刷新定义。
6. 仅提交允许的属性并显示返回的提交ID/状态。 不要将表单设置为发送只读审阅或时间戳字段。

### 提交包含证据的学习内容

1. 确认学习和证据属于经过身份验证的学习者。
2. 使用学习者读取权限读取当前字段/附件要求。
3. 使用其上传信息和签名要求完成支持的上传。 保持上载凭据和敏感URL的私密性。
4. 使用实际的S3 URL和完整的所需应答数组发送POST/externalLearnings。
5. Handle 201 Created and keep data.id. 显示返回的待处理状态和可用的已存储附件信息。
6. 稍后阅读记录以了解审阅状态。 不要仅从电子邮件、文件上传或HTTP成功获得批准。

### 修改待处理的提交

1. 从创建或学习者列表中发现自己的提交ID。
2. 在编辑之前，请阅读其当前详细信息并确认待处理状态。 当学习者表单打开时，审阅者可以更改状态。
3. 刷新设置。 构建完整的预期答案阵列，保留应保留的可选答案。
4. 使用该阵列发送PUT、替换证据时发送支持的新的S3 URL，或同时发送两者。 省略应保持不变的属性。
5. 将返回的记录与预期值进行比较。 通过读取当前审阅状态而不是重试相同编辑来处理409。
6. 对于已批准/被拒绝的记录，请使用适当的新提交/审阅工作流程；这些API不会重新打开该记录。

### 刷新学习者的提交历史记录

1. 在扫描过程中，以正限制和相同的学习者/帐户上下文从偏移量0开始GET/externalLearnings。
2. 处理每个数据成员并使用类型和ID比较记录。 将modifiedAt视为返回的信息，不是受支持的modified-since筛选器。
3. 仅在已批准的地区来源以及低于5000的偏移量上跟踪推进后续链接。 在空结果或缺少后续时停止。
4. 在学习者的历史记录发生更改时，防止出现重复记录、移动的记录和重复的链接。
5. 稍后从第一页开始刷新。 不要将偏移或发明的光标保存为持久的同步位置。

## 准备启动

| 检查 | 所有者 | 确认 |
| --- | --- | --- |
| 区域帐户和学习者上下文 | 集成管理员/开发人员 | 授权和请求会使用所分配的主机和预期的学习者 |
| 所需的OAuth授权 | 集成管理员 | 读取使用学习者:read；写入使用学习者:write；组合的工作流具有两者 |
| 帐户和字段配置 | 管理员/开发人员 | 已读设置提供当前已启用/强制的字段和实际字段/选项ID |
| 书写正文形状 | 开发人员 | 数据/类型/属性封套；仅字段/submissionUrl；未复制只读值或正文ID |
| 学习值准确性 | 学习者/开发人员 | 有效的日期/持续时间/分数和真实的学习信息；无虚构的默认值 |
| 证据流 | 开发人员/管理员 | 实际完成的支持上传URL和相应的附件配置 |
| 创建/更新结果 | 开发人员 | 处理201(POST)、200(PUT)，并确认实际ID/字段/状态 |
| 所有权和审阅锁定 | 开发人员/审阅者 | 未经许可，处理交叉所有者和批准/拒绝的编辑 |
| 分页并包括 | 开发人员 | 正限制、偏移上限、空/重复链接处理；没有不支持的包含/过滤器/ID/光标键 |
| 隐私和恢复 | 开发人员/集成管理员 | 日志/示例中没有机密或敏感证据URL；重试前检查不确定写入 |

使用测试帐户可以执行代表创建、挂起更新、字段验证、附件处理和审阅状态行为。 准备密文的支持记录，其中包含方法/路径、HTTP状态、相关的公共错误字段以及预期操作。 将申请行为的证明与不记名令牌和个人证据分开保管。

## 常见问题解答

**管理员令牌是否可以读取所有外部学习提交内容？**
数字 该系列中的所有五个操作均仅限学习者使用，且与经过身份验证的学习者的帐户/提交内容有关。 管理设置和审核责任独立于这些公共端点。

**外部学习是否与外部注册配置文件相同？**
数字 此系列记录外部学习提交内容。 它不会创建外部用户注册个人资料或执行注册工作流。

**当参考面板列出200个时，为什么创建return 201？**
为POST/externalLearnings使用返回的externalLearning资源处理&#x200B;**201 Created**。 保留data.id并确认该资源的状态/回答。

**是否存在PATCH操作？**
数字 更新使用PUT/externalLearnings/{id}。 省略的属性会被保留；提供的字段数组将替换存储的答案。

**是否只能发送字段数组中更改的分数？**
仅当该数组也是完整的预期存储应答集且满足启用的必填字段时。 替换数组不会将未更改的答案合并回上一个记录。

**是否可以更改attributes.title、status或reviewerComment？**
数字 更改字段内的标题答案。 审阅状态/注释、创建源和时间戳在这些突变中均为只读。

**是否可以编辑被拒绝的提交或重新打开已批准的提交？**
而不是使用此PUT。 批准和拒绝的提交被锁定以供学习者编辑。 当需要新记录时，使用适当的新提交/审阅工作流程。

**启用为false时，为什么挂起的更新仍然有效？**
现有自己的待定记录具有更新资格例外。 新创建仍被阻止，所有权、字段验证和审阅状态限制仍然适用。

**我应该发送CDN URL还是S3 URL？**
对于有证据的创建，请使用实际受支持的S3上传URL。 要在PUT上替换附件，请使用新的受支持S3 URL。 在PUT上识别返回的CDN URL不会替换存储的附件；为此，将忽略该附件。

**如何删除附件？**
此处没有支持的附件删除操作。 缺少、null或空submissionUrl不会清除它。

**在哪里可以获取自定义字段和下拉选项ID？**
阅读GET/externalLearningSettings。 字段ID位于coreFields/customFields中；下拉菜单的选项ID位于options[].option_id中。 标签和客户端生成的UUID不可替代。

**我是否可以使用include=reviewerUserId或更深的审阅者路径？**
数字 这五个操作没有受支持的include路径。 读取可用的审阅者链接并使用单独授权的GET/users/{id}；匹配类型和ID并尊重用户可见性。

**审核者不在是否意味着记录从未被审核？**
不一定。 可以忽略链接和其他可空值，包括在用户生命周期更改之后。 使用可用状态和查看时间戳，而不是发明身份。

**能否保存光标或偏移以备下次同步？**
此处不存在支持的光标，并且偏移页不是持久的检查点。 启动新的扫描，并使用正限制、偏移天花板和重复/重复链接防护措施。

**是否每400次都表示我的JSON格式不正确？**
数字 Inspect实际标题、代码/errorId和source.info。 一些内部或结果返回失败使用400，并且突变可能在其资源返回之前完成。 在重试POST之前检查状态。

## &#x200B;17. 其他资源

- [选择US、EU或APAC Swagger API引用](#test-in-the-swagger-api-reference)。
- [Adobe Learning Manager Developer Manual](https://experienceleague.adobe.com/zh-hans/docs/learning-manager/using/integration/developer-manual)。
- [Adobe Learning Manager用户指南](https://experienceleague.adobe.com/zh-hans/docs/learning-manager/using/user-guide)。

使用帐户所分配主机的区域参考。 选择“角色”会更改API视图，但不会更改应用程序权限。 将令牌和个人数据放在共享请求URL、卷曲和响应示例之外。
