# Open-Source Video Generation Models

## Open-Sora 1.2
Developed by HPC-AI Tech, Open-Sora 1.2 is an open-source Sora-inspired video generation model focused on computational efficiency and accessibility for research use. Compared with newer large-scale models, it is more practical to experiment with on limited compute resources, though its generation quality and realism are generally lower.

### Core Architecture

<p align="center">
  <img src="images/open-sora_architecture.png" alt="Open-Sora Architecture" width="400">
</p>

<p align="center">
    <em>Figure 1: Open-Sora diffusion transformer architecture</em>
</p>

#### Text Encoder
T5 text encoder
- Converts text prompts into semantic embeddings for conditioning video generation

#### Latent Video Compression
Hybrid 2D + 3D VAE
- Pretrained 2D VAE from SDXL with 84m parameters which compresses each frame spatially
- Trainable 3D VAE based on Magvit-v2 with 300m parameters for temporal compression

#### Denoising Backbone
Spatial-Temporal Diffusion Transformer (STDiT)
- Spatial attention: allows tokens to attend to other tokens in the same frame
- Temporal attention: allows tokens to attend to other tokens at the same spatial position across different frames
- Cross-attention: injects text conditioning to guide generation

#### Generation Process
Diffusion denoising
- Progressively removes noise from latent video representations over multiple timesteps


## HunyuanVideo
Developed by Tencent, HunyuanVideo is currently one of the largest open-source video generation models at 13 billion parameters. It prioritises high generation quality, strong prompt understanding, and temporal consistency, outperforming smaller models in realism and motion quality, but at significantly higher computational cost.

### Core Architecture

<p align="center">
  <img src="images/hunyuan_architecture.png" alt="HunyuanVideo Architecture" width="700">
</p>

<p align="center">
    <em>Figure 2: Architecture of HunyuanVideo</em>
</p>

#### Text Encoding
MLLM text encoder + CLIP global text features
- MLLM has more robust alignment between text embeddings and visual features than T5
- CLIP provides global semantic guidance by summarising overall prompt meaning

#### Latent Video Compression
**Causal 3D VAE**
- Causal design: frame *t* depends only on current and previous frames
- VAE is trained from scratch using L1 reconstruction loss, KL loss, LPIPS perceptual loss and adversarial GAN loss

#### Denoising Backbone
Full-attention Diffusion Transformer (DiT)

<p align="center">
<img src="images/hunyuan_diffusion_backbone.png" alt="HunyuanVideo Diffusion Backbone Architecture" width="700">
</p>

<p align="center">
    <em>Figure 3: Architecture of HunyuanVideo's diffusion backbone</em>
</p>

- Full self-attention: allows each token to attend to all other tokens directly 
    - Better global modelling than Open-Sora's divided spatiotemporal attention but higher computational cost

- Dual-Stream → Single-Stream transformer
    - Early transformer blocks process text and video tokens separately
    - Later blocks merge both streams for joint processing
    - Enables each modality to learn its own appropriate modulation mechanisms without interference, capturing complex interactions between visual and semantic information

- Rotary Position Embedding (RoPE) 
    -  Supports multi-resolution, multi-aspect ratio, and varying duration generation

#### Generation Process
Flow Matching
- Learns a continuous transformation from noise to clean video latents
- More efficient than traditional DDPM iterative denoising


## Wan 2.1
Developed by Alibaba, Wan 2.1 is an open-source video generation model family positioned between Open-Sora and HunyuanVideo, aiming to balance generation quality with computational efficiency. It offers stronger performance than efficiency-focused models while remaining more practical to deploy than extremely large-scale systems.

### Core Architecture

<p align="center">
  <img src="images/wan_architecture.png" alt="Wan Architecture" width="700">
</p>

<p align="center">
    <em>Figure 4: Architecture of Wan T2V</em>
</p>

#### Text Encoder
umT5 text encoder
- Understands Chinese and English prompts

#### Latent Video Compression
Wan-VAE (3D causal VAE)
- Compresses video using 4×8×8 spatiotemporal compression
- Causal design: frame *t* depends only on current and previous frames
- Trained using staged 2D → 3D VAE training, followed by GAN fine-tuning
- Feature caching improves long-video inference efficiency

#### Denoising Backbone
Diffusion Transformer (DiT)

<p align="center">
<img src="images/wan_transformer_block.png" alt="Transformer block of Wan" width="400">
</p>

<p align="center">
    <em>Figure 5:  Transformer block of Wan</em>

- Patchifies latent video into token sequences using 3D convolution
- Uses full spatiotemporal self-attention for global video modelling
- Cross-attention injects text conditioning from umT5
- Timestep embeddings condition denoising progression

#### Generation Process
Flow Matching
- Learns a continuous transformation from noise to clean video latents
- More efficient than traditional DDPM iterative denoising
