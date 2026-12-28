# Imperva reese84 纯 Python 纯算（reese84 pure Python）

> 把 reese84 的 JS challenge 编译成自定义字节码 VM，用纯 Python 解释执行，直接生成 `p / st / sr / cr / og`；不依赖浏览器、Node 或补环境框架。已打通一般 Imperva reese84 站点，并完成 **Safeway reese84 纯算案例**（分类页 200 真实业务数据，连续 4/4 单次通过）。

**关键词 / Keywords**：`reese84` · `Imperva Incapsula` · `reese84 纯算` · `reese84 pure Python` · `Safeway` · `Safeway reese84` · `p/st/sr/cr/og` · `JS 字节码 VM` · `TE token 流` · `WebAudio` · `Permissions` · `WebAssembly 探针` · `环境指纹一致性` · `业务 oracle`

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

## 案例：Safeway reese84 纯算通关（2026-12-28）

- **链路**：Safeway 某分类页，纯 Python 栈式虚拟机执行挑战脚本，无浏览器 / Node / unidbg；生成 `p/st/sr/cr/og` → POST 换 token → 分别用 reese84 cookie 和 `x-d-token` 请求分类页。
- **判据**：分类页返回 **200 + 928,763 字节真实业务页面**，包含商品标题、价格、`Add to cart`、`productId` 等真实商品数据；不是只看 POST 200 或 token 长度。
- **稳定性**：默认配置连续 4 次运行 **4/4 单次通过**，无重试；token 长度稳定 714；单次完整流程约 8.1–8.9s。
- **token 流对拍**：虚拟机输出的 TE token 流 **427 条 vs Firefox 真值 427 条**，结构 1:1；剩余 21 处差异全部是会话随机项（时间 / performance.now、随机 wasm 模块、canvas 像素、随机二进制探针），没有固定错位。

这类站点把“环境是否像真浏览器”拆成了很多细粒度探针，本轮定位并修掉的 6 类根因：

1. **WebAudio 探针走了异常分支**：旧桩返回空对象，脚本触发 `TypeError` 后把错误文案编进 token，导致多出一条 token、后续整体错位；补齐音频节点与成功路径后恢复对齐。
2. **URL 构造器是空桩**：导航探针读不到 `pathname`，hash 变成空串；补齐标准 `URL` / `URLSearchParams` 行为后对齐。
3. **跨 document 方法身份不一致**：`createHTMLDocument()` 生成的新文档里，原型方法不是同一函数对象（`===` 不成立），按函数身份去重的探针多出 3 条方法名；统一方法对象身份后消失。
4. **Permissions 合法查询的 Promise 顺序不对**：浏览器对合法权限查询按 name 排序 settle，而不是按请求顺序；对齐异步完成顺序后结果块一致。
5. **performance 计时量级与自洽**：`performance.now()` 从约 19ms 修正到 2–3s 量级，`timeOrigin + performance.now() ≈ Date.now`，`performance.timing` 各字段不再落到未来，DocumentTimeline 滞后量符合页面加载。
6. **WebAssembly CompileError 文案与 offset 被硬编码**：随机 wasm 探针每次字节不同，报错 offset 和错误类型必须随模块 / 操作码偏移生成；实现 SpiderMonkey 风格校验后与真 Firefox 一致。

> 结论：reese84 纯算不是“能生成 `p` 就行”。WebAPI 桩返回 `null`、构造函数身份、Promise 异步顺序、计时自洽、随机探针报错，都会进入 token 流；任何固定错位都会表现成业务被拒。

## 思路概览

1. **拆协议层**：页面 / challenge 参数 / solution 提交 / 业务 oracle 分开验证。
2. **还原执行层**：把 JS challenge 编译成字节码，用 Python VM 解释执行，而不是逐行翻译 JS 或补浏览器环境。
3. **对齐指纹层**：环境字段、原型链、计时和二进制输出必须与目标浏览器身份一致。
4. **锁定判据**：用真实业务接口的 JSON 返回做最终判据；缓存解和新鲜解在同一出口交叉对照，避免被 IP 频控或中间响应误导。

## 已知边界

- 换浏览器身份 / 换 challenge build 需要重新抓取环境真值与 challenge 脚本，重新编译字节码。
- 出口 IP 有信誉和频率限制；同一 IP 连续验证会临时失败，需要用干净出口复验。
- Safeway 案例结论对应 2026-12-28 的页面与脚本版本；随机探针（wasm / canvas / 时间）必须保留随机性，硬编码报错或计时会再次制造固定错位。
- 这里只记录思路与指标，不公开核心实现代码、密钥、字节码/VM 内部实现和可直接复用的成品。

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

