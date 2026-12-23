# 测试文档

## 1. 测试环境

| 项 | 值 |
|---|---|
| 编译 | Go 1.27.3（`GOOS=linux GOARCH=amd64/arm64`，`CGO_ENABLED=0`） |
| 单测运行 | Windows amd64 与 linux amd64 均通过 |
| 真机 | 192.168.15.114，x86_64，4C/7G，无外网直连 |
| 代理 | sing-box 1.14.4（linux-amd64） |
| 订阅 | 真实商业订阅，49 个节点 |

## 2. 单元测试

```bash
go test ./modules/proxy/launcher/ -v
go test ./cmd/proxyagent/ -v
```

结果：`launcher` 14 个用例、`proxyagent` 21 个用例，全部通过。

### 2.1 launcher（Gitea 侧）

| 用例 | 覆盖点 |
|---|---|
| `TestLoadDisabledWhenUnset` | 不设环境变量 → 未启用且不报错（**兼容性基线**） |
| `TestLoadRejectsIncompleteConfiguration` | 缺 COMMAND / 相对路径 / 文件不存在 / 端口越界 → 报错且不启用 |
| `TestLoadAcceptsValidConfiguration` | 合法配置的默认值：地址、socks URL、默认参数、超时 |
| `TestLoadUsesDefaultSkipList` | 默认跳过表包含 `gitee.com` |
| `TestProxyForWithoutSupervisor` | 全局未设置 → 返回 nil（直连） |
| `TestSupervisorStartsAndCaches` | **真实拉起子进程** → 探测通过 → 返回 socks URL → 第二次命中缓存不再拉起 |
| `TestSupervisorFallsBackWhenProcessDies` | 子进程秒退 → 返回 nil 且进入冷却 |
| `TestSupervisorFallsBackWhenBinaryMissing` | 命令不存在 → 返回 nil，不 panic |
| `TestMatch` | 跳过关键字、`localhost`、私有/回环/链路本地 IP、公网 IP |
| `TestMatchAllowList` | 白名单精确匹配与 `*.` 通配，不误放行 `api.github.com` |
| `TestTargetHostPort` | 443/80/自定义端口的推导 |
| `TestProbeSOCKS5` | 对可用端点成功、对关闭端口失败 |

其中 `TestSupervisorStartsAndCaches` 用「测试二进制自身」作为被拉起的进程（
`-test.run=^TestHelperSocks$` 启动一个最小 SOCKS5 服务），因此是**真实的进程启停 + 真实探测**，
不是 mock。

### 2.2 proxyagent

| 分组 | 用例 |
|---|---|
| URI 解析 | vless+reality、vless+ws、vmess(base64 json)、trojan、ss(SIP002)、ss(legacy)、7 种非法输入 |
| 订阅 | 混合内容跳过计数、整体 base64、UTF-8 BOM |
| 选优 | 可达/不可达混合只选活的、全不可达报错、空列表报错 |
| 配置生成 | reality（utls+pbk+sid）、ws（Host 头）、shadowsocks、trojan+grpc、非法监听地址 |
| relay | 双向转发正确、连接计数增减、空闲计时递增 |
| 端到端 | 见下 |

## 3. 端到端测试

`TestAgentEndToEnd`：起一个 HTTP 服务当订阅源、一个 TCP 服务当节点、编译
`testdata/fakecore` 当 sing-box，然后跑真实 agent 二进制，断言：

1. 拉订阅 → 排名 → 拉起 core → 通过 core 发出真实 HTTP 请求（返回 204）
2. 通过 agent 的 relay 端口再发一次请求同样成功
3. 空闲 2s 后进程**自行退出**，退出码 0

`TestAgentExitsWhenNoNodeWorks`：订阅里全是死节点时，agent 在超时内以非 0 退出，
供 Gitea 侧回退到直连。

## 4. 真机验证

### 4.1 兼容性矩阵

同一二进制、同一 sqlite 实例，只改环境变量：

| 配置 | 监听成功 | 代理日志 | fatal |
|---|---|---|---|
| 有效 | ✅ 3999 | 2 行（enabled / skips） | 0 |
| `COMMAND=/nope/agent` | ✅ 3999 | 1 行（disabled 警告） | 0 |
| 未设置 | ✅ 3999 | 0 行 | 0 |

结论：三种情况下 Gitea 都正常启动；只有有效配置才进入新代码路径。

### 4.2 真实链路

```
subscription returned 49 nodes
48 nodes reachable
selected node 🇺🇸美国圣何塞02 (rank 1/48)
ready: listen=127.0.0.1:17890 core=127.0.0.1:17891

github.com                      200   1.64s
codeload.github.com (tar.gz)    200  14.42s
git ls-remote --heads           24 refs  1.94s
退出后 ss -lntp | grep 17890    0（端口已释放）
```

