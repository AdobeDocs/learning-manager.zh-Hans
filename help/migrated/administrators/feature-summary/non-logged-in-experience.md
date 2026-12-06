---
description: 说明管理员如何为匿名访问者发布面向公众的学习页面和目录，包括关键功能、支持的小组件、先决条件（培训数据访问连接器）、限制以及从旧版未登录主页进行配置、可扩展性和迁移的指导。
jcr-language: en_us
title: 配置和管理未登录页面
exl-id: e4685cab-08ca-4b6b-93f4-a9eecf382dc4
source-git-commit: 08bee52ef36e08ec7c1d5904b422a5e13a246037
workflow-type: tm+mt
source-wordcount: '2946'
ht-degree: 4%
---

# Adobe Learning Manager中的未登录学习

Adobe Learning Manager中的未登录体验允许组织让访问者无需登录即可访问其学习内容和门户页面。 这有助于组织接触外部受众、推广培训计划，并为潜在学习者、客户和合作伙伴提供对公开学习资源的访问权限。

管理员可以通过拖放界面创建和自定义面向公众的页面。 他们可以使用受支持的小组件展示课程、学习路径、类别和促销内容。 品牌推广和本地化选项可帮助企业根据品牌标识和受众要求定制学习体验。

访问者可以浏览公共目录、搜索和筛选学习内容，以及查看课程、学习路径和认证的概述页面。

<!-- When Administrators enable content playback, visitors can also play eligible self-paced learning modules that authors have marked for public consumption. Enrollment and personalized learning features continue to require visitors to sign in.-->

管理员可通过“设置”下的“公共目录”页面选择可公开访问的目录，并管理搜索引擎和AI助理发现公共学习页面的方式。 管理员还可以配置页面元数据，并为自定义学习体验或无头学习体验设置数据交付。

>[!NOTE]
>
> “管理员设置”下的“公共目录”功能将替换“集成管理员”中以前提供的“培训数据访问”(TDA)连接器。 对于现有客户，配置会被保留，并且之前启用的目录会自动在公共目录设置中进行选择。

## 未登录体验的真实使用案例

- **营销和外联**：组织可以通过公开课程目录和计划详细信息，将其培训计划推广给外部受众，如潜在客户、合作伙伴或求职者。
- **公司培训门户**：公司可以为合规或入职培训信息提供面向公众的门户，新员工或承包商可以在收到凭据之前查看可用的培训。
- **活动或营销活动登陆页面**：举办学习活动或活动的组织可创建专用的公共页面，以突出显示精选的课程、日程表或资源，从而提高可见度和参与度。
- **搜索和AI可发现性**：使支持的搜索引擎和AI助理可发现公共学习页面。
<!-- **Public learning**: Allow visitors to access eligible learning content without creating an account or signing in. -->

## 未登录体验的关键概念

利用未登录体验，您可以公开展示学习内容和门户页面，访问者无需登录即可浏览。

- **配置公共目录：**&#x200B;从&#x200B;**设置>公共目录**&#x200B;激活公共目录，然后选择要使其可公开访问的目录。
- **自定义面向公众的页面：**&#x200B;创建页面和菜单、添加受支持的小组件、配置品牌推广和本地化以及预览已登录和未登录体验。 构件可见性根据访问者的登录状态而调整。
- **启用学习内容发现：**&#x200B;允许访问者无需登录即可浏览公共目录、搜索和筛选学习内容，以及查看课程、学习路径和认证的概述页面。
- **配置搜索和AI可发现性：**&#x200B;控制搜索引擎和AI助理如何发现公共学习页。 配置默认和单个学习对象元数据以支持可发现性。
- **配置数据传递：**&#x200B;管理自定义或无头学习体验的允许列表域和服务端点。<!-- Use Public Catalog reports to monitor anonymous content consumption and monthly active visitors.-->
<!-- **Enable content playback:** Allow visitors to play eligible self-paced learning modules that authors have marked for public consumption. Enrollment and personalized learning features continue to require authentication. -->

## 本机ALM中的未登录体验

### 未登录体验的先决条件

在Adobe Learning Manager中配置未登录体验之前，请确保以下各项：

