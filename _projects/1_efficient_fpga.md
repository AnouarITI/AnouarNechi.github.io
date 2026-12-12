---
layout: page
title: Efficient deep learning on FPGA
description: Compact networks and hardware acceleration
importance: 1
category: research
---

LightCNN is a 4.7K-parameter convolutional network, over 400 times smaller than the baseline, chosen by a topology search over 192 architectures. It is the core of RobWDM, a near-field localization method.

Implemented in fixed point with Vivado HLS on an AMD Xilinx ZCU104, it runs with 51 µs latency at 0.157 W, over 70 times faster than on a CPU, with 0.09 m RMSE.
