# 🍊 橙留香 · 赛博身份档案

> 不给点实力你们瞧瞧，还以为我们是偶像派呢。

我的个人网站，用于展示赛博身份信息：虚拟身份档案、各平台账号链接。

## 本地预览

```bash
cd donclx-site
python3 -m http.server 8080
# 打开 http://localhost:8080
```

## 修改内容

- **头像**：替换 `assets/avatar.png`
- **虚拟身份档案**：编辑 `index.html` 中 `#identities` 区块的卡片
- **平台链接**：编辑 `index.html` 中 `#links` 区块的链接卡片

## 技术栈

纯 HTML + CSS + 少量 JS，无框架、无构建步骤，支持深浅色主题。
