# mihoyo-sb

维护 sing-box 域名规则集。`main` 分支保存便于阅读的 JSON；GitHub Actions 将每个规则集编译成 `.srs`，并提交到 `release` 分支的 `rulesets/` 目录。首次运行自动创建 `release` 分支，后续正常快进推送，不强推。

## 规则文件

所有文件采用 sing-box Rule Set JSON v2，只用 `domain_suffix`，不是 `domain_keyword`。普通根域名（例如 `example.com`）匹配其本身和子域名；带前导点的顶级域后缀（例如 `.cn`）匹配该后缀下的域名。

### `rulesets/geosite-cn-core.json`

国内大厂品牌及产品服务根域名。包含搜索、电商、社交、内容、终端、出行等。云厂商/对象存储/CDN 根域名从本组分离，放到 cloud 组。

### `rulesets/geosite-cn-cloud.json`

国内云服务、对象存储以及对应的第一方资产/CDN 域名，涵盖阿里云、腾讯云、百度智能云、火山引擎、华为云、京东云、金山云、网易云信、青云、UCloud、七牛和又拍云等。**云平台常为多租户**：匹配这些域名不代表具体租户内容归云厂商所有。列表没有整棵加入 Cloudflare、Akamai、CloudFront、Fastly 等共享第三方 CDN 根域名。

### `rulesets/geosite-cn-tld.json`

从 `CHIZI-0618/v2ray-rules-dat` 的 `geosite-cn.srs` 快照提取的 49 条整类后缀（含 `.cn`、`.中国` 等 IDN TLD，以及部分品牌/行业 TLD）。整类后缀覆盖范围很广，命中不等于中国公司、可信域名或安全站点。

## GitHub Actions

`.github/workflows/build-srs.yml` 在 `main` 上的 `rulesets/*.json` 或 workflow 有变更时运行，也支持手动触发。工作流使用固定版本的官方 sing-box Linux x86_64 发布包并校验 SHA-256；生成三个 `.srs`、`SHA256SUMS` 与 `SOURCE_COMMIT`，放在 `release:rulesets/`。仅对 `release` 做非强制推送。

工作流权限需要允许 GitHub Actions 的 `GITHUB_TOKEN` 写仓库内容（`Settings → Actions → General → Workflow permissions → Read and write permissions`）。

## 维护注意

- 更新规则前审查根域名所有权、租户/共享 CDN 影响和业务需要；不要把原始大列表无审查地整批加入。
- 新增/删除 JSON 的同一提交会触发全量编译，便于三份 SRS 保持同步。
- 变更 main 后在仓库 Actions 页查看 `Build SRS rule sets` 运行；成功后到 `release` 分支核对产物。
- 本地校验可使用 `sing-box rule-set compile rulesets/geosite-cn-core.json -o /tmp/geosite-cn-core.srs`。
