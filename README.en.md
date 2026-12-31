<p align="center">
  <a href="https://paperaivis.com/"><img src="./paperaivis.png" width="76" alt="PaperAivis"></a>
</p>

<h1 align="center">PaperAivis</h1>

<p align="center"><strong>AI writing detection and academic editing for Chinese and English manuscripts</strong></p>

<p align="center">
  <a href="https://paperaivis.com/"><strong>Website</strong></a> ·
  <a href="https://paperaivis.com/sample-report.html">Sample report</a> ·
  <a href="https://paperaivis.com/analyzer.html">Analyze</a> ·
  <a href="https://paperaivis.com/humanizer.html">Edit</a> ·
  <a href="./README.md">简体中文</a>
</p>

PaperAivis helps authors review a manuscript before submission or revision. Jump from an overall score to a highlighted passage, read the surrounding sentences, and check the citations, data, and figures before deciding what to change. The website interface is in Chinese.

<a href="https://paperaivis.com/">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./homepage-dark.png">
    <img src="./homepage.png" alt="PaperAivis homepage with links to analysis, editing, and a sample report.">
  </picture>
</a>

## Recent updates in v1.9.2

- **Light and dark modes.** The site opens in light mode on your first visit. Use the sun or moon icon in the top right to switch themes. Your browser remembers your choice. Report pages keep the original document colors, as do PDF and Word exports.
- **Submission guidance.** The analyzer now shows submission instructions and detection steps by default. Check character limits, reference exclusions, and pricing before you upload.
- **Side-by-side editing.** The original and revised text use matching fonts and spacing. Navigation and task details adapt to smaller screens.
- **Article navigation.** Longer articles in the [help center](https://paperaivis.com/help.html) and [announcements](https://paperaivis.com/announcements.html) include a table of contents. On mobile, expand it to jump to a section.

## Explore a report

Open the [public sample report](https://paperaivis.com/sample-report.html) and click **第 20 句** (sentence 20) under **检测结果解读** (interpreting the results). The report takes you to the introduction. The selected sentence appears in yellow, with its score on the right. Use **上一句段** and **下一句段** to read the surrounding passages and check whether the cited studies support the summary.

[![Sentence 20 highlighted in the manuscript, with a passage score of 41% and a document score of 6%.](./sentence.png)](https://paperaivis.com/sample-report.html)

The report shows three percentages for this manuscript.

| Example | What it measures |
| --- | --- |
| **6%** | The overall AIGC score, which combines text features across the manuscript. |
| **0.3%** | The share of analyzed characters in passages flagged for priority review. Here, 174 of 62,702 characters fall in that group. |
| **41%** | The score for sentence 20, the highest passage score in this example. |

Use these figures to decide where to start reading. They cannot establish how much text an author wrote with AI.

## Try a short abstract

Both practice abstracts describe the same fictional library study. Either one fits within the free tier.

[English abstract · 758 characters](./example-en.txt) · [Chinese abstract · 368 characters](./example-zh.txt)

1. Sign in to the [analyzer](https://paperaivis.com/analyzer.html), review and accept the terms, then upload one TXT file or paste its contents.
2. Click **确认费用并检测** (review the fee), check that the amount is **CNY 0**, then click **免费开始检测** (start the free check).
3. Open a passage in the report and check the timing, numbers, and conclusions against the surrounding text.

Here is a question to keep in mind as you review the text. A library moved closing time from 9 p.m. to 11 p.m., but observers only counted readers at 8 p.m. Would you accept an edit saying that more students used the room after 9 p.m.?

<details>
<summary>Check the reasoning</summary>

The observations support a narrower claim. More seats were occupied at 8 p.m. after the change. To describe use during the extra two hours, the researchers would need observations after 9 p.m. An edit can change the meaning of a finding even when all the numbers stay the same.

</details>

## Keep figures in context

**Upload a DOCX file to preserve figures, tables, and formatting.** Check the image and table counts and the layout status under **原稿检查** (document check). PaperAivis reads PDF, DOC, TXT, and pasted content as plain text.

Figure 1 in the sample stays next to its caption. You can compare the labels for groove width and depth with the wording in the manuscript.

[![Figure 1 in the sample report, with groove dimensions, edge damage, and the original caption.](./figure.png)](https://paperaivis.com/sample-report.html)

- **Before submitting**, open **预览排除内容** to check which references were excluded. They remain visible in the report and are excluded from analysis and billing.
- **Once payment is confirmed**, analysis starts automatically. You can close the page and return to [My tasks](https://paperaivis.com/account.html#tasks) to check progress.
- **After completion**, download a PDF, Word, or interactive HTML report. PaperAivis prepares the PDF in the background and reuses the same file for repeat downloads. New reports are available for **48 hours** from completion.

## Edit with your own model

Connect your API in [model settings](https://paperaivis.com/models.html), select a model, and click **测试并保存配置** (test and save). In the [academic editor](https://paperaivis.com/humanizer.html), review the text you are authorizing and click **开始润色** (start editing). With your permission, PaperAivis sends the selected text to your chosen provider.

Compare the draft with the original, paying particular attention to numbers, terminology, citations, and conclusions. Download the result as Word or TXT. When the edited paragraphs align with the source DOCX, the Word export keeps the original figures and formatting. A plain-text Word option is also available. If you request another check, the selected revision is saved separately from the original.

## Pricing and privacy

- **Detection** accepts 300–150,000 characters in Chinese, English, or both. Checks covering **300–1,000 non-whitespace characters are free**. Above 1,000, the entire billable count is rounded up to the next thousand at CNY 0.70 per thousand. For example, 10,739 billable characters cost CNY 7.70. English text is counted by character.
- **Editing** carries no platform fee. Your model provider bills API usage. Detection requires no model API key.
- **PaperAivis runs detection on its own servers.** Under the [privacy policy](https://paperaivis.com/privacy.html), uploaded manuscripts are excluded from model training and paper databases. Please remove identifying details before emailing support.

[Billing details](https://paperaivis.com/service.html#billing) · [Help center](https://paperaivis.com/help.html) · [Email the team](mailto:paperaivis@yeah.net)

This repository contains a user guide and practice abstracts. Detection and editing run on the [PaperAivis website](https://paperaivis.com/).
