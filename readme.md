<!-- SECOURSES:START -->
<div align="center">

# ComfyUI WanVideoWrapper: Wan 2.1 and 2.2 Video Nodes

**Kijai's ComfyUI nodes for Wan video and related models such as MultiTalk, FantasyTalking and HuMo, with SECourses fixes for current ComfyUI versions.**

<a href="https://www.patreon.com/posts/105023709"><img src="https://img.shields.io/badge/Patreon-Get%20the%20files-F96854?style=for-the-badge&amp;logo=patreon&amp;logoColor=white" alt="ComfyUI Auto Installer: 1-Click Windows, Linux &amp; Cloud With Presets"></a>
<a href="https://furkangozukara.com/apps/comfyui-auto-installer-1-click-windows-linux-cloud-with-presets/"><img src="https://img.shields.io/badge/Guide-furkangozukara.com-0EA5E9?style=for-the-badge&amp;logo=readthedocs&amp;logoColor=white" alt="Guide on furkangozukara.com"></a>
<a href="https://www.youtube.com/watch?v=8cMIwS9qo4M"><img src="https://img.shields.io/badge/YouTube-SECourses-C50C0C?style=for-the-badge&amp;logo=youtube&amp;logoColor=white" alt="SECourses video tutorial on YouTube"></a>
<a href="https://discord.com/servers/software-engineering-courses-secourses-772774097734074388"><img src="https://img.shields.io/badge/Discord-Community-5865F2?style=for-the-badge&amp;logo=discord&amp;logoColor=white" alt="SECourses Discord community"></a>

</div>

