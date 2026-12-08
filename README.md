# AddBox 图片转代码 · 介绍页

截图直接变代码的 AddBox 产品介绍页，单文件纯静态，无构建、无依赖。

- 线上地址：<https://fuke.100can.com/>
- 工作台入口：<https://fuke.100can.com/app/>（按钮指向相对路径 `/app/`，随域名自动适配）
- 工作台本身：<https://100can.com/app/>

## 文件

| 文件 | 说明 |
| --- | --- |
| `index.html` | 全部内容，CSS / JS / 图标（data URI）内联，单文件可直接打开 |

## 本地预览

直接双击 `index.html`，或者：

```bash
python -m http.server 8080
# 打开 http://127.0.0.1:8080
```

## 部署

页面托管在腾讯云 CloudBase 静态托管（环境 `mima-d2gc0edr2e0abee0f`），目录 `fuke/`：

```bash
MSYS_NO_PATHCONV=1 tcb hosting deploy . fuke -e mima-d2gc0edr2e0abee0f
```

### 域名链路

```
fuke.100can.com  (DNS CNAME)
  └─> fuke.100can.com.cdn.dnsv1.com   (腾讯云 CDN 加速域名 cdn-9xkeyz5b)
        ├─ 根路径 /   → 回源 URL 重写 → 100can.com/fuke/
        └─ 其它路径   → 原样回源     → 100can.com/xxx
```

要点：CDN 回源改写只作用于根路径，所以页内按钮用相对路径 `/app/` 会原样落到
`100can.com/app/`，能正常进工作台；而根路径会被改写到 `/fuke/` 拿到这个介绍页。

HTTPS 证书：腾讯云免费证书 `cynCWbuI`（TrustAsia DV），有效期至 2027-03-08，
到期前需在 SSL 控制台重新部署到 CDN（免费证书现在只有 90 天）。

## 注意

- 页面里指向主站的链接（帮助、定价、隐私、条款、产品页）保持 `https://100can.com/...`
  绝对地址，因为那些文件在根域名下，改成相对路径在 `fuke` 子域会落到 `/fuke/` 分支。
- `<link rel="canonical">` 和 `og:url` 固定为 `https://fuke.100can.com/`，改域名时同步改。
