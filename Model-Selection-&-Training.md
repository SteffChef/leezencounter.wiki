# Data Collection

# Data Preparation

- frame extraction from video footage (security camera)

<details>

<summary>OpenCV Code Snippet for Frame Extraction</summary>

```python

import cv2
import os
import numpy as np

video_path = "yourdirectorypath"

output_dir = "extracted_framesbutyoucanchangethisname"
os.makedirs(output_dir, exist_ok=True)

cap = cv2.VideoCapture(video_path)

if not cap.isOpened():
    print("Error: Cannot open video file.")
    exit()


fps = int(cap.get(cv2.CAP_PROP_FPS))
total_frames = int(cap.get(cv2.CAP_PROP_FRAME_COUNT))

#if you want to capture between 6:14 -6:20 you should tell 6 * 60 + 34 , 6*60+20 basically minute * 60 + seconds
time_ranges = [
    (8 * 60 + 34, 9 * 60),         # 8:34 to 9:00
    (14 * 60 + 34, 15 * 60),       # 14:34 to 15:00
    (25 * 60 + 34, 26 * 60),       # 25:34 to 26:00
    (48 * 60 + 34, 49 * 60),       # 48:34 to 49:00
    (51 * 60 + 34, 52 * 60),       # 51:34 to 52:00
]

frames_per_range = 25

for i, (start_time, end_time) in enumerate(time_ranges):
    start_frame = int(start_time * fps)
    end_frame = int(end_time * fps)

    frame_indices = np.linspace(start_frame, end_frame, frames_per_range, dtype=int)

    for j, frame_idx in enumerate(frame_indices):
        if frame_idx >= total_frames:
            print(f"Frame {frame_idx} exceeds total frame count. Skipping.")
            continue

        cap.set(cv2.CAP_PROP_POS_FRAMES, frame_idx)
        ret, frame = cap.read()

        if not ret:
            print(f"Error reading frame {frame_idx}. Skipping.")
            continue

        #you can give it a differnt name
        frame_filename = os.path.join(output_dir, f"{i+1}_{start_time}_frame{j+1:02d}.jpg")
        cv2.imwrite(frame_filename, frame)
        print(f"Saved: {frame_filename}")


cap.release()
print("Finished extracting frames.")
```

</details>

# Data Preprocessing

This section explains the preprocessing steps applied to raw images before adding them to the final dataset. The goal of this pipeline is to simulate the ESP32-S3 on-device image preprocessing as closely as possible, ensuring that the model was trained on images it will actually face in the real-world and, thus, its on-device performance does not degrade during runtime inference on the embedded hardware.

