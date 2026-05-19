# 1. Architecture
A typical text-to-video pipeline consists of:
- Text encoder
- Latent encoder / decoder (VAE)
- Denoising network
- Scheduler
- Inference optimisation modules

Video generation has an extra temporal dimension unlike image generation, requiring the model to generate both visually realistic frames and coherent motion across time.
Key challenges include:
- Spatial Consistency: Object should remain visually consistent within frames
- Temporal Consistency: Objects should remain consistent across time
- Motion Realism
- Prompt Alignment
- High Computational and Memory Requirements due to larger tensors


