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

## Contents

| Analysis and upload | Review and support |
| --- | --- |
| [Report scores](#from-a-document-score-to-one-sentence) | [Report downloads](#track-a-task-and-download-the-report) |
| [Free trial](#run-your-first-check-with-a-practice-abstract) | [Academic editing](#edit-with-your-own-model) |
| [Full manuscripts](#check-figures-and-costs-before-submitting-a-full-paper) | [10-minute review](#a-10-minute-manuscript-review) |
| [Figures and tables](#which-file-preserves-figures-and-tables) | [Privacy and help](#privacy-and-support) |
| [References and fees](#how-are-references-excluded) | [Recent updates](#recent-updates-in-v192) |

[![PaperAivis homepage in light mode with links to analysis, editing, and the sample report](./homepage.png)](https://paperaivis.com/)

**Explore a report.** Open the [public sample](https://paperaivis.com/sample-report.html) to follow highlighted passages and check figures in context without uploading a manuscript.

**Try a free check.** Download the [English abstract](./example-en.txt) or [Chinese abstract](./example-zh.txt) and open the [analyzer](https://paperaivis.com/analyzer.html). Each abstract qualifies for a free check when submitted separately. No model API key is required.

## From a document score to one sentence

Why does the same report show **6%, 0.3%, and 41%**? In this sample paper about measuring wafer dicing grooves, the three numbers refer to the manuscript as a whole, the length of flagged passages, and a single passage.

[![Overview showing the document score, share of flagged characters, and highest passage score](./overview.png)](https://paperaivis.com/sample-report.html)

| Example | What it measures |
| --- | --- |
| **6%** | The overall AIGC score, which combines text features across the manuscript. |
| **0.3%** | The share of analyzed characters in passages flagged for priority review. Here, 174 of 62,702 characters fall in that group. |
| **41%** | The score for sentence 20, the highest passage score in this example. |

Open the [public sample report](https://paperaivis.com/sample-report.html) and click **第 20 句** (sentence 20) under **检测结果解读** (interpreting the results). The report takes you to the introduction. The selected sentence appears in yellow, with its score on the right. Use **上一句段** and **下一句段** to read the surrounding passages and check whether the cited studies support the summary.

[![Sentence 20 highlighted in the manuscript, with a passage score of 41% and a document score of 6%.](./sentence.png)](https://paperaivis.com/sample-report.html)

The highlighted sentence summarizes three measurement problems. Check whether the cited studies address the location of the groove, the amount of material removed, and the extent of surrounding damage. If the wording is precise and the evidence supports the claim, keeping the original sentence may be the best choice.

**What can a score tell you?** The score reflects patterns in the text. It cannot establish how many words an author wrote with AI or predict the similarity score from a plagiarism checker.

[↑ Back to contents](#contents)

## Run your first check with a practice abstract

Both abstracts describe the same fictional library study. The English version contains **758** non-whitespace characters and the Chinese version contains **368**.

1. Sign in to the [analyzer](https://paperaivis.com/analyzer.html) and review and accept the terms. The title, author, and affiliation fields are optional.
2. Upload one TXT file or paste the abstract into **论文正文** (manuscript text). Check the first and last paragraphs and the character count in the top right.
3. Click **确认费用并检测** (review the fee). Confirm that the amount is **CNY 0**, then click **免费开始检测** (start the free check). When processing finishes, open **检测报告** (reports).

[![The Chinese practice abstract in the analyzer with a count of 368 non-whitespace characters](./submission.png)](https://paperaivis.com/analyzer.html)

Here is a question to keep in mind as you review the text. A library moved closing time from 9 p.m. to 11 p.m., but observers only counted readers at 8 p.m. Would you accept an edit saying that more students used the room after 9 p.m.?

<details>
<summary>Check the reasoning</summary>

The observations support a narrower claim. More seats were occupied at 8 p.m. after the change. To describe use during the extra two hours, the researchers would need observations after 9 p.m. An edit can change the meaning of a finding even when all the numbers stay the same.

</details>

[↑ Back to contents](#contents)

## Check figures and costs before submitting a full paper

After uploading, check the title, abstract, main text, and final paragraph. If appendices or acknowledgments follow the references, make sure the exclusions stop at the end of the bibliography.

### Which file preserves figures and tables?

**Use the original DOCX when layout matters.** After the document loads, check the image count, table count, and layout status under **原稿检查** (document check). If the counts differ, inspect the original file first. Text inside images may be missed, so include essential data in the body or in editable tables.

PaperAivis reads TXT, DOC, PDF, and pasted content as plain text. If a scanned PDF has no extractable text, use an editable copy of the manuscript.

Figure 1 in the sample stays next to its caption. You can compare the labels for groove width and depth with the wording in the manuscript.

[![Figure 1 in the sample report, with groove dimensions, edge damage, and the original caption.](./figure.png)](https://paperaivis.com/sample-report.html)

### How are references excluded?

Open **预览排除内容** (preview exclusions) to check where the bibliography starts and ends. If the boundaries look wrong, check the headings and reference formatting before uploading again. Excluded references remain visible in the report and are omitted from analysis and billing.

**Example.** A manuscript has 14,222 non-whitespace characters. Excluding 3,483 characters of references leaves 10,739 billable characters. Eleven units of 1,000 characters cost **CNY 7.70**.

| Characters analyzed | Fee |
| --- | --- |
| 300–1,000 | Free |
| 1,001–2,000 | CNY 1.40 |
| 10,000 | CNY 7.00 |
| 10,739 | CNY 7.70 |

Each submission accepts 300–150,000 characters in Chinese, English, or both. Letters, digits, and punctuation count. Spaces do not. Above 1,000 characters, the full count rounds up to the next thousand at CNY 0.70 per thousand. The count may differ from Word’s word count. Check the quote before submitting and see the [billing details](https://paperaivis.com/service.html#billing).

[↑ Back to contents](#contents)

## Track a task and download the report

Analysis starts once payment is confirmed. You can close the page and return to [My tasks](https://paperaivis.com/account.html#tasks) to find your task ID, payment status, and progress. Check the title and analysis time before comparing revisions.

| Format | When to use it |
| --- | --- |
| Web or HTML | Jump between passages and the manuscript online or in the downloaded interactive report |
| Word | Edit the manuscript and add comments |
| PDF | Archive or print a copy |

PaperAivis prepares the PDF in the background when the analysis finishes. Once ready, the same file is reused for repeat downloads. **Reports remain online for 48 hours after completion.** Viewing or downloading a report does not extend that window.

[↑ Back to contents](#contents)

## Edit with your own model

**PaperAivis charges no editing fee.** Your model provider bills your API account for usage. Detection alone requires no API key.

1. **Connect a model.** Open [model settings](https://paperaivis.com/models.html), select a provider, enter your API key, and choose a model from the returned list. A short test may incur a charge. Confirm the test and click **测试并保存配置** (test and save).
2. **Choose what to send.** Open the [academic editor](https://paperaivis.com/humanizer.html), check the active connection, and paste a passage or upload a file. Authorize the transfer and click **开始润色** (start editing).
3. **Compare the drafts.** Verify numbers, observation times, and citations. Then check technical terms and any limits on the conclusions. The screenshot uses the Chinese practice abstract and a manually edited version to illustrate the two panes.

[![The original practice abstract and a manual revision side by side, with Word and TXT download options](./editor.png)](https://paperaivis.com/humanizer.html)

In the library study, average occupancy at 8 p.m. rose from 42 to 57 in Room A, an increase of 15. Room B gained 9. “The increase was six seats greater in Room A” preserves the comparison. “Room A gained six seats” changes the finding.

- **Export the revision.** Keep paragraphs and tables in their original structure. When the edited paragraphs align with the source DOCX, the Word export can preserve figures and layout. You can also export plain text in Word or TXT.
- **Review the changes.** Starting from your own unexpired report lets you authorize an optional internal check. This produces no new report and may incur model charges. For a separate report, select **检测此版本** (check this version) and review the quote before submitting. The revision is saved separately.

[↑ Back to contents](#contents)

## A 10-minute manuscript review

Try this on your own or with a research group. All you need is this guide and the [public report](https://paperaivis.com/sample-report.html). You can leave your manuscript on your computer.

1. **2 minutes to check a quote.** Use the [billing example](#how-are-references-excluded) to explain why a manuscript with 14,222 characters costs CNY 7.70. Which characters did the system exclude, and when did it round up?
2. **5 minutes to check a sentence and a figure.** Find [sentence 20](#from-a-document-score-to-one-sentence) among the 451 scored passages in the sample. What do the 6% document score and the 41% passage score tell you? Then locate the two dimension lines for groove width and depth in [Figure 1](#which-file-preserves-figures-and-tables).
3. **3 minutes to spot an added assumption.** The draft says, “The measurements under the two lighting conditions were 0.8 mm and 1.3 mm.” The revision says, “Compared with standard lighting, the measurement increased from 0.8 mm to 1.3 mm.” Both numbers survived the edit. Would you accept it?

<details>
<summary>Check the assumptions in the revision</summary>

The revision names standard lighting as the baseline and describes a directional change. The draft establishes neither point. Check the methods, group labels, and original figure. If the evidence is missing, keep the two measurements side by side.

</details>

For a thesis, check that the abstract stays within the scope of the study. For a journal revision, match group labels, time points, and units to the figure captions. When several authors edit a manuscript, use the annotated Word report to agree on terminology and record comments.

[↑ Back to contents](#contents)

## Privacy and support

PaperAivis runs detection on its own servers. Under the [privacy policy](https://paperaivis.com/privacy.html), uploaded manuscripts are excluded from model training and paper databases. Editing sends the text you authorize through PaperAivis to your chosen provider. Before submitting unpublished work, check the requirements of your institution and coauthors.

For help with uploads, payments, or downloads, email [paperaivis@yeah.net](mailto:paperaivis@yeah.net) with your task ID, the time of the issue, and a redacted screenshot. Please keep passwords, API keys, and manuscripts out of support emails.

[↑ Back to contents](#contents)

## Recent updates in v1.9.2

- **Light and dark modes.** The site opens in light mode on your first visit. Use the sun or moon icon in the top right to switch themes. Your browser remembers your choice. Report pages keep the original document colors, as do PDF and Word exports.
- **Submission guidance.** The analyzer now shows submission instructions and detection steps by default. Check character limits, reference exclusions, and pricing before you upload.
- **Side-by-side editing.** The original and revised text use matching fonts and spacing. Navigation and task details adapt to smaller screens.
- **Article navigation.** Longer articles in the [help center](https://paperaivis.com/help.html) and [announcements](https://paperaivis.com/announcements.html) include a table of contents. On mobile, expand it to jump to a section.

This repository contains the product guide and practice abstracts. Detection and editing run on the [PaperAivis website](https://paperaivis.com/).

[↑ Back to contents](#contents)
