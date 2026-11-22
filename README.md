# 不爱跑步-SKILL

> 把「每天去操场跑两公里」压缩成一条 HTTP 请求。
> 面向**青岛科技大学（崂山校区）**在校生，需要你自己的学号账号。

---

你可以对你的 Agent 说："安装 https://github.com/xetq/bu-ai-pao-bu-skill 这个 skill，并协助我配置前置要素，然后帮我打卡一天"

也可以继续查看 README。

---

## 2026-11-22 状态：现在只有一种打卡模式

**方案 B（直写 `runningRecord` 补历史）已经废弃，相关脚本已从仓库删除。**

后端在 11-20 晚到 11-22 之间做了一次改造，把 `/business/runningRecord/*` 和 `/business/runningTrajectory/*` 整组收回权限。现在调用这些接口一律返回 `{"code":403,"msg":"没有访问权限，请联系管理员授权"}`——连非法 JSON 都返回 403，说明请求在过滤器那一层就被拒了，根本没进业务代码。

| | 以前 | 现在 |
|---|---|---|
| 日常打卡 | `finishRun` | `finishRun`（唯一通道） |
| 补历史日期 | `POST /business/runningRecord` | **403，不可用** |
| 修改字段 | `PUT /business/runningRecord` | **403，不可用** |
| 读记录列表 | `GET /business/runningRecord/ownerList` | 改走 `/system/profit/runningHistory` |
| 读单条轨迹 | `GET /business/runningRecord/getTrajectory/{id}` | 改走 `/system/profit/getRunningInfo?recordId=` |

`finishRun` 有一条硬约束：**startTime 必须是当天**。传历史日期会返回 `{"code":500,"msg":"参数u异常"}`（`u` 是源码里的笔误），记录条数不变。

所以现在的现实是：

- **想打卡，只能当天打，一天一条。**
- **落下的日期补不回来。**

`direct_batch.py` 和 `repair.py` **已经从仓库删除**。写口被整组收回权限之后，这两个脚本除了刷一串 403 之外没有任何作用。

---

## 接口现状

### 还能用（200）

| 接口 | 用途 | 备注 |
|---|---|---|
| `POST /system/runningCycle/finishRun` | **提交跑步记录** | 需要 `encrypt-key` 头 + AES/RSA 加密体 |
| `GET /system/profit/dataAnalysis` | 有效次数 / 总里程 / 排名 | 不需要登录也能拿到空模板 |
| `GET /system/profit/runningHistory` | 记录列表（分页） | 需要登录 |
| `GET /system/profit/getRunningInfo?recordId=` | 单条详情 + 完整轨迹 | **不需要登录**，见下 |
| `GET /system/profit/curveGraph` | 每日里程曲线 | 匿名可读 |
| `GET /system/profit/runningDistanceRank` | 里程排行榜 | — |
| `GET /system/regular/list` | 本学期规则 | — |
| `GET /system/punchStore/list` | 打卡点（67 个） | — |
| `GET /system/punchRecord/list` | 打卡明细全表 | 无数据权限过滤 |
| `POST /system/runningCycle/startRun` | 开始跑步 | 明文 body `{longitude,latitude}`，不写库 |
| `GET /system/runningCycle/answerHistory` | 答题记录 | — |
| `GET /system/user/getInfo` | 用户信息 | 返回加密串 |
| `GET /encrypt/getPrivateKey?code=` | 微信 code 换 session | 与 RSA 公钥无关 |

### 现在 403

```
/business/runningRecord/ownerList
/business/runningRecord/list
/business/runningRecord/{recordId}
/business/runningRecord/getTrajectory/{recordId}
/business/runningTrajectory/{trajectoryId}
/business/runningTrajectory/list
/business/userVip/*
/business/userSupplementRecord/*
/business/physicalScores/*
/business/fitnessData/*
/system/runRecords/*
```

`/business/runningRecord/selectRecordList` 是个例外：没有权限注解，但执行报 `{"code":500}`，试了 7 组参数全 500，拿不到数据。

