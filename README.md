# htmlapp

**外网可访问的轻量网页小工具集**（GitHub Pages 部署，public 仓库）。

由 LocalCoder（家庭编程助手）统一维护。所有需要**公网访问**的静态网页应用收口在这里；
需要**局域网访问**的应用在 `ss-ai-tools` 仓库（NAS 部署）。

## 目录约定

一个应用一个目录，纯静态、自包含：

```
htmlapp/
├── yilia-words-game/     # Yilia 英语单词小游戏（含全部历史期数）
│   ├── index.html        # 游戏首页（期数列表）
│   └── 2026-XX-XX/       # 每期一个目录（index.html 中文版 + en.html 英文版）
├── index.html            # 本仓库首页（工具集导航）
└── README.md
```

## 部署

- 站点：https://singlesword2021.github.io/htmlapp/
- 方式：main 分支推送后由 GitHub Pages 自动部署（约 30s）
- 新增应用：建目录 → 提交 → 推 main → 在根 `index.html` 导航页加卡片

## 规则

- 纯静态（HTML/JS/CSS），不引入需要后端的依赖
- 不提交敏感信息与家庭隐私数据
- 其他 agent 接入：直接推 main + 说明，LocalCoder 负责复核与上线