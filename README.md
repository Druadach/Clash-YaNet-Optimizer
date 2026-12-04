# Clash-YaNet-Optimizer

面向 Clash Verge Rev、Mihomo Party 等 Mihomo 客户端的通用优化覆写脚本。

本项目基于 [dahaha-365/YaNet](https://github.com/dahaha-365/YaNet) 的
[`Mihomo/global_script.js`](https://github.com/dahaha-365/YaNet/blob/028cf9c5100d6d6a87d1c28949095e0db24361be/Mihomo/global_script.js)
修改，基准版本为 2026-11-28 `028cf9c5100d6d6a87d1c28949095e0db24361be`。

## 主要优化

- 增加地区与全局自动测速，支持国家/地区代码识别和高倍率节点保护。
- 增加俄罗斯地区专用策略。
- 服务规则可独立启用，可通过 `ruleSet` 设置全部或按需分流。
- 保留机场节点原名，为脚本生成的代理和策略组分配唯一名称，避免同名和策略环；
  与 mihomo 内置策略同名的节点（`DIRECT`/`REJECT`/`PASS`/`COMPATIBLE`）会改名为 `<原名>（节点）`，
  否则内核会以 `duplicate name` 拒绝整份配置。
- 默认保留客户端的 LAN、控制器、端口、密钥、外部 UI 和 TUN 设置。
- DNS/TUN 使用安全合并语义；关闭 DNS 时同步移除 TUN DNS 劫持。
- 远程控制端口直连规则默认关闭，可按需显式启用。
- 支持仅含 `proxy-providers` 的订阅，并过滤无效静态节点。
- 订阅里的信息行（剩余流量、套餐到期、官网地址）不参与地区匹配，也不进测速组。

## 使用

将 [`clash-verge-rev-fixed.js`](./clash-verge-rev-fixed.js) 导入或粘贴到客户端的
JavaScript 覆写/扩展脚本中。也可以直接修改脚本顶部的 `defaultArgs` 设置默认行为。

远程订阅推荐使用 GitHub Raw 直链：

```text
https://raw.githubusercontent.com/Druadach/Clash-YaNet-Optimizer/main/clash-verge-rev-fixed.js
```

国内网络也可使用 jsDelivr 备用链接：

```text
https://cdn.jsdelivr.net/gh/Druadach/Clash-YaNet-Optimizer@main/clash-verge-rev-fixed.js
```

## 参数

在 SubStore 的脚本操作中设置的参数会通过 `$arguments` 传入脚本；直接粘贴到客户端时，可修改脚本顶部的 `defaultArgs`。参数名区分大小写，字符串 `true`、`false` 和数字会自动转换为对应类型；未识别的参数会被忽略，留空的字段按未传处理（使用默认值）。

| 参数 | 类型 | 默认值 | 说明 |
| --- | --- | --- | --- |
| `enable` | boolean | `true` | 总开关；设为 `false` 时原样返回输入配置。 |
| `ruleSet` | string | `all` | 默认启用全部服务组；在 SubStore 链接参数中传入的 `ruleSet` 会覆盖该默认值。传入 `manual` 使用内置受限组合，也可填写用分号或逗号分隔的服务 key，例如 `ruleSet=github;ads` 仅启用 GitHub 和广告过滤。可用服务 key 为：`apple`、`microsoft`、`github`、`google`、`ai`、`spotify`、`youtube`、`bahamut`、`netflix`、`tiktok`、`disney`、`pixiv`、`hbo`、`mediahktw`、`biliintl`、`hulu`、`primevideo`、`telegram`、`line`、`whatsapp`、`games`、`japan`、`russia`、`oracle`、`r2`、`ads`。 |
| `regionSet` | string | `all` | 生成的地区策略组。可填写用分号或逗号分隔的地区代码，例如 `HK;JP;US`；可用地区代码为：`HK`、`US`、`JP`、`KR`、`SG`、`CN`、`TW`、`GB`、`DE`、`MY`、`TR`、`CA`、`AU`、`RU`。 |
| `interfaceName` | string | 空字符串 | 非空时写入 Mihomo 的 `interface-name`。 |
| `excludeHighPercentage` | boolean | `true` | 是否将倍率高于 `globalRatioLimit` 的节点排除出测速组；默认仍保留在手动选择的“其他地区”组中。 |
| `globalRatioLimit` | number | `2` | 高倍率节点阈值，仅接受大于等于 `0` 的数值。 |
| `enableUrltest` | boolean | `true` | 是否将地区策略组生成为 `url-test`；关闭后地区组改为手动 `select`。 |
| `enableGlobalUrltest` | boolean | `true` | 是否生成全局自动测速组“⚡ 自动选择”。 |
| `autoDetectRegion` | boolean | `true` | 节点未匹配到地区名称或旗帜时，是否继续按名称中的地区代码自动识别。这是启发式匹配：代码必须被非字母数字字符包围（`LAX-CN2-01` 不算 CN），容量单位（`963.9 GB`）不算英国；名称里出现裸英文词（如 `My-Node`）仍可能被误判，介意时关掉它。 |
| `skipIps` | string 或 string[] | 内置保留地址列表 | 嗅探器的 `skip-src-address` 列表；字符串用分号分隔。默认值为`10.0.0.0/8;100.64.0.0/10;127.0.0.0/8;169.254.0.0/16;172.16.0.0/12;192.168.0.0/16;198.18.0.0/16;FC00::/7;FE80::/10;::1/128`。 |
| `defaultDNS` | string 或 string[] | `119.29.29.29;223.5.5.5` | `dns.default-nameserver`，应填写 IP 地址，多个地址用分号分隔。 |
| `directDNS` | string 或 string[] | `119.29.29.29;223.5.5.5` | `dns.direct-nameserver`。 |
| `chinaDNS` | string 或 string[] | `https://doh.pub/dns-query;https://dns.alidns.com/dns-query` | `dns.nameserver`、`proxy-server-nameserver` 及中国站点 DNS 策略使用的地址；订阅自带 `proxy-server-nameserver` 时会被订阅值覆盖（见 `inheritProxyDNS`）。 |
| `foreignDNS` | string 或 string[] | `https://dns.google/dns-query;https://dns.adguard-dns.com/dns-query` | GFW、AI 等站点 DNS 策略使用的地址。 |
| `dns` | boolean | `true` | 控制生成的 `dns.enable`；关闭时同时移除脚本管理的 TUN DNS 劫持。 |
| `preferH3` | boolean | `false` | 生成的 `dns.prefer-h3`。默认关闭：DoH 走 TCP/HTTPS，在 QUIC/UDP 443 被封的网络里不会卡住；确认该网络 QUIC 可用时可打开。 |
| `inheritProxyDNS` | boolean | `true` | 订阅自带 `dns.proxy-server-nameserver`（及 `proxy-server-nameserver-policy`）时是否继承。机场的私有节点常只在内网 DNS 里可解析，覆盖成公共 DNS 会让这些节点解析失败、测速全超时；设为 `false` 回到强制 `chinaDNS` 的旧行为。空串/空数组一律不继承。 |
| `sniffer` | boolean | `false` | 控制生成的 `sniffer.enable`。 |
| `mode` | string | 空字符串 | DNS 预设：`securest`、`secure`、`default`、`fast`、`fastest`。单独传入的四个 DNS 参数优先于预设。 |
| `ipv6` | boolean | `false` | 控制生成的 `dns.ipv6`；显式传入时也会写入顶层 `ipv6`。 |
| `logLevel` | string | `error` | Mihomo 日志级别：`silent`、`error`、`warning`、`info`、`debug`。 |
| `githubProxy` | string | 空字符串 | GitHub 资源链接的前缀，例如 `https://example.com/`；作用于 `geox-url` 与 GitHub 托管的 rule-provider（`applications`、`adblockmihomo`、`category-bank-jp`），使用时须自行确保末尾分隔符正确。 |
| `allowLan` | boolean 或 null | `null` | `null` 保留客户端的 `allow-lan`；传入布尔值时才覆盖。 |
| `bindAddress` | string | 空字符串 | 非空时写入 Mihomo 的 `bind-address`。 |
| `tun` | boolean 或 null | `null` | `null` 保留客户端 TUN 配置；`true` 启用或创建默认 TUN，`false` 显式关闭。 |
| `dnsListen` | string | 空字符串 | DNS 监听地址；传入即使用该值，为空时保留原配置的监听地址，两者都没有时使用 `127.0.0.1:1053`。 |
| `enableDirectPortRules` | boolean | `false` | 是否启用 SSH、远程桌面、AnyDesk、RustDesk 等端口直连规则。 |

Provider 节点在脚本执行阶段尚未展开，因此脚本无法读取其节点名称和倍率。默认开启倍率保护时，Provider 仅加入手动选择组。

## 许可证

本项目沿用上游的 [BSD 3-Clause License](./LICENSE)，并保留原作者及上游项目归属。
