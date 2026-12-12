# TODO

标「待定」的条目要先拍板再动手。

## P1

- [ ] **找不到 applications.menu 时兜底，并在面板里提示**
  - 做什么：插件自带一份最小兜底菜单（系统文件优先，做法同 `data/desktop-directories`）；解析出错时把原因显示在面板里。补 node 用例。可选：`XDG_MENU_PREFIX` 为空时，取 menus 目录里唯一的 `*applications.menu`（要先列目录，也可能挑中别的桌面环境专用的菜单）。
  - 为什么：DMS 作为用户服务启动，可能拿不到 `XDG_MENU_PREFIX`，只装了带前缀菜单文件（如 `arch-applications.menu`）的系统会解析失败。现在只打一条 console.warn，面板里文件夹、「常用」「最近」全是空的，用户看不出原因；README 却写着除 DMS 外不需要别的。
  - 出处：`menu.js:322-324`、`XdgMenu.qml:854-857`、`XdgMenu.qml:819`

## P2

- [ ] **测试里检查打包结果**
  - 做什么：测试里跑一遍 `scripts/package.sh`，检查 zip 里有 manifest 指向的 component、settings，以及 QML import 的每个 js。
  - 为什么：package.sh 手写文件清单，CI 测试一过就自动发版，漏打包的文件要装进 DMS 才会报错。目前每次都是加文件时同步改的清单，还没出过问题，这条是防着以后漏改。
  - 出处：`scripts/package.sh:7`、`.github/workflows/ci.yml:14-16`

- [ ] **拼音搜索支持常见多音字词**
  - 做什么：加一张小词表（音乐 yinyue、银行 yinhang、重启 chongqi 等），转拼音时先按最长的词匹配，再按单字。补测试。
  - 为什么：拼音表每个字只有一个读音，「音乐播放器」用 `yinyue`、`yybfq` 搜不到。
  - 出处：`pinyin.js` 的 `PACKED` 表（「乐」只在 `le` 组）

- [ ] **网格视图补齐：收藏能拖动排序，第一行按上不跳到第一项**
  - 做什么：网格视图下的收藏也能拖动排序，做不到就在 README 写明只有列表视图能拖；网格第一行按上时停在原位，不跳到第 0 项。
  - 为什么：能拖动的收藏列表只在列表模式下显示；按上时按列数移动后直接夹到 0。
  - 出处：`XdgMenu.qml:714`、`XdgMenu.qml:521`

- [ ] **README 英文部分补上 1.4.0 的新功能**
  - 做什么：补写网格/列表切换、拼音搜索、右键菜单里的 `.desktop` 快捷动作、独显启动和隐藏应用；键盘表补上网格模式的左右键；Development 那一行和 CI 步骤名加上拼音测试。
  - 为什么：这些功能现在只在中文简介里提到。
  - 出处：`README.md`、`.github/workflows/ci.yml:15`

## P3

- [ ] **面板纯逻辑搬进 JS 模块并加测试（待定）**
  - 做什么：文件夹组装、搜索排序、最近使用、键盘导航挪到新建的 `panel.js`（`.pragma library`），QML 只做绑定，补测试。范围也可以缩小，只把「按键算下一个下标」这一个函数抽出来测。
  - 为什么：这些逻辑都在 `XdgMenu.qml` 里没有测试，上面网格视图的两个问题就出在按键处理这一段。
  - 冲突：6260d2c 为了让 plugin reload 能生效，特意把面板并回了 `XdgMenu.qml`。搬进 js 模块同样不会随 reload 重新加载，开发时要重启 DMS，等于推翻这个决定。
  - 出处：`XdgMenu.qml:150-152`、`XdgMenu.qml:520-539`、6260d2c
