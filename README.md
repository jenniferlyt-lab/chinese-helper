# 中文小助手｜最终学生版（GitHub Pages）

这个版本已把 `gugray/hanzi_lookup` 的浏览器端中文手写识别整合到网站。

官方项目说明它是免费、开源、浏览器内运行的中文手写识别 Rust/WebAssembly 库；它提供 `hanzi_lookup_bg.wasm` 与 `hanzi_lookup.js`，并通过 `lookup(strokes, limit)` 返回按分数排序的候选汉字。项目的数据约覆盖 9,507 个汉字。citeturn6search0

## 上传到 GitHub Pages

1. 新建公开 repository，例如 `chinese-helper`
2. 解压本 ZIP
3. 把 `index.html` 上传到 repository 根目录
4. Settings → Pages
5. 选择 `Deploy from a branch`
6. Branch 选 `main`，Folder 选 `/ (root)`
7. 保存并等待部署

网址通常为：

`https://你的GitHub用户名.github.io/chinese-helper/`

## 手写识别

手写识别的 WASM/JS 文件由作者公开的 GitHub Pages 部署提供，因此 ZIP 很小；学生打开网站时会从作者的公开地址加载识别引擎。官方仓库也说明这两个文件即可集成到自己的网页。citeturn6search0

如果你希望网站完全离线、不依赖第三方 CDN/公开地址，需要把上游的 `hanzi_lookup.js` 与 `hanzi_lookup_bg.wasm` 文件一并下载到 `assets/` 后，把 index.html 中的两个地址改为本地文件。

## 授权

请保留 `THIRD_PARTY_NOTICE.txt`。上游项目说明其 Rust/WASM 库采用 LGPL，并且底层字形数据涉及 Arphic Public License。citeturn6search0
