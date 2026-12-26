---
name: computer-vision-education-playbook
description: "Niche playbook for computer vision and visual-AI education channels, courses and Shorts: positioning, audience levels, curriculum pillars (image basics and filters, CNNs, detection, segmentation, tracking, 3D vision, ViTs, diffusion, vision-language models), paper-breakdown method, research sources (arXiv cs.CV, CVF open access for CVPR/ICCV, ECCV, OpenReview, official model repos and model cards, OpenCV and PyTorch docs, Papers with Code archive and alternatives), an intuition → pixels/math → architecture → code demo → results/limits script, reproducible demo rules, and ethics for dataset bias, face recognition, anti-spoofing and privacy. Routes to neural-network, 3Blue1Brown-style and isometric styles. Use when the user says \"computer vision video\", \"explain CNNs\", \"YOLO explained\", \"vision transformer video\", \"paper breakdown\", \"OpenCV tutorial video\", \"segmentation explainer\", \"AI vision channel\". Composes sibling skills."
---

# Computer Vision Education Playbook

A niche system for teaching how machines see: from a pixel grid to modern vision-language models. It sets the curriculum, the paper-breakdown method, the demo and benchmark honesty rules, the ethics for faces and datasets, and routes each beat to the sibling style that animates it.

## When to use

- Planning a CV/visual-AI channel, course or Shorts series.
- One explainer (a technique, an architecture, a paper) or a code tutorial with real model output.
- Deciding how to visualise convolutions, attention, feature maps, boxes, masks or embeddings.

## When not to use

- Language-model internals without vision: `neural-network-explainer-style` directly or `ultimate-explainer-playbook`.
- Claude Code tutorials: `claude-code-mastery-playbook`.
- Pure linear algebra or probability lessons: `math-channel-playbook`.
- Product launch of your own CV app: `apple-keynote-product-style`.

## Inputs

Ask once, batched:

1. Goal: channel plan, course/series, single explainer, paper breakdown or code tutorial.
2. Audience level (V0-V3) and assumed background (Python? linear algebra? PyTorch?).
3. Format and length; whether a code demo is expected and on what hardware (CPU only, a GPU, a notebook service).
4. Data the creator may use: own photos with consent, licensed datasets, synthetic images.
5. Voice (own or ElevenLabs with direction) and aspect(s).

## Workflow

1. **Position** (channel plans): archetype, ladder, pillars; `channel-niche-strategy`. Gate: positioning approved.
2. **Curriculum.** `templates/series-plan.md` + `references/curriculum-and-sources.md`. Gate: series approved.
3. **Topic.** Central question as a visible puzzle ("How does a network know this blob of pixels is a cat?"). `topic-discovery` for scoring timely papers. Gate: topic approved.
4. **Research.** Read the paper (abstract, method, experiments, limitations), the official repo and model card; log claims with section/table numbers in `research/ledger.md`. `source-verification` for benchmark numbers and history. Gate: research direction approved.
5. **Demo design** (if code): environment, pinned versions, input images with licences, exact commands, expected outputs, failure case. Run it before scripting. Gate: demo results approved (real outputs, not expected ones).
6. **Outline.** Structure below with `story-architecture`. Gate: outline approved.
7. **Script.** `retention-scriptwriting`; every tensor shape said or shown once. Gate: script approved.
8. **Voice sample.** `voiceover-direction`. Gate: voice sample approved.
9. **Style + sample.** Route via table; 10-20 s sample (usually the convolution/attention beat). Gate: style + sample approved.
10. **Build.** `storyboard-shot-planning`; scenes in the routed skills; code shots from real recordings or real notebook outputs. Gate: first full scene approved.
11. **Finish.** `sound-design-mix`, `video-assembly-render`, `video-quality-review`, `youtube-publishing-kit` (paper links, repo links, licences, versions).

## Method

### Channel positioning

| Archetype | Promise | Signature |
| --- | --- | --- |
| The Visual Intuition Lab | "See what the network sees" | Animated feature maps, filters and attention; 10-20 min |
| The Paper Club | "This week's important vision paper, in 12 minutes" | Paper breakdowns, honest limits, figure re-drawings |
| The Builder's Bench | "Build it, run it, break it" | Code-along tutorials with OpenCV/PyTorch, real outputs |

### Audience ladder

V0 curious viewers: images are numbers; no code. V1 Python beginners: OpenCV, simple filters, pretrained models. V2 ML practitioners: training, fine-tuning, metrics. V3 researchers/students: architectures, losses, ablations, papers.

### Content pillars

1. Image fundamentals (pixels, colour spaces, convolution, edges, features). 2. Recognition (classification, CNNs, transfer learning). 3. Localisation (detection, segmentation, keypoints, tracking). 4. Geometry and 3D (cameras, stereo, depth, NeRF/Gaussian splatting). 5. Modern architectures (ViTs, self-supervised learning, diffusion, VLMs). 6. Deployment and responsibility (edge inference, evaluation, bias, privacy).

### Evergreen series ideas

