# 1. Video Generation Pipeline
## Model Parts
1. Text encoder
    - converts prompt into vector embeddings
    - e.g. CLIP text encoder, T5, LLM-based text encoder

2. Encoder & Decoder
    - Encoder compresses video into smaller latent as denoising raw video directly is very expensive
    - After diffusion, decoder converts compressed latent back into pixels
    - usually VAE and latest models employ spatial and temporal compression

3. Denoising network
    - Predicts the noise present in sample at current timestep
    - U-Net denoiser (e.g. stable diffusion) or Transformer denoiser (e.g. DiT, Sora-like architectures)

4. Scheduler
    - Uses the predicted noise from denoising network to determine how the sample should be updated at each timestep
    - e.g. DDPM, DDIM, Euler, DPM-Solver, PNDM

## Training Pipeline
1. Data preprocessing
    - raw videos + captions are cleaned and standardised to create a clean training video-text dataset
        - remove corrupt videos, resize videos, standardize FPS, split scenes using PySceneDetect, caption alignment etc
2. Train VAE or use pretrained VAE 
    - VAE learns video → latent representation as diffusion on raw pixels is too expensive
3. Pass all training videos through the encoder to create compressed latent videos which is used to train diffusion model
    - Diffusion model trains on latents not pixels
4. Text encoder converts prompts into embeddings which are used as conditioning info
5. Forward diffusion
    - Random noise is added to latent video representations according to scheduler noise schedule
6. Train denoiser (U-Net or transformer)
    - Denoiser learns to predict the added noise, using noisy latent, the timestep and text condition
    - denoiser learns the reverse diffusion process

## Inference Pipeline
1. Encode text prompt
2. Start with pure random noise
3. Reverse diffusion
    - Denoiser predicts noise at each timestep and scheduler computes the latent update step
    - Outputs a clean latent
4. Decode latent into video
    - VAE decoder converts the clean latent into the final video

# 2. Denoising Networks
## U-Net Denoisers
<p align="center">
  <img src="images/unet.png" alt="U-Net Architecture" width="700">
</p>

<p align="center">
    <em>Fig 1: U-Net architecture showing the encoder-decoder structure with skip connections for feature preservation.</em>
</p>

### Architecture
Encoder
- Repeated Conv + ReLU layers extract features and introduce non-linearities allowing the model to learn increasingly complex representations
- Downsampling to reduce spatial resolution

Skip Connections
- Passes intermediate feature maps from encoder to the decoder at the same resolution level
- Allows decoder features which are higher level to be combined with encoder features which contain more spatial information, improving reconstruction accuracy

Decoder
- Upsampling layers to increase spatial resolution
- Repeated Conv + ReLU layers progressively reconstruct output image by combining encoder and decoder features

### Limitations
U-Net is convolution-based which limits its ability to model long-range dependencies efficiently. Convolution kernels focus on local neighbourhoods, so relationships between distant objects within a frame or across widely separated frames must be propagated through multiple layers. This is less efficient compared to transformer architectures which use direct global attention. As a reslt, U-Net based models suffer from weaker global coherence, including poorer temporal consistency across frames, spatial consistency between distant regions and reduced scene semantic consistency.

## Transformer Denoisers
<p align="center">
  <img src="images/DiT.png" alt="Diffusion Transformer Architecture" width="700">
</p>

<p align="center">
    <em>Figure 2: Diffusion Transformer (DiT) denoising architecture.</em>
</p>

### Architecture
Tokenisation
- Splits latent representation into tokens
- Tokens are converted into vector embeddings for transformer proessing

Repeated Transformer Blocks
- Self-attention, cross attention and feed-forward layers are stacked repeatedly to progressively refine noisy latents toward the clean latent output

* Self-Attention
    - Allows latent video token to attend to every other token and exchange spatial and temporal info (full attention) during denoising
    - Improves global coherence as distant regions and frames can influence each other directly

* Cross-Attention
    - Allows latent video tokens to attend to text tokens derived from input prompt
    - Injects prompt conditioning into the denoising process to align generated content with imput prompt

* Feed-Forward Layers
    - Multi-layer perceptrons process attended token representations
    - Introduce non-linearity and refine learned features

### Advantages
Direct global attention enables efficient modelling of long-range dependencies, resulting in better temporal consistency, spatial consistency and scene semantic consistency.

Most recent state-of-the-art video generation models including Open-Sora, HunyuanVideo and Wan use transformer-based denoisers.