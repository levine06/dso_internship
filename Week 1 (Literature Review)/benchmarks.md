# Benchmarks
Evaluating video generation models for social media applications requires benchmark metrics that assess computational efficiency, generation quality, prompt alignment, and real-world performance.

## 1. Computational Efficiency
Evaluates the practicality of deploying video generation models in real-world scenarios.

1. Memory Consumption
    - Measures peak RAM or VRAM usage during video generation
    - Indicates the minimum hardware requirements needed to run the model
    - Important for assessing deployment feasibility and cost

2. Inference Throughput
    - Measures the number of videos or frames generated per unit time on standardised hardware
    - Reflects the production capacity of the model
    - Important in social media contexts where fast content creation is often required

3. Generation Time    
    - Measures the time taken to generate a single video output
    - Social media contexts are often time-sensitive, as trends and events evolve rapidly

## 2. Generation Quality
Evaluates the video and technical quality of the generated videos, such as visual realism, motion smoothness and temporal consistency. High-quality videos are generally more engaging and credible to audiences, while content that is obviously AI-generated may perform worse in contexts where viewers are sensitive to AI usage. However, complete indistinguishability from human-created content is not always necessary, as some videos may intentionally adopt a stylised and clearly AI-generated aesthetic.

1. Fréchet Video Distance (FVD)
    - Measures the statistical similarity between generated and real video feature distributions
    - Evaluates overall realism and perceptual quality

2. Mean Opinion Score (MOS)
    - Human evaluators rate perceived realism, visual quality and overall appeal
    - Captures subjective quality aspects that automated metrics may miss

## 3. Prompt Alignment
Evaluates how accurately the generated video reflects the intended prompt, message, or branding requirements.

1. CLIP Score
    - Measures alignment between the text prompt and generated video content

2. Style Consistency Metrics
    - Measures consistency of visual style throughout the generated video
    - Relevant for maintaining branding and aesthetic coherence in social media campaigns

## 4. Real-World Performance
Evaluates how well the generated video is received by audiences and how effectively it fulfils its intended purpose, such as driving engagement or achieving advertising objectives.

1. Expert Evaluation
    - Expert social media content creators evaluate virality potential, advertisement effectiveness, or overall content quality

2. Engagement Metrics
    - Measures views, likes, shares, comments
    - For advertising videos, measure click-through rates, conversions, or sales outcomes

3. A/B Preference Testing
    - Users compare two generated videos and select the preferred output
    - To identify patterns that better capture audience attention


# Evaluation Methodology
- VBench framework for automated evaluation of video generation quality, temporal consistency, motion realism, and prompt alignment
- Computational benchmarking for memory consumption, inference throughput and generation time
- Human evaluation using MOS, A/B preference testing or expert assessment
- Real-world performance analysis using engagement metrics or marketing performance
 