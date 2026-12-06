---
title: 管理学习对象的搜索元数据
description: 编辑元标题和元描述以控制课程、学习路径和认证在Adobe Learning Manager搜索引擎和AI助理中的显示方式。
source-git-commit: d0e6ca1bc7e74c18b555ee253caae2ee4b7c8943
workflow-type: tm+mt
source-wordcount: '426'
ht-degree: 0%
---
<!--
# Create a course for non-logged-in Learners

Adobe Learning Manager allows Authors to make selected self-paced modules available to visitors without requiring them to sign in. This helps prospective learners preview course content before creating an account and allows organizations to make learning content accessible to a wider audience.

As an Author, you can control which supported course modules are publicly consumable, restrict public access when needed, and manage metadata for courses, learning paths and certifications to improve discoverability through search engines and AI assistants.
-->

# 管理学习对象的搜索元数据

Adobe Learning Manager允许作者管理课程、学习路径和认证的元数据，以通过搜索引擎和AI助理提高可发现性。 这有助于潜在学习者发现相关的学习机会。

作为作者，您可以管理学习对象的元标题和元描述，以控制其信息在搜索结果中的显示方式。

>[!NOTE]
> 
> 只有当管理员激活“公共目录”并将其相关的目录设为公共目录时，才能公开发现学习对象。 自定义元数据编辑需要管理员配置。 搜索和AI发现仅适用于具有自定义域的帐户。

## 编辑学习对象的搜索和AI元数据

管理员启用元数据自动生成功能后，Adobe Learning Manager会自动为课程、学习路径和认证生成元数据，包括元标题、元说明和结构化数据。 搜索引擎和AI助理会使用此信息来发现和显示学习对象详细信息。 他们不会收到模块内容。

仅当管理员在&#x200B;**公共目录**&#x200B;设置中为&#x200B;**作者填写每个学习对象**&#x200B;时，**搜索与AI元数据**&#x200B;页面才可用于发布的课程、学习路径和认证。 如果未启用此选项，Adobe Learning Manager将使用自动生成的元数据。

作者可以为课程、学习路径和认证提供元标题和元描述。 以下是默认值：

- **元标题**：使用学习对象标题。

- **元描述**：使用学习对象简短描述。

要自定义已发布课程的元数据，请执行以下操作：

1. 导航至&#x200B;**课程目录**&#x200B;页面。

2. 打开要编辑其元数据的课程。

   ![课程搜索元数据页面](./assets/course-search-metadata-page.png)

3. 选择&#x200B;**搜索元数据**。

   这将打开课程的&#x200B;**搜索元数据**&#x200B;页面，其中包含以下详细信息：

   1. **元标题**：显示学习对象标题。

   2. **元描述**：显示学习对象简短描述。

4. 选择&#x200B;**“编辑”**。

   ![编辑课程搜索元数据](./assets/edit-course-search-metadata.png)

5. 为课程输入&#x200B;**元标题**&#x200B;和&#x200B;**元描述**。

6. 选择&#x200B;**“保存”**。

   搜索引擎和AI助理使用自定义值，而不是为您编辑的字段自动生成的值。 如果仅自定义元标题或元描述，则其他字段将保留其自动生成的值。

### 常见问题解答

<!--
+++ Why cannot an Author see the public consumption option?

The public consumption controls are available to Authors only after the Administrator enables public content playback in the Public Catalog settings. The Administrator must verify that public content playback is enabled in **Admin Settings** > **Public Catalog**.

+++
-->

+++ 为什么作者无法添加或编辑搜索元数据？

仅在发布学习对象后，用于编辑meta标题和meta描述的选项才可用。 作者必须先发布学习对象，然后才能添加或编辑其搜索元数据。

+++
