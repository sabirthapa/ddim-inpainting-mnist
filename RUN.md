Machine Specs:
- Environment: Google Colab GPU runtime
- OS: Linux (Colab default)
- CPU: Colab VM (2 vCPUs, shared)
- GPU: NVIDIA Tesla T4, 15 GB VRAM
- CUDA driver: 550.54.15
- CUDA version: 12.4
- RAM: ~12 GB (Colab)
- Python: 3.12.12
- PyTorch: 2.9.0+cu126


Train Command:

train(
    epochs=15,
    batch_size=128,
    lr=2e-4,
    steps=400,
    sample_every=400,
    sample_steps=50,
    center_box=12,
    dc_repeats=2,
    dc_fixed_z=True,
    pred="v",
    p2_k=1.0,
    p2_gamma=1.0,
    hole_weight=5.0,
    seed=42,
    clip_grad=1.0,
    ema_decay=0.999,
    warmup_steps=1000,
    self_cond=True,
    eta=0.0,
    coord_conv=True,
    grad_accum=1,
)

Sample Command:

sample_cmd(
    ckpt="outputs/inpaint/last.pt",
    n=16,
    steps=10,
    center_box=12,
    dc_repeats=2,
    dc_fixed_z=True,
    pred="v",
    self_cond=True,
    init_from_y=True,
    eta=0.0,
    coord_conv=True,
)


Evaluation Command:

eval_cmd(
    ckpt="outputs/inpaint/last.pt",
    batch_size=256,
    n_eval=500,
    steps=10,
    center_box=12,
    dc_repeats=2,
    dc_fixed_z=True,
    pred="v",
    self_cond=True,
    init_from_y=True,
    eta=0.0,
    coord_conv=True,
    seed=123,
)

Random seeds:

- Global seed: 42 for training
- Evaluation seed: 123

Deviations from defaults:

- epochs increased to 15
- eval and sample steps set to 10 (training diffusion steps kept at 400)