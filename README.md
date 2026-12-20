# Computer Vision Researcher

I make computer vision models run in real time on embedded hardware. I’m a PhD student at the [ReTiS Lab, Sant’Anna School of Advanced Studies](https://retis.santannapisa.it/team-members/luca-de-martino/), working on anomaly segmentation and sensor fusion. In [Towards Real-Time PixOOD](https://arxiv.org/abs/2607.28483), accepted at the Efficient Deep Learning workshop of ICANN 2026, we cut pixel-level anomaly segmentation on a Jetson AGX Orin from 240.2 to 13.34 ms per frame.

I’m now exploring how edge deployment changes the latency and outputs of vision-language and vision-language-action models.

[Featured projects](#featured-projects) · [Google Scholar](https://scholar.google.com/citations?user=e5IBZeIAAAAJ) · [LinkedIn](https://www.linkedin.com/in/luca-demartino/)

## Featured projects

### Real-Time PixOOD

[PixOOD](https://arxiv.org/abs/2405.19882) detects anomalies at the pixel level. Our work moves its original CPU scoring stage to the GPU and compiles the full inference pipeline from ONNX graphs into TensorRT engines.

- **Jetson AGX Orin:** from **240.2 to 13.34 ms per frame**, about **18× faster** and **75.1 FPS**.
- **RTX 4060:** from **109.4 to 5.51 ms per frame**, about **20× faster** and **181.6 FPS**.

The comparisons use DINOv2-RS in FP16 at a nominal 640 px long side on each device. Latency is averaged over 2,000 inference runs per configuration and excludes image loading and normalization.

[Inspect road and railway masks](https://arxiv.org/html/2607.28483v1#S3.F1) · [Benchmark protocol](https://arxiv.org/html/2607.28483v1#S5.SS3) · [Read the paper](https://arxiv.org/abs/2607.28483)

<details>
<summary>Why the evaluation area matters</summary>

On LostAndFound, the Cityscapes-trained DINOv2 configuration achieved 87.46% pixel-level average precision (AP) under the standard road-region protocol and 0.20% in full-frame evaluation. Removing the ignore mask includes off-road false positives that the road-region protocol excludes.

[See the evaluation protocols](https://arxiv.org/html/2607.28483v1#S5.SS2)

</details>

### Dependable lane keeping

For my master’s thesis with TU Graz, I developed a lane-keeping system that compares trajectories estimated by two detectors from the same camera. In CARLA, a threshold on Symmetrized Segment-Path Distance triggered a switch to the backup trajectory, a reduction in target speed, and a driver takeover request.

[Watch simulation 1](https://www.youtube.com/watch?v=-zR6f3O3svg) · [Watch simulation 2](https://www.youtube.com/watch?v=kDk-BgQZnco)

<details>
<summary>Earlier university projects</summary>

- [Sarcasm Detector](https://github.com/luca-demartino/Sarcasm-Detector) compares headline representations and classical and neural classifiers.
- [Customer purchase analysis](https://github.com/luca-demartino/Data-Mining-Project) combines customer clustering, spending-category prediction, and sequential basket mining.
- [Neural network classification and regression](https://github.com/luca-demartino/Machine-Learning-Project) covers MONK classification and ML-CUP regression in Keras and PyTorch, with a support vector regression baseline.
- [Matrix 2-norm estimation](https://github.com/luca-demartino/CM-Project) compares gradient descent and nonlinear conjugate-gradient variants on a spectral-norm objective.
- [Parallel Jacobi solver](https://github.com/luca-demartino/Parallel-Jacobi) compares sequential C++, native threads, and FastFlow across system sizes and worker counts.

</details>
