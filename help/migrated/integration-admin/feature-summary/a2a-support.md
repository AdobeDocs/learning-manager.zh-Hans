---
description: 使用Open Agent2Agent (A2A)协议，将您自己的AI助理和代理工具直接连接到Adobe Learning Manager的学习者助理功能。
jcr-language: en_us
title: A2A支持
exl-id: 888e7b3c-f22c-433a-abc7-8a51890b77bd
contentowner: mmanuel
internal-label: Learning Manager
source-git-commit: 06b32934ea1219574ed03ec605520f97f8f35d31
workflow-type: tm+mt
source-wordcount: '4195'
ht-degree: 1%
---

# Adobe Learning Manager的Agent2Agent (A2A)支持

Adobe Learning Manager通过打开的A2A协议公开学习者助理代理`almLearnerAssistant`。 任何与A2A兼容的客户端（包括您自己的自定义代理或支持的第三方AI助理）都可以发现其功能，并使用您组织现有的Adobe Learning Manager OAuth凭据直接调用它。

客服专员可以根据您公司自己的目录回答学习问题，构建个性化的多课程学习路径，并指导学习者使用Adobe Learning Manager，所有这些都通过一个可发现的标准界面完成。

## 什么是A2A，它为什么重要？

Agent2Agent (A2A)是一种开放的、供应商中立的协议，允许独立的AI代理发现彼此的能力并直接通信，而无需进行自定义的点对点集成工作。 您不必为公司使用的每个AI助理都构建一个定制的连接器，只需根据A2A协议集成一次，任何兼容A2A的客户端即可与Adobe Learning Manager的学习者助理交谈。

这意味着您组织自己的AI计划（内部助理、代理协调平台或支持的第三方工具）可以为您的人员提供与学习相关的帮助，而无需离开他们已在使用的工具。

## 您的集成可以做些什么

Adobe Learning Manager的公共代理卡宣传了三种不同的技能。 每个映射到场景背后的专用功能，但作为单个一致的代理与您公开。


### 学习问答

**answer_assistant**

根据您公司自己的Adobe Learning Manager目录（课程、认证、学习计划和工作辅助）回答事实、概念和内容相关的学习问题。 可以汇总特定项目或并排比较两项。

“Agile Foundation课程与Scrum Master认证有何区别？”

### 个性化学习路径

**learning_path_assistant**

通过引导式对话来了解学习者的目标、目标角色或技能差距，并生成保存的、结构化的多课程学习路径，而不仅仅是单次回答。

“为我担任产品经理角色做好准备”

### 操作方法指导

**knowledge_assistant**

关于使用Adobe Learning Manager本身作为学习者的分步指导 — 注册课程、跟踪进度、徽章和证书。 来源于官方Experience League文件。

“如何注册Adobe Learning Manager课程？”

## 开始使用

1. 发现客服专员卡

   从Adobe Learning Manager域的已知发现路径中获取未经身份验证的公共Agent卡。 它告诉您的A2A客户端代理的名称、技能、支持的协议版本、端点以及如何进行身份验证。

   `<your-alm-domain>`是您的组织登录的Adobe Learning Manager宿主，例如`learningmanager.adobe.com`或区域宿主，例如`learningmanagereu.adobe.com`。 使用同一主机搜索API，并从卡中获取A2A端点，而不是自己构建它。

   ```
   GET https://<your-alm-domain>/.well-known/agent-card.json
   Accept: application/json
   ```

2. 使用您的Adobe Learning Manager OAuth令牌进行身份验证

   发现后的每个调用都需要`Authorization`标头中的有效Adobe Learning Manager访问令牌。 令牌必须为&#x200B;*颁发给将由客服专员代为操作的学习者*。 如果您的组织尚未集成令牌颁发功能，请参阅[获取学习者访问令牌](#obtain-token)。

   ```
   Authorization: oauth <your-access-token>
   ```

3. 发送消息

   将JSON-RPCPOST发送到代理卡`supportedInterfaces`中的URL。 以下示例使用A2A 1.0 (`SendMessage`)。 将`SendStreamingMessage`与`Accept: text/event-stream`一起使用，以增量方式接收答案。 旧版A2A 0.3客户端可继续使用`message/send` / `message/stream`。

   ```
   POST <endpoint from supportedInterfaces>
   Content-Type: application/json
   Accept: application/json
   A2A-Version: 1.0
   Authorization: oauth <your-access-token>
   
   {
     "jsonrpc": "2.0",
     "id": "<unique-request-id>",
     "method": "SendMessage",
     "params": {
       "message": {
         "messageId": "<unique-message-id>",
         "role": "ROLE_USER",
         "parts": [{ "text": "What courses are available on leadership?" }]
       }
     }
   }
   ```

4. 阅读答案并保持对话

   按顺序加入代理的文本，显示引文，并在代理等待输入时发送具有返回的`contextId`和`taskId`的跟进。

## 客服专员卡、技能和扩展卡

位于`/.well-known/agent-card.json`的代理卡是公共卡，不需要令牌。 对其进行缓存，但请定期或在播发的端点停止工作时刷新它，因此端点和功能更改不需要客户端版本。 忽略不认识的域。