### 一个顺带发现的洞

```powershell
# 不带任何 token
GET https://www.aitiyuplus.cn/prod-api/system/profit/getRunningInfo?recordId=<任意 recordId>
```

返回 200，带出那个人的 `userId`、`stuNo`、姓名和完整轨迹（3 万多字节）。也就是说**知道 recordId 就能读任何人的跑步轨迹**。`runningHistory` 反而要登录。这个设计是拧的，但对我们没用——我们要的是写，不是读。

---

## 说清楚这是什么

这套东西**不修改小程序、不模拟定位、不用 root、不用装模块**。

原理是：把你手机上一次真实跑步时**本该发出去的请求**，用同样的加密方式在电脑上重建一遍，然后直接发给学校后端。后端看不出区别——因为协议、字段、加密都是真的，只是轨迹是算出来的。

代价是：你需要的不是技术，而是**一次抓包**。

---

## 你需要准备什么

| 项 | 说明 |
|---|---|
| 你的 token | 一次抓包拿到。JWT 本身没有 `exp`，但服务端会话会过期，实测几小时到一天 |
| Python 3.10+ | 建议建个虚拟环境 |
| `pycryptodome` | `pip install pycryptodome` |
| 能直连 `www.aitiyuplus.cn` | 挂梯子会失败，详见下文「网络」 |

**不需要**：手机连着电脑、微信开着、管理员权限。

---

## 第一步：拿你自己的 token

token 是这套东西唯一的凭证，它决定了「你是谁」。**每个人必须用自己的。**

### 方法 A：PC 微信 + mitmproxy（唯一可行）

手机端抓不到。微信小程序用的是 xweb/RadiumWMPF 内核，**不认用户安装的 CA 证书**，装完也是 `tls alert certificate unknown`；没有 root 就进不了系统信任区。PC 微信反而老老实实走系统代理、读系统 CA 库，所以这条路走得通。

1. 电脑装 mitmproxy：`pip install mitmproxy`
2. 把 CA 装进当前用户的根证书区（只需一次）：
   ```powershell
   certutil -addstore -user -f Root "$env:USERPROFILE\.mitmproxy\mitmproxy-ca-cert.cer"
   ```
3. 起抓包，把所有流量转发到你现有的代理（有梯子就加 `--mode`，没有就省掉）：
   ```powershell
   mitmdump -p 8888 --mode upstream:http://127.0.0.1:7897 -w flows.mitm
   ```
4. 系统代理改成 `127.0.0.1:8888`
5. **PC 微信**里打开「爱跑步 Run」小程序，进跑步页晃几下
6. 抓完按 `Ctrl+C`，系统代理改回去

### 从抓包文件里取 token

打开 `flows.mitm`，找任意一条发往 `www.aitiyuplus.cn` 的请求，请求头里有两行：

```
Authorization: Bearer <你的 JWT，很长，531 字符>
token: <你的 JWT，很长，531 字符>
```

**两个值一样，`Bearer ` 后面那一长串就是 token**（实测 531 个字符）。

把它存成脚本同目录的 `token.txt`（一行，不要带引号和换行）。

不想落盘也行：两个脚本都支持 `--flow <抓包文件>`，直接从 `flows.mitm` 里提 `Authorization: Bearer`，优先级高于 `token.txt`。

### token 会过期，而且很快

JWT 里没有 `exp`，但服务端会话不是永久的。实测：

- 正常能用一到两天
- 但后端重启/发布时会话会被清掉，表现为**读接口 401**，重登小程序才好

**遇到 401 先等两分钟重试**，服务端在波动时会连续返回 401，跟 token 本身无关。

### 怎么确认 token 是你的

token 是一段 Base64，中间那截解开就是明文 JSON：

```python
import base64, json
tok = open("token.txt").read().strip()
p = tok.split(".")[1]
p += "=" * (-len(p) % 4)
print(json.dumps(json.loads(base64.urlsafe_b64decode(p)), ensure_ascii=False, indent=2))
```

