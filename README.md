# Telenauts experiments

The scripts and raw results behind the main measurements on [telenauts.com](https://telenauts.com). Shared as they are, so you can
check the numbers or repeat a test on your own hardware. If you get something different, please open an issue.

The results here are from a fresh run on 2026-12-23, before the site went live.

| Date | Folder | Question | Log entry |
| --- | --- | --- | --- |
| 2026-12-12 | [`codec-latency`](codec-latency/) | How long does a video codec hold on to a frame? | [Video codecs for robotics](https://telenauts.com/log/video-codecs-latency/) |
| 2026-12-13 | [`gpu-decode`](gpu-decode/) | Is decoding on the GPU faster than on the CPU? | [GPU video decoding made the delay worse](https://telenauts.com/log/rtsp-gpu-pipeline/) |
| 2026-12-19 | [`camera-delay`](camera-delay/) | How long does a USB camera's frame take to reach a program? | [A webcam frame spends 32 ms just arriving](https://telenauts.com/log/brio-camera-delay/) |
| 2026-12-20 | [`aerial-baseline`](aerial-baseline/) | How well does an untrained YOLO see from above? | [YOLO on aerial footage](https://telenauts.com/log/yolo-aerial-visdrone/) |

Everything except `codec-latency` ran on Ubuntu 26.04.1 with a Threadripper 3960X and an RTX 2080 Ti (driver 595.112.07), in
Docker with the NVIDIA Container Toolkit.

Run the timing tests one at a time on an idle machine. They measure milliseconds, and anything else running gets in the way.

## Licence

MIT (see [`LICENSE`](LICENSE)), except `aerial-baseline`, which uses Ultralytics YOLO and is under the
[AGPL-3.0](aerial-baseline/LICENSE) like it. Datasets and model weights aren't included and have their own terms.