> [!IMPORTANT]
> **This copy is made for SECourses Patreon members.** Get the 1-click installer, the files and every update from this Patreon post: **[ComfyUI Auto Installer: 1-Click Windows, Linux & Cloud With Presets](https://www.patreon.com/posts/105023709)**
>
> Not a member, or have a question about the SECourses files? Ask me through [the About page of furkangozukara.com](https://furkangozukara.com/about/).
>
> Original project: [kijai/ComfyUI-WanVideoWrapper](https://github.com/kijai/ComfyUI-WanVideoWrapper)

WanVideoWrapper by kijai runs Wan video models in ComfyUI with its own nodes. New models built around Wan often appear here before ComfyUI supports them itself, and block swapping lets large models run on smaller cards.

SECourses made three compatibility fixes in this fork: the audio models no longer need torchaudio, the FantasyPortrait models run on ONNX Runtime, and a check that failed on newer ComfyUI versions is guarded. The SECourses ComfyUI installer uses this version.

## 📺 Video tutorials

<table>
<tr>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=8cMIwS9qo4M"><img src="https://img.youtube.com/vi/8cMIwS9qo4M/maxresdefault.jpg" width="100%" alt="Make Any Photo Talk and Sing: MultiTalk Wan 2.1 Tutorial for Windows and Cloud GPUs (ComfyUI)"></a><br><a href="https://www.youtube.com/watch?v=8cMIwS9qo4M"><b>Make Any Photo Talk and Sing: MultiTalk Wan 2.1 Tutorial for Windows and Cloud GPUs (ComfyUI)</b></a><br><a href="https://furkangozukara.com/videos/turn-one-photo-into-a-talking-or-singing-video-multitalk-wan-2-1-full/">Chapters, notes and transcript</a></td>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=wgCtUeog41g"><img src="https://img.youtube.com/vi/wgCtUeog41g/maxresdefault.jpg" width="100%" alt="MultiTalk Upgraded for Wan 2.1: Pick Loyal or Animated, Then Make Any Photo Sing"></a><br><a href="https://www.youtube.com/watch?v=wgCtUeog41g"><b>MultiTalk Upgraded for Wan 2.1: Pick Loyal or Animated, Then Make Any Photo Sing</b></a><br><a href="https://furkangozukara.com/videos/make-a-photo-sing-and-talk-multitalk-for-wan-2-1-with-upgraded/">Chapters, notes and transcript</a></td>
</tr>
<tr>
<td width="50%" align="center" valign="top"><a href="https://www.youtube.com/watch?v=3BFDcO2Ysu4"><img src="https://img.youtube.com/vi/3BFDcO2Ysu4/maxresdefault.jpg" width="100%" alt="Wan 2.2 Is the King of AI Video Now: 8-Step Lightning LoRA Presets Tested"></a><br><a href="https://www.youtube.com/watch?v=3BFDcO2Ysu4"><b>Wan 2.2 Is the King of AI Video Now: 8-Step Lightning LoRA Presets Tested</b></a><br><a href="https://furkangozukara.com/videos/wan-2-2-vs-wan-2-1-same-prompt-huge-difference-in-ai-video-8-step/">Chapters, notes and transcript</a></td>
</tr>
</table>

## 📖 Guides on furkangozukara.com

- [ComfyUI Auto Installer: 1-Click Windows, Linux & Cloud With Presets](https://furkangozukara.com/apps/comfyui-auto-installer-1-click-windows-linux-cloud-with-presets/): ComfyUI auto installer that sets up Sage Attention, Triton, xFormers and Flash Attention in one click, with ready presets for image, video and lip sync models.
- [Wan 2.2 Local Video Generation Requirements and Setup Guide](https://furkangozukara.com/guides/wan-2-2-local-video-generation-guide/): Wan 2.2 local video generation requirements explained, with VRAM per model, supported GPUs, Windows software and the fastest 1-click SwarmUI and Wan2GP setups.
- [MultiTalk Levelled Up: New ComfyUI Workflows for Better Animation](https://furkangozukara.com/apps/multitalk-levelled-up-new-comfyui-workflows-for-better-animation/): MultiTalk turns a static image and audio into talking and singing videos; 4 new ComfyUI workflow categories give better animation at the same VRAM and speed.
- [Best Local AI Video Model 2026: MiniMax H3 vs LTX-2.5 vs Wan 2.2](https://furkangozukara.com/guides/best-local-ai-video-model-minimax-h3-ltx-2-5-wan-2-2/): One photo, one prompt, three models on our RTX 5090: MiniMax H3, LTX-2.5 and Wan 2.2 times, VRAM and frames, picks by VRAM, free ComfyUI and SwarmUI setup.
- [AI Video Generation and Animation Apps](https://furkangozukara.com/topics/ai-video/): Local and cloud AI video: Wan, FramePack, LTX, Ovi, CogVideoX, MiniMax H3, Henge video studio, talking avatars and lip sync, with 1-click installers and tutorials.

## 🧩 Related SECourses apps and posts

- **[Wan 2.2, FLUX Krea & Qwen Image Upgraded: Fast 8-Step Presets Tutorial](https://www.patreon.com/posts/136878117)**: Wan 2.2, Qwen Image, FLUX and FLUX Krea get new SwarmUI presets after a week of research, and new 8-step LoRAs make Wan 2.2 video and Qwen Image fast. ([guide](https://furkangozukara.com/apps/wan-2-2-flux-krea-qwen-image-upgraded-fast-8-step-presets-tutorial/))
- **[SwarmUI Latest Updates: Fibo 2.0, FastH3 Omni and New Presets](https://www.patreon.com/posts/173185208)**: SwarmUI update log with the four latest releases; V184 adds the Fibo 2.0, MOSS Image Edit and FastH3 Omni models and grows Amazing SwarmUI Presets to 84. ([guide](https://furkangozukara.com/apps/swarmui-latest-updates-fibo-2-0-fasth3-omni-and-new-presets/))
- **[SwarmUI Auto Installer & Ultimate Image and Video Model Downloader](https://www.patreon.com/posts/114517862)**: SwarmUI auto installer with extensions plus a unified AI models downloader for SwarmUI, ComfyUI, Automatic1111 and Forge, with 105 ready SwarmUI presets. ([guide](https://furkangozukara.com/apps/swarmui-auto-installer-ultimate-image-and-video-model-downloader/))

## ❓ Questions and answers

**How do I install WanVideoWrapper?**

Run the [SECourses ComfyUI installer](https://www.patreon.com/posts/105023709). It adds this fork and its requirements.

**Should I use the wrapper or native ComfyUI nodes for Wan?**

Its author recommends the native nodes when they support your model. Use the wrapper for models or features that ComfyUI does not have yet.

## 🔗 SECourses links

[Patreon](https://www.patreon.com/c/SECourses) · [furkangozukara.com](https://furkangozukara.com/) · [YouTube](https://www.youtube.com/@SECourses) · [Discord](https://discord.com/servers/software-engineering-courses-secourses-772774097734074388) · [Stable Diffusion and generative AI hub](https://github.com/FurkanGozukara/Stable-Diffusion) · [About Dr. Furkan Gözükara](https://furkangozukara.com/about/)

---

## Original project README

<!-- SECOURSES:END -->

# ComfyUI wrapper nodes for [WanVideo](https://github.com/Wan-Video/Wan2.1) and related models.


## Memory use update (again)

I've made everythign less reliant on torch.compile for VRAM efficiency, so things should work better even without it. Also figured workaround for some issues when using compile that made first run use drastically more VRAM, issue I battled with myself a lot.


## Update notification that can affect memory use in old workflows

In a recent update I changed how unmerged LoRA weights are handled:

Previously mostly due to my laziness they were always loaded from RAM when used, this was of course inefficient and also made using torch.compile for LoRA applying difficult, thus forcing a graph break when using unmerged LoRAs.

Now the LoRA weights are assigned as buffers to the corresponding modules, so they are part of the blocks and obey the block swapping unifying the offloading and allowing LoRA weights to benefit from the prefetch feature for async offoading. Downside is that this means if you did not use block swap, you will see increased memory use as the LoRAs are part of the model and all on VRAM.

If you use block swap, the LoRAs are swapped along the rest of the block, but the block size is now larger, this means you may have to compensate with couple of more blocks swapped.

Example situation: you use 1GB LoRA unmerged and swap 20 blocks on 14B model, we can divide the LoRA size by block count, single block grows by 25MB, 20 blocks grow by 500MB, so your VRAM usage would be 500MB more than before, to compensate you swap 2 more blocks.

### Unrelated other VRAM issue with torch.compile

After any update that modifies the model code and when using torch.compile it's common to run into issues with VRAM, this can be caused by using older pytorch/triton version without latest compile fixes, and/or from old triton caches, mostly in Windows. This manifests in the issue that first run of new input size may have drastically increased memory use, which can clear from simply running it again, and once cached, not manifest again. Again I've only seen this happen in Windows.

To clear your Triton cache you can delete the contents of following (default) folders:

`C:\Users\<username>\.triton`
`C:\Users\<username>\AppData\Local\Temp\torchinductor_<username>`


## Note: Due to the stupid amount of bots or people thinking this is some of video generation service, I've blocked new accounts from posting issues for now.

# WORK IN PROGRESS (perpetually)

# Why should I use custom nodes when WanVideo works natively?

Short answer: Unless it's a model/feature not available yet on native, you shouldn't.

Long answer: Due to the complexity of ComfyUI core code, and my lack of coding experience, in many cases it's far easier and faster to implement new models and features to a standalone wrapper, so this is a way to test things relatively quickly. I consider this my personal sandbox (which is obviously open for everyone) to play with without having to worry about compability issues etc, but as such this code is always work in progress and prone to have issues. Also not all new models end up being worth the trouble to implement in core Comfy, though I've also made some patcher nodes to allow using them in native workflows, such as the [ATI](https://huggingface.co/bytedance-research/ATI) node available in this wrapper. This is also the end goal, idea isn't to compete or even offer alternatives to everything available in native workflows. All that said (this is clearly not a sales pitch) I do appreciate everyone using these nodes to explore new releases and possibilities with WanVideo.

# Installation
1. Clone this repo into `custom_nodes` folder.
2. Install dependencies: `pip install -r requirements.txt`
   or if you use the portable install, run this in ComfyUI_windows_portable -folder:

  `python_embeded\python.exe -m pip install -r ComfyUI\custom_nodes\ComfyUI-WanVideoWrapper\requirements.txt`

## Models

https://huggingface.co/Kijai/WanVideo_comfy/tree/main

fp8 scaled models (personal recommendation):

https://huggingface.co/Kijai/WanVideo_comfy_fp8_scaled

Text encoders to `ComfyUI/models/text_encoders`

Clip vision to `ComfyUI/models/clip_vision`

Transformer (main video model) to `ComfyUI/models/diffusion_models`

Vae to `ComfyUI/models/vae`

You can also use the native ComfyUI text encoding and clip vision loader with the wrapper instead of the original models:

![image](https://github.com/user-attachments/assets/6a2fd9a5-8163-4c93-b362-92ef34dbd3a4)

GGUF models can now be loaded in the main model loader as well.

---
Supported extra models:

SkyReels: https://huggingface.co/collections/Skywork/skyreels-v2-6801b1b93df627d441d0d0d9

WanVideoFun: https://huggingface.co/collections/alibaba-pai/wan21-fun-v11-680f514c89fe7b4df9d44f17

ReCamMaster: https://github.com/KwaiVGI/ReCamMaster

VACE: https://github.com/ali-vilab/VACE

Phantom: https://huggingface.co/bytedance-research/Phantom

ATI: https://huggingface.co/bytedance-research/ATI

Uni3C: https://github.com/alibaba-damo-academy/Uni3C

MiniMaxRemover: https://huggingface.co/zibojia/minimax-remover

MAGREF: https://huggingface.co/MAGREF-Video/MAGREF

FantasyTalking: https://github.com/Fantasy-AMAP/fantasy-talking

FantasyPortrait: https://github.com/Fantasy-AMAP/fantasy-portrait

MultiTalk: https://github.com/MeiGen-AI/MultiTalk

EchoShot: https://github.com/D2I-ai/EchoShot

Stand-In: https://github.com/WeChatCV/Stand-In

HuMo: https://github.com/Phantom-video/HuMo

WanAnimate: https://github.com/Wan-Video/Wan2.2/tree/main/wan/modules/animate

Lynx: https://github.com/bytedance/lynx

MoCha: https://github.com/Orange-3DV-Team/MoCha

UniLumos: https://github.com/alibaba-damo-academy/Lumos-Custom

Bindweave: https://github.com/bytedance/BindWeave

Training free techniques:

TimeToMove: https://github.com/time-to-move/TTM

SteadyDancer: https://github.com/MCG-NJU/SteadyDancer

One-to-all-Animation: https://github.com/ssj9596/One-to-All-Animation

SCAIL: https://github.com/zai-org/SCAIL


Not exactly Wan model, but close enough to work with the code base:

LongCat-Video: https://meituan-longcat.github.io/LongCat-Video/


Examples:
---

WanAnimate:

https://github.com/user-attachments/assets/f370b001-0f98-4c4c-bcb5-cfad0b330697

[ReCamMaster](https://github.com/KwaiVGI/ReCamMaster):


https://github.com/user-attachments/assets/c58a12c2-13ba-4af8-8041-e283dbef197e


TeaCache (with the old temporary WIP naive version, I2V):

**Note that with the new version the threshold values should be 10x higher**

Range of 0.25-0.30 seems good when using the coefficients, start step can be 0, with more aggressive threshold values it may make sense to start later to avoid any potential step skips early on, that generally ruin the motion.

https://github.com/user-attachments/assets/504a9a50-3337-43d2-97b8-8e1661f29f46


Context window test:

1025 frames using window size of 81 frames, with 16 overlap. With the 1.3B T2V model this used under 5GB VRAM and took 10 minutes to gen on a 5090:

https://github.com/user-attachments/assets/89b393af-cf1b-49ae-aa29-23e57f65911e

---


This very first test was 512x512x81

~16GB used with 20/40 blocks offloaded

https://github.com/user-attachments/assets/fa6d0a4f-4a4d-4de5-84a4-877cc37b715f

Vid2vid example:


with 14B T2V model:

https://github.com/user-attachments/assets/ef228b8a-a13a-4327-8a1b-1eb343cf00d8

with 1.3B T2V model

https://github.com/user-attachments/assets/4f35ba84-da7a-4d5b-97ee-9641296f391e



