<div align="center">
  <h1>打字爆破 · Typing Blast</h1>
  <p>把下落的单词敲成烟花。背几个英语词，顺手炸掉几句职场黑话。</p>
  <p>
    <a href="https://vickie29.github.io/typing-blast/"><b>🎮 在线试玩</b></a> ·
    <a href="https://vickie29.github.io/typing-blast/poster.html">🖨️ 二维码海报</a>
  </p>
  <p>436 个英语单词 · 键盘和触屏可玩 · 支持离线</p>
  <a href="https://vickie29.github.io/typing-blast/">
    <img src="docs/screenshot-explosion.png" alt="英语词汇模式中，连续命中后单词炸成彩色粒子" width="760">
  </a>
  <p><sub>实机画面 · 五连击触发烟花，点击图片直接开玩</sub></p>
</div>

## 选一套词开打

| 模式 | 玩法 |
| --- | --- |
| 📚 **英语词汇爆破** | 看中文释义，敲英文拼写。词库包含常见四级词和进阶词。命中可朗读，结算可以复习本局漏掉的词。 |
| ☕ **打工人模式** | 用拼音敲碎「复盘」「赋能」等职场黑话。遇到「下班」「放假」等彩蛋词，打爆可触发烟花和 1,000 分奖励。 |
| ✍️ **自定义词库** | 把想练习的词加进编辑器，满 5 个就能开局。支持导入和导出 JSON。 |

**想放松**就开着默认的解压模式。词条缓慢下落，漏词不扣心态，想停时点暂停，再选「结束并结算」。

**想挑战**就在首页关闭解压模式。从 5 格心态起步，打爆词条加 1 格，漏词扣 1 格，归零结束。连击可提高得分倍率，最高 ×3。两种玩法都会在每 5 连击时触发烟花。

| 选模式 | 打字爆破 |
| :---: | :---: |
| ![游戏首页，展示三种词库和解压设置](docs/screenshot-menu.png) | ![英语词汇模式，已输入的字母高亮显示](docs/screenshot-typing.png) |

## 操作

| 操作 | 效果 |
| --- | --- |
| `A–Z` | 直接敲字母，自动锁定匹配词条。首字母相同时，优先锁定最靠下的词。 |
| 连点同一词条 **3 次** | 直接点爆，手机触屏也能玩。 |
| `Backspace` | 清空当前词的输入进度并解除锁定。 |
| `Esc` | 暂停或继续，也可以点游戏顶部的暂停按钮。 |
| `Alt + M` | 切换静音。 |
| `Alt + T` | 在英文朗读、中文朗读和关闭之间切换。 |

首页可调同屏词数（1–8）。最高分和自定义词库保存在当前浏览器。

## 本地运行

下载仓库后，直接用浏览器打开 `index.html`。Windows 也可以双击 `Play.cmd`。

如果想在同一 Wi-Fi 下用手机访问，装有 Node.js 时可运行：

```bash
node serve.js
```

用手机浏览器打开终端打印的局域网地址。也可以在电脑上打开 `http://localhost:8123/poster.html`，让手机扫海报上的二维码。

## 开发与部署

游戏用 HTML、CSS、JavaScript 和 Canvas 2D 编写。Web Audio 合成音效，浏览器的语音合成功能负责朗读。项目无需安装依赖或构建。

| 文件 | 用途 |
| --- | --- |
| [index.html](index.html) | 游戏入口 |
| [js/game.js](js/game.js) | 游戏循环、输入和计分 |
| [js/words.js](js/words.js)、[js/cet-extra.js](js/cet-extra.js) | 词库、抽词和本地存储 |
| [js/audio.js](js/audio.js)、[js/fx.js](js/fx.js) | 音效、朗读和爆破动画 |
| [poster.html](poster.html) | 可打印的二维码海报 |

当前站点由 GitHub Pages 发布。部署自己的副本时，在仓库 **Settings → Pages** 中选择 **Deploy from a branch**，将来源设为 `main` 分支的 `/ (root)`。

[开发文档](docs/dev/WORKPLAN.md) · [MIT 许可证](LICENSE)
