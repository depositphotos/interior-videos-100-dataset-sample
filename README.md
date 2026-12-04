# DepositPhotos 100 Interior Videos Dataset (Sample)

> [!NOTE]
> This is a free sample of a larger commercially licensed dataset. Need the full dataset or a custom collection?
> [Get the full dataset](https://depositphotos.com/ai-training-data/image-datasets/?utm_source=github&utm_medium=dataset_sample&utm_campaign=interior-videos-100-dataset-sample) or contact us at datasets@vista.com.

## Overview

A curated sample of interior videos from the DepositPhotos library: bedrooms, living rooms, kitchens, hotel rooms and other indoor spaces. Videos are original MOV and MP4 files, mostly 4K (4096×2160 or 3840×2160), and come with the description, keywords, resolution, duration and frame rate from the DepositPhotos catalogue.

All assets are reviewed by DepositPhotos moderation.

**Use cases:**

- Video classification and scene understanding
- Indoor scene and object recognition
- Camera motion and spatial analysis
- Video captioning and video-to-text models
- Text-to-video and other generative video models

## Dataset structure

```
.
├── README.md
├── LICENSE.md
├── metadata.csv
└── data/
    └── <deposit_item_id>.mov    # 96 interior videos (.mov and .mp4)
```

- Number of files: 96
- Total size: 3.2 GB

> [!NOTE]
> GitHub does not accept files larger than 100 MB, so 4 of the 100 videos are not included here. The full set of 100 videos is on [Hugging Face](https://huggingface.co/datasets/Depositphotos/100_interior_video_samples).

## Metadata fields

`metadata.csv` has one row per video.

| Column | Description |
|---|---|
| `file_name` | Path to the video relative to `metadata.csv`, e.g. `data/123456789.mov` |
| `deposit_item_id` | DepositPhotos item ID |
| `description` | Item description |
| `title` | Item title (empty for many items) |
| `keywords` | Keywords describing the item |
| `type` | Item type (`video`) |
| `height` | Video height in pixels |
| `width` | Video width in pixels |
| `extension` | File extension: `mov` or `mp4` |
| `available_for_ai_training` | Whether the item is licensed for AI training |
| `user_id` | DepositPhotos contributor ID |
| `length_in_seconds` | Video duration in seconds |
| `fps` | Frames per second |

## Explore the sample

See LICENSE.md for permitted use.

With pandas and OpenCV:

```python
import cv2
import pandas as pd

df = pd.read_csv("metadata.csv")
print(df.head())

row = df.iloc[0]
video = cv2.VideoCapture(row["file_name"])
ok, frame = video.read()
print(row["description"], frame.shape, video.get(cv2.CAP_PROP_FPS))
video.release()
```

## Also available on

- Hugging Face: https://huggingface.co/datasets/Depositphotos/100_interior_video_samples

## License

See [LICENSE.md](LICENSE.md).

## About DepositPhotos

DepositPhotos provides commercially licensed AI training data, including image, video, audio and multimodal datasets with detailed metadata. Every dataset is built from licensed content with relevant model and property releases where applicable.

Learn more: [DepositPhotos AI training data](https://depositphotos.com/ai-training-data.html)
