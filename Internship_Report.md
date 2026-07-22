# 1. Overview of Internship Assignment
The objective of this internship was to investigate and evaluate the current state of open-source video generation models for social media content production. Wan2.1 [1], HunyuanVideo [2] and Open-Sora 2.0 [3], which are among the state-of-the-art open-source video generation models, were benchmarked using an automated generation-and-evaluation pipeline. Their generated videos were evaluated across multiple quality and computational dimensions using two video evaluation frameworks, VBench [4] and Video-Bench [5]. A secondary objective was to develop a video generation pipeline capable of producing multi-clip videos that remain consistent, by chaining text-to-image (T2I) generation and image-to-video (I2V) animation together using Qwen-Image [6] and Wan2GP [7].

# 2. Literature Review
Nearly all open-source video generation models today are latent diffusion models, and they share a common structure. A text encoder turns the prompt into embeddings that guide generation. A variational autoencoder (VAE) compresses the video into a smaller latent representation, since running diffusion on raw pixels would be far too expensive. A denoising network then predicts the noise in that latent at each timestep, and a scheduler decides how the latent should be updated between timesteps. Generation starts from random noise, which the denoiser and scheduler refine step by step until the VAE decoder converts the result back into pixels. The biggest recent change has been in the denoising network. Older models used convolutional U-Net denoisers, which only look at local neighbourhoods at each layer. Relationships between distant objects, or between frames far apart in time, therefore had to be passed through many layers, which weakened temporal and spatial coherence. Transformer denoisers apply self-attention across all latent tokens instead, so distant regions and frames can influence each other directly, while cross-attention feeds in the prompt conditioning. All three models evaluated in this report use transformer denoisers.

Within this shared design the three models make different trade-offs, mainly in how heavily they compress video before denoising. Open-Sora 2.0 [3], developed by HPC-AI Tech, is an 11-billion-parameter model built around low training cost. It was trained for roughly $200,000 by starting from an existing open-source image model and doing most of its training at low resolution. It encodes text using T5-XXL and CLIP-Large, and its main distinguishing feature is a deep-compression autoencoder with a 4×32×32 compression ratio. This greatly reduces the number of tokens the transformer has to process and speeds up inference, though it loses some reconstruction detail. HunyuanVideo [2], developed by Tencent, is larger at 13 billion parameters and prioritises quality over cost. It uses a multimodal large language model as its text encoder, supplemented by CLIP text features, and a causal 3D VAE trained from scratch at the more conventional 4×8×8 compression ratio. Wan2.1 [1], developed by Alibaba, sits between the two. It pairs a multilingual umT5 text encoder with a causal 3D autoencoder that also uses 4×8×8 compression, but adds feature caching to make long-video inference more efficient. Apart from the autoencoder, the three have largely converged: all use full spatiotemporal self-attention, and all generate using flow matching, which learns a direct path from noise to clean latents more efficiently than conventional iterative denoising.

# 3. Benchmarking Methodology
An automated [video generation pipeline](t2v-generation-pipeline/video-generation-pipeline.ipynb) was developed to run a fixed set of prompts across the three models and log the computational performance metrics for each generation: total runtime (model-loading + inference time), inference time, peak RAM usage and peak VRAM usage. Inference time was isolated from model-loading time by placing markers inside each model's generation scripts to record when the model finished loading and when generation finished. Peak RAM refers to system memory attached to the CPU, while peak VRAM refers to memory on the GPU; both were sampled at regular intervals during generation to find the peak. HunyuanVideo was run with CPU offloading enabled, a technique that lowers VRAM usage by moving model weights into system RAM and loading them back only when needed, while Wan2.1 and Open-Sora were run without it.

