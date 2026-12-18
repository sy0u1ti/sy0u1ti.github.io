---
title: '031 Agent 加载动画：用一条曲线表达五种状态'
date: '2026-12-15T09:00:00+08:00'
updated: '2026-12-15T09:00:00+08:00'
categories:
- - 科技&产品
tags:
- 交互设计
- AI Agent
- 加载动画
- Canvas
- 动效
description: '让 AI Agent 的加载动画从数学曲线里找灵感：用一条带引导线和拖尾的闭合曲线表达思考、工作、等待、完成与出错，状态之间按弧长逐点形变，并附一份改造 Prompt。'
collection:
  profile: topic
  id: vibe-product-quality
---

大多数 AI Agent 界面，所有阶段共用一个转圈图标。

思考在转，调用工具也在转，等你确认还在转，出错之后换成一个红叉——用户看不出它到底在干什么，是在忙、在等你，还是已经卡住了。

这一期的思路有点不一样：**跳出产品本身，去数学曲线、物理和天体运动里找灵感**。几百年来，物理、化学、建筑、天文领域的人们提炼出了许多有趣的图形与运动轨迹：它们往往由几条简单的规则生成，却很少重复；又因为遵循着宇宙的规律，看起来和谐而有秩序。这恰好贴合 Agent 的运作方式——**从无序到有序**。

比如洛伦兹吸引子：轨迹从混乱收敛为环结，再变成单环，正好对应思考、工作与等待。

## 1. 五种状态，一条曲线

整个加载器只有一条闭合曲线：整条画出来、淡淡的作为引导线，上面有一个“头部”在跑。状态变化时，改变的不是图标，而是这条曲线的**参数、速度和自转**。

| 状态 | 含义 | 曲线表现 |
| --- | --- | --- |
| **思考 Thinking** | 模型在动手前推理 | 家族里最安静的形状，以步行般的速度走 |
| **工作 Working** | 工具在跑、读写文件、跑测试 | 更忙的形状，更快，常常在转 |
| **等待 Waiting** | 需要你确认、回答、选择，或在排队 | 最简单的形状，很慢，引导线更淡 |
| **完成 Done** | 本轮结束 | 加载器淡出，原位写一个对勾 |
| **出错 Error** | 某一步失败 | 同样的叉，只抖一下 |

注意最后一条：**某一步失败显示 Error，然后回到 Thinking**——那是这一步失败，不是整轮结束。

## 2. 怎么画：引导线、头部与拖尾

所有尺寸都在一个 `64` 单位的方形里，中心 `(32, 32)`，绘制不出半径 `26` 的圆（线家族含描边约 `28`），这样每个家族看起来一样大，也不会被裁切。

- **引导线**：整条曲线，`2.8` 单位宽，`16%` 的墨色；
- **头部**：按弧长匀速前进——把曲线按弧长重采样成 `240` 个等距点；
- **拖尾**：从尾（`s = 0`）到头（`s = 1`）的一条线，由短线段加圆头拼成，颜色从 `16% + 84% × s^1.6`，宽度从 `2.8 + 2.4 × s^1.1` 单位——于是它从引导线里“长”出来，收在一个 `5.2` 单位的头上；
- **颜色用不透明的混合色，不用 alpha**：否则重叠的圆头会叠出一串黑点；每种底色都要单独混一次。

每种状态一组参数：

| 状态 | 速度（单位/秒） | 自转（rad/s） | 拖尾占曲线 | 引导线强度 |
| --- | --- | --- | --- | --- |
| 思考 | `60` | `0` | `28%` | `100%` |
| 工作 | `96` | `0.9` | `22%` | `100%` |
| 等待 | `26` | `0` | `42%` | `60%` |

速度、自转和引导线强度切换时按 `min(1, dt × 7)` 每帧逼近（进入 Error 用 ×16，进入 Done 用 ×4），这样头部永远不会跳。

## 3. 状态切换：形变要连续

最容易做错的地方，是状态一变就把旧图换成新图。正确做法是**把两条曲线变成同一条**：