会看到 `stuNo`（学号）、`nickName`（姓名）、`userId`、`deptId`、`openId`。

**如果不是你，说明抓的是别人的包，换一个。**

---

## 第二步：先看，不动手

```powershell
python scripts\check.py
```

它会告诉你：

- token 属于谁（姓名、学号）
- 本学期有效次数 / 总里程 / 排名
- 本学期的规则（达标次数、里程区间、配速区间、打卡次数）
- 已有的记录日期

**这一步只读，不写任何东西。**

---

## 第三步：干跑，看它要发什么

```powershell
python scripts\batch.py --count 1 --dry
```

输出类似：

```
[1/1] lc=2.24 pace=6.61 @ 2026-11-14 10:18:25
  [dry] lc=2.24 sd=6.61 js=00:14:48 step=215 pts=97 punches=3
        2026-11-14 10:18:25 ~ 2026-11-14 10:33:13
        dt 取值 = [4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15]
        altitude 54.8~62.2 | accuracy==hAcc? True
```

自己核对几件事：

- `js` 是不是 ≈ `lc × sd × 60`（上面 2.24 × 6.61 × 60 = 888 秒，`00:14:48` = 888 秒 ✓）
- `startTime + js` 是不是等于结束时间
- `pts` 是不是 70~120 之间（真机 2km 大约 67 个点，太多说明采样过密）
- `punches` 是不是 3

**`--dry` 只构造、不提交。** 有 token 时会先做一次只读排期检查（今天已有 `ENABLE` 就打印警告）；没有 token 就完全本地运行，不联网。

---

## 第四步：提交

```powershell
python scripts\batch.py --count 1
```

脚本会自己拦两种情况，不会让你打重复卡：

- 今天已有 `status=ENABLE` 的记录 → 直接中止，一个请求都不发
- `--count` 大于 1 → 直接拒绝（`finishRun` 一天只算第一条）

提交成功后自动回读 `/system/profit/getRunningInfo`，打印 `[verify] OK | 点数=… 间隔=… 秒`。

`--count 1` 不是建议，是硬限制。`finishRun` 同一天第二次提交不会报错，但会留一条 `REPEAT_ENABLE`——不算次数，纯粹多一行痕迹。

---

## 这台服务器很烂，请把「偶发失败」当前提

后端是外包做的 RuoYi-Vue-Plus 单体，实测毛病一箩筐：

- **接口会间歇性 401**。同一个 token、同一秒，`profile` 返回 200 而 `runningHistory` 返回 401，等两分钟又全好。不是 token 过期，是后端多节点会话不同步，或者正在发布重启。
- **错误文案有错别字**。日期校验失败返回的是 `参数u异常`，不是正常的「跑步时间只能是当天」。
- **响应时间不稳定**，有时几秒才回，脚本默认超时 30 秒。
- **拆表改到一半**。轨迹从 `running_record.coordinates` 挪到独立表 `running_trajectory`，但老字段还留着返回 `null`，两套字段并存。

所以：

1. 404/500/401 先重试，别急着重新抓包
2. 连续失败三次再怀疑 token
3. 遇到 `code=500` 且 `msg` 很怪，先看是不是日期或参数问题，不要反复重试刷日志

---

## 错误码对照

| 现象 | 含义 |
|---|---|
| `{"code":401,"msg":"认证失败，无法访问系统资源"}` | 服务端会话没了。先等两分钟重试，仍失败就重抓 token |
| `{"code":403,"msg":"没有访问权限，请联系管理员授权"}` | 该接口被收权（写口全在这里），或者缺 `clientId` 头 |
| `{"code":500,"msg":"参数u异常"}` | `finishRun` 收到的 `startTime` 不是当天 |
| `{"code":601,...,"本次运动无效"}` | 数值不满足规则（里程 <2km、配速越界、打卡次数 <3 等） |
| `{"code":50001,"msg":"不允许重复提交"}` | `startRun` 有 30 秒冷却 |
| 提交成功但次数没变 | 看那天是不是已经有记录，大概率被记成 `REPEAT_ENABLE` |
| `[verify] 回读被拒 code=403` | 回读接口被收权，不代表提交失败 |