- 您拥有Adobe Learning Manager的管理员访问权限。
- 您希望让未登录访问者访问的目录被配置为公共目录。
- 如果您希望通过搜索引擎和AI助理启用公共可发现性，则您的Adobe Learning Manager帐户将配置有自定义域。

### 访客无需登录即可执行哪些操作

根据公共目录配置，访问者可以：

- 浏览公共目录并筛选可用的学习对象。
- 搜索可公开获得的学习内容。
- 查看课程、学习路径和认证的概述页面。
- 浏览公共页面上的促销内容、横幅和支持的小组件。
<!-- Play eligible self-paced learning modules when content playback is enabled and the modules are marked for public consumption by the author. -->
- 访问者必须登录才能注册学习对象或访问需要经过身份验证的用户的功能。

### 不登录不可用的功能

在未登录的站点上，访问者无法访问需要用户身份验证的功能或内容。 他们无法注册培训、开始或使用课程，也无法访问个性化小组件，例如“我的学习”、“日历”、“合规性”、“排行榜”或“社交学习”。 这些小组件取决于用户特定数据，仅在登录后可用。

### 未登录模式下支持的小组件

在非登录模式下，仅支持不需要用户特定数据的小组件。 其中包括：

- 类别构件，其中显示可用的培训类别。
- “课程和路径”小部件，显示公共目录中的课程和学习路径。
- 内容框，用于添加静态文本、图像或促销内容。
- HTML构件，用于嵌入自定义HTML内容。
- Iframe构件，用于在页面中显示外部站点、视频或工具。
- 需要用户上下文的小组件（例如“我的学习”、“日历”、“合规性”、“排行榜”和“社交学习”）在未登录模式下不可用。

需要用户上下文的小组件（例如“我的学习”、“日历”、“合规性”、“排行榜”和“社交学习”）在未登录模式下不可用。

### 启动主页选项

在Adobe Learning Manager主页上，选择&#x200B;**品牌推广**。 然后，在左侧窗格中，选择“未登录主页”。

![主页选项](assets/non-logged-in-homepage.png)

*选择“未登录主页”选项*

### 添加横幅

为任意营销公告或当日特色热门话题添加横幅。 选择&#x200B;**添加横幅**。

![横幅](assets/add-banner-image.png)

*添加横幅*

访问用作横幅的图像所在的位置。 然后，在横幅图像上提供链接作为操作按钮。

### 添加类别

此组件可用于按标签、技能和目录筛选目录。 本节包含每个类别的标题和说明。 单击时，用户将被重定向到应用了过滤器的目录页面。

选择&#x200B;**[!UICONTROL 添加类别]**。 然后输入类别的详细信息。

![添加类别](assets/add-category.png)

*添加类别*

保存类别。 此类别即会被添加到该部分。

### 添加目录

为未登录用户添加目录，使其可以浏览平台上的所有培训。

![添加目录](assets/add-catalog.png)

*添加目录*

将显示的所有导出的培训。

## 在Adobe Learning Manager中激活公共目录 {#activate-public-catalog}

**公共目录**&#x200B;设置将替换&#x200B;**集成管理员**&#x200B;中以前提供的TDA连接器，这是使未登录访问者可访问学习内容所必需的。 您现在可以直接从&#x200B;**设置** > **公共目录**&#x200B;管理对学习内容的公开访问，而无需配置单独的连接器。

>[!NOTE]
>
> 自2026年12月版起，**集成管理员**&#x200B;中不再提供TDA连接器。 对于现有客户，将保留配置，并且在&#x200B;**公共目录**&#x200B;设置中自动选择以前启用的目录。

在激活之前，**公共目录**&#x200B;页面会显示带有&#x200B;**激活公共目录**&#x200B;按钮的横幅。 在激活公共目录之前，横幅下方的设置将一直不可用。 激活后，您可以配置目录访问、<!--content playback -->搜索和AI可发现性、概述页面元数据以及数据传送。

要激活&#x200B;**公共目录**，请执行以下操作：

1. 以&#x200B;**管理员**&#x200B;的身份登录Adobe Learning Manager。

2. 从左侧导览窗格中选择&#x200B;**设置**。

   ![管理员设置导航](./assets/administrator-settings-navigation.png)

3. 选择&#x200B;**公共目录**。

   将打开&#x200B;**公共目录**&#x200B;页面。

   ![公共目录设置页面](./assets/public-catalog-settings-page.png)

4. 选择&#x200B;**激活公共目录**。

   此时会弹出&#x200B;**激活公共目录**&#x200B;窗口。

   >[!NOTE]
   > 
   > 为帐户激活公共目录的操作无法撤销。

   ![激活公共目录确认](./assets/activate-public-catalog-confirmation.png)

5. 选择&#x200B;**“继续”**。

   此时会显示一条确认消息，指示&#x200B;**公用目录**&#x200B;已激活。 您现在可以配置&#x200B;**公共目录**&#x200B;设置。

   ![公开目录激活成功](./assets/public-catalog-activation-success.png)

**公共目录**&#x200B;页面还显示以前在&#x200B;**集成管理员**&#x200B;中提供的&#x200B;**培训数据访问(TDA)**&#x200B;连接器设置，包括&#x200B;**数据传递**&#x200B;部分下允许的域和服务URL。 有关详细信息，请查看[数据传递](#update-training-data-access-integrations-for-public-catalog)。

## 选择用于公共访问的目录

选择访客可以浏览的目录。 只有这些目录中的学习对象会公开显示，可供搜索引擎和AI助理使用。 只有已启用的目录才有资格获得未登录体验。

要启用目录访问权限，请执行以下操作：

1. 从&#x200B;**目录访问权限**&#x200B;中选择&#x200B;**编辑目录**。

   此时会显示&#x200B;**选择公共目录**&#x200B;对话框。

   ![选择公共目录对话框](./assets/select-public-catalogs-dialog.png)

2. 使用以下选项选择要公开的目录：

   | 选项 | 描述 |
   | --- | --- |
   | 搜索目录 | 按名称搜索特定目录。 |
   | 公开所有目录 | 公开所有已启用的目录。 以后添加或启用的任何目录都会自动公开。 |
   | 全选 | 选择对话框中当前列出的所有目录。 |
   | 选择单个目录 | 选中要公开的目录旁边的复选框。<br> **注意**：对于新帐户，默认情况下将取消选择所有目录。 对于现有帐户，将自动选择以前启用的目录。 |

3. 选择&#x200B;**应用**。

   所选目录中的学习对象会显示在公共站点上。

   ![公用目录选择摘要](./assets/public-catalog-selection-summary.png)

4. 选择&#x200B;**“保存”**。

## 配置公共课程发现

搜索和AI发现设置适用于由Adobe Learning Manager托管的学院（也称为本机学院），并且需要自定义域。 无头学院在自己的前端管理渲染和爬网，并使用Adobe Learning Manager通过公共API提供的元数据。

Adobe Learning Manager可以使您的课程、学习路径和认证的公共课程页面可由搜索引擎和AI助理找到。 作为管理员，您可以选择哪些爬网程序可以访问您的公共页面，以及它们显示的标题和说明。

### 关于公共课程发现

搜索引擎和AI助手使用被称为爬行器的自动程序来阅读网页。 Adobe Learning Manager允许您允许或阻止对已公开目录的两组爬网程序。 对于每个公共课程，Adobe Learning Manager会从课程标题生成元标题，从简短描述生成元描述并生成结构化数据。

当Crawler访问时，Adobe Learning Manager将提供预渲染版本的页面，其中包括标题、描述、课程详细信息和模块列表。 Adobe Learning Manager还会根据您的设置为每个学院生成一个站点地图和一个robots.txt文件。 站点地图仅列出选定目录中的课程，并且使用包含课程标题的可读URL。

爬网程序仅查看访问者无需登录即可查看的内容。 允许Crawler并不保证搜索引擎或AI助手可以索引、排定等级或引用您的页面。

>[!NOTE]
> 
> 启用&#x200B;**公共可发现性**&#x200B;后，AI爬网程序可以读取课程元数据，例如标题、说明、课程ID、学习类型、持续时间、技能和完成信息。 爬网程序不接收模块内容。

启用公共可发现性：

1. 启用&#x200B;**公共可发现性**。

   出现&#x200B;**允许的爬网程序**&#x200B;和&#x200B;**默认页面元数据**&#x200B;选项。

   >[!NOTE]
   > 
   > 只能为具有自定义域的帐户启用公共可发现性。

   ![公共可发现性设置](./assets/public-discoverability-settings.png)

