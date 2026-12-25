[English](./README_en.md) | 简体中文

# sesamex-nx7-yolov8

YOLOv8 目标检测、实例分割、姿态估计、图像分类在 BST **NX-7100-D032-L** 上的部署包，共 20 个 BSTNNX FP16 编译包。

- **任务**：目标检测（det） / 实例分割（seg） / 姿态估计（pose） / 图像分类（cls）
- **上游**：Ultralytics YOLOv8（AGPL-3.0）
- **工具链**：`bst_ai_tools:2.2.0-a2000l`（bst_run 2.2.0，目标 `A2000L`）
- **板端 runtime**：libbsnnrt v1.5.7（BSNN 0.13 API），OpenCV 4.6，Ubuntu 24.04 aarch64

## 1. 模型与参数

输入均为 640×640 RGB（letterbox），精度 FP16，batch 1。

| 任务 | 输出 | 后处理 | 类别数 |
|---|---|---|---|
| 目标检测 | `[1,84,8400]` —— 4 box(cx,cy,w,h) + 80 类分数（raw head，NMS 在 CPU） | CPU：置信度筛选 + 逐类 NMS + letterbox 反变换 | 80（COCO） |
| 实例分割 | `output0 [1,116,8400]`（4 box + 80 类分数 + 32 mask 系数）+ `output1 [1,32,160,160]`（proto） | CPU：置信度筛选 + NMS + mask 系数×proto 生成实例 mask + letterbox 反变换 | 80（COCO） |
| 姿态估计 | `[1,56,8400]` —— 4 box + 1 conf + 17×3 关键点(x,y,conf)（raw head，NMS 在 CPU） | CPU：置信度筛选 + NMS + 关键点解码 + letterbox 反变换 | 1（person），17 个关键点 |
| 图像分类 | `[1,1000]` ImageNet logits（模型内含 Softmax），softmax → top-5 | CPU：softmax + top-5 | 1000（ImageNet） |

## 2. 支持的模型与板端 FPS

NX-7100-D032-L 板端 `bsnn-sampbench` 纯推理，batch 1。

| 模型 | 任务 | FPS |
|---|---|---:|
| `yolov8n` | 目标检测 | 1084.60 |
| `yolov8s` | 目标检测 | 683.53 |
| `yolov8m` | 目标检测 | 343.29 |
| `yolov8l` | 目标检测 | 193.57 |
| `yolov8x` | 目标检测 | 127.76 |
| `yolov8n-seg` | 实例分割 | 908.27 |
| `yolov8s-seg` | 实例分割 | 539.67 |
| `yolov8m-seg` | 实例分割 | 265.46 |
| `yolov8l-seg` | 实例分割 | 150.31 |
| `yolov8x-seg` | 实例分割 | 88.64 |
| `yolov8n-pose` | 姿态估计 | 615.76 |
| `yolov8s-pose` | 姿态估计 | 454.34 |
| `yolov8m-pose` | 姿态估计 | 273.00 |
| `yolov8l-pose` | 姿态估计 | 168.38 |
| `yolov8x-pose` | 姿态估计 | 115.22 |
| `yolov8n-cls` | 图像分类 | 2325.58 |
| `yolov8s-cls` | 图像分类 | 1464.13 |
| `yolov8m-cls` | 图像分类 | 636.13 |
| `yolov8l-cls` | 图像分类 | 314.76 |
| `yolov8x-cls` | 图像分类 | 203.54 |

## 3. 目录结构

```text
├── README.md / README_cn.md / README_en.md
├── manifest.yaml                模型索引与逐文件 SHA256
├── conversion/                  pt→onnx 导出、编译脚本、上游资产
├── model/a2000l/<variant>/      编译产物包（每包 5 文件）
├── runtime/cpp/                 C++ 板端 demo（全任务）
├── runtime/python/              Python 板端 demo（全任务）
├── evaluator/                   精度验证脚本
├── test_data/                   测试图与板端参考输出
├── benchmarks/a2000l/           sampbench 测速记录
└── tools/                       校验 / 上板 / benchmark 脚本
```

## 4. 模型转换（pt → onnx，x86 主机）

```bash
cd conversion
pip3 install ultralytics==8.3.241 onnx onnxsim
python3 export_onnx_yolo.py --task det seg pose cls --pt-dir assets/pt --out-dir assets/onnx
```

## 5. 模型编译（onnx → BSTNNX FP16，x86 主机 docker）

```bash
cd conversion
bash compile.sh                      # assets/onnx 下全部模型
bash compile.sh yolov8n              # 单个模型
# 把 output/a2000l/<variant> 拷入 model/a2000l/ 后校验
python3 ../tools/verify_models.py
```

## 6. 板端测试

