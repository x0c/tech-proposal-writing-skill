# 图表工具链（Mermaid → PNG）

目录：[为什么预渲染](#为什么预渲染成-png) · [渲染命令](#渲染命令) · [实测踩过的坑](#实测踩过的坑) · [配色基调](#配色基调) · [验证脚本](#验证脚本) · [该画什么图](#该画什么图)

## 为什么预渲染成 PNG

正文只引用 PNG，不内嵌 Mermaid 代码块：

- Word、PDF、邮件、飞书、钉钉等不支持 Mermaid 渲染的场合也能正常显示
- 投屏缩放不糊（配合二倍分辨率）
- 源码 `.mmd` 与图片同名保存在同一目录，改一行文字就能重出图，图片路径不变则正文零改动

| 文件 | 作用 |
|---|---|
| `images/<名>.mmd` | Mermaid 源码，与图片同名一一对应 |
| `images/<名>.png` | 正文引用的图片 |
| `images/mermaid-config.json` | 统一配色配置，所有图共用 |

## 渲染命令

用 `@mermaid-js/mermaid-cli`（实测 12.0.0），`npx -y` 临时拉取，不装全局依赖。底层是 headless Chromium，首次运行会下载。

单张重渲染：

```bash
npx -y @mermaid-js/mermaid-cli -i images/arch.mmd -o images/arch.png \
  -b white -s 2 -c images/mermaid-config.json
```

全量重渲染：

```bash
for f in images/*.mmd; do
  b=$(basename "$f" .mmd)
  npx -y @mermaid-js/mermaid-cli -i "$f" -o "images/${b}.png" \
    -b white -s 2 -c images/mermaid-config.json
done
```

三个参数都有实际作用，省了会踩坑：

- `-b white` —— 白底。默认透明背景在深色主题的文档/PPT 里会变成黑底黑字。
- `-s 2` —— 二倍分辨率。一倍图在会议室投影上文字边缘发毛。
- `-c images/mermaid-config.json` —— 统一配色，原因见下方第 1 条坑。

环境已装 `claude-mermaid` 时也可用其自带的 mmdc：
`~/.../claude-mermaid/node_modules/.bin/mmdc -i x.mmd -o x.png -t default -b white -s 2`（中文渲染正常，需目检一次）。

## 实测踩过的坑

1. **`-c` 配置文件整体覆盖源码里的 `%%{init}%%`，不是合并。** 时序图配色只认 `-c`——实测把全套 `actorBkg`/`noteBkgColor` 写进源码，渲染出来一点没变，参与者框仍是默认的粉绿橙。**布局参数同理**：`flowchart.wrappingWidth` 写进源码 init 指令完全无效（设 400 后图宽纹丝不动），必须写进配置文件。改了没反应时不要怀疑值写错，是入口不对。

2. **中文长标签不加显式换行必在词中间断行。** Mermaid 按固定像素宽度硬断，中文无空格可断，于是出现「规则组／件」「数／值体系」这类断法。两条一起用：① 配置文件里设 `flowchart.wrappingWidth`（实测 420 合适）；② 长文案在语义边界手写 `<br/>`，别指望自动换行断得对。节点内 `<small>` 不生效，想要主副两行用 `<b>标题</b><br/>副文案`。**这是实测复发最多的一类问题，渲染后必须目检断行位置。**

3. **subgraph 分组框底色不受主题变量控制。** 默认给粉/青/橙高饱和色，`themeVariables` 管不到。要对每个 subgraph 显式写 `style <ID> fill:#fafbfc,stroke:#b9c0c7`，否则出现「节点已调成素色、外框还是花的」。**节点自身也一样**——没写 `style` 的节点一律用 Mermaid 默认色，曾有两张图整张沿用默认粉绿橙蓝就交付了。改图后按「每个节点都有 style」对账一次。批量处理可用正则提取所有 `subgraph (\w+)\[` 的 ID 再统一追加 style。

4. **节点之间无连线时位置完全随机。** 并列分组不加任何连接，Mermaid 会排成一根竖长条（实测服务分组图出过 432×2728，文档里完全没法看）。更隐蔽的是**顺序错乱**：端口曾被排成 8091/8090、8087/8085/8086，三层也左右颠倒，截图才看得出来。`~~~`（不可见连接）能定序，但在嵌套 subgraph + `direction` 下仍会打架（实测出现朝向不一致与大片空白）；**并列项多于两三个时直接合并成单节点多行文本**（`"<b>标题</b><br/>　<br/>条目一<br/>条目二"`，空行用全角空格占位），既定序又解决各列高低参差。

5. **时序图自循环箭头会压住紧随其后的文字。** `P->>P: 改写 SQL<br/>行级：…<br/>列级：…` 渲染出的回环弧线正好盖在最后一行上。改法：自循环只留一行短标签，细节另起 `Note right of <参与者>` 承载。

6. **分层图天然竖长，宽高比不达标时优先改横向版式。** 四到五层的分层架构图竖着画必出 0.5 左右的超宽比（实测 688px 宽、0.53）；用不可见回环加宽收效甚微。直接改 `flowchart LR` 横向分层或逐层横排。分层图、时序图以外的任何图被宽高比判略低时同理：先改版式方向，别在加宽上硬撑。

7. **渲染成功 ≠ 图能用。** 宽高比只是底线筛子（小于 0.7 基本不可用），**机器检查过不了的问题全在截图里**：断行位置、配色是否统一、节点顺序、箭头压字——这四类只能逐张目检。改过的图必须张张实际看过再交付，不能只看尺寸数字和退出码。

> 统一配色确立后要全量回扫存量 `.mmd`。实测出现过「新图走 `-c`、旧图仍内嵌 `%%{init}%%`」长期并存，规范只落在新增、存量没回扫。

## 配色基调

对外材料用低饱和中性灰，只在真正的焦点上做轻度区分（`mermaid-config.json` 用 `theme: base` + 自定义变量）：

| 用途 | 填充 / 边框 |
|---|---|
| 主强调（核心节点） | `#dde5ed` / `#6d8299` 灰蓝 |
| 重点强调（全图焦点） | `#d4dfe9` / `#5a7490` 深一度灰蓝 |
| 次强调 | `#e8e4db` / `#9d9484` 灰沙 |
| 中性（普通节点、存储） | `#eceef0` / `#8d949c` |
| 容器（subgraph 底） | `#fafbfc` / `#b9c0c7` |

理由：高饱和色块在商务材料里显轻浮，且对方若把材料打印成黑白，花花绿绿的色块会糊成一团、层次全失。

配置文件样例：

```json
{
  "theme": "base",
  "themeVariables": {
    "fontFamily": "-apple-system, PingFang SC, Microsoft YaHei, sans-serif",
    "fontSize": "15px",
    "primaryColor": "#eceef0",
    "primaryBorderColor": "#8d949c",
    "primaryTextColor": "#2f3338",
    "lineColor": "#6f777e",
    "actorBkg": "#e6eaee",
    "actorBorder": "#7d858e",
    "actorTextColor": "#2f3338",
    "signalColor": "#5a6169",
    "signalTextColor": "#2f3338",
    "noteBkgColor": "#f0f1f2",
    "noteBorderColor": "#a8afb6",
    "noteTextColor": "#2f3338"
  }
}
```

## 验证脚本

改完图表做三件事。

**1. 宽高比自检**（揪出竖长条，<0.7 基本不可用）：
```bash
python3 -c "
import os
from struct import unpack
for f in sorted(os.listdir('images')):
    if not f.endswith('.png'): continue
    w,h = unpack('>II', open(f'images/{f}','rb').read(26)[16:24])
    if w/h < 0.7: print(f'  竖长条: {f} {w}x{h} 比{w/h:.2f}')
"
```

**2. 引用完整性**（正文引用的图都存在，且没有孤立图片）：

```bash
python3 -c "
import re, os
t = open('<正文文件名>.md').read()
refs = re.findall(r'!\[[^\]]*\]\(([^)]+)\)', t)
bad = [p for p in refs if not os.path.isfile(p)]
print(f'引用 {len(refs)} 处 → ' + ('OK' if not bad else f'断链 {bad}'))
orphan = {f'images/{f}' for f in os.listdir('images') if f.endswith('.png')} - set(refs)
print('无孤立图片' if not orphan else f'未被引用: {sorted(orphan)}')
"
```

刻意保留的备用图会恒报「未被引用」，在图表清单里注明例外，不要为消除提示而删图或硬加引用。

**3. 肉眼看 2~3 张关键图。** Mermaid 语法错误在 markdown 源码里看不出来，渲染失败也不会报到正文里——渲染命令的退出状态、产物存在性、实际观感三者都要过。

## 该画什么图

一份讲架构的对外材料，9 张图左右是实测合适的密度。按用途选型：

| 讲什么 | 图型 | 要点 |
|---|---|---|
| 整体架构 | 分层方框图 | 若甲方/领导已有自己的架构示意图，优先用对方的图，正文围绕该图的术语展开 |
| 服务划分 | 按层分组的方框图 | 分组比平铺有效；平铺 13 个服务不如按三层分组 |
| 一次调用怎么走 | 时序图 | 选一个真实业务场景，不要画抽象的「请求—响应」 |
| 代码/模块分层 | 左右向方框图 + 依赖箭头 | 箭头方向即依赖规则，比文字描述「只允许依赖契约层」直观 |
| 某个机制怎么运转 | 流程图 | 配置态与运行态分两行画，突出「配置改了就生效」 |
| 能力对比/收敛 | 漏斗或汇聚图 | 多种差异收敛到一个抽象层，用汇聚箭头 |

判据与主文档第 5 步一致：**描述「谁连到谁」「先后顺序」「分成几层」就该是图**。文字只留图无法表达的背景与结论。

**反向判据：信息密度低的图不如文字。** 纯序号图（①②③④四格）、连环几步的流程图，文字列表能说清就不画；代码组织首选代码树，不画大篇幅结构图（用户原话「代码组织给出代码树比较好，画成这种图还搞这么大篇幅有什么意义？类似的全面扫描删除」）。两张图讲同一事实的，删图留文字。