2. 从&#x200B;**允许的爬网程序**&#x200B;中选择一个或两个Crawler类型：

   1. **搜索爬网程序**：允许Googlebot、Bingbot等搜索引擎和其他搜索爬网程序发现公共课程页面。

   2. **AI爬行者**：允许AI助理（例如OAI-SearchBot、Claude-SearchBot、PerplexityBot等）发现和引用公共课程。

   >[!NOTE]
   > 
   > Adobe Learning Manager会根据您选择的Crawler更新&#x200B;**robots.txt**&#x200B;文件。 禁用&#x200B;**公共可发现性**&#x200B;后，可通过直接链接访问公共页面，但受这些设置控制的爬网程序无法访问它们。

3. 在&#x200B;**默认页面元数据**&#x200B;中输入以下内容：

   1. **元标题**：输入在搜索结果中显示为标题的标题。 您最多可以输入60个字符。

   2. **元描述**：输入显示在搜索结果标题下方的描述。 您最多可以输入160个字符。

      Adobe Learning Manager将此元数据用于目录和搜索页面，并作为无生成元数据或作者指定元数据的学习对象的备用。

4. 选择&#x200B;**“保存”**。

### 控制单个学习对象的元数据

**概述页面元数据**&#x200B;部分允许您为单个学习对象配置元数据，如元标题和元描述。 您可以选择让Adobe Learning Manager自动生成元数据，或允许作者提供每个课程、学习路径和认证的元数据。

要配置“概述”页元数据，请执行以下操作：

1. 如果启用了公共可发现性，请启用&#x200B;**每个学习对象元数据**，以便为课程、学习路径和认证使用单个元数据。 如果禁用该选项，则所有概述页面都将使用默认页面元数据。

   **注意：** Adobe Learning Manager无论元数据设置如何，都会自动生成结构化数据(JSON-LD)。 可通过公共API，为Adobe托管和无头学院提供元数据。

   ![概述页面元数据设置](./assets/overview-page-metadata-settings.png)

2. 选择下列选项之一：

   | **选项** | **描述** |
   |----|----|
   | **为每个学习对象自动生成** | Learning Manager会从其内容中写入每个课程、学习路径和认证的元数据。 |
   | **作者填写每个学习对象** | 作者编写元标题和元描述。 |

   >[!NOTE]
   > 
   > 无论页面元数据是自动生成还是由作者手动输入，Adobe Learning Manager都会自动生成结构化数据(JSON-LD)。 它将JSON-LD添加到页面的HTML头部分，以帮助搜索引擎和其他爬网程序了解公共学习页面的内容和结构。
   >
   > 当管理员启用该选项时，作者可以提供元数据，例如元标题和描述，但他们无需手动创建JSON-LD。

3. 选择&#x200B;**“保存”**。

   >[!NOTE]
   > 
   > 对课程标题、课程描述、元标题或元描述的更改会在大约10到15分钟内出现在未登录的站点上。

## 更新公共目录的培训数据访问集成

**数据传递**&#x200B;部分允许您配置服务端点和允许的域，以通过自定义或无头前端传递和搜索公共学习内容。

如果您之前使用培训数据访问(TDA)连接器通过无头站点或未登录体验提供学习内容，Adobe Learning Manager现在会根据&#x200B;**公共目录**&#x200B;设置确定要公开的目录。 验证您所选的目录、允许的域和服务端点，以确保现有的公共学习体验继续有效。

### 验证集成目录

**数据传递**&#x200B;部分提供在自定义或无头前端上传递和搜索公共目录内容所需的检索和搜索端点。 当您激活&#x200B;**公共目录**&#x200B;时，Adobe Learning Manager会自动生成这些端点。 使用生成的端点配置您的集成。

对您的公共体验所使用的每个目录完成以下步骤：

1. 在&#x200B;**端点**&#x200B;下的&#x200B;**允许列出的域**&#x200B;中输入域。 **允许列出的域**&#x200B;指定允许调用端点的域。 自定义前端或无头前端需要此字段。 否则，该字段为可选项。

   ![数据传递终结点设置](./assets/data-delivery-endpoints-settings.png)

