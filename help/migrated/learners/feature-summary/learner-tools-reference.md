---
description: 查找学习者可以使用Adobe Learning Manager模型上下文协议服务器执行哪些操作，以及哪些工具支持每项功能。
jcr-language: en_us
title: 模型上下文协议服务器的学习者工具
exl-id: 4509b984-d0ba-4b7e-a0bb-803aa235fd1e
source-git-commit: 4dd14225ae90a344f9090e7a415077c3b449240b
workflow-type: tm+mt
source-wordcount: '469'
ht-degree: 0%
---

# 模型上下文协议服务器的学习者工具

## 概述

在学习者连接后，每项功能均以登录学习者的身份运行。 请求仅返回学习者可在Adobe Learning Manager中访问的内容。 有关详细信息，请查看[连接您的AI客户端](/help/migrated/learners/feature-summary/connect-ai-client-to-alm-learner.md)。

## 学习者功能

| **功能** | **学习者可以做些什么** | **示例请求** |
|----|----|----|
| 搜索学习内容 | 查找课程、认证和学习路径 | 有哪些领导力课程？ |
| 查看注册 | 检查注册和相应学习 | 我的哪些课程即将过期？ |
| 提出学习问题 | 从学习内容中获取答案 | 在FedRAMP中，供应链风险管理意味着什么？ |
| 生成学习路径 | 创建个性化的学习路径 | 帮助我查找提升项目管理技能的课程。 |
| 保存学习路径 | 保存生成的学习路径 | 保存此学习路径。 |

## 支持的MCP工具

Adobe Learning Manager MCP服务器公开以下学习者工具。

<table>
<colgroup>
<col style="width: 15%" />
<col style="width: 84%" />
</colgroup>
<thead>
<tr>
<th style="text-align: center;"><p><strong>工具名称</strong></p></th>
<th style="text-align: center;"><p><strong>描述</strong></p></th>
</tr>
</thead>
<tbody>
<tr>
<td><p>search_learning_items</p></td>
<td><p>在目录中搜索课程、学习路径、认证、工作辅助、徽章、技能、目录和标签。 按学习者状态、技能、标签、目录、交付格式、价格和语言筛选。 对于主题问题，请使用answer_learning_content_question。 示例：“初学者蟒蛇课程”。</p></td>
</tr>
<tr>
<td><p>list_my_learning_enrollments</p></td>
<td><p>列出学习者的已注册、进行中和已完成的课程、学习路径、认证和工作辅助，以及状态、进度和截止日期。 按学习对象类型或完成状态筛选。 结果首先显示最近的注册。 示例：“What is during now？”</p></td>
</tr>
<tr>
<td><p>get_learning_object</p></td>
<td><p>按ID获取课程、学习路径、认证或工作辅助的完整详细信息，并可选择包含实例、技能和子学习对象。 从search_learning_items或list_my_learning_enrollments获取ID。</p></td>
</tr>
<tr>
<td><p>get_my_learning_profile</p></td>
<td><p>获取学习者的个人资料，包括帐户和经理详细信息。 有关注册和进度，请使用list_my_learning_enrollments。</p></td>
</tr>
<tr>
<td><p>answer_learning_content_question</p></td>
<td><p>根据学习材料回答有关学习内容的问题，并引述到源学习对象。 总结一个学习对象，或针对覆盖范围、深度、先决条件和受众并排比较两个对象。 要查找或列出内容，请使用search_learning_items或list_my_learning_enrollments。 示例：“说明TCP与UDP，如我的网络课程中所述。”</p>
<p>AI客户端合成工具响应中显示的答案。 它的语言模型、首选项、项目说明和问题的措辞可以更改答案的措辞、格式和详细程度。 因此，在Claude或ChatGPT中提供的答案可能与在Adobe Learning Manager学习助手中针对同一问题的答案有所不同。 这是预期行为；Adobe Learning Manager不控制AI客户端的最终演示文稿。</p></td>
</tr>
<tr>
<td><p>personalized_learning_path</p></td>
<td><p>推荐与学习者的目标、主题和需求相匹配的课程。 将批准路径保存到学习者帐户。 列出已保存的路径，或按ID获取一个路径的详细信息。</p></td>
</tr>
</tbody>
</table>

>[!IMPORTANT]
>
>显示的工具名称仅供参考，可能会因客户端实现而异。
