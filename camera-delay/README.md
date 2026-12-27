# USB camera delay

Log entry, 2026-12-19: [A webcam frame spends 32 ms just arriving](https://telenauts.com/log/brio-camera-delay/)

Compares the time the kernel's camera driver puts on each frame with the time the app has it as a BGR picture. Exposure, readout
and the camera's own processing aren't included. No picture is saved or shown.

```bash
(cd ../gpu-decode && docker build -t telenauts-gst .)    # the same image
./run.sh             # needs the camera at /dev/video0; about 2 minutes; overwrites pass1.jsonl and pass2.jsonl
```

Made for a Logitech Brio 4K on USB 3: other cameras may not offer the same formats. The `mjpg-*-gpu` ways fail with it, because
its 4:2:2 JPEG isn't supported by `nvjpegdec`; the results keep those errors. The 60 fps lines were added after the two passes.
