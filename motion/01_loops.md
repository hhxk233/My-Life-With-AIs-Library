# 让头像动起来（循环动图）

![DeepSeek 动图](../examples/loop_deepseek.gif)

拿一张已经画好的头像或表情，让她动四秒，再回到一开始的姿势，这样就能一直循环。

## 怎么用

1. 用能同时指定**第一帧和最后一帧**的视频模型，两帧都放同一张图（我们用的是 grok-imagine-video-1.5，4 秒，480p）。
2. prompt 里写三件事：她做什么小动作、最后回到原来的姿势、哪些东西不许出现。
3. 生成后逐帧看一遍：眼睛颜色、呆毛、头饰、背景有没有多出东西。
4. 转成 12 帧每秒的 GIF。

**踩过的坑**：没写“没有呆毛”，Claude 头顶就长出一根；没写“背景不许多东西”，Qwen 旁边就多了几笔涂鸦。重做过的，下面放的是成功的那版。

## Prompt（原样，英文）

### sticker_gpt_slack

[发出来的样子](https://x.com/hhxk233/status/2135544668859375853)

```text
Hand-drawn sticker. The girl lying on the desk breathes slowly, her shoulders rise and fall, she cracks one eye open, peeks, then lazily closes it again. Then she returns to exactly the starting pose. Seamless loop, locked camera, no zoom, whole head stays inside the frame. Keep the same flat hand-drawn line art, colours, hair ornaments, eye colours and the same background; the surrounding doodles only wiggle slightly. The small signature stays still. No new objects.
```

### sticker_gpt_cry

[发出来的样子](https://x.com/hhxk233/status/2135726618291167382)

```text
Hand-drawn sticker. The girl cries comically, tears stream and wobble, her shoulders shake with little sobs, the ahoge trembles. Then she returns to exactly the starting pose. Seamless loop, locked camera, no zoom, whole head stays inside the frame. Keep the same flat hand-drawn line art, colours, hair ornaments, eye colours and the same background; the surrounding doodles only wiggle slightly. The small signature stays still. No new objects.
```

### doodle_gpt

[发出来的样子](https://x.com/hhxk233/status/2136117191452111183)

```text
Hand-drawn anime avatar of a white dragon girl. Calm half-smile, she closes her eyes slowly, tilts her head and opens them with a slightly warmer smile; the ahoge springs, the long hair and the knot tassel sway softly. Then she returns to exactly the starting pose. Seamless loop, locked camera, no zoom, whole head stays inside the frame. Keep the same flat hand-drawn line art, colours, hair ornaments, eye colours and plain off-white background; the surrounding doodles only wiggle slightly. The small signature stays still. No new objects.
```

### doodle_deepseek

[发出来的样子](https://x.com/hhxk233/status/2136269444515336320)

```text
Hand-drawn anime avatar of a blue whale girl laughing with closed eyes. She bounces happily twice, the fin ears flap, the ahoge springs, the bubbles bob up and down. Her eyes stay happily closed. Then she returns to exactly the starting pose. Seamless loop, locked camera, no zoom, whole head stays inside the frame. Keep the same flat hand-drawn line art, colours, hair ornaments, eye colours and plain off-white background; the surrounding doodles only wiggle slightly. The small signature stays still. No new objects.
```

### doodle_kimi

[发出来的样子](https://x.com/hhxk233/status/2136318521273442588)

```text
Hand-drawn anime avatar of a silver-haired maid girl. Sleepy cool look, she blinks slowly, glances to the side and back, a very small smile; the moon ornament and note charm swing, the ahoge is absent, the hair sways. Then she returns to exactly the starting pose. Seamless loop, locked camera, no zoom, whole head stays inside the frame. Keep the same flat hand-drawn line art, colours, hair ornaments, eye colours and plain off-white background; the surrounding doodles only wiggle slightly. The small signature stays still. No new objects.
```

### doodle_claude

[发出来的样子](https://x.com/hhxk233/status/2136484613031891165)

```text
Hand-drawn anime avatar of an orange-haired girl whose hair is smooth on top, with no antenna and no loose strand on top at any time. She looks a bit absent-minded, blinks twice, tilts her head as if thinking, gives a tiny shy smile; the daisy ornament tassels and the hair ends swing softly. Then she returns to exactly the starting pose. Seamless loop, locked camera, no zoom, whole head stays inside the frame. Keep the same flat hand-drawn line art, colours, hair ornaments and eye colours. The background and its few small doodles stay exactly as in the first frame: no new lines, scribbles, sparkles or objects ever appear. The small signature stays still.
```

### doodle_gemini

[发出来的样子](https://x.com/hhxk233/status/2136847002281353267)

```text
Hand-drawn anime avatar of a purple cat-eared girl with one pink-red eye on the left side and one golden eye on the right side of the picture. Her cat ears twitch, she looks up at the floating star with a small surprised mouth, blinks; the star twinkles. Then she returns to exactly the starting pose. Seamless loop, locked camera, no zoom, whole head stays inside the frame. Keep the same flat hand-drawn line art, colours, hair ornaments, eye colours and plain off-white background; the surrounding doodles only wiggle slightly. The small signature stays still. No new objects.
```

### doodle_seedream

[发出来的样子](https://x.com/hhxk233/status/2136858325883158603)

```text
Hand-drawn anime avatar of a purple-haired girl with a teal ring hair ornament. She laughs, sways her head left and right to a rhythm, blinks once; the side ponytail swings. Then she returns to exactly the starting pose. Seamless loop, locked camera, no zoom, whole head stays inside the frame. Keep the same flat hand-drawn line art, colours, hair ornaments, eye colours and plain off-white background; the surrounding doodles only wiggle slightly. The small signature stays still. No new objects.
```

### doodle_glm

[发出来的样子](https://x.com/hhxk233/status/2137175414175043857)

```text
Hand-drawn anime avatar of a black wolf-eared girl with a sleep mask on her forehead. Drowsy, her head nods down slightly, the wolf ears twitch, she blinks awake with the same faint smile; the bells swing. Then she returns to exactly the starting pose. Seamless loop, locked camera, no zoom, whole head stays inside the frame. Keep the same flat hand-drawn line art, colours, hair ornaments, eye colours and plain off-white background; the surrounding doodles only wiggle slightly. The small signature stays still. No new objects.
```

### doodle_qwen

[发出来的样子](https://x.com/hhxk233/status/2137213163338707362)

```text
Hand-drawn anime avatar of a lavender-haired girl with a tilted hat. Gentle smile, she nods politely, closes her eyes for a moment and opens them; the braid, the hat tassel and the earrings swing softly. Then she returns to exactly the starting pose. Seamless loop, locked camera, no zoom, whole head stays inside the frame. Keep the same flat hand-drawn line art, colours, hair ornaments and eye colours. The background and its few small doodles stay exactly as in the first frame: no new lines, scribbles, sparkles or objects ever appear. The small signature stays still.
```
