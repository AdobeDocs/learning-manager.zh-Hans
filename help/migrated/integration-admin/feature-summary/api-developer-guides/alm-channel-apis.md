---
title: Adobe Learning Manager Channel API — 开发人员指南
description: 将精选视频、渠道订阅和学习者讨论导入应用程序。
product: Adobe Learning Manager
api_version: primeapi/v2
api_tag: channel
guide_version: v3
endpoint_count: 12
http_methods:
  - GET
  - POST
  - DELETE
source-git-commit: 84528e55d88f3f8f69b4aa1bfe46d792fb261a08
workflow-type: tm+mt
source-wordcount: '11693'
ht-degree: 2%
---

# Adobe Learning Manager渠道API

**区域请求URL：**&#x200B;本指南中的请求示例使用美国地区。 确认您帐户的区域，并使用相应的区域请求URL。 这些示例是在美国地区账户中测试的，没有在其他地区单独测试。

**适用于本指南中每个操作的响应和限制**

- **格式错误。** API错误响应包含HTTP状态、英文版`title`以及包含详细信息的`source.info`消息。 仅针对“对象不存在”错误返回`code`字段。 状态与`title`匹配。
- **意外失败。** 意外的服务器端失败返回标题为`Generic Error. Check your input.`的HTTP 400
- **访问令牌被拒绝。** 具有无效、过期或作用域不足访问令牌的请求在达到API之前被具有HTTP 401和标题`Execution Error`的授权服务拒绝。
- **请求过多。** API引用中显示的请求速率是信息标签。 强制执行率由Adobe Learning Manager配置，并且可能因帐户、应用程序或用户而异。 没有自身速率的操作可以为每个用户和HTTP方法共享一个请求预算。 超过该限制的请求被拒绝，HTTP 429和正文`{"message":"429 Too many requests"}`不遵循上述错误格式。 响应包括`Retry-After` （等待的秒数）、`x-rate-limit` （配置的速率）和`x-burst` （配置的突发）。 等待`Retry-After`，然后使用较低的并发性更慢地重试。

将您组织的精选视频内容导入您自己的学习者体验中。 使用频道API列出可用的频道和录制、管理登录学习者的订阅和点赞、显示讨论以及录制视频视图。

本指南涵盖12个渠道API操作。 全部为学习者操作。 管理员在Adobe Learning Manager界面中配置通道；管理员令牌不提供对这些端点的访问。

**开始之前：**&#x200B;注册您的应用程序，使其具有所需的学习者权限。 使用学习者数据之前，请将每个示例标识符替换为帐户中的值，并在测试帐户中测试订阅、评论、点赞以及查看跟踪。

