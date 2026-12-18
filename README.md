# Ye1 医学论文图形摘要

[`提交 8df94bb`](https://github.com/Nzjye1/ye1-graphical-abstract/commit/8df94bb18c56aba09d1f48003bceae715b5f3653) · [`CC BY-NC 4.0`](LICENSING.md) · [源码](#source) · [更新](#changelog) · [反馈](https://github.com/Nzjye1/ye1-graphical-abstract/issues)

将一篇论文的研究对象、设计、关键比较和主要发现组织成一张图形摘要。默认交付独立、可离线打开的 HTML，版式和文字可修改，主要数字和原图面板都有对应出处。

[**安装**](#install) · [原图与示意](#source) · [交付文件](#outputs) · [相关 Skill](#related)

## 从论文提取图形摘要

**确定稿件和图件版本。** 可以直接使用论文稿件、独立原图、图注、结果表或作图数据。原图可来自 PNG、TIFF、JPEG、SVG 或可编辑源文件，无需先把图片嵌入 PDF。

**建立事实与来源对照。** 将研究人群、样本量、分组、干预或暴露、对照、时间、主要终点、效应量和区间分别对应到章节、表号或图号。正文、图注和表格冲突时先标明差异，暂不使用无法确认的数字。

**选择支撑主结论的面板。** 根据论文的实际设计安排研究过程、比较关系和主要结果。实验步骤适合用流程表达，结果比较可直接以数据图为主体。辅助示意只用于帮助理解研究对象或过程。

### 不同研究设计在图中如何呈现

| 研究设计 | 图中需要区分的要素 |
| --- | --- |
| 随机试验 | 随机单位、分组、干预与对照、随访和主要终点。区分分配人数与实际分析人数。 |
| 队列与数据库研究 | 研究人群、暴露、参照和观察时间。多来源结果分开标明，保留实际人数与加权估计的区别。 |
| 预测与诊断 | 预测时点、参照标准、开发集和验证集。没有原始曲线点时，可用已报告的指标或简表。 |
| 系统综述与 Meta 分析 | 证据来源、纳入研究、合并效应和不确定性。森林图需要相应的研究级数据。 |
| 基础与转化研究 | 分别标记细胞、动物和人体证据，区分实验发现、推测机制和已验证的关系。 |

<a name="source"></a>

## 原图、重绘与示意的区别

| 元素 | 制作依据与核对方法 |
| --- | --- |
| 论文原图 | 使用获准采用的图件或面板。裁切和缩放时保留理解结果所需的坐标、分组、图例、标尺和统计标记。 |
| 数据重绘 | 依据可核实的原始数据或汇总数值，检查图形长度、方向、单位和尺度。记录重绘依据，缺少曲线点位时不补画曲线。 |
| 概念示意 | 用自绘矢量或有相应许可的素材表达对象、过程和关系。区分流程箭头与因果含义，避免把观察性关联画成已证实机制。 |
| 标题和结论 | 按论文语言或指定语言组织。突出比较对象、主要结果和必要限定，复杂的出处说明另放在随图记录中。 |

<a name="outputs"></a>

## 交付文件与编辑范围

- **独立 HTML**　使用 CSS 和内联 SVG 组合画面，文字、布局及自绘矢量可改。嵌入的位图可以移动、缩放或替换，图内元素仍保留原始格式。
- **构图与来源记录**　保留本篇的制图提示词、所选面板、数据出处、处理方式、素材许可和待核事项，便于后续修改。
- **PNG 或 PDF**　按需要和实际导出能力提供。用浏览器或渲染工具按最终尺寸检查文字、遮挡、图表比例与颜色区分。

需要制作论文正文中的多面板图，或调整已有统计图时，可使用 [Ye1 医学科研图片美化与组图](https://github.com/Nzjye1/ye1-medical-research-figure)。

<a name="install"></a>

## 安装

### 方式一 · 执行命令

```bash
npx skills add Nzjye1/ye1-graphical-abstract
```

### 方式二 · 直接交给 Agent

```text
请安装这个 Skill https://github.com/Nzjye1/ye1-graphical-abstract
```

命令行需要 [Node.js 22.20.0 或更高版本](https://github.com/vercel-labs/skills#readme)。交给 Agent 时，需要它能访问 GitHub 并导入 Skill。[指定 Agent](https://github.com/Nzjye1/ye1-clinical-article-assistant#agents) · [检查与更新](https://github.com/Nzjye1/ye1-clinical-article-assistant#manage)

<details>
<summary>手动导入</summary>

[下载通用 ZIP](https://raw.githubusercontent.com/Nzjye1/ye1-graphical-abstract/main/downloads/ye1-graphical-abstract-skill.zip)，解压后导入完整的 `ye1-graphical-abstract` 文件夹。

</details>

## 运行条件

由 Agent 使用可用的文档、图像读取和浏览器工具完成。默认使用论文原图和矢量绘制，无需图像生成模型。图内身份信息与元数据先在本地核对。用于投稿或独立传播时，还需核对目标尺寸、文件格式、素材授权与期刊要求。

<a name="related"></a>

## 相关 Skill

| 项目 | 可接续的工作 |
| --- | --- |
| [Ye1 医学科研图片美化与组图](https://github.com/Nzjye1/ye1-medical-research-figure) | 先调整已有面板或根据实际统计结果重绘所需单图。 |
| [Ye1 医学论文写作](https://github.com/Nzjye1/ye1-paper-writing) | 核对图中要点与摘要、正文、图注中的数字和结论。 |
| [Ye1 医学论文投稿助手](https://github.com/Nzjye1/ye1-journal-submission) | 查看目标期刊对图形摘要尺寸、格式和文件上传的规定。 |

[临床文章助手 · 全部 15 项](https://github.com/Nzjye1/ye1-clinical-article-assistant#tools) · [安装与更新](https://github.com/Nzjye1/ye1-clinical-article-assistant#install)

<a name="source"></a>

## 仓库目录

[文字指引](https://github.com/Nzjye1/ye1-graphical-abstract/tree/main/skills/ye1-graphical-abstract)位于 `skills/ye1-graphical-abstract/`。

- [`SKILL.md`](skills/ye1-graphical-abstract/SKILL.md)　图件归属、事实与来源核对、制作与导出。
- [`references/visual-directions.md`](skills/ye1-graphical-abstract/references/visual-directions.md)　按研究设计选择画面结构，核对数据与概念示意的关系。
- [`THIRD-PARTY-NOTICES.md`](skills/ye1-graphical-abstract/THIRD-PARTY-NOTICES.md)　第三方素材的来源与授权说明。

<a name="changelog"></a>

## 更新记录

- [2026-11-11](https://github.com/Nzjye1/ye1-graphical-abstract/commit/8df94bb18c56aba09d1f48003bceae715b5f3653)　为 SkillHub 导入保留完整的许可文本。
- [2026-11-05](https://github.com/Nzjye1/ye1-graphical-abstract/commit/8d0a8991006f662df0316f42d28417d7cadbaf04)　发布医学论文图形摘要 Skill。

[查看完整提交记录](https://github.com/Nzjye1/ye1-graphical-abstract/commits/main/)

## 许可

Ye1 有权授权的自有内容采用 [CC BY-NC 4.0](LICENSE)（署名、非商业性使用）。第三方材料保留原许可，历史 MIT 授权继续有效。详见[许可说明](LICENSING.md)。

反馈请附系统、Agent、版本和脱敏后的问题描述。请勿提交患者记录、未公开稿件、账号信息或原始日志。

[查看仓库](https://github.com/Nzjye1/ye1-graphical-abstract/tree/main) · [浏览 Issues](https://github.com/Nzjye1/ye1-graphical-abstract/issues) · [报告问题或建议功能](https://github.com/Nzjye1/ye1-graphical-abstract/issues/new) · [Ye1 主页](https://github.com/Nzjye1/Nzjye1)
