[简体中文](./README_cn.md) | English

# sesamex-nx7-yolov8

YOLOv8 object detection, instance segmentation, pose estimation, image classification on BST **NX-7100-D032-L**: 20 BSTNNX FP16 packages.

- **Tasks**: object detection (det), instance segmentation (seg), pose estimation (pose), image classification (cls)
- **Upstream**: Ultralytics YOLOv8 (AGPL-3.0)
- **Toolchain**: `bst_ai_tools:2.2.0-a2000l` (bst_run 2.2.0, target `A2000L`)
- **Board runtime**: libbsnnrt v1.5.7 (BSNN 0.13 API), OpenCV 4.6, Ubuntu 24.04 aarch64

## 1. Models and parameters

All models take 640x640 RGB (letterbox) input, FP16, batch 1.

| task | output | post-process | classes |
|---|---|---|---|
| object detection | `[1,84,8400]` — 4 box(cx,cy,w,h) + 80 class scores (raw head, NMS on CPU) | CPU: conf filter + per-class NMS + letterbox inverse | 80 (COCO) |
| instance segmentation | `output0 [1,116,8400]` (4 box + 80 class scores + 32 mask coefs) + `output1 [1,32,160,160]` (proto) | CPU: conf filter + NMS + mask coefs x proto + letterbox inverse | 80 (COCO) |
| pose estimation | `[1,56,8400]` — 4 box + 1 conf + 17x3 keypoints (x,y,conf) (raw head, NMS on CPU) | CPU: conf filter + NMS + keypoint decode + letterbox inverse | 1 (person), 17 keypoints |
| image classification | `[1,1000]` ImageNet logits (Softmax inside the model), top-5 | CPU: softmax + top-5 | 1000 (ImageNet) |

## 2. Supported models and board FPS

`bsnn-sampbench` pure inference on the NX-7100-D032-L board, batch 1.

| model | task | FPS |
|---|---|---:|
| `yolov8n` | object detection | 1084.60 |
| `yolov8s` | object detection | 683.53 |
| `yolov8m` | object detection | 343.29 |
| `yolov8l` | object detection | 193.57 |
| `yolov8x` | object detection | 127.76 |
| `yolov8n-seg` | instance segmentation | 908.27 |
| `yolov8s-seg` | instance segmentation | 539.67 |
| `yolov8m-seg` | instance segmentation | 265.46 |
| `yolov8l-seg` | instance segmentation | 150.31 |
| `yolov8x-seg` | instance segmentation | 88.64 |
| `yolov8n-pose` | pose estimation | 615.76 |
| `yolov8s-pose` | pose estimation | 454.34 |
| `yolov8m-pose` | pose estimation | 273.00 |
| `yolov8l-pose` | pose estimation | 168.38 |
| `yolov8x-pose` | pose estimation | 115.22 |
| `yolov8n-cls` | image classification | 2325.58 |
| `yolov8s-cls` | image classification | 1464.13 |
| `yolov8m-cls` | image classification | 636.13 |
| `yolov8l-cls` | image classification | 314.76 |
| `yolov8x-cls` | image classification | 203.54 |

## 3. Layout

```text
├── README.md / README_cn.md / README_en.md
├── manifest.yaml                model index and per-file SHA256
├── conversion/                  pt->onnx export, compile script, upstream assets
├── model/a2000l/<variant>/      compiled packages (5 files each)
├── runtime/cpp/                 C++ board demo (all tasks)
├── runtime/python/              Python board demo (all tasks)
├── evaluator/                   accuracy validation
├── test_data/                   test images and board outputs
├── benchmarks/a2000l/           sampbench records
└── tools/                       verify / deploy / benchmark scripts
```

## 4. Model conversion (pt → onnx, x86 host)

```bash
cd conversion
pip3 install ultralytics==8.3.241 onnx onnxsim
python3 export_onnx_yolo.py --task det seg pose cls --pt-dir assets/pt --out-dir assets/onnx
```

## 5. Compilation (onnx → BSTNNX FP16, x86 host docker)

```bash
cd conversion
bash compile.sh                      # every model in assets/onnx
bash compile.sh yolov8n              # one model
# copy output/a2000l/<variant> into model/a2000l/, then verify
python3 ../tools/verify_models.py
```

## 6. Board test

```bash
# push from the host
bash tools/deploy_to_board.sh <board-ip> <root-password> a2000l
# build the C++ demo on the board
cd runtime/cpp && bash build.sh
# pick a model and image per task (the task is detected from the output shapes)
./build/yolov8_demo -i ../../test_data/bus.jpg -m ../../model/a2000l/yolov8n -o ./output/det.jpg
./build/yolov8_demo -i ../../test_data/bus.jpg -m ../../model/a2000l/yolov8n-seg -o ./output/seg.jpg
./build/yolov8_demo -i ../../test_data/zidane.jpg -m ../../model/a2000l/yolov8n-pose -o ./output/pose.jpg
./build/yolov8_demo -i ../../test_data/dog.jpg -m ../../model/a2000l/yolov8n-cls -o ./output/cls.jpg
# run_demo.sh arguments: chip, model, image
bash run_demo.sh a2000l yolov8n-cls ../../test_data/dog.jpg
```

Python:

