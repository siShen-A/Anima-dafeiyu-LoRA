# fish_v3 — Anima 角色 LoRA

基于 anima-aesthetic-v1.1（Qwen-Image 架构）训练的角色 LoRA，触发词 `dafeiyu`。

## 文件

- fish_v3.safetensors — 1000 步最终版（约 264 MB，rank 32）在releases的压缩包里
- samples/  用这个 LoRA 直出的样图
- loraset/    训练使用的素材图

## ComfyUI 参考工作流

UNETLoader anima-aesthetic-v1.1.safetensors
-> LoraLoaderModelOnly(fish_v3.safetensors, strength_model 1.0)
-> CLIPLoader(qwen_3_06b_base.safetensors, type=qwen_image)
-> VAELoader(qwen_image_vae.safetensors)
-> EmptySD3LatentImage 896x1600
-> KSampler(euler / simple, steps 28, cfg 5)
-> VAEDecode -> SaveImage

## 提示词

正向：`masterpiece, best quality, dafeiyu, 1girl, solo, full body, standing, looking at viewer, plain white background`

负向：`lowres, bad anatomy, bad hands, extra fingers, watermark, text, signature, worst quality, cropped, out of frame`

只给触发词就够了，不要补发色/服装/耳朵的描述——特征是模型从素材学出来的，堆词反而会互相挤掉。要换衣服或动作，只改对应那一项。

## 训练参数

- base: anima-aesthetic-v1.1
- network_module: networks.lora_anima
- network_dim 32 / network_alpha 16
- resolution 768，bucket 512-768
- steps 1000，save_every 200
- lr 1e-4，AdamW，bf16，sdpa，gradient_checkpointing
- seed 42

## 说明

- 全身构图靠画幅：1024x1536 会切头顶，896x1600 才画得全
- RTX5060ti 8GB单张约 50 秒（steps 28 / cfg 5）
- 尾巴：正面站直时整条收在裙后看不见，要露出来得给侧身角度（three quarter view）或 tail 词；但加了 tail 词裙子容易被染成深蓝，需要补 (beige skirt:1.5) 压回来，这两条会互相打架。
- 默认形象：并非常见女仆装形象，而是白色细吊带背心；米杏色及踝长裙这样的形象，详见samples\default.png

## 许可

本 LoRA 是 circlestone-labs/Anima 的衍生模型，沿用底模的 CircleStone Labs Non-Commercial License v1.2，仅限非商业使用。

分发或再分发时请保留同目录的 LICENSE-CircleStone.md 与 NOTICE.md（内含必须原样保留的署名声明）。

用本模型生成的图片可自行商用；受限的是权重本身以及基于它再微调的衍生模型。