- 两条曲线都按弧长重采样成相同的 `240` 个点，在 `520ms` 内逐点混合，ease-out cubic；
- 任意两种形状之间都能这样变过去——玫瑰线能变圆，圆能变环结，环结能变洛伦兹吸引子。

## 4. 完成与出错：写一个对勾或叉

- 加载器先停下，`240ms` 淡出；
- 从 `140ms` 起，标记一笔一笔写出来，耗时 `420ms`，`4.8` 单位宽，满墨色；
- 对勾：`(17, 33) → (27, 43) → (47, 22)`；
- 叉：`(21, 21) → (43, 43)`，再 `(43, 21) → (21, 43)`；
- 写完之后，叉按 `1.6 × sin(2π × 7t) × e^(-7t)` 单位横向抖一下，就一下；
- 离开 Done / Error 时，标记 `160ms` 淡出，加载器 `240ms` 回来。

## 5. 十二个曲线家族

不一定都要用，挑一个贯穿全产品就够了。

| 家族 | 思考 / 工作 / 等待 |
| --- | --- |
| **玫瑰线** `r = 26 cos kθ` | `k = 3 / 5 / 2`（3、5、4 瓣） |
| **伯努利双纽线** | 8 字 / 同一个 8 字旋转 / 半径 `23` 的圆 |
| **内摆线（Spirograph）** | `(R, r, d) = (5, 3, 5) / (7, 4, 6) / (3, 1, 1.2)`，5、7、3 个瓣 |
| **环结** | 三叶结 / 4 瓣 / 圆 |
| **超椭圆** | 圆角方 / 星形线 / 圆 |
| **波纹** `r = 22 + a sin nθ` | `(n, a) = (6, 4) / (9, 4.5) / (3, 3)` |
| **圆** | 只改速度 |
| **月亮** | 明暗界线切出的亮面，随时间循环相位 |
| **三体** | 三个头相隔三分之一圈，在 8 字轨道上跑 |
| **进动** | 开普勒轨道 + 焦点上的太阳，近快远慢 |
| **洛伦兹** | 蝴蝶吸引子 / 环结 / 单环 |
| **谐振仪** | 两个略微失谐的阻尼摆，画完再重来 |

选型建议：多数产品用**玫瑰线**；想要朴素就**圆**；技术工具用**线家族**；想要一个安静扎实的标记用**月亮**；做科学或数据产品，再考虑**三体、进动、洛伦兹**。

## 6. 把它放回对话流里

加载器只是最后一步。真正让 Agent 界面清楚的是围绕它的几件事：

- **一条实时状态行**：整轮只在底部保留一个加载器——加载器贴在正文左边缘，后面是它此刻在做的事（“正在检索代码……”）和这一步的秒数，数字用等宽字体；思考或工作时，每 `2.2s` 有一道柔和的亮带扫过文字；
- **做过的步骤往上打印**：每步结束后，在状态行上方打印一行纯文本——做了什么、用了多久，不配图标；失败标红，编辑显示 `+2 −1`；总耗时只在最后说（“共耗时 13s”）；
- **高度过渡**：打印行用 `300ms` 打开自己的高度把状态行推下去，状态行平滑跟随（`y += (target - y) × (1 - e^(-18 dt))`），不重叠也不跳；
- **并行工具共享状态**：“正在运行 2 个工具”，每步的计时从它开始时算；
- **等待确认**：状态行写“等待批准”，一张卡片从输入框上方升起（`16px`、`320ms`），宽度与输入框一致，用大白话写清楚要做什么——哪里有问题、有哪些步骤，然后是“拒绝”和“批准”；
- **发送变停止**：Agent 工作时发送键变成停止，输入框 placeholder 变成“添加到队列”。

## 7. 颜色、主题与无障碍

- 只用墨色，不按状态换颜色（错误标签除外）；深色模式下用浅墨色，混合色按深色底重新算；
- 尺寸约为标签字号的 `1.5` 倍（`20px` 文字旁 `30px`），方形对齐文字左边缘，再向下微调 `1px` 对准小写字母的视觉中线；
- `prefers-reduced-motion`：形状静止、头部停住，状态切换不做形变，对勾和叉直接出现、不写不抖；
- 状态行用 `role="status"` + `aria-live="polite"` 读出状态名称，画布对屏幕阅读器隐藏。

