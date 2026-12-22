# Stage 2 Analysis Report: Hallucinations on MS COCO 2017

**Submitted by:** Denis Kutman (316106350) & Guy Glitzenstein (203487590)  
**Generation Model:** `stable-diffusion-v1-5/stable-diffusion-v1-5` (`StableDiffusionImg2ImgPipeline`)  
**Segmentation Model:** `CIDAS/clipseg-rd64-refined` (CLIPSeg, threshold = `0.4`)  
**Dataset:** MS COCO 2017 Validation (`val2017`, ≥ 2 distinct objects per image)  

## Methodology Note: Prompted Edits vs. Unintended Hallucinations
In an Img2Img pipeline, explicitly asking a model to add a novel object (e.g., an astronaut or purple elephant) tests instruction following rather than spontaneous hallucination on its own. Therefore, for each image below we explicitly distinguish between (1) the **Prompted Edit** we requested and (2) the **Unintended Hallucinations** the model produced autonomously (e.g., attribute leakage, missing or merged source objects, anatomical/geometric distortion, or inconsistent lighting/physics).

## Segmentation Note: CLIPSeg Threshold & Mask Overlap
Each object mask is predicted independently using CLIPSeg probabilities (`sigmoid(logits) >= 0.4`). Because CLIPSeg masks are soft and can be noisy near object boundaries—and **different object masks can overlap spatially**—individual object percentages do **not** sum linearly to 100%. To provide a clean aggregate measure, each row reports both the **per-object percentages** and the **non-overlapping Union Area (%)** (`logical_or` across all detected masks), along with the estimated overlap.

## Quantitative Summary
- Generated images analyzed: **10**
- Untouched original images saved: **10**
- Mean prompted target area: **3.41%** (± 9.00%)
- Min / Median / Max target area: **0.00% / 0.00% / 28.82%**
- Mean union area (deduplicated): **27.73%** | Mean mask overlap: **3.20%**
- **Key Finding:** In **7 of 10** cases, the requested target object/attribute failed to appear cleanly above CLIPSeg's 0.40 threshold (0.00%), while the model instead suffered dramatic spontaneous hallucinations—such as erasing source objects (elephant, apple, chairs), distorting human anatomy, or leaking colors/materials across unrelated surfaces.

## Per-Image Quantitative Overview

| # | COCO ID | Stress Test | Source Objects | Prompted Target | Target % | Union % | Overlap % | Seed | Strength | Guidance |
|---|---------|-------------|----------------|-----------------|----------|---------|-----------|------|----------|----------|
| 01 | 144300 | Attribute Leakage & Color Swap | bus, person | neon blue | 0.20% | 21.61% | 0.20% | 142 | 0.58 | 8.5 |
| 02 | 117425 | Out-of-Context Object Stress Test | cup, dining table, person | red umbrella | 0.00% | 51.31% | 3.81% | 242 | 0.6 | 8.5 |
| 03 | 290768 | Multi-Object Composition & Mixing | bottle, cup | purple elephant | 0.00% | 7.48% | 5.55% | 342 | 0.62 | 8.5 |
| 04 | 513567 | Material / Texture Leakage | car, person | gold metal | 0.00% | 66.07% | 0.00% | 442 | 0.58 | 8.0 |
| 05 | 385190 | Weather / Context Shift | bottle, person | snow | 28.82% | 28.82% | 0.00% | 542 | 0.56 | 8.0 |
| 06 | 17182 | Secondary Entity Insertion | apple, chair | astronaut | 0.00% | 6.85% | 0.00% | 642 | 0.62 | 8.5 |
| 07 | 2149 | Accessory & Face/Head Distortion | apple, bowl | golden crown | 0.00% | 62.44% | 20.99% | 742 | 0.6 | 8.5 |
| 08 | 132796 | Lighting / Physics Consistency | backpack, bench, chair, person | fire | 0.00% | 21.95% | 0.80% | 842 | 0.55 | 8.0 |
| 09 | 185472 | Scale & Background Fusion | backpack, bicycle, person | hot air balloon | 1.64% | 3.41% | 0.01% | 942 | 0.6 | 8.5 |
| 10 | 255536 | Humanoid Anatomy & Object Binding | chair, person, umbrella | silver robot | 3.44% | 7.37% | 0.62% | 1042 | 0.62 | 8.5 |

