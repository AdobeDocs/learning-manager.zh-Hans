---
description: 了解Adobe Learning Manager 2026年12月版的新增功能，包括Report Builder图表和虚拟教练。
jcr-language: en_us
title: Adobe Learning Manager 2026年12月版的新增功能
exl-id: da46f186-3ff3-422a-af49-31c7405fd584
product_v2:
  - id: ed12e5b7-96e3-45e7-a17f-de222065ebcb
    internal-label: Learning Manager
source-git-commit: ae406a00ff3ec19086b6d293c7bea86087ead918
workflow-type: tm+mt
source-wordcount: '4718'
ht-degree: 2%
---

# Adobe Learning Manager 2026年12月版的新增功能

即将发布的Adobe Learning Manager版本引入了各种旨在简化平台和扩展其功能的新增功能和增强功能。 这些更新简化了日常工作流程，改进了学习内容的组织和交付方式，并使整体体验更加一致和直观。

## Report Builder图表和仪表板

Adobe Learning Manager现在支持Report Builder格式的图表和仪表板，允许管理员直接在平台内可视化报告数据。 管理员可以从报告列创建图表，每个图表都有可用的聚合和筛选。

Report Builder支持以下图表类型：

* 大数字
* 折线图
* 条形图
* 饼图
* 数据透视表

报表仪表板包含从一个报表生成的图表。 自定义信息板可组合来自多种报告（如注册和用户数据）的图表，最多支持20个构件。 共享报告时，将共享报告中的图表。 这有助于管理员在一个视图中保留当前报告数据，而不是重新运行报告。 图表最多显示10,000个数据点，透视表最多显示100行和100列。 如果图表超出限制，则应用筛选器以缩小结果范围。 尚无法导出仪表板。

[了解详情](/help/migrated/administrators/feature-summary/report-builder-visualization.md)

## Report Builder中的Insights客服专员报告

管理员现在可以继续在Report Builder中使用Insights客服专员的答案。 当Insights代理回答一个问题时，Report Builder会通过并行步骤将同一查询映射到其自己的字段。 管理员可以打开、审阅、编辑和保存报告。 在这里，您可以使用与任何其他报告（如订阅）相同的Report Builder功能。

如果问题的一部分不能用Report Builder字段表示，报告会将该部分列为间隙。 如果缺失的部分是问题的核心，则不会提供报告。 复杂的查询会减少结果，因此请在依赖每个报告之前对其进行审阅。

