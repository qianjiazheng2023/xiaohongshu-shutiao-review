# xiaohongshu-shutiao-review

小红书薯条内容审核 Skill：依据仓库内收录的《薯条内容加热规范》，审查笔记标题、正文、封面文案和图片内文字，指出风险并给出可执行的修改结果。

适合在发布笔记或申请薯条加热前做一次预审。它不会只扫描所谓“违禁词”，而是结合原文语境和具体规则说明问题。

## 功能

- 审核小红书标题、正文、话题和口播稿
- 审核封面、海报、截图及配图中的文字
- 标明问题位置、对应规范、风险原因和修改建议
- 对文字内容提交一份完整修改稿，方便直接复制
- 对图片按编号和区域提供文字替换清单
- 识别禁投商品、服务或场景，避免把无法解决的问题包装成文字优化
- 对模糊图片、行业认证和资质信息列出待确认事项

> 本项目提供的是依据所附规范进行的发布前预审，不代表小红书官方审核结果，也不保证笔记一定通过审核或获得加热。

## 安装

克隆仓库：

```bash
git clone https://github.com/qianjiazheng2023/xiaohongshu-shutiao-review.git
```

将 `review-xiaohongshu-shutiao` 整个文件夹复制到 Codex Skills 目录。

Windows：

```powershell
Copy-Item -Recurse -Force ".\xiaohongshu-shutiao-review\review-xiaohongshu-shutiao" -Destination "$HOME\.codex\skills\"
```

macOS / Linux：

```bash
cp -R ./xiaohongshu-shutiao-review/review-xiaohongshu-shutiao ~/.codex/skills/
```

安装后重新打开相关 Codex 会话，使 Skill 被重新发现。

## 用法

在对话中调用：

```text
使用 $review-xiaohongshu-shutiao 审核这篇小红书笔记，并给出修改建议和修改稿。
```

也可以直接表达需求，例如：

```text
帮我检查这篇小红书笔记是否符合薯条内容加热规范。
```

```text
审核这些配图中的文字，告诉我每张图应该怎么改。
```

你可以提供：

- 纯文字笔记
- 一张或多张图片
- 标题、正文和配图组成的完整笔记

## 输出内容

审核结果通常包含：

1. **审核结论**：可保留、建议修改、存在不可通过风险，或信息不足。
2. **问题与修改建议**：逐条说明位置、原内容、对应规范、原因和处理方式。
3. **修改后文字版本**：只要提供了可编辑文字，就返回完整修改稿。
4. **图片文字修改清单**：按图片编号与区域列出原文字和建议替换内容。
5. **需要用户确认**：列出无法辨认或缺少资质、认证、事实依据的部分。

## 使用原则

- 尽量保留原文事实、语气与结构。
- 不虚构产品效果、个人经历、资质、数据或权威背书。
- 不用同义词包装平台明确禁止推广的对象。
- 图片文字无法辨认时不会猜测，会提示补充清晰原图。
- 规范可能随平台政策变化，请及时更新仓库中的参考文件。

## 项目结构

```text
xiaohongshu-shutiao-review/
├── README.md
└── review-xiaohongshu-shutiao/
    ├── SKILL.md
    ├── agents/
    │   └── openai.yaml
    └── references/
        └── 薯条内容加热规范.md
```

## 更新审核规范

平台规则发生变化时，替换以下文件即可：

```text
review-xiaohongshu-shutiao/references/薯条内容加热规范.md
```

如规则结构或审核交付方式有较大变化，再同步调整 `SKILL.md`。
