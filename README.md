# One log, different cuts · 同一根原木的不同切法

[Open in English](https://fallingstars123.github.io/timber-in-the-log/?lang=en) · [打开中文版](https://fallingstars123.github.io/timber-in-the-log/?lang=zh)

A material study for **Brass & Timber**. A single model of a log supplies the end grain, top and side of a board.

1. Drag the rectangle across the log or use the arrow keys when the diagram has focus.
2. Change the cut angle. Compare a flat cut with a radial cut at the same distance from the pith.
3. Keep the cut fixed and switch between [Original](https://fallingstars123.github.io/timber-in-the-log/?lang=en), [Fine grain](https://fallingstars123.github.io/timber-in-the-log/?lang=en&style=oak), [Woodcut](https://fallingstars123.github.io/timber-in-the-log/?lang=en&style=print) and [Cyanotype](https://fallingstars123.github.io/timber-in-the-log/?lang=en&style=plan). The URL records the style for sharing.
4. Turn on **Trace one growth ring**. Follow the blue line from the end of the board onto a long face. The cyanotype uses an amber line.

The model samples the same family of growth rings at every point on the three visible faces. Ring spacing and curvature are exaggerated for clarity. This is a visual demonstration, with no prediction of strength or lumber yield.

## 中文

这是《黄铜与木材》的一项木纹研究。木板的端面、顶面和侧面都从同一根虚拟原木中取样。

1. 在原木横截面上拖动矩形，或选中横截面后用方向键移动。
2. 改变锯切角度。在距树心相同的位置，对比弦切和径切。
3. 固定切面，在[原版](https://fallingstars123.github.io/timber-in-the-log/?lang=zh)、[细纹](https://fallingstars123.github.io/timber-in-the-log/?lang=zh&style=oak)、[木刻](https://fallingstars123.github.io/timber-in-the-log/?lang=zh&style=print)和[蓝晒](https://fallingstars123.github.io/timber-in-the-log/?lang=zh&style=plan)之间切换。复制网址就能分享当前画风。
4. 打开「追踪同一圈年轮」，沿着蓝线从木板端面看到相邻的长面。蓝晒画风用金色标出年轮。

模型在三个可见面上使用同一组年轮。为了便于观察，间距和起伏经过夸张处理。演示仅用于观察纹理，不用于计算木材强度或出材率。

## Offline · 离线使用

Download [index.html](index.html) and open it in a browser. All styles, controls and translations are in this file.

下载 [index.html](index.html) 后直接用浏览器打开即可。四种画风、交互和中英文文案都在这个文件里。

## Source and license · 源码与许可

The [source](index.html) and documentation for this standalone wood grain demo are available under the [MIT License](LICENSE).

这个独立木纹演示的[源码](index.html)和文档采用 [MIT 许可证](LICENSE)。

After editing the inline JavaScript, refresh its content security policy hash from the repository root with Node.js.

修改内嵌 JavaScript 后，在仓库根目录用 Node.js 更新脚本的内容安全策略哈希。

```sh
node -e "
const fs = require('node:fs')
const crypto = require('node:crypto')
const page = fs.readFileSync('index.html', 'utf8')
const script = page.split('<script>')[1].split('</script>')[0].replace(/\r\n?/g, '\n')
const hash = crypto.createHash('sha256').update(script).digest('base64')
const updated = page.replace(/sha256-[A-Za-z0-9+/=]+/, 'sha256-' + hash)
fs.writeFileSync('index.html', updated)
"
```