## 检查清单

- 走一遍每个状态和它们之间的每次切换：都是一次连续的形变，头部不跳，边缘不裁。
- Done 和 Error：加载器先消失，再写标记；叉只抖一次。
- 状态行的数字与它打印出的那一行一致；打印行从不压住状态行；审批卡写的是方案，不是代码。
- 中端手机上多个加载器同时跑仍有 60fps；深色模式、减少动态效果和屏幕阅读器都检查过。

{% folding color:blue Agent 加载动画 Prompt %}

```text
Give my product's AI agent one loader that shows what it is doing. Most agent screens use one spinner for everything, or a different icon for each step, so the reader cannot tell thinking from working from waiting for them. The method: a closed curve drawn whole and faint, with a head running along it; each state changes the curve's parameters, its speed and its spin; a change of state morphs one curve into the next, and Done and Error write a tick or a cross. Diagnose first, and change only what I approve.

Work only on my product, with what it already has. This is a change to my code, not a demo or a redesign:
- Build the loader once, as a shared component, then use it everywhere the agent shows progress.
- Keep how my agent's turn is laid out and how its answer streams. Section 5 is a set of suggestions to report, not to apply.
- Use my components, colours and conventions. Do not add a dependency or an animation library unless I ask. Do not change the copy or the flow of the agent's turn beyond what I approve.
- Every value below comes from a working demo and is a default, not a requirement.

0. Start from what exists
- Find every place the agent shows progress: spinners, "Thinking…" labels, step and tool-call lists, approval prompts, status bars, queued or rate-limited states, and what shows when it finishes or fails.
- Find which states the agent actually reports (stream events, tool-call start and end, approval requests, errors), the framework, the icon and colour tokens, dark mode and reduced motion.
- Report one row per place: where, what shows now, which of the five states it is (section 1), and what is missing or unclear.
- Suggest one family for the whole product (section 4) and say why: Rose for most products; Circle if it must stay plain; a line family for a technical tool; Moon for a solid, quiet mark; Three bodies, Precession or Lorenz for a product about science or data.
- Compare my agent's turn with the suggestions in section 5 and list where it differs, with what each change would bring.
- Ask me which places to change, which family, which suggestions from section 5 to take, and whether to add the tuning panel (section 7), which is only for tuning the motion; change only those.

1. The five states
- Thinking: the model is reasoning before it acts. The family's calm shape at a walking pace.
- Working: tools are running, files are read or written, tests run. A busier shape, faster, often turning.
- Waiting: the agent needs me (approval, an answer, a choice) or is queued. The simplest shape, slow, the guide dimmer.
- Done: the loader fades and a tick is written in its place.
- Error: the same with a cross, which gives one short shake.
- Map my events to these, so the same state always looks the same. A step that fails shows Error, then the agent goes back to Thinking; it is not the end of the turn.

2. Drawing a loader
- A canvas at 2x or 3x density, in a 64-unit square; the drawing stays within radius 26 of the centre (line families reach about 28 with their stroke), so every family sits the same size and nothing is clipped.
- The whole curve as a guide: 2.8 units wide at 16% ink. The head moves at a steady speed by arc length: resample the curve to 240 points evenly spaced along its length.
- The trail, one line drawn as short segments with round caps, from tail (s = 0) to head (s = 1): tone 16% + 84% x s^1.6, width 2.8 + 2.4 x s^1.1 units, so it grows out of the guide into a 5.2-unit head.
- Tones are opaque mixes of the background and the ink, not alpha, so overlapping round ends never darken into beads. Mix them for each surface the loader sits on.
- Per state, speed in units a second, spin in radians a second, trail as a share of the curve, guide strength:
  Thinking 60, 0, 28%, 100%. Working 96, 0.9, 22%, 100%. Waiting 26, 0, 42%, 60%.
  Speed, spin and guide follow a change at rate min(1, dt x 7) a frame (x 16 into Error, x 4 into Done), so the head never jumps.

3. Changing state
- Morph: resample both curves to the same 240 points by arc length and blend them point by point over 520ms, ease-out cubic. Any curve turns into any other this way; never swap one picture for another.
- Done and Error: the loader stops and fades out over 240ms; from 140ms the mark is written stroke by stroke over 420ms, 4.8 units wide, in full ink. Tick: (17, 33) to (27, 43) to (47, 22). Cross: (21, 21) to (43, 43), then (43, 21) to (21, 43). Once written, the cross shakes sideways by 1.6 x sin(2π x 7t) x e^(-7t) units.
- Leaving Done or Error, the mark fades over 160ms and the loader returns over 240ms.

4. The twelve families
In the 64-unit square, centre (32, 32). Shapes are given as Thinking / Working / Waiting.
- Rose, r = 26 cos kθ: k 3 / 5 / 2 (3, 5 and 4 petals).
- Lemniscate of Bernoulli, half-width 25.5: the figure eight / the same, turning / a circle of radius 23.
- Spirograph, a hypotrochoid scaled to radius 26: (R, r, d) = (5, 3, 5) / (7, 4, 6) / (3, 1, 1.2): 5, 7 and 3 lobes.
- Knot, x = s(sin t + 2 sin pt), y = s(cos t - 2 cos pt): p 2, s 8.6 (a trefoil) / p 3, s 8.4 (4 lobes) / a circle.
- Superellipse, |x|^n + |y|^n = 1: n 4 at radius 22 (a rounded square) / n 2/3 at 26 (an astroid) / n 2 at 23 (a circle).
- Ripple, r = 22 + a sin nθ: n 6, a 4 / n 9, a 4.5 / n 3, a 3.
- Circle, radius 23: speed only.
- Moon: only the lit part a terminator cuts from a sphere, over the faint ring of its limb (radius 24); the fill reaches the ring's outer edge. Thinking cycles the phases at 0.5 a second; Working at 0.95 while the light's direction turns at 2.4 rad/s; Waiting breathes between a crescent and a half (phase 0.27 ± 0.1 at 1.7 rad/s). Done and Error hold it; without spin the terminator settles upright.
- Three bodies: three heads a third of a lap apart, trails 8%, on a figure eight 25.5 x 14 (the lemniscate of Gerono) / the eight turning at 1.3 rad/s / the Lagrange ring, a circle of radius 23. Without spin the eight eases back to flat.
- Precession: a Kepler orbit (solve Kepler's equation, so the head is fast near the sun and slow far out), semi-major axis 24.5, centred, with a sun of radius 3 on its focus; trail 12%. Eccentricity 0.45 / 0.58 / 0.25; the orbit turns 0.42 / 1.6 / 0 radians a lap.
- Lorenz: σ 10, β 8/3, ρ 28 (the butterfly) / 99.96 (a looping knot) / 160 (a single loop), easing between them; integrate live, step 0.0045, 230 steps a second at rate 1; start on the attractor at (-6, -8, 25) with 1000 steps run first; draw x against z, fitted to the frame from the last 1000 points; the guide is the last 260, the trail the last 44.
- Harmonograph: two damped pendulums a hair out of tune, x = 14k(sin 2u + 0.8 sin(3u + 1.6)), y = 14k(sin 3.006u + 0.8 sin(2.003u + 3.1)), k = e^(-0.022t), u = t/2; the guide is the last 9 of t, the trail the last 2.6; it winds in, fades and starts again every 110.
- The families on their own clock (Moon, Three bodies, Precession, Lorenz, Harmonograph) run at rate 1 / 1.8 / 0.45, and 0 in Done and Error.

5. Suggestions for the agent's turn
Apply these only where I agree; otherwise put the loader into the turn as it is.
- One live status at the foot of the turn carries the only loader: the loader on the content's left edge, then what the agent is doing now ("Searching the code for …") and the seconds of this step, in tabular figures. While Thinking or Working, a soft brighter band crosses the label every 2.2s.
- Each step, once over, is printed above the status as a plain line in the text column, with no icon: what it did and how long it took, the same figure the status showed; a failure in red; an edit with its lines added and removed (+2 −1) in muted green and red. Show the total only at the end ("Worked for 13s").
- The printed line opens its own height over 300ms, pushing the status down, and the status follows any change of place smoothly (y += (target - y) x (1 - e^(-18 dt))), so nothing ever overlaps or jumps.
- Tools that run side by side share the status ("Running 2 tools"); each step's time counts from when it began.
- Waiting for approval: the status reads "Waiting for approval", and a card rises above the composer (16px, 320ms), the composer's width, with the plan or decision in plain words, not a code snippet: what is wrong, the steps, then Reject and Approve. It leaves over 220ms once answered.
- While the agent works, Send becomes Stop and the field's placeholder becomes "Add to the queue".

6. Colour, theme and accessibility
- The ink alone, no colour per state, except the red of an error label. On dark, the light ink on the dark surface, with the tones mixed for that surface.
- Size: the loader's square about 1.5 times the label's size (30px beside 20px text); its marks sit a little inside the square, so align the square to the text edge and nudge it 1px down to the middle of the lowercase letters.
- Reduced motion: hold the shape still with the head at rest; change states without morphing; show the tick and cross without writing or shaking.
- Screen readers: the status is role="status" with aria-live="polite" and reads the state's label; canvases are hidden.

7. A temporary tuning panel
- Only if I ask for it: a panel in development only, to tune the motion on my own UI. It shows the loader large and at its real size beside a label, a five-way state switch (Thinking, Working, Waiting, Done, Error), the family as a choice, Replay and Reset. One row per value, with a slider, the default marked and the value beside it; a change applies at once.
- Rows and defaults:
  Per state (Thinking / Working / Waiting): Speed 60 / 96 / 26 units a second (10-200), Spin 0 / 0.9 / 0 rad/s (0-3), Trail 28 / 22 / 42% of the curve (5-80), Guide 100 / 100 / 60% (20-100).
  Line: Guide width 2.8 units (1-5), Guide tone 16% (5-40), Head width 5.2 units (2-8), Fade curve 1.6 (0.5-4), Width curve 1.1 (0.5-3).
  Changes: Morph 520ms (100-1500), Fade out 240ms (50-800), Write 420ms (100-1200), Mark width 4.8 units (2-8), Shake 1.6 units (0-4).
  The family's own parameter per state, where it has one: Rose petals k, Ripple waves n, Superellipse n, Lorenz ρ.
- Once I have chosen, write the values into my code as named constants or tokens and remove the panel.

8. How to build it, by platform
These are suggestions; check them against my stack.
- Web (as in the demo): one canvas per loader, all drawn from one animation-frame loop, at devicePixelRatio times any scale on the view, at least 2x; stop loaders that are off screen or settled.
- iOS: a SwiftUI Canvas in a TimelineView. Android: Compose Canvas driven by withFrameNanos. Flutter: a CustomPainter with a Ticker. React Native: react-native-skia.

9. Check
- Step through every state and every change between them: each change is one continuous morph, the head never jumps, nothing is clipped at the edge.
- Done and Error: the loader is gone before the mark is written; the cross shakes once.
- If section 5 was taken, in a real turn: the status's figure matches the line printed after it, printed lines never overlap the status, the approval card names a plan, not code.
- 60 fps with several loaders on a mid-range phone; dark mode, reduced motion and a screen reader checked.
```

{% endfolding %}

## 质感来自可解释的细节

加载动画是最容易被忽略、却每分钟都在被看到的东西。一个转圈图标省事，但它把“思考、工作、等待”三种完全不同的处境说成了同一句话。

而当你用一条曲线去表达它们，用户不需要读文字也能感觉到：它在想、它在做、它在等我。这种“不用解释就懂”的秩序感，正是数学和物理曲线能给产品带来的东西。

原推文：[正文](https://x.com/Kubai087/status/2132639274600222850) · [Prompt](https://x.com/Kubai087/status/2132646228353851419)
