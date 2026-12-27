# 绚丽棱镜（prism_colors）

![绚丽棱镜 · DeepSeek](../examples/prism_colors_deepseek.jpg)

第一次发出：2026-12-24　·　例图：DeepSeek　·　[X 原帖](https://x.com/hhxk233/status/2136854551336538126)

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
- Black ground. The whole frame is filled with large flat geometric shards: triangles,
  parallelograms and long ribbon strips, like broken stained glass. Their fills are
  saturated magenta, violet, gold and a little cyan, with white-hot highlights and a
  rough dry-brush texture inside each shard.
- Two or three hard white light shafts cross the frame diagonally from the top.
- One large object built from the same glass (here a tilted hollow cube) that the
  character sits on. It takes up the lower half.
- The character is drawn in clean anime line with cel shading, and the shard colours
  spill across her hair and clothes as hard-edged patches.
- Camera low and tilted, looking up; her legs and boots come toward the viewer and
  her head is near the top.
- Fine gold arcs (thin circular lines) and one or two ribbon bows with small stars.
Do not take: the reference character (cat ears, tail, heterochromia) except on
gemini, whose own design happens to have them.

Per-AI design (the glass object, the pose, and the dominant shard colour all change):
  gpt       seated on a tilted glass ring, one hand on its rim; white-violet shards
  claude    standing inside a tall glass prism column, palm on the wall; amber-gold
  grok      crouched on a floating slab, leaning forward; red-black with gold
  gemini    seated on the hollow cube (closest to the ref); violet-magenta
  deepseek  lying back along a glass arc, one arm over the edge; blue-cyan
  seedream  sitting on a stack of floating panes, kicking her feet; violet-teal,
            plush beside her
  kimi      kneeling on a glass disc seen from above (the one high-angle shot);
            silver-indigo
  glm       curled in a glass hexagon frame, half asleep; deep purple
  qwen      stepping down a stair of shards toward the viewer; blue-magenta
Clothing: her own outfit made party-like with one big bow; skirts to mid-thigh with
shorts or tights, nothing shown under a skirt from the low camera.

Text on image: none.

The ONLY selected design in this call is DEEPSEEK: Blue-cyan: recline along an open glass arc, one arm over the edge, seen from lower right, stagger blue shards in successive crescents.  This role-specific direction takes precedence over older pose wording.
```