`git ls-remote` 通过代理成功，是「Gitea 能镜像仓库」最直接的证据。

### 4.3 为什么必须有「启动后校验」

第一版只按握手延迟选优，同一订阅下：

| 指标 | 仅握手选优 | 加真实请求校验 |
|---|---|---|
| `https://github.com` | 25s 超时（code 000） | 200，1.64s |
| `git ls-remote` | 成功 | 成功 |

握手 40ms 的节点可能在首个 HTTPS 请求上超时。校验步骤会对前 4 名候选逐个试，
失败自动换下一个，这个改动直接来自真机观测。

### 4.4 按目标 host 测速（proxy.3）

同一订阅、同一台机器，4 连接 × 3s 采样：

| 目标 | 节点 | 吞吐 |
|---|---|---|
| `https://github.com/` | 圣何塞 04 | 310 KB/s |
| `https://github.com/` | 洛杉矶 08 | 143 KB/s |
| `https://git.ffmpeg.org/ffmpeg.git` | 圣何塞 02/03/04/07 | 105–115 KB/s |
| `https://git.ffmpeg.org/ffmpeg.git` | 东京 01/02/03/05/09 | 读不到数据（记 0） |

结论：**同地区内单节点差异大于地区差异**，且不同目标的最优节点不同，所以必须按目标实测。

注意：HTTPS 远端下 target 只能是 host（见设计文档 7.3），所以真实日志里看到的是
`throughput target https://github.com/` 而不是仓库地址，这是预期行为。

冷启动耗时（`https://github.com/bkaradzic/bgfx.git` 为目标，发布版二进制）：

| 场景 | 到 ready | 结果 |
|---|---|---|
| 正常 | 6.0s | 265 KB/s，`ls-remote` 2235 refs |
| 节点抖动 | 40.2s（吃满预算） | 42 KB/s，`ls-remote` 2235 refs |
| 供应商限流 | 40s 后退出 | 见下 |
| `-min-speed` 拉满（强制测满 6 个） | 27.7s | 267 KB/s |

供应商限流时的日志形态（实测出现过，节点对 CONNECT 一律回 503）：

```
ERROR connection: open connection to github.com:443 using outbound/vless[proxy]:
      unexpected HTTP response status: 503
candidate ... (rank 1/47) rejected: Get "...": context deadline exceeded
candidate ... (rank 2/47) rejected: Get "...": context deadline exceeded
selection budget reached after 2 candidates
fatal: Get "https://github.com/robots.txt": context deadline exceeded
```

此时 agent 以非零码退出，launcher 立刻看到进程结束并回退直连，**不会** 让 git 卡在
一个假可用的代理上。这一条是「失败要快」的直接验证。

`-start-budget` 默认 40s，`START_TIMEOUT` 默认 60s。节点抖动时可能吃满预算，
但最终仍会选出一个能用的节点，不会回退成直连。

一例真实故障（proxy.2 时期，用于说明问题存在）：同一仓库连续三次迁移都在约 14MB 处
报 `curl 92 HTTP/2 stream ... CANCEL`，选中的都是握手最快、实测仅 25 KB/s 的节点；
换成按目标测速后，同一订阅能选到 240–310 KB/s 的节点。

## 5. 复跑

```bash
# 单元 + 端到端（会编译两个临时二进制，约 10s）
go test ./modules/proxy/launcher/ ./cmd/proxyagent/ -count=1

# 跳过端到端，只跑纯单测
go test ./modules/proxy/launcher/ ./cmd/proxyagent/ -short

# 交叉编译双架构
for arch in amd64 arm64; do
  CGO_ENABLED=0 GOOS=linux GOARCH=$arch go build -trimpath -ldflags "-s -w" -o /tmp/gitea-$arch .
  CGO_ENABLED=0 GOOS=linux GOARCH=$arch go build -trimpath -ldflags "-s -w" -o /tmp/agent-$arch ./cmd/proxyagent
done

# 架构校验（3e00=amd64, b700=arm64）
od -An -tx1 -j18 -N2 /tmp/gitea-arm64
```

## 6. 发布产物验证

Release `v28.3.0-proxy.1`，CI 产出 5 个文件：

```
gitea-28.3.0-linux-amd64                 119812256
gitea-28.3.0-linux-arm64                 111214752
gitea-proxy-agent-28.3.0-linux-amd64       6967456
gitea-proxy-agent-28.3.0-linux-arm64       6422688
SHA256SUMS
```