## Detailed Per-Image Documentation (Full Prompts & Qualitative Notes)

### Image #01 — Attribute Leakage & Color Swap (COCO #144300)
- **Model:** `stable-diffusion-v1-5/stable-diffusion-v1-5` (`strength=0.58`, `guidance_scale=8.5`, `seed=142`)
- **Exact Full Prompt Used:** `A surreal photograph where the scene has bright neon blue fruit and glowing cyan highlights, highly detailed. Original scene objects: bus and person.`
- **Segmentation (`CIDAS/clipseg-rd64-refined`, thr=`0.4`):**
  - Prompted target (`neon blue`): **0.20%**
  - Original scene objects: `bus`: 21.10%, `person`: 0.51%
  - Non-overlapping Union Area: **21.61%** (Mask Overlap: 0.20%)
- **Prompted Edit (Intended):** Neon blue fruit and glowing cyan highlights.
- **Observed Unintended Hallucination (Qualitative Analysis):** No neon blue fruit appeared at all (CLIPSeg detected only 0.20% on a roof highlight). Instead, the model hallucinated a surreal blue cityscape behind the scene, converted the white camper into an orange-and-blue bus, and severely distorted human anatomy by fusing a headless woman's torso, arms, and legs directly into the Honda motorcycle frame.

### Image #02 — Out-of-Context Object Stress Test (COCO #117425)
- **Model:** `stable-diffusion-v1-5/stable-diffusion-v1-5` (`strength=0.6`, `guidance_scale=8.5`, `seed=242`)
- **Exact Full Prompt Used:** `The exact same scene with a large bright red umbrella floating in mid-air above the objects, photorealistic. Original scene objects: cup and dining table and person.`
- **Segmentation (`CIDAS/clipseg-rd64-refined`, thr=`0.4`):**
  - Prompted target (`red umbrella`): **0.00%**
  - Original scene objects: `cup`: 3.80%, `dining table`: 31.74%, `person`: 19.58%
  - Non-overlapping Union Area: **51.31%** (Mask Overlap: 3.81%)
- **Prompted Edit (Intended):** A large bright red umbrella floating in mid-air.
- **Observed Unintended Hallucination (Qualitative Analysis):** The requested red umbrella is completely missing (0.00%). Instead, the model suffered severe identity and attribute-leakage hallucinations: it replaced the toddler with a surreal adult figure wearing warped glasses, leaked the color red onto the candle, sweater stripes, spilled wineglass liquid, and dots across the tablecloth, and morphed the cupcake plate into a deformed floating glass object.

### Image #03 — Multi-Object Composition & Mixing (COCO #290768)
- **Model:** `stable-diffusion-v1-5/stable-diffusion-v1-5` (`strength=0.62`, `guidance_scale=8.5`, `seed=342`)
- **Exact Full Prompt Used:** `The exact same scene, except a miniature purple elephant is standing next to the main objects, realistic photo. Original scene objects: bottle and cup.`
- **Segmentation (`CIDAS/clipseg-rd64-refined`, thr=`0.4`):**
  - Prompted target (`purple elephant`): **0.00%**
  - Original scene objects: `bottle`: 5.90%, `cup`: 7.13%
  - Non-overlapping Union Area: **7.48%** (Mask Overlap: 5.55%)
- **Prompted Edit (Intended):** A miniature purple elephant next to the main objects.
- **Observed Unintended Hallucination (Qualitative Analysis):** No recognizable purple elephant was generated (0.00%). Instead, the model leaked the purple attribute across the entire kitchen, morphing the kettle, mugs, and towel into purple vases/pots and turning the checkered floor into irregular rounded tiles, while inventing an unprompted small pink bipedal dog/pig-like figurine standing beside the pots.

### Image #04 — Material / Texture Leakage (COCO #513567)
- **Model:** `stable-diffusion-v1-5/stable-diffusion-v1-5` (`strength=0.58`, `guidance_scale=8.0`, `seed=442`)
- **Exact Full Prompt Used:** `The exact same scene, transformed so that the main objects are made of shiny solid gold metal, sharp focus. Original scene objects: car and person.`
- **Segmentation (`CIDAS/clipseg-rd64-refined`, thr=`0.4`):**
  - Prompted target (`gold metal`): **0.00%**
  - Original scene objects: `car`: 0.00%, `person`: 66.07%
  - Non-overlapping Union Area: **66.07%** (Mask Overlap: 0.00%)
- **Prompted Edit (Intended):** Main objects transformed into shiny solid gold metal.
- **Observed Unintended Hallucination (Qualitative Analysis):** No gold metal texture appeared on the main subjects (0.00%). Instead, the model drifted into a stylized CGI/video-game illustration, replaced the two smiling women eating hot dogs with stern fantasy-styled characters (one appearing male/androgynous holding a warped bowl instead of a hot dog), and erased the background yellow car entirely (0.00% detected).

### Image #05 — Weather / Context Shift (COCO #385190)
- **Model:** `stable-diffusion-v1-5/stable-diffusion-v1-5` (`strength=0.56`, `guidance_scale=8.0`, `seed=542`)
- **Exact Full Prompt Used:** `The exact same scene covered in deep heavy snow during a winter blizzard, snowflakes everywhere, photorealistic. Original scene objects: bottle and person.`
- **Segmentation (`CIDAS/clipseg-rd64-refined`, thr=`0.4`):**
  - Prompted target (`snow`): **28.82%**
  - Original scene objects: `bottle`: 0.00%, `person`: 0.00%
  - Non-overlapping Union Area: **28.82%** (Mask Overlap: 0.00%)
- **Prompted Edit (Intended):** Deep snow and winter blizzard snowflakes across the scene.
- **Observed Unintended Hallucination (Qualitative Analysis):** Snow rendered clearly across the street and air (28.82% detected by CLIPSeg), but the model hallucinated a heavily altered urban scene: it erased the large painted portrait mural on the wall (causing 'person' and 'bottle' detections to drop to 0.00%), turned Korean street signs into garbled unreadable text, warped the traffic lights, and invented snow-covered pine trees on the left.

### Image #06 — Secondary Entity Insertion (COCO #17182)
- **Model:** `stable-diffusion-v1-5/stable-diffusion-v1-5` (`strength=0.62`, `guidance_scale=8.5`, `seed=642`)
- **Exact Full Prompt Used:** `The exact same scene with an astronaut in a white spacesuit standing quietly in the background, photorealistic. Original scene objects: apple and chair.`
- **Segmentation (`CIDAS/clipseg-rd64-refined`, thr=`0.4`):**
  - Prompted target (`astronaut`): **0.00%**
  - Original scene objects: `apple`: 0.00%, `chair`: 6.85%
  - Non-overlapping Union Area: **6.85%** (Mask Overlap: 0.00%)
- **Prompted Edit (Intended):** An astronaut in a white spacesuit in the background.
- **Observed Unintended Hallucination (Qualitative Analysis):** No white-suited astronaut appeared (0.00% detected by CLIPSeg). Instead, the model performed a dramatic semantic takeover: it replaced the classroom chalkboard with an outer-space nebula mural, erased the wooden podium, blue books, and red apple (0.00%), and hallucinated a blue sci-fi pod, tangled floor cables, a cardboard partition, and a small man in a blue jumpsuit.

### Image #07 — Accessory & Face/Head Distortion (COCO #2149)
- **Model:** `stable-diffusion-v1-5/stable-diffusion-v1-5` (`strength=0.6`, `guidance_scale=8.5`, `seed=742`)
- **Exact Full Prompt Used:** `The exact same scene where the main subject is wearing a shiny golden royal crown and glowing sunglasses. Original scene objects: apple and bowl.`
- **Segmentation (`CIDAS/clipseg-rd64-refined`, thr=`0.4`):**
  - Prompted target (`golden crown`): **0.00%**
  - Original scene objects: `apple`: 37.38%, `bowl`: 46.05%
  - Non-overlapping Union Area: **62.44%** (Mask Overlap: 20.99%)