[了解详情](/help/migrated/administrators/feature-summary/insights-agent.md#create-report-insights-agent)

## Adobe Experience Manager Assets集成

Adobe Learning Manager现在与Adobe Experience Manager Assets集成，允许作者直接从集中存储库访问和使用获批的学习内容和图像资源。 这样一来，在Adobe Learning Manager (DAM)中管理资源的团队和在DAM中构建课程的团队之间就无需手动下载和上传步骤。

更改的内容：

* **访问已批准的资源：**&#x200B;作者无需离开Adobe Learning Manager即可从Experience Manager Assets浏览和选择资源，因此课程使用当前的已批准文件，而不是本地副本，这些副本可能会过期。
* **使课程资源保持最新：**&#x200B;当DAM中的资源发生更改时，更新会自动流入使用它的课程，从而保持资源修订后内容的一致性。
* **访问遵循现有权限：**&#x200B;作者只能看到他们在Experience Manager Assets中已经具有访问权限的资源，因此在Adobe Learning Manager中浏览时遵循与DAM本身相同的权限。

结果是形成一条从资源到学习者的单一管理路径，减少了手动操作，减少了版本不匹配情况。

[了解详情](/help/migrated/integration-admin/feature-summary/aem-assets-integration.md)

## 文件提交增强功能

文件提交模块现在支持小组提交和基于规则的评估。 新设置还控制提交内容是否需要讲师批准。

### 团队提交

讲师现在可以创建团队以提交文件。 每个团队为整个团队提交一个文件。 讲师对提交内容评估一次，结果适用于每个成员。 团队表单有两种方式：讲师手动构建团队，或者根据每个团队的成员或团队数量，在实例开始日期之前由计划的流程构建团队。

讲师可在新的&#x200B;**团队管理**&#x200B;页面上管理团队并在团队提交页面上审阅工作。 讲师还可以在需要更改时（例如团队成员离职时），取消提交已批准的提交以解锁团队。 一个团队最多可容纳100名成员。 学习者可以查看其团队、团队成员和评估结果。 发布课程后，无法添加或删除团队模块。

[了解详情](/help/migrated/learners/feature-summary/submit-assignment-as-team.md)

### 基于评分的评估（评价计划）

作者现在可以为文件提交模块定义一个称为“评估计划”的指标。 评分支持客观问题，评分选项支持主观问题，书面评论支持主观问题。

作者还可以配置以下设置：

* 学习者在提交之前是否查看基于评量的问题
* 评分是总分还是每个标准的得分

每个问题都可以标记为“必填”，并可配置为允许审阅者发表评论。 基于评分的评估最多可包含100个问题，作者可为每个区域设置分别输入问题。 发布课程后，只能更改问题文本。

[了解详情](/help/migrated/administrators/feature-summary/team-submissions-and-rubrics.md)

### 讲师审批或自动完成

作者现在可以选择是要求讲师批准或自动完成文件提交。 此设置与“评估计划”无关。

## 对NRPS的LTI支持

Adobe Learning Manager现在通过“学习工具互操作性”的可选“名称和角色配置服务”端点来读取自定义学习者属性。 它还会从启动请求中读取这些信息。 国家/地区或城市等属性存储在可分组的配置文件字段中。 启动参数需要一个前缀，以便Adobe Learning Manager识别它们。 某些学习系统（例如Moodle）不支持此端点。 在集成文档中了解更多信息。

[了解详情](/help/migrated/integration-admin/feature-summary/lti-support-for-nrps.md)

## 学习者助理的模型上下文协议服务器

学习者可通过ALM访问模型上下文协议(MCP)服务器所使用的学习工具。 学习者可以从任何地方访问Learning Manager，包括ChatGPT、Claude和自定义客服专员。 在集成管理员应用程序中配置服务器，让管理员能够访问学习者的六个核心工具。 其中包括两个“学习者助理”工具：应答代理和个性化学习路径。

服务器提供以下功能：

* 搜索
* 列出注册
* 获取学习对象
* 获取用户配置文件
* 回答学习内容问题
* 获取个性化学习路径

管理员可以编辑每个工具描述以添加组织特定的示例。 客户端从服务器元数据读取授权详细信息，因此安装程序只需要客户端ID和客户端密钥。

[了解详情](/help/migrated/integration-admin/feature-summary/configure-alm-mcp-server.md)

## 个性化学习路径编辑和品牌推广条

* 学习者现在只需一步即可删除建议的主题或课程，还可使用现有选项通过聊天优化主题和课程列表。
* 管理员现在可以通过“品牌推广”页面，重新定位“学习者”主页上的个性化学习路径。

[了解详情](/help/migrated/administrators/feature-summary/customize-learner-homepage.md#add-reorder-homepage-strips)

## 在虚拟教练中通过角色扮演练习技能

Adobe Learning Manager现在提供Virtual Coach，这是一个AI支持的角色扮演和指导解决方案，允许学习者在工作面对面之前练习现实的工作场所对话。 示例包括销售异议、客户升级和绩效审查。

作者使用模板或AI助手从自己的参考材料创建场景，学习者会使用可实时适应其响应的AI角色进行交流。 每次课程结束后，学习者会根据作者定义的标准获得有关知识和沟通风格的即时评分和指导反馈。

虚拟教程支持九种语言，可用作独立的工作辅助或嵌入在课程中。

[了解详情](/help/migrated/authors/feature-summary/virtual-coach/what-virtual-coach-is.md)

## “学习者助理”中的学习路径引文

现在，“学习者助理”答案引用了包含源课程的学习路径以及课程本身。 学习者从引文打开“课程概述”或“学习路径”页面。 从工作辅助中绘制的答案包括一个下载链接。 这有助于学习者找到问题答案。

[了解详情](/help/migrated/learners/feature-summary/learner-ai-assistant.md#learning-path-citations)

## AI Assistant配置

管理员助理提供两个客服专员：Insights客服专员和知识客服专员。 可以单独配置它们。 “学习者助理”提供三个客服专员：知识客服专员、应答客服专员和学习路径客服专员。 可以与目录配置一起配置它们。

[了解详情](/help/migrated/learners/feature-summary/learner-ai-assistant.md#configure-la-agents)

## 讲师编辑学习对象实例的Webhook

现在，除了管理员和作者进行更改外，当讲师编辑虚拟教室会话时，会触发学习对象实例修改Webhook。 会话时序、地点和注册限制等更改会触发该操作。 无头客户随后可以通过公共API检索会话详细信息并将更新传递给学习者。

[了解详情](/help/migrated/integration-admin/feature-summary/webhook-instructor-edits.md)

## 合规性小组件中的多个注册课程

合规性小组件现在列出了学习者必须完成的多注册课程的每个实例。 每个条目都显示实例名称。 如果一个实例有截止日期，则任何没有截止日期的实例都将被隐藏。 公共API的注册端点通过可选参数支持相同的行为。

[了解详情](/help/migrated/api-changes-dec-2026.md#api-multienrolled-instances-lc-widget)

## 重新发送虚拟教室会话邀请

具有课程编辑权限的管理员现在可以从实例页面重新发送会话邀请。 选择“**重新发送**”，搜索学习者并发送。 此选项可用于当前和未来的虚拟教室会话。 对于多个实例中的学习者，邀请仅适用于选定的实例。 未注册会话的学习者会被跳过，并显示警告。

[了解详情](/help/migrated/instructors/feature-summary/resend-session-invite.md)

## Adobe Connect录制视图中的自动出席情况

现在，当学习者播放错过的虚拟教室会话的录制时，Adobe Learning Manager会标记出席情况。 计划的集成将从Adobe Connect提取查看器数据，并将播放时间与为帐户设置的完成标准进行比较。 管理员在集成管理员应用程序中设置计划。 Adobe Learning Manager在确定出勤情况时仅考虑实际观看时间，因此跳过录制不计入完成标准。

[了解详情](/help/migrated/integration-admin/feature-summary/track-attendance-through-adobe-connect.md)

## 课程和实例电子邮件生成器

Adobe Learning Manager中的电子邮件生成器允许管理员和作者创建品牌化学习者沟通模板。 在2026年12月版ALM中，完整的电子邮件生成器体验可用于课程级别和实例级别的电子邮件。 作者可以在继承管理员定义的布局和格式的同时自定义这些电子邮件。

使用Email Builder，您可以：

* 创建可重复使用的电子邮件布局
* 应用组织品牌
* 自定义横幅和签名
* 定义默认字体和颜色
* 在课程和学习计划中标准化沟通

管理员创建帐户范围的电子邮件模板和布局。 作者可以在课程和实例级别自定义电子邮件，无需从头重新构建模板。

横幅和签名设置已移动。 以前，这些设置显示在单独的&#x200B;**设置**&#x200B;选项卡上。 该选项卡已删除，**横幅**&#x200B;和&#x200B;**签名**&#x200B;现在显示在&#x200B;**全局布局**&#x200B;中。

使用Email Builder，您可以添加带“标题”变量的电子邮件标题。

### 电子邮件生成器层次结构的工作原理

电子邮件生成器使用层次结构。 每个级别都继承自其父级别，并允许进行本地自定义。

| **级别** | **它提供的内容** | **自定义者** |
|----|----|----|
| 帐户布局 | 品牌、字体、颜色以及页眉和页脚结构 | 管理员 |
| 帐户模板 | 全球电子邮件样式、常用消息组件以及共享品牌 | 管理员 |
| 课程模板 | 特定于课程的电子邮件，如注册消息、课程提醒、完成电子邮件和会话通知 | 作者 |
| 实例模板 | 最高级别的定制，如特定于群体、特定会话或地区性报文 | 作者 |

所有课程都可以从帐户模板继承。 课程电子邮件会继承组织的布局，并允许进行内容自定义。

### 关于版面继承

模板链接到最近的可用布局。 实例级模板链接到实例级布局（如果存在）。 如果不存在任何模板，则该模板会链接到最近的父版面。 您可以看到布局来自哪个级别。

将模板链接到版面时：

* 品牌推广自动流入模板
* 作者仅更新内容
* 跨报文减少重复

您可以取消模板与其版面的链接。 取消模板链接后：

* 模板保留其现有设计
* 未来的版面更新不会影响模板
* 模板变为可独立编辑

版面继承取决于可用的主页版面。 如果同时存在这两个模板，实例级别电子邮件将覆盖课程级别模板。

### 管理员和作者如何共享作品

管理员创建帐户布局、帐户模板和发布品牌推广。 然后，作者继承布局、自定义课程电子邮件、保存模板并发布课程。 当群组需要不同的消息时，作者使用实例级模板，他们通过课程实例管理这些消息。

### 为课程和实例电子邮件提供Email Builder

如果您的帐户已启用Email Builder，则您会自动收到新更改，无需执行任何操作。 现有的电子邮件功能继续独立于Email Builder迁移活动运行。

[了解详情](/help/migrated/authors/feature-summary/customize-course-instance-emails.md)

## “学习工具”互操作性中的自定义学习者属性

Adobe Learning Manager现在通过“学习工具互操作性”的可选“名称和角色配置服务”端点来读取自定义学习者属性。 它还会从启动请求中读取这些信息。 国家/地区或城市等属性存储在可分组的配置文件字段中。 启动参数需要前缀，以便Adobe Learning Manager识别它们。 某些学习系统（例如Moodle）不支持此端点。

[了解详情](/help/migrated/integration-admin/feature-summary/lti-support-for-nrps.md)

## 讨论区讲师通知

无头客户现在可以向讲师和同类经理发送讨论区活动摘要。 使用API将订阅者添加到讨论区。 在您设置的时间间隔内，他们可以通过一封电子邮件收到新帖子、评论和回复。 喜欢或不喜欢不包含在内。 您通过API打开该功能。

[了解详情](/help/migrated/discussion-board-instructor-notifications.md)

## 管理目录搜索中的相关性排名

现在，管理员视图中的目录搜索会使用与学习者和其他地方管理员搜索相同的搜索服务，按相关性对结果进行排名。 首先显示完全匹配（例如包含特定日期的目录名称），然后是部分匹配。 键入时的建议列表遵循相同的顺序。

[了解详情](/help/migrated/administrators/feature-summary/catalogs.md#search-catalogs)

## 从Adobe Workfront同步会话取消

在Adobe Workfront中取消的会话会通过迁移过程传递到Adobe Learning Manager，无需手动步骤。 迁移添加了可选的&#x200B;**状态**&#x200B;列，该列接受&#x200B;**活动**&#x200B;或&#x200B;**已取消**。 空值将使会话保持不变。 通过迁移执行的取消操作与在Learning Manager界面中执行的取消操作类似。 学习者、讲师、管理员、作者和经理会收到相同的取消电子邮件。

以下两种行为适用于已取消的会话：

* 迁移不会将详细更改应用于已取消的会话，并且将为这些行返回验证错误。
* 将状态设置为活动将重新激活会话，然后您可以更新其详细信息或再次取消它。

会话更新将继续照常工作。

[了解详情](/help/migrated/integration-admin/feature-summary/alm-workfront-cancellation.md)

## 名字的字符限制

Adobe Learning Manager现在最多可包含255个字符（从63个字符增加到255个字符）。 这适用于通过导入CSV在界面中添加以及在自行注册时添加的用户，因此从其他系统同步的用户不会再因名称较长而失败。

当您从外部系统迁移用户或自动创建用户时，此功能特别有用。

从2026年12月版开始，名字字段最多可包含255个字符。 早期版本最多可包含63个字符。

>[!NOTE]
>
>该限制适用于您帐户中的所有用户，无论其角色如何。 现有用户及其名称不受此更改的影响。

您可以通过以下方式添加或编辑用户时输入长名称：

* 在管理员界面中添加单个用户
* 编辑现有用户
* 使用CSV文件导入用户
* 通过自行注册注册用户
* 添加外部用户

长名称可以比界面某些部分的可用空间更宽。 为了使版面可读，Adobe Learning Manager会在以下紧凑区域中缩短长名称：

* 表单元格
* 下拉列表项目
* 搜索结果

要查看全名，请将鼠标悬停在缩短的名称上。

[了解详情](/help/migrated/deployment-guide/user-setup.md#character-limit-username)

## 课程和学习路径的徽章信息

作者添加课程或学习路径时，系统会显示一个窗口，其中列出现有课程和带有徽章信息的学习路径。 该窗口会显示名称、类型（课程或学习路径）、发布状态和课程格式，例如自学、虚拟、教室或混合。

[了解详情](/help/migrated/authors/feature-summary/create-learning-path.md)

## 未登录增强功能

Adobe Learning Manager现在支持对学习内容进行受控访问，且无需用户登录。 管理员可以指定哪些目录是公共目录。 公共目录中的培训概述以可搜索、AI可读页面形式发布，使得学院可以通过搜索引擎和Claude和ChatGPT等AI助理发现。

### 选择公共目录

管理员现在可以选择在公共学院中显示的特定目录。 只有那些目录才可以被匿名访问者浏览，并由搜索引擎和AI助理编制索引，因此测试课程或内部内容保持私密。

### 在搜索引擎和AI助理中查找

Adobe Learning Manager现在可以让你的公立学院被Google等搜索引擎以及ChatGPT、Claude和Gemini等AI助手发现。 然后，您的课程将显示在搜索结果和AI生成的答案中，归属于您的学院。

* 帐户级别控制允许管理员决定爬网程序是否可以访问公共学院及其页面内容是否可以编制索引。
* 每个学院都有自己的站点地图和robots.txt，它们根据您公开的产品目录自动生成。
* 为爬网程序预渲染页面，因此不运行JavaScript的AI助理仍然可以读取它们。
* 爬虫程序只能查看访问者可以访问的内容。
* 元标题、描述和结构化数据：Adobe Learning Manager可根据学习元数据自动为每个课程、学习路径和认证生成这些元数据。

>[!NOTE]
>
>本机Adobe Learning Manager上的AI和搜索发现需要自定义域。 无头部署需要在其自己的环境中实施部分设置。

[了解详情](/help/migrated/administrators/feature-summary/non-logged-in-experience.md)。

## 弃用课程，同时避免无法访问学习路径

已弃用的课程或嵌套学习路径将从较高层级学习对象中移除，而该对象会保持打开状态以供新注册。 弃用课程不会再导致无法访问学习路径。

[了解详情](/help/migrated/administrators/feature-summary/settings/basic-settings.md#retiral-impact-ho-lo)

## 自助注册配置文件的未登录页面URL

自助注册配置文件允许外部用户（如合作伙伴或多个组织的成员）创建自己的Adobe Learning Manager帐户。 每个配置文件现在都可以拥有自己的可共享未登录菜单URL（内置于Experience Builder）。

当用户从通过该URL访问的页面中选择&#x200B;**注册**&#x200B;时，他们将被添加到该URL所属的配置文件。 这使来自不同组织（如不同的机构或合作伙伴公司）的用户位于不同的配置文件中。

[了解详情](/help/migrated/administrators/feature-summary/experience-builder/non-logged-in-menu-url-self-registration.md)

## 已下载报告中的列标题更改

Report Builder现在在下载报告的默认列标题中包含数据集名称，因此学习对象数据集中的“名称”显示为&#x200B;**学习对象 — Name**，而不是&#x200B;**Name**。 对于聚合列，标题还包括函数，如“**学习对象计数 — ID**”。 如果在列的&#x200B;**别名**&#x200B;字段中输入自定义名称，则该别名将用作标题，并且保持不变。

升级后，没有自定义别名的现有报告将显示更新的标题，而报告数据、筛选器和计划不受影响。 如果您的脚本、电子表格、商业智能仪表板或集成通过标题引用列，请将其更新为新名称，或设置自定义别名以保留特定标题。

## Adobe Learning Manager Content Composer (Beta)

作者现在可以直接将Web内容和PDF嵌入到其课程中。 此测试版更新还改进了AI辅助创作、课程导航和移动设备上的测试体验。

### 嵌入Web内容和PDF

使用[Web对象](./authors/feature-summary/content-composer/add-content-component.md#add-a-web-object)块通过URL添加网页、粘贴嵌入代码或上传最大100 MB的PDF。 作者可以在上传时预览PDF。 作者切换到其他源类型时，此块会保留上传的PDF。

### 创作改进

- 课程大纲建议合并源材料有限的主题。 Content Composer会先检查AI生成的内容，然后再将其添加到课程中。
- 通过“帐户”菜单中的“首选项”，作者可以更改应用程序主题和语言。 “最近”现在仅显示作者拥有的项目。
- 在Content Composer生成内容、响应提示或上传文件时，浏览器会在作者重新加载或关闭页面之前发出警告。

### 学习者导览和测验

- 学习者可以折叠发布到Adobe Learning Manager或导出为SCORM包的课程中的目录。 在移动设备上，目录会在课程内容上方打开。
- 现在，AI Assistant进行的测验选项编辑会显示在编辑器中。 正确答案会在提交后高亮显示，而测验结果会显示在较小的屏幕上。

### 早期的Beta版发布和视频改进

早期的Beta版更新提高了下载大型SCORM包或向Adobe Learning Manager发布大型课程时的可靠性。 上传的视频现在可以在完整文件加载之前播放和查找，作者可以在选择视频进行上传后立即预览该视频。

[了解详情](./authors/feature-summary/content-composer/content-composer-help.md)

## 直播中心

Live Hub现在正式向Ultimate客户提供，并仍为Prime客户提供Beta版。

[了解详情](./administrators/feature-summary/billing-management.md#view-live-hub-usage)

## 在Live Hub中支持隐藏字幕的多语言

为了支持更多语言，增强了Live Hub中的隐藏字幕。 讲师现在可以根据会话期间使用的语言在&#x200B;**会议室设置**&#x200B;中选择字幕语言。

字幕会自动以选定的语言生成，并显示在专用面板中，该面板会在讲师说话时不断更新。 所有参与者均以讲师选择的语言查看字幕。

增强功能可改善参加者使用不同语言进行会话的可访问性，并帮助他们更有效地关注实时会话。

[了解详情](./getting-started-with-live-hub/closed-captions-in-live-hub.md)

## 本地化的Live Hub界面和录制播放器

实时中心界面现在会以为Learning Manager用户界面选择的语言显示。 整个会话中的标签和标题（包括聊天、与会者、投票、分组会议室和设置）都会以用户选择的语言显示。 Live Hub支持与Learning Manager相同的18种界面语言，包括英语。 录制播放器也进行了本地化，因此投票等元素会以课程语言显示。 例如，德语课程的录制会显示播放器界面中的德语。

这可为全球参与者提供跨平台和会话录制的一致体验。

## 实时中心会议，最多5000名与会者

Live Hub现在支持多达5000名参与者参加的大规模会议，使组织能够举办大型培训会议。 向课程添加虚拟教室模块时，作者可以选择容纳5,000名与会者。 Live Hub可根据观众人数自动配置会议室，并应用特定的互动限制。

在大型会话中，适用以下功能和行为：

* 相机访问、屏幕共享和白板功能仅限于讲师。
* 临时会议室不可用。
* 大量并发聊天消息、反应和问题以交错的批次发送。
* 其他交互和功能（包括投票、测验、录制和出席情况跟踪）与常规会话中的交互和功能一样有效。

这允许组织在同一个平台上举办大型培训会议，其间可设置为预期的受众大小。

[了解详情](./getting-started-with-live-hub/create-a-live-hub-session.md#create-large-session)

## 渠道

渠道现在普遍可供所有客户使用。

[了解详情](./administrators/feature-summary/create-channels.md)

## 组注册预留和轮候表管理

通过组注册保留和轮候表管理，作者可以更好地控制哪些人可以注册教室和虚拟教室课程。 作者可以向特定用户组分配名额，并为这些组和所有其他学习者设置单独的注册开放日期。 他们还可以启用截止日期的自动轮候表促销，以便将可用名额分配给下一个符合条件的学习者。 保留所有名额会将课程限制在所选组。

[了解详情](./authors/feature-summary/courses.md#configure-enrollment-window-and-seat-allocation-for-a-classroom-course)

## 支持多个缩放连接

Adobe Learning Manager现在支持在单个帐户内建立多个Zoom连接，从而允许组织跨不同Zoom帐户管理虚拟教室会话。

集成管理员可以配置多个Zoom连接，并将它们分配给特定的角色或用户组。 创建或编辑课程会话时，作者可以从他们可用的“缩放”连接中进行选择，每个会话使用一个连接。

此增强功能为使用多个Zoom帐户的组织提供了更大的灵活性，尤其是在以下情况下：

* **特定于部门的培训**：为同一Learning Manager帐户中的不同部门或团队管理单独的Zoom帐户。
* **合作伙伴和外部培训**：将专用的Zoom连接分配给特定的合作伙伴或用户组，以支持他们的培训课程。
* **受控访问**：根据角色或用户组限制Zoom连接的可用性，确保作者只能选择分配给他们的连接。
* **简化的连接管理**：使集成管理员能够集中管理多个Zoom连接，而不影响现有会话。

[了解详情](./integration-admin/feature-summary/zoom-connector.md)

## 小测验的安全考试浏览器集成

Adobe Learning Manager现在与“安全考试浏览器”集成，可进行本机测验，为开展考试提供安全、受控的环境。 管理员可以在帐户级别启用集成，并上传“安全考试浏览器”配置文件(.seb)以定义评估限制。 然后，作者可以选择哪些测验需要安全考试浏览器。

当学习者尝试进行需要安全考试浏览器的测验时，系统会提示他们启动浏览器。 这会在评估期间根据管理员定义的限制阻止访问其他浏览器和应用程序。 系统提示未安装的学习者下载该软件。

**它帮助的位置：**

* **认证评估：**&#x200B;在限制对外部资源的访问很重要的地方进行测试。
* **合规性培训：**&#x200B;支持针对强制性培训和法规要求的受控评估。
* **高风险评估：**&#x200B;减少在重要评估期间访问未经授权的应用程序或资源的机会。
* **灵活的评估管理：**&#x200B;仅允许作者要求安全考试浏览器用于需要额外限制的测验。

[了解详情](/help/migrated/administrators/feature-summary/safe-exam-browser.md)

## Live Hub中的辅助功能修复

Live Hub中的辅助功能修复提升了辅助技术和键盘导航用户的体验。

* **屏幕阅读器**：现在可使用NVDA、JAWS、VoiceOver和TalkBack正确宣布控件和内容。
* **键盘导航**：每个交互式元素都可以按逻辑选项卡顺序访问，并具有可见的焦点指示器，焦点不再陷印，并且提供了跳转导航链接。
* **隐藏字幕**：实时会话会显示实时字幕，录制支持字幕上传和切换，并且字幕切换可以从键盘进行操作。
* **颜色对比度**：文本和UI组件现在满足要求的对比度，并且提供了高对比度主题。
* **缩放和重排**：内容和功能在浏览器缩放为200%时保留，并且实时中心可与屏幕放大镜配合使用。

## Adobe Learning Manager 2026年12月版中的API更改

### 书签API订购和已停用内容处理

学习者可以将培训添加为书签以便稍后重新访问。 以前，书签API会以无特定顺序返回保存的培训，防止无头集成先显示最近保存的培训。 已停用学习对象的书签也会保留在列表中，并导致“找不到页面”错误。

此更新修复了以下两个问题：

* 现在，书签会首先返回最新状态。
* 不再返回已弃用的学习对象的书签。

不添加新端点、参数或响应属性，因此现有集成继续工作而不发生更改。

[了解详情](/help/migrated/api-changes-dec-2026.md#bookmark-api-ordering-retired-content)

### 用于讨论区讲师通知的API

此版本包括支持讨论区讲师通知的新API。 通过它们向讲师和同类经理订阅讨论区，并控制摘要电子邮件中显示的活动。

[了解详情](/help/migrated/api-changes-dec-2026.md#api-discussion-board-instructors)

### 学习者应用程序对多注册实例的API支持

注册API现在支持学习者应用程序中的多注册实例。 将可选的`includeMultiInstanceEnrollments=true`参数添加到`GET /enrollments`以包含它们。 默认值为`false`，因此现有集成（包括无头实现）保持工作不变。

[了解详情](/help/migrated/api-changes-dec-2026.md#api-multienrolled-instances-lc-widget)

### 学习路径注册的上次访问日期

您现在可以在学习路径注册上存储自定义元数据（如上次访问日期），并通过API设置和读取这些元数据。 这可以帮助您跟踪对已分配学习路径的时限访问。

* 使用管理令牌设置现有注册或注册学习者时的元数据。
* 使用管理员或学习者令牌阅读。

元数据用于您自己的跟踪。 它不控制访问权限，也不应用于路径中的课程。

[了解详情](/help/migrated/api-changes-dec-2026.md#api-last-access-date-lp-enrollment)

### Report Builder导出的作业API作业类型

作业API有一个新的作业类型`generateCustomReport`，当您传递其报告ID时，该作业类型会导出任何保存的Report Builder报告。 借助新的L2测验数据集，您可以在一个报告中跨多个课程导出问题级别的测验数据，并自动执行定期导出。

现有作业类型（包括`generateQuizReport`）保持不变。

[了解详情](/help/migrated/api-changes-dec-2026.md#api-job-report-builder-exports)

### 用于缩放连接器的API

使用这些API在Adobe Learning Manager中查看和管理Zoom连接器。 使用它们可检索现有Zoom连接、保存Zoom凭据、创建或更新连接以及管理用户组和自定义角色的访问权限。

**API序列**

按以下顺序使用API：

| **步骤** | **API** | **目的** | **身份验证** |
|------------------------------------|---------------------------------------------------------------|---------------------------------------------------------------------------------------------|-----------------------------------------------------|
| 1 | `POST /ctr/authcred/uuid/20012    ` | 保存Zoom凭据。 | 集成管理员会话 |
| 2 | `POST /ctr/app/esconnect  ` | 创建Zoom连接或更新现有连接。 | 集成管理员会话 |
| 3 | `PUT /ctr/xtsa/{connectionId}/access` | 设置可以使用该连接的用户组和自定义角色。 | 集成管理员会话 |

**身份验证和权限**

这些API使用基于会话的身份验证，并要求用户以集成管理员身份登录Adobe Learning Manager。

[了解详情](./api-changes-dec-2026.md#apis-to-create-and-manage-the-zoom-connector)
