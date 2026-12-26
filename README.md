# 黄豆举牌 · Lottie 制图

一个纯前端的小工具：输入由 `1`、`0`、`x`、`y` 组成的参数，生成会递归嵌套的“黄豆举牌”Lottie 动图，并在浏览器内导出 GIF。

![示例：10101010 - 交错递归 · 笑脸](./preview.png)

## 功能

- 实时预览 Lottie 动图
- 支持任意 `1 / 0 / x / y` 序列，长度 1~8 位
- 一键导出 GIF
- 移动端导出后弹出保存窗口：可长按保存、直接下载，或在支持时调用系统分享
- 全部在浏览器本地完成，**不调用任何外部生图 API**
- 无构建步骤，直接作为静态站点部署

## 参数规则

| 参数 | 含义 | 造型 |
|---|---|---|
| `1` | 对的对的 | 笑脸 + 绿勾 |
| `0` | 不对不对 | 哭脸 + 红叉 |
| `x` | 笑脸举不对 | 笑脸 + 红叉 |
| `y` | 哭脸举对 | 哭脸 + 绿勾 |

输入从左到右表示**从外层到内层**。默认的 `10101010` 就是上面的预览图。

快捷示例：

- `1` → 对的对的
- `0` → 不对不对
- `x` → 笑脸举不对
- `y` → 哭脸举对
- `11111111` → 同款递归 · 笑脸
- `00000000` → 同款递归 · 哭脸
- `10101010` → 交错递归 · 笑脸
- `01010101` → 交错递归 · 哭脸

也可以直接打开 `?seq=1x0y` 这样的地址复现某一组参数。

## GIF 输出

- 50fps，100 帧，20ms/帧，2 秒循环
- 透明背景
- 单层参数：512×512
- 递归参数：512×426

## 本地运行

不能直接双击 `index.html`（浏览器会拦截 `fetch` 和 ES module），需要放在 HTTP 服务下访问：

```bash
# 在当前目录执行
python -m http.server 8000
```

然后打开 <http://localhost:8000/>。

也可以用任何静态服务器（VS Code Live Server、nginx 等）。

## 部署到 GitHub Pages

1. 新建一个 GitHub 仓库，把本目录所有文件上传到仓库根目录。
2. 仓库 `Settings → Pages → Build and deployment`。
3. `Source` 选择 `Deploy from a branch`，分支选 `main`，目录选 `/ (root)`，保存。
4. 等待 Pages 构建完成，访问 `https://<用户名>.github.io/<仓库名>/`。

本项目是纯静态站点，不需要后端、数据库或环境变量。

## 移动端保存

移动端导出完成后会弹出保存窗口：

- **长按图片**保存到相册
- 点 **下载 GIF** 保存原始 GIF 文件
- 浏览器支持时显示 **分享 / 保存**

微信、QQ 等内置浏览器可能拦截文件下载。弹窗会提示点右上角用系统浏览器打开后再保存；要确保拿到完整动画文件，优先使用“下载 GIF”或系统浏览器的“分享/保存”。

## 文件结构

```text
.
├── index.html                 # 页面与交互
├── preview.png                # 示例预览图
├── js/
│   ├── bean-gen.js            # 序列解析 + 动态生成 Lottie
│   ├── bean-export.js         # 逐帧 SVG→Canvas→GIF
│   ├── lottie.min.js          # lottie-web 5.12.2
│   └── gifenc.esm.js          # gifenc 1.0.3
├── data/                      # 6 个 Lottie 模板
│   ├── swap-smile.json
│   ├── swap-cry.json
│   ├── same-smile.json
│   ├── same-cry.json
│   ├── alt-smile.json
│   └── alt-cry.json
├── images/                    # 4 个基础造型缩略图
│   ├── 1.png
│   ├── 0.png
│   ├── x.png
│   └── y.png
├── THIRD_PARTY_LICENSES.md
└── README.md
```

## 实现说明

- 4 个造型各自取自对应脸的矢量图层和“对/错”牌子图层组合。
- 递归动图通过预合成（precomp）逐层嵌套生成；相邻两层脸型不同时，会使用对应衔接的缩放/定位关键帧，保证任意序列都能正确套进牌子。
- `x`、`y` 以及 8 位的同款/交错递归组合会直接播放原始 Lottie；单层 `1`、`0` 和其他序列由 `bean-gen.js` 动态拼装。
- 导出时使用 SVG 渲染器逐帧序列化，画到 Canvas 后交给 `gifenc` 编码，透明背景单独占一个调色板索引。

## 第三方依赖

- [lottie-web](https://github.com/airbnb/lottie-web)（MIT）
- [gifenc](https://github.com/mattdesl/gifenc)（MIT）

完整许可文本见 [THIRD_PARTY_LICENSES.md](./THIRD_PARTY_LICENSES.md)。