To this end, we reconstructed the preprocessing steps applied by the [ImagePreprocessor C++ class from ESP-DL](https://github.com/espressif/esp-dl/blob/master/esp-dl/vision/image/dl_image_preprocessor.cpp) in Python.

Image data captured or processed on embedded devices (such as the ESP32-S3) differs significantly from standard images stored on disk. Key differences include:

- Color representation: Devices often use quantized image representations due to memory constraints or optimized math pipelines for image processing for faster inference.

- Interpolation: ESP-DL applies interpolation methods (nearest-neighbor) when resizing images before they are fed into the model.

- Compression artifacts: JPEG encoding quality on embedded systems may differ from OpenCV defaults.

- Consistency between training and deployment: Using the same preprocessing steps for training as in production ensures minimal domain shift.

In the following, the preprocessing steps are described in detail.

## Preprocessing Steps

### Correct Fisheye Distortion

As one image source originates from security camera footages with highly fisheyed distortions, we had to correct this effect. Fisheye distortions show to have a significant impact on model performance if some model was not trained on such images. Since the model was pre-trained on images without this effect and the remaining images had not this effect as well, this effect had to be removed as far as possible.

To this end, we made use of the [Defisheye](https://github.com/duducosmos/defisheye) Python package. This package allows to transform a fisheye image into a normal perspective view looking towards the center of the fisheye image. For this package, parameters like (perspective) field of view, type of fisheye lens (dtype) as well as the format of the fisheye lens image can be set. After trying different parameter settings and investigating the results visually for some sample images, we sticked to the default parameter configuration shown in the top-level Readme (i.e., repository page) of the package as they showed the best results with minimal loss of boarder pixels.

The images taken by the on-device camera with the increased lens showed a slight fisheye effect as well. However, the effect is only minimal and matches the same amount of distortion of the corrected security camera images. Thus, we did not apply a fisheye correction to this set of images.

### Ensure RGB888 color model

Embedded devices support many different pixel formats. However, in the deep learning domain, RGB888 is the de facto standard. Thus, we made sure that each images matches this pixel format by using [OpenCV](https://docs.opencv.org/3.4/de/d25/imgproc_color_conversions.html) to load the image in RGB format or rearrange the color channels to RGB.

### Image Resizing

The XIAO ESP32-S3 Sense MCU captured images in a 800x600 resolution. The collected images, however, were recorded at a higher resolution (1600x1200). As each image gets automatically resized to match the input layer tensor shape (i.e., 600x600x3 for a single-batched tensor) when fed into the model, we simulated the on-device capturing of images and image resizing. Therefore, the nearest-neighbor interpolation was used to match the same interpolation method of the ESP-DL package for the ESP32-S3.

### Per-channel Standardization

Deep learning models benefit from input standardization. ESP-DL applies mean subtraction and standard deviation scaling on each channel. To this end, each image channel needs to be standardized. The normalization of pixel distributions across channels ensures that the network receives balanced inputs regardless of absolute pixel intensity or lighting conditions.

Each pixel value $p$ in channel $c$ is transformed as:	​

$p' = \frac{p - \text{mean}_c}{\text{std}_c}$


In ESP-DL, this is implemented via lookup tables (LUTs) for efficiency, where each of the 256 possible pixel values has a precomputed normalized result.

Per-channel normalization stabilizes inference performance across varying illumination conditions.


### Quantization

To optimize inference speed and reduce memory consumption, ESP-DL quantizes normalized image values into fixed-point integers (int8 or int16). After standardization, values are scaled using a quantization factor derived from the model’s input exponent (``DL_SCALE(exponent)`` in ESP-DL). Values are then cast to either int8 or int16, depending on the model configuration (cf. [ImagePreprocessor C++ class from ESP-DL](https://github.com/espressif/esp-dl/blob/master/esp-dl/vision/image/dl_image_preprocessor.cpp)). The Python pipeline simulates this via conversion through RGB565 and back to RGB888, which introduces quantization and banding effects consistent with device-side preprocessing.

Training with quantized input ensures that the model learns to be robust against precision loss and color discretization present in the deployment environment.

### JPEG Encoding

Images captured by ESP32-S3 devices are typically JPEG-compressed to reduce and memory requirements. JPEG encoding introduces artifacts that can affect feature extraction by deep learning models. The images captured for model predictions in production are of lower JPEG quality due to memory constraints. Thus, compression artifacts present in on-device captured images are simulated beforehand and JPEG compression is integrated into training images. ESP-IDF defines JPEG quality on a scale from 0–63, whereas OpenCV defines this JPEG quality from 0-100. In OpenCV, higher numbers represent better quality whereas in ESP-IDF lower values represent better quality (e.g., ESP-IDF quality = 12 → OpenCV quality ≈ 81). A mapping function converts this range to the PC-side OpenCV’s JPEG quality scale. Images are saved with this mapped quality, introducing the same compression noise as in real-world inference.

Incorporating JPEG compression in preprocessing ensures that the trained model is resilient to compression artifacts, preventing accuracy drops during deployment.

## Data Augmentation

In order to artificially increase the training dataset and make the model robust to changing environment settings in production, a variety of data augmentation techniques was applied. The [data augmentation pipeline from Ultralytics](https://docs.ultralytics.com/guides/yolo-data-augmentation/) was used. The following parameters we tried out with different values during model training:

**Color Space Augmentations**
- `hsv_s` - Hue Augmentation
- `hsv_h` - Saturation Augmentation
- `hsv_v` - Brightness Augmentation

**Geometric Augmentations**
- `degrees` - Rotations
- `scale` - Image Scaling
- `flipup` - Flip Up-Down
- `fliplr` - Flip Left-Right

The following augmentation configurations were used for the final model training:

  - ``hsv_s``: ``0.5``
  - ``hsv_h``: ``0.015``
  - ``hsv_v``: ``0.5``
  - ``degrees``: ``10``
  - ``scale``: ``0.1``
  - ``flipud``: ``0.5``
  - ``fliplr``: ``0.5``

## Dataset Creation

The final dataset used for model training contains images from all three locations (cf. data collection section). The dataset was divided into a training, validation, and test set with a 70/20/10 split respectively. The data from the training and validation dataset are manually rotated randomly by +/-90° and added to the original training and validation dataset as the final training and validation set. The test set was unchanged.
     
To this end, the [autoplit function from Ultralytics](https://docs.ultralytics.com/reference/data/split/#ultralytics.data.split.autosplit) was used. The following class encoding was used:
```
0 -> bicycle
1 -> saddle
```

All three datasets (train, val, test) are stratified datasets, meaning that the dataset is split in such a way that the class distribution is preserved across its subsets.

# Model Selection

TinyML on MCUs comes with special challenges as the memory constraints are extreme compared to other edge devices. Thus, the possible models being able to run on the used MCU are very limited as well. Luckily, the [YOLO11n model from Ultralytics](https://docs.ultralytics.com/models/yolo11/) is compatible with the XIAO ESP32-S3 Sense MCU. Espressif demonstrated the model compression and model deployment for this model for the aforementioned hardware. Thus, we could be sure that the model would be suitable for our use case and would work in the end.

Strengths of this model are that it is very lightweight (5.5 MB in `.pt` format) and is optimized for computational efficiency and speed. It also shows state-of-the-art performance on complex object detection datasets like COCO.

We picked the COCO pre-trained version of YOLO11n as the COCO dataset contains a bicycle class. Thus, the pre-trained model already learned the features of a bike, allowing us to use fewer images to achieve better performance compared to from-scratch-training.

# Model Training

We leveraged the [Ultralytics training interface for YOLO models](https://docs.ultralytics.com/modes/train/) for our model trainings, which provides an easy-to-use pipeline for model training and evaluation on the validation dataset. Our custom datasets and trained models were stored and versioned in a S3-compatible object storage on DigitalOcean. Both the datasets and models are versioned using [DVC](https://dvc.org/). 

Each custom dataset is described via a data YAML config according to the [Ultralytics custom dataset guide](https://docs.ultralytics.com/yolov5/tutorials/train_custom_data/).

A sample dataset YAML config can be found below.

<details>

<summary>Dataset YAML config of final dataset used for model training</summary>

```yaml
# Train/val/test sets as 1) dir: path/to/imgs, 2) file: path/to/imgs.txt, or 3) list: [path/to/imgs1, path/to/imgs2, ..]
path: ./datasets/combined_preprocessed/YOLO/

# Single folder with all images - YOLO will auto-split
train: autosplit_train.txt
val: autosplit_val.txt
test: autosplit_test.txt

# Number of classes
nc: 2

# RGB images
channels: 3

# Class names
names:
  0: bicycle
  1: saddle
```

</details>

All model experiments are tracked via [Weights & Biases](https://wandb.ai/site/) (W&B). Ultralytics comes with a [W&B integration](https://docs.ultralytics.com/integrations/weights-biases/), allowing fast and visual model evaluation.

To facilitate model training and enable the starting of training jobs via the CLI, a custom [`Trainer` class](https://github.com/SteffChef/leezencounter/blob/main/model-training/model_training/trainer.py) was implemented. To start a model training job, a YAML config has to be created, containing information about the dataset used and augmentation parameters. A sample YAML config can be found [here](https://github.com/SteffChef/leezencounter/blob/main/model-training/configs/yolo11n_sample_config.yaml). More information about how to start a training job can be found in the [README](https://github.com/SteffChef/leezencounter/blob/main/model-training/README.md).

A YAML config is divided into training arguments, optional data set splitting arguments, and optional validation arguments. Each training job is associated to a project name in W&B, and output directory, where training logs and callbacks are stored, and the model which is trained. Each training config requires a path to the data config. You can find the config schemas [here](https://github.com/SteffChef/leezencounter/blob/main/model-training/model_training/core/schemas.py). The dependencies and relationships between the individual configs is illustrated below.

<img width="758" height="551" alt="train_config" src="https://github.com/user-attachments/assets/699302f0-48c0-4e11-9c4c-0baa537ca6de" />

We tested many different training configurations. We evaluated the detection problem of a single-class and dual-class approach (i.e., bicycle/saddle only vs. both classes), different augmentation settings, freezing backbone parameters, and different weighting of multi-component loss function. The best performance could be achieved for the following settings:
- bicycle class only
- versatile augmentation (cf. section on Data Augmentation for exact parameters)
- disabled frozen layers in backbone
- custom weighting of multi-component loss function

The loss function of YOLO consists of multiple components. Since we restricted the detection problem to a single class detection scenario, we lowered the class loss influence but increased the influence of the box loss and distribution focal loss. The corresponding training arguments can be set for the Ultralytics YOLO model. More information is presented on the [Train Settings page of Ultralytics](https://docs.ultralytics.com/modes/train/#train-settings). Our parameter settings for the custom loss function can be seen below:

<details>

<summary>Final Multi-component Loss Function Weights</summary>

```yaml
  dfl: 2.5
  box: 10.0
  cls: 0.1
```

</details>

We trained each model for 300 epochs and applied early stopping to prevent overfitting. To further reduce the risk of overfitting, we added a 10% dropout rate. To enable smooth convergence, linear learning rate scheduling with five warm-up iterations was applied. The default learning rate provided by Ultralytics for the YOLO11n was used as it showed very good convergence.

# Model Evaluation

Model runs were evaluated based on the best train and validation set performances as test set model validation was not supported out-of-the-box for the W&B Ultralytics integration. Thus, test set performances were evaluated afterwards for most promising models, each with the corresponding `best.pt` model. Furthermore, different parameters were tested for the IoU and confidence thresholds, as well as the maximum number of predicted objects. Ultimately, the most effective model used an IoU threshold of `0.70`, a confidence threshold of `0.25`, and a maximum of `100` detections. This was also the best configuration for most other models. For more information on how to run the model evaluation after model training on the test set, see [here](https://github.com/SteffChef/leezencounter/wiki/Model-Conversion-&-Deployment#conversion).

For the performance evaluation on the validation dataset, we considered the following metrics:
- Precision
- Recall
- AP@50
- AP@50-95
- Intersection over Union (IoU)
- Train and Validation Box Losses
- Train and Validation DFL Losses

We report the following test set performances:

| Metric        | Performance on Test Dataset |
|---------------|-----------------------------|
| **AP@50**     | 90.58%                      |
| **Precision** | 87.37%                      |
| **Recall**    | 92.74%                      |
| **IoU**       | 79.56%                      |
| **True Pos.** | 498                         |
| **False Pos.**| 72                          |
| **False Neg.**| 39                          |

Model evaluations were carried out with a balanced test set as well. Both test set allocations showed nearly the same results, so no performance shifts due to changing image location distributions could be observed. It should be noted that some false positives were correctly predicted but not labelled due to human error or difficulty in differentiating between bikes. Therefore, in some cases, the predictions were more accurate than human labelling.

# Code Quality

Throughout the model training sub-repo, coding best practices and high quality code was ensured. Typing, linting, code formatting, can be executed locally on all `.py` and `.yaml` files by running the custom CLI commands through the [Poe the Poet package](https://poethepoet.natn.io/). Each of these commands are triggered and ran remotely on GitHub Actions when commits to Pull Requests or the main branch are added.

## Typing

### MyPy
- CLI command: `poe typing`
- Extensions: Pydantic
- Python Version: 3.10
- Options: Missing imports are ignored

## Linting

### Ruff
- CLI commands: `poe lint` (run Ruff linter), `poe lint-fix` or `poe lint --fix` (auto-fix Ruff linting errors)
- Configs: ``line-length`` = 120, rules = `['E', 'F', 'I']`

### Pylint
Ignored warnings:

```text
"C0103",  # invalid-name
"C0114",  # missing-module-docstring
"W1203",  # logging-fstring-interpolation
"E0213",  # no-self-argument
"E1101",  # no-member
"W0511",  # To-Dos
"R0903"   # too-few-public-methods
```

### YAML-Lint
Checks YAML files in `configs/` directory.

- CLI command: `poe yamllint`
- Arguments: ``-f parsable``

## Formatting

Ruff code formatting:
- CLI command: `poe fmt`

isort for sorted import statements:
- CLI command: `poe isort` (check), `poe isort-fix` (auto-format)
- Profile: black
- Python Version: 3.10

Note: May interfere with Ruff code formatting.

## Pre-commit Hooks
Pre-commit hooks get installed when running `setup.sh` script from `model-training` sub-repo on content root level.

### uv lock sync
Ensures up-to-date `uv.lock` files by syncing it with the `pyproject.toml`.

### Secret Detection
Utilizes ``gitleaks`` to prevent that secrets (e.g., API keys, passwords) and secret-like strings get added to the git history.
