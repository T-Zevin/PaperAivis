<h1 align="center"><a href="https://paperaivis.com/"><img src="./paperaivis.png" width="44" height="44" align="middle" alt=""></a> PaperAivis</h1>

<p align="center"><strong>专注于中英文学术文本检测与 AI 学术润色</strong></p>

<p align="center">
  <a href="https://paperaivis.com/analyzer.html"><img src="./badges/analyze-zh.png" width="134" height="30" alt="AIGC 开始检测"></a>
  <a href="https://paperaivis.com/sample-report.html"><img src="./badges/report-zh.png" width="134" height="30" alt="DEMO 示例报告"></a>
  <a href="https://paperaivis.com/humanizer.html"><img src="./badges/edit-zh.png" width="134" height="30" alt="AI 学术润色"></a>
  <a href="https://paperaivis.com/models.html"><img src="./badges/models-zh.png" width="134" height="30" alt="API 模型配置"></a>
</p>

<p align="center">
  <a href="https://paperaivis.com/">官网首页</a>　·　<a href="https://paperaivis.com/help.html">常见问题</a>　·　<a href="./README.en.md">English</a>
</p>

[![浅色模式下的 PaperAivis 首页，含检测、润色及示例报告入口](./homepage.png)](https://paperaivis.com/)

### 目录

<table>
  <thead>
    <tr><th width="460" align="left">🔍 检测与计费</th><th width="460" align="left">📝 报告与修改</th></tr>
  </thead>
  <tbody>
    <tr>
      <td><code>01</code> <a href="#01-从全文评分定位到原句">报告解读</a></td>
      <td><code>06</code> <a href="#06-查看进度与下载报告">下载报告</a></td>
    </tr>
    <tr>
      <td><code>02</code> <a href="#02-用一段摘要免费试用">免费试用</a></td>
      <td><code>07</code> <a href="#07-用自己的模型润色论文">学术润色</a></td>
    </tr>
    <tr>
      <td><code>03</code> <a href="#03-上传论文与核对正文">上传论文</a></td>
      <td><code>08</code> <a href="#08-用十分钟自查论文">自查练习</a></td>
    </tr>
    <tr>
      <td><code>04</code> <a href="#04-在原文中核对图表">核对图表</a></td>
      <td><code>09</code> <a href="#09-隐私与使用支持">隐私说明</a></td>
    </tr>
    <tr>
      <td><code>05</code> <a href="#05-参考文献与计费">计费规则</a></td>
      <td><code>10</code> <a href="#10-近期更新">近期更新</a></td>
    </tr>
  </tbody>
</table>

<a name="从全文评分找到值得复核的一句话"></a>

## 01 从全文评分定位到原句

**全文 6%，第 20 句却有 41%，该改吗？** 在[公开示例报告](https://paperaivis.com/sample-report.html)的「检测结果解读」中点击「第 20 句」，就能看到下图。

[![示例报告的原文详情。左侧标出第 20 句，右侧显示句段评分 41%，顶部显示全文评分 6%。](./sentence.png)](https://paperaivis.com/sample-report.html)

这句话概括了切槽位置、材料去除量和周边损伤三个测量问题。点「上一句段」和「下一句段」，检查前文引用的研究能否逐项支持这句话。证据充分、表述准确时，可以保留原句。

<details>
<summary><strong>展开报告总览，区分 6%、0.3% 和 41%</strong></summary>

[![示例报告总览。全文评分、标记字符占比和最高句段评分分开列出](./overview.png)](https://paperaivis.com/sample-report.html)

| 示例数值 | 含义 |
| --- | --- |
| **6%** | 全文 AIGC 率，综合整篇文章的文本特征得出。 |
| **0.3%** | 重点标记句段占检测字符的比例。这篇示例中，62,702 个检测字符里有 174 个位于重点标记句段。 |
| **41%** | 第 20 句的句段评分，也是这篇示例中的最高句段评分。 |

</details>

> AIGC 率反映文本特征。它无法说明作者用 AI 写了多少字，也不能预测论文查重率。

<p align="right"><a href="#目录">返回目录 ↑</a></p>

<a name="用一段摘要完成首次检测"></a>

## 02 用一段摘要免费试用

[中文摘要 · 368 字符](./example-zh.txt)　 /　 [英文摘要 · 758 字符](./example-en.txt)

任选一份虚构的图书馆研究摘要即可体验，无需提交个人论文或配置模型 API。

1. 登录[检测页](https://paperaivis.com/analyzer.html)，阅读并勾选协议。标题、作者和单位可选填。
2. 上传一份 TXT，或复制摘要粘贴到「论文正文」。检查首尾两段是否完整，并核对右上角的字符数。
3. 点击「确认费用并检测」，核对应付金额为 **0 元**，再点「免费开始检测」。完成后从「检测报告」打开结果。

<details>
<summary><strong>查看摘要提交界面</strong></summary>

[![将中文练习摘要粘贴至检测页，页面显示 368 个非空白字符](./submission.png)](https://paperaivis.com/analyzer.html)

</details>

<details>
<summary><strong>练习 · 晚八时的记录能说明晚九时的情况吗？</strong></summary>

读报告时可以顺手做个小练习。摘要里的阅览室从晚上 9 点延长开放到 11 点，研究者却只在晚上 8 点清点人数。如果润色稿写成“更多学生在晚上 9 点后使用阅览室”，你会保留这句话吗？

原始记录只支持“晚上 8 点在座的人数增加”。要说明延长开放的两小时里有多少人使用阅览室，需要晚上 9 点以后的记录。即使数字都没改，换一个时间范围也会改变结论。

</details>

<p align="right"><a href="#目录">返回目录 ↑</a></p>

<a name="提交整篇论文前先核对图表和费用"></a>

## 03 上传论文与核对正文

在[检测页](https://paperaivis.com/analyzer.html)选填标题、作者和单位，再按原稿类型选择提交方式。

- **带图表的论文**　优先上传原始 DOCX。在「原稿检查」核对识别到的图片、表格数量和排版状态。图片里的文字可能无法提取，关键数据建议同时写进正文或表格。
- **纯文字稿件**　可直接粘贴正文，或上传 TXT、DOC、PDF。扫描版 PDF 无法提取文字时，请换用可编辑文稿。

提交前，检查摘要、正文和末段是否读全，确认附录和致谢仍在检测范围内。

<p align="right"><a href="#目录">返回目录 ↑</a></p>

<a name="哪种文件适合保留图表"></a>

## 04 在原文中核对图表

**这句话描述的是宽度还是深度？** 示例报告保留了原图和图注。图 1 左侧的横向尺寸线标出开口宽度，纵向尺寸线标出深度。

[![示例报告中的图 1。左图标出切槽宽度和深度，右图标出边缘崩缺和表面裂纹，图注紧随原图。](./figure.png)](https://paperaivis.com/sample-report.html)

核对自己的结果段时，把标注句与图表放在一起，逐项确认组别、时间点、数值和单位。

<p align="right"><a href="#目录">返回目录 ↑</a></p>

<a name="参考文献怎么扣除"></a>

## 05 参考文献与计费

展开「预览排除内容」，核对参考文献起止位置。范围有误时，检查章节标题和文献条目格式，再重新上传。已排除的参考文献仍保留在报告中，不参与检测和计费。

**一杯奶茶钱检测AIGC率，具体怎么算？**

原稿共 14,222 个字符，扣除参考文献的 3,483 个字符后，实际检测 **10,739 个字符**。向上取整后按 11 个千字符计费，共 **11 × 0.70 = 7.70 元**。

| 实际检测字符数 | 费用 |
| --- | --- |
| 300–1,000 | 免费 |
| 1,001–2,000 | 1.40 元 |
| 10,000 | 7.00 元 |
| 10,739 | 7.70 元 |

单次提交支持 300–150,000 字符，中文、英文和混排稿均按非空白字符计数，字母、数字和标点都计入。超过 1,000 后按全部计费字符向上取整至千位，每千字符 0.70 元。Word 的字数统计可能与页面不同，请以提交前的[报价与计费说明](https://paperaivis.com/service.html#billing)为准。

<p align="right"><a href="#目录">返回目录 ↑</a></p>

<a name="查看进度与下载报告"></a>

## 06 查看进度与下载报告

付费订单到账后自动开始检测。关掉页面后，仍可在[我的任务](https://paperaivis.com/account.html#tasks)查看任务编号、付款状态和处理进度。打开报告时，先核对标题和检测时间，避免把不同版本的结果混在一起。

| 建议格式 | 使用场景 |
| --- | --- |
| 网页或 HTML | 在原文和句段明细之间跳转，下载交互式 HTML 后也可定位句段 |
| Word | 按标注逐段修改并添加批注 |
| PDF | 保存定稿记录或打印 |

检测完成后，系统会在后台生成 PDF。文件就绪后可直接下载，重复下载同一份报告会复用已生成的文件。**在线报告自任务完成起保留 48 小时**，查看或下载不会延长保留期。

<p align="right"><a href="#目录">返回目录 ↑</a></p>

<a name="用自己的模型润色论文"></a>

## 07 用自己的模型润色论文

**PaperAivis 不收取润色工具费。** 模型服务商按实际用量从你的 API 账户收费。只使用检测功能时，无需提供 API Key。

1. 在[模型配置](https://paperaivis.com/models.html)选择服务商，填写 API Key，选定模型后点击「测试并保存配置」。短文本测试可能产生调用费。
2. 进入 [AI 学术润色](https://paperaivis.com/humanizer.html)，核对当前连接。上传文档或粘贴选段，确认正文发送授权后点击「开始润色」。
3. 对照原稿核对数据、术语、引用和结论。下图用练习摘要和手工改写稿演示。

[![左侧是图书馆练习摘要，右侧为手工改写示例，下方可导出 Word 或 TXT](./editor.png)](https://paperaivis.com/humanizer.html)

例如，甲室晚八时平均在座人数从 42 人增至 57 人，增加了 15 人。乙室同期增加了 9 人。改写为“甲室比乙室多增加 6 人”保留了比较关系，写成“甲室增加了 6 人”就改变了原意。

<details>
<summary><strong>导出润色稿与复检</strong></summary>

- **导出修改稿。** 使用原生 DOCX 并保持段落和表格结构，段落对齐成功后，Word 清稿可保留图表和原排版。也可选择纯文本 Word 或 TXT。
- **检查修改。** 从本人有效报告进入润色，可按需授权内部检查。该检查不生成新报告，模型调用仍可能产生费用。需要独立报告时，选择「检测此版本」，核对报价后提交。复检版本与原稿分别保存。

</details>

<p align="right"><a href="#目录">返回目录 ↑</a></p>

<a name="10-分钟论文自查"></a>

## 08 用十分钟自查论文

可以独自练习，也可以在课题组会上分工核对。下面三步只用本页的例子和[公开报告](https://paperaivis.com/sample-report.html)，无需提交自己的论文。

1. **2 分钟，核对一笔报价。** 回到[计费示例](#05-参考文献与计费)，试着算出 14,222 个字符的稿件为什么只收 7.70 元。你能指出排除了哪些内容、什么时候向上取整吗？
2. **5 分钟，核对一句话和一张图。** 在示例报告的 451 个可评估句段中找到[第 20 句](#01-从全文评分定位到原句)，说说全文的 6% 和这一句的 41% 分别表示什么。再看[图 1](#04-在原文中核对图表)，找出标示切槽宽度和深度的两条尺寸线。
3. **3 分钟，找出改写里新增的条件。** 假设原稿只写了“不同光照条件下，测量值分别为 0.8 mm 和 1.3 mm”。改写后变成“与常规光照相比，测量值从 0.8 mm 增至 1.3 mm”。两个数字都没变，这句能直接采用吗？

<details>
<summary>查看改写中的问题</summary>

改写把“常规光照”设为基准，还把两个测量值写成了有方向的变化。原句没有提供这两项信息。先核对方法、组别和原始图表。如果没有相应证据，保留原句的并列描述。

</details>

毕业论文定稿时，重点核对摘要结论是否超出了研究范围。期刊返修时，逐项核对图注、组别、时间点和单位。多人合稿时，可用带标注的 Word 报告统一术语并记录修改意见。

<p align="right"><a href="#目录">返回目录 ↑</a></p>

<a name="隐私与使用支持"></a>

## 09 隐私与使用支持

检测在 PaperAivis 站内处理。根据[隐私政策](https://paperaivis.com/privacy.html)，上传内容不用于训练模型或建立论文库。使用润色时，经你授权的正文会通过本站发送给所选模型服务商。提交未公开稿件前，请确认所在单位及合作者允许相应的数据处理方式。

遇到解析、支付或下载问题，可发送任务编号、发生时间和已脱敏的错误截图至 [paperaivis@yeah.net](mailto:paperaivis@yeah.net)。请勿发送密码、API Key 或完整稿件。

<p align="right"><a href="#目录">返回目录 ↑</a></p>

<a name="v192-近期更新"></a>

## 10 近期更新

**v1.9.2**　·　[公告通知](https://paperaivis.com/announcements.html)　·　[常见问题](https://paperaivis.com/help.html)

- **切换明暗模式**。首次访问默认使用浅色。点击右上角的太阳或月亮图标切换，浏览器会记住选择。报告正文和导出的 PDF、Word 保留原有配色。
- **提交前核对检测范围**。检测页默认展开「提交须知与原文结构」和「检测流程」，方便查看字符限制、参考文献处理方式和计费规则。
- **逐段对照润色稿**。原文与润色结果使用相同的字体和间距。窄屏下，导航和任务信息会随页面宽度调整。
- **快速查找说明**。[常见问题](https://paperaivis.com/help.html)和[公告](https://paperaivis.com/announcements.html)中，较长的文章可通过目录跳到对应小节。手机上也能展开目录选取章节。

<p align="right"><a href="#目录">返回目录 ↑</a></p>

<p align="center"><a href="https://paperaivis.com/"><img src="./paperaivis.png" width="36" alt="PaperAivis"></a><br><strong>PaperAivis</strong><br><a href="https://paperaivis.com/">paperaivis.com</a> &nbsp; · &nbsp; <a href="mailto:paperaivis@yeah.net">paperaivis@yeah.net</a></p>
