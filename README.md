# CCTV fight detection dataset and aggressive pose labels

The Simuletic sample contains **103 synthetic CCTV images** of aggressive poses. Each annotated person has a bounding box and 17 keypoints in YOLO pose format. Class 0 is `person`. These still images have no separate fight class or event timestamps.

[Simuletic sample collection on GitHub](https://github.com/Simuletic/synthetic-computer-vision-datasets) · [Download the Kaggle sample](https://www.kaggle.com/datasets/simuletic/cctv-aggressive-poses-and-fight-detection-dataset) · [Inspect the Hugging Face release](https://huggingface.co/datasets/Simuletic/CCTV_Aggressive_Poses_Fight_Detection_Dataset) · [Compare the full fight dataset and licence options](https://simuletic.com/datasets/cctv-aggressive-pose-detection-dataset?utm_source=github&utm_medium=referral&utm_campaign=aggressive_pose_detection&utm_content=overview)

## What the sample can test

Check whether your pose pipeline can read overlapping people, occluded limbs and close physical contact. To evaluate an aggression alert, include non-violent contact such as helping someone up and compare on independent video. A person box by itself cannot tell you when an incident started.

## Inspect the files

This repository is a guide. Extract the sample from one of the hosts above and run this Python check from the directory containing `Aggressive_Poses_Dataset`. It reads the label files without changing anything.

```python
from pathlib import Path

root = Path("Aggressive_Poses_Dataset")
images = {p.stem for p in (root / "images").glob("*.jpg")}
labels = {p.stem: p for p in (root / "labels").glob("*.txt")}
assert images == set(labels) and len(images) == 103
for path in labels.values():
    for line in path.read_text().splitlines():
        fields = line.split()
        if fields:
            assert float(fields[0]) == 0 and len(fields) == 5 + 17 * 3, path
print(len(images), "matched image and pose files")
```

The sample YAML points training and validation at the same folder. Separate scenes before measuring performance. The [violence detection dataset comparison](https://simuletic.com/guides/violence-detection-datasets-compared?utm_source=github&utm_medium=referral&utm_campaign=aggressive_pose_detection&utm_content=guide) covers the differences between still poses and video events.

## Editions and attribution

- **Public sample** · Simuletic offers the 103-image sample under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) for non-commercial use. For commercial terms, contact [Simuletic](https://simuletic.com/contact). Earlier grants remain valid under their original terms.
- **Full release** adds fight boxes and ordinary-contact examples under separate terms. Check the current class map with Simuletic before combining labels.

Cite the release you actually used. Include Simuletic, the host’s dataset title, its version or commit, the host URL and the date accessed. This guide grants no additional rights to the external files.
