# HoloCortex

**Run local AI on Windows and find the fastest settings for your GGUF model.**

HoloCortex tries different CPU and GPU settings on your computer, shows the results side by side and saves a profile for each model. You can use the same app to chat, work with documents or build a small website.

**[Download HoloCortex 2.0.4 for Windows x64](https://github.com/Alien14793/HoloCortex/releases/download/v2.0.4/HoloCortex_Demo_2.0.4_Setup_EN_x64.exe)** · [Auto-tune demo (32-second MP4)](https://github.com/Alien14793/HoloCortex/raw/refs/heads/main/HoloCortex-Auto-Tune-2.0.4.mp4) · [Release notes](https://github.com/Alien14793/HoloCortex/releases/tag/v2.0.4)

English interface · Windows 10 and 11 x64 · Unsigned beta · [Italian edition 2.0.3](README.it.md)

[![HoloCortex 2.0.4 home screen with shortcuts for websites, writing, documents, code, study and chat](HoloCortex-2.0.4-Home.png)](https://github.com/Alien14793/HoloCortex/raw/refs/heads/main/HoloCortex-Auto-Tune-2.0.4.mp4)

## Try it with a model you already have

1. **Install.** Leave **Automatic (recommended)** selected. Setup checks your hardware and downloads Python, libraries and a compatible llama.cpp engine. You need an internet connection during setup. Model weights are optional and separate.
2. **Open a model.** Select **Models → Open a file** and choose a local GGUF. If you need a model, use **Recommended models** or choose the optional download during setup. Check the file size and license first.
3. **Measure performance.** Close demanding apps, save your work and choose **Auto-tune → Start**. The active model stops while HoloCortex loads the selected one several times. Large models can take several minutes.
4. **Compare runs.** Open **Show results**. HoloCortex saves a compatible profile without changing the GGUF file. Select **Start model → Chat** and try a question you know the answer to.

Already using the Italian edition? Version 2.0.4 installs separately. Your earlier chats, preferences and profiles stay in 2.0.3. Open your existing GGUF again to avoid a second download.

## How Auto-tune chooses a profile

[Watch the 32-second walkthrough](https://github.com/Alien14793/HoloCortex/raw/refs/heads/main/HoloCortex-Auto-Tune-2.0.4.mp4) to see the English interface during a real CPU-only run. The video condenses the wait between tests. It uses SmolLM2 135M on Linux with a two-thread test profile and a 16,384-token context. Your results will depend on your hardware, model, context and other running apps.

| Configuration | Prompt (tokens/s) | Generation (tokens/s) | Estimated reply time |
| --- | ---: | ---: | ---: |
| **Original settings, 2 threads** | **301.8** | **52.61** | **10.3 s** |
| 1 thread | 182.4 | 28.25 | 18.5 s |
| 2 threads, batch size 1,024 | 299.5 | 55.02 | 9.9 s |

**Why did it keep the original settings?** The larger batch cut the estimate by about 3.9%. Auto-tune keeps a working baseline unless another configuration improves the estimate by at least 5%. The result banner calls the selected profile “fastest” even when a small improvement falls under this threshold. Check the table for the raw figures.

**Typical reply** estimates the time to process 800 input tokens and generate 400 output tokens. Initial loading time is separate. Longer documents put more weight on prompt processing. Longer answers put more weight on generation speed.

Setup chooses an engine. Auto-tune then tests settings for that engine and model, which can include thread counts, batch sizes and how much work goes to the GPU. After changing hardware or engine, select **Models → More → Run auto-tuning again**. A profile for a larger context can also work at a smaller context.

## What to try next

| Task | Where to start |
| --- | --- |
| Ask questions about a file | **Settings → Documents → Upload a file** |
| Preview a web page | **Home → Build a website** |
| Work with a team of assistants | **Home → Create your first project** or **Move to project** in chat |
| Write and test Python | **Home → Code** or **Skills → Programmer** |
| Choose an assistant or adjust its instructions | **Settings → Behavior** |
| Make a smaller copy of a model | **Models → More → Compress model** |

### Check how well a model reads a document

Upload the [sample repair shop policy](esempi/workshop.txt) and ask the following question.

> Can I collect my device on Saturday without an appointment? What is the diagnostic fee? How many days will the repair take? Quote the sentence behind each answer.

The file says Saturday pickups require an appointment and the diagnostic fee is CHF 25. It gives no repair time. A useful answer should flag that gap.

HoloCortex accepts PDF, DOCX, plain text, Markdown, CSV and code files up to 40 MB each. Text recognition and passage selection can miss details. Check names, amounts and dates against the original.

### Build a website or test code

Try **Build a website → Balanced**. Describe the page, select **Find a model** and choose one assistant or a team. For example, ask for a repair shop page with a price list, Saturday pickup rules and a mobile layout. Review the preview and ask for a specific change.

For Python tasks, you can review the code, run tests, inspect output and request fixes. **Read generated code and package installation requests before approving them.** Start with sample files and keep confirmation enabled. Generated programs can affect your computer.

### Reduce model size

Compression creates a new file and can reduce answer quality. Keep the original GGUF, leave room for temporary files and test both copies with the same questions. If your model already fits, try auto-tuning first.

## Setup and troubleshooting

| Situation | What to do |
| --- | --- |
| Choosing an engine | Automatic setup selects a compatible llama.cpp build for NVIDIA CUDA, Vulkan or CPU. If CUDA fails its startup check, setup can try Vulkan and then CPU. |
| Setup stopped | Check free space and connectivity. Open **Start → HoloCortex Demo 2.0.4 → Repair**. The setup log is in `logs\install.log`. |
| Graphics acceleration fails | Use **Set up CPU only** in the same Start menu folder. |
| A model runs out of memory | Close heavy apps, reduce the context length under **Settings** or try a smaller model. |

### Data and connectivity

After setup and model download, ordinary local chat works offline. Web searches, downloads and some generated pages or programs use the network.

The English demo installs in `%LOCALAPPDATA%\Programs\HoloCortexDemo204`. Chats, extracted text and profiles are readable files under `data`. Anyone with access to that directory can read them. Uninstalling keeps personal data and models.

See **Settings → Credits and licenses**, the [third-party notices](THIRD_PARTY_NOTICES.md) and each model’s own license. This repository distributes the compiled demo and documentation. The app source, model weights, experimental B24 engine and always-on desktop assistant are outside this release.

### Testing and installer verification

The English build was checked with 10 simulated hardware profiles and 11 simulated setup scenarios. The English interface, chat and tuning were tested on Linux. **A native Windows test of the English installer is still pending.** The earlier Windows 11 test on a Ryzen 7 8700F with 32 GB RAM and an RTX 5060 Ti 8 GB used the Italian 2.0.3 installer.

The installer is unsigned. Windows may show an unknown publisher warning. To compare your copy with the published build, run this in PowerShell from your download folder.

```powershell
Get-FileHash .\HoloCortex_Demo_2.0.4_Setup_EN_x64.exe -Algorithm SHA256
```

Expected SHA-256

`7f77e1533e911bdd2debc8ed9ce438714e7d8cb70c5042dafda7de7c597c02b8`

[Download the English quickstart](https://github.com/Alien14793/HoloCortex/releases/download/v2.0.4/HoloCortex_2.0.4_EN_Quickstart.md) · [Previous English manual for the Italian interface](https://github.com/Alien14793/HoloCortex/blob/f0166d837ce2ebdcc13d593730f70a4309eda739/README.md)

## Share your results

[Open an issue](https://github.com/Alien14793/HoloCortex/issues/new) with your CPU, RAM, GPU, VRAM, Windows version, model filename, context size and the before-and-after figures from **Show results**. Did the answers stay useful? If something failed, include the steps to reproduce it. Remove personal paths, private messages and documents before sharing.

## My story

### Why I built HoloCortex

**How can I support my family and be there more often for my wife and our children?**

I live in Switzerland and I’m a father of two. My wife has multiple sclerosis. When I worked lunch and dinner shifts in a restaurant kitchen, it was hard to be there for her on treatment days and look after the kids.

I left the restaurant industry to find hours that worked better for our family. I also took temporary jobs as an electrician’s assistant. All the while, I was looking for a way to build something of my own that I could work on from home.

I picked up a habit while repairing phones and computers. Before I replace a part, I find out what’s causing the problem. I took the same approach to AI.

I had a Ryzen 7 8700F, 32 GB of RAM and an RTX 5060 Ti with 8 GB of video memory. A new computer would have been a major expense. I wanted to see how far I could get with the one I had.

My goal was to run a model with over 100 billion parameters at **20 tokens per second** and get useful answers.

In one experiment with GPT-OSS-120B, I saw nearly **37 tokens per second**. Then I read the output. After the first few words, the model just kept repeating two asterisks.

**Now I read the answer first. Then I check the speed.**

With Qwen 35B in Q4_XL format, I only reached about **34 tokens per second** after tuning. Same PC, same file. That’s why I wanted two buttons in HoloCortex, **Auto-tune** and **Show results**.

Those figures come from my own tests. The experimental GPT-OSS-120B engine is separate from this demo. Each computer needs testing with the model you plan to use.

I hope HoloCortex can become my livelihood and give me more time with my wife and our kids. I also hope it saves someone the cost of a new computer.

**What have you been able to do with the PC you already own?**