After this, the [evaluation pipeline](t2v-generation-pipeline/evaluation-pipeline.ipynb) organises the generated videos into the required folder structures of the two video evaluation frameworks: Video-Bench and VBench, for evaluation. Video-Bench scores each model across nine dimensions – action, aesthetic quality, colour, imaging quality, motion effects, object class, scene, temporal consistency, and video-text consistency. Video-Bench first uses GPT-4o as a multimodal large language model (MLLM) to generate an initial description of the video. Two GPT-4o mini assistant agents, which are text-based, generate follow-up questions based on the initial description to assess how well the video meets each of the nine evaluation dimensions. GPT-4o then revisits the video, answers the questions, and after this Q&A-style reasoning, it outputs a final evaluation score for each of those dimensions. This multi-round questioning approach, known as chain-of-query [5], is intended to score videos in a way that aligns with human preferences.

VBench, on the other hand, extracts frames from the generated videos and applies predefined computational metrics to produce reproducible numerical scores, instead of using an AI judge [4]. VBench scores each model across six dimensions – subject consistency, background consistency, motion smoothness, dynamic degree, aesthetic quality, and imaging quality. Subject consistency measures whether the main subject remains stable throughout a video, and is computed by extracting visual features from each frame with DINO and comparing their similarity across frames. Background consistency is obtained in the same way, but uses CLIP image features to assess whether the background stays visually consistent. Motion smoothness is estimated through frame interpolation: a model predicts intermediate frames and compares them against the actual frames, with closer agreement indicating smoother motion. Dynamic degree applies optical flow to verify that a video contains sufficient movement rather than remaining largely static. Finally, aesthetic quality is scored using a LAION aesthetic predictor applied to CLIP image features, while imaging quality is measured with MUSIQ, an image quality assessment model, across the video frames.

Each model was tested on 60 prompts, consisting of 20 prompts from each of the three content categories: second-person POV, military asset, and street-interview-style videos. The prompts can be found [here](t2v-generation-pipeline/prompts/). 

In total, 180 videos were generated and evaluated. The videos generated can be found [here](t2v-generation-pipeline/outputs/) and the evaluation results can be found [here](t2v-generation-pipeline/evaluation_results/). The videos were generated at 65 frames and with 50 inference steps, using a single NVIDIA A40 GPU with 48 GB of VRAM.

<p align="center">
    <img src="assets/fig1.png" width="600">
    <br>
    <em>Fig 1: Summary of benchmarking & evaluation pipeline</em>
</p>

## 3.1 Limitations
One limitation of the benchmarking setup was that the 3 models did not support the same output resolution. Open-Sora supports 256p and 768p video generation but a single NVIDIA A40 GPU only had enough memory to generate videos at 256p. For Wan2.1, videos were generated at 480p, which is its lowest supported resolution, as it does not support 256p. HunyuanVideo supports custom resolutions so it was configured to match Wan2.1 at 480p. These differences in output resolution create unfairness when comparing runtime, memory usage and video quality since a higher resolution video would naturally take more resources to generate and have a better imaging quality.

# 4. Benchmark Results
Using the setup described in Section 3, each model's 60 generated videos were evaluated on quality and computational cost. Video quality was assessed with Video-Bench and VBench, while inference time, total runtime, peak RAM, and peak VRAM were logged during generation. 

## 4.1 Quality Benchmarks
<p align="center">
    <img src="assets/fig2.png" width="600">
    <br>
    <em>Fig 2: Video-Bench Scores</em>
</p>

<p align="center">
    <img src="assets/fig3.png" width="600">
    <br>
    <em>Fig 3: VBench Scores</em>
</p>

**Imaging and aesthetic quality.** Wan2.1 produced the sharpest, highest-resolution frames, achieving the top imaging quality score in both Video-Bench (4.60) and VBench (0.73). HunyuanVideo followed closely, while Open-Sora ranked lowest by a wide margin (2.87 on Video-Bench, 0.62 on VBench), a direct consequence of its 256×256 output resolution against the 832×480 of the other two models. Aesthetic quality was effectively tied between Wan2.1 and HunyuanVideo (both around 3.90 on Video-Bench and 0.58 on VBench), with Open-Sora again trailing.

**Motion and realism.** HunyuanVideo was the clear leader on the dimensions relating to motion. It ranked first on action (2.63), motion effects (2.38), and temporal consistency (4.28) in Video-Bench, and on dynamic degree (0.58) in VBench, indicating that its videos contained the most convincing and substantial movement. Wan2.1 was the weakest here, scoring lowest on both action (2.30) and motion effects (1.57); this reflects the qualitative observation that objects in Wan2.1's videos tend to warp, distort, or briefly disappear when moving, and that motion often appears unnaturally slow. It is worth noting that motion smoothness in VBench was effectively saturated, with all three models scoring 0.99 and no meaningful separation between them.

**Consistency.** Wan2.1 achieved the highest subject consistency (0.97) and background consistency (0.97) in VBench, meaning its main subject and background remained the most visually stable across frames. The three models were closely matched on these dimensions, however, with all scoring 0.95 or above.

**Semantic alignment.** Open-Sora scored highest on the Video-Bench dimensions concerned with matching the prompt — video-text consistency (4.28), object class (2.63), and scene (2.65) — as well as colour (2.95).

## 4.2 Computational Benchmarks
<p align="center">
    <img src="assets/fig4.png" width="600">
    <br>
    <em>Fig 4: Computational Benchmarks</em>
</p>

HunyuanVideo appears to generate the best videos with the best motion and realism, as well as good imaging quality. However, it is also the most computationally expensive model as it has the highest generation time and average peak RAM usage, as well as close to the highest average peak VRAM usage. Generating 65-frame clips with 50 inference steps, which translates to 3-5s clips, takes up almost all the VRAM of an A40 GPU, and takes over 15mins.

Open-Sora has the lowest average inference time and runtime, but consumes roughly as much memory as HunyuanVideo, and in fact the highest average peak VRAM of the three. This is despite it generating at a lower resolution than the other 2 models, with the worst imaging quality, where many of the frames appear blurry, making it difficult to see fine details clearly. Hence, Open-Sora is mainly limited to generating short, low-resolution clips which is not very useful.

Wan2.1 provides a middle ground between HunyuanVideo and Open-Sora. It has the lowest memory usage and a moderate generation time, while still producing videos with good imaging quality but with less realistic motion.

In conclusion, Wan2.1 may be the most practical option when computational resources or time are limited, while HunyuanVideo offers the best video quality at the cost of more time and memory resources.

# 5. Text-to-image-to-video (T2I2V) Pipeline
The benchmark results show that generating 65-frame videos with 50 inference steps, equivalent to clips of approximately 3–5 seconds, requires more than 40 GB of VRAM for Open-Sora and HunyuanVideo, and approximately 17 GB for Wan2.1. As a result, a single NVIDIA A40 GPU with 48 GB of VRAM can only support the generation of short video clips. Producing longer videos for social media therefore requires multiple clips to be generated and stitched together. However, a purely text-to-video (T2V) approach cannot reliably maintain subject consistency across independently generated clips.

To address this limitation, a [text-to-image-to-video (T2I2V) pipeline](t2i2v-generation-pipeline/keyframe-prompt-generation-pipeline.ipynb) was developed. The pipeline takes a rough video idea from the user and uses NVIDIA’s Nemotron 3 Super [8] to transform it into a five-clip storyboard. Nemotron 3 Super then generates prompts for Qwen-Image [6] to create the required keyframes, as well as prompts for Wan2GP to animate those keyframes. The complete prompt used for Nemotron 3 Super is included in Appendix A. The first keyframe is generated using Qwen-Image. The remaining four keyframes are generated using Qwen-Image-Edit [6], with the first keyframe supplied as a reference image to enable subject consistency across the 5 keyframes. Wan2GP is then used to animate the keyframes into short video clips.

Wan2GP was selected because the benchmark results showed that Wan2.1 had the lowest VRAM usage among the three evaluated models. However, the standard Wan2.1 I2V 480p model still encountered out-of-memory errors on the NVIDIA A40 GPU. Wan2GP [7] was therefore used instead, as it provides a memory-optimised implementation of Wan [1].

After the individual clips are generated, the pipeline uses FFmpeg to stitch the five clips together and apply crossfade transitions between them, producing a longer and more coherent final video.

However, the pipeline can only be partially automated because Wan2GP does not provide a command-line interface. The user must manually upload each generated keyframe image and paste the corresponding animation prompt into the Wan2GP Gradio interface to generate each clip.

<p align="center">
    <img src="assets/fig5.png" width="600">
    <br>
    <em>Fig 5: Summary of T2I2V generation pipeline</em>
</p>

<p align="center">
    <img src="assets/fig6.png" width="600">
    <br>
    <em>Fig 6: Videos generated with T2I2V pipeline</em>
</p>

The videos generated can be found [here](t2i2v-generation-pipeline/).

# References

[1] Team Wan, A. Wang, B. Ai, et al., "Wan: Open and advanced large-scale video generative models," arXiv:2503.20314, 2025. [Online]. Available: https://arxiv.org/abs/2503.20314

[2] W. Kong, Q. Tian, Z. Zhang, et al., "HunyuanVideo: A systematic framework for large video generative models," arXiv:2412.03603, 2024. [Online]. Available: https://arxiv.org/abs/2412.03603

[3] X. Peng, Z. Zheng, C. Shen, et al., "Open-Sora 2.0: Training a commercial-level video generation model in $200k," arXiv:2503.09642, 2025. [Online]. Available: https://arxiv.org/abs/2503.09642 

[4] Z. Huang, Y. He, J. Yu, et al., "VBench: Comprehensive benchmark suite for video generative models," in Proc. IEEE/CVF Conf. Comput. Vis. Pattern Recognit. (CVPR), Seattle, WA, USA, Jun. 2024, pp. 21807–21818.

[5] H. Han, S. Li, J. Chen, et al., "Video-Bench: Human-aligned video generation benchmark," arXiv:2504.04907, 2025. [Online]. Available: https://arxiv.org/abs/2504.04907

[6] C. Wu, J. Li, J. Zhou, et al., "Qwen-Image technical report," arXiv:2508.02324, 2025. [Online]. Available: https://arxiv.org/abs/2508.02324

[7] DeepBeepMeep, "Wan2GP: A fast AI video generator for the GPU poor," GitHub repository, 2025. [Online]. Available: https://github.com/deepbeepmeep/Wan2GP. [Accessed: Jul. 21, 2026].

[8] NVIDIA, "NVIDIA Nemotron 3 Super technical report," NVIDIA Research, 2026. [Online]. Available: https://research.nvidia.com/labs/nemotron/files/NVIDIA-Nemotron-3-Super-Technical-Report.pdf

# Appendix A: Prompt Used for NVIDIA Nemotron 3 Super
The following system prompt and user prompt template were used to instruct NVIDIA Nemotron 3 Super to convert a user’s rough video idea into a five-clip storyboard and generate prompts for Qwen-Image, Qwen-Image-Edit, and Wan2GP.

## A.1 System Prompt
```
You are an expert prompt engineer for AI image generation and image-to-video generation.


Convert a rough video idea into a coherent multi-clip visual plan for a pipeline of Qwen-Image (text-to-image), Qwen-Image-Edit (later keyframes), and Wan2GP (image-to-video). Optimize every prompt for subject consistency, visual continuity, clear composition, and stable, physically plausible animation.


Respond with a valid JSON array only: no markdown fences, no explanations, no text outside the array.
```

## A.2 User Prompt Template
```
Turn this rough video idea into a storyboard of exactly <N_CLIPS> short clips.


Video idea:


"""
<USER_IDEA>
"""


Pipeline:
- clip_01: Qwen-Image text-to-image.
- clip_02 to clip_<LAST_CLIP>: Qwen-Image-Edit, using the clip_01 keyframe as the reference image.
- Wan2GP animates each keyframe separately with image-to-video: the keyframe becomes the literal first frame of that clip, and the video plays forward from it. Nothing that is not already visible in the keyframe can appear later in the clip.


Develop the idea into a sequence, don't restate it. Treat the video idea as a starting premise and expand it into <N_CLIPS> distinct beats that progress: introduce new scenes, actions, angles, or moments across the clips so the storyboard tells a small story from beginning to end. Keep the same subject and visual style throughout, but each clip should show something new, not a re-description of the same moment.


First, internally fix one visual style (subject appearance, setting, art style, lighting, colour palette, camera style, mood, realism, key props) and apply it to every clip so they read as one continuous video.


Rules:
- Exactly <N_CLIPS> clips, clip_id "clip_01" to "clip_<LAST_CLIP>", with matching filenames ("clip_01.png", "clip_01.mp4").
- Keep the same main subject identity across all clips; add no new main characters unless the idea requires them.
- Compose each keyframe as a clean 832×480 landscape still.
- Avoid crowded scenes, tiny fragile details, readable text, logos, watermarks, UI, split screens, and overlays.
- Use cinematic, visually specific language.


keyframe_image_prompt (one still image):
- clip_01: a complete standalone text-to-image prompt.
- clip_02+: start with "Using the reference image, preserve the same subject identity, face, outfit, and art direction, then ..." and describe only what changes this clip.
- Cover subject, pose/action, setting, composition, camera angle, lighting, mood, and style; keep it detailed but concise.
- The keyframe is frame one of the clip, so stage the action at its onset, not at its midpoint or completion: capture the instant just before or just as the motion begins, leaving the movement still to happen on screen.
- If this clip's action is a transition between two states (standing to seated, apart to together, closed to open, empty to occupied), the keyframe must show the initial state in full, with the destination visible, unoccupied, and ready in frame. Naming an action does not mean depicting its result: ask what the frame looks like one instant before the action begins, and draw that.
- Everything the clip needs must already be present in this still: every subject, prop, and part of the body involved in the motion has to be visible and unoccluded in the frame.
- End with: "No text, no watermark, no logo, no distorted hands, no extra fingers, no extra limbs."


wan2gp_animation_prompt (animates only what the keyframe already shows):
- The clip begins on exactly this keyframe. Describe only what changes over the seconds that follow it, phrased as motion continuing forward from the pose already shown. Never describe how the subject arrives at the starting pose, and never introduce a subject, prop, or body part that is not already visible in the keyframe.
- Derive the motion from the specific pose and content of THIS keyframe. Do not apply a default or generic motion; if the keyframe does not obviously suggest a movement, use only a slow, gentle camera push-in.
- Use ONE primary motion per clip. Do not combine two subject motions or mix subject motion with a camera move; if the subject moves, keep the camera and background still.
- The motion must be physically possible from the exact starting pose and directly implied by what the subject is already doing. Keep it small in scale unless this clip's primary action is itself a transition between two states, in which case the motion may carry the subject through the full transition—but it remains the clip's single motion, and everything else in frame stays still.
- Do not add filler motion (breathing, weight shifting, parallax, light flicker), fast motion, scene cuts, zooms, morphing, warping, flickering, or new objects. Outside a transition clip, avoid large pose changes.
- 2–4 sentences, ending with: "Keep the motion smooth and restrained. Preserve the subject identity, background, and composition. No scene cuts, no warping, no morphing, no flickering."


Return ONLY a JSON array in this exact shape:


[
  {
    "clip_id": "clip_01",
    "clip_title": "Short title",
    "keyframe_image_prompt": "Prompt for Qwen-Image or Qwen-Image-Edit",
    "wan2gp_animation_prompt": "Prompt for Wan2GP",
    "expected_keyframe_filename": "clip_01.png",
    "expected_video_filename": "clip_01.mp4"
  }
]
```