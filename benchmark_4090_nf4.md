# FluxRT Benchmark Report

## Configuration

```json
{
  "default_prompt": "Turn this into art.",
  "default_steps": 2,
  "default_seed": 52,
  "models_path": "FLUX.2-klein-4B",
  "int8_models_path": "FLUX.2-klein-4B-int8",
  "resolution": {
    "height": 320,
    "width": 576
  },
  "compile_models": true,
  "enable_spatial_cache": true,
  "enable_int8_quantization": false,
  "target_fps": null,
  "interpolation_exp": 2,
  "use_reference_image": false,
  "logging": false,
  "enable_nf4_quantization": true
}
```

> **Quantization:** NF4 (bitsandbytes 4-bit) enabled via `--nf4` flag. `torch.compile` is disabled on this path.

## Hardware Information

```json
{
  "platform": "Linux-7.0.4-100.fc43.x86_64-x86_64-with-glibc2.42",
  "python": "3.12.13",
  "cpu": "Intel(R) Core(TM) i9-14900HX",
  "cpu_cores_logical": 32,
  "gpu": [
    {
      "name": "NVIDIA GeForce RTX 4090 Laptop GPU",
      "vram_gb": 15.55,
      "cc": "8.9"
    }
  ]
}
```

## Results

| Dynamic Area | Processing Time (s) | FPS |
|-------------:|--------------------:|----:|
| 0% | 0.2446 | 16.37 |
| 10% | 0.3625 | 11.68 |
| 25% | 0.4734 | 8.97 |
| 50% | 0.8590 | 5.30 |
| 75% | 0.6034 | 8.53 |
| 90% | 0.8431 | 6.06 |
| 100% | 0.8822 | 5.69 |

**End-to-end latency:** 0.0004 s

**Reserved GPU memory:** 8.4688 GB