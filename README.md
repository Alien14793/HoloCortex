**English** · [Italiano](README.it.md)

# HoloCortex

**Find out what AI can do on the PC you already own.**

HoloCortex helps you choose a local AI model, test how it runs on your Windows PC and use it in a chat or project. Start with a GGUF model you already have, or describe the job and let the app suggest a model that fits your computer.

**Demo 2.0.3 · Windows 10 and 11 x64 · Italian interface · No automatic expiry**

**[Download HoloCortex for Windows x64](https://github.com/Alien14793/HoloCortex/releases/download/v2.0.3/HoloCortex_Demo_2.0.3_Setup_Auto_x64.exe)** · [English user guide (PDF)](https://github.com/Alien14793/HoloCortex/releases/download/v2.0.3/HoloCortex_Demo_Guide_EN.pdf) · [Release 2.0.3](https://github.com/Alien14793/HoloCortex/releases/tag/v2.0.3)

> The unsigned beta installer is about 1.4 MB. It downloads the components during setup. AI models are optional and downloaded separately. The Italian labels below match the buttons in the app.

![Home screen with six task types](immagini/inizio.png)

I recommend trying **Autotaratura** (Auto-tune) first. You can find out whether changing how your PC runs the same model makes it faster. Open **Mostra le prove** (Show results) to see how each configuration performed and why HoloCortex picked one.

[Setup](#setup) · [First chat](#first-chat) · [Auto-tuning](#auto-tuning) · [Projects](#projects) · [Documents](#documents) · [Compression](#compression) · [Troubleshooting](#troubleshooting) · [My story](#my-story)

## What you can do

| Your goal | Where to start |
| --- | --- |
| Check which models fit your PC | **Le AI** (Models) and **Regolazioni → Il tuo PC** (Settings → Your PC) |
| Write a letter, translate or study | **Abilità** (Skills) to choose or create a persona |
| Chat with a downloaded model | **Le AI → Altro → Chat veloce** (Models → More → Quick chat) |
| Find faster settings | **Le AI → Autotaratura → Comincia** (Models → Auto-tune → Start) |
| Ask questions about an invoice or manual | **Regolazioni → Documenti → Carica un file** (Settings → Documents → Upload a file) |
| Build a web page and preview it on mobile | **Inizio → Creare un sito** (Home → Create a website) |
| Write and test Python code | **Inizio → Programmare** (Home → Code) or **Abilità → Programmatore** (Skills → Programmer) |
| Divide work between assistants | **Crea il primo progetto** (Create your first project) or **Porta in un progetto** (Turn a chat into a project) |
| Make a smaller model copy | **Le AI → Altro → Rendila più leggera** (Models → More → Make it smaller) |
| Inspect a GGUF file or copy launch settings | **Regolazioni → Per esperti** (Settings → Advanced) |

## Setup

Use a Windows 10 or 11 PC with a 64-bit Intel or AMD processor. You can start with the CPU alone. RAM, graphics memory and disk requirements depend on the model and how much text you want it to keep in context.

1. **Run the installer.** Close any earlier copy of the demo first. **Il tuo PC** (Your PC) shows the processor, RAM, graphics card, detected video memory and available disk space.
2. **Leave Automatico** (Automatic) selected for your first run. HoloCortex chooses a llama.cpp build based on your hardware and driver. You can also select NVIDIA CUDA, Vulkan or **Solo CPU** (CPU only).
3. **Choose whether to download a model.** The optional **Scarica anche** (Also download) checkbox shows the suggested model and its approximate size. It starts unchecked. Skip it if you already have a GGUF file.
4. **Click Installa** (Install). Stay online and leave the setup window open. The installer sets up Python 3.12, the libraries and the engine in the demo folder. Component downloads can exceed 800 MB on NVIDIA systems. Models can add several gigabytes.
5. **Check the result.** The final screen lists the engine that passed its startup check and the status of any requested model download. Select **Apri HoloCortex Demo** (Open HoloCortex Demo).

### How HoloCortex chooses an engine

| llama.cpp build | When it is used |
| --- | --- |
| **NVIDIA CUDA** | Compatible NVIDIA GPUs and drivers. This installer offers CUDA 12.4 and 13.5 builds. |
| **Vulkan** | Compatible AMD, Intel and NVIDIA GPUs. Setup also tries Vulkan if the CUDA startup check fails. |
| **Solo CPU** | PCs without usable GPU acceleration, or when the Vulkan startup check fails. |

Setup selects one build at a time. A GPU build can share work between the CPU and GPU. The split depends on the model, available memory and supported engine features. This demo uses llama.cpp release `b13876`.

## First chat

**Already have a file?** Go to **Le AI → Apri un file** (Models → Open a file) and choose the `.gguf` file. Keep all parts of a split model in the same folder. The advanced view also lets you add a model folder.

**Need a model?** Open **Le AI → AI consigliate** (Recommended models) or search Hugging Face. Review the variants, file sizes and license. A small chat model, often labeled *Instruct*, is a good starting point. The app can resume interrupted downloads when the server supports it.

1. Click **Accendi** (Start model) and wait until the model is ready.
2. Open **Chat → Nuova chat** (New chat). Use **Cambia AI** (Switch model) to pick another model.
3. Try a question you can check. “I have appointments at 2 pm, 9 am and 11 am. Put them in order and tell me how long it is from the first to the last. Answer in English.”
4. Look for 9 am, 11 am and 2 pm, with a five-hour interval. Notice the wait before the first word and the generation speed shown at the end.
5. Use **Spegni** (Stop model) to free memory. You can reopen, rename, export saved chats as Markdown or delete them.

If a persona keeps replying in Italian, edit its instructions in **Regolazioni → Come si comporta → Modifica** (Settings → Behavior → Edit), or create your own English-language persona. The model must support English.

## Auto-tuning

Setup selects the engine. You start auto-tuning separately for the model you want to use.

1. Save your work and close games or other demanding programs. Tuning stops the active model and loads the selected model several times.
2. If you need a specific context size, set it in **Regolazioni → Quanto testo ricorda** (Settings → Context length). Otherwise leave **Automatico** selected.
3. In **Le AI**, click **Autotaratura** on the model card, then **Comincia**. Large models can take several minutes. You can cancel the test.
4. Open **Mostra le prove** (Show results) to compare runs. The next time you start the model, HoloCortex automatically applies a compatible saved profile.
5. After changing hardware, engine or context, check the saved profile. Use **Altro → Ripeti l’autotaratura** (More → Run auto-tuning again) to retest. A profile for a larger context can be reused at a smaller size.

### Reading the results

- **Legge** (Reads) measures input tokens processed per second. It matters when you supply a long document.
- **Scrive** (Writes) measures output tokens generated per second. A token can be a word, part of a word or punctuation.
- **Risposta tipo** (Typical response) estimates how long it takes to read 800 tokens and write 400 using the measured rates. Lower is better. Initial model loading time is separate.

This example comes from a CPU-only test of the demo backend on Linux with SmolLM2 135M and a configured context of 16,384 tokens. It illustrates the selection method. Measure your own model on your own hardware.

| Configuration | Reads, tokens/s | Writes, tokens/s | Typical response |
| --- | ---: | ---: | ---: |
| Starting settings | 329.0 | 13.73 | 31.6 s |
| **7 CPU threads** | **579.7** | **66.20** | **7.4 s** |
| 7 threads and blocks of 1,024 | 752.6 | 33.82 | 12.9 s |

The last configuration reads fastest. The middle one writes almost twice as fast as the last and finishes the combined task sooner. That is why HoloCortex picked it. If the starting settings work and the estimated improvement is under 5%, the app keeps the starting settings.

Depending on your PC, auto-tuning can test CPU thread counts, input batch sizes and how layers are split between GPU and system memory. Mixture-of-experts (MoE) models activate only some groups of weights, called experts, for each token. Compatible engines can also test where to keep those experts.

**The GGUF file stays unchanged.** To check whether the model handles your work well, compare answers to the same questions as well as speed.

## Projects

On **Inizio** (Home), choose **Crea il primo progetto** (Create your first project) or **Nuovo progetto** (New project). The wizard asks what you want to do, how important speed is and what the result needs to include. You can also describe the task in your own words.

![Choosing a task for a project](immagini/progetto.png)

For a repair shop website, choose **Creare un sito**, then **Una via di mezzo** (Balanced). Describe the job, attach a file if needed and click **Trova l’AI giusta** (Find the right AI). HoloCortex reviews available models and may suggest a download. You can change the selection before clicking **Crea il progetto** (Create project).

### One assistant or a team

You can give the entire job to one assistant or split it into roles. For example, one assistant writes the copy and the next builds the page. An optional coordinator can organize and review the work. Assistants take turns. HoloCortex keeps one model active at a time and can switch models between tasks.

- Click an assistant’s name to change its instructions, model or settings.
- Choose **Aggiungi** (Add) to assign another role. Project documents are shared across assistants.
- Already working in a chat? Choose **Porta in un progetto** to continue in a project.

### From a prompt to a web page

Try this in a project or in **Abilità → Creatore di siti** (Skills → Website creator).

> Create a single page in English for a phone and computer repair shop. Include three services, opening hours and a button to request a quote. Make the button visible immediately on mobile. Put the CSS and JavaScript in the same HTML file. Use sample data only.

When the app recognizes HTML, open **Anteprima sito** (Website preview). Check the desktop, tablet and phone views, enlarge the preview or copy the code. Try a specific revision such as “On mobile, move the opening hours above the services. Keep everything else and return the entire updated page.” **Salva il sito** (Save website) downloads the HTML file. Publishing it online is a separate step.

![Describing a repair shop website](immagini/sito.png)

## Documents

Open **Regolazioni → Documenti → Carica un file** and select the document for the chat that should use it. You can also attach a file while setting up a project.

- Supported formats include PDF, Word `.docx`, plain text, Markdown, CSV, JSON, logs and several source code formats. The limit is 40 MB per file.
- For scanned PDFs, the app can try Windows optical character recognition (OCR). Check names, amounts and dates against the original.
- For long documents, the app selects relevant passages locally. It may miss details, particularly if your question uses different terminology.

**Try it with sample data.** Upload the [sample file](esempi/workshop.txt), or save the following lines as `workshop.txt` and upload it.

```text
The shop is open Monday to Friday from 9 am to 6 pm.
The diagnostic fee is CHF 25. We deduct it from the repair price if you accept the quote.
Saturday pickups are by appointment only.
```

Ask “Can I pick up my device on Saturday without an appointment? What is the diagnostic fee? How many days does a repair take? Quote the sentence supporting each answer.” The first two answers are in the text. A good answer will point out that the repair time is missing.

## Chat, personas and settings

**Abilità** includes Assistant, Programmer, Translator, Teacher, Website creator and a cautious fact-checking persona. Use **Creane uno** (Create one) to write your own instructions. Even the cautious persona can make mistakes.

Under **Regolazioni**, choose whether changes apply to new chats or the current conversation. You can configure each project assistant separately.

| Control | What it changes |
| --- | --- |
| **Quanto ragiona** (Reasoning) | Off, Medium, High or Very high. The effect depends on model support and can increase response time. |
| **Quanto testo ricorda** (Context length) | Space available for your prompt, chat history, documents and reply. A larger context can use more memory. |
| **Fantasia** (Creativity) | Temperature. Try a lower value for extracting facts and a higher one for brainstorming. |
| **Come si comporta** (Behavior) | Select or edit the persona’s instructions. |
| **Prova veloce** (Quick test) | With a model running, check generation, latency, speed and repetition. Follow up with a task that matters to you. |

Chats are saved on your computer. A saved conversation may be longer than the model can consider in a single reply.

## Writing and testing Python

Under **Abilità → Programmatore**, ask “Write a Python function that adds prices of 12.50 and 7.50 and include a test that checks the total is 20.” You can copy the code. On recognized Python blocks, **Avvia** (Run) opens the built-in terminal.

The terminal runs Python programs and tests. You can read output, supply input, use **Ferma** (Stop) and open the working folder. The app can offer to install missing libraries. In projects, assistants can prepare tests and attempt fixes based on errors.

**Review code and installation requests before approving them.** Start with sample data, keep manual confirmation enabled and select **Non provarlo** (Skip test) if in doubt. The terminal’s restrictions cannot guarantee that generated code is harmless.

## Compression

Quantization reduces the number of bits used to store model weights. It can help a large model fit in memory, but answer quality can suffer. If your model already runs, I recommend trying auto-tuning first.

1. Open **Le AI → Altro → Rendila più leggera**. Keep the original file and allow enough room for the copy and temporary data.
2. Open **Radiografia GGUF** (GGUF inspection) and compare **Normale** (Normal), **Più Veloce** (Faster) and **Ultra-Leggera** (Ultra-light). Check estimated size, speed and quality against actual results.
3. Start with **Automatico**. Advanced choices include measuring layer sensitivity with *imatrix*, **Massima precisione (AutoBit esatto)** for a target size and **Rapido (senza calibrazione)** for a quick run without calibration.
4. Click **Ottimizza e salva modello** (Optimize and save model). Track progress or open **Mostra log tecnico** (Show technical log). You can start the new copy from the results.
5. If the associated original and comparison tool are available, click **Misura la perdita reale** (Measure quality loss) or **Misura la qualità reale** (Measure quality). Ask both models the same questions and tune the new copy separately.

**How GPS-AutoBit works.** Some layers tolerate compression better than others. HoloCortex can keep more precision in sensitive components, including early and late layers, attention and the expert router. GPS-Bookend uses component type and position. With *imatrix*, HoloCortex can also measure sensitivity on calibration text. Open **Mappa dei livelli** (Layer map) for details.

**Interpreting quality.** The comparison uses perplexity on the same test text. Lower perplexity generally means the model predicts that text better. The displayed percentage describes that comparison alone. Check the answers on a real task before choosing your copy.

### Advanced tools

- **Il tuo PC** (Your PC) shows memory usage and available resources. **PC di destinazione** (Target PC) simulates profiles with 4, 6, 8, 12, 16, 24 or 32 GB of RAM to plan a copy for another computer.
- **Parametri di avvio** (Launch settings) shows GPU layers, context, KV cache and Flash Attention where supported. The KV cache retains information about text the model has processed.
- **Comando e Ollama** (Command and Ollama) lets you copy the `llama-server` command and an Ollama `Modelfile`. Check paths, compatibility and installed tools before using them elsewhere.

![Model settings and advanced tools](immagini/regolazioni.png)

## Data and connectivity

The model runs locally. After downloading the components and model, you can use ordinary local chat offline. Installation, online searches and model or library downloads require internet access. Generated pages and programs may also request external resources.

The demo has its own directory at `%LOCALAPPDATA%\Programs\HoloCortexDemo203`. It stores work data, chats, extracted text and tuning profiles in readable local files under `data`. Anyone with access to these files can read them. Downloaded models and optimized copies go in `models` and `optimized_models`. Uninstalling the demo keeps personal data and models.

See **Regolazioni → Crediti e licenze** (Settings → Credits and licenses) and each model author’s page for terms of use. Licenses vary by model. See also the [third-party notices](THIRD_PARTY_NOTICES.md).

## Troubleshooting

| Issue | What to try |
| --- | --- |
| Setup stops | Check your connection and free disk space. Retry or open **Start → HoloCortex Demo 2.0.3 → Ripara** (Repair). The log is `logs\install.log` inside the demo folder. |
| The app opens without a model | If the optional download failed, open **Le AI** and download a model or select a local GGUF. |
| GPU acceleration is missing | Check the engine reported by setup and the resources under **Il tuo PC**. Try **Configura solo CPU** (Configure CPU only) from Start to isolate GPU issues. **Ripara** restores automatic selection. |
| The model stalls or runs out of memory | Close demanding programs, reduce context length and try a smaller model. |
| The first word takes a long time | Model loading and prompt processing are separate from writing speed. Try a second short question. |
| The model repeats itself or makes frequent mistakes | Start a fresh chat and compare with a less compressed model. Speed alone tells you little about the answer. |

## Demo status

**My Windows test.** I tested the demo using installer **2.0.3.2** on **Windows 11 x64** with an AMD Ryzen 7 8700F, 32 GB of RAM and an NVIDIA GeForce RTX 5060 Ti with 8 GB of VRAM. I completed automatic setup, checked hardware detection, ran auto-tuning and used the model in chat. This test covers one PC. CUDA use during the test and performance on other configurations remain unverified.

**Other checks.** Engine and model selection were tested on ten simulated configurations. Tests of the compiled backend on Linux covered loading a GGUF, auto-tuning, generating text and saving chats. The screenshots in the guide come from the Linux test environment.

**The beta installer is unsigned.**

Version 2.0.3 excludes the experimental B24 engine for GPT-OSS, the always-on screen and voice assistant, and features marked **In arrivo** (Coming soon). The distribution includes the compiled application and documentation. You choose model weights separately.

### Verify the installer

In the download folder, run this PowerShell command.

```powershell
Get-FileHash -Algorithm SHA256 -LiteralPath ".\HoloCortex_Demo_2.0.3_Setup_Auto_x64.exe"
```

The SHA-256 hash for installer build 2.0.3.2 is shown below.

```text
c490e8fb2e99b1f38f5ba1823797cd56905512a831becbf9817b3723f9a432f6
```

## How you can help

I’d like to know where the demo gets stuck and where it saves you time. When opening a [GitHub issue](https://github.com/Alien14793/HoloCortex/issues/new), please include the details below. Remove names, personal paths, conversations and private documents from screenshots or logs before sharing them.

```text
Windows and HoloCortex versions
CPU, RAM, GPU and VRAM
Engine selected at startup
Full GGUF filename, quantization and context size
Speed and typical response time before and after tuning
Task and answer quality
Any errors and steps to reproduce them
```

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

With Qwen 35B in Q4_XL format, I only reached about **34 tokens per second** after tuning. Same PC, same file. That’s why I wanted two buttons in HoloCortex, **Autotaratura** (Auto-tune) and **Mostra le prove** (Show results).

Those figures come from my own tests. The experimental GPT-OSS-120B engine is separate from this demo. Each computer needs testing with the model you plan to use.

I hope HoloCortex can become my livelihood and give me more time with my wife and our kids. I also hope it saves someone the cost of a new computer.

**What have you been able to do with the PC you already own?**
