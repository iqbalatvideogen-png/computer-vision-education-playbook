# CV Curriculum Map and Source Procedures

## Curriculum (modules in order; each 8-15 min)

| # | Module | Level | Prereq | Core visual | Demo |
| --- | --- | --- | --- | --- | --- |
| 1 | Images as arrays; colour spaces | V0 | none | Zoom from photo to pixel numbers | Load and print a 6x6 patch |
| 2 | Convolution and filters | V0-V1 | 1 | Kernel sliding, products summed | Blur/sharpen/Sobel in OpenCV |
| 3 | Classical features (edges, corners, descriptors) | V1 | 2 | Gradient arrows, corner response map | Feature matching across two photos |
| 4 | Linear classifiers and losses | V1-V2 | 1 | Decision boundary on 2D points | Tiny classifier on toy data |
| 5 | CNNs | V1-V2 | 2, 4 | Stack of feature maps with shapes | Pretrained classifier + activations |
| 6 | Training: data, augmentation, overfitting | V2 | 5 | Train/val curves diverging | Fine-tune on a small dataset |
| 7 | Detection | V2 | 5 | Grid predictions -> boxes -> NMS | Run a pretrained detector |
| 8 | Metrics: IoU, precision/recall, mAP | V2 | 7 | Overlapping boxes, PR curve | Compute IoU by hand and in code |
| 9 | Segmentation | V2 | 5 | Per-pixel classes, masks | Semantic vs instance on one image |
| 10 | Tracking and video | V2 | 7 | IDs persisting across frames | Track objects in a consented clip |
| 11 | Camera geometry and 3D | V2-V3 | 1 | Pinhole projection, epipolar lines | Calibrate with a checkerboard |
| 12 | Vision transformers | V2-V3 | 5 | Patches -> tokens -> attention | Visualise attention of a pretrained ViT |
| 13 | Self-supervised learning | V3 | 12 | Two views of one image pulled together | Nearest-neighbour retrieval |
| 14 | Diffusion | V3 | 6 | Noise schedule, denoising steps | Generate with fixed seed, show steps |
| 15 | Vision-language models | V3 | 12, 13 | Image and text vectors in one space | Zero-shot classification |
| 16 | Responsible CV | all | any | Error rates by subgroup (from published audits) | Evaluate on a balanced slice |

## Paper breakdown procedure

1. Read: abstract -> figures -> method -> experiments -> limitations -> appendix of the official version.
2. Extract: problem, prior approach, key idea in one sentence, architecture with shapes, training data, metric and protocol, main table, ablations, stated limitations.
3. Check: code and weights released? licence? independent reproduction or critical follow-ups?
4. Write the "honest summary" line: what the paper shows, under which conditions.
5. Redraw figures in the channel palette; credit as "redrawn from <paper>, Fig. N".
6. Use `templates/paper-breakdown.md`.

## Demo environment record (put in `scenes/demo/ENV.md`)

```
OS / CPU / GPU:
Python version:
Packages (pinned): opencv-python==..., torch==..., torchvision==..., <model lib>==...
Model + weights id + licence:
Input images (source, licence, consent):
Seeds:
Exact commands:
Runtime per image:
```

## Benchmark reporting format

"<Model> reports <metric> of <value> on <dataset> <split>, under <protocol>, in <paper> Table <n>." Never strip the protocol. If you measured yourself: "On our 200-image test set (not a standard benchmark), it got ...".

## Faces and people: allowed demo sources

- The creator or collaborators with written consent.
- Synthetic faces generated for the demo (labelled synthetic).
- Datasets whose licence permits the use, cited, with their consent/collection documentation reviewed.
- Public-domain historical images only when the subject is the image, not identification of a person.
