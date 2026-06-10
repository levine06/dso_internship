# Video Generation Benchmark Pipeline

## Video Generation

`video-generation-pipeline.ipynb` is used to generate videos from the selected text prompts.

The prompts are stored in `test_prompts.csv`

The generated videos are saved in the `outputs/` folder.

## Evaluation

`evaluation-pipeline.ipynb` is used to evaluate the generated videos using Video-Bench and VBench.

The summarised evaluation scores are saved in:

- `evaluation/evaluation_per_video_scores.csv`
- `evaluation/evaluation_summary_scores.csv`

Detailed evaluation results can be found in:

- `evaluation/videobench_results/`
- `evaluation/vbench_results/`

For Video-Bench, the LLM-based reasoning outputs are stored in the history files inside `evaluation/videobench_results/`