1. An image is a grid of numbers: brightness, channels, colour spaces.
2. Convolution by hand: a 3x3 kernel sliding over a tiny image.
3. Edges, corners and why hand-made features hit a wall.
4. What each layer of a CNN responds to (feature visualisation with real activations).
5. Transfer learning: reuse a pretrained backbone on 200 images.
6. How one-stage object detectors predict boxes (grid, anchors or anchor-free, NMS).
7. IoU, precision, recall and mAP, drawn with real boxes.
8. Semantic vs instance vs panoptic segmentation on the same photo.
9. Vision transformers: patches, embeddings, attention maps.
10. Self-supervised learning: learning from images without labels.
11. Diffusion models: from noise to image, step by step.
12. Vision-language models: matching images and text in one embedding space.
13. Camera geometry: the pinhole model and why lenses distort.
14. Depth from two eyes: stereo disparity.
15. Why models fail: distribution shift, adversarial patches, spurious correlations.

### Finding timely topics

1. Watch arXiv cs.CV new submissions, CVF open access when CVPR/ICCV/WACV papers appear, ECCV proceedings, OpenReview (ICLR, NeurIPS), and Hugging Face Papers trending lists.
2. Favour papers with released code and weights, or a clear, checkable idea.
3. Check whether results were reproduced by others (issues, follow-up papers) before calling something state of the art.
4. Release dates of major open models are timely hooks; wait until you have run the model yourself.

### Research sources

