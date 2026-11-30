# 《饥饿》Clip 6 分镜板｜本次真实操作记录

操作日期：2026-12-01。此记录区分课程 P68 的原始视频提示词、本次按 P69 模板生成的分镜图提示词，以及每次实际出图结果。原视频提示词全程保持不变。

## 步骤 1｜取出课程 Clip 6 原始视频提示词

原文文件：[`U06_Clip6_15秒6镜_课程原始提示词.md`](U06_Clip6_15秒6镜_课程原始提示词.md)。它是课程 P68 的 15 秒 U06 提示词原文，6 镜、镜次 S16–S21；原文保持不改。镜头顺序为：追上；抓衣领；踹膝弯并拧腕；肘撞并绊倒；身旁压制、第一拳和接住第二拳；贴脸后科尔松手。第 4、5 镜的余量仍画在各自一格里，不增加镜号。

实际输入：把 P68 完整可复制词放进本页第一步模板，画幅填 16:9，参考填“无”。提交文本保存于 [`U06_Clip6_分镜板提示词生成_实际输入.txt`](U06_Clip6_分镜板提示词生成_实际输入.txt)。

## 步骤 2｜得到分镜图生图提示词

按 P69 的第一步模板，实际输出是一条 16:9、3 列 × 2 行的六格黑白线稿提示词。它按左到右、从上到下排列 1–6；第 4、5 格的小分格留在原格内；不用角色参考图。完整实际输出见 P71，也可下载 [`U06_Clip6_分镜板_第一次出图提示词.txt`](U06_Clip6_分镜板_第一次出图提示词.txt)。第一次出图时原样提交这条提示词，没有改动视频提示词。

## 步骤 3｜第一次实际生成

操作：将步骤 2 的整段提示词提交给 Codex 内置图像生成工具；无参考图；提示词指定横版 16:9、六格黑白线稿。

实际结果：[`U06_storyboard_v1.png`](../images/generated/U06_storyboard_v1.png)，1672 × 941 像素。

检查：六格和编号顺序正确；第 4 格保留倒地小分格；第 5 格出现骑跨姿势，和镜头意图不符；第 1 格没有明确显示科尔刚停下并开始转身。第一版不通过这两项。

## 步骤 4｜第一次定点修改并再次生成

只针对第一版的两个问题补充约束，其他动作顺序不变：第 1 格让科尔双脚落地并开始回转；第 5 格要求两人并排、不得骑跨。以下为本次实际使用的第二版修订提示词：

~~~text
Use case: illustration-story
Asset type: revised six-panel teaching storyboard for the actual U06 Clip 6 workflow
Primary request: Keep the original storyboard unchanged except for the two corrections below. Clean black line art on white paper, minimal line weight, no shading, no photorealism, no cinematic lighting. Blank oval heads with absolutely no facial features. Simple unisex body outlines, ponytail only on the woman. Non-graphic classroom staging diagram, no injuries or blood.
Composition: One landscape 16:9 image, exactly six numbered panels in a 3-column by 2-row grid, reading left-to-right then top-to-bottom. Even gutters. Only numbers 1–6. No subtitles, speech, labels, paragraphs, watermark, or extra inset numbers. Panels 4 and 5 may each contain one small inset inside that panel, but the whole image still has exactly six numbered panels.
Subjects: two adults in simple hoodie and jacket silhouettes, a woman with ponytail and a man, on a sparse grassy slope.
Panel 1 correction: The man is visibly stopped on the slope with both feet planted. His shoulders and head have just begun turning back toward the woman; show a clear partial turn, not a walking-away pose. The woman is down on one knee, pushing herself up to pursue him.
Panel 2: side view; she grips his collar and pushes; he steps back half a step with both arms lowered.
Panel 3: she kicks toward his knee but misses; he holds her right wrist and turns it outward; her torso rotates and left shoulder drops; wrist contact is clear.
Panel 4: main image shows her left elbow contacting his right ribs, his torso folds in, small non-injury impact mark. Inset inside panel 4 shows both already falling together, angled down toward the ground, feet tangled, grass flattening.
Panel 5 correction: Show a clearly side-by-side ground pin, not a mount. The man lies on his back. The woman kneels on the ground beside his left side, with both knees visibly on the grass beside his torso; her hips stay alongside his waist, never over him. Their bodies must be visibly separate and non-straddling. Main image: she presses his upper chest/shoulder with one hand while her other fist makes a small first contact near his left cheek, no injury. Inset inside panel 5: he catches her second incoming fist and turns her wrist back; grass stems bend under their shoulders. No straddling, no sitting on him, no overlapping pelvises.
Panel 6: tight two-shot with both still lying on the ground. The man remains flat on his back. The woman kneels beside his left shoulder, both knees on the grass outside his silhouette, not across his waist. He has just released her wrist. Her fist is held in the air and visibly separated from his face; her other hand rests lightly on his chest and trembles. He does not sit up or stand.
The woman's motion is urgent and messy; the man's is small and controlled. Preserve the same slope and clothing silhouettes across all panels. No blood, fractures, facial features, or extra figures.
~~~

