# Data Collection

# Data Preparation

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

### Ensure RGB888 color model

### Image Resizing

### Per-channel Standardization

Deep learning models benefit from input standardization. ESP-DL applies mean subtraction and standard deviation scaling on each channel. To this end, each image channel needs to be standardized. The normalization of pixel distributions across channels ensures that the network receives balanced inputs regardless of absolute pixel intensity or lighting conditions.

Each pixel value $p$ in channel $c$ is transformed as:	​

$p' = \frac{p - \text{mean}_c}{\text{std}_c}$


In ESP-DL, this is implemented via lookup tables (LUTs) for efficiency, where each of the 256 possible pixel values has a precomputed normalized result.

Per-channel normalization stabilizes inference performance across varying illumination conditions.


### Quantization

### JPEG Encoding

## Data Augmentation

## Dataset Creation

# Model Selection

# Model Training

# Model Evaluation

