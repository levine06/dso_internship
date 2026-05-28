# dso_internship

The objective of the internship is to explore and evaluate open-source models to automatically generate videos in social media context.

## Benchmark Pipeline

A new benchmark script was added: `video_model_benchmark.py`.

It can be used to compare `open-sora`, `hunyuanvideo`, and `wan` under the same configuration.

Example usage:

```bash
python video_model_benchmark.py --output-dir benchmark_results --device cuda
```

If you have a reference video folder for FVD evaluation, pass `--reference-folder path/to/reference_videos`.

Replace the placeholder model IDs in `video_model_benchmark.py` with the correct Hugging Face or local model identifiers for your environment.
