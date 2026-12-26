# Computer Vision Education Playbook

> Niche system for CV/AI education: image ops, CNNs, detection, segmentation, ViTs, VLMs, paper breakdowns.

Part of the **[AI Video Production Skills](https://github.com/iqbalatvideogen-png/AI-Video-Production-Skills)** library (Niche playbooks). Version 1.3.1.

Niche playbook for computer vision and visual-AI education channels, courses and Shorts: positioning, audience levels, curriculum pillars (image basics and filters, CNNs, detection, segmentation, tracking, 3D vision, ViTs, diffusion, vision-language models), paper-breakdown method, research sources (arXiv cs.CV, CVF open access for CVPR/ICCV, ECCV, OpenReview, official model repos and model cards, OpenCV and PyTorch docs, Papers with Code archive and alternatives), an intuition → pixels/math → architecture → code demo → results/limits script, reproducible demo rules, and ethics for dataset bias, face recognition, anti-spoofing and privacy. Routes to neural-network, 3Blue1Brown-style and isometric styles. Use when the user says "computer vision video", "explain CNNs", "YOLO explained", "vision transformer video", "paper breakdown", "OpenCV tutorial video", "segmentation explainer", "AI vision channel". Composes sibling skills.

## Install

Claude Code (personal skills folder):

```bash
git clone https://github.com/iqbalatvideogen-png/computer-vision-education-playbook.git ~/.claude/skills/computer-vision-education-playbook
```

Project-only install: clone into `<your-project>/.claude/skills/computer-vision-education-playbook` instead.

Claude.ai / Claude Desktop: download this repo as a ZIP and upload it under Settings → Capabilities → Skills.

Check: start Claude Code and ask *"What skills do you have for video?"*. `computer-vision-education-playbook` should be listed.

## Use

Just describe what you want; Claude loads the skill when the request matches. You can also name it:

```text
Use the computer-vision-education-playbook skill to ...
```

For the full idea-to-video pipeline, also install `video-explainer`, which routes between all skills in the library.

## What's inside

```text
SKILL.md
VERSION
examples/
  convolution-explainer.md
references/
  curriculum-and-sources.md
templates/
  paper-breakdown.md
  series-plan.md
```

## Requirements

See the *Inputs* and *Workflow* sections of [SKILL.md](SKILL.md). Typical tools: Python 3.10+, Node 18+, FFmpeg, Playwright (Chromium) for code-rendered styles. Narration uses your own recorded voice or ElevenLabs (API key in the `ELEVENLABS_API_KEY` environment variable, never in chat).

## Credits

Original skill. Technique research drew on the MIT-licensed [DoorlessAI explainer-video](https://github.com/doorlessai/explainer-video) and [stickman-video-director](https://github.com/doorlessai/stickman-video-director) projects; no code or text was copied from them.

## License

MIT. See [LICENSE](LICENSE).
