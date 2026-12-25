# Benchmark — YOLOv8 instance segmentation (NX-7100-D032-L)

## Scope

| item | value |
|---|---|
| task | instance segmentation (`yolov8{n,s,m,l,x}-seg`) |
| chip | NX-7100-D032-L EVB S 32G |
| precision | FP16 (BSTNNX `f16`) |
| input | 640x640 RGB, batch 1 |
| metric | FPS, pure BSNN inference (includes submit + wait, excludes pre/post-processing) |
| tool | `bsnn-sampbench` (on-board, hardware pipeline) |
| iterations | 100 (4 parallel) |
| runtime | libbsnnrt v1.5.7 |

## Results

| variant | FPS |
|---|---:|
| `yolov8n-seg` | 908.27 |
| `yolov8s-seg` | 539.67 |
| `yolov8m-seg` | 265.46 |
| `yolov8l-seg` | 150.31 |
| `yolov8x-seg` | 88.64 |

## Reproduce

```bash
bash tools/deploy_to_board.sh <board-ip> <root-password> a2000l   # host side
# on board:
/userdata/bsnn/app/bsnn-sampbench -m model/a2000l/yolov8n-seg/metadata.bin -l 100 -p 4
# or all 5:
bash tools/benchmark_all.sh a2000l 100
```

Functional check (draws results):

```bash
cd runtime/cpp && bash build.sh
./build/yolov8_demo -i ../../test_data/bus.jpg -m ../../model/a2000l/yolov8n-seg -o ./output/result.jpg
```

## Compile note

Packages are compiled in the target toolchain docker (`bst_ai_tools:2.2.0-a2000l`,
BSTNNX FP16): `bst_run -m <onnx> -t A2000L -it f16 --no-color` (reference +
simulation + compare enabled). Each model ships as a 5-file BSNN `.tgz`
(metadata / weight_0 / weight_1 / low_level_dag_0 / rvv_lib), see
[conversion/compile.sh](../../conversion/compile.sh).