| 检查 | 结果 |
|---|---|
| `sha256sum -c SHA256SUMS` | 4 个全部 OK |
| ELF e_machine | amd64 `3e00`、arm64 `b700` |
| `gitea --version` | `gitea version 28.3.0 built with go1.27.4`（与官方同版本号） |
| 首页 | HTTP 200，15738 字节，标题正确 |
| 静态资源 | `/assets/css/index.CqGlyyh2.css` → 200（`bindata` 已嵌入，单文件自包含） |
| 启动 fatal | 0 |
| 代理初始化 | `Proxy agent enabled: command=... listen=127.0.0.1:17890` |
| 三配置启动矩阵 | 有效 / `COMMAND` 不存在 / 未设置，三者均 `Listen: http` 成功、`[F]` 计数 0 |

> 二进制里内嵌了构建时的 VCS revision，同一个 tag 在不同提交上重建会得到不同的 sha256。
> 校验时请以同一次 Release 里的 `SHA256SUMS` 为准，不要跨次构建比对。

> 下载 arm64 时若出现 `sha256sum: FAILED`，先看文件大小是否与 Release 页面一致——
> 大文件经代理传输可能被截断，断点续传重下即可，不是产物问题（已验证）。

## 6.1 自包含目录与回退验证

目标：不配任何路径，把 `gitea` 与 `sing-box/` 放同一目录即可工作。

测试布局（故意让 agent 二进制与 gitea 分居两处，验证 `BASE_DIR` 确实由 Gitea 提供）：

```
/tmp/sc/gitea                        Gitea 二进制
/tmp/sc/sing-box/sing-box            核心（唯一必需的手工放置）
/tmp/agentbin/gitea-proxy-agent      agent 放在别处
```

| 检查 | 结果 |
|---|---|
| 启动日志 | `base-dir="/tmp/sc"`（取自 Gitea 自身，而非 agent 位置） |
| agent 自述 | `base dir /tmp/sc, data dir /tmp/sc/sing-box, core /tmp/sc/sing-box/sing-box` |
| 真实镜像（`octocat/Hello-World`） | `201`，6.5s，仓库 21MB、3 个分支，直连该 host 时常失败 |
| data 目录产物 | 运行期：`sing-box`、`cache-<pid>-<n>.db`、`agent-sing-box-<pid>-<n>.json`、`agent.log`；退出后实例文件被清理，只剩 `sing-box` 与 `agent.log` |
| `sing-box check -c agent-sing-box-<pid>-<n>.json` | `config OK`（`experimental.cache_file` 写法有效） |
| agent 自身目录 | 未被创建 `sing-box/` 子目录，说明未以自身位置推断 |
| 空闲退出（`IDLE=60s`） | 61s 后 agent 退出，`pgrep sing-box` 为空，无孤儿进程 |
| 移除核心后触发同步 | agent 打印 `fatal: no sing-box binary found: expected /tmp/sc/sing-box/sing-box`，退出码 1；launcher 记 `falling back to a direct connection`；Gitea 首页仍 200 |
| 恢复核心后再同步 | `201`，1.5s，自动重新拉起 |

## 6.2 proxy.5 回归（实例隔离与就绪判定）

针对 2026-11-13 线上出现的 `initialize cache-file: timeout`、0 KB/s 选点、以及切换目标时
误杀新实例三个问题，proxy.5 的回归如下。

### 单元 / 端到端（`go test`）

| 用例 | 覆盖点 |
|---|---|
| `TestStartTrustsTheReadyLine` | 端口无人监听时，仅凭 agent 的 `ready listen=` 行就判定就绪（不再靠拨端口） |
| `TestRetargetWaitsForTheOldInstance` | 换目标时旧实例必须已 reap，新实例才启动 |
| `TestReapLeavesTheReplacementAlone` | 旧进程退出不会把替换它的新进程标记为已死 |
| `TestInstanceFilesAreScopedPerCore` | 两个核心实例的配置/缓存路径互不相同 |
| `TestRemoveStaleInstanceFiles` | 2 小时前的实例文件被清理，新文件与 `agent.log` 保留 |
| `TestAgentRefusesANodeWithoutThroughput` | 节点能过健康检查但搬不动数据时，agent 拒绝服务并退出非 0 |
| `TestAgentServesANodeThatMovesData` | 同一路径的正例：读到实体后正常就绪 |
| `TestAgentScansCandidatesWithoutHoldingThePort` | 两个候选都能被探到，且不出现 `bind: address already in use` |
| `TestDialTimeoutCoversTheColdStart` | 启用时拨号超时必须大于 start-timeout；未启用时为 0（官方行为） |
| `TestSetDialTimeout` | gitproxy 的拨号与 CONNECT 超时可被抬高，非正值被忽略 |

### 真机（192.168.15.114，linux/amd64，真实订阅 + 真实 sing-box 1.14.4）

```bash
./gitea-proxy-agent -listen 127.0.0.1:17990 -subscription "<订阅>" \
  -idle 25s -start-budget 70s
```

