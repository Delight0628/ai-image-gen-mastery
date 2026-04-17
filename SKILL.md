---
name: ai-image-gen-mastery
description: >
  AI image generation prompt mastery skill. This skill should be used when the user
  wants to generate AI images (文生图, text-to-image, AI生图, AI绘图), improve AI
  image prompt quality, fix AI image generation issues (抽卡, 出图失败, 不如意),
  reduce randomness in AI image generation, or understand AI image generation
  underlying logic. Covers prompt pollution avoidance, AI visual compensation
  mechanism, camera angle control via compensation, and the universal "visual-only"
  prompt principle. Also relevant when users ask about AI生图技巧, 提示词优化,
  AI绘画教程, 生图底层逻辑, Midjourney提示词, Stable Diffusion提示词, DALL-E提示词.
---

# AI Image Generation Mastery

## Overview

This skill encapsulates the core principles of AI image generation underlying logic,
derived from practical experience with models like Midjourney, Stable Diffusion, DALL-E,
and domestic Chinese AI image generators (通义万相, 文心一格, 可灵等).

**Core philosophy**: AI image generators do not understand the world — they recognize
visual patterns. Effective prompting means describing **what the camera sees**, not
**what the story is about**.

## Trigger Conditions

Load this skill when the user:
- Asks to generate or improve AI images (生图, 绘图, AI画图)
- Complains about AI image quality or randomness (抽卡, 出图不满意, 不听使唤)
- Wants to understand AI image generation logic
- Asks for prompt optimization tips
- Uses keywords: 文生图, AI生图, 提示词, prompt, 生图技巧, 绘画, Midjourney, SD, DALL-E

## Core Principle: The Universal Rule

```
只描述视觉，不描述逻辑
只写看得见，不写想得到
(Only describe what is visible, never describe logic or intent)
```

AI models parse prompts as **bag-of-words visual features**, not as semantic stories.
Every word triggers visual pattern matching. Abstract concepts and logical relationships
get misinterpreted or ignored.

---

## Principle 1: Prompt Pollution (关键词联想陷阱)

### Mechanism

AI models associate each keyword with a complete set of stereotypical visual elements.
Adding a concept word activates the entire stereotype cluster, regardless of negation.

**Negation words do NOT work**: "不要医院背景" still triggers hospital elements because
the word "医院" is the pollution source.

### Common Pollution Examples

| Pollution Word | Unwanted Stereotypes Activated |
|----------------|-------------------------------|
| 游戏 (gaming) | Phone screen reflection, controller, dark room |
| 护士帽 (nurse cap) | Full nurse uniform + hospital background |
| 厨师 (chef) | White hat, kitchen, cooking utensils |
| 健身房 (gym) | Mirrors, equipment, specific lighting |
| 考试 (exam) | Desk, paper, classroom, stress expression |
| 婚礼 (wedding) | White dress, church, flowers, guests |

### Solution: Replace Pollution Words with Pure Visual Descriptions

| Instead of | Use Pure Visual Description |
|-----------|---------------------------|
| 打游戏 (playing games) | 双手横向握手机，屏幕光照亮脸部 |
| 修图 (editing photos) | 男生侧身面向27寸显示器，手指触控屏幕 |
| 八块腹肌 (8-pack abs) | 肩宽腰窄，腹部肌肉线条分明 |
| 护士 (nurse) | 白色短袖制服，胸口佩戴工牌 |
| 健身 (working out) | 汗水沿锁骨流下，手持哑铃，肌肉充血 |

### Rule
**Identify the pollution source word, replace it with a pure visual description of what
the final image should look like.**

---

## Principle 2: AI Visual Compensation Mechanism (视觉代偿)

### Mechanism

AI models lack a complete world model. They can render concrete visual elements but
cannot understand abstract spatial relationships or physical impossibilities. When
prompted with logically contradictory or abstract descriptions, AI "compensates" by
rendering what it knows best — typically a frontal face.

### How Compensation Manifests

- "背对镜头 + 望向地球" → AI draws a **frontal face** (because it cannot render
  "looking at something while facing away")
- "低头沉思" → AI renders a standard portrait pose
- "奔跑的背影" → May add a turned head or frontal elements

### The Root Cause

AI models process visual elements independently. "背对" (facing away) and "望向" (looking at)
are contradictory physical states that AI resolves by defaulting to the most common
pattern: frontal face with eyes visible.

### Solution: Describe Only What Is Visible in Frame

**Wrong**: 宇航员背对镜头望向地球
- Contains contradictory instructions (背对 + 望向)
- "望向" is abstract — AI cannot execute this physically

**Right**: 宇航员背身站在月球表面，远方悬浮一颗蓝色地球
- Every element is visually concrete and physically consistent
- No contradictory instructions
- AI can render each element independently

### Rule
**Audit every word in the prompt: "Can a camera capture this?" If not, rephrase as
a concrete visual description.**

---

## Principle 3: Camera Control via Compensation (镜头控制)

Since AI always tends to compensate toward frontal faces and medium shots, skilled
prompters can **harness** this tendency to control camera angles by describing specific
visible body parts.

### Camera Distance Control

| Desired Shot | Prompt Strategy | Example Keywords |
|-------------|----------------|------------------|
| **Wide shot (远景)** | Describe full body + environment | 全身, 站立姿态, 背景 |
| **Medium shot (中景)** | Describe torso + partial background | 上半身, 胸部, 手臂 |
| **Close-up (特写)** | Describe facial features in detail | 五官, 瞳孔, 嘴唇纹理 |
| **Extreme close-up (大特写)** | Describe micro details | 睫毛, 皮肤毛孔, 水珠 |

### Camera Angle Control

| Desired Angle | Prompt Strategy | Describe These Visible Parts |
|--------------|----------------|------------------------------|
| **Top-down (俯拍)** | Describe top-of-head and shoulders | 头顶, 发旋, 肩膀弧线 |
| **Low angle (仰拍)** | Describe from below upward | 下巴线条, 颈部, 胸口 |
| **Over-shoulder (过肩)** | Describe shoulder + background | 一侧肩膀, 耳廓, 远景 |
| **Side profile (侧脸)** | Describe one side of face | 鼻梁侧影, 单侧颧骨, 下颌线 |

### Advanced: Harnessing Compensation for Artistic Effect

To force AI into a specific unusual angle, **over-describe** the visible elements at
that angle. AI's compensation mechanism will naturally favor rendering what has more
descriptive detail.

Example — forcing a dramatic low angle:
```
低视角仰拍，从下方拍摄。清晰可见下颌骨的锐利线条，颈部肌肉紧绷，
胸口锁骨突出，背景是高耸的玻璃幕墙反射夕阳。画面呈现强烈的压迫感与力量感。
```

---

## Prompt Construction Workflow

When the user provides a desired image concept, follow this workflow:

### Step 1: Extract the Visual Core
Identify what the user **actually wants to see** in the final image, stripping away
abstract concepts and story elements.

### Step 2: Audit for Pollution Words
Scan the concept for any word that triggers stereotype clusters. Replace each with
pure visual descriptions.

### Step 3: Eliminate Abstract/Logical Descriptions
Remove any phrase that describes intent, emotion, or physical impossibility. Replace
with concrete visual equivalents.

### Step 4: Apply Camera Control
Based on the desired composition, add specific body-part descriptions that guide AI
toward the correct camera angle and distance.

### Step 5: Assemble the Final Prompt
Construct the prompt following this structure:

```
[Camera/Distance] + [Subject Visual Description] + [Environment/Background] + [Lighting/Atmosphere] + [Style Reference]
```

Example assembly:
```
特写镜头，一位年轻女性侧脸，鼻梁侧影柔和，单侧睫毛纤长，
阳光从侧面照射形成金色轮廓光，背景是虚化的薰衣草花田，
胶片质感，暖色调，柔焦效果
```

---

## Quick Reference: Common Fixes

| Problem | Root Cause | Fix |
|---------|-----------|-----|
| Wrong background | Pollution word | Replace concept word with visual description |
| Character faces wrong direction | Visual compensation | Remove contradictory spatial instructions |
| Too much detail/clutter | Over-description | Focus on focal point, simplify background |
        | Abstract prompt | Convert all abstract terms to concrete visuals |
| Inconsistent style | Mixed style references | Use one consistent style descriptor throughout |
| Unwanted objects | Keyword association | Remove the associated word, describe desired state |

---

## Extended Resources

For detailed examples and advanced techniques, refer to:
- `references/prompt_examples.md` — Before/after prompt transformation examples
- `references/pollution_word_dict.md` — Comprehensive pollution word replacement dictionary