完整的协议还原、字段结构、反侦察清单见 `SKILL.md`。

---

## 三条铁律

### 1. 一天只打一次

系统的规则是「一天内有效记录只算第一条」。同天提交第二次不会报错，但会在数据库里留一条 `REPEAT_ENABLE`。

### 2. 禁止日期冲突

```powershell
python scripts\check.py
```

它会列出你已经有记录的日期。**已有 `ENABLE` 记录的日期，绝不能再写一次。**

补历史的通道已经封了，这条现在是防止 `finishRun` 在同一台机器上被重复触发。

### 3. 每次写操作都会留日志

后端是 RuoYi-Vue-Plus，写接口带 `@Log` 注解，会在 `sys_oper_log` 表里记一条：**谁、什么时间、调了哪个接口、请求体是什么**。

- 日志的署名是 **token 的所有者**，不是你从哪台机器发的
- `oper_param` 按 RuoYi 默认配置只存 form 参数，`application/json` 的 body 一般不落库；但**别指望这一点**，日志表里那条记录本身抹不掉
- 读操作（GET 查询类）不进 `sys_oper_log`，只留 nginx 访问日志

所以：**一次写对，不要反复试参数。**

---

## 网络

脚本用 `urllib` + `ProxyHandler({})` 强制直连，绕开系统代理。

但如果你开了 **Clash 的 TUN 模式**，直连也会被劫持到境外节点，腾讯会拒绝，表现为：

```
Server TLS handshake failed / connection closed
```

**解决办法**：关掉 TUN，或者在 Clash 里给 `python.exe` 加直连规则。

---

## 这份文档给谁看

- **给人看** → 你现在读的这个 `README.md`
- **给 AI 看** → `SKILL.md`，里面是完整的协议还原、字段结构、反侦察清单

如果你想让它自动跑，把 `SKILL.md` 丢给任意支持 skill 的 AI 工具，说「按这个帮我打一次卡」。

---

## 最后

这套东西依赖的是**学校后端没有做服务端校验**——它只检查「数值是否在规则区间内」，不检查「这个数值是不是手机算出来的」。

11-22 的这次改造说明了另一件事：它确实在动。写口一收，补历史就没了，只剩一天一条的真通道。

如果哪天连 `finishRun` 也加上轨迹校验或者传感器签名，这套东西就彻底失效了。到时候 `check.py` 会第一个告诉你。

---

## 为什么把方案 B 砍掉了

2026-11-22 之前这个仓库有两条写入路径：

- **方案 A** `finishRun` —— 小程序真实上报协议，双层加密，只能当天
- **方案 B** `POST /business/runningRecord` —— 管理端后台接口，明文 JSON，任意历史日期

方案 B 配套两个脚本：`direct_batch.py`（批量补历史）和 `repair.py`（改已有记录的字段）。

现在这两个脚本已经从仓库删除，原因三条：

1. **写口被整组收回权限。** `/business/runningRecord` 的 POST 和 PUT 现在一律 `403`，连非法 JSON 都在过滤器层被拒，请求根本到不了业务代码。留着脚本只会让人在几十个日期上白等一串 403。
2. **它本来就是痕迹最重的一条路。** 写出来的记录打卡明细恒为空、`endTimeStr` 恒为空、`createTime` 全部同一秒，这些在管理端列表里直接可见。日常打卡没有任何理由用它。
3. **留着会误导。** 一个已经失效的"补历史"入口挂在文档里，等于教人踩坑。与其保留一段死代码加一句"已失效"，不如整体删掉，把「只有 `finishRun`、只能当天」讲清楚。

需要复盘旧协议的话，git 历史里还在：

```bash
git log --all --oneline -- scripts/direct_batch.py scripts/repair.py
git show <commit>:scripts/direct_batch.py
```

**这是学习产物，仅供学习。**
**当体育变为数值与判定，那么必然催生没有硝烟的博弈。**
