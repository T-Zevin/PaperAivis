<h1 align="center"><a href="https://paperaivis.com/"><img src="./paperaivis.png" width="44" height="44" align="middle" alt=""></a> PaperAivis</h1>

<p align="center"><strong>AI detection and editing for Chinese and English academic writing</strong></p>

<p align="center">
  <a href="https://paperaivis.com/analyzer.html"><img src="./badges/analyze-en.png" width="134" height="30" alt="AIGC Analyze"></a>
  <a href="https://paperaivis.com/sample-report.html"><img src="./badges/report-en.png" width="134" height="30" alt="DEMO Report"></a>
  <a href="https://paperaivis.com/humanizer.html"><img src="./badges/edit-en.png" width="134" height="30" alt="AI Edit text"></a>
  <a href="https://paperaivis.com/models.html"><img src="./badges/models-en.png" width="134" height="30" alt="API Models"></a>
</p>

<p align="center">
  <a href="https://paperaivis.com/">Homepage</a>　·　<a href="https://paperaivis.com/help.html">FAQ</a>　·　<a href="./README.md">简体中文</a>
</p>

[![PaperAivis homepage in light mode with links to analysis, editing, and the sample report](./homepage.png)](https://paperaivis.com/)

### Contents

<table>
  <thead>
    <tr><th width="460" align="left">🔍 Detection</th><th width="460" align="left">📝 Reports</th></tr>
  </thead>
  <tbody>
    <tr>
      <td><code>01</code> <a href="#01-read-the-sample-report">Sample</a></td>
      <td><code>06</code> <a href="#06-track-and-download-reports">Downloads</a></td>
    </tr>
    <tr>
      <td><code>02</code> <a href="#02-try-a-free-check">Free trial</a></td>
      <td><code>07</code> <a href="#07-edit-with-your-own-model">AI editing</a></td>
    </tr>
    <tr>
      <td><code>03</code> <a href="#03-upload-a-manuscript">Upload</a></td>
      <td><code>08</code> <a href="#08-a-10-minute-manuscript-review">Review</a></td>
    </tr>
    <tr>
      <td><code>04</code> <a href="#04-check-figures-in-context">Figures</a></td>
      <td><code>09</code> <a href="#09-privacy-and-support">Support</a></td>
    </tr>
    <tr>
      <td><code>05</code> <a href="#05-references-and-pricing">Pricing</a></td>
      <td><code>10</code> <a href="#10-recent-updates">Updates</a></td>
    </tr>
  </tbody>
</table>

<a name="from-a-document-score-to-one-sentence"></a>

## 01 Read the sample report

**Why does sentence 20 score 41% when the whole paper scores 6%?** Open the [sample report](https://paperaivis.com/sample-report.html). Under **检测结果解读**, select **第 20 句** to jump to the highlighted sentence.

[![Sentence 20 highlighted in the manuscript, with a passage score of 41% and a document score of 6%.](./sentence.png)](https://paperaivis.com/sample-report.html)

The sentence summarizes three measurements. Check whether the studies cited nearby address groove position, material removed, and surrounding damage. If the evidence supports the wording, you can keep the sentence.

<details>
<summary><strong>View the overview and compare 6%, 0.3%, and 41%</strong></summary>

[![Overview showing the document score, share of flagged characters, and highest passage score](./overview.png)](https://paperaivis.com/sample-report.html)

| Example | What it measures |
| --- | --- |
| **6%** | The overall AIGC score, which combines text features across the manuscript. |
| **0.3%** | The share of analyzed characters in passages flagged for priority review. Here, 174 of 62,702 characters fall in that group. |
| **41%** | The score for sentence 20, the highest passage score in this example. |

</details>

> The score reflects patterns in the text. It cannot establish how much an author wrote with AI or predict a similarity score.

<p align="right"><a href="#contents">Back to contents ↑</a></p>

<a name="run-your-first-check-with-a-practice-abstract"></a>

## 02 Try a free check

[English abstract · 758 characters](./example-en.txt)　 /　 [Chinese abstract · 368 characters](./example-zh.txt)

Choose either version of this fictional library study. No personal manuscript or API key is required.

1. Sign in to the [analyzer](https://paperaivis.com/analyzer.html) and review and accept the terms. The title, author, and affiliation fields are optional.
2. Upload one TXT file or paste the abstract into **论文正文** (manuscript text). Check the first and last paragraphs and the character count in the top right.
3. Click **确认费用并检测** (review the fee). Confirm that the amount is **CNY 0**, then click **免费开始检测** (start the free check). When processing finishes, open **检测报告** (reports).

<details>
<summary><strong>See the submission form</strong></summary>

[![The Chinese practice abstract in the analyzer with a count of 368 non-whitespace characters](./submission.png)](https://paperaivis.com/analyzer.html)

</details>

<details>
<summary><strong>Exercise · Can an 8 p.m. count tell us about 9 p.m.?</strong></summary>

Here is a question to keep in mind as you review the text. A library moved closing time from 9 p.m. to 11 p.m., but observers only counted readers at 8 p.m. Would you accept an edit saying that more students used the room after 9 p.m.?

The observations support a narrower claim. More seats were occupied at 8 p.m. after the change. To describe use during the extra two hours, the researchers would need observations after 9 p.m. An edit can change the meaning of a finding even when all the numbers stay the same.

</details>

<p align="right"><a href="#contents">Back to contents ↑</a></p>

<a name="check-figures-and-costs-before-submitting-a-full-paper"></a>

## 03 Upload a manuscript

On the [analysis page](https://paperaivis.com/analyzer.html), you can add a title, author, and affiliation. Then choose a format.

- **Papers with figures or tables.** Upload the original DOCX. Check image and table counts and layout status under **原稿检查**. Include critical values in editable text because text inside images may be missed.
- **Plain text.** Paste the text or upload TXT, DOC, or PDF. If a scanned PDF contains no extractable text, use an editable copy.

Check the abstract, main text, and last paragraph. Make sure the system has included any appendices or acknowledgments that follow the bibliography.

<p align="right"><a href="#contents">Back to contents ↑</a></p>

<a name="which-file-preserves-figures-and-tables"></a>

## 04 Check figures in context

**Does the sentence describe width or depth?** The sample keeps Figure 1 with its caption. In the left panel, the horizontal dimension shows opening width and the vertical one shows depth.

[![Figure 1 in the sample report, with groove dimensions, edge damage, and the original caption.](./figure.png)](https://paperaivis.com/sample-report.html)

When reviewing your results, match each highlighted claim to the correct group, time point, value, and unit in the figure.

<p align="right"><a href="#contents">Back to contents ↑</a></p>

<a name="how-are-references-excluded"></a>

## 05 References and pricing

Open **预览排除内容** (preview exclusions) to check where the bibliography starts and ends. If the boundaries look wrong, check the headings and reference formatting before uploading again. Excluded references remain visible in the report and are omitted from analysis and billing.

**How much does a full paper cost?**

Subtract 3,483 reference characters from 14,222 characters. The remaining **10,739 characters** round up to 11 units, so the total is **11 × CNY 0.70 = CNY 7.70**.

| Characters analyzed | Fee |
| --- | --- |
| 300–1,000 | Free |
| 1,001–2,000 | CNY 1.40 |
| 10,000 | CNY 7.00 |
| 10,739 | CNY 7.70 |

Each submission accepts 300–150,000 characters in Chinese, English, or both. Letters, digits, and punctuation count. Spaces do not. Above 1,000 characters, the full count rounds up to the next thousand at CNY 0.70 per thousand. The count may differ from Word’s word count. Check the quote before submitting and see the [billing details](https://paperaivis.com/service.html#billing).

<p align="right"><a href="#contents">Back to contents ↑</a></p>

<a name="track-a-task-and-download-the-report"></a>

## 06 Track and download reports

Analysis starts once payment is confirmed. You can close the page and return to [My tasks](https://paperaivis.com/account.html#tasks) to find your task ID, payment status, and progress. Check the title and analysis time before comparing revisions.

| Format | When to use it |
| --- | --- |
| Web or HTML | Jump between passages and the manuscript online or in the downloaded interactive report |
| Word | Edit the manuscript and add comments |
| PDF | Archive or print a copy |

PaperAivis prepares the PDF in the background when the analysis finishes. Once ready, the same file is reused for repeat downloads. **Reports remain online for 48 hours after completion.** Viewing or downloading a report does not extend that window.

<p align="right"><a href="#contents">Back to contents ↑</a></p>

<a name="edit-with-your-own-model"></a>

## 07 Edit with your own model

**PaperAivis charges no editing fee.** Your model provider bills your API account for usage. Detection alone requires no API key.

1. Open [model settings](https://paperaivis.com/models.html). Choose a provider, enter your API key, select a model, and click **测试并保存配置**. The test may incur a small charge.
2. Open the [editor](https://paperaivis.com/humanizer.html). Confirm the connection, add your text, authorize the transfer, and click **开始润色**.
3. Compare numbers, terminology, citations, and conclusions. The example below uses a manually edited revision of the practice abstract.

[![The original practice abstract and a manual revision side by side, with Word and TXT download options](./editor.png)](https://paperaivis.com/humanizer.html)

In the library study, average occupancy at 8 p.m. rose from 42 to 57 in Room A, an increase of 15. Room B gained 9. “The increase was six seats greater in Room A” preserves the comparison. “Room A gained six seats” changes the finding.

<details>
<summary><strong>Export a revision or request another check</strong></summary>

- **Export the revision.** Keep paragraphs and tables in their original structure. When the edited paragraphs align with the source DOCX, the Word export can preserve figures and layout. You can also export plain text in Word or TXT.
- **Review the changes.** Starting from your own unexpired report lets you authorize an optional internal check. This produces no new report and may incur model charges. For a separate report, select **检测此版本** (check this version) and review the quote before submitting. The revision is saved separately.

</details>

<p align="right"><a href="#contents">Back to contents ↑</a></p>

<a name="a-10-minute-manuscript-review"></a>

## 08 A 10-minute manuscript review

Try this on your own or with a research group. All you need is this guide and the [public report](https://paperaivis.com/sample-report.html). You can leave your manuscript on your computer.

1. **2 minutes to check a quote.** Use the [billing example](#05-references-and-pricing) to explain why a manuscript with 14,222 characters costs CNY 7.70. Which characters did the system exclude, and when did it round up?
2. **5 minutes to check a sentence and a figure.** Find [sentence 20](#01-read-the-sample-report) among the 451 scored passages in the sample. What do the 6% document score and the 41% passage score tell you? Then locate the two dimension lines for groove width and depth in [Figure 1](#04-check-figures-in-context).
3. **3 minutes to spot an added assumption.** The draft says, “The measurements under the two lighting conditions were 0.8 mm and 1.3 mm.” The revision says, “Compared with standard lighting, the measurement increased from 0.8 mm to 1.3 mm.” Both numbers survived the edit. Would you accept it?

<details>
<summary>Check the assumptions in the revision</summary>

The revision names standard lighting as the baseline and describes a directional change. The draft establishes neither point. Check the methods, group labels, and original figure. If the evidence is missing, keep the two measurements side by side.

</details>

For a thesis, check that the abstract stays within the scope of the study. For a journal revision, match group labels, time points, and units to the figure captions. When several authors edit a manuscript, use the annotated Word report to agree on terminology and record comments.

<p align="right"><a href="#contents">Back to contents ↑</a></p>

<a name="privacy-and-support"></a>

## 09 Privacy and support

PaperAivis runs detection on its own servers. Under the [privacy policy](https://paperaivis.com/privacy.html), uploaded manuscripts are excluded from model training and paper databases. Editing sends the text you authorize through PaperAivis to your chosen provider. Before submitting unpublished work, check the requirements of your institution and coauthors.

For help with uploads, payments, or downloads, email [paperaivis@yeah.net](mailto:paperaivis@yeah.net) with your task ID, the time of the issue, and a redacted screenshot. Please keep passwords, API keys, and manuscripts out of support emails.

<p align="right"><a href="#contents">Back to contents ↑</a></p>

<a name="recent-updates-in-v192"></a>

## 10 Recent updates

**v1.9.2**　·　[Announcements](https://paperaivis.com/announcements.html)　·　[Help center](https://paperaivis.com/help.html)

- **Light and dark modes.** The site opens in light mode on your first visit. Use the sun or moon icon in the top right to switch themes. Your browser remembers your choice. Report pages keep the original document colors, as do PDF and Word exports.
- **Submission guidance.** The analyzer now shows submission instructions and detection steps by default. Check character limits, reference exclusions, and pricing before you upload.
- **Side-by-side editing.** The original and revised text use matching fonts and spacing. Navigation and task details adapt to smaller screens.
- **Article navigation.** Longer articles in the [help center](https://paperaivis.com/help.html) and [announcements](https://paperaivis.com/announcements.html) include a table of contents. On mobile, expand it to jump to a section.

<p align="right"><a href="#contents">Back to contents ↑</a></p>

<p align="center"><a href="https://paperaivis.com/"><img src="./paperaivis.png" width="36" alt="PaperAivis"></a><br><strong>PaperAivis</strong><br><a href="https://paperaivis.com/">paperaivis.com</a> &nbsp; · &nbsp; <a href="mailto:paperaivis@yeah.net">paperaivis@yeah.net</a></p>