> Compile the reese84 JS challenge into a custom bytecode VM and execute it in pure Python to generate `p / st / sr / cr / og` directly — no browser, Node, or environment-patching framework. Beyond general Imperva reese84 sites, includes a **Safeway reese84 pure-Python case** (real 200 business data from a category page, 4/4 consecutive first-attempt passes).

**Keywords**: `reese84` · `Imperva Incapsula` · `reese84 pure Python` · `Safeway` · `Safeway reese84` · `p/st/sr/cr/og` · `JS bytecode VM` · `TE token stream` · `WebAudio` · `Permissions` · `WebAssembly probe` · `environment fingerprint consistency` · `business oracle`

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

## Case study: Safeway reese84 pure-Python pass (2026-12-28)

- **Chain**: a Safeway category page; a pure-Python stack VM executes the challenge script with no browser / Node / unidbg; generates `p/st/sr/cr/og` → POST to exchange for a token → requests the category page with either the reese84 cookie or `x-d-token`.
- **Oracle**: the category page returns **200 + 928,763 bytes of real business HTML**, containing product titles, prices, `Add to cart`, and `productId` — not just a 200 from the token POST or a token-length check.
- **Stability**: default configuration passed **4/4 consecutive runs on first attempt**, no retries; token length stable at 714; full run takes about 8.1–8.9s.
- **Token-stream comparison**: the VM's TE token stream is **427 entries vs 427 in Firefox ground truth**, structurally 1:1; the remaining 21 differences are all session-random (timestamps / performance.now, random wasm modules, canvas pixels, random binary probes) with no fixed misalignment.

This kind of site splits "does the environment look like a real browser" into many fine-grained probes. Six root causes located and fixed:

1. **WebAudio probe took an error path**: the old stub returned an empty object, the script threw a `TypeError`, and its message entered the token stream — one extra token shifted everything after it; complete audio nodes and the success path restored alignment.
2. **URL constructor was a stub**: the navigation probe could not read `pathname`, so the hash became an empty string; proper `URL` / `URLSearchParams` behavior restored alignment.
3. **Cross-document method identity mismatch**: methods on a document created by `createHTMLDocument()` were not the same function objects (`===` failed), so an identity-dedup probe emitted 3 extra method names; reusing the same method objects removed them.
4. **Permissions Promise order wrong**: for valid permission queries the browser settles by name order, not request order; aligning async completion order matched the result block.
5. **performance timing scale and consistency**: `performance.now()` moved from ~19ms to the 2–3s range, `timeOrigin + performance.now() ≈ Date.now`, no `performance.timing` field sits in the future, and DocumentTimeline lag matches page load.
6. **WebAssembly CompileError text and offset were hardcoded**: each random wasm probe has different bytes, so the error offset and type must follow the module bytes / opcode offsets; a SpiderMonkey-style validator matched real Firefox.

> Takeaway: reese84 pure calculation is not "emit `p` and done". WebAPI stubs returning `null`, constructor identity, Promise async order, timing consistency, and random probe errors all enter the token stream; any fixed misalignment shows up as a business rejection.

## Approach

1. **Split protocol layers**: page / challenge parameters / solution submission / business oracle.
2. **Restore execution**: compile the JS challenge to bytecode and interpret it with a Python VM, rather than line-by-line JS translation or browser env patching.
3. **Align fingerprints**: environment fields, prototype chains, timing, and binary output must match the target browser identity.
4. **Lock the oracle**: use real business JSON responses as final validation; compare cached vs. fresh solutions on the same egress to avoid being misled by IP rate limits or intermediate headers.

### Known limits

- Changing browser identity or challenge build requires re-capturing environment ground truth and challenge script, then recompiling the bytecode.
- Egress IPs have reputation and rate limits; repeated validation on one IP can temporarily fail and should be rechecked on a clean egress.
- The Safeway case corresponds to the page and script version of 2026-12-28; random probes (wasm / canvas / timing) must remain random — hardcoded error text or timing will recreate fixed misalignment.
- Only approach and metrics are documented here; core implementation code, keys, bytecode / VM internals, and ready-to-use end products are not published.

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