2. 选择&#x200B;**复制**&#x200B;以复制要使用的服务URL：

   1. **数据检索服务URL**：向前端提供培训内容和资源的CDN终结点。

   2. **搜索服务URL**：支持在公共目录上进行搜索和筛选的终结点。

3. 选择&#x200B;**“保存”**。

<!--
## Download Public Catalog Reports

Public Catalog Reports in Adobe Learning Manager allow Administrators to track learning content consumption by visitors who access public catalogs without signing in. These reports provide insights into the content accessed by visitors and the number of unique non-logged-in users who consume learning content each month.

The following reports are available:
- **Content consumption**: Provides details of the learning content accessed by non-logged-in visitors within a selected date range, including the visitor ID, access date and time, content type, and associated learning objects.
- **Monthly active users**: Provides a monthly count of unique non-logged-in visitors who consume learning content. Multiple content accesses by the same visitor within a month are counted as a single user.

Both reports are available for download in CSV format.

View [Download Public Catalog reports](../feature-summary/reports.md#public-catalog-reports) for more information.
-->

### 了解何时在公共网站上显示更改

对Adobe Learning Manager中的学习对象、目录和公共目录设置所做的更改可能需要一些时间才能显示在公共网站上。 下表概述了每项更改预计生效的时间。

| **操作** | **如何处理更改** | **显示时间** |
|----|----|----|
| 创建、更新或删除学习对象 | 同步每15分钟运行一次，然后进行1到5分钟的处理。 | 15到20分钟 |
| 在目录中添加或移除学习对象 | 同步每15分钟运行一次，然后进行1到5分钟的处理。 | 15到20分钟 |
| 在&#x200B;**设置** > **公共目录** > **编辑目录**&#x200B;下添加或删除目录 | 同步每30分钟运行一次，然后进行5到30分钟的处理。 最多允许一天时间显示更改。 | 最多1天 |
| 启用或禁用公共可发现性 | 更改每天应用一次。 | 最多1天 |

## 使用AEM站点上的公共目录内容

了解如何使用Adobe Learning Manager中的公共目录功能，为Adobe Experience Manager (AEM)站点上的匿名访问者提供学习对象和课程模块。

Adobe Learning Manager将“公共目录”功能扩展到支持的AEM学习体验。 匿名访问者可以发现与公共目录关联的学习对象。<!-- and access eligible course modules that authors have enabled for public consumption. -->

### 公开目录可见性

AEM尊重Adobe Learning Manager中的公共目录配置。 为支持AEM学习体验：

- 只有配置为“公共”的目录才对匿名访问者可用。
- 匿名访问者只能查看与公共目录关联的课程和学习路径。
- 未与公共目录关联的学习对象不会向未登录的访客显示。

管理员可以通过在Adobe Learning Manager中导航到&#x200B;**设置** > **公共目录**&#x200B;来管理公共目录可见性。

>[!NOTE]
>
> 在支持的AEM学习体验中，匿名访问者仅可使用与公共目录关联的学习对象。

### 访问AEM站点上的学习内容

匿名访问者无需登录Adobe Learning Manager即可浏览公共目录并查看相关学习对象的详细信息。

在AEM的“学习对象”页面上：

- 访问者无需登录即可查看学习对象详细信息和可用模块。
- 访问者必须登录才能启动模块和访问学习内容。

公司可以公开提供学习对象信息，同时限制已登录学习者访问学习内容。

>[!NOTE]
>
> 公开目录允许访问者发现关联的学习对象，但不授予对底层学习内容的访问权限。

## 常见问题解答

+++ 为什么对学习对象的更改不会立即反映在公共网站上？

对学习对象及其相关元数据的更改可能需要一些时间才会显示在未登录体验中。 与前一个每日出口周期相比，更新时间大约在10至15分钟内。

如果最近的更改在公共站点上不可见，管理员和作者必须先允许同步过程完成，然后才能再次检查。

>[!NOTE]
>
>在功能演示期间观察到10到15分钟的同步间隔。 有关支持的生产时间范围，请参阅已发布的Adobe Learning Manager同步服务级别协议(SLA)。

+++

+++ 为什么管理员无法启用Crawler访问？

Crawler访问用于公共发现功能需要Adobe Learning Manager帐户使用自定义域。 在启用Crawler访问之前，管理员必须验证是否已为该帐户配置了自定义域。

+++
