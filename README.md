# 6 个 Codex 办公 Skill

**[下载全部 6 个（ZIP）](https://github.com/xiaoci86/codex-office-skills/raw/refs/heads/main/downloads/codex-office-skills.zip)**　·　[安装方法](#install)　·　[查看全部文件](./skills)

应发、实发各 4 条，为什么还有两单没发？复制下面这段给常用的 AI，看看它能不能找全。

```text
按文本核对，001 和 1 是不同订单。
应发 001、1、A03、A04
实发 1、1、A03、B04
每单发一份。列出漏发、重发和名单外编号。
```

<details>
<summary>展开对答案</summary>

001 和 A04 漏发，1 发了两次，B04 不在订单里。只有 1 和 A03 各有一份对上了。把 001 当成数字 1，会同时漏掉一次漏发和一次重发。

</details>

## 你想让 AI 帮你做什么？

偶尔用一次，展开下面的示例，复制到 AI 对话框里就能试。经常做同一件事，可以直接下载对应的 Skill。

| 任务 | 能帮你做什么 | 下载 |
|:--|:--|:--|
| [核对名单](#list-diff) | 查漏发、重发、名单外编号 | [单个 ZIP](https://github.com/xiaoci86/codex-office-skills/raw/refs/heads/main/downloads/list-diff.zip) |
| [改工作消息](#copy-guard) | 改顺语句，守住承诺 | [单个 ZIP](https://github.com/xiaoci86/codex-office-skills/raw/refs/heads/main/downloads/copy-guard.zip) |
| [整理文件](#file-plan) | 先比内容，再决定去向 | [单个 ZIP](https://github.com/xiaoci86/codex-office-skills/raw/refs/heads/main/downloads/file-plan.zip) |
| [对比 PDF](#pdf-evidence) | 比较报价，附上页码 | [单个 ZIP](https://github.com/xiaoci86/codex-office-skills/raw/refs/heads/main/downloads/pdf-evidence.zip) |
| [验收网页](#page-walk) | 用边界值查漏项 | [单个 ZIP](https://github.com/xiaoci86/codex-office-skills/raw/refs/heads/main/downloads/page-walk.zip) |
| [项目交接](#project-relay) | 换窗口后接着做 | [单个 ZIP](https://github.com/xiaoci86/codex-office-skills/raw/refs/heads/main/downloads/project-relay.zip) |

每个示例都用了虚构材料。换成自己的任务时，请先脱敏，确认助手能读到相应文件或测试页面。复制指令可以试做一次，安装 Skill 后才能按名称调用。

<a name="list-diff"></a>

### 核对名单 · 同样是四行，谁没收到货？

[下载 list-diff.zip](https://github.com/xiaoci86/codex-office-skills/raw/refs/heads/main/downloads/list-diff.zip)　·　[查看 SKILL.md](./skills/list-diff/SKILL.md)

<details>
<summary>复制练习，附参考答案</summary>

```text
比对下面两份名单。
每个编号代表一份，保留前导零，
001 和 1 是不同编号。
分别列出少发、多发、名单外的编号和来源行号。
最后复算数量，不修改原表。

应发
001
1
A03
A04

实发
1
1
A03
B04
```

**参考答案**

按每列数据从 1 开始计行。应发第 1 行的 001 和第 4 行的 A04 都没发。实发第 1、2 行都是 1，这一单多发一次。没有其他依据，无法判断哪一行是重复记录。实发第 4 行的 B04 不在订单里。A03 发对了。

4 份应发中有 2 份匹配、2 份漏发。4 份实发中有 2 份匹配、1 份重发、1 份发给了名单外的编号。

</details>

<details>
<summary>换成我的材料，复制这段</summary>

把【】里的内容换成自己的，再附上要处理的材料。

```text
按【订单号】比对我给的【应发清单】和【实发清单】。
把编号当文本，保留前导零和大小写。
按出现次数找少发、多发、名单外编号和空编号，
各标原文件与行号。能唯一匹配的再核对【金额】。
不要修改原文件，无法确认的单列。
```

</details>

<a name="copy-guard"></a>

### 改工作消息 · 这句话改完，多答应客户什么了？

[下载 copy-guard.zip](https://github.com/xiaoci86/codex-office-skills/raw/refs/heads/main/downloads/copy-guard.zip)　·　[查看 SKILL.md](./skills/copy-guard/SKILL.md)

<details>
<summary>复制练习，附参考答案</summary>

```text
帮我把下面这段话改得自然、简短。不要改变承诺。
先给修改稿，再把你保留的时间、数量、
条件和不确定用词列出来。

原话
我尽量星期五把第一版发你看，大概 50 份，
未拆封的可以申请退款。
```

**参考答案**

可以这样改。

> 我尽量周五把第一版发给你看，数量大概是 50 份。未拆封的可以申请退款。

“尽量”保留了时间上的余地，“第一版”限定了交付范围。“大概”表明数量有浮动。“未拆封”是申请条件，“可以申请”没有承诺一定退款。

</details>

<details>
<summary>换成我的材料，复制这段</summary>

把【】里的内容换成自己的，再附上要处理的材料。

```text
请校对下方消息。只改读不顺的地方，保留责任人、
日期、数量、范围、前提和不确定语气。
给我一版能直接读的修订稿。
可能让对方多期待一件事的改动，
单独列出来等我确认。

【粘贴脱敏原文】
```

</details>

<a name="file-plan"></a>

### 整理文件 · 两份同名报价单，哪份能合并？

[下载 file-plan.zip](https://github.com/xiaoci86/codex-office-skills/raw/refs/heads/main/downloads/file-plan.zip)　·　[查看 SKILL.md](./skills/file-plan/SKILL.md)

<details>
<summary>复制练习，附参考答案</summary>

```text
根据这份虚构清单，给出原名、建议去向、
建议名和理由。标出重名冲突与内容重复。
若证据不足就写待确认。不要执行移动或删除。

收件/报价单.pdf，完整文件哈希记作甲
桌面/报价单.pdf，完整文件哈希记作乙
下载/报价单副本.pdf，完整文件哈希记作甲
```

**参考答案**

收件和桌面的两份《报价单》同名，题里给的完整哈希不同，放到同一目录会冲突。可以分别预览为“收件_报价单.pdf”和“桌面_报价单.pdf”。

收件和下载两份文件的完整哈希相同，按题设归为同一组，先保留原件。这里的甲、乙只是演示用的哈希代号。

</details>

<details>
<summary>换成我的材料，复制这段</summary>

把【】里的内容换成自己的，再附上要处理的材料。

```text
只查看我指定的【目录】。
输出原相对路径、建议去向、建议名、依据、
待确认。不要把修改时间直接当业务日期。
重名冲突单列，
仅在有完整文件哈希或逐字节比对证据时标为内容相同。
不能读取的文件列出原因。
只给预览，不移动、不覆盖、不删除。
```

</details>

<a name="pdf-evidence"></a>

### 对比 PDF · 写了满额包邮，就是起订量吗？

[下载 pdf-evidence.zip](https://github.com/xiaoci86/codex-office-skills/raw/refs/heads/main/downloads/pdf-evidence.zip)　·　[查看 SKILL.md](./skills/pdf-evidence/SKILL.md)

<details>
<summary>复制练习，附参考答案</summary>

```text
以下是三份虚构的 PDF 摘要。
按单价、起订量、运费、交期列对照表，
每项标出文件名和页码。没有依据就写未提及。
别把发货和到货当同一天。

甲.pdf 第 2 页，每个 12 元，
满 100 件包邮。
乙.pdf 第 3 页，每个 13 元，
运费另计，3 天内发货。
丙.pdf 第 1 页，起订 50 件，
5 天内到货。
```

**参考答案**

| 来源 | 单价 | 起订量 | 运费 | 交期 |
|---|---|---|---|---|
| 甲.pdf 第 2 页 | 12 元 | 未提及 | 满 100 件包邮 | 未提及 |
| 乙.pdf 第 3 页 | 13 元 | 未提及 | 另计，金额未知 | 3 天内发货 |
| 丙.pdf 第 1 页 | 未提及 | 50 件 | 未提及 | 5 天内到货 |

甲的 100 件是包邮门槛。乙写的是发货日，丙给的是到货时间，没法仅凭这两句判断谁先到。以上只核对了题中摘录。

</details>

<details>
<summary>换成我的材料，复制这段</summary>

把【】里的内容换成自己的，再附上要处理的材料。

```text
只读我提供的【文件】。
按【想比较的项目】逐项对照。
每个结论附文件名、PDF 页序和短依据，
印刷页码不同时同时列出。
未提及、明确否定和无法识别分开标。
相互冲突的内容并排列出。
最后写出决定前还要确认的三个问题。
```

</details>

<a name="page-walk"></a>

### 验收网页 · 报价页填 0 和留空，结果一样吗？

[下载 page-walk.zip](https://github.com/xiaoci86/codex-office-skills/raw/refs/heads/main/downloads/page-walk.zip)　·　[查看 SKILL.md](./skills/page-walk/SKILL.md)

<details>
<summary>复制练习，附参考答案</summary>

```text
假设我有一张报价网页，单价 300 元，
数量只允许非负整数，勾选加急加 20%。
请列一张可手工检查的表。
分别试数量 2、0、空白和 −1，
写出每种情况的预期行为。
现在只有规则，没有网页，请不要写成已经跑过。
```

**参考答案**

| 数量 | 普通 | 加急 |
|---|---|---|
| 2 | 600 元 | 720 元 |
| 0 | 0 元 | 0 元 |
| 空白 | 提示填写 | 提示填写 |
| −1 | 提示改成非负整数 | 提示改成非负整数 |

数量 0 合法，空白要提示填写。这里只列了预期结果，网页还没实测。

</details>

<details>
<summary>换成我的材料，复制这段</summary>

把【】里的内容换成自己的，再附上要处理的材料。

```text
只检查我有权测试的【本地页面或测试地址】。
按【访客目标】走一遍桌面和手机宽度。
用无隐私假数据测正常值、零、空值与错误输入，
对照【计价规则】复算结果。
分别列已通过、失败、未测，
失败要给复现步骤和实际结果。
停在真实提交和支付之前，不改代码。
```

</details>

<a name="project-relay"></a>

### 项目交接 · 换了窗口，怎样避免重做被否的方案？

[下载 project-relay.zip](https://github.com/xiaoci86/codex-office-skills/raw/refs/heads/main/downloads/project-relay.zip)　·　[查看 SKILL.md](./skills/project-relay/SKILL.md)

<details>
<summary>复制练习，附参考答案</summary>

```text
请将以下工作记录写成六行交接。
分别是目标、当前版本、不能改的内容、
放弃过的办法和原因、下一步、通过标准。
没说的写未知。

给客户做一张活动海报。
文件是海报_v3，日期和主图已经确认。
之前把价格放右下角，在手机预览里被裁掉了。
下一步只改价格的位置，
要求手机上能看到完整价格。
```

**参考答案**

1. 目标是给客户做一张活动海报。
2. 当前文件为“海报_v3”，日期和主图已确认。
3. 保留已确认的日期和主图。
4. 右下角的价格在手机预览里会被裁掉，已放弃该位置。
5. 下一步只调整价格位置。
6. 验收时打开手机预览，确认完整价格可见。

新窗口需要重新拿到“海报_v3”或能访问的路径。

</details>

<details>
<summary>换成我的材料，复制这段</summary>

把【】里的内容换成自己的，再附上要处理的材料。

```text
请把当前项目交给另一个窗口。
用六行列出最终交付物与收件人、当前文件和进度、
已经确认不能改的内容、试过但放弃的方案与原因、
只做的下一步、验收标准。
最后列出接手者还需要我重新提供什么。
不要带账号、密钥或隐私信息。
```

</details>

<a name="install"></a>

## 如何在项目里使用

1. 下载并解压。先读所选文件夹中的 `SKILL.md`，确认规则适合你的任务。
2. 打开你要使用的项目，在项目根目录下创建 `.agents/skills/`。把需要的技能文件夹整个放进去。已有同名文件夹时先比较内容，避免覆盖。
3. 以核对名单为例，确认路径是 `.agents/skills/list-diff/SKILL.md`。打开这个项目，在 Codex CLI 或 IDE 扩展中输入 `$` 选择技能。如果没看到，检查是否套了两层文件夹，再重启 Codex。

**第一次调用可以直接复制这段。**

```text
$list-diff 按文本核对，
001 和 1 是不同订单。
应发 001、1、A03、A04
实发 1、1、A03、B04
每单发一份。列出漏发、重发和名单外编号。
```

[查看 OpenAI 的技能使用说明](https://learn.chatgpt.com/docs/build-skills)　·　[MIT 许可](./LICENSE)
