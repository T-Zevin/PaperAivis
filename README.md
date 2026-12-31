<p align="center">
  <a href="https://paperaivis.com/"><img src="./paperaivis.png" width="76" alt="PaperAivis"></a>
</p>

<h1 align="center">PaperAivis</h1>

<p align="center"><strong>中英文论文 AIGC 率检测与 AI 学术润色</strong></p>

<p align="center">
  <a href="https://paperaivis.com/"><strong>访问官网</strong></a> ·
  <a href="https://paperaivis.com/sample-report.html">示例报告</a> ·
  <a href="https://paperaivis.com/analyzer.html">开始检测</a> ·
  <a href="https://paperaivis.com/humanizer.html">学术润色</a> ·
  <a href="./README.en.md">English</a>
</p>

PaperAivis 帮助论文作者在投稿或返修前，找到需要复核的句段。你可以从全文评分跳回原文，对照前后的引用、数据和图表，再决定哪里需要改、哪里应该保留。

<a href="https://paperaivis.com/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./homepage-dark.png">
    <img src="./homepage.png" alt="PaperAivis 首页，可进入检测、学术润色或查看示例报告。">
  </picture>
</a>

## v1.9.2 近期更新

- **切换明暗模式**。首次访问默认使用浅色。点击右上角的太阳或月亮图标切换，浏览器会记住选择。报告正文和导出的 PDF、Word 保留原有配色。
- **提交前核对检测范围**。检测页默认展开「提交须知与原文结构」和「检测流程」，方便查看字符限制、参考文献处理方式和计费规则。
- **逐段对照润色稿**。原文与润色结果使用相同的字体和间距。窄屏下，导航和任务信息会随页面宽度调整。
- **快速查找说明**。[常见问题](https://paperaivis.com/help.html)和[公告](https://paperaivis.com/announcements.html)中，较长的文章可通过目录跳到对应小节。手机上也能展开目录选取章节。

## 从一份报告开始

打开[公开示例报告](https://paperaivis.com/sample-report.html)，在「检测结果解读」中点击 **第 20 句**。页面会跳到引言，左侧用黄色标出原句，右侧显示该句的评分。你可以点「上一句段」和「下一句段」连着读，看看前文引用的研究能否支持这句总结。

[![示例报告的原文详情。左侧标出第 20 句，右侧显示句段评分 41%，顶部显示全文评分 6%。](./sentence.png)](https://paperaivis.com/sample-report.html)

同一篇论文里，三个百分数回答了不同的问题。

| 示例数值 | 含义 |
| --- | --- |
| **6%** | 全文 AIGC 率，综合整篇文章的文本特征得出。 |
| **0.3%** | 重点标记句段占检测字符的比例。这篇示例中，62,702 个检测字符里有 174 个位于重点标记句段。 |
| **41%** | 第 20 句的句段评分，也是这篇示例中的最高句段评分。 |

这些分数可以帮助你安排复核顺序，无法据此推算作者用 AI 写了多少字。

## 用一段摘要试试

用下面任意一份练习摘要，就能走完免费检测流程。两份摘要使用同一组虚构的图书馆座位统计数据。

[中文摘要 · 368 字符](./example-zh.txt)　·　[英文摘要 · 758 字符](./example-en.txt)

1. 登录[检测页](https://paperaivis.com/analyzer.html)，阅读并勾选协议，上传一份 TXT 或粘贴摘要正文。
2. 点击「确认费用并检测」，核对应付金额为 **0 元**，再点「免费开始检测」。
3. 在报告里选择一个句段，对照上下文检查时间、数字和结论。

读报告时可以顺手做个小练习。摘要里的阅览室从晚上 9 点延长开放到 11 点，研究者却只在晚上 8 点清点人数。如果润色稿写成“更多学生在晚上 9 点后使用阅览室”，你会保留这句话吗？

<details>
<summary>查看核对思路</summary>

原始记录只支持“晚上 8 点在座的人数增加”。要说明延长开放的两小时里有多少人使用阅览室，需要晚上 9 点以后的记录。即使数字都没改，换一个时间范围也会改变结论。

</details>

## 处理带图表的论文

**需要保留图片、表格和排版时，优先上传 DOCX。** 在「原稿检查」里核对识别到的图片、表格数量和排版状态。PDF、DOC、TXT 和粘贴内容按纯文本处理。

下面是同一份示例报告中的图 1。图和图注保留在正文中，核对时可以直接看到宽度和深度分别对应哪一条尺寸线。

[![示例报告中的图 1。左图标出切槽宽度和深度，右图标出边缘崩缺和表面裂纹，图注紧随原图。](./figure.png)](https://paperaivis.com/sample-report.html)

- **提交前**，展开「预览排除内容」核对系统识别的参考文献。已排除的部分仍保留在报告里，免检测、免计费。
- **确认到账后**，检测自动开始。关掉网页也可以稍后回到[我的任务](https://paperaivis.com/account.html#tasks)查看进度。
- **完成后**，可下载 PDF、Word 或交互式 HTML 报告。系统会在后台生成 PDF，同一份报告再次下载时会复用已生成的文件。新报告自检测完成起保留 **48 小时**，请及时保存。

## 用自己的模型润色

在[模型配置](https://paperaivis.com/models.html)中添加自己的模型 API，选择模型并点击「测试并保存配置」。进入 [AI 学术润色](https://paperaivis.com/humanizer.html)，确认发送范围后点击「开始润色」。授权后，所选正文会经 PaperAivis 发送给你选择的模型服务商。

对照原文核对数字、术语、引用和结论后，可下载 Word 或 TXT。原稿为 DOCX 且段落能可靠对应时，Word 清稿会保留图表和排版。也可以选择纯文本 Word。需要复检时，选定的润色版本会单独保存，方便和原稿对照。

## 费用与隐私

- **检测**支持中文、英文及中英混排，单次 300–150,000 字符。实际检测范围为 **300–1,000 个非空白字符时免费**。超过 1,000 后，全部计费字符按每千 0.70 元计算，不足一千按一千计。英文也按字符计。比如 10,739 个计费字符按 11,000 个收费，共 7.70 元。
- **润色工具免费**，模型调用费用由所选服务商按用量收取。使用检测功能无需配置模型 API。
- **检测在站内处理**。根据[隐私政策](https://paperaivis.com/privacy.html)，上传内容不用于模型训练或建立论文库。通过邮件反馈问题时，请先移除稿件和截图中的个人信息。

[计费说明](https://paperaivis.com/service.html#billing) · [常见问题](https://paperaivis.com/help.html) · [联系团队](mailto:paperaivis@yeah.net)

本仓库提供产品使用指南和练习文本。检测与润色在 [PaperAivis 网站](https://paperaivis.com/)上完成。
