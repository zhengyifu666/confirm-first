# confirm-first（先确认，再动手）

一个给 Claude Code 用的技能（skill）：让 Claude 在动手做任何东西之前，先把自己的理解说给你核对、提几个关键问题、定出计划，等你点头再开工；做文档时还要先读里面的格式规范，按你给的参考文档照抄格式。

## 它管什么

- **先确认**：新建或修改文件、生成文档/报告/代码/脚本/图表、跑会留下文件的命令、把内容发到外部之前，先复述理解、提问、出计划、等批准。
- **文档格式**：凡是 Word、Excel、PPT、PDF、Markdown 这类文档，开工前必须先读 `references/formatting.md`，里头写着：
  - 只改你明确让改的地方，其余原样保留；
  - 格式照你给的参考文档扒，不自己发明；
  - 中文标点规则、论文排版（首行缩进、行距、字体）、参考文献格式等。

## 文件清单

```
confirm-first/
├── SKILL.md                     # 技能本体：确认流程和铁律
├── references/
│   └── formatting.md            # 文档格式规范
└── README.md                    # 这份说明
```

## 怎么装

把这个 `confirm-first` 文件夹整个复制到下面任意一个位置（保持文件夹名不变）：

- **所有项目都能用**（推荐）：
  - Windows：`C:\Users\<你的用户名>\.claude\skills\confirm-first\`
  - macOS / Linux：`~/.claude/skills/confirm-first/`
- **只在某一个项目里用**：放到那个项目根目录下的 `.claude/skills/confirm-first/`

装好后路径应该是 `...\.claude\skills\confirm-first\SKILL.md`，然后重新打开 Claude Code（或开新对话）就生效了。

## 怎么用

不用特意喊它。只要你让 Claude 动手做事（写文件、做文档等），它就会按技能里的流程先跟你确认。也可以直接输入 `/confirm-first` 调用，或者说一句「用 confirm-first 技能」。

## 注意事项

- `references/formatting.md` 里「参考文献与引用」那节提到「当前学校模板」的例子，我只按当时那一所学校的模板写的，**只适用于那所学校**。换学校或换模板时以你自己的模板为准，最好顺手改掉。
- 里面提到要读模板、照参考文档抄格式——用的时候记得把模板或参考文档一起给 Claude。
