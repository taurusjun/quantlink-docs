# 2026-12-08 公司 ORS 的 RMS vs 我们的 RMS

- 目的：对比公司 ORS（`fin/fromCompany/gitrepo/ors/China`）与 `quantlink-ors` 在使用 vendored RMS 时的差异
- 结论：**用的是同一个 RMS 库，但公司 ORS 注册了信号回调、我们没注册**；这既导致崩溃，也导致 RMS 拒单对客户端完全静默

## 1. 公司 ORS 的做法

```cpp
// 持有
illuminati::infra::RmsImpl rms;                      // include/ORSServer.h:265

// 初始化
rms.initRmsImpl(m_maxClients, m_rmsConfigFile, m_rmsFirmwideConfigFile, "");  // :1715

// 注册信号
connect(&rms, this, &ORSServer::RmsError,   RmsImpl::RMS_ERROR,   ...);  // :1717
connect(&rms, this, &ORSServer::RmsWarning, RmsImpl::RMS_WARNING, ...);  // :1719
```

`RmsError` 回调做什么（`:306-322`）：

```cpp
void ORSServer::RmsError(ResponseType resptype, uint32_t orderid, uint32_t errorNo) {
    ResponseMsg *resp = new ResponseMsg();
    resp->Response_Type = resptype;      // 通常就是 ORS_REJECT
    resp->OrderID       = orderid;
    resp->ErrorCode     = errorNo;       // ← RMS 的错误码
    resp->TimeStamp     = now();
    m_responseInterface->enqueue(*resp); // ← 拒绝响应在这里发出
    ILOG(INFO) << "RMS error | orderID: " << orderid << " | errorNo: " << errorNo;
}
```

关键设计：**拒绝响应由信号回调产生，不依赖 `executeNewOrderChecks` 的返回值。**

```cpp
if (!rms.executeNewOrderChecks(*request))   // :623
    return;                                  // 返回值只是"别往下发"，响应由信号发出
```

## 2. 我们的做法

```cpp
// 持有（RmsGate 包装）
class RmsGate { RmsImpl rms_; RmsImpl& impl(); };

// 初始化（一样）
rms_.impl().initRmsImpl(m_maxClients, cfg, firmwideCfg, "");   // ORSServerCallbacks.cpp:102

// 注册信号
（无）  grep -rn "registerSignal" src → 0 条

// 检查失败
if (!server.rms_.impl().executeNewOrderChecks(requestRef))
    return;                                   // 只 return，不发响应、不记日志
```

## 3. 差异与后果

| 维度 | 公司 ORS | 我们的 ORS | 后果 |
|---|---|---|---|
| RMS 库 | 同一份（我们 vendor 进 `third_party/rms`） | 同 | — |
| 初始化 | 有 | 有 | — |
| `RMS_ERROR`/`RMS_WARNING` 注册 | ✅ 两个都注册 | ❌ 一个都没注册 | `invokeSignal` 解引用空槽位 → **段错误** |
| RMS 拒单响应 | 由 `RmsError` 入队，带 `ErrorCode` | ❌ 只 `return`，**客户端收不到任何响应** | TB 永远等不到拒绝，只能超时/挂单 |
| 拒绝原因日志 | `RMS error | orderID | errorNo` | ❌ 无 | 30 笔"被拒"里没有一笔能归因到 RMS 规则 |
| 信号缺失时的行为 | 不会发生（已注册） | 崩溃（修复前）/ 静默跳过（修复后） | — |

补充：日志里那 30 条 `ors.order.rejected` 来自**交易所/CTP 拒绝**路径（`ORSServer.cpp:1197/1255`），**不是 RMS**——RMS 拒绝在我们的实现里根本没留下任何痕迹。

## 4. 修复方案（对齐公司 ORS）

```text
1. 在 initRmsImpl 之后注册两个信号
   registerSignal(RMS_ERROR,   &rmsErrorFunctor)
   registerSignal(RMS_WARNING, &rmsWarningFunctor)

2. 回调里：
   - 构造 ResponseMsg（type/orderID/errorCode），push 给客户端
   - 记结构化事件 ors.rms.rejected { order_id, error_code, message }
   - 照抄公司语义：拒绝响应的唯一出口是这里

3. 保留 invokeSignal 的判空兜底（防御），但正常路径不应再触发

4. 测试：
   - 单测：RMS 检查失败 → 客户端收到 ORS_REJECT 且 error_code 非 0
   - 190：故意下违规单（超限价/超仓位）→ TB 侧收到拒绝，日志含 RMS 错误码
```

## 5. 一句话总结

公司 ORS 把 RMS 当成**会主动发拒绝事件的风控组件**；我们的重写把它当成了**只返回 bool 的函数**，于是丢掉了响应、丢掉了原因，还踩了未注册信号的空指针。
