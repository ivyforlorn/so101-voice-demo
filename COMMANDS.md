# SO-101 语音指令支持清单

> 适用固件：`so101-voice-seeed`（Seeed voice_arm 管线 + Team 40 ACT）
> 唤醒词：**“Hey Jarvis”**（置信度阈值由 openWakeWord 决定，实测 ~0.98）
> 所有识别、意图解析、推理都在本机完成，不依赖云端。

先唤醒，再说下面任意一句。英文为实际识别文本（Whisper 对大小写和标点不敏感）。

---

## 1. 完整抓取放置（ACT 策略）

| 说法 | 行为 |
|---|---|
| `pick up the tin` | 策略抓取 → 搬运 → 放入透明容器 → 回到初始姿态 |
| `pick up the candy` | 同上 |
| `pick it up` | 同上 |
| `pick and place` | 同上 |
| `grab the tin` / `grab the candy` / `grab the object` / `grab the box` | 同上 |
| `make up the tin` / `make up the candy` | 同上（Whisper 把 “pick up” 听成 “make up” 的容错） |
| `take up the tin` / `take off the tin` / `take out the tin` | 同上（麦克风 /p/→/t/ 的容错） |

执行细节：
- 策略走 80 步（约 8 秒）：在前视 + 腕视画面与关节状态下闭合夹爪，夹住时夹爪停在约 20°；
- 之后由脚本接管：在训练释放位姿 `(-34, 42, -42, 99)` 开爪（开度 40°）→ 竖直抬起 → 高处置右移 → 回初始姿态；
- 糖盒须预先放在台面**标记位**（前视约 `(540, 362)`），透明容器放在放置点；
- 空抓保护：第 65 步若夹爪 < 12.5°（没夹到东西）会自动停机并保持力矩。

## 2. 分步执行

| 说法 | 行为 |
|---|---|
| `pick only` / `only pick` / `just pick` | 只抓取并保持夹住，不放置 |
| `place it` / `place the tin` / `put it down` / `set it down` / `continue` | 从当前位姿继续放置（不重新抓取） |

## 3. 夹爪控制

> 规则要求句子里必须包含 “gripper” 一词。

| 说法 | 行为 |
|---|---|
| `open the gripper` / `release the gripper` | 张开到 90% |
| `close the gripper` | 闭合到 5% |
| `set the gripper halfway` | 开到 50% |
| `gripper open to 30 percent` | 开到指定百分比（0–100） |

**限幅**：百分比指令每次与**当前值最多相差 10%**，超出会报
`First-stage live limit is 10 percent per command`。
想从 5% 开到 50%，分几次说（如 15%、25%…）或直接说 `set the gripper halfway`。

## 4. 关节微调

语法：`[move|turn|rotate] [motor] <关节名> <方向> <角度> degrees`

| 示例 | 行为 |
|---|---|
| `motor three negative ten degrees` | 肘关节（3）反向 10° |
| `move elbow negative ten degrees` | 同上 |
| `shoulder pan positive five degrees` | 底座（1）正方向 5° |
| `motor one plus five degrees` | 同上 |

- 关节名／编号：`1 base`、`2 shoulder`、`3 elbow`、`4 wrist flex`、`5 wrist roll`、`6 gripper`；
- 方向词：`positive / plus / increase`、`negative / minus / decrease`；
- **单次最多 10°**（解析器允许到 30°，但执行层限幅 10°，超出报
  `First-stage live limit is 10 degrees per command`）；
- 受校准物理限位约束，靠限位太近会被拒绝。

## 5. 回位与复合动作

| 说法 | 行为 |
|---|---|
| `go home` / `come home` / `return to start` / `return to the start pose` / `reset the arm` / `back to start` | 走回数据集起始位（脚本 `--pose-only`，夹爪保持、力矩保持） |
| `stand up and open the arm` | 站起并张开夹爪（协调大动作，约 4 秒） |
| `turn around` / `rotate the base` / `turn the base` | 底座正方向 10° |

## 6. 安全 / 卸力

| 说法 | 行为 |
|---|---|
| `stop` / `release` / `release torque` / `torque off` | **卸力**：夹爪松开、手臂失去支撑会塌下 |

> ⚠️ 这里的 “stop” 不是“保持力矩停住”，而是卸力。演示时不要在手臂举高时使用。

## 7. 明确不支持 / 会报错的

| 说法或操作 | 结果 |
|---|---|
| 单独说 `let go` / `grip` / `hold` / `fifty percent` | 不识别（提示“没听出安全动作”，需带 “gripper”） |
| 关节单次 > 10°（如 15°、30°） | 报 `First-stage live limit is 10 degrees per command` |
| 夹爪百分比与当前值相差 > 10% | 报 `First-stage live limit is 10 percent per command` |
| `home` / `pickup_mode` / `wave_hi`（Seeed 原始动作） | 被阻断：Team 40 版未教授或未审核这些姿态 |
| 和机械臂无关的闲聊 | 回复“没识别到安全动作”，不动作 |

---

## 8. 演示建议（录视频）

1. 低风险指令热身：`open the gripper` → `close the gripper` → `turn around`；
2. 回位：`go home`；
3. 完整任务：`Hey Jarvis` → `pick up the tin`（自动先回起始位、抓取、放进容器、回位）。

注意：
- 每段语音之间等控制台状态回到“监听中”；
- ACT 执行期间（状态“ACT 正在执行”）其它指令会被拒绝；
- 透明容器和糖盒标记位在每次完整抓放后需要人工复位。

---

## 9. 相关页面

- 公开展示页（静态）：<https://ivyforlorn.github.io/so101-voice-demo/>
- 本地语音控制台（仅本机）：<http://127.0.0.1:8790/>