实际结果：[`U06_storyboard_v2.png`](../images/generated/U06_storyboard_v2.png)，1672 × 941 像素。

检查：第 1 格停步更清楚；第 5、6 格仍出现腿部跨过躯干的读法。因此不把第二版当作通过结果。

## 步骤 5｜进一步明确空间位置并第三次生成

把“并排”改成可画出的左右空间关系：科尔的身体横向躺在画面下方，伯蒂的膝盖和髋部都在科尔身体轮廓左侧；第 6 格仍保持同侧跪姿。以下为本次实际使用的第三版提示词：

~~~text
Use case: illustration-story
Asset type: final revision of a six-panel teaching storyboard
Primary request: Make a clean black-and-white line-art storyboard, not a photo. Exactly six numbered frames in a 3-column by 2-row grid, landscape 16:9, numbers 1–6 only. Blank oval heads with no faces. Two adults in simple hoodie/jacket outlines; woman has ponytail. White background, black contour lines, minimal grass marks, no captions, no speech, no watermark, no extra people. Non-graphic classroom fight choreography diagram; no blood or injury.
Keep the six U06 events in this order:
1. On a grassy slope, the woman is on one knee pushing up. The man above her has stopped with both feet planted and is just beginning to turn toward her.
2. Side view: she grabs his collar and pushes him back half a step; both his arms remain down.
3. She kicks toward his knee but misses; he holds and turns her right wrist; show the wrist contact.
4. Her left elbow touches his right ribs and he folds inward. A small inset within this same frame shows both bodies already falling diagonally toward the grass with feet tangled.
5. CRITICAL SPATIAL BLOCKING: draw a side-by-side pin, not a mount. The man lies flat on his back with his full body running horizontally across the bottom of the frame. The woman is entirely beside the man's LEFT shoulder, outside his body outline, kneeling on the grass. Both of her knees are visibly on the ground to the LEFT of his torso. Her hips are to the left of his hips. Their pelvises do not overlap. Her body must not be on top of his body. Only her hands touch his shoulder/chest and his incoming fist. Main frame shows her leaning from beside him, making one controlled first contact at his left cheek. A small inset inside frame 5 shows him catching her second fist and turning her wrist. Clear white gap between their legs; no straddling, no riding, no sitting on his abdomen.
6. Tight side view, both still on the ground. The man remains flat on his back. The woman kneels beside his LEFT shoulder, both knees on the grass outside his silhouette, not across his waist. He has just released her wrist. Her fist is held in the air and visibly separated from his face; her other hand rests lightly on his chest and trembles. He does not sit up or stand.
The woman's motion is urgent and messy; the man's is small and controlled. Preserve the slope and costumes consistently. No extra numbered panels or labels.
~~~

