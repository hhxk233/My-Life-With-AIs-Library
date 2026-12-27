# 窗上画画（frosted_window_doodles）

![窗上画画 · DeepSeek](../examples/frosted_window_doodles_deepseek.jpg)

第一次发出：2026-12-17　·　例图：DeepSeek　·　[X 原帖](https://x.com/hhxk233/status/2136109641679708409)

## 怎么用

1. 参考图 1：你要画的角色的设定图或立绘。
2. 参考图 2：上面这张例图，只当画风和构图参考。
3. 复制下面的 prompt，把 `deepseek` 换成你的角色，有需要的话把动作、表情、道具换成她的。

prompt 里说的“灵感图”和“样张”（inspiration / approved sample）都用例图代替，角色设定图用你自己的。九个角色的设计是一起写的，看你要画的那一个就行。

## Prompt（原样，英文；只删掉了内部审图备注）

```text
ONE finished image, portrait 3:4. Draw only the specified role (additional expressions or ghosts only when specified). Adult character when visible, tasteful outfit, physically readable pose and hands. Add one small semitransparent @hhxk233 watermark, bottom right, with no backing or outline. 

Create a fresh illustration of DEEPSEEK. The first 1 image(s), the inspiration reference(s), govern the PICTURE: rendering, line, shading, palette, camera, framing, layout and lettering. The penultimate attachment, the canonical design, governs IDENTITY only: hair, eyes, ears or horns or tail, accessories. Do not carry over the canonical design's rendering style. The final attachment is the approved sample, which controls matching drawing treatment; preserve the series format but follow the requested new composition and pose.

Picture to match (ref 1):
- We look IN through a window pane that fills the frame. Dark wood frame visible at
  the left, right and bottom; a line of snow lies on the outer sill at the bottom.
- The glass is fogged pale grey-white, with fern-like frost crystals growing in from
  the corners and fine water beads.
- On the fog, a doodle has been wiped with a fingertip: the wiped line is DARKER and
  clearer than the fog (we see through it), with wet edges and two or three drips
  running down from it. Her fingertip still touches the end of the line.
- Behind the glass, slightly softened by the fog: the character from the chest up in
  flannel pajamas, head tilted, gentle closed-mouth smile, the other hand in a loose
  fist at her chest. Soft warm indoor light, rounded cute proportions.
- Inside on the sill in front of her: two or three small potted plants.
- Behind her: a white lace curtain.
Do not take: the reference character (black bob, horse ears, green ribbon, smiley
hairclip).

Per-AI design: each AI wipes a different doodle, wears different pajamas, and has
different things on the sill.
  gpt       doodle: a spiral star      pajamas: white with lavender piping; candles
  claude    doodle: a little sun       pajamas: cream and orange stripe; a mug of tea
  grok      doodle: a grinning bat     pajamas: black with gold stars; a cactus
  gemini    doodle: a cat face         pajamas: purple gingham; a sleeping cat toy
  deepseek  doodle: a whale spouting   pajamas: blue wave print; a bowl of rice
  seedream  doodle: a flower and a heart  pajamas: mint and violet; her plush sits on
            the sill looking out
  kimi      doodle: a crescent moon    pajamas: navy with moons; a small lamp
  glm       doodle: "Zzz"              pajamas: plum with a sleep mask on her head; pillow
  qwen      doodle: a snowman          pajamas: pale blue with snowflakes; hot cocoa
Pose inside the format: pointing at the finished doodle; still drawing; breathing on
the glass with her mouth in an "o"; both palms flat on the pane; cheek pressed to the
glass; peeking over the sill with only eyes showing; waving through the wiped patch.
No two the same.

Text on image: none, except glm's "Zzz", which is finger-wiped like the others.

The ONLY selected design in this call is DEEPSEEK: Whale spouting on the left side at her eye level; she turns sideways with a bowl of rice at chest height, pointing at the whale's spout with two chopsticks held safely behind glass. Blue wave-print flannel, hanging ivy visible inside.  This role-specific direction takes precedence over older pose wording.
```
