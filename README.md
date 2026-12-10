# RAV camera pipeline performance

**UW–Madison CATS Lab · Computer vision and performance profiling**

I investigated sustained CPU saturation in a research vehicle's person-detection pipeline. Two Samsung phones sent JPEG frames to a host, which decoded the images and ran YOLO inference on every frame. I traced the processing path to identify where CPU time and latency could accumulate when both cameras were active.

![Two phone JPEG streams feed host decoding and YOLO inference. Callouts identify proposed measurements for throughput, decode CPU time, inference time, and detection latency.](assets/rav-camera-pipeline-technical.png)

## How I approached the bottleneck

I identified three stages to measure independently. Received frames per second and bytes per second would establish the workload from each phone. CPU time per decoded frame would quantify the cost of converting JPEGs to pixel buffers. Inference time per frame and effective inference FPS would show whether YOLO kept up with incoming frames.

## Proposed comparison

I proposed lowering the inference rate while holding the camera inputs constant. Comparing host CPU utilization, inference FPS, and frame-arrival-to-detection latency against the every-frame baseline would show how much CPU capacity the change recovered and how it affected responsiveness. The diagram identifies the proposed profiling points.