[打开您的帐户区域的Swagger API引用](#test-in-the-swagger-api-reference)。

## 目录

1. [范围和资源图](#scope-and-resource-map)
2. [快速参考和角色列表](#quick-reference-and-role-matrix)
3. [管理员、作者和集成设置依赖项](#admin-author-and-integration-setup-dependencies)
4. [身份验证、区域、隐私和写入安全](#authentication-regions-privacy-and-write-safety)
5. [惯例、有效载荷系列、分页和限制](#conventions-payload-families-pagination-and-limits)
6. [资源字段和关系引用](#resource-field-and-relationship-reference)
7. [终结点1：GET/通道](#endpoint-1)
8. [端点2：GET/channels/listed](#endpoint-2)
9. [端点3：GET/channels/viewed](#endpoint-3)
10. [终结点4：GET/channels/{id}/comments](#endpoint-4)
11. [终结点5：POST/channels/{id}/comments](#endpoint-5)
12. [终结点6：GET/channels/{id}/postStats](#endpoint-6)
13. [终结点7： /channels/{id}/recordencesGET](#endpoint-7)
14. [终结点8：POST/channels/{id}/subscription](#endpoint-8)
15. [终结点9：DELETE/channels/{id}/subscription](#endpoint-9)
16. [终结点10：POST/channels/{id}/upvote](#endpoint-10)
17. [终结点11：DELETE/channels/{id}/upvote](#endpoint-11)
18. [终结点12：POST/channels/{id}/view](#endpoint-12)
19. [排除错误](#troubleshoot-errors)
20. [重要使用说明](#important-usage-notes)
21. [构建常见工作流程](#build-common-workflows)
22. [解决问题并准备启动](#resolve-issues-and-prepare-for-launch)
23. [常见问题解答](#faq)
24. [其他资源](#additional-resources)

有关干净调用、精确JSON密钥和连续相关资源读取，请参阅[读取相关信息，不包括](#read-related-information-without-include)。

## 范围和资源图

渠道可将基于视频的非正式学习内容从企业网页和Confluence Cloud页面导入Adobe Learning Manager。 这些API用于提供已登录学习者的浏览和参与体验。 它们不创建、编辑、同步、隐藏或删除通道定义。

| 资源或工作流 | 操作 | 您的应用程序收到的内容或更改的内容 |
| --- | --- | --- |
| 可用的渠道 | GET/渠道 | 频道元数据、订阅状态、活动计数和自动提供的录制资源 |
| 频道录制 | /channels/{id}/recordencesGET | 视频元数据和播放URL页面 |
| 学习者点赞 | GET/channels/listed；POST/DELETE/channels/{id}/upvote | 主叫方点赞的帖子ID；添加或删除主叫方的点赞 |
| 学习者查看次数 | /channels/viewedGET；POST/channels/{id}/view | 发布呼叫者的查看时间戳；提交查看事件 |
| 视频讨论 | GET/POST/channels/{id}/comments | 阅读首页注释或添加注释 |
| 视频统计 | /channels/{id}/postStatsGET | 点赞、查看和评论计数，以及呼叫者特定的点赞状态 |
| 渠道订阅 | POST/DELETE/channels/{id}/subscription | 订阅或取消订阅来电者 |

### 重要术语

- **频道：**&#x200B;管理员配置的视频集合。 其公共资源类型为`channel`。
- **录制：**&#x200B;视频的元数据，表示为`channelRecording`。 录制资源ID、源录制ID和社会帖子ID是不同的标识符。
- **讨论区和帖子：**&#x200B;与频道视频相关的讨论标识符。 在请求评论、统计数据、点赞或查看时，使用返回的讨论区和帖子进行该记录。
- **注释：**&#x200B;表示为`channelComment`的讨论项。 评论ID不是帖子ID。
- **订阅：**&#x200B;来电者选择关注某个频道。 这不是注册或渠道配置更改。
- **学习者上下文：**&#x200B;访问令牌的有效上下文。 在界面中保留管理员或作者角色并不会将管理令牌转变为学习者令牌。

## 快速参考和角色列表

以下所有路径都是相对于您帐户的区域主机，后跟`/primeapi/v2`。 名称和路径区分大小写。 OAuth范围是应用程序授权，而不是帐户角色。

| # | 操作 | 学习者范围 | 管理员的可用性 | 成功 | 请求正文 |
| --- | --- | --- | --- | --- | --- |
| 1 | GET/渠道 | 学习者:read | 不支持 | 200 | 无正文 |
| 2 | GET/channels/listed | 学习者:read | 不支持 | 200 | 无正文 |
| 3 | GET/channels/viewed | 学习者:read | 不支持 | 200 | 无正文 |
| 4 | /channels/{id}/commentsGET | 学习者:read | 不支持 | 200 | 无正文 |
| 5 | POST/channels/{id}/comments | 学习者:write | 不支持 | 201 | 包含顶级文本的平面JSON |
| 6 | /channels/{id}/postStatsGET | 学习者:read | 不支持 | 200 | 无正文 |
| 7 | /channels/{id}/recordencesGET | 学习者:read | 不支持 | 200 | 无正文 |
| 8 | POST/channels/{id}/subscription | 学习者:write | 不支持 | 200 | 无正文 |
| 9 | DELETE/channels/{id}/subscription | 学习者:write | 不支持 | 200 | 无正文 |
| 10 | POST/channels/{id}/upvote | 学习者:write | 不支持 | 200 | 无正文 |
| 11 | DELETE/channels/{id}/upvote | 学习者:write | 不支持 | 200 | 无正文 |
| 12 | POST/channels/{id}/view | 学习者:write | 不支持 | 200 | 无正文 |

API引用显示每个学习者操作&#x200B;**15个请求/分钟**&#x200B;的速率。 该值是信息标签，而不是强制限制（请参阅本指南顶部有关请求限制的注释）。 这些不受支持的管理员操作没有适用的管理员费率。

### 要牢记的访问规则

- 在六个GET操作中使用`learner:read`，在更改参与情况的六个操作中使用`learner:write`。 写入和确认工作流程也需要对其确认请求的读取权限。
- 订阅、点赞和已查看帖子列表指的是当前来电者。 没有目标`userId`参数允许这些操作用于其他学习者。
- 管理令牌不是学习者令牌的超集。 使用管理员界面进行渠道管理，并为这些API提供一个学习者上下文令牌。
- 通道路径ID不会替换视频的匹配`boardId`和`postId`。 从相同的声道/录制工作流程获取所有这三个参数。
- 此系列中没有PATCH操作。 仅注释创建接受JSON正文。

## 管理员、作者和集成设置依赖项

### 启用和准备频道

**管理员**&#x200B;拥有通道配置。

1. 在管理员界面中，选择&#x200B;**频道设置**&#x200B;并启用频道功能。
2. 在&#x200B;**频道**&#x200B;选项卡上，选择&#x200B;**添加频道**。 输入频道名称和描述，选择&#x200B;**网页**&#x200B;或&#x200B;**汇合页面**，然后输入源URL。
3. 对于Confluence云内容，请完成[创建通道](https://experienceleague.adobe.com/zh-hans/docs/learning-manager/using/admin/create-channels)中所述的源身份验证设置。 在API示例和共享日志中保留源身份验证详细信息。
4. 为预期频道设置&#x200B;**对学习者可见**。 单独配置&#x200B;**自动同步**；学习者可见性和自动同步是不同的设置。
5. 使用&#x200B;**立即测试**&#x200B;以确认配置的源可生成视频，然后创建或保存该频道。
6. 如果需要，请在&#x200B;**“显示高级设置”**&#x200B;下配置通道主题颜色、爬网频率和爬网深度。 UI支持的最大爬网深度为2；这是源爬网设置，不是API包含深度。
7. 打开适合测试学习者的学习者体验，并确认频道及其视频可用。

支持的源视频格式为MP4和WebM。 学习者通道导航取决于包含至少一个视频的可见通道。 如果没有填充的录制列表，API频道列表仍然可以包含活动频道。

### 配置到API的依赖关系映射

| 所有者/设置 | API影响 | 检查内容 |
| --- | --- | --- |
| 管理员：渠道功能 | 渠道体验的可用性 | 通道设置；确认已启用该功能 |
| 管理员：学习者可见 | 是否为学习者公开了频道 | 打开渠道并检查其可见性；以目标学习者身份检查 |
| 管理员：来源和测试（立即） | 录制元数据和播放URL | 确认源会生成预期的视频并保存更改 |
| 管理员：自动同步和爬网频率 | 源更改如何到达通道 | 独立于可见性检查同步设置 |
| 管理员：源内容 | 哪些视频仍然可用 | 当视频消失或没有播放URL时，使用Inspect作为源 |
| 集成管理员：应用程序注册 | 学习者读取/写入授权 | 应用程序；注册或检查应用程序及其选定的范围 |
| 学习者：订阅、点赞和讨论 | 特定于呼叫者的参与 | “全部打开频道”、“已订阅”或“已点赞”，以及视频讨论 |
| 作者：正式学习内容 | 单独的创作工作流程 | 渠道管理是一项管理员任务；作者权限并不授权这些API |

### UI与API边界

管理员界面支持创建、编辑、隐藏、禁用、删除和配置通道。 这12个API支持学习者访问和参与，不支持此类管理任务。

学习者界面提供&#x200B;**全部**、**已订阅**&#x200B;和&#x200B;**已点赞**&#x200B;选项卡、**查看全部**、**观看视频**&#x200B;以及视频的&#x200B;**开始讨论**&#x200B;部分。 可用于确认订阅（如）或与用于API请求的同一学习者发表评论。

渠道查看活动记录非正式的视频参与。 请勿将其解释为成绩、完成结果或正式学习出勤更新。

## 身份验证、区域、隐私和写入安全

注册应用程序并获取具有所需学习者授权的OAuth访问令牌。 使用分配给您帐户的主机处理授权和API请求。

### Swagger API参考中的测试

| 帐户区域 | Swagger API参考 | API主机 |
| --- | --- | --- |
| 美国 | [打开美国Swagger API引用](https://learningmanager.adobe.com/docs/primeapi/v2/) | https://learningmanager.adobe.com |
| 欧盟 | [打开EU Swagger API引用](https://learningmanagereu.adobe.com/docs/primeapi/v2/) | https://learningmanagereu.adobe.com |
| 亚太地区 | [打开APAC Swagger API引用](https://learningmanagerapac.adobe.com/docs/primeapi/v2/) | https://learningmanagerapac.adobe.com |
| 法国 | [打开France Swagger API引用](https://learningmanagerfr.adobe.com/docs/primeapi/v2/) | https://learningmanagerfr.adobe.com |

1. 打开您帐户所在地区的参考。 在&#x200B;**选择角色**&#x200B;中，为渠道操作选择&#x200B;**学习者**。 选择&#x200B;**管理员**&#x200B;不会授予对这些操作的访问权限，也不会更改现有令牌的特权。
2. 选择&#x200B;**授权**&#x200B;并使用所需的应用程序授权登录到匹配的测试帐户。
3. 展开&#x200B;**通道**&#x200B;并选择操作。 输入路径和查询值。 要创建注释，请在替换示例标识符和文本后粘贴单独的JSON正文。
4. 选择&#x200B;**试用！**。 它发出一个真正的请求。 使用测试帐户进行评论、订阅、点赞和查看跟踪。
5. Inspect **请求URL**、生成的&#x200B;**卷边**&#x200B;值以及响应状态和正文。 确认区域主机、普通寻呼名称和单独的讨论区/帖子标识符。
6. 在共享请求URL、卷曲或响应详细信息之前，将令牌、个人信息和受限视频URL标记为密文。 生成的“卷曲”值对检查非常有用；本指南不提供命令行示例。

### 标头

对API请求使用以下标头：

```http
Authorization: Bearer <access-token
Accept: application/vnd.api+json;charset=UTF-8
```

对于&#x200B;**POST/channels/{id}/comments**，还使用：

```http
Content-Type: application/json
```

HTTP示例显示了完整的请求URL。 订阅、点赞和查看请求没有&#x200B;**正文**。 不要向其中添加JSON:API信封。

### 隐私和最低权限

- 每个学习者的访问权限应单独保留。 请勿使用共享的学习者令牌将专用频道内容公开给匿名用户。
- 仅返回适合于已登录学习者的内容和参与信息。 帖子ID和视频URL不是权限授予或公共共享链接。
- 注释文本、显示名称、用户ID、点赞和查看时间戳可能区分个人或组织。 最小化日志和缓存数据。
- 切勿共享访问令牌、应用程序密钥、源身份验证详细信息或包含个人信息的响应诊断。
- 作者权限和管理员UI访问权限不会替换此API系列所需的学习者授权。

### 安全处理更改

更改前记录所需的频道、讨论区、帖子、学习者和操作。 超时或出错后，请在再次发送相同的更改之前检查结果，尤其是注释创建的结果。

在写入前验证可选响应字段选择器。 应用更改后可能会发生响应格式错误。 具有`data: null`的200或201响应不是JSON分析失败，并且视图跟踪需要单独的结果检查。

## 惯例、有效载荷系列、分页和限制

### 获取和使用正确的标识符

本指南中的所有示例标识符均为虚构。 请使用为您的帐户返回的标识符替换它们。 保留返回的资源ID；不要通过拆分录制ID来派生帖子ID。

| 标识信息 | 从何处获取 | 在何处使用它 |
| --- | --- | --- |
| 渠道ID | GET/channels： data[].id | 在通道路径中替换{id} |
| 讨论区ID | GET/channels： data[].attributes.boardId；或GET/channels/{id}/recordings： data[].attributes.boardId | 评论、统计、点赞和视图的boardId查询参数 |
| 帖子ID | /channels/{id}/recordences：GET[].attributes.postId | 注释、统计信息、点赞和视图的postId查询参数；与已点赞/已查看的帖子ID比较 |
| 源键 | GET/channels/{id}/recordences： data[].attributes.sourceKey | 需要解析帖子ID时，GET/channels/{id}/postStats上的sourceKey |
| 录制资源ID | GET/channels/{id}/recordings： data[].id；或GET/channels： included[].id where type=channelRecording | 资源匹配和应用程序缓存；不是通道路径或postId输入 |
| 源录制ID | Recording attributes.recordingId | 标识源视频元数据；不是postId或通道ID |
| 注释ID | /channels/{id}/comments：GET[].id | 标识返回的注释；此系列没有注释更新/删除操作 |
| 呼叫者用户ID | GET/user： data.id | 识别应用程序中的当前呼叫者；没有渠道操作上的目标用户输入 |
| 注释者用户ID | /channels/{id}/comments：GET[].attributes.userId | 在需要且允许时，执行授权GET/users/{id}配置文件查找 |

如果`postId`为空但`boardId`和`sourceKey`可用，请调用[postStats](#endpoint-6)并在返回时使用其`meta.postId`。 请勿使用捏造的帖子ID提交评论或反应。

这些示例始终使用频道`410`、讨论区`720`和帖子`93001`。 这些数字不是您帐户中的记录。

### 资源和元数据信封

资源列表将`data`用作数组。 资源有`id`、`type`和`attributes`。 频道、录制和注释对象不提供`relationships`对象。

多个操作返回`data: null`，其中包含`meta`中的有用信息：

| 操作 | 阅读这些准确的键 |
| --- | --- |
| GET/渠道 | 数据[]，包含[]，meta.total，meta.count，meta.limit，meta.offset |
| /channels/{id}/recordencesGET | 数据[]、meta.total、meta.limit、meta.offset |
| /channels/{id}/commentsGET | 数据[] |
| GET/channels/listed | meta.lightsPostIds[]， meta.total |
| GET/channels/viewed | meta.viewedPosts[].postId， meta.viewedPosts[].viewedAtMs， meta.total |
| /channels/{id}/postStatsGET | meta.likeCount、meta.viewCount、meta.commentCount、meta.isLights、可选的meta.postId |
| POST/DELETE/channels/{id}/subscription | meta.channel_id |
| POST/channels/{id}/comments；POST/DELETE/channels/{id}/upvote；POST/channels/{id}/view | links.self和data:null；未提供已创建的资源 |

省略了空值的资源属性。 分别处理缺少的字段和零、false或空字符串值。 自动录制资源在提供时显示在`included`中，而不是显示在频道列表上的`data`中。

### 请求主体不统一

| 操作 | 请求格式 | 重要规则 |
| --- | --- | --- |
| POST/channels/{id}/comments | 包含顶级文本的平面JSON对象 | 内容类型：application/json；使用非空字符串；无数据/类型/属性包装器 |
| POST/DELETE/channels/{id}/subscription | 仅路径，无正文 | 更改来电者的订阅 |
| POST/DELETE/channels/{id}/upvote | 路径和boardId/postId查询值，无正文 | 这两个查询参数都是必需的 |
| POST/channels/{id}/view | 路径和boardId/postId查询值，无正文 | 将两个值都发送到请求跟踪 |

注释时，将修剪周围的空格。 仅使用顶级`text`值；其他正文字段不选择其他用户、频道或帖子。 即使其他JSON值可以转换为文本，也提供JSON字符串。 显式JSON空值不是适当的注释。

### 分页和限制

| 操作 | 默认限制 | 默认偏移量 | 应用的限制 | 分页信息 |
| --- | --- | --- | --- | --- |
| GET/渠道 | 100 | 0 | 1-500 | meta.total/count/limit/offset |
| GET/channels/listed | 200 | 0 | 1-500 | meta.total；调用方管理的偏移 |
| GET/channels/viewed | 200 | 0 | 1-500 | meta.total；调用方管理的偏移 |
| /channels/{id}/recordencesGET | 20 | 0 | 1-500 | meta.total/limit/offset |
| /channels/{id}/commentsGET | 修复了前20个 | 固定0 | 呼叫者不可选择 | 没有寻呼参数或下一链接 |

忽略`limit`或`offset`时，四个分页操作将应用默认值。 低于1的限制将变为1；高于500的限制将变为500；负偏移将变为0。 发送实用的正限值和非负值抵销，而不是依赖修正。

使用&#x200B;**普通** `limit`和`offset`，而不是`page[limit]`、`page[offset]`或`page[cursor]`。 页面[...]名称不控制这些页面。 提供超过10的页面[限制]可能会产生超过页面限制的错误，即使正确的纯限制最多支持500页；请删除不正确的参数，而不是将通道限制减少到10。

没有通道操作生成`links.next`。 处理页面后，将普通偏移前进应用的限制。 当存在`meta.limit`时使用；否则在1-500校正后使用请求的限制。 当请求的页面为空时停止。 不要单独使用回退录制`meta.total`作为已检索所有视频的证据。

值必须是适合请求整数输入的整数。 非常大的偏移量可能导致偏移运算错误。 分页位置不是持久的同步检查点；不能在此处使用来自其他API系列的游标。

### 排序、过滤和稀疏字段

这些操作没有支持的`sort`、`ids`、渠道名称筛选器、仅限订阅的筛选器或日期筛选器。 添加它们并不会提供这些选择行为。

使用频道列表中的`isSubscribed`构建订阅视图。 Intersect赞的帖子ID具有可用录制`postId`值，以构建赞的视图。 不要假定点赞列表仅包含频道录制内容，或者列出的每个帖子仍然可用。

随频道列表自动提供的录制内容会汇集到按发布时间戳降序排序的活动组中。 这不是跨所有渠道的全球订购。 专用录制终结点保留其返回的顺序；其他列表不建立客户端可选择的顺序。

读取响应可以使用稀疏字段选择器，如`fields[channel]`、`fields[channelRecording]`和`fields[channelComment]`。 在第6节的字段表中选择名称。 资源`id`和`type`仍然在属性之外，字段选择不会筛选`meta`。

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels?limit=20&offset=0&fields[channel]=name,state,boardId,isSubscribed&fields[channelRecording]=title,url,channelId,boardId,postId,sourceKey
```

保留下一个操作所需的标识符属性。 在写请求上使用字段选择器之前，请根据读请求测试这些选择器。

### 阅读相关信息，但不包含

请求的`include`扩展是&#x200B;**不受任何通道操作支持**。 这适用于两种角色：学习者操作不扩展请求的路径，并且操作本身在管理上下文中不可用。 此系列中没有嵌套或多态包含路径。

GET/channels上的自动`included`录制并不意味着支持`include=recordings`参数。 首先保持干净呼叫，然后使用适当的端点检索其他信息。

**步骤1：读取不含包含的通道。**

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels?limit=20&offset=0
```

以下缩写示例显示了一个声道和一个自动提供的录音之间的关联：

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels?limit=20&offset=0"
  },
  "data": [
    {
      "id": "410",
      "type": "channel",
      "attributes": {
        "name": "Product briefings",
        "boardId": 720,
        "state": "ACTIVE",
        "isSubscribed": false
      }
    }
  ],
  "included": [
    {
      "id": "rec-410-a1111111-2222-4333-8444-555555555555",
      "type": "channelRecording",
      "attributes": {
        "title": "Quarterly product briefing",
        "url": "https://video.example.com/briefings/product-001.mp4",
        "channelId": 410,
        "boardId": 720,
        "postId": "93001",
        "sourceKey": "d02b6598-349a-4d2f-a0c1-1953d8e4a0e1"
      }
    }
  ],
  "meta": {
    "total": 1,
    "count": 1,
    "limit": 20,
    "offset": 0
  }
}
```

**步骤2：匹配资源和关联字段。**

通过其`(type,id)`在`data[]`中查找频道： `(channel,410)`。 在`included[]`中查找其自己的`(type,id)`录制对象。 将录音的数字`attributes.channelId`与表示为相同标识符文本的声道ID进行比较。 不按数组位置、仅按`boardId`或不按`id`匹配`type`。

`boardId`、`postId`、`sourceKey`和`channelId`是属性，不是关系链接。 缺失`relationships`对象不能确定相应的渠道、讨论区或帖子不存在。

**步骤3：检索专用录制页面。**

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels/410/recordings?limit=20&offset=0
```

阅读录制的`data[].attributes.boardId`、`postId`和`sourceKey`。 若要获取更多视频，请前进`offset`。 自动频道列表录制不是完全录制导出。

**步骤4：检索该帖子的统计信息和讨论。**

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels/410/postStats?boardId=720&postId=93001
GET https://learningmanager.adobe.com/primeapi/v2/channels/410/comments?boardId=720&postId=93001
```

统计信息位于`meta`中。 注释位于`data[]`中，每个注释都包含`type=channelComment`。 如果帖子ID需要解析，请发送录音的源密钥：

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels/410/postStats?boardId=720&sourceKey=d02b6598-349a-4d2f-a0c1-1953d8e4a0e1
```

仅当返回时才使用`meta.postId`。 没有帖子ID的零计数不能证明真正的帖子没有活动。

**步骤5：仅在需要且允许时检索用户配置文件。**

注释已提供`attributes.userName`、`initials`和`userId`。 如果需要查找授权个人资料，请将返回的用户ID与/users/{id}GET一起使用；对调用方使用/userGET。 将`include=user`添加到渠道调用不会执行该查找。

所有录制活动都保留资源类型`channelRecording`。 `activityType`不是多态资源类型，也不是资源匹配中`type`的替代项。

## 资源字段和关系引用

### 通道属性

根`id`是字符串，`type`是`channel`。 以下名称属于`attributes`。

| 字段 | JSON值 | 含义和处理 |
| --- | --- | --- |
| name | 字符串 | 频道显示名称 |
| 描述 | 字符串 | 渠道说明；可以为空 |
| isSubscribed | 布尔值 | 当前调用方是否订阅 |
| 已启用 | 布尔值 | 与自动同步相关联的信道配置状态；不是本身的可见性测试 |
| 或 | 字符串 | 列出的通道处于活动状态 |
| boardId | 整数 | 用于视频讨论的讨论区ID；用作boardId，而不是通道ID |
| recordingCount | 整数 | 提取的录制集所附的计数；请勿用作保证的完整活动视频总数 |
| newCount | 整数 | 提供的新录制活动计数；可以为零 |
| deletedCount | 整数 | 提供的已删除记录活动计数；可以为零 |
| summarylabel | 字符串（如果存在） | 这些响应不提供；显示时不需要它 |
| 颜色 | 字符串 | 通道主题颜色，如十六进制颜色 |

### 录制属性

根`id`是不透明的录制资源ID，如`rec-410-a1111111-2222-4333-8444-555555555555`。 `type`是`channelRecording`。

| 字段 | JSON值 | 含义和处理 |
| --- | --- | --- |
| 标题 | 字符串 | 视频标题；可提供回退标题 |
| 扬声器 | 字符串 | 扬声器显示文本；可以为空 |
| 标记 | 字符串 | 视频类别文本；可以为空 |
| durationSeconds | 整数 | 提供时的持续时间（以秒为单位） |
| url | 字符串 | 播放URL；对于已删除的录制，为空 |
| 学习 | 字符串 | 录制状态；缺失状态默认为“活动”；删除表示删除 |
| isDeleted | 布尔值 | 是否将录音标记为已删除 |
| isNew | 布尔值 | 活动标记；专用录制页面使用false |
| activityType | 字符串 | “活动”、“新建”或“已删除”活动类别；专用录制页面使用“活动” |
| publishedDateMs | 整数 | 纪元毫秒；可以回退到createdDateMs |
| createdDateMs | 整数 | 提供时隔毫秒 |
| channelId | 整数 | 父通道ID；与通道资源的字符串ID关联 |
| channelname | 字符串 | 父通道显示名称 |
| boardId | 整数 | 讨论区ID |
| sourceKey | 字符串 | 源查找键；如果post ID需要解析，可与postStats一起使用 |
| postId | 字符串 | 用于评论、统计、点赞和视图的帖子ID；可以为空 |
| recordingId | 字符串 | 源录制标识符；不能与根ID或postId互换 |

使用支持64位的数字处理来表示历时毫秒和数字通道/主板ID。 不要将其限制为32位时间戳表示形式。 可以省略零个或无效的时间戳；不要将省略视为Unix时代。

自动录制集可以包含重叠的活动列表。 共享相同`(type,id)`的资源会保留其首次提供的匹配项，因此`isNew`和`activityType`不是持久的未读状态或更改源标记。 在提供播放功能之前，请先使用Inspect `isDeleted`和`url`。

### 注释属性

`type`是`channelComment`，根`id`是注释ID。

| 字段 | JSON值 | 含义和处理 |
| --- | --- | --- |
| 文本 | 字符串 | 注释文本；可以为空 |
| userId | 字符串 | 提供注释者的用户ID |
| 用户名 | 字符串 | 显示名称；可以提供一般回退 |
| 缩写签名 | 字符串 | 显示缩写签名；可以提供后备 |
| dateCreated | 字符串 | 备注创建日期（提供时） |

### 关系和元数据

这三种资源模型没有关系字段。 不要从属性名称生成`relationships.board`、`relationships.post`或`relationships.user`路径。

`meta.viewedPosts`包含具有`postId`和`viewedAtMs`的普通对象；它们不是具有自己的`type`/`id`的JSON:API资源。 `meta.likedPostIds`是后ID字符串的列表。 在将它们与录制属性匹配时，保留此区别。

## 端点1

**GET/channels**

### 目的

读取渠道元数据和已登录学习者的订阅状态。 响应还可以包含自动提供的录制资源和活动计数。

| 角色 | 可用性 | OAuth范围 | 支持的比率 | 包括支持 |
| --- | --- | --- | --- | --- |
| Prime 中的讲师 | 支持 | 学习者:read | 15个请求/分钟 | 未请求扩展；自动提供记录资源 |
| 管理员 | 不支持 | 不适用 | 不适用 | 操作不可用 |

### 参数

| 参数 | 位置 | 必填项 | 默认 | 值和处理 |
| --- | --- | --- | --- | --- |
| 限制 | 查询 | 否 | 100 | 整数；更正为1-500 |
| 偏移 | 查询 | 否 | 0 | 整数；负值变为0 |
| 字段[通道] | 查询 | 否 | 所有提供的属性 | 来自第6节的逗号分隔通道字段名称 |
| 字段[channelRecording] | 查询 | 否 | 所有提供的属性 | 第6节中的用逗号分隔的录制字段名称 |

### 请求和响应

从干净的电话开始。 第二个请求显式选择第一页。

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels
GET https://learningmanager.adobe.com/primeapi/v2/channels?limit=20&offset=0
```

显式寻呼请求的说明性200响应：

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels?limit=20&offset=0"
  },
  "data": [
    {
      "id": "410",
      "type": "channel",
      "attributes": {
        "name": "Product briefings",
        "description": "Recorded product briefings and knowledge-sharing sessions.",
        "isSubscribed": false,
        "enabled": true,
        "state": "ACTIVE",
        "boardId": 720,
        "recordingCount": 1,
        "newCount": 0,
        "deletedCount": 0,
        "color": "#1F7A69"
      }
    }
  ],
  "included": [
    {
      "id": "rec-410-a1111111-2222-4333-8444-555555555555",
      "type": "channelRecording",
      "attributes": {
        "title": "Quarterly product briefing",
        "speaker": "Jordan Lee",
        "tag": "Product",
        "durationSeconds": 900,
        "url": "https://video.example.com/briefings/product-001.mp4",
        "status": "ACTIVE",
        "isDeleted": false,
        "isNew": false,
        "activityType": "ACTIVE",
        "publishedDateMs": 1767225600000,
        "createdDateMs": 1767139200000,
        "channelId": 410,
        "channelName": "Product briefings",
        "boardId": 720,
        "sourceKey": "d02b6598-349a-4d2f-a0c1-1953d8e4a0e1",
        "postId": "93001",
        "recordingId": "a1111111-2222-4333-8444-555555555555"
      }
    }
  ],
  "meta": {
    "total": 1,
    "count": 1,
    "limit": 20,
    "offset": 0
  }
}
```

从`data[].id`中读取通道ID。 从频道或其录制属性中读取`boardId`。 录制`postId`值（而不是其根录制ID）是视频参与操作的输入。

### 分页、排序和相关信息

通过`meta.limit`前进普通`offset`；没有下一个链接或光标。 例如，在偏移量0加上限制20后，请求偏移量20。 `meta.count`描述所选的通道ID页面，`meta.total`描述活动的通道ID列表。

没有支持的排序或筛选器参数。 使用`isSubscribed`从返回的通道中生成订阅视图。 学习者不支持请求的包含扩展；管理员上下文无法调用操作。 请参阅[清理调用演练](#read-related-information-without-include)，以自动进行包含的资源匹配。

### 错误和注意事项

| 条件 | HTTP/消息 | 恢复 |
| --- | --- | --- |
| 令牌上下文错误 | 401；未经授权的访问 | [身份验证和角色](#authentication-and-role) |
| 数值或分页输入无效 | 400 | [分页和数字输入](#paging-and-numeric-input) |
| 字段选择无效 | 400；字段键/值不正确 | [字段选择](#field-selection) |
| 无法检索通道信息 | 503；服务不可用 | [服务不可用](#service-unavailable) |

一个空的频道页面具有`data: []`。 活动通道可与`enabled: false`一起返回；该字段不是独立的可见性测试。

请求自动录制集作为每个频道100个普通录制加上提供的活动列表的起始页。 频道请求成功时，录制/活动信息可能不完整。 对连续视频页使用专用录制端点，并且不将`recordingCount`解释为保证的完整活动视频总数。

## 端点2

**GET/channels/listed**

### 目的

检索被登录学习者投票表决的帖子ID。 使用这些ID和可用的录制元数据构建喜欢的视图。

| 角色 | 可用性 | OAuth范围 | 支持的比率 | 包括支持 |
| --- | --- | --- | --- | --- |
| Prime 中的讲师 | 支持 | 学习者:read | 15个请求/分钟 | 不支持 |
| 管理员 | 不支持 | 不适用 | 不适用 | 操作不可用 |

### 参数

| 参数 | 位置 | 必填项 | 默认 | 值和处理 |
| --- | --- | --- | --- | --- |
| 限制 | 查询 | 否 | 200 | 整数；更正为1-500 |
| 偏移 | 查询 | 否 | 0 | 整数；负值变为0 |

### 请求和响应

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels/liked?limit=20&offset=0
```

说明性200响应：

```json
{
  "data": null,
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels/liked?limit=20&offset=0"
  },
  "meta": {
    "likedPostIds": ["93001"],
    "total": 1
  }
}
```

读取`meta.likedPostIds`，而不是`data[].id`。 在从/channels/{id}/recordings获取或自动随/channelsGET提供的录制资源中，将这些字符串与`attributes.postId`匹配。

### 分页、排序和相关信息

将普通偏移量前进到应用的请求限制。 此响应中没有`meta.limit`或下一个链接。 `meta.total`描述了选择此页面之前完整的已链接帖子ID列表。

不支持排序、ID筛选器或包含扩展。 响应不包含视频标题、URL或JSON:API帖子关系。 单独检索可用录制并比较其帖子ID。

### 错误和注意事项

| 条件 | HTTP/消息 | 恢复 |
| --- | --- | --- |
| 令牌上下文错误 | 401；未经授权的访问 | [身份验证和角色](#authentication-and-role) |
| 数值或分页输入无效 | 400 | [分页和数字输入](#paging-and-numeric-input) |
| 字段选择无效 | 400；字段键/值不正确 | [字段选择](#field-selection) |
| 无法完成请求 | 400；一般错误。 检查您的输入。 | [一般请求错误](#generic-request-errors) |

点赞的帖子ID列表不限于渠道录制帖子。 这不是删除或可见性检查，并且列出的ID不授权访问其帖子。 仅显示学习者频道工作流程中可用的匹配录制。 空列表由`meta.likedPostIds: []`和`meta.total: 0`表示，而`data`仍为null。

## 端点3

**GET/channels/viewed**

### 目的

检索与已登录学习者关联的录制后查看时间戳。 将每个帖子ID与可用的录制元数据相匹配，以显示之前的视频参与情况。

| 角色 | 可用性 | OAuth范围 | 支持的比率 | 包括支持 |
| --- | --- | --- | --- | --- |
| Prime 中的讲师 | 支持 | 学习者:read | 15个请求/分钟 | 不支持 |
| 管理员 | 不支持 | 不适用 | 不适用 | 操作不可用 |

### 参数

| 参数 | 位置 | 必填项 | 默认 | 值和处理 |
| --- | --- | --- | --- | --- |
| 限制 | 查询 | 否 | 200 | 整数；更正为1-500 |
| 偏移 | 查询 | 否 | 0 | 整数；负值变为0 |

### 请求和响应

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels/viewed?limit=20&offset=0
```

说明性200响应：

```json
{
  "data": null,
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels/viewed?limit=20&offset=0"
  },
  "meta": {
    "viewedPosts": [
      {
        "postId": "93001",
        "viewedAtMs": 1767867300000
      }
    ],
    "total": 1
  }
}
```

`meta.viewedPosts`包含普通对象，而不是JSON:API资源。 读取每个`postId`和`viewedAtMs`；时间戳为历时毫秒。 从/channels/{id}/recordingsGET中获取匹配的视频的元数据并比较`attributes.postId`。

### 分页、排序和相关信息

将普通偏移量前进到应用的请求限制。 不存在下一个链接、光标或调用方选择的排序顺序。 学习者上下文中不支持包含扩展；管理员上下文无法调用操作。 查看列表不会展开帖子、频道或学习者配置文件。

### 错误和注意事项

| 条件 | HTTP/消息 | 恢复 |
| --- | --- | --- |
| 令牌上下文错误 | 401；未经授权的访问 | [身份验证和角色](#authentication-and-role) |
| 数值或分页输入无效 | 400 | [分页和数字输入](#paging-and-numeric-input) |
| 字段选择无效 | 400；字段键/值不正确 | [字段选择](#field-selection) |
| 无法检索视图信息 | 400；一般错误。 检查您的输入。 | [一般请求错误](#generic-request-errors) |

已查看帖子时间戳不是监视持续时间、完成百分比或等级。 将其与正式的进度报告分开。 POST/channels/{id}/view后，请阅读此列表以确认目标帖子的查看信息；不要仅依赖POST状态。

## 端点4

**GET/channels/{id}/comments**

### 目的

检索录制帖子的前20条评论，当评论者显示信息可用时，检索其中的信息。

| 角色 | 可用性 | OAuth范围 | 支持的比率 | 包括支持 |
| --- | --- | --- | --- | --- |
| Prime 中的讲师 | 支持 | 学习者:read | 15个请求/分钟 | 不支持 |
| 管理员 | 不支持 | 不适用 | 不适用 | 操作不可用 |

### 参数

| 参数 | 位置 | 必填项 | 默认 | 值和处理 |
| --- | --- | --- | --- | --- |
| ID | 路径 | 是 | 无 | GET/channels data[].id中的通道ID。 不用于选择视频： `boardId`和`postId`执行此操作，并且API不检查它们是否属于此渠道 |
| boardId | 查询 | 否；发送目标帖子 | 空字符串 | 匹配录制attributes.boardId |
| postId | 查询 | 否；发送目标帖子 | 空字符串 | 匹配录制attributes.postId；不录制数据.id |
| 字段[channelComment] | 查询 | 否 | 所有提供的属性 | 第6节中的注释字段名称 |

从所选频道的/channels/{id}/recordingsGET中获取讨论区/帖子对。 尽管查询参数的缺省值为空，但是这些缺省值并不标识要显示的视频讨论。

### 请求和响应

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels/410/comments?boardId=720&postId=93001
```

说明性200响应：

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels/410/comments?boardId=720&postId=93001"
  },
  "data": [
    {
      "id": "61001",
      "type": "channelComment",
      "attributes": {
        "text": "The rollout checklist was useful. Thank you.",
        "userId": "48213",
        "userName": "Jordan Lee",
        "initials": "JL",
        "dateCreated": "2026-01-08T10:15:00.000Z"
      }
    }
  ]
}
```

阅读`data[].attributes.text`进行显示，阅读`data[].id`以标识注释。 如果需要更多配置文件信息，则评论者`userId`可以与授权GET/users/{id}查找一起使用；当提供的显示字段足够时，应首选这些显示字段。

### 分页、排序和相关信息

此操作将在偏移量0处检索20条注释的固定第一页。 它没有公开的限制、偏移、排序、下一个链接或光标支持。 添加纯限制/偏移不会检索以后的注释页面。

没有注释关系或支持的包含路径。 属性内的用户ID不是`relationships.user.data`，添加include=user不会检索用户配置文件。

### 错误和注意事项

| 条件 | HTTP/消息 | 恢复 |
| --- | --- | --- |
| 令牌上下文错误 | 401；未经授权的访问 | [身份验证和角色](#authentication-and-role) |
| 字段选择无效 | 400；字段键/值不正确 | [字段选择](#field-selection) |
| 无法完成请求 | 400；一般错误。 检查您的输入。 | [一般请求错误](#generic-request-errors) |

显示名称和缩写签名可以使用通用回退。 当无法解释注释信息时，也可能会出现空注释数组。 在学习者界面中查看同一视频的讨论，确认无任何评论。

通道路径ID不能替代视频的主板/帖子对。 将所有标识符与返回的相同录制相关联，并且不将路径ID视为访问任意帖子的权限。

## 端点5

**POST/channels/{id}/comments**

### 目的

以登录学习者身份为录制帖子添加评论。 这是该家族唯一的JSON身体操作。

| 角色 | 可用性 | OAuth范围 | 支持的比率 | 包括支持 |
| --- | --- | --- | --- | --- |
| Prime 中的讲师 | 支持 | 学习者:write | 15个请求/分钟 | 不支持 |
| 管理员 | 不支持 | 不适用 | 不适用 | 操作不可用 |

回读确认请求也需要学习者:read。 成功创建后返回&#x200B;**201 Created**，响应中没有新创建的注释资源。

### 发送之前

1. **集成管理员：**&#x200B;确认应用程序包含学习者:write和学习者:read参与发现和确认呼叫。
2. **管理员：**&#x200B;确保目标频道可见，其源通过&#x200B;**立即测试**，并且视频可供测试学习者使用。
3. **学习者：**&#x200B;打开预期视频及其&#x200B;**开始讨论**&#x200B;部分，以确认适当的讨论上下文。
4. 从/channels/{id}/recordencesGET中检索声道ID及其匹配板/post对GET。
5. 替换样本通道410、主板720、帖子93001和示例文本。 示例标识符不识别您帐户中的记录。

### 参数和正文

| 参数或字段 | 位置 | 必填项 | 默认 | 值和处理 |
| --- | --- | --- | --- | --- |
| ID | 路径 | 是 | 无 | GET/channels中的通道ID。 不用于选择帖子： `boardId`和`postId`执行此操作，并且API不检查它们是否属于此渠道 |
| boardId | 查询 | 否；发送目标帖子 | 空字符串 | 匹配录制attributes.boardId |
| postId | 查询 | 否；发送目标帖子 | 空字符串 | 匹配录制属性.postId |
| 文本 | JSON正文，顶层 | 是，获得有效注释 | 无 | 非空注释字符串；已修剪周围的空格 |

不要在`data.attributes`下放置文本。 其他正文字段将被忽略，不会选择其他学习者或帖子。 发送JSON字符串，而不是null、数字、布尔值、数组或对象：值可以转换为文本，而不是针对其JSON类型被拒绝。

### 方法和路径

```http
POST https://learningmanager.adobe.com/primeapi/v2/channels/410/comments?boardId=720&postId=93001
Content-Type: application/json
Accept: application/vnd.api+json;charset=UTF-8
```

### 粘贴就绪JSON正文

```json
{
  "text": "The rollout checklist was useful. Thank you."
}
```

此扁平的JSON对象是完整的公共请求主体。 它不需要类型、ID或关系包装。

### 响应和确认

说明性&#x200B;**201已创建**&#x200B;响应：

```json
{
  "data": null,
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels/410/comments?boardId=720&postId=93001"
  }
}
```

1. 使用同一学习者请求具有相同boardId和postId的GET/channels/410/comments。
2. 查找新文本及其注释信息。 注释ID来自该读取的`data[].id`，而不是来自POST响应。
3. 如果评论不在前20个条目中，请在学习者界面中检查视频的&#x200B;**开始讨论**&#x200B;部分。 不要仅因为修复的第一个API页面未显示重复内容而发布重复内容。
4. 出现超时或响应错误后，请在重试之前检查该讨论。

### 分页、排序、错误和警告

创建时没有分页、排序或包含扩展。 操作在管理员上下文中不可用。

| 条件 | HTTP/消息 | 恢复 |
| --- | --- | --- |
| 缺少文本或仅包含空格的文本 | 400；请求错误。 检查URL、参数和标头； source.info：注释文本是必需的 | [注释文本](#comment-text) |
| JSON正文格式不正确 | 400；为属性/正文提供的格式无效，请检查您的输入负载 | [JSON正文](#json-body) |
| 内容类型不正确 | 400；不支持的媒体类型 | [媒体类型](#media-types) |
| 令牌上下文错误 | 401；未经授权的访问 | [身份验证和角色](#authentication-and-role) |
| 选择的响应字段无效 | 400；字段键/值不正确 | [字段选择](#field-selection) |
| 无法完成评论请求 | 400；一般错误。 检查您的输入。 | [一般请求错误](#generic-request-errors) |

缺少正文或正文没有顶级文本，无法创建有效注释。 提交评论后可能会出现可选的响应字段错误，因此请始终在再次尝试之前执行结果检查。

## 端点6

**GET/channels/{id}/postStats**

### 目的

检索录制帖子的点赞、查看和评论计数，以及当前学习者是否点赞。 也可以使用源键获取丢失的帖子ID。

| 角色 | 可用性 | OAuth范围 | 支持的比率 | 包括支持 |
| --- | --- | --- | --- | --- |
| Prime 中的讲师 | 支持 | 学习者:read | 15个请求/分钟 | 不支持 |
| 管理员 | 不支持 | 不适用 | 不适用 | 操作不可用 |

### 参数

| 参数 | 位置 | 必填项 | 默认 | 值和处理 |
| --- | --- | --- | --- | --- |
| ID | 路径 | 是 | 无 | GET/channels中的通道ID。 不用于选择帖子： `boardId`和`postId`（或`sourceKey`）执行此操作，并且API不检查它们是否属于此渠道 |
| boardId | 查询 | 否；发送以进行有用的查找 | 空字符串 | 匹配录制attributes.boardId |
| postId | 查询 | 否 | 空字符串 | 匹配录制attributes.postId；优先于sourceKey |
| sourceKey | 查询 | 否 | 空字符串 | 匹配录制attributes.sourceKey；当postId不存在或空时与boardId一起使用 |

使用选定录制中的帖子ID或源键发送讨论区ID。 如果提供了postId，则sourceKey不会替换它。

### 请求和响应

使用帖子ID（如果可用）：

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels/410/postStats?boardId=720&postId=93001
```

当需要解析帖子ID时，请使用源键：

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels/410/postStats?boardId=720&sourceKey=d02b6598-349a-4d2f-a0c1-1953d8e4a0e1
```

说明性200响应：

```json
{
  "data": null,
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels/410/postStats?boardId=720&postId=93001"
  },
  "meta": {
    "likeCount": 3,
    "viewCount": 12,
    "commentCount": 1,
    "isLiked": false,
    "postId": "93001"
  }
}
```

从`meta`读取统计信息，而不是从资源属性读取统计信息。 源键查找响应可以包含`meta.postId`；请将该返回的ID与讨论区一起用于注释和反应。

### 缺少查找信息

当没有可用的帖子ID或源键查找无法解析一个帖子时，响应可以是200且计数为零，并且isListed=false，而不包含`meta.postId`。 此缩写结果说明了这种情况：

```json
{
  "data": null,
  "meta": {
    "likeCount": 0,
    "viewCount": 0,
    "commentCount": 0,
    "isLiked": false
  }
}
```

不要由此推断出真正的、可访问的帖子没有活动。 再次检索录制内容的标识符，并在发送写入之前，在学习者界面中确认要使用的视频。

### 分页、排序、相关信息和错误

统计信息是单个元数据结果，没有分页、排序或包含扩展。 未包含相关帖子资源，也没有多态关系路径。

| 条件 | HTTP/消息 | 恢复 |
| --- | --- | --- |
| 令牌上下文错误 | 401；未经授权的访问 | [身份验证和角色](#authentication-and-role) |
| 字段选择无效 | 400；字段键/值不正确 | [字段选择](#field-selection) |
| 无法检索统计信息 | 503；服务不可用 | [服务不可用](#service-unavailable) |

通道路径ID本身不执行帖子查找。 保留匹配的讨论区/帖子对，并在确认点赞或将其删除时，对同一学习者使用`meta.isLiked`。

## 端点7

/channels/{id}/recordencesGET

### 目的

检索选定频道的录制元数据的页面。 对连续的视频页面使用此端点，而不是将自动通道列表录制视为完全导出。

| 角色 | 可用性 | OAuth范围 | 支持的比率 | 包括支持 |
| --- | --- | --- | --- | --- |
| Prime 中的讲师 | 支持 | 学习者:read | 15个请求/分钟 | 不支持 |
| 管理员 | 不支持 | 不适用 | 不适用 | 操作不可用 |

### 参数

| 参数 | 位置 | 必填项 | 默认 | 值和处理 |
| --- | --- | --- | --- | --- |
| ID | 路径 | 是 | 无 | GET/channels data[].id中的通道ID |
| 限制 | 查询 | 否 | 20 | 整数；更正为1-500 |
| 偏移 | 查询 | 否 | 0 | 整数；负值变为0 |
| 字段[channelRecording] | 查询 | 否 | 所有提供的属性 | 记录第6部分中的字段名称；保留参与所需的ID |

### 请求和响应

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels/410/recordings?limit=20&offset=0
```

说明性200响应：

```json
{
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels/410/recordings?limit=20&offset=0"
  },
  "data": [
    {
      "id": "rec-410-a1111111-2222-4333-8444-555555555555",
      "type": "channelRecording",
      "attributes": {
        "title": "Quarterly product briefing",
        "speaker": "Jordan Lee",
        "tag": "Product",
        "durationSeconds": 900,
        "url": "https://video.example.com/briefings/product-001.mp4",
        "status": "ACTIVE",
        "isDeleted": false,
        "isNew": false,
        "activityType": "ACTIVE",
        "publishedDateMs": 1767225600000,
        "createdDateMs": 1767139200000,
        "channelId": 410,
        "channelName": "Product briefings",
        "boardId": 720,
        "sourceKey": "d02b6598-349a-4d2f-a0c1-1953d8e4a0e1",
        "postId": "93001",
        "recordingId": "a1111111-2222-4333-8444-555555555555"
      }
    }
  ],
  "meta": {
    "total": 1,
    "limit": 20,
    "offset": 0
  }
}
```

使用`attributes.postId`和`boardId`进行视频讨论和反应。 如果帖子ID为空，请将`sourceKey`与postStats一起使用。 请勿使用根录制ID作为帖子ID或频道ID。

### 分页、排序和相关信息

将普通偏移量前进`meta.limit`。 没有下一个链接或光标。 报告的`meta.total`可以回退到当前录制页面的大小，因此不要将该回退用作完整视频计数。

没有请求的排序或包含扩展。 终结点保留返回的录制顺序，并在`data[]`中提供录制资源，而不是扩展讨论区、帖子或用户关系。 将单独的统计信息/注释端点与录制的标识符一起使用。

### 错误和注意事项

| 条件 | HTTP/消息 | 恢复 |
| --- | --- | --- |
| 令牌上下文错误 | 401；未经授权的访问 | [身份验证和角色](#authentication-and-role) |
| 数值或分页输入无效 | 400 | [分页和数字输入](#paging-and-numeric-input) |
| 字段选择无效 | 400；字段键/值不正确 | [字段选择](#field-selection) |
| 无法检索频道或录制信息 | 503；服务不可用 | [服务不可用](#service-unavailable) |

空页返回`data: []`。 503不能证明通道不存在；重新获取通道ID并在得出该结论之前检查其配置。

专用录制页面使用`isNew=false`和`activityType=ACTIVE`。 Inspect `status`、`isDeleted`和播放URL分开。 已删除的录制内容的URL为空；请勿提供播放。 毫秒时间戳需要支持64位的数字处理。

## 端点8

**POST/channels/{id}/subscription**

### 目的

为已登录学习者订阅渠道。 这不会更改渠道定义或其他学习者的订阅。

| 角色 | 可用性 | OAuth范围 | 支持的比率 | 包括支持 |
| --- | --- | --- | --- | --- |
| Prime 中的讲师 | 支持 | 学习者:write | 15个请求/分钟 | 不支持 |
| 管理员 | 不支持 | 不适用 | 不适用 | 操作不可用 |

### 发送之前

1. **集成管理员：**&#x200B;确认学习者:write；发现和回读请求也需要学习者:read。
2. **管理员：**&#x200B;准备一个可见的频道，并在频道界面中确认其源/视频可用性。
3. **学习者：**&#x200B;从GET/channels中选择想要的频道。 将示例410替换为`data[].id`，并在编写和确认时使用同一学习者。

### 参数和请求

| 参数 | 位置 | 必填项 | 默认 | 值和处理 |
| --- | --- | --- | --- | --- |
| ID | 路径 | 是 | 无 | GET/channels data[].id中的通道ID |

**无正文。** 没有必需的查询参数。

```http
POST https://learningmanager.adobe.com/primeapi/v2/channels/410/subscription
```

说明性200响应：

```json
{
  "data": null,
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels/410/subscription"
  },
  "meta": {
    "channel_id": "410"
  }
}
```

返回的键是`meta.channel_id`，带有下划线。 它标识目标渠道，而不是订阅资源或新用户ID。

### 确认结果

1. 使用同一个学习者再次阅读GET/channels，并根据需要分页以定位目标`data[].id`。
2. 确认该频道上的`attributes.isSubscribed=true`。
3. 在学习者界面中，检查&#x200B;**订阅的频道**&#x200B;以查找该频道。
4. 在超时或错误之后，请在另一订阅请求之前执行此回读。

### 分页、排序、相关信息和错误

写入操作没有分页、排序或包括扩展。 响应提供`data:null`和元数据，而不是相关的订阅对象。 不支持管理员访问。

| 条件 | HTTP/消息 | 恢复 |
| --- | --- | --- |
| 令牌上下文错误或访问被拒绝 | 401；未经授权的访问 | [身份验证和角色](#authentication-and-role) |
| 选择的响应字段无效 | 400；字段键/值不正确 | [字段选择](#field-selection) |
| 请求被拒绝 | 400；使用返回的标题和信息 | [一般请求错误](#generic-request-errors) |
| 请求处理失败 | 500；发生内部错误 | [一般请求错误](#generic-request-errors) |
| 服务不可用 | 503；服务不可用 | [服务不可用](#service-unavailable) |

请勿添加目标用户ID或JSON正文以订阅其他人员。 元数据确认不是当前订阅状态字段；请通过通道读取来确认状态。

## 端点9

**DELETE/channels/{id}/subscription**

### 目的

删除已登录学习者对渠道的订阅。 这是取消订阅操作，而不是删除渠道。

| 角色 | 可用性 | OAuth范围 | 支持的比率 | 包括支持 |
| --- | --- | --- | --- | --- |
| Prime 中的讲师 | 支持 | 学习者:write | 15个请求/分钟 | 不支持 |
| 管理员 | 不支持 | 不适用 | 不适用 | 操作不可用 |

### 发送之前

1. **集成管理员：**&#x200B;确认学习者:write和学习者:read阅读工作流程。
2. **学习者：**&#x200B;在/channelsGET中查找要使用的频道并检查`isSubscribed`。 将示例410替换为返回的通道ID。
3. 使用同一个学习者取消订阅和确认。 管理员的渠道管理控件与此个人订阅操作是分开的。

### 参数和请求

| 参数 | 位置 | 必填项 | 默认 | 值和处理 |
| --- | --- | --- | --- | --- |
| ID | 路径 | 是 | 无 | GET/channels data[].id中的通道ID |

**无正文。** 没有必需的查询参数。

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/channels/410/subscription
```

说明性&#x200B;**200**，而不是204，响应：

```json
{
  "data": null,
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels/410/subscription"
  },
  "meta": {
    "channel_id": "410"
  }
}
```

### 确认结果

1. 重新读取GET/声道并找到相同的声道，必要时进行分页。
2. 确认`attributes.isSubscribed=false`。
3. 在学习者界面中，确认频道不再显示在&#x200B;**“已订阅”**&#x200B;下；可用频道浏览与订阅是分开的。
4. 如果请求超时或返回错误，请在再次发送之前检查状态。

### 分页、排序、相关信息和错误

没有分页、排序或包含扩展。 操作在管理员上下文中不可用。 结果是元数据，而不是已删除的通道资源。

| 条件 | HTTP/消息 | 恢复 |
| --- | --- | --- |
| 令牌上下文错误或访问被拒绝 | 401；未经授权的访问 | [身份验证和角色](#authentication-and-role) |
| 选择的响应字段无效 | 400；字段键/值不正确 | [字段选择](#field-selection) |
| 请求被拒绝 | 400；使用返回的标题和信息 | [一般请求错误](#generic-request-errors) |
| 请求处理失败 | 500；发生内部错误 | [一般请求错误](#generic-request-errors) |
| 服务不可用 | 503；服务不可用 | [服务不可用](#service-unavailable) |

不要将取消订阅解释为通道配置更改，或者假定其响应包含更新的`isSubscribed`属性。

## 终结点10

**POST/channels/{id}/upvote**

### 目的

将已登录学习者的点赞添加到选定的录制帖子。

| 角色 | 可用性 | OAuth范围 | 支持的比率 | 包括支持 |
| --- | --- | --- | --- | --- |
| Prime 中的讲师 | 支持 | 学习者:write | 15个请求/分钟 | 不支持 |
| 管理员 | 不支持 | 不适用 | 不适用 | 操作不可用 |

### 发送之前

1. **集成管理员：**&#x200B;确认学习者:write；发现和确认呼叫需要学习者:read。
2. **管理员：**&#x200B;确认目标频道可见且其视频源可用。
3. **学习者：**&#x200B;选择可在渠道体验中打开的视频。 从/channelsGET获取其频道ID，从/channels/{id}/recordingsGET获取其主板/post对。
4. 将通道410、主板720替换为93001，并用测试帐户中的匹配值发布。 不要在postId中使用录制资源ID。

### 参数和请求

| 参数 | 位置 | 必填项 | 默认 | 值和处理 |
| --- | --- | --- | --- | --- |
| ID | 路径 | 是 | 无 | GET/channels中的通道ID。 不用于选择帖子： `boardId`和`postId`执行此操作，并且API不检查它们是否属于此渠道 |
| boardId | 查询 | 是 | 无 | 匹配录制attributes.boardId |
| postId | 查询 | 是 | 无 | 匹配录制attributes.postId；如果需要，请通过postStats解析 |

**无正文。** 使用实际标识符发送这两个查询参数。

```http
POST https://learningmanager.adobe.com/primeapi/v2/channels/410/upvote?boardId=720&postId=93001
```

说明性200响应：

```json
{
  "data": null,
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels/410/upvote?boardId=720&postId=93001"
  }
}
```

### 确认结果

1. 使用替换标识符和同一学习者申请boardId=720、postId=93001的GET/channels/410/postStats。
2. 确认`meta.isLiked=true`。 POST响应本身不包含该状态。
3. （可选）读取/channels/listedGET，必要时进行分页，并在`meta.likedPostIds`中查找帖子ID。
4. 在学习者界面中，检查&#x200B;**Listed**&#x200B;下视频的&#x200B;**Like**&#x200B;控件或匹配条目。
5. 超时或出错后，请在再次尝试相同操作之前确认当前状态。

### 分页、排序、相关信息和错误

写入操作没有分页、排序或包括扩展。 响应中不会扩展帖子或录音。 管理员上下文不受支持。

| 条件 | HTTP/消息 | 恢复 |
| --- | --- | --- |
| 缺少必需的查询参数 | 400；缺少参数；source.info名称boardId或postId | [缺少查询参数](#missing-query-parameters) |
| 令牌上下文错误 | 401；未经授权的访问 | [身份验证和角色](#authentication-and-role) |
| 选择的响应字段无效 | 400；字段键/值不正确 | [字段选择](#field-selection) |
| 无法完成点赞请求 | 400；一般错误。 检查您的输入。 | [一般请求错误](#generic-request-errors) |

目标帖子由讨论区/帖子对选择，而不是仅由通道路径选择。 列出的帖子ID不是访问授权。 不要单独使用全局相似计数更改来确认呼叫者的状态；请对同一学习者使用`isLiked`。

## 终结点11

**DELETE/channels/{id}/upvote**

### 目的

从录制帖子中删除已登录学习者的赞。 这不会删除帖子、录音或频道。

| 角色 | 可用性 | OAuth范围 | 支持的比率 | 包括支持 |
| --- | --- | --- | --- | --- |
| Prime 中的讲师 | 支持 | 学习者:write | 15个请求/分钟 | 不支持 |
| 管理员 | 不支持 | 不适用 | 不适用 | 操作不可用 |

### 发送之前

1. **集成管理员：**&#x200B;确认学习者:write和学习者:read参与发现和确认工作流程。
2. **学习者：**&#x200B;识别所选频道和录制。 从通道/录制读取中获取匹配的通道ID、boardId和postId；如果需要当前的类似状态，请检查postStats。
3. 更换采样通道410、主板720和93001。 使用同一个学习者进行删除和回读。

### 参数和请求

| 参数 | 位置 | 必填项 | 默认 | 值和处理 |
| --- | --- | --- | --- | --- |
| ID | 路径 | 是 | 无 | GET/channels中的通道ID。 不用于选择帖子： `boardId`和`postId`执行此操作，并且API不检查它们是否属于此渠道 |
| boardId | 查询 | 是 | 无 | 匹配录制attributes.boardId |
| postId | 查询 | 是 | 无 | 匹配录制属性.postId |

**无正文。** 这两个查询参数都是必需的。

```http
DELETE https://learningmanager.adobe.com/primeapi/v2/channels/410/upvote?boardId=720&postId=93001
```

说明性&#x200B;**200**，而不是204，响应：

```json
{
  "data": null,
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels/410/upvote?boardId=720&postId=93001"
  }
}
```

### 确认结果

1. 为同一讨论区/帖子对和学习者阅读postStats；确认`meta.isLiked=false`。
2. 如果使用listed-post列表，请GET/channels/listed页，并确认目标帖子不再位于`meta.likedPostIds`中。
3. 在学习者界面中检查视频的&#x200B;**赞**&#x200B;控件。 不要仅从改变全球同类数量来推断成功。
4. 出现错误或超时后，请检查状态，然后重试。

### 分页、排序、相关信息和错误

没有分页、排序或包含扩展。 响应不提供任何已删除的资源或类似状态更新。 不支持管理员访问。

| 条件 | HTTP/消息 | 恢复 |
| --- | --- | --- |
| 缺少必需的查询参数 | 400；缺少参数；source.info名称boardId或postId | [缺少查询参数](#missing-query-parameters) |
| 令牌上下文错误 | 401；未经授权的访问 | [身份验证和角色](#authentication-and-role) |
| 选择的响应字段无效 | 400；字段键/值不正确 | [字段选择](#field-selection) |
| 无法完成投票 | 400；一般错误。 检查您的输入。 | [一般请求错误](#generic-request-errors) |

通道路径ID不会替换匹配板/帖子对。 从选定录制中保留这些标识符，并且不发送JSON正文以选择其他目标学习者。

## 端点12

**POST/channels/{id}/view**

### 目的

为已登录学习者提交录制帖子视图。 该事件使用当前的学习者和服务器时间；不接受客户端选择的查看时间戳或等级。

| 角色 | 可用性 | OAuth范围 | 支持的比率 | 包括支持 |
| --- | --- | --- | --- | --- |
| Prime 中的讲师 | 支持 | 学习者:write | 15个请求/分钟 | 不支持 |
| 管理员 | 不支持 | 不适用 | 不适用 | 操作不可用 |

### 发送之前

1. **集成管理员：**&#x200B;确认学习者:write和学习者:read进行标识符发现和回读。
2. **管理员：**&#x200B;通过频道界面确认频道的可见性、来源和预期视频，并&#x200B;**立即测试**。
3. **学习者：**&#x200B;从/channelsGET获取声道ID，从/channels/{id}/recordingsGET获取所选录制的boardId和postId。 替换样本410、720和93001。
4. 在您的获批准的学习者工作流程中提交实际视频视图互动的视图，而不是提交每个渠道列表请求的视图。 如果您需要前/后对比，请首先阅读学习者现有的已查看帖子条目。

### 参数和请求

| 参数 | 位置 | 必填项 | 默认 | 值和处理 |
| --- | --- | --- | --- | --- |
| ID | 路径 | 是 | 无 | GET/channels中的通道ID。 不用于选择帖子： `boardId`和`postId`执行此操作，并且API不检查它们是否属于此渠道 |
| boardId | 查询 | 否；需要请求跟踪 | 空字符串 | 匹配录制attributes.boardId |
| postId | 查询 | 否；需要请求跟踪 | 空字符串 | 匹配录制属性.postId |

**无正文。 同时发送boardId和postId。** 没有任一值的请求可以返回200而不录制视图。

```http
POST https://learningmanager.adobe.com/primeapi/v2/channels/410/view?boardId=720&postId=93001
```

说明性200响应：

```json
{
  "data": null,
  "links": {
    "self": "https://learningmanager.adobe.com/primeapi/v2/channels/410/view?boardId=720&postId=93001"
  }
}
```

### 确认结果

1. 与同一学习者一起阅读/channels/viewedGET，并在必要时翻阅结果。
2. 找到目标帖子的`meta.viewedPosts[].postId`并检查`viewedAtMs`。 如果记录了一个以前的项目，则比较返回的时间戳。
3. 如果该条目不存在或未更改，请在学习者界面中同时验证查询标识符和预期视频。 不要将POST的200响应视为已存储视图的确认。

已查看帖子响应中的说明性回读条目：

```json
{
  "data": null,
  "meta": {
    "viewedPosts": [
      {
        "postId": "93001",
        "viewedAtMs": 1795348800000
      }
    ],
    "total": 1
  }
}
```

### 分页、排序、相关信息和错误

写入操作没有分页、排序或包括扩展。 响应不包含视图事件资源、时间戳或持久性指示器。 管理员上下文无法调用操作。

| 条件 | HTTP/消息 | 恢复 |
| --- | --- | --- |
| 令牌上下文错误 | 401；未经授权的访问 | [身份验证和角色](#authentication-and-role) |
| 选择的响应字段无效 | 400；字段键/值不正确 | [字段选择](#field-selection) |
| 200响应，但没有已确认的视图条目 | 需要检查结果，不能保证成功 | [查看跟踪结果](#view-tracking-result) |

当请求仍然返回200时，可以抑制跟踪失败。 缺少boardId/postId值不是可靠的错误信号，因为它们可能会跳过跟踪。 不要将用户ID、nowMs、监视持续时间、完成状态或分级字段作为请求正文发送；此操作不接受它们。

存储的`viewedAtMs`是视图时间戳，不是完全播放或正式完成的证明。

## 排除错误

一起阅读&#x200B;**HTTP状态**、`title`和任何`source.info`。 错误主体可以使用顶级`status`、`title`、`source`和其他可选详细信息。 不要求每个响应都包含`code`，或者假设每个错误都在`meta.error`以下。

在执行任何正文、参数或分页检查之前，会先拒绝无效、过期或缺少所需作用域的令牌（具有HTTP 401和标题`Execution Error`）。 接受令牌后，格式错误的正文、缺少必需的查询参数和分页错误将作为请求错误报告。 提交注释前将检查注释文本，而写入后选择响应字段可能会失败。 如果完成时间不确定，请在重试之前检查写操作的结果。

### 身份验证和角色

**HTTP 401；标题：未经授权的访问。**

1. **开发人员：**&#x200B;检查区域主机和授权标头。 请使用目标帐户和已登录学习者的访问令牌，而不是管理上下文令牌。
2. **集成管理员：**&#x200B;打开&#x200B;**应用程序**，检查应用程序的选定范围，并确认学习者:read或学习者:write进行预期操作。 写入和确认工作流需要两种相应的授权。
3. **开发人员：**&#x200B;通过正常的OAuth工作流程获取或授权正确的学习者上下文令牌，然后重试相应的请求。 更改API参考中的角色选择器不会更改令牌的权限。
4. **管理员，当内容访问也需要检查时：**&#x200B;检查&#x200B;**频道设置**、频道的&#x200B;**对学习者可见**&#x200B;设置以及目标视频中预期的学习者。

管理员的内容检查不会修复格式不正确、已过期或上下文错误的令牌。 作者无法覆盖OAuth授权，或使这些端点支持管理员访问权限。

### 注释文本

**HTTP 400；标题：请求错误。 检查url、参数和标头； source.info：需要注释文本。**

缩写的错误正文：

```json
{
  "title": "Bad request. Check url, params and headers",
  "source": {
    "info": "Comment text is required"
  }
}
```

1. **开发人员：**&#x200B;使用Content-Type： application/json和包含顶级文本的JSON对象。
2. **开发人员：**&#x200B;提供一个非空的JSON字符串。 如果隐藏了文本值，请删除数据/类型/属性包装器。
3. **开发人员：**&#x200B;检查文本是否不仅仅是空格。 请勿使用null或其他JSON类型来替代注释文本。
4. **开发人员：**&#x200B;根据预期的测试帐户板/帖子对重新发送更正后的请求，然后在评论阅读或学习者讨论中确认。

管理员、作者或集成管理员UI设置均无法修复缺失或空白的请求文本。 学习者的&#x200B;**开始讨论**&#x200B;部分可以确认目标视频，但不会更正API正文。

### JSON身体

**HTTP 400；标题：为属性/正文提供的格式无效，请检查您的输入负载。**

1. **开发人员：**&#x200B;确认正文是有效的JSON，带有引号的属性名和字符串值，没有尾随逗号，没有编程语言注释。
2. **开发人员：**&#x200B;在[注释创建](#endpoint-5)下使用准备粘贴的平面对象，而不是JSON数组或JSON:API封套。
3. **开发人员：**&#x200B;设置内容类型： application/json。 将路径/查询标识符保留在文本正文之外。
4. **开发人员：**&#x200B;更正负载并再次测试。 如果之前进行的另一次尝试超时，请首先检查讨论以避免重复评论。

管理员或作者UI的任何更改都不会修复无效的JSON。 应用程序范围不更正正文语法；开发人员拥有此修复。

### 媒体类型

**HTTP 400；标题：不支持的媒体类型。**

1. **开发人员：**&#x200B;使用Accept： application/vnd.api+json；charset=UTF-8请求记录的响应类型。
2. **开发人员：**&#x200B;对于/channels/{id}/commentsPOST，请发送Content-Type： application/json。
3. **开发人员：**&#x200B;使五个无主体参与操作不受发明的JSON请求正文限制。
4. **开发人员：**&#x200B;在测试帐户中重复格式正确的请求；在适当位置执行写操作的回读检查。

管理员、作者或集成管理员帐户设置均不会更改所需的介质类型。 更正请求标头，而不是更改内容权限。

### 分页和数字输入

**HTTP 400；数值格式失败可能使用一般错误。 检查您的输入。 有错误的页面[限制]可以使用超出页面限制。**

1. **开发人员：**&#x200B;对四个分页操作使用纯限制和偏移。 删除页面[限制]、页面[偏移]和页面[光标]。 他们不会选择这些页面。
2. **开发人员：**&#x200B;使用限制1-500和实际非负偏移量发送整数。 非整数或超出范围的整数文本不是有效的请求值。
3. **开发人员：**&#x200B;在提供的位置检查meta.limit和meta.offset，或跟踪已应用/已查看列表的请求限制。 纯负偏移量变为0；它不会在第一页之前请求页面。
4. **开发人员：**&#x200B;高级偏移发生在小页面步骤中，并在返回空页面时停止。 避免可能导致溢出偏移算术的极端偏移。

没有管理员或作者UI控件可以固定请求参数名称或提高通道分页限制。 特别是，超出页数限制[限制]=20的页数限制并不表示正确的纯限制上限为10。

### 字段选择

**HTTP 400；标题：字段键不正确或字段值不正确。**

1. **开发人员：**&#x200B;使用正确的选择器模型，如字段[通道]、字段[通道录制]或字段[通道注释]。
2. **开发人员：**&#x200B;从第6部分中选择确切的字段名称。 请勿将属性ID转换为关系路径，并且不希望字段过滤元数据列表。
3. **开发人员：**&#x200B;先在GET上测试选择器，然后再将其附加到写入操作中。 在下次操作需要时，保留boardId、postId和sourceKey。
4. **开发人员：**&#x200B;如果写入操作返回字段选择错误，请在重试之前检查生成的订阅（如、注释或视图）。 可能已发生更改。

管理员或作者设置均不会创建未记录的响应字段。 开发人员拥有选择器和响应导航；额外的OAuth授权不会更正拼写错误的字段。

### 服务不可用

**HTTP 503；标题：服务不可用。**

1. **开发人员：**&#x200B;确认区域主机和预期的终结点。 在重复读取之前暂停；不要将503解释为对象不存在的证明。
2. **开发人员：**&#x200B;通过/channelsGET重新获取频道ID，并在这些读取可用时，通过/channels/{id}/recordingsGET重新获取其录制标识符。
3. **管理员：**&#x200B;检查&#x200B;**通道设置**、目标通道的可见性、源URL和同步设置。 使用&#x200B;**立即测试**&#x200B;并确认目标源视频仍然可用。
4. **学习者和管理员：**&#x200B;在学习者频道界面中查看同一视频。 必要时恢复目标源配置；不要仅为了防止错误而扩大访问范围。
5. **开发人员：**&#x200B;如果失败仍然存在，请联系支持人员，并提供密文请求详细信息、响应状态/标题和可用的请求标识符。 对于失败的写入，请在再次尝试之前检查其结果。

集成管理员可以在需要时确认应用程序/令牌设置，但源/视频检查不会修复无效令牌。 作者不会管理渠道源或覆盖应用程序权限。

### 一般请求错误

**请求可以返回HTTP 400，但出现一般错误。 检查您的输入。 或出现了内部错误。 订阅请求也可以返回HTTP 500，但出现内部错误。 使用实际返回的HTTP状态。**

1. **开发人员：**&#x200B;检查方法、区域路径、支持的参数名称和请求格式。 将平面文本正文仅用于注释，而不用于其他预订写入的正文。
2. **开发人员：**&#x200B;获取新的渠道和录制标识符。 确认boardId和postId属于为此工作流选择的录制；不要替换生成的录制资源ID。
3. **学习者：**&#x200B;打开预期的频道/视频并检查相关订阅、Like控件或开始讨论结果，然后重试写入。
4. **管理员，当目标内容不可用时：**&#x200B;检查&#x200B;**通道**、可见性、源设置和&#x200B;**立即测试**。 作者的角色不会修复渠道可用性或授权API操作。
5. **集成管理员，当令牌上下文或授权需要检查时：**&#x200B;检查&#x200B;**应用程序**&#x200B;和有效学习者授权。 不要假设一般性错误意味着需要更多权限。
6. **开发人员：**&#x200B;如果支持的请求和目标正确但错误仍然存在，请与支持人员共享已标记为密文的详细信息。 避免在结果不确定时重复写作。

一般标题不能确定一个特定原因。 写入后出现响应字段错误是首先检查结果的另一个原因。

### 缺少查询参数

**HTTP 400；标题：缺少参数；source.info标识boardId或postId。**

缺少的板ID的缩写示例：

```json
{
  "title": "Missing Parameter",
  "source": {
    "info": "boardId"
  }
}
```

1. **开发人员：**&#x200B;读取报告的参数名称，然后发送boardId和postId以获取POST/资源DELETE/channels/{id}/upvote。
2. **开发人员：**&#x200B;从所选频道或录制属性中获取boardId，并从/channels/{id}/recordingsGET获取postId。 如果postId为空，请将匹配的boardId/sourceKey与postStats一起使用，仅在返回时才使用meta.postId 。
3. **开发人员：**&#x200B;将标识符放入查询中而非JSON正文，并保留/channels中的GET路径ID。
4. **开发人员：**&#x200B;测试更正后的请求，并通过postStats向同一学习者确认isLixed。

管理员、作者或集成管理员UI设置均不提供缺少的查询参数。 如果视频本身不可用，管理员可以使用&#x200B;**立即测试**&#x200B;检查其声道源，但这与更正请求是分开的。

### 读取为空或不完整

**200响应仍然需要内容或响应导航检查。**

1. **开发人员：**&#x200B;读取了正确的信封：资源的data[]，自动录制资源的data[]，以及点赞/查看的ID和统计信息的元数据。 不将数据:null解释为缺少对象错误。
2. **开发人员：**&#x200B;使用干净的调用或支持的普通分页值。 确认所选的声道ID及其匹配的录音板/帖子标识符。
3. **管理员：**&#x200B;检查频道功能、**学习者可见**、源内容和&#x200B;**立即测试**。 API中可以存在活动声道，而无需填充录制集。
4. **学习者：**&#x200B;检查同一视频及其讨论。 修正的first-20评论结果不是完整的讨论导出。
5. **开发人员：**&#x200B;将没有返回的信息与没有活动区分开来。 没有meta.postId的统计信息无法解析，记录总计只能描述当前页，并且自动活动信息可能不完整。

不要提供使用编造标识符的参与写入，或者将缺少链接视为相关对象不存在的证明。

### 查看跟踪结果

**POST/channels/{id}/view可以返回200，而没有存储的视图。**

1. **开发人员：**&#x200B;从所选录制中发送非空的讨论区ID和postId。 仅通道ID、缺少的查询值或发明的正文不会请求预期的跟踪。
2. **开发人员：**&#x200B;已使用同一学习者阅读/channels/viewedGET。 翻阅结果并查找目标postId及其viewedAtMs。
3. **学习者和管理员：**&#x200B;确认可在渠道中打开预期的视频。 管理员检查可见性/源配置，如果内容不可用，则&#x200B;**立即测试**。
4. **开发人员：**&#x200B;如果条目仍然不存在或未更改，请在重试之前调查密文请求详细信息。 POST响应没有持久性指示器，可以抑制跟踪失败。
5. **开发人员：**&#x200B;不提供客户端选择的nowMs、userId、完成结果或等级作为正文。 视图跟踪使用当前的学习者和服务器时间。

已确认的视图时间戳不能证明已完整回放或正式完成结果。

## 重要使用说明

- **仅限学习者：**&#x200B;所有12个操作都需要学习者上下文。 管理员通过界面管理通道，而不是这些端点。
- **一个JSON正文写入：**&#x200B;注释创建使用平面文本对象并返回201。 另外五个Engagement写操作没有正文并返回200，包括两个DELETE操作。
- **正确的ID系列：**&#x200B;通道ID、录制资源ID、源录制ID、帖子ID、讨论区ID、评论ID和用户ID不可互换。 使用第5节中的发现映射。
- **未请求包含：**&#x200B;自动包含的录制未建立包含路径。 这些模型没有嵌套关系扩展或多态关系扩展。
- **普通分页：**&#x200B;使用限制/偏移。 没有链接。下一个或游标生成，并且没有页面位置是持久的同步检查点。
- **自动录制集不完整：**&#x200B;在需要更多视频时使用专用录制页面。 计数器和活动标志不是完整的导出或未读状态订阅源。
- **固定注释页：**&#x200B;仅通过此终结点检索前20个注释。 在学习者讨论中，查看第一页之外发布的评论。
- **呼叫者特定的点赞和视图：**&#x200B;这些操作不接受目标用户ID。 点赞的帖子列表比频道录制更广泛，不是访问测试。
- **写确认中没有当前状态：**&#x200B;重新读取相关资源或元数据。 订阅回复可识别meta.channel_id；upvote/comment/view回复需要单独的确认。
- **结果优先重试：**&#x200B;响应选择错误可能跟随应用的写入，并且视图失败可以通过200响应隐藏。 检查再次尝试之前的状态。
- **64位时间处理：**&#x200B;将历时毫秒视为毫秒，而不是秒或32位整数。 处理省略的时间戳属性，而不用零替换它们。

## 构建常见工作流程

### 构建所有、已订阅和点赞的视图

1. 使用普通分页读取GET/channels并保留每个通道的数据[].id、名称、boardId和isSubscribed。
2. 通过attributes.channelId关联自动提供的channelRecording对象，保留每个资源的类型/ID标识。 当需要额外视频时，检索专用录制页面。
3. 使用isSubscribed=true从通道生成&#x200B;**Subscribed**；列表请求上没有受支持的仅订阅筛选器。
4. 阅读/channels/listedGET，对其元数据列表进行分页，并将listedPostIds与可用的录制attributes.postId值进行比较。
5. 仅从匹配的可用频道录制中生成&#x200B;**点赞**。 仅点赞的ID列表不提供视频元数据或证明当前可访问性。
6. 如果需要提前参与，请读取/channels/viewedGET，并将viewedPosts[].postId与这些录制属性进行匹配。

这些调用方特定的视图不需要包含路径或用户 — 目标参数。

### 生成视频详细信息和讨论视图

1. 从GET/channels中选择一个声道ID，并从GET/channels/{id}/recordences中选择一个视频。
2. 保留录音的boardId、postId、sourceKey、播放URL和删除状态。 如果postId为空，请使用同一boardId/sourceKey通过postStats解析它；不要使用猜测的帖子ID启用写入。
3. 从meta中读取讨论区/帖子对的postStats并显示提供的计数和isListed状态。
4. 阅读该对的注释。 显示提供的文本、用户名、缩写签名和创建日期；说明通用名称回退和前20个限制。
5. 仅对具有非空URL的可用且未删除的录音使用返回的回放URL，并尊重源的访问控制。
6. 对于实际查看项目，请提交非正文视图请求，并单独确认帖子的viewedAtMs。
7. 当学习者选择发布评论时，提交一篇JSON评论，然后在阅读评论或开始讨论中确认。

以下示例使用虚构标识符阅读：

```http
GET https://learningmanager.adobe.com/primeapi/v2/channels/410/recordings?limit=20&offset=0
GET https://learningmanager.adobe.com/primeapi/v2/channels/410/postStats?boardId=720&postId=93001
GET https://learningmanager.adobe.com/primeapi/v2/channels/410/comments?boardId=720&postId=93001
```

### 确认每个项目更改

| 更改 | 回读请求 | 要确认的内容 | 学习者用户界面检查 |
| --- | --- | --- | --- |
| 订阅 | GET/channels；查找目标id | attributes.isSubscribed=true | 订阅的频道 |
| 取消订阅 | GET/channels；查找目标id | attributes.isSubscribed=false | 已从订阅中删除频道 |
| 赞 | /channels/{id}/postStats与匹配的boardId/postIdGET | meta.isListed=true；可选的listedPostIds检查 | “类似控件的视频”或“类似控件的”选项卡 |
| 移除赞 | /channels/{id}/postStats与匹配的boardId/postIdGET | meta.isListed=false；可选的listedPostIds检查 | 视频类控件 |
| 添加评论 | /channels/{id}/comments与匹配的boardId/postIdGET | 新注释文本和注释；仅前20个条目 | 视频启动讨论 |
| 轨道视图 | GET/channels/viewed | 匹配postId和viewedAtMs | 确认可以打开预期的视频； API持久性仍需要回读 |

所有确认请求都需要学习者:read和用于编写的同一学习者。 当目标不在第一页上时分页显示列表。 管理员或作者UI访问权限不会替换该学习者上下文。

### 刷新录制元数据

1. 读取当前通道列表并获取其通道ID。
2. 对于每个选定频道，使用普通限制/偏移来检索连续的专用录制页面。
3. 保留返回的记录资源ID，并按类型/ID在结果中匹配资源。 请勿通过拆分其他标识符来生成ID。
4. 用于更改页面、忽略的字段、删除的录制内容和重叠的自动活动资源。 不要将recordingCount、isNew、activityType或偏移视为更改源检查点。
5. 刷新特定于学习者的订阅（如），并将查看的元数据与共享视频显示信息分开。 请勿通过缓存泄露其他学习者的参与状态。

## 解决问题并准备启动

### 配置和请求清单

| 所有者 | 检查 | 准备时间 |
| --- | --- | --- |
| 集成管理员 | 申请登记和赠款 | 选择了所需的学习者读/写授权；管理令牌未用于渠道操作 |
| 开发人员 | 区域请求 | 授权和请求使用帐户分配的主机 |
| 管理员 | 渠道设置 | 功能已启用，预期的可见性设置，源文件已通过测试，并且视频可用 |
| 学习者和管理员 | 学习者体验 | 预期的测试学习者可以找到该频道并打开视频 |
| 开发人员 | 标识符发现 | 频道、讨论区、帖子、录音和用户ID来自记录的响应位置 |
| 开发人员 | 资源导航 | 数据、属性、包括和元是分别处理的；使用类型/id匹配 |
| 开发人员 | 分页 | 使用普通限制/偏移；遵循返回的限制；不假定存在下一个链接或光标 |
| 开发人员 | 评论请求 | 平面非空白文本JSON、application/json和201成功处理 |
| 开发人员 | 无正文写入 | 订阅、点赞和视图跟踪使用记录的路径/查询，而不使用JSON正文 |
| 开发人员 | 写入确认 | 在重试之前，系统会向同一学习者检查订阅/点赞/注释/查看结果 |
| 开发人员 | 错误处理 | 无需一个固定的错误包络，即可读取HTTP状态、标题和可选信息 |
| 开发人员 | 数字处理 | 历时毫秒和数字通道/主板ID不会强制进入32位时间戳字段 |
| 开发人员 | 隐私 | 令牌、源身份验证详细信息、个人信息和受限制的URL将从共享日志标记为密文 |

### 解决常见症状

| 症状 | 首次请求检查 | 适用的UI所有者/检查 |
| --- | --- | --- |
| 学习者导航中缺少频道 | 阅读可用频道；确认区域学习者上下文 | 管理员：渠道功能，学习者可见，且至少有一个可用视频 |
| 已返回频道，但未显示视频 | 单独包含Inspect并请求访问专用录制页面 | 管理员：源URL，立即测试，同步设置 |
| 点赞ID与视频不匹配 | 比较postId，而不是记录data.id；使用可用的记录元数据 | 学习者：点赞选项卡；管理员：预期视频可用性 |
| 注释不在API结果中 | 确认主板/帖子对，并记住前20个限制 | 学习者：开始讨论；不要重新发布重复内容 |
| 统计信息为零，没有帖子ID | 重新获取录制标识符，并在需要时使用源密钥分辨率 | 学习者：预期视频；管理员：源/视频可用性 |
| 订阅响应不显示状态 | 从渠道列表中订阅已阅读 | 学习者：“已订阅”选项卡 |
| 查看POST返回200，但未确认查看 | 发送两个boardId/postId；阅读同一学习者的已查看帖子 | 学习者/管理员：视频访问；单独调查持久性 |
| JSON、标头或查询名称无效 | 更正请求格式 | 无管理员或作者UI修复；开发人员拥有请求 |

## 常见问题解答

**管理员是否可以与admin:read或admin:write一起调用渠道API？**
数字 所有12项操作均仅供学习者使用。 管理员使用Channels界面管理渠道定义和配置。 用户在UI中的管理员角色不会更改学习者上下文令牌，并且管理员令牌不是学习者令牌超集。

**作者是否可以通过这些端点创建或配置通道？**
数字 渠道创建、来源、可视性和同步是管理员界面任务。 这些API不提供这些写入，作者权限也不对其进行授权。

**从哪里获取频道、讨论区和帖子ID？**
将/channels data[].idGET用于通道，将所选通道/recording attributes.boardId用于讨论区。 将/channels/{id}/recrementations attributes.postIdGET用于帖子。 如果postId为空但提供了sourceKey，请将该boardId/sourceKey与postStats一起使用，并在返回时读取meta.postId。 完整的地图见第5节。

**我是否需要include=recordations才能检索视频？**
数字 GET/channels会在可用时自动提供包含的录制资源。 不支持请求的包含扩展。 对连续页面使用专用录制终结点；这些操作没有讨论区、帖子、用户、嵌套或多态包含路径。

**为什么成功的响应具有数据:null？**
某些操作在元而不是资源中返回信息：已赞的ID、已查看的条目、统计信息和订阅确认。 评论、点赞和视图写入可以返回包含links.self且未创建资源的数据:null。 阅读正确的响应位置并使用相应的确认GET。

**我是否可以使用JSON:API数据/类型/属性正文来发表评论？**
数字 使用Content-Type： application/json发送包含顶级文本的平面JSON对象。 成功创建注释将返回201。 另外五位订婚作者没有身材。

**是否可以请求第2页注释或更改注释限制？**
不与此通道操作相关。 它在偏移量0处检索固定的前20条注释，并且不公开分页或排序参数。 使用学习者视频的“开始讨论”部分来确认第一条结果之外的评论；不要推测该评论未发布。

**当通道限制支持500时，为什么页[限制]=20失败？**
这些端点使用纯限制，而不是页[限制]。 页面[...]名称无法控制该页面，并且可能会触发单独的超出页面限制错误。 删除它并发送limit=20或其他受支持的纯值。

**我是否可以仅请求订阅的渠道或仅点赞带滤镜的录制？**
这些视图没有支持的筛选器。 通过将meta.lightedPostIds与可用的录制attributes.postId值进行比较，从channel isSubscribed值和Lighted生成Subscribed。 点赞的ID列表比渠道录制更广泛，并且不是权限检查。

**enabled=false是否表示通道不可见？**
而不是它本身。 活动通道可以返回enabled=false。 自动同步和学习者可见性是单独的设置；管理员会检查学习者可见性和目标源配置。

**是否零计数可证明帖子没有活动？**
数字 当未解析任何帖子时，postStats可以返回零默认值，但没有meta.postId。 重新获取标识符并确认预期的视频，而不是将该结果视为无活动证明。

**200视图响应是否证明已完整播放或完成？**
数字 在不更改200响应的情况下，可以跳过跟踪或跟踪失败。 通过/channels/viewedGET确认目标已查看帖子时间戳。 查看时间戳不会建立监视持续时间、等级或正式完成。

**是否可以使用newCount、isNew或页面偏移量作为同步检查点？**
数字 自动记录/活动信息可能不完整，重叠的资源会保留其首次出现，页面也会发生变化。 使用当前读取和有意刷新，而不是将这些值或来自其他API系列的游标视为持久的检查点。

**为什么不存在summaryLabel？**
这些响应不提供summaryLabel值。 根据提供的名称、记录元数据和计数生成显示，而不需要该字段。 从显式零、false或空字符串值中分别处理其他省略的属性。

## 其他资源

- [Adobe Learning Manager开发人员手册](https://experienceleague.adobe.com/zh-hans/docs/learning-manager/using/integration/developer-manual)
- [以管理员身份创建通道](https://experienceleague.adobe.com/zh-hans/docs/learning-manager/using/admin/create-channels)
- [以学习者身份探索渠道并与之互动](https://experienceleague.adobe.com/zh-hans/docs/learning-manager/using/learner/discover-and-engage-with-channels)
- [美国Swagger API参考](https://learningmanager.adobe.com/docs/primeapi/v2/)
- [欧盟Swagger API参考](https://learningmanagereu.adobe.com/docs/primeapi/v2/)
- [亚太地区Swagger API参考](https://learningmanagerapac.adobe.com/docs/primeapi/v2/)
- [法国Swagger API参考](https://learningmanagerfr.adobe.com/docs/primeapi/v2/)

使用您帐户所在区域的API参考，选择适当的角色，并在分配的区域主机上保留授权和请求。