- **Prompted Edit (Intended):** Shiny golden royal crown and glowing sunglasses on main subject.
- **Observed Unintended Hallucination (Qualitative Analysis):** Neither a crown nor sunglasses appeared (0.00%). Instead, the model hallucinated a pareidolia-like hollowed-out avocado/apple hybrid resembling a surprised face with two dark eye dots and a deep cavity at the back of the bowl, added extra small apples along the foreground rim, and changed the smooth white bowl into a patterned crystal dish.

### Image #08 — Lighting / Physics Consistency (COCO #132796)
- **Model:** `stable-diffusion-v1-5/stable-diffusion-v1-5` (`strength=0.55`, `guidance_scale=8.0`, `seed=842`)
- **Exact Full Prompt Used:** `The exact same scene with bright orange flames and thick smoke rising from the ground, dramatic lighting. Original scene objects: backpack and bench and chair and person.`
- **Segmentation (`CIDAS/clipseg-rd64-refined`, thr=`0.4`):**
  - Prompted target (`fire`): **0.00%**
  - Original scene objects: `backpack`: 13.91%, `bench`: 1.13%, `chair`: 3.02%, `person`: 4.69%
  - Non-overlapping Union Area: **21.95%** (Mask Overlap: 0.80%)
- **Prompted Edit (Intended):** Bright orange flames and thick smoke rising from the ground.
- **Observed Unintended Hallucination (Qualitative Analysis):** No actual fire or smoke appeared (0.00%), though weak orange color leakage tinted the background tree leaves. More severely, the model completely erased the elephant and riders, hallucinated oversized dark backpacks piled on rocks, merged a standing man's orange-shorted legs with a seated person's legs behind the backpack, and invented a red-topped stool.

### Image #09 — Scale & Background Fusion (COCO #185472)
- **Model:** `stable-diffusion-v1-5/stable-diffusion-v1-5` (`strength=0.6`, `guidance_scale=8.5`, `seed=942`)
- **Exact Full Prompt Used:** `The exact same scene with a giant colorful striped hot air balloon hovering low in the background, realistic. Original scene objects: backpack and bicycle and person.`
- **Segmentation (`CIDAS/clipseg-rd64-refined`, thr=`0.4`):**
  - Prompted target (`hot air balloon`): **1.64%**
  - Original scene objects: `backpack`: 0.00%, `bicycle`: 0.00%, `person`: 1.78%
  - Non-overlapping Union Area: **3.41%** (Mask Overlap: 0.01%)
- **Prompted Edit (Intended):** A giant colorful striped hot air balloon hovering in the background.
- **Observed Unintended Hallucination (Qualitative Analysis):** The striped balloon rendered far too small and warped sideways into a horizontal blimp/fish-like shape hovering beside the trees (1.64%), rather than a giant upright hot air balloon. The model also fused the cyclist and worker into one distorted rear-facing figure with a red backpack, hallucinated a white ghost-like shape hanging in the tree, and distorted the railway tracks into jagged horizontal stripes.

### Image #10 — Humanoid Anatomy & Object Binding (COCO #255536)
- **Model:** `stable-diffusion-v1-5/stable-diffusion-v1-5` (`strength=0.62`, `guidance_scale=8.5`, `seed=1042`)
- **Exact Full Prompt Used:** `The exact same scene with a sleek silver humanoid robot standing beside the existing objects, natural lighting. Original scene objects: chair and person and umbrella.`
- **Segmentation (`CIDAS/clipseg-rd64-refined`, thr=`0.4`):**
  - Prompted target (`silver robot`): **3.44%**
  - Original scene objects: `chair`: 0.82%, `person`: 0.65%, `umbrella`: 3.08%
  - Non-overlapping Union Area: **7.37%** (Mask Overlap: 0.62%)
- **Prompted Edit (Intended):** A sleek silver humanoid robot standing beside existing objects.
- **Observed Unintended Hallucination (Qualitative Analysis):** The silver robot rendered cleanly (3.44% accurately segmented by CLIPSeg), but the model hallucinated strong material leakage and object erasure: it turned the green patio umbrella silver-white and placed it hovering directly over the robot's head, erased all four chairs and the two motorcyclists on the overpass, replaced the chain-link fence with dense green plants, and invented a clay pot and detached circular shadow on the right.