| Source | Good for | Caution |
| --- | --- | --- |
| arXiv cs.CV | Newest papers | Unrefereed; versions differ |
| CVF Open Access (CVPR, ICCV, WACV), ECVA (ECCV), OpenReview | Refereed papers, supplements, reviews (OpenReview) | Cite the proceedings version |
| Official model repos (GitHub) and Hugging Face model cards | Exact architecture, weights, licence, intended use, limitations | Licences for code and weights may differ |
| OpenCV docs and tutorials | Classical CV functions, parameters | Version-specific APIs |
| PyTorch / torchvision / timm docs | Model definitions, pretrained weights, transforms | Pin versions |
| Papers with Code (shut down in 2025; archived data) and alternatives such as Hugging Face Papers and benchmark leaderboards | Benchmarks and code links | Check current status; leaderboard numbers need the paper's protocol |
| Textbooks (e.g. Szeliski's "Computer Vision: Algorithms and Applications", free online) and course notes (Stanford CS231n) | Fundamentals, consistent notation | Edition differences |
| Dataset papers and datasheets (ImageNet, COCO, ADE20K, Cityscapes) | Composition, labels, licences, known biases | Many datasets restrict commercial use |

### Script structure: intuition -> pixels/math -> architecture -> code demo -> results/limits

| Movement | Share | Content |
| --- | --- | --- |
| Intuition | 10-15 % | A human-level puzzle on a real image; what we want the machine to do |
| Pixels / math | 20-25 % | The operation on actual numbers: a 6x6 patch, a kernel, a dot product, a softmax |
| Architecture | 20-25 % | How operations stack: shapes at every stage, data flow, what is learned |
| Code demo | 20-25 % | Real code, real outputs, pinned versions, one deliberate failure |
| Results / limits | 15-20 % | Metrics with dataset and protocol, failure modes, bias, compute cost, open problems |

Shorts: puzzle image (0-3 s) -> the one operation on numbers (3-30 s) -> real output (30-50 s) -> a limit (50-58 s).

### Openers, acts and pacing in this niche

Every film follows docs/ART-DIRECTION.md: the idea is on screen within 3.5 s (never a title card or greeting first), 4-6 acts each with its own camera position and light, a one-sentence visual brief per beat ("The viewer sees [object] do [action] in [place], revealing [idea]"), one main phrase or number per beat, a focus change every 3.5-5 s (Shorts 1-2 s), and burned-in captions in their own band (16:9 y 860-988; 9:16 y 1500-1700).

| Opener | Computer vision example (hypothetical) | Build in |
| --- | --- | --- |
| Paradox | A photo a child names instantly beside the same photo as a grid of numbers the model sees | `neural-network-explainer-style` |
| Myth redaction | "The network sees a cat", struck through; "it sees edges, then textures, then parts" stamped above | `neural-network-explainer-style` |
| Scale shock | One 3x3 kernel, then the camera pulls out to the millions of multiply-adds in one image | `neural-network-explainer-style` or `scale-comparison-3d-style` |

- Acts map to the five movements plus an out: intuition, pixels/math, architecture, code demo, results/limits, callback to the opening image.
- Shapes and numbers on screen: one tensor shape or one metric per beat; the rest goes in narration or the description.

### Style routing

| Video type | Primary | Combine with |
| --- | --- | --- |
| CNN layers, feature maps, attention, embeddings | `neural-network-explainer-style` | `3blue1brown-style` for the operation on numbers |
| Convolution, linear algebra, losses, metrics | `3blue1brown-style` via `manim-animation-engine` | `visual-capitalist-data-style` for benchmark charts |
| Pipelines, deployment, training infrastructure | `bytebytego-system-design-style` | `neural-network-explainer-style` for the model block |
| Cameras, lenses, sensors, depth hardware | `branch-education-cutaway-style` | `3blue1brown-style` for projection maths |
| Paper breakdowns | `neural-network-explainer-style` + redrawn figures | `kinetic-typography-style` for key claims |
| Code-along | real screen recordings (see `claude-code-mastery-playbook` recording pipeline) composited in `deterministic-canvas-engine` | `bytebytego-system-design-style` overview |
| Beginner-friendly intros | `kurzgesagt-style` or `whiteboard-sketch-style` | `stickman-minimal-style` |
| Ethics and bias stories | `vox-style` | `visual-capitalist-data-style` |

Default CV identity: background `#0D1117`, tensor blue `#4C9AFF`, activation orange `#FF8A3D`, positive `#3DDC97`, negative `#FF5C7A`, neutral grid `#2A313C`, text `#E8EAED`. Bounding boxes 4 px with class colour, label chip 26 px. Heatmaps use a perceptually uniform colormap (viridis or magma), never rainbow/jet.

### Accuracy, demo and ethics rules

1. **Real outputs**: every prediction, mask, box or generated image on screen comes from a run you did, with the model name, weights version and settings logged. Cherry-picking is disclosed ("best of 4 runs") and a typical or failed case is shown too.
2. **Benchmarks**: quote metric, dataset, split and protocol from the paper with table number; never compare numbers from different protocols as if equal.
3. **Shapes and terms**: tensor shapes shown at each architecture stage; terms defined on first use; simplifications announced.
4. **Dataset bias**: when a model or dataset is shown, mention known skews (geography, demographics, lighting, labels) from its datasheet or bias audits; avoid claiming a model "understands".
5. **Faces and people**: use consented footage, synthetic faces, or licensed datasets whose terms allow this use. Blur bystanders. No scraping. No demo that identifies a real private person.
6. **Face recognition and biometrics**: explain capabilities and risks together; mention legal limits where relevant (biometric-data rules such as GDPR, Illinois BIPA, the EU AI Act's restrictions on remote biometric identification) as context, not legal advice. Do not teach covert identification, tracking of individuals or evasion of identification systems by others.
7. **Anti-spoofing / presentation-attack detection**: teach from the defender's side (liveness cues, evaluation standards, failure modes); do not publish step-by-step methods to defeat a specific deployed system.
8. **Licences**: model weights and datasets often restrict commercial use; check before showing in monetised videos and log in `review/credits.md`.
9. **Generated images**: label diffusion outputs as generated; never present them as photos.

## Quality checklist

- [ ] Idea on screen within 3.5 s with one of the openers above; 4-6 acts with their own camera and light; every beat has a visual brief and passes the two-second no-text test; captions clear of focal objects.
- [ ] Every architecture beat shows input and output tensor shapes.
- [ ] Every number from a paper has section/table reference in the ledger.
- [ ] Demo environment and versions recorded; outputs are from real runs; one failure case shown.
- [ ] People in images: consent, licence or synthetic; bystanders blurred.
- [ ] Bias/limitations segment present in long videos.
- [ ] Heatmaps use a perceptually uniform colormap with a legend.
- [ ] Code text >= 28 px (16:9) / 32 px (9:16) after punch-in.
- [ ] Paper, repo and dataset links plus licences in the description.

## Common mistakes

- Showing a model's best outputs only.
- Calling attention maps "what the model looks at" without caveats.
- Comparing mAP numbers across different IoU thresholds or datasets.
- Using celebrity or random social-media faces in demos.
- Explaining architecture with no shapes, so viewers cannot follow data flow.

## Troubleshooting

| Problem | Fix |
| --- | --- |
| Demo too slow on CPU | Use a smaller model variant or lower resolution; say so on screen. |
| Model outputs vary run to run | Fix seeds where possible; show variability as a feature, not a bug. |
| Paper figure unclear | Redraw it from the description in your palette; credit the paper; label "redrawn". |
| Licence forbids commercial use | Choose another model/dataset or keep the video non-monetised and say why. |
| Viewers confused by attention | Add a per-head toy example with 4 tokens before the real model. |

## Works with

- Strategy and research: `channel-niche-strategy`, `topic-discovery`, `deep-topic-research`, `source-verification`, `story-architecture`.
- Writing and voice: `retention-scriptwriting`, `voiceover-direction`.
- Visuals: `neural-network-explainer-style`, `3blue1brown-style`, `manim-animation-engine`, `bytebytego-system-design-style`, `branch-education-cutaway-style`, `visual-capitalist-data-style`, `kurzgesagt-style`, `whiteboard-sketch-style`, `vox-style`, `deterministic-canvas-engine`, `kinetic-typography-style`, `storyboard-shot-planning`.
- Recording code demos: `claude-code-mastery-playbook` (recording pipeline reference).
- Finish: `sound-design-mix`, `video-assembly-render`, `video-quality-review`, `youtube-publishing-kit`.
- Files: `references/curriculum-and-sources.md`, `templates/series-plan.md`, `templates/paper-breakdown.md`, `examples/convolution-explainer.md`.