实际结果：[`U06_storyboard_v3.png`](../images/generated/U06_storyboard_v3.png)，1672 × 941 像素。

检查结果：第 5、6 格已读成同侧跪地，没有骑跨；第 1 格科尔停步可见，但转身方向偏弱，因此仍需优化生图提示词。

## 步骤 6｜只强化第 1 格转身并第四次生成

保持 P68 视频提示词和六镜顺序不变，只把第 1 格视角与动作写得更可见：三分之四侧面、双脚落地、头肩回转，并加一个肩旁转向箭头。其他格仍沿用已校正的空间关系。

实际结果：[`U06_storyboard_v4.png`](../images/generated/U06_storyboard_v4.png)，1672 × 941 像素。检查通过：六格与顺序正确；第 1 格箭头让“停步后刚回头”可读；第 4 格倒地小分格、第 5 格同侧压制与接拳小分格、第 6 格松手停拳且仍在地上均可辨认。它是供课堂讨论的动作顺序草图；进入视频生成前仍应由导演按镜头意图复核。

第四次实际提示词：

~~~text
Use case: illustration-story
Asset type: fourth actual iteration of the U06 Clip 6 storyboard, correcting only the unclear turn in panel 1 while retaining all six required events
Primary request: A clean black-and-white storyboard line drawing on white paper. Exactly six numbered panels, three columns by two rows, landscape 16:9, left-to-right then top-to-bottom, even gutters, only numbers 1–6. Blank oval heads with no faces. Two adults: woman in simple hoodie with ponytail, man in simple jacket. Minimal black lines, sparse grassy slope. No text, captions, speech, labels, watermark, extra people, blood, injury, or shading.
Panel 1 must clearly show the man beginning to turn toward the woman: use a three-quarter side view. The man is on the upper slope with BOTH feet planted and torso still mostly facing uphill, but his head and one shoulder visibly rotate back toward the woman; add a simple curved arrow beside his shoulder to make the partial turn unmistakable. He is stopped, not walking away. The woman is down on one knee in the foreground, pushing herself up to chase him.
Panel 2: side view. She grips his collar and pushes; he steps back half a step, both arms down.
Panel 3: she kicks toward his knee but misses; he holds and turns her right wrist; her torso rotates and left shoulder drops; wrist contact visible.
Panel 4: her left elbow contacts his right ribs; he folds inward. A small inset inside this panel alone shows both already falling diagonally to the grass, feet tangled.
Panel 5: side-by-side ground pin, not a mount. The man lies flat horizontally across the lower frame. The woman kneels completely beside his LEFT shoulder and side, outside his body outline; both knees and hips stay on the ground to the LEFT of his torso; their pelvises and legs do not overlap. She presses his upper chest/shoulder and makes the first contact near his left cheek. One small inset in panel 5 shows him catching her second fist and turning her wrist.
Panel 6: both remain on the ground. The man lies flat. The woman kneels beside his LEFT shoulder, both knees outside his body outline, not across his waist. He has released her wrist; her fist is stopped in the air, separate from his face; her other hand rests on his chest and trembles. He does not sit up or stand.
The woman is urgent and messy; the man is controlled. Preserve these panel actions, composition, and non-graphic line-art style. No extra numbered panels or inset numbers.
~~~

## Seedance 官方文档对接

本分镜板用于规划或作为普通参考图，不直接等同于严格首帧/尾帧。火山方舟 Seedance 2.5 文档区分 `reference_image` 与 `first_frame` / `last_frame`；首帧/首尾帧任务要求 `ratio=adaptive`。这轮只完成分镜板生成，没有把分镜板提交成视频首尾帧。P68 的视频提示词没有被改写；所有返工只改了分镜图生图提示词。

来源：[火山方舟 Seedance 2.5 官方文档](https://docs.volcengine.com/docs/ark/seedance-2-5?lang=zh)。
