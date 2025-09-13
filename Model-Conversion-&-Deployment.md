This page explains the steps for converting the fine-tuned YOLO11n model to the hardware-compatible `.espdl` format as well as its deployment.

# Model Conversion

As the [XIAO ESP32-S3 Sense MCU](wiki.seeedstudio.com/xiao_esp32s3_getting_started) does not support to run PyTorch models natively, one needs can convert it to the vendor-specific `.espdl` format. However, `.espdl` it not the only model format that can be deployed on the aforementioned MCU. We also investigated the compatibility and feasibility of a TensorFlow Lite model deployment. After some research, we found out that the TensorFlow Lite format provides far less flexibility compared to `.espdl`: `.tflite` models consume more memory and reserve most of the PSRAM available, which makes it not feasible to acquire memory for other tasks like capturing and storing image data temporarily. `.espdl` models make use of [zero-copy deserialization](https://rkyv.org/zero-copy-deserialization.html), allowing for efficient memory management and, thus, consumes less memory that can be utilized for other tasks. Further, `.espdl` models are specialized for Espressif MCUs and allow for utilization of their mechanisms (e.g., dual-core scheduling), which increases on-device inferences as well as power and memory consumptions.

For these reasons, we decided to use the `.espdl` format as well. In order to deploy a YOLO11n model on the aforementioned MCU, the model needs to be quantized. Therefore, Espressif provides [ESP-PPQ](https://github.com/espressif/esp-ppq/tree/master), a fork of [PPQ from OpenPPL](https://github.com/OpenPPL/ppq) specifically tailored to meet the needs of Espressif MCU model deployments.

Currently, ESP-PPQ supports [ONNX](https://onnx.ai/), PyTorch, and TensorFlow models. During the quantization process, PyTorch and TensorFlow models are first converted to ONNX models, so each model can safely converted to ONNX first before being quantized without any risks of changing model architectures.

## Convert YOLO11n to ONNX

We used the [official deployment guide from Espressif for model conversion, quantization, and deployment of YOLO11n](https://docs.espressif.com/projects/esp-dl/en/latest/tutorials/how_to_deploy_yolo11n.html#model-quantization) and adjusted some steps to meet our requirements.

YOLO11n model inferences on PC-side differ may from MCU on-device inferences. Thus, the authors of modified the YOLO11n PyTorch model by replacing the attention and detect layers in the model architectures. More specifically, the forward methods of attention and detect layers get replaced. They argue this step with the following obtained advantages: 

- *"Faster inference. Compared to the original yolo11n model, operations related to decoding bounding boxes in Detect head are moved from the inference pass to the post-processing phase, resulting in a significant reduction in inference latency. On one hand, operations like Conv, Transpose, Slice, Split and Concat are time-consuming when applied during inference pass. On the other hand, the inference outputs are first filtered using a score threshold before decoding the boxes in the post-processing pass, which significantly reduces the number of calculations, thereby accelerating the overall inference speed."*

- *"Lower quantization Error. The Concat and Add operators adopt joint quantization in ESP-PPQ. To reduce quantization errors, the box and score are output by separate branches, rather than being concatenated, due to the significant difference in their ranges. Similarly, since the ranges of the two inputs of Add and Sub differ significantly, the calculations are performed in the post-processing phase to avoid quantization errors."*

More interestingly, these architecture adjustments are necessary when using the [YOLO11n Postprocessor pipeline from the C/C++ code base for on-device inference](https://github.com/espressif/esp-dl/tree/master/esp-dl/vision/detect) as it specifies the output names for the final layer, which are accessed by the `.espdl` model during on-device inference.

To this end, they provided a [custom script](https://github.com/espressif/esp-dl/blob/b3eb257/models/coco_detect/models/export_onnx.py), which we integrated into our code base. This code gets refactored to meet common Python coding standards (e.g., Ruff, MyPy typing, etc.) and capsulated into the [`YoloConverter`](https://github.com/SteffChef/leezencounter/blob/main/model-deployment/model_conversion/utils/yolo_converter.py#L138) class. The [`yolo2onnx`](https://github.com/SteffChef/leezencounter/blob/main/model-deployment/pyproject.toml#L65) CLI command facilitates the model conversion to ONNX.

At the time writing this documentation, the conversion to ONNX only works for the ONNX opset version 13, which is why it is set as a default setting for the CLI. A batch size of `1` is necessary as well as the subsequent quantization only works for the mentioned batch size. Dynamic axes for ONNX export were also tested but ended up in runtime errors during model quantization, which is why the `dynamic` parameter is set to `False` as a default.

## Conversion and Quantization of ONNX model to `.espdl`

We tested and evaluated Post-training Quantization (PTQ) and Quantization-aware Training (QAT) methods for model compression.

### Post-training Quantization

For the conversion to `.espdl`, the ONNX model gets quantized. Espressif provided a [set of files for model conversion](https://docs.espressif.com/projects/esp-dl/en/latest/tutorials/how_to_deploy_yolo11n.html#calibration-dataset). We integrated the code into our code base and implemented the [`OnnxQuantizer`](https://github.com/SteffChef/leezencounter/blob/main/model-deployment/model_conversion/utils/onnx_converter.py#L17) for this purpose.

We used our full combined and preprocessed dataset as a calibration dataset as up to 1000 images are recommended for calibration.

ESP-PPQ allows int8 and int16 quantization für the ESP32S3. However, compressing the YOLO11n model to int16 exceeded the memory required for model deployment. Even mixed precision quantization ([see corresponding Espressif guide](https://docs.espressif.com/projects/esp-dl/en/latest/tutorials/how_to_deploy_yolo11n.html#mixed-precision-horizontal-layer-split-quantization)) exceeded the on-device memory. Thus, int8 quantization was the only option for PTQ.

During the project timeframe, we experienced the following model performance issue: Contrary to the [official YOLO11n int8 quantization guide](https://docs.espressif.com/projects/esp-dl/en/latest/tutorials/how_to_deploy_yolo11n.html#bit-default-configuration-quantization), inserting `QuantizationSettingFactory.espdl_setting()` for the `setting` parameter of the `espdl_quantize_onnx` function the quantized model's performance drop significantly, resulting in only few to no detected objects for the test data after deploying the model on the chip. After reverting the ESP-PPQ dependency to the `9445ddd436321189231c824f5b8e02b96e132bd0` commit hash (unfortunately, no package versioning was provided by the maintainers) and leaving the `setting` parameter of the `espdl_quantize_onnx` function blank resulted in the original model's performance. We assume that either the dependency updates or the `QuantizationSettingFactory.espdl_setting()` settings had a destructive impact on the quantized model's performance.

### Quantization-aware Training

As QAT is the most promising technique for preserving model performance according to the literature, we tested QAT as well. Therefore, Espressif provided a [guide how to do QAT for YOLO11n](https://docs.espressif.com/projects/esp-dl/en/latest/tutorials/how_to_deploy_yolo11n.html#quantization-aware-training). The authors referred to custom scripts for [facilitating model training](https://github.com/espressif/esp-dl/blob/b3eb257/examples/tutorial/how_to_quantize_model/quantize_yolo11n/trainer.py) and [the full QAT pipeline with quantization parameters](https://github.com/espressif/esp-dl/blob/b3eb257/examples/tutorial/how_to_quantize_model/quantize_yolo11n/yolo11n_qat.py). We integrated the provided code into our code base, which resulted in the [``qat.py``](https://github.com/SteffChef/leezencounter/blob/main/model-training/model_training/qat.py) and [`quantization.py`](https://github.com/SteffChef/leezencounter/blob/main/model-training/model_training/utils/quantization.py) files.

The provided example with the toy data (i.e., COCO) provided by the authors works. However, as soon as the COCO dataset got replaced by our training dataset, the QAT pipeline failed with an internal error: during the quantized model's inference, the [postprocessing of the `TorchExecutor` forward function](https://github.com/espressif/esp-ppq/blob/master/esp_ppq/executor/torch.py#L451) resulted in an out-of-bounds error when iterating over the raw model predictions (i.e., feature maps of bounding boxes). After tedious debugging, we couldn't come up with a fix and, thus, decided to reject this approach as the int8 PTQ already resulted in very good performance and we expected negligible improvements with QAT. We assume that the quantized model trained on our dataset outputs an incompatible output feature map that does not align with the hard-coded postprocessing of the `TorchExecutor`.

# Model Deployment
For the model deployment you need the compressed `.espdl` file, which contains the corresponding YOLO11n model. This file should be placed in the `model-deployment/coco_detect/models/` folder. 

Change parameters for the detection thresholds in model-deployment/coco_detect/coco_detect.cpp. There, the first parameters after m_model represents the confidence and IoU threshold and the max detection value, in this case 25%, 70% and 100 respectively:


    new dl::detect::yolo11PostProcessor(m_model, 0.25, 0.7, 100, {{8, 8, 4, 4}, {16, 16, 8, 8}, {32, 32, 16, 16}});


## Deployment
This deployment is tested for ESP32S3.

- It will use the `.espdl` file from `model-deployment/coco_detect/models/` automatically. 
- Ensure the ESP-DL Environment is correctly setup and you are in your virtual environment to deploy the program to your ESP. (See [here](https://pinto-bobcat-b66.notion.site/Setup-Instructions-ESP-DL-1cc043907cbe803e8b89fe3b5594d13f) for instructions)
- Move into `./yolo11_detect/` to build the program. Use the following command to build the program:
 

    idf.py fullclean build flash monitor


### Bugs before build
- if the build is crashing, it might be due to a too big image. Reduce the size with the help of the `model_deployment.ipynb` or some other software. The yolo11n is trained on images of size 640x640. Smaller resolutions also work.
- make sure you are in your esp-idf virtual environment with Python 3.10
- sometimes you have to set the IDF_TARGET again:


    unset IDF_TARGET
    idf.py set-target esp32s3