| 字段 | 包含的内容 |
| --- | --- |
| `name` | `almLearnerAssistant` |
| `supportedInterfaces[]` | 每个协议版本都有一个条目，每个条目包含`url`、`protocolBinding` (`JSONRPC`)和`protocolVersion` （`1.0`和`0.3`）。 两个条目当前都指向同一URL；请选择与您的客户端版本匹配的一个。 |
| `capabilities` | `streaming: true`, `extendedAgentCard: true`. 不播发推送通知。 |
| `defaultInputModes` | `text/plain`，`application/json` （JSON用于[学习对象引用](#entities)） |
| `defaultOutputModes` | `text/plain`（引用等结构化数据作为JSON数据部分提供） |
| `securitySchemes` / `securityRequirements` | 使用Adobe Learning Manager访问令牌进行HTTP `bearer`身份验证 — 请参阅[身份验证](#auth)。 方案当前还包含`bearerFormat: "JWT"`；Adobe Learning Manager访问令牌是&#x200B;**不透明字符串，而不是JWT**，因此不要将它们解码或验证为JWT。 |
| `skills[]` | 以下三种技能，每种技能都有`id`、`name`、`description`、`tags`和`examples`。 该扩展卡列出了为已登录学习者帐户启用的技能。 |

| 技能ID | 姓名 | 将其用于 |
| --- | --- | --- |
| `answer_assistant` | 应答助手 | 根据您的目录提出学习问题；按主题、技能或角色查找内容；总结一个学习对象或比较两个或更多学习对象。 |
| `learning_path_assistant` | 学习路径助手 | 多轮对话，通过构建个性化、多课程学习路径来实现目标或角色。 |
| `knowledge_assistant` | 知识助理 | 如何将Adobe Learning Manager *用作学习者*（注册、进度、徽章、证书、导航），源自Experience League。 不适用于管理员、作者或经理任务。 |

**你没有选择技能。** 每个请求转到同一个端点。 客服专员会读取学习者的最新消息和对话历史记录，并将其路由到正确的功能。 准确无误地转发学习者的词语 — 请勿添加路由说明，如“将此发送给学习路径助手”。

### 公共卡与扩展（已验证）卡

由于`capabilities.extendedAgentCard`是`true`，因此经过身份验证的客户端可以使用学习者的令牌在代理终结点上调用`GetExtendedAgentCard` (A2A 1.0)：

```
{ "jsonrpc": "2.0", "id": "<unique-request-id>", "method": "GetExtendedAgentCard", "params": {} }
```

|  | 公共卡 | 扩展卡 |
| --- | --- | --- |
| 如何获取 | `GET /.well-known/agent-card.json`，无令牌 | 具有学习者访问令牌的`GetExtendedAgentCard` |
| 列出的技能 | 有关学习者助理功能的一般说明 | 仅针对学习者帐户启用的功能 |
| 将其用于 | 登录前发现 | 确定学习者登录后要提供的功能 |

扩展卡中的技能`id`、`name`、`description`、`tags`和`examples`可能与公共卡不同，并且它们可以在帐户之间不同。 这是预期的。 身份验证后，请使用扩展卡，不要对公共卡中的技能ID进行硬编码。 技能是信息性的：请求始终转到同一端点，而代理会进行路由。

## 身份验证 {#auth}

| 属性 | 值 |
| --- | --- |
| 标题 | `Authorization: oauth <access-token>` （推荐）。 还接受`Authorization: Bearer <access-token>`，与代理卡中播发的HTTP持有者方案相匹配。 |
| 令牌类型 | 使用该助理的用户的&#x200B;**学习者** （用户 — 上下文）访问令牌。 客服专员使用学习者的目录可见性、注册情况和保存的学习路径回答该学习者。 |
| 令牌格式 | 不透明字符串。 将其视为机密，并且不要尝试解析它（代理卡的`bearerFormat: "JWT"`提示不适用）。 |
| 令牌源 | 您的帐户中的Adobe Learning Manager OAuth应用程序 — 请参阅[获取学习者访问令牌](#obtain-token) |
| 谁是来电者？ | 帐户和学习者&#x200B;**仅**&#x200B;使用访问令牌。 标头或请求正文中不需要任何帐户或用户标识符，发送的任何请求都将被忽略。 |
| 发现 | `/.well-known/agent-card.json`不需要任何令牌。 |

**正在处理过期的令牌。** 身份验证失败返回&#x200B;**HTTP 401**，而不是JSON-RPC错误。 响应正文取决于令牌被拒绝的原因：

| 情景 | 401正文 |
| --- | --- |
| 没有`Authorization`标头，或者值不是格式良好的标记 | HTML错误页(`Content-Type: text/html`) |
| 格式良好的令牌，已过期、已撤销或不明 | JSON (`Content-Type: application/json`)，例如`{"status":"UNAUTHORIZED","title":"Execution Error","source":{"info":"Invalid token", ...}}` |

这同样适用于流请求：401作为常规HTTP响应返回，而不是作为流事件返回。 仅基于状态代码制定逻辑：在任意401上，刷新或重新获取令牌，然后重试请求一次。 如果重试也返回401，请停止并要求学习者重新登录。 由于标头缺失或格式错误导致的401无法通过刷新来修复，因此请检查标头的构建方式。 不解析正文或依赖于其字段，并且不依赖于是否存在`WWW-Authenticate`标头。

切勿将浏览器Cookie、浏览器会话凭据或其他浏览器生成的标头复制到A2A集成中，切勿使用硬编码令牌，切勿将令牌写入日志或将其放入URL中。 学习者注销或切换帐户时，请清除其任何缓存的扩展卡和对话状态。

### 获取学习者访问令牌 {#obtain-token}

A2A端点使用标准Adobe Learning Manager OAuth 2.0授权代码流。 所有OAuth URL均使用与代理信息卡相同的`<your-alm-domain>`。 完整详情载于[开发人员手册](https://experienceleague.adobe.com/zh-hans/docs/learning-manager/using/integration/developer-manual)。

1. **注册应用程序。** 集成管理员在Adobe Learning Manager中创建应用程序(*Integration Admin → Applications → Register*)，其中具有您的重定向URL以及作用域`learner:read`和`learner:write`。 更改学习者数据的操作需要`learner:write`，例如保存个性化的学习路径。 注意`client_id`和`client_secret`。
2. **发送学习者以供登录。**

   ```
   GET https://<your-alm-domain>/oauth/o/authorize?client_id=<client_id>&redirect_uri=<redirect_uri>&state=<random>&scope=learner:read,learner:write&response_type=CODE
   ```

   登录后，学习者将重定向到具有`code`的`redirect_uri`。 检查`state`是否匹配。
3. **交换令牌**&#x200B;的代码（服务器端）：

   ```
   curl -X POST 'https://<your-alm-domain>/oauth/token' \
     --data-urlencode 'client_id=<client_id>' \
     --data-urlencode 'client_secret=<client_secret>' \
     --data-urlencode 'code=<code>'
   ```

   响应包含`access_token`、`refresh_token`和`expires_in`（秒）。 安全存储该学习者的刷新令牌。
4. **在到期之前或到期时刷新**（以及代理提供的任何HTTP 401上的刷新）：

   ```
   curl -X POST 'https://<your-alm-domain>/oauth/token/refresh' \
     --data-urlencode 'client_id=<client_id>' \
     --data-urlencode 'client_secret=<client_secret>' \
     --data-urlencode 'refresh_token=<refresh_token>'
   ```

   使用响应中的`expires_in`安排下一次刷新，而不是假定使用固定的生存期。 如果刷新失败，请再次通过登录向学习者发送。

保留`client_secret`并刷新服务器上的令牌。 仅用于快速测试，集成管理员可以从&#x200B;*用于测试和开发的开发人员资源→访问令牌*&#x200B;生成一个生命周期短的学习者令牌；请勿在生产中使用这些令牌。

## 协议版本（1.0和0.3）

同一端点同时适用于两个版本。 版本由`A2A-Version`请求标头选择：为A2A 1.0发送`A2A-Version: 1.0`；没有标头或带有`A2A-Version: 0.3`的请求将被视为A2A 0.3。 在对话中一致使用一个版本。 新集成应使用1.0；出于兼容性考虑，会提供对0.3的支持，并且可能会在未来版本中撤消。

| 概念 | 建议使用A2A 1.0 | A2A 0.3（旧版） |
| --- | --- | --- |
| 版本标题 | `A2A-Version: 1.0` | 忽略 |
| 发送（阻止） | `SendMessage` | `message/send` |
| 发送（流式传输） | `SendStreamingMessage` | `message/stream` |
| 获取/取消任务 | `GetTask`, `CancelTask` | `tasks/get`, `tasks/cancel` |
| 用户角色 | `"role": "ROLE_USER"` | `"role": "user"` |
| 文本部分 | `{"text": "..."}` | `{"kind": "text", "text": "..."}` |
| JSON数据部分 | `{"data": {...}, "mediaType": "application/json"}` | `{"kind": "data", "data": {...}}` |
| 流事件包装器 | `result.task`, `result.statusUpdate`, `result.artifactUpdate` | `result.kind` = `task`, `status-update`, `artifact-update` |
| 任务状态 | `TASK_STATE_WORKING`、`TASK_STATE_INPUT_REQUIRED`、`TASK_STATE_COMPLETED`、... | `working`、`input-required`、`completed`、... |
| 非流式响应 | `result.task`中的任务 | 任务直接位于`result`中，带有`"kind": "task"`；消息带有`"kind": "message"` |
| 扩展代理卡 | `GetExtendedAgentCard` | `agent/getAuthenticatedExtendedCard` |
| 拐弯结束 | 状态为`TASK_STATE_COMPLETED`、`TASK_STATE_INPUT_REQUIRED`、`TASK_STATE_FAILED`、`TASK_STATE_CANCELED`或`TASK_STATE_REJECTED`的状态更新；然后流关闭 | `"final": true`的状态更新 |

本页其余部分显示A2A 1.0示例；将上面的映射应用于0.3。

## 发送请求

### 流式传输请求

```
curl --no-buffer '<endpoint from supportedInterfaces>' \
  --request POST \
  --header 'Authorization: oauth <access-token>' \
  --header 'Content-Type: application/json' \
  --header 'Accept: text/event-stream' \
  --header 'A2A-Version: 1.0' \
  --data-raw '{
    "jsonrpc": "2.0",
    "id": "<unique-request-id>",
    "method": "SendStreamingMessage",
    "params": {
      "message": {
        "messageId": "<unique-message-id>",
        "contextId": "<contextId from a previous turn, or omit>",
        "role": "ROLE_USER",
        "parts": [{ "text": "<learner message>" }]
      }
    }
  }'
```

### 非流式传输请求

使用`"method": "SendMessage"`和`Accept: application/json`。 完成转换后，调用将返回。 应答通常需要5-30秒，因此请将客户端超时设置为至少120秒。

### 请求字段

| 字段 | 必填项 | 备注 |
| --- | --- | --- |
| `id` | 是 | JSON-RPC请求id。 每个请求的新值。 |
| `message.messageId` | 是 | 每个轮转具有唯一的新值。 |
| `message.role` | 是 | `ROLE_USER` |
| `message.parts` | 是 | 一个包含学习者消息的文本部分，以及一个用于学习对象引用的可选JSON数据部分。 其它零件类型（文件、图像、原始字节）将被拒绝。 |
| `message.contextId` | 否 | 在第一个回合中省略 — 客服专员创建并返回第一个回合。 在每次后续操作中发送它。 |
| `message.taskId` | 否 | 发送它以应答正在等待输入的任务(`INPUT_REQUIRED`)。 从不发送已完成任务的ID。 |
| `configuration` | 否 | 可选的A2A 1.0请求配置。 `historyLength`限制返回的`history` （`0`返回无）。 `returnImmediately: true`使`SendMessage`立即返回并执行`TASK_STATE_WORKING`任务，然后您再用`GetTask`进行轮询。 忽略`acceptedOutputModes`（输出始终为文本加上JSON数据部分）。 0.3字段`blocking`对1.0请求没有影响。 |

## 对话、任务和任务状态

在&#x200B;**对话** (`contextId`)中将工作作为&#x200B;**任务** (`taskId`)处理。 一个对话可以包含许多任务，一个任务在等待输入时可以跨越多个轮回。 在流响应的第一个事件中返回两个ID，在非流响应在`result.task`中返回两个ID。

| 状态 | 含义 | 客户应如何操作 |
| --- | --- | --- |
| `TASK_STATE_WORKING` | 答案正在生成。 | 继续看直播。 |
| `TASK_STATE_COMPLETED` | 轮到你了。 | 显示答案。 若要跟进，请发送一封具有相同的`contextId`和&#x200B;**否** `taskId`的新邮件。 |
| `TASK_STATE_INPUT_REQUIRED` | 客服专员向学习者询问了问题并正在等待（在学习路径对话中很常见）。 | 显示问题。 使用相同的`contextId` **和** `taskId`发送学习者的回复。 |
| `TASK_STATE_FAILED` / `TASK_STATE_REJECTED` / `TASK_STATE_CANCELED` | 这个拐弯在没有回答的情况下结束了。 | 显示错误并允许学习者重试。 |
| 其他状态（例如`TASK_STATE_AUTH_REQUIRED`、`TASK_STATE_UNSPECIFIED`） | 此代理当前未使用。 | 如果收到，请将其视为转弯的结尾并显示错误。 |

仅包含`contextId`的跟进仍会保留对话历史记录，但会开始新任务。 `TASK_STATE_COMPLETED`是一轮对话的结束，不一定是多轮对话的结束。

您可以在以后使用`GetTask` (`{"id": "<taskId>"}`)获取任务，这将返回具有完整`history`和`artifacts`的任务。 如果只需要当前状态，请添加`"historyLength": 0`： `history`则为空或不存在。 取消具有`CancelTask` (`{"id": "<taskId>"}`)的正在运行的任务；它将返回具有`TASK_STATE_CANCELED`的任务。

**响应形状因方法而异。** `GetTask`和`CancelTask`在`result`中直接&#x200B;*返回任务*。 `SendMessage`在`result.task`中包装它：

```
// GetTask / CancelTask
{ "jsonrpc": "2.0", "id": "1",
  "result": { "id": "<taskId>", "contextId": "<contextId>", "status": { "state": "TASK_STATE_COMPLETED" }, "history": [ … ], "artifacts": [ … ] } }

// SendMessage
{ "jsonrpc": "2.0", "id": "1", "result": { "task": { "id": "<taskId>", … } } }
```

要从`GetTask`结果（例如`returnImmediately: true`之后）生成答案，请参阅读取非流式处理响应。

## 正在读取流式传输响应

响应为服务器发送的事件。 每个事件都是一个以`data:`开头的行，其中包含一个JSON-RPC响应；事件由空白行分隔。 事件可以使用`\r\n`行尾 — 将`\n\n`和`\r\n\r\n`都处理为分隔符。 网络读取可以拆分或合并事件，以便缓冲器到完整的事件为止，然后解析其JSON。

在下面的缩写示例中，长事件被包装，`…`标记省略的内容以提高可读性。 在线上，每个事件都是一个`data:`行，其中包含完整的JSON。

```
data: {"jsonrpc":"2.0","id":"1","result":{"task":{"id":"<taskId>","contextId":"<contextId>","status":{"state":"TASK_STATE_WORKING"}}}}

data: {"jsonrpc":"2.0","id":"1","result":{"statusUpdate":{"taskId":"<taskId>","contextId":"<contextId>",
       "status":{"state":"TASK_STATE_WORKING","message":{"messageId":"…","role":"ROLE_AGENT",
       "parts":[{"text":"The following"}],
       "metadata":{"isFullResponse":false,"respondingEntity":["…"]}}}}}}

data: {"jsonrpc":"2.0","id":"1","result":{"statusUpdate":{… "parts":[{"text":" courses are available"}] …}}}

data: {"jsonrpc":"2.0","id":"1","result":{"artifactUpdate":{"taskId":"<taskId>","artifact":{"artifactId":"…","name":"citations",
       "parts":[{"data":{"metadata":{"1":[{"lo_id":"1234567","lo_type":"course","lo_name":"…"}]}}}],
       "metadata":{"isFullResponse":false}}}}}

data: {"jsonrpc":"2.0","id":"1","result":{"statusUpdate":{"taskId":"<taskId>","contextId":"<contextId>",
       "status":{"state":"TASK_STATE_COMPLETED","timestamp":"…"}}}}
```

### 生成答案文本

1. 每个`statusUpdate`消息都包含一小段&#x200B;**答案**（几个字）。 在到达顺序中附加`text`部件。
2. **跳过`metadata.isFullResponse`为`true`的消息中的文本和结构化帧。** 在轮转结束时，代理会重新发送应答的合并副本；如果附加此副本，则会显示两次应答。 （副本也可以为空。）
3. **始终合并`citations`个伪像，包括那些具有由标记编号键入的`isFullResponse: true`、**&#x200B;的伪像。 合并的副本将重复您可能已经拥有的引用，按键合并将删除重复项。 某些响应在合并副本中&#x200B;*仅*&#x200B;引用内容，因此跳过该响应将丢失引用内容。 请参阅[引用次数](#structured)。
4. 某些状态更新的`message`为空 — 请忽略它们。
5. 包含`"type": "reasoning"`的数据部分是关于代理正在执行的操作的进度说明。 将`text`显示为进度指示器，或忽略它们；它们不是答案的一部分。 示例： `{"type": "reasoning", "reasoningType": "thinking", "text": "Searching for the right courses…"}`。 `reasoningType`是信息性的，可能会显示新值。
6. 在协议版本中列出的任一转弯结束状态中，转弯结束时会出现状态更新；流随后关闭。

## 正在读取非流式响应

当轮转完成后，`SendMessage`返回`result.task`（缩写；省略`messageId`和`artifactId`等字段，并且`…`标记省略的内容）：

```
{
  "jsonrpc": "2.0",
  "id": "1",
  "result": {
    "task": {
      "id": "<taskId>",
      "contextId": "<contextId>",
      "status": { "state": "TASK_STATE_COMPLETED", "timestamp": "…" },
      "history":   [ { "role": "ROLE_AGENT", "parts": [{ "text": "The following" }], "metadata": { "isFullResponse": false } },
                     { "role": "ROLE_AGENT", "parts": [{ "text": " courses are" }],  "metadata": { "isFullResponse": false } },
                     {},
                     … ],
      "artifacts": [ { "name": "citations", "parts": [ { "data": { "metadata": { "1": [ … ] } }, "mediaType": "application/json" } ],
                       "metadata": { "isFullResponse": true } } ]
    }
  }
}
```

在`status.message`中，答案是&#x200B;**不是**。 以与流式处理相同的方式生成它：按顺序加入`history`中`ROLE_AGENT`项的`text`部分，跳过包含`metadata.isFullResponse: true`项和空项的项（`history`可以包含空的`{}`对象，不包含`role`或`parts`）。 从&#x200B;**每** `citations`个项目读取一次引文，按引文编号合并。 在非流式处理响应中，引文对象通常都包含`isFullResponse: true`，因此&#x200B;**不要跳过它们**，否则答案将没有源。

**多轮转任务。** 当您回复正在等待输入的任务（同一`taskId`）时，返回的`history`仍包含该任务较早轮次的代理消息。 不包含学习者自己的消息。 要仅显示新答案，请记住该任务的前一个响应具有多少`history`个条目，并只处理该位置之后的条目。

## 引用和结构化数据

### 引文

应答文本包含标记，如`[^1]`或`[^8][^9]`。 每个标记都通过名为`citations`的人工因素解析。 其数据部分将标记编号映射到源的&#x200B;**数组**（一个标记可以引用多个源）。 在流式传输时，引文通常到达两次：一次作为应答流，另一次在合并副本(`isFullResponse: true`)中。 在非流式处理响应中，它可能仅在合并副本中显示&#x200B;*仅*。 始终处理每`citations`个伪像，而不管`isFullResponse`（由标记编号键入），因此重复项目折叠且不会丢失任何内容。

源字段取决于答案的根据：

| 应答类型 | 源字段 | 如何显示 |
| --- | --- | --- |
| 目录内容（课程、学习计划、认证、工作辅助） | `lo_id`, `lo_type`, `lo_name` | 显示`lo_name`。 有关更多详细信息，请调用`GET /primeapi/v2/learningObjects/{lo_type}:{lo_id}` （例如`course:1234567`）。 请注意，`lo_id`是数字字符串（例如`"1234567"`），而实体引用使用前缀形式。 |
| 操作方法指导(Experience League) | `document_name`, `document_url`, `url`, `document_id` | 显示`document_name`；链接到`document_url` （后备`url`）。 其中之一可以是`null` — 显示没有链接的名称。 |

```
{ "artifactUpdate": { "taskId": "<taskId>", "contextId": "<contextId>",
  "artifact": { "artifactId": "…", "name": "citations",
    "parts": [ { "data": { "metadata": {
      "1": [ { "lo_id": "1234567", "lo_type": "course", "lo_name": "Introduction to Data Analytics" } ]
    } } } ] } } }
```

引用数据部分可能包含`"mediaType": "application/json"`，也可能不包含；用项目名称`citations`而不是用`mediaType`标识它们。 将引文中的任何其他字段视为内部字段，不显示它们。

### 结构化帧

除了文本和引用之外，代理还可以将结构化帧作为状态消息中的JSON数据部分或命名对象发送。 在对象`name`上或`data.type`上调度，并按文本和帧到达的顺序保持它们。 忽略无法识别的类型。 在轮转末尾的合并`isFullResponse: true`副本中也会重复帧；跳过该副本与跳过文本一样，可避免将其显示两次。 （引文除外 — 见上文。）

| 类型 | 其中 | 目的 |
| --- | --- | --- |
| `citations` | 对象名称 | 应答标记的来源（上文） |
| `reasoning` | 状态消息中的数据部分 | 进度说明（可选以显示）： `{"type": "reasoning", "reasoningType": "…", "text": "…"}` |
| `TOPIC_TREE_CARD` | 状态消息中的数据部分 | 学习路径的建议主题，供学习者确认或更改 |
| `LEARNING_PATH` | 状态消息中的数据部分 | 生成的学习路径 |
| `PERSONALIZED_PATH_SAVED` | 状态消息中的数据部分 | 确认已保存路径 |

## 询问特定学习对象

要总结、询问或比较特定的学习对象，请先使用Adobe Learning Manager search API标识这些对象，然后在消息中使用占位符`{1}`、`{2}`、...以及定义每个占位符的JSON数据部分引用它们。

### &#x200B;1. 查找学习对象

```
curl --get 'https://<your-alm-domain>/primeapi/v2/search' \
  --header 'Authorization: oauth <access-token>' \
  --data-urlencode 'query=<search text>' \
  --data-urlencode 'page[limit]=5' \
  --data-urlencode 'autoCompleteMode=true' \
  --data-urlencode 'sort=relevance' \
  --data-urlencode 'matchType=phrase' \
  --data-urlencode 'filter.loTypes=course,learningProgram,certification,jobAid' \
  --data-urlencode 'filter.ignoreEnhancedLP=false' \
  --data-urlencode 'filter.snippetTypes=courseName,lpName,certificationName,jobAidName' \
  --data-urlencode 'include=model.instances' \
  --data-urlencode 'persistSearchHistory=false' \
  --data-urlencode 'highlightResults=false'
```

仅需要`query`，而获取`instanceId`需要`include=model.instances`。 其他参数是面向学习者的选择器的建议设置： `filter.loTypes`/`filter.snippetTypes`将结果限制为受支持的学习对象类型及其名称，`autoCompleteMode`和`matchType=phrase`调整匹配以预先键入内容，`persistSearchHistory=false`将这些查找保留在学习者的搜索历史记录之外。

| 实体字段 | 从搜索响应中获取 | 示例 |
| --- | --- | --- |
| `loId` | `data[].relationships.model.data.id` （后备`data[].id`） | `course:1234567` |
| `loType` | `data[].attributes.modelSubType` | `course` |
| `name` | `data[].attributes.name` | Data Analytics简介 |
| `instanceId` | 查找包含`type: "learningObject"`且与`loId`相同的`id`的`included[]`条目。 其`relationships.instances.data[].id`值标识其实例。 在具有`type: "learningObjectInstance"`的`included[]`项中查找这些ID，并首选具有`isDefault: true`和`state: "Active"`的ID。 建议但可选：如果没有默认活动实例，请使用任何活动实例或省略`instanceId`；代理仍然从学习对象中进行应答。 | `course:1234567_7654321` |

### &#x200B;2. 在消息中引用它

```
"message": {
  "messageId": "<unique-message-id>",
  "contextId": "<contextId, or omit>",
  "role": "ROLE_USER",
  "parts": [
    { "text": "Summarize {1}." },
    { "mediaType": "application/json",
      "data": { "entities": {
        "1": { "type": "LO", "loId": "course:1234567", "loType": "course",
               "instanceId": "course:1234567_7654321",
               "name": "Introduction to Data Analytics" } } } }
  ]
}
```

文本中的每个占位符在`entities`中都必须有一个匹配的键。 其他示例：“必须具备{1}哪些条件？”、“完成{1}后我学到了什么？”、“解释来自{1}的主题。”、“创建基于{1}的修订计划。”

### &#x200B;3. 比较两个学习对象

在同一数据部分中，每个学习对象使用一个键：

```
"parts": [
  { "text": "Which of {1} and {2} is more suitable if I want to learn advanced computer architecture?" },
  { "mediaType": "application/json",
    "data": { "entities": {
      "1": { "type": "LO", "loId": "<first loId>",  "loType": "<loType>", "instanceId": "<instanceId>", "name": "<name>" },
      "2": { "type": "LO", "loId": "<second loId>", "loType": "<loType>", "instanceId": "<instanceId>", "name": "<name>" } } } }
]
```

## 个性化学习路径对话

首先传达一条正常的信息，例如“创建个性化的学习路径以帮助我成为一名数据工程师”。 不需要特殊参数。 然后，对话会轮流进行：

1. **目标发现** — 客服专员会询问学习者的角色、目标、时间范围、每周时间以及之前的经验。 轮转将在`INPUT_REQUIRED`结束。
2. **主题确认** — 客服专员发送`TOPIC_TREE_CARD`；学习者确认或要求更改。
3. **熟练程度检查** — 学习者可以参加简短的测验、描述以前的体验或跳过。
4. **路径审阅** — 代理发送`LEARNING_PATH`，通常在介绍性文本和保存/调整提示之间发送。 学习者可以提出问题、添加/删除/替换/重新排序课程或更改目标。
5. **保存** — “保存此学习路径。” 返回`PERSONALIZED_PATH_SAVED`。 如果保存失败（没有可用内容、已达到保存的路径限制、服务不可用），客服专员会以文本形式解释原因 — 显示原因。

对于每个学习者回复：将其发送到同一端点，重用`contextId`（状态为`INPUT_REQUIRED`时重用`taskId`），使用新的`id`/`messageId`值，然后转发学习者的字词而不重写这些字词。

在对话中，典型的学习者会回答说：“我现在是一名软件工程师，每周可以花费5个小时。”、“我已经了解基本的Python和SQL。”、“这些主题看起来不错。 继续。”，“将第二门课程替换为重点关注Apache Spark的课程。”，“保存此学习路径。”

```
{ "type": "TOPIC_TREE_CARD",
  "title": "Cloud Data Engineering Foundations",
  "topics": [ { "title": "ETL/ELT Architecture and Ingestion Patterns",
                "description": "…", "target_level": "Intermediate",
                "subtopics": [ { "title": "ETL vs ELT" }, { "title": "CDC patterns" } ] } ] }

{ "type": "LEARNING_PATH",
  "pathName": "…", "pathDescription": "…", "totalDurationSecs": 14400, "timeframe": "…",
  "courses": [ { "courseID": "…", "courseName": "…", "courseDescription": "…", "loDuration": 3600,
                 "thumbnailUrl": "…", "courseType": "…",
                 "modules": [ { "moduleId": "…", "moduleName": "…", "contentType": "…",
                               "loResourceType": "…", "resourceType": "…", "duration": 1200 } ] } ] }

{ "type": "PERSONALIZED_PATH_SAVED", "title": "…", "pathId": "…" }
```

目录外的课程可包含`null` `courseID`且包含`externalUrl`、`externalProvider`和`channel`。

## 诊断： `respondingEntity`

代理消息和项目包含`metadata.respondingEntity`，一个数组，用于命名生成响应的内部功能。 在集成测试和遥测中，确认问题是否按预期路由很有用。

| 您可能看到的值 | 典型请求 |
| --- | --- |
| `yukonGenAiAgent` （引文项目可能显示`yukon_genai_agent`） | 有关学习内容的问题；按主题、技能或角色查找课程、认证、学习计划或工作辅助；总结或比较学习对象；通过`entities`发送的问题 |
| `knowledgeAgent` | 有关使用Adobe Learning Manager的操作方法问题 |
| `plpAgent` | 学习路径对话 |
| `orchestratoragent` | 问候和一般“你能做什么”问题可直接回答 |

仅将其视为诊断：值可以更改，并且其拼写可以在相同响应中的事件之间变化（例如，消息上的`yukonGenAiAgent`而引文项目上的`yukon_genai_agent`或`knowledgeAgent`和`knowledgeagent`），因此请在比较之前进行标准化（小写并删除`_`）。 它可能不存在（请勿因为此而拒绝其他有效的响应），并且绝不能将其用于授权或在客户端路由请求。

## 错误数 {#errors}

协议错误作为具有&#x200B;**HTTP 200**&#x200B;的JSON-RPC `error`对象返回。 当`error.data`包含`google.rpc.ErrorInfo`项时，其`reason`是一个稳定的计算机可读代码 — 首选它而不是消息文本。

这同样适用于`SendStreamingMessage`：如果请求被拒绝（例如，无效参数或发送到已完成任务的消息），则响应为具有`Content-Type: application/json`的单个JSON-RPC错误，而不是事件流。 检查响应`Content-Type`，然后将其解析为服务器发送的事件。

```
{ "jsonrpc": "2.0", "id": "1",
  "error": { "code": -32001, "message": "Task not found",
    "data": [ { "@type": "type.googleapis.com/google.rpc.ErrorInfo",
                "reason": "TASK_NOT_FOUND", "domain": "a2a-protocol.org", "metadata": {} } ] } }
```

| 代码 | 原因 | 学习者在订阅 LP 后， |
| --- | --- | --- |
| HTTP 401 | — | 令牌缺失、格式不正确、已过期或未知。 正文HTML缺失或格式错误的令牌，JSON查找过期或未知令牌（请参阅[身份验证](#auth)）。 仅使用状态代码：检查标头是否存在且格式正确，刷新令牌并重试一次；如果再次失败，请让学习者登录。 |
| HTTP 429 | — | 请求过多。 如果存在`Retry-After`标头，请等待这么长时间；否则，将按指数级返回。 请勿在紧循环中重试。 |
| `-32601` | — | 未知的方法名（检查协议版本的方法名）。 |
| `-32602` | `INVALID_PARAMS` | 无效请求，例如，缺少`message`。 字段详细信息位于`error.data`中。 |
| `-32001` | `TASK_NOT_FOUND` | 未知任务的`GetTask`/`CancelTask`。 |
| `-32002` | `TASK_NOT_CANCELABLE` | 取消已完成的任务。 |
| `-32004` | `UNSUPPORTED_OPERATION` | 向已完成的任务发送消息（例如，重复使用已完成的`taskId`）。 仅发送`contextId`的跟进信息。 |
| `-32005` | `CONTENT_TYPE_NOT_SUPPORTED` | 不支持的部件类型，例如文件或图像部件。 |
| `-32009` | `VERSION_NOT_SUPPORTED` | `A2A-Version`标头设置为`1.0`或`0.3`以外的版本，或者设置为1.0版本的方法（如`GetExtendedAgentCard`），称为0.3。 |

上述代码适用于A2A 1.0请求。 对于其中一些情况（例如，取消已完成的任务），A2A 0.3请求可以接收通用`-32603`。

如果客服专员本身无法完成应答（例如，相关服务暂时不可用），客服专员通常会以说明性文本消息而非错误来回复 — 向学习者显示该消息。

## 限制和不支持的功能

| 主题 | 详细信息 |
| --- | --- |
| 速率限制 | 每个学习者的请求速率受限。 未发布确切的限制，并且可能会发生变化；按照[错误](#errors)中所述，为单个交互式学习者进行设计（一次一个请求，等待每个答案）并处理HTTP 429。 |
| 响应时间 | 通常为5-30秒；学习路径步骤可能需要更长时间。 请使用至少120秒的客户端超时。 |
| 输入 | 文本，以及学习对象引用的JSON数据部分。 不支持文件、图像和Raw字节部分。 |
| 运输 | 仅限HTTPS上的JSON-RPC。 不提供REST和gRPC绑定。 |
| 推送通知 | 不支持。 使用流式传输或`GetTask`稍后检查任务。 |
| 范围 | 仅限学习者用例。 使用方法指南涵盖以学习者身份使用Adobe Learning Manager，而非管理员、作者或经理的任务。 |

## 协议和技术参考

| 功能 | 详细信息 |
| --- | --- |
| 公共代理 | `almLearnerAssistant` |
| 协议版本 | A2A 1.0 （当前，`A2A-Version: 1.0`）。 为了与旧版A2A客户端兼容，也接受旧版0.3样式调用。 |
| 运输 | JSON-RPC 2.0 over HTTPS |
| 方法(1.0) | `SendMessage`, `SendStreamingMessage`, `GetTask`, `CancelTask`, `GetExtendedAgentCard` |
| 流媒体 | 通过`SendStreamingMessage` (1.0)或`message/stream` (0.3)支持 — 响应在生成时以增量方式发送 |
| 输入格式 | `text/plain`, `application/json` |
| 输出格式 | `text/plain`，在JSON数据部分和项目中包含结构化数据 |
| 身份验证 | Adobe Learning Manager OAuth访问令牌(`Authorization: oauth <token>`) |
| 提供商 | Adobe |

## 客户端实施清单

1. 提取`/.well-known/agent-card.json`并将`supportedInterfaces`中的终结点用于您的协议版本；不要对其进行硬编码。 登录后，致电`GetExtendedAgentCard`查看为学习者帐户启用的功能。
2. 发送`Authorization: oauth <token>`；在HTTP 401上，刷新令牌并重试一次，然后要求学习者登录。 切勿硬编码或记录令牌、将其放入URL或复制浏览器Cookie。
3. 发送`A2A-Version: 1.0`并使用1.0方法名和消息格式（或一致地使用0.3）。
4. 为每个请求生成新的`id`和`messageId`。
5. 在第一个回合中省略`contextId`；重新使用返回的用于跟进的回车。 仅在回复`INPUT_REQUIRED`时添加`taskId`。
6. 独立分析每个SSE `data:`事件；接受`\r\n`行尾。
7. 按`isFullResponse: true`顺序追加应答文本段并跳过文本和帧。
8. 通过&#x200B;**每** `citations`个项目（包括`isFullResponse: true`个）解析`[^n]`个标记，由标记编号键入；支持学习对象和文档引用。
9. 使用OAuth应用程序中的学习者访问令牌，用刷新令牌刷新它，然后将其视为不透明（不是JWT）。
10. 从`result.task`读取`SendMessage`的任务，但直接从`result`读取`GetTask`/`CancelTask`的任务。
11. 按对象名称或`data.type`调度结构化帧；保持其顺序；忽略未知类型。
12. 将`TASK_STATE_COMPLETED`、`TASK_STATE_INPUT_REQUIRED`、`TASK_STATE_FAILED`、`TASK_STATE_CANCELED`和`TASK_STATE_REJECTED`视为轮转的结束(0.3： `"final": true`)。
13. 处理ErrorInfo `reason`出现的错误，否则由`error.code`处理；在HTTP 429上退出；使用至少120秒的超时。
14. 转发学习者的字词不变；请勿添加路由说明或客户端路由。
15. 将`respondingEntity`仅用于诊断。

## 基于浏览器的客户端

A2A端点不支持来自网页的跨源(CORS)请求。 从服务器或其他后端组件调用它，并在服务器端而不是浏览器代码中保留访问令牌。

有关集成的问题，请与您的Adobe Learning Manager客户团队联系。
