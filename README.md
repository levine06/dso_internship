# Week 1 Literature Review
- Understanding the video generation pipeline
- Comparing denoising architectures used in modern generative models
- Researched commonly used benchmark metrics for evaluating video generation models
- Exploration of state-of-the-art open-source video generation models
- Downloaded and set up 3 open-source video generation models: open-sora, hunyuanvideo and wan

## Challenges
- glibc 2.32 not found compatibility error when setting up open-sora because some packages needed newer system libraries than the default versions available on the server
- Faced multiple installation errors from downloading `flash-attn`. Resolved by using a compatible pre-built wheel instead of building it from source


# Week 2
- Built an automated benchmarking pipeline to test a fixed set of prompts across the 3 models
- Implemented logging for total runtime, inference time, peak RAM usage and peak VRAM usage
- Looked into the GitHub repositories/documentation for VBench and Video-Bench to understand how they can be integrated for video quality evaluation

## Challenges
- Separating model loading time from actual inference time
    - To isolate inference time, I added timing markers inside generation scripts of each model
- Measuring VRAM usage
    - Initially attempted to measure by tracking model processes and child processes using `nvidia-smi` but processes cannot be seen
    - Switch to measuring the baseline memory usage first then measuring the total memory usage using`nvidia-smi`during generation, then subtracting baseline memory usage from peak memory usage

## Limitations
- Model is loaded again for every video as pipeline starts a new python process for every prompt
    - possible fix: modify generation script to accept a csv file with all prompts so model only needs to be loaded once before generating all videos
- The 3 open-source models do not all support the same output resolution. This creates unfairness when comparing runtime, memory usage and output quality
    - Wan’s lowest supported  resolution is 480p, hunyuan supports custom resolution, so it was configured to match Wan at 480p
    - Open-sora only supports 256 or 768p but could only run 256p


# Week 3
- Built a script that automatically sorts the generated videos into the required datastructure of Video-Bench for automatic evaluation, and then runs the evaluation commands

## Challenges
- Could not get video-bench to output evaluation scores as there were multiple bugs in their code
    - a variable was used before it was defined in VideoTextAlignment.py
    - naming inconsistency in their code
        - evaluate.py uses the key “video-text consistency” while prompt_dict.py uses the key “overall_consistency”, causing KeyError


# Week 4
- Automatically sort generated videos into folders based in the dimensions they are supposed to be evaluated on, and run terminal commands to evaluate the videos