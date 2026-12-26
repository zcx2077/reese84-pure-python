# Imperva reese84 纯 Python 纯算（reese84 pure Python）

> 把 reese84 的 JS challenge 编译成自定义字节码 VM，用纯 Python 解释执行，直接生成 `p / st / sr / cr / og`；不依赖浏览器、Node 或补环境框架。

**关键词 / Keywords**：`reese84` · `Imperva Incapsula` · `reese84 纯算` · `reese84 pure Python` · `p/st/sr/cr/og` · `JS 字节码 VM` · `环境指纹一致性` · `业务 oracle`

## 如果你正在遇到这些问题

- 提交 solution 返回 200 + token，但业务接口还是 403 / `x-spa-code: 1`
- 缓存的有效解能过，新生成的 `p` 过不了
- 新生成的 `p` 长度和有效样本不一样
- 某个出口能过，换个出口就失败，分不清是 `p` 问题还是 IP 问题
- challenge build 更新后整条流程失效
- 环境字段、DOM 原型、Canvas / WebGL / Audio 指纹对不上

## 做了什么

- 把 JS challenge 程序编译成自定义字节码 VM，用纯 Python 解释执行，直接产出 `p / st / sr / cr / og`，不依赖浏览器、Node、ruyijs 或补环境框架。
- 对齐 Firefox 身份下的环境指纹：navigator、screen / window、Canvas 2D、字体测量、WebGL、Audio、Permissions、原型链与属性枚举顺序、计时和回调行为等。
- 用业务接口的真实返回做成功判据，而不是把“提交 solution 返回 200”当成功（中间响应头可能只表示进入了下一阶段）。
- 排查过“缓存解能过、新鲜 `p` 不过”的回归：定位到调试开关污染了注入属性集合，导致 `p` 布局和指纹变化；关闭后多出口复验通过。
- 区分出口 IP 信誉 / 频控与 `p` 本身的问题：同一节点做“缓存有效样本 vs 新鲜样本”交叉对照。
- 建立了 challenge build 更新时的环境样本、字节码和指纹重抓 / 重建流程。

## 实测结果

- 纯算耗时：初始化约 **0.6s** + 生成一次约 **1.7s**，总计约 **2.4s**（早期约 35s）。
- 新鲜生成的 solution 在干净出口通过业务校验（业务接口返回正常 JSON 数据），不是只看中间响应头。
- 多个干净出口复验通过；同一 IP 连续高频调用后会临时失败，换出口恢复。
- 任意篡改 `p` 会导致校验失败，说明服务端校验的是完整载荷而不只是结构。

## 思路概览

1. **拆协议层**：页面 / challenge 参数 / solution 提交 / 业务 oracle 分开验证。
2. **还原执行层**：把 JS challenge 编译成字节码，用 Python VM 解释执行，而不是逐行翻译 JS 或补浏览器环境。
3. **对齐指纹层**：环境字段、原型链、计时和二进制输出必须与目标浏览器身份一致。
4. **锁定判据**：用真实业务接口的 JSON 返回做最终判据；缓存解和新鲜解在同一出口交叉对照，避免被 IP 频控或中间响应误导。

## 已知边界

- 换浏览器身份 / 换 challenge build 需要重新抓取环境真值与 challenge 脚本，重新编译字节码。
- 出口 IP 有信誉和频率限制；同一 IP 连续验证会临时失败，需要用干净出口复验。
- 这里只记录思路与指标，不公开核心实现代码、密钥和可直接复用的成品。

## 相关专题

- [Akamai Bot Manager 纯算](https://github.com/zcx2077/akamai-bot-manager-pure-python)
- [GeeTest 纯协议与识别](https://github.com/zcx2077/geetest-captcha-pure-protocol)
- [网易易盾验证码纯协议与识别](https://github.com/zcx2077/yidun-captcha-pure-protocol)
- [京东拼图滑块 PC / M 端](https://github.com/zcx2077/jd-slider-pc-mobile)
- [hCaptcha 协议还原与 hsw 补环境（Steam / Stripe）](https://github.com/zcx2077/hcaptcha-protocol)
- [腾讯验证码纯协议与点选识别](https://github.com/zcx2077/tencent-captcha-pure-protocol)
- [抖音七神纯算](https://github.com/zcx2077/douyin-qishen-pure-python)
- [抖音滑块 App / Web](https://github.com/zcx2077/douyin-slider-app-web)
- [TikTok 滑块 App / Web](https://github.com/zcx2077/tiktok-slider-app-web)
- [航空航司爬虫](https://github.com/zcx2077/airline-flight-data-crawler)
- [回到主页](https://github.com/zcx2077/zcx2077)

## 技术交流

- QQ：**262076739**（备注 GitHub）
- Telegram：[bibilabu4399](https://t.me/bibilabu4399)
- 可以聊：reese84 协议分层、字节码 VM、指纹对照、业务 oracle 判定、出口 IP 排查
- 不公开：核心实现代码、密钥、可直接复用的成品

> 仅用于自有业务或获得授权的安全测试；不提供针对未授权目标的攻击工具。

---

## English

> Compile the reese84 JS challenge into a custom bytecode VM and execute it in pure Python to generate `p / st / sr / cr / og` directly — no browser, Node, or environment-patching framework.

**Keywords**: `reese84` · `Imperva Incapsula` · `reese84 pure Python` · `p/st/sr/cr/og` · `JS bytecode VM` · `environment fingerprint consistency` · `business oracle`

### Problems this work addresses

- Solution POST returns 200 + token, but the business API still returns 403 / `x-spa-code: 1`
- A cached valid solution passes, while a freshly generated `p` fails
- The freshly generated `p` has a different length from the valid baseline
- One egress passes and another fails — hard to tell whether it is `p` or IP reputation
- The flow breaks after a challenge build update
- Environment fields, DOM prototypes, Canvas / WebGL / Audio fingerprints do not match

### What I did

- Compiled the JS challenge into a custom bytecode VM and executed it in pure Python to produce `p / st / sr / cr / og` without a browser, Node, ruyijs, or env-patching frameworks.
- Aligned environment fingerprints under a Firefox identity: navigator, screen / window, Canvas 2D, font metrics, WebGL, Audio, Permissions, prototype chains / property enumeration order, timing and callback behavior.
- Used real business API responses as the success signal, instead of treating "solution POST returns 200" as success (an intermediate header may only mean the request moved to the next stage).
- Debugged a regression where cached solutions passed but fresh `p` failed: a debug switch polluted injected properties and changed `p` layout / fingerprint; after removing it, validation passed across multiple clean egress nodes.
- Separated egress IP reputation / rate limiting from `p` validity with A/B checks on the same node: cached valid sample vs. fresh sample.
- Built a re-capture / rebuild workflow for environment samples, bytecode, and fingerprints when the challenge build changes.

### Results

- Pure calculation time: ~**0.6s** init + ~**1.7s** per generation, ~**2.4s** total (down from ~35s early on).
- Freshly generated solutions pass business validation on clean egress (real JSON from the business API), not just an intermediate response header.
- Validated across multiple clean egress nodes; sustained high-frequency requests from one IP temporarily fail and recover after switching egress.
- Any tampering with `p` fails validation, so the server checks the complete payload rather than just structure.

### Approach

1. **Split protocol layers**: page / challenge parameters / solution submission / business oracle.
2. **Restore execution**: compile the JS challenge to bytecode and interpret it with a Python VM, rather than line-by-line JS translation or browser env patching.
3. **Align fingerprints**: environment fields, prototype chains, timing, and binary output must match the target browser identity.
4. **Lock the oracle**: use real business JSON responses as final validation; compare cached vs. fresh solutions on the same egress to avoid being misled by IP rate limits or intermediate headers.

### Known limits

- Changing browser identity or challenge build requires re-capturing environment ground truth and challenge script, then recompiling the bytecode.
- Egress IPs have reputation and rate limits; repeated validation on one IP can temporarily fail and should be rechecked on a clean egress.
- Only approach and metrics are documented here; core implementation code, keys, and ready-to-use end products are not published.

### Related topics

- [Akamai Bot Manager pure Python](https://github.com/zcx2077/akamai-bot-manager-pure-python)
- [GeeTest pure protocol & recognition](https://github.com/zcx2077/geetest-captcha-pure-protocol)
- [NetEase Yidun CAPTCHA pure protocol & recognition](https://github.com/zcx2077/yidun-captcha-pure-protocol)
- [JD puzzle slider PC / M-site](https://github.com/zcx2077/jd-slider-pc-mobile)
- [hCaptcha protocol & hsw environment patching (Steam / Stripe)](https://github.com/zcx2077/hcaptcha-protocol)
- [Tencent CAPTCHA pure protocol & click recognition](https://github.com/zcx2077/tencent-captcha-pure-protocol)
- [Douyin Qishen pure Python](https://github.com/zcx2077/douyin-qishen-pure-python)
- [Douyin slider App / Web](https://github.com/zcx2077/douyin-slider-app-web)
- [TikTok slider App / Web](https://github.com/zcx2077/tiktok-slider-app-web)
- [Airline flight data crawler](https://github.com/zcx2077/airline-flight-data-crawler)
- [Back to profile](https://github.com/zcx2077/zcx2077)

### Technical exchange

- QQ: **262076739** (just mention GitHub)
- Telegram: [bibilabu4399](https://t.me/bibilabu4399)
- Happy to discuss: reese84 protocol layering, bytecode VM, fingerprint comparison, business oracle validation, egress IP troubleshooting
- Not shared: core implementation code, keys, or ready-to-use end products

> For own business or authorized security testing only; no attack tools for unauthorized targets.
