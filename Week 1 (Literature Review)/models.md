# Open-Source Video Generation Models


## Open-Sora 1.2
Developed by HPC-AI Tech, Open-Sora 1.2 is an open-source Sora-inspired video generation model focused on computational efficiency and accessibility for research use. Compared with newer large-scale models, it is more practical to experiment with on limited compute resources, though its generation quality and realism are generally lower.

### Core Architecture
- T5 text encoder for prompt embedding
- Hybrid 2D + 3D VAE
    - pretrained 2D VAE for spatial compression
    - trainable 3D VAE for temporal compression
- Spatial-Temporal Diffusion Transformer (STDiT) denoiser
    - separates spatial attention within frames and temporal attention across frames


## HunyuanVideo
Developed by Tencent, HunyuanVideo is currently one of the largest open-source video generation models at 13 billion parameters. It prioritises high generation quality, strong prompt understanding, and temporal consistency, outperforming smaller models in realism and motion quality, but at significantly higher computational cost.

### Core Architecture
- Multimodal Large Language Model (MLLM) text encoder + CLIP global text features
- Causal 3D VAE
    - compresses video directly across both spatial and temporal dimensions
- Full-attention Diffusion Transformer (DiT)
    - initially processes text and video separately before fusing them using full attention for stronger global consistency


## Wan 2.1
Developed by Alibaba, Wan 2.1 is an open-source video generation model family positioned between Open-Sora and HunyuanVideo, aiming to balance generation quality with computational efficiency. It offers stronger performance than efficiency-focused models while remaining more practical to deploy than extremely large-scale systems.

### Core Architecture
- Large text encoder for understanding and processing text prompts
- Spatiotemporal VAE for compressing video into a smaller latent representation
- Diffusion Transformer (DiT) denoising backbone
- Attention mechanisms for modelling spatial and temporal relationships across video frames