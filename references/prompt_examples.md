# Prompt Examples: Before & After Transformations

This file provides concrete before/after examples demonstrating the core principles
from SKILL.md. Use these as reference when helping users transform their prompts.

---

## Example 1: Gaming Scene

**User's intent**: A girl playing mobile games at night

**Before (polluted)**:
```
一个女生晚上在床上打游戏，戴着耳机，表情专注
```
**Problems**:
- "打游戏" → triggers phone screen reflection, dark room, gaming posture stereotypes
- "表情专注" → abstract, AI interprets inconsistently

**After (clean)**:
```
夜晚暖光台灯下，年轻女性侧躺，双手握持手机横屏，
屏幕蓝光映照脸部，佩戴白色入耳式耳机，嘴角微扬
```

---

## Example 2: Astronaut on Moon

**User's intent**: Astronaut looking at Earth from the moon

**Before (compensation trap)**:
```
宇航员背对镜头站在月球上，望向远方的地球
```
**Problems**:
- "背对" + "望向" = physical contradiction → AI compensates with frontal face

**After (clean)**:
```
宇航员背身站立在灰色月球表面，白色太空服上有细小灰尘，
远处悬浮一颗蓝白相间的地球，阳光从地球方向投射，头盔面罩
隐约反射地球的弧线
```

---

## Example 3: Fitness Portrait

**User's intent**: A muscular man showing off abs

**Before (polluted)**:
```
健身房里一个男生展示八块腹肌，很有力量感
```
**Problems**:
- "健身房" → triggers mirrors, equipment, specific gym lighting
- "八块腹肌" → may trigger exaggerated or inconsistent anatomy
- "力量感" → abstract, AI cannot render "feeling"

**After (clean)**:
```
半身照，男性肩宽腰窄，腹部肌肉线条分明，汗珠沿锁骨滑落，
手臂血管微微凸起，背景是虚化的户外阳光，硬朗侧光
```

---

## Example 4: Camera Angle Control

**User's intent**: Dramatic top-down shot of someone working at desk

**Before (vague)**:
```
俯拍一个人在办公桌前工作
```
**Problems**:
- "俯拍" alone insufficient — AI needs specific visible elements
- "工作" → abstract, triggers laptop + coffee stereotypes

**After (clean)**:
```
正上方俯拍视角，深色木质桌面占据大部分画面，双手放在键盘两侧，
手指修长，桌面散落几张手写便签和一杯咖啡，笔记本电脑屏幕微亮，
暖色台灯光晕在桌面扩散
```

---

## Example 5: Nurse Without Hospital

**User's intent**: A person in medical uniform but NOT in hospital

**Before (polluted)**:
```
不要医院背景，一个穿着护士服的女生微笑着
```
**Problems**:
- "护士服" → triggers hospital, medical equipment, sterile environment
- "不要医院" → negation does NOT work, "医院" still pollutes
- "微笑着" → too abstract, AI may ignore

**After (clean)**:
```
年轻女性穿着白色短袖立领制服，胸口佩戴工牌，
站在户外樱花树下，阳光透过花瓣洒落，柔和微笑
```

---

## Example 6: Side Profile Portrait

**User's intent**: Beautiful side face portrait with wind

**Before (compensation risk)**:
```
女生侧脸被风吹拂头发，眼神看向远方
```
**Problems**:
- "侧脸" + "眼神看向" → AI may compensate by turning face forward (eyes must be visible)
- "被风吹拂" → abstract action description

**After (clean)**:
```
90度侧脸特写，女性鼻梁挺直，睫毛纤长，发丝向左后方飘扬，
嘴唇微张，颈部线条流畅，背景是模糊的蓝色天空和白云
```

---

## Prompt Template: Universal Structure

```
[镜头描述] + [人物视觉描述] + [环境/背景] + [光影/氛围] + [风格/质感]
```

### Fill-in-the-blank Template

```
[距离: 特写/中景/全身] [角度: 平视/俯拍/仰拍]，
[主体: 年龄/性别/穿着/姿态的纯视觉描述]，
[环境: 具体场景/背景元素的视觉描述]，
[光影: 光源方向/色温/阴影],
[风格: 摄影/绘画/插画/胶片/赛博朋克/etc.]
```

**Example**:
```
中景平视，20岁男性穿深蓝色卫衣靠在砖墙上，双手插兜，
背景是傍晚的城市街道，橙色路灯从左侧照射形成长阴影，
街头摄影风格，胶片颗粒感
```