```bash
# 主机侧推包
bash tools/deploy_to_board.sh <board-ip> <root-password> a2000l
# 板上编译 C++ demo
cd runtime/cpp && bash build.sh
# 按任务选模型与测试图（任务由输出 shape 自动识别）
./build/yolov8_demo -i ../../test_data/bus.jpg -m ../../model/a2000l/yolov8n -o ./output/det.jpg
./build/yolov8_demo -i ../../test_data/bus.jpg -m ../../model/a2000l/yolov8n-seg -o ./output/seg.jpg
./build/yolov8_demo -i ../../test_data/zidane.jpg -m ../../model/a2000l/yolov8n-pose -o ./output/pose.jpg
./build/yolov8_demo -i ../../test_data/dog.jpg -m ../../model/a2000l/yolov8n-cls -o ./output/cls.jpg
# run_demo.sh 参数：芯片、模型名、图片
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

纯推理 FPS：

```bash
bash tools/benchmark_all.sh a2000l 100
```

## 7. 可视化示例

| 模型 | 板端输出 |
|---|---|
| `yolov8n` | [yolov8n_cpp_a2000l.jpg](./test_data/yolov8n_cpp_a2000l.jpg) / [yolov8n_py_a2000l.jpg](./test_data/yolov8n_py_a2000l.jpg) |
| `yolov8n-seg` | [yolov8n-seg_cpp_a2000l.jpg](./test_data/yolov8n-seg_cpp_a2000l.jpg) / [yolov8n-seg_py_a2000l.jpg](./test_data/yolov8n-seg_py_a2000l.jpg) |
| `yolov8n-pose` | [yolov8n-pose_cpp_a2000l.jpg](./test_data/yolov8n-pose_cpp_a2000l.jpg) / [yolov8n-pose_py_a2000l.jpg](./test_data/yolov8n-pose_py_a2000l.jpg) |
| `yolov8n-cls` | [yolov8n-cls_cpp_a2000l.jpg](./test_data/yolov8n-cls_cpp_a2000l.jpg) |
| `yolov8s-cls` | [yolov8s-cls_cpp_a2000l.jpg](./test_data/yolov8s-cls_cpp_a2000l.jpg) |
| `yolov8m-cls` | [yolov8m-cls_cpp_a2000l.jpg](./test_data/yolov8m-cls_cpp_a2000l.jpg) |
| `yolov8l-cls` | [yolov8l-cls_cpp_a2000l.jpg](./test_data/yolov8l-cls_cpp_a2000l.jpg) |
| `yolov8x-cls` | [yolov8x-cls_cpp_a2000l.jpg](./test_data/yolov8x-cls_cpp_a2000l.jpg) |

## 8. 验证标准

板端编译包（pybsnn 后端）与上游 ONNX（onnxruntime FP32）逐张量对比，余弦相似度 ≥ 0.99 判 PASS。复现命令见 [evaluator/README.md](./evaluator/README.md)。

### 目标检测

实测结果（NX-7100-D032-L 实板，`test_data/eval100` 100 张，2026-12-19，逐张量对比）：

| 模型 | 通过张量 | 最低余弦相似度 | 最大 MAE | 结果 |
|---|---|---|---|---|
| `yolov8n` | 1/1 | 0.999999 | 0.009567 | PASS |
| `yolov8s` | 1/1 | 0.999999 | 0.009059 | PASS |
| `yolov8m` | 1/1 | 0.999999 | 0.008217 | PASS |
| `yolov8l` | 1/1 | 0.999996 | 0.017568 | PASS |
| `yolov8x` | 1/1 | 0.999997 | 0.015343 | PASS |

### 实例分割

实测结果（NX-7100-D032-L 实板，`test_data/eval100` 100 张，2026-12-19，逐张量对比）：

| 模型 | 通过张量 | 最低余弦相似度 | 最大 MAE | 结果 |
|---|---|---|---|---|
| `yolov8n-seg` | 2/2 | 0.999973 | 0.004275 | PASS |
| `yolov8s-seg` | 2/2 | 0.999980 | 0.003525 | PASS |
| `yolov8m-seg` | 2/2 | 0.999972 | 0.002470 | PASS |
| `yolov8l-seg` | 2/2 | 0.999866 | 0.005061 | PASS |
| `yolov8x-seg` | 2/2 | 0.999909 | 0.003911 | PASS |

### 姿态估计

实测结果（NX-7100-D032-L 实板，`test_data/eval100` 100 张，2026-12-19，逐张量对比）：

| 模型 | 通过张量 | 最低余弦相似度 | 最大 MAE | 结果 |
|---|---|---|---|---|
| `yolov8n-pose` | 1/1 | 0.999999 | 0.094164 | PASS |
| `yolov8s-pose` | 1/1 | 1.000000 | 0.079231 | PASS |
| `yolov8m-pose` | 1/1 | 0.999999 | 0.096907 | PASS |
| `yolov8l-pose` | 1/1 | 0.999999 | 0.113288 | PASS |
| `yolov8x-pose` | 1/1 | 0.999999 | 0.124180 | PASS |

### 图像分类

NX-7100-D032-L 实测（`test_data/eval100`，100 张）：

| 模型 | 通过张量 | 最低余弦相似度 | 最大 MAE | 最大绝对误差 | 结果 |
|---|---|---|---|---|---|
| `yolov8n-cls` | 1/1 | 0.999860932 | 0.000015553 | 0.004121 | PASS |
| `yolov8s-cls` | 1/1 | 0.999973710 | 0.000007469 | 0.003822 | PASS |
| `yolov8m-cls` | 1/1 | 0.999942280 | 0.000006076 | 0.002266 | PASS |
| `yolov8l-cls` | 1/1 | 0.999972058 | 0.000006405 | 0.002239 | PASS |
| `yolov8x-cls` | 1/1 | 0.999972514 | 0.000006466 | 0.002483 | PASS |

## 9. 许可

- **代码/配置/文档**（runtime、conversion、evaluator、tools）：Apache-2.0，见 [LICENSE](./LICENSE)。
- **模型权重**（model/ 编译包及上游 .pt/.onnx）：Ultralytics YOLOv8 以 **AGPL-3.0** 发布，
  编译产物沿用该许可；商用需 Ultralytics 商业授权。
