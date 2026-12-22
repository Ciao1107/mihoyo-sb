# mihoyo-sb

维护 sing-box 域名规则集。`main` 分支保存便于阅读的 JSON；GitHub Actions 将每个规则集编译成 `.srs`，并提交到 `release` 分支的 `rulesets/` 目录。首次运行自动创建 `release` 分支，后续正常快进推送，不强推。

## 规则组

所有文件采用 sing-box Rule Set JSON v2，只使用 `domain_suffix`，不是 `domain_keyword`。普通根域名（例如 `example.com`）匹配其本身和子域名；带前导点的后缀（例如 `.cn`）匹配对应整类后缀。

### `rulesets/core.json`

国内知名大厂品牌和产品服务根域名，包含搜索、电商、社交、内容、终端、出行等。云厂商、对象存储和第一方 CDN 从本组分离。

### `rulesets/cloud.json`

国内云服务、对象存储和第一方资产/CDN 域名，涵盖阿里云、腾讯云、百度智能云、火山引擎、华为云、京东云、金山云、网易云信、青云、UCloud、七牛和又拍云等。云平台通常是多租户，命中不代表具体租户内容属于云厂商自己。

### `rulesets/third-party-cdn.json`

单独维护的公共 CDN/静态资源服务商根域名。它**不等于全部应当无条件直连**：CloudFront、Akamai、Fastly 等共享平台可能承载境外站点和其他租户。建议只有在你的 DNS/路由策略确认这些域名应走国内路径时才启用本组；也可以按需删减。

本组包含少量常见服务商根域（包括 CloudFront、Akamai 和 Fastly），因此不建议未经业务验证就把本组整体设为 `DIRECT`；没有加入 `cloudflare.net` 这类代理平台的通用根域，也没有加入任意未确认的 CDN 别名。

### `rulesets/force-direct.json`

强制直连域名组，当前包含 `.com.cn`、`.edu.cn`、`.net.cn`、`.org.cn` 四个后缀。`gov.cn` 不放在本仓库，由热点机的强制直连规则单独管理。

### `rulesets/force-proxy-domain.json`

强制代理域名集合，当前按附件规则包含域名后缀和关键词项。

### `rulesets/emby.json`

Emby 服务规则，包含域名后缀和一条 IP CIDR 规则。

### `rulesets/Google.json` / `rulesets/Microsoft.json` / `rulesets/X.json`

Google 和 Microsoft 规则由附件中的 SRS 反编译为 JSON；X 规则来自附件同名 JSON。Google/Microsoft 规则保留各自的域名、关键词、IP CIDR 和进程匹配项。

## 推荐路由顺序

如果你的目标是“国内已知服务直连、普通海外域名走默认出口”，建议按以下优先级组织规则：

```text
私有/回环/局域网例外
→ core
→ cloud
→ third-party-cdn（仅在确认需要时启用）
→ force-direct
→ force-proxy-domain
→ emby（按你的实际出口策略）
→ 默认出口
```

四个强制直连后缀只覆盖对应的二级域名空间；`gov.cn` 由热点机的强制直连规则管理。`force-proxy-domain.json` 初始为空，需按业务显式填写。品牌 TLD 在 core 组中，避免和国家后缀规则混淆。

## DNS 注意事项

域名直连必须同时配合国内 DNS 上游，否则可能出现 CDN 调度不佳、污染或解析失败。不要把 `cloudfront.net`、`akamaized.net`、`fastly.net`、`cloudflare.net` 等公共 CDN 根域一律当作国内域名；共享 CDN 最好单独按业务子域或经验证的根域配置。

## GitHub Actions

`.github/workflows/build-srs.yml` 在 `main` 上的 `rulesets/**/*.json` 或 workflow 有变更时运行，也支持手动触发。工作流会扫描并编译 `rulesets/` 下的全部 JSON，使用固定版本的官方 sing-box Linux x86_64 发布包并校验 SHA-256；生成对应的 `.srs`、`SHA256SUMS` 与 `SOURCE_COMMIT`，放在 `release:rulesets/`。只对 `release` 做非强制推送。

工作流权限需要允许 GitHub Actions 的 `GITHUB_TOKEN` 写仓库内容（`Settings → Actions → General → Workflow permissions → Read and write permissions`）。

## 维护注意

- 更新规则前审查根域名所有权、租户/共享 CDN 影响和业务需要；不要把原始大列表无审查地整批加入。
- 新增、删除或修改 JSON 的同一提交会触发全量编译，保证 `release` 产物同步。当前目录包含 core、cloud、third-party-cdn、force-direct、force-proxy-domain、Emby、Google、Microsoft 和 X 等 JSON 规则集。
- 变更 `main` 后在仓库 Actions 页查看 `Build SRS rule sets` 运行；成功后到 `release` 分支核对产物。
- 本地校验可使用：`sing-box rule-set compile rulesets/core.json -o /tmp/core.srs`。

### 强制直连规则格式修正

导入附件 `强制直连-域名.json` 时，原文件末尾有一个 JSON 不允许的尾逗号；已移除该逗号，其余 rule 值保持不变。
