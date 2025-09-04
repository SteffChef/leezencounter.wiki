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

# Model Evaluation

Model evaluations were carried out with a balanced test set as well. Both test set allocations showed nearly the same results, so no performance shifts due to changing image location distributions could be observed.