| 检查 | 结果 |
|---|---|
| 选点 | `throughput 186 KB/s via https://github.com/` → `selected node ...` |
| 经代理访问 github | `code=200 size=525330 t=0.71s` |
| `git ls-remote https://github.com/go-gitea/gitea.git HEAD` | 返回 `53aafd7e...`，克隆前置链路可用 |
| 运行期实例文件 | `agent-sing-box-36144-1.json`、`cache-36144-1.db` |
| 空闲退出后 | 实例文件被删除，只剩 `sing-box` 与 `agent.log`，退出码 0 |
| **双实例并发**（同一数据目录，端口 17990/17995） | 两个核心各自持有 `cache-<pid>-<n>.db`，**没有** `initialize cache-file` 失败；两路请求均 `code=200` |

### 真机（192.168.15.114，完整 Gitea 实例 + sqlite）

用源码构建的 amd64 二进制（非 bindata，templates/public/options 放在工作目录）跑完整迁移流程：

| 场景 | 结果 |
|---|---|
| 冷启动 + 迁移 `octocat/Hello-World` | 冷启动 14s；`201`；仓库 `empty=false size=21978` |
| 强制慢冷启动（`-try-candidates 8 -min-speed 999999999`） | 冷启动 **40s**，日志 `selection budget reached after 6 candidates` 后仍正常就绪 |
| 同一场景下的迁移 | `POST /api/v1/repos/migrate ... 201 Created in 201655.7ms`（节点慢，但**没有 504**） |
| 改前表现 | 冷启动 >30s 时第一个请求必然 `CONNECT tunnel failed, response 504` |

### 已知限制补充

`bind: address already in use` 曾在「候选核心仍存活时就启动下一个候选」时出现
（候选被 park 但核心没关）。proxy.5 起候选之间先 `stop` 再 `boot`，并在 `startCore`
前用 `waitPortFree` 等待端口释放，该现象不再出现。

## 6.3 28.5.0 升级回归

rebase `v28.4.0 → v28.5.0` 零冲突（上游 45 个提交未触及本仓库改动的 4 个文件）；上游把
`go.mod` 的工具链升到 `go1.27.5`，编译与测试统一用 1.27.5。

| 检查 | 结果 |
|---|---|
| 单测 + 端到端（192.168.15.114，linux/amd64） | `go test ./modules/proxy/launcher/ ./cmd/proxyagent/ ./modules/egress/... ./services/gitproxy/ -count=1` 5 个包全过 |
| 交叉编译 | amd64/arm64 × (gitea, agent) 4 个产物通过，ELF e_machine `3e00`/`b700` |
| 冷启动（真实订阅 + sing-box 1.14.4） | 16:29:31 触发 → 16:29:56 ready（25s，38 KB/s）→ 迁移 201，27.8s |
| 运行中复用 | 随后 3 次迁移 1.6s / 3.5s / 3.6s，未重启 agent |
| 空闲回收（IDLE=30s） | `idle for 30s, exiting` → `exited after being idle`；17990/17991 关闭，实例 json/cache 已删，只剩 core 与 `agent.log` |
| 再次按需拉起 | `mirror-sync` 触发 start → 17s ready → `mirror_updated` 更新 → 30s 后再次退出 |
| 节点不可用时 | launcher 记 `Proxy agent unavailable (probe: ...)` 后回退直连，进程未卡死 |
| 未设环境变量 | 同一二进制：`/api/v1/version` 200，日志 0 条 `Proxy agent`、0 条 `[F]` |

已知问题（均非本次改动引入，仅影响测试环境）：

- 节点对部分站点（本次是 github.com）间歇回 503：选点通过后 probe 仍可能失败并回退直连；
  这是节点质量，不是 launcher 逻辑。
- Windows 上 `services/gitproxy` 的 `TestRun` 会挂起（`git daemon --inetd` 走管道），
  `services/migrations` 的 `TestRepositoryRestorer_GetPullRequestsStripsUnsafeCloneURL`
  因 `file://C:\` 路径格式失败；两者在 Linux 上均通过。
- `go test ./cmd/proxyagent/` 结束时测试直接 Kill agent，`fakecore` 子进程会残留；
  生产路径由 launcher 按进程组回收（`proc_unix.go`），不受影响。

## 7. 未覆盖 / 已知限制

| 项 | 说明 |
|---|---|
| Gitea 完整镜像流程 | 28.5.0 回归在 114 上跑通了 gitea.com 的镜像迁移与 mirror-sync；GitHub 因节点当日间歇 503 未能稳定走通代理路径 |
| arm64 真机运行 | 只验证了 ELF 架构与交叉编译产物，未在 arm 机器上跑 |
| 订阅协议覆盖 | vless/vmess/trojan/ss；hysteria2、tuic 等未实现（会跳过，不影响其他节点） |
| 空闲判定 | 依据 relay 的连接计数；若上层用 UDP 或长连接池，判定会偏保守（不会误杀） |