```bash
cd runtime/python
python3 pybsnn_demo.py -i ../../test_data/bus.jpg -m ../../model/a2000l/yolov8n
python3 pybsnn_demo.py -i ../../test_data/bus.jpg -m ../../model/a2000l/yolov8n-seg
python3 pybsnn_demo.py -i ../../test_data/zidane.jpg -m ../../model/a2000l/yolov8n-pose
python3 pybsnn_demo.py -i ../../test_data/dog.jpg -m ../../model/a2000l/yolov8n-cls
```

Pure-inference FPS:

```bash
bash tools/benchmark_all.sh a2000l 100
```

## 7. Visual examples

| model | board output |
|---|---|
| `yolov8n` | [yolov8n_cpp_a2000l.jpg](./test_data/yolov8n_cpp_a2000l.jpg) / [yolov8n_py_a2000l.jpg](./test_data/yolov8n_py_a2000l.jpg) |
| `yolov8n-seg` | [yolov8n-seg_cpp_a2000l.jpg](./test_data/yolov8n-seg_cpp_a2000l.jpg) / [yolov8n-seg_py_a2000l.jpg](./test_data/yolov8n-seg_py_a2000l.jpg) |
| `yolov8n-pose` | [yolov8n-pose_cpp_a2000l.jpg](./test_data/yolov8n-pose_cpp_a2000l.jpg) / [yolov8n-pose_py_a2000l.jpg](./test_data/yolov8n-pose_py_a2000l.jpg) |
| `yolov8n-cls` | [yolov8n-cls_cpp_a2000l.jpg](./test_data/yolov8n-cls_cpp_a2000l.jpg) |
| `yolov8s-cls` | [yolov8s-cls_cpp_a2000l.jpg](./test_data/yolov8s-cls_cpp_a2000l.jpg) |
| `yolov8m-cls` | [yolov8m-cls_cpp_a2000l.jpg](./test_data/yolov8m-cls_cpp_a2000l.jpg) |
| `yolov8l-cls` | [yolov8l-cls_cpp_a2000l.jpg](./test_data/yolov8l-cls_cpp_a2000l.jpg) |
| `yolov8x-cls` | [yolov8x-cls_cpp_a2000l.jpg](./test_data/yolov8x-cls_cpp_a2000l.jpg) |

## 8. Validation

Each compiled package (pybsnn backend) is compared tensor by tensor with the upstream ONNX (onnxruntime FP32). PASS at cosine >= 0.99. Commands: [evaluator/README.md](./evaluator/README.md).

### object detection

Measured results (NX-7100-D032-L board, 100 images from `test_data/eval100`, 2026-12-19, tensor by tensor):

| model | tensors passed | min cosine | max MAE | result |
|---|---|---|---|---|
| `yolov8n` | 1/1 | 0.999999 | 0.009567 | PASS |
| `yolov8s` | 1/1 | 0.999999 | 0.009059 | PASS |
| `yolov8m` | 1/1 | 0.999999 | 0.008217 | PASS |
| `yolov8l` | 1/1 | 0.999996 | 0.017568 | PASS |
| `yolov8x` | 1/1 | 0.999997 | 0.015343 | PASS |

### instance segmentation

Measured results (NX-7100-D032-L board, 100 images from `test_data/eval100`, 2026-12-19, tensor by tensor):

| model | tensors passed | min cosine | max MAE | result |
|---|---|---|---|---|
| `yolov8n-seg` | 2/2 | 0.999973 | 0.004275 | PASS |
| `yolov8s-seg` | 2/2 | 0.999980 | 0.003525 | PASS |
| `yolov8m-seg` | 2/2 | 0.999972 | 0.002470 | PASS |
| `yolov8l-seg` | 2/2 | 0.999866 | 0.005061 | PASS |
| `yolov8x-seg` | 2/2 | 0.999909 | 0.003911 | PASS |

### pose estimation

Measured results (NX-7100-D032-L board, 100 images from `test_data/eval100`, 2026-12-19, tensor by tensor):

| model | tensors passed | min cosine | max MAE | result |
|---|---|---|---|---|
| `yolov8n-pose` | 1/1 | 0.999999 | 0.094164 | PASS |
| `yolov8s-pose` | 1/1 | 1.000000 | 0.079231 | PASS |
| `yolov8m-pose` | 1/1 | 0.999999 | 0.096907 | PASS |
| `yolov8l-pose` | 1/1 | 0.999999 | 0.113288 | PASS |
| `yolov8x-pose` | 1/1 | 0.999999 | 0.124180 | PASS |

### image classification

Measured on NX-7100-D032-L (`test_data/eval100`, 100 images):

| model | tensors | min cosine | max MAE | max abs error | result |
|---|---|---|---|---|---|
| `yolov8n-cls` | 1/1 | 0.999860932 | 0.000015553 | 0.004121 | PASS |
| `yolov8s-cls` | 1/1 | 0.999973710 | 0.000007469 | 0.003822 | PASS |
| `yolov8m-cls` | 1/1 | 0.999942280 | 0.000006076 | 0.002266 | PASS |
| `yolov8l-cls` | 1/1 | 0.999972058 | 0.000006405 | 0.002239 | PASS |
| `yolov8x-cls` | 1/1 | 0.999972514 | 0.000006466 | 0.002483 | PASS |

## 9. License

- Code / configs / docs: Apache-2.0, see [LICENSE](./LICENSE).
- Model weights (model/ packages and upstream .pt/.onnx): Ultralytics YOLOv8 is AGPL-3.0;
  the compiled packages inherit it. Commercial use requires an Ultralytics license.
