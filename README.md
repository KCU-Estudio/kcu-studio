<div align="center"><a name="readme-top"></a>

<img src=".github/capa-en.png" alt="KCU Estúdio" width="100%">

# KCU Estúdio

**The AI video studio that runs on your PC.**

**English** · [Português (Portugal)](README.pt-PT.md) · [Português (Brasil)](README.pt-BR.md) · [Español](README.es.md) · [Français](README.fr.md) · [Deutsch](README.de.md) · [Italiano](README.it.md)

[▶️ YouTube](https://www.youtube.com/@KCUuLab) · [💬 Discord](https://discord.gg/PB48nVT9Ze) · [🎬 KCU Estúdio](https://whop.com/kcu-estudio-8e1c/) · [💡 Ideas](https://github.com/orgs/KCUuLAB/discussions/categories/ideas)

[![][discord]][discord-link] [![][youtube]][youtube-link] [![][instagram]][instagram-link]

</div>

<details>
<summary><kbd>Contents</kbd></summary>

- [What it is and who it is for](#what-it-is-and-who-it-is-for)
- [What you need](#what-you-need)
- [Install](#install)
- [The first launch](#the-first-launch)
- [Home (Início)](#home-início)
- [🙋 Personal (Pessoal)](#-personal-pessoal)
- [🔁 Copy & Paste](#-copy--paste)
- [🌑 Dark](#-dark)
- [✂️ Editor](#️-editor)
- [Captions and voice on your PC](#captions-and-voice-on-your-pc)
- [The assistant and your AI account](#the-assistant-and-your-ai-account)
- [Publishing and channels](#publishing-and-channels)
- [Money](#money)
- [Plans](#plans)
- [Updates](#updates)
- [Privacy](#privacy)
- [Frequently asked questions](#frequently-asked-questions)
- [When something does not work](#when-something-does-not-work)
- [Getting help](#getting-help)
- [Coming soon](#coming-soon)
- [What is new](#what-is-new)
- [💬 Community](#-community)
- [Licence and brand](#licence-and-brand)

</details>

> This page is the guide to KCU Estúdio: what each part does and how to use it. The code is not public. The app itself and its guides are in Portuguese only, so the names of buttons and pages are given in Portuguese, with the English meaning in brackets.

**[🌐 KCU Estúdio page](https://lab.gguerreiro232.com/estudio/)** · **[🛒 See the plans](https://lab.gguerreiro232.com/estudio/#precos)** · **[⬇️ Installer](https://github.com/KCU-Estudio/kcu-studio/releases/latest)**

Current version: **1.9.9** (20 Dec 2026) · Windows 10 or 11 · in beta, with automatic updates included.

![The KCU Estúdio Editor with an edited video](docs/editor-montado.webp)

## What it is and who it is for

KCU Estúdio is a Windows application that takes a video from the idea to a file ready to publish. It brings together in one place what is usually spread across several tools: editing, captions, voices, research into videos that worked, and titles.

It is for people who make videos for YouTube, TikTok or Instagram:

| If you… | Start with |
|---|---|
| record yourself talking to the camera | 🙋 **Personal (Pessoal)** |
| want to remake videos that already worked, with your brand | 🔁 **Copy & Paste** |
| have a faceless channel and want long films | 🌑 **Dark** |
| prefer to put everything together by hand | ✂️ **Editor** |

```mermaid
flowchart LR
    ideia["💡 Idea, link<br/>or your own recording"] --> estudio{{"🎬 KCU Estúdio"}}
    estudio --> dark["🌑 Dark<br/>long films<br/>14 steps"]
    estudio --> copy["🔁 Copy & Paste<br/>viral videos remade<br/>with your brand"]
    estudio --> pessoal["🙋 Personal<br/>you record, it edits<br/>with your template"]
    dark & copy & pessoal --> editor["✂️ Editor<br/>cuts, captions,<br/>colour and titles"]
    editor --> pronto["📤 Ready to publish"]
```

## What you need

| | |
|---|---|
| **System** | Windows 10 or 11. There is no version for Mac or Linux. |
| **A key** | Only for the paid plans and for the 12 free hours of Complete (Completo). The Free (Grátis) plan does not ask for a key or a card. |
| **Graphics card** | Not required for captions and voice: with a card they are faster, without one they run on the processor, more slowly. |
| **Disk space** | Count on 10 GB free. The installer is 0.3 MB and downloads about 1 GB. Captions on the PC are another 486 MB, and only when you press the button. |
| **AI account** | Only for the assistant and the agent: a Claude account (Pro or Max), paid separately. |
| **Internet** | To install, activate the key, research channels, publish and talk to the assistant. Captions and the voices marked "on the PC" («no PC») work without Internet once downloaded. |

## Install

1. Open the **[installer](https://github.com/KCU-Estudio/kcu-studio/releases/latest)** page and download `KCU-Estudio-Instalar.exe`.
2. Run the installer. If you have a key, paste it; if you do not, leave it blank and you get the Free plan.
3. At the end, KCU Estúdio opens in your browser, running on your own PC.

Already have it installed? You do not need to do anything: it updates itself.

## The first launch

1. **Set up your Studio.** You say what videos you want to make and go straight into the right studio.
2. **Error reports, notices and YouTube.** The same screen asks one step at a time. Nothing is sent unless you turn it on.
3. **The AI account.** For the assistant to work with you, you need a Claude account (Pro or Max). Service keys are kept in **Conta & ligações › Chaves privadas** (Account & connections › Private keys).
4. **The first video.** Home shows the «Para começar» (Getting started) block, with the studio steps to begin with.

On every page there is a **?** in the corner: it explains what that page is for in three lines and gives a tip.

## Home (Início)

![The KCU Estúdio Home](docs/inicio.webp)

What you will find:

- **Continuar** (Continue): the last job you worked on, at the top.
- **Precisa de ti** (Needs you): what is waiting for your approval.
- **Novidades do Estúdio** (Studio news): what changed in each version.
- **Para começar** (Getting started): your first steps, one at a time, with the «Fazer agora» (Do it now) button.
- **Os teus projetos** (Your projects): what you worked on last, in any studio.
- **Procurar** (Search) (Ctrl K): type what you want to do and press Enter.
- **Criar** (Create) (the «+» at the bottom): choose which studio the new video starts in.
- **Trabalho** (Work): one stage per channel, where you see who is making each video, who is waiting for you and when a video is ready.

![The Trabalho (Work) screen, with the team on each stage](docs/trabalho.webp)

In the **Números dos canais** (Channel numbers) tab you have your channels and networks side by side, and in **Atividade e atalhos** (Activity and shortcuts) your week, your goal and your shortcuts.

![Channel numbers](docs/numeros-dos-canais.webp)

## 🙋 Personal (Pessoal)

**What it does.** You record, the Studio edits with your template. The template keeps your style: cuts, pacing, captions and music.

![Personal studio](docs/pessoal.webp)

**How to use it**

1. **You send the recording**, from your phone or webcam, without cutting anything. You drag the video in or click to choose it. The Basic (Básico) template is already selected.
2. **The Studio edits:** it cuts the pauses and adds captions with your template.
3. **You review and publish:** you change what you want and the video goes out to your channel when you say yes.

Do not have a recording to hand? There is an example video to try.

You can also use **«Diz ao agente o que queres»** (Tell the agent what you want), in Personal, in Copy & Paste and in Dark: you write in your own words, with links and images, it shows what it understood and only starts when you say «É isto» (That's it).

**The pages**

| Page | What for |
|---|---|
| **Criar** (Create) | New video: you send a recording and it comes out edited with your template. |
| **Fila** (Queue) | The recordings being edited and the ones ready to publish. |
| **Pesquisa** (Research) | Analyse a channel to see what gets it the most views and discover channels trending in your topic. |
| **Estilos** (Styles) | Your editing template. If you change it, videos already made stay as they are. |

**What you get at the end.** Your edited video, ready to review and publish.

## 🔁 Copy & Paste

**What it does.** It finds the videos that blew up the most on a page and helps you remake them with your brand: a new title, cuts, captions and your voice.

![Copy & Paste studio](docs/copy-paste.webp)

> **Be honest with yourself.** A video almost identical to the original can cost you your channel. The Studio tells you so on the screen itself: recycling only works if the video ends up really different.

**How to use it**

1. **Paste the link of a page** on YouTube, TikTok or Instagram. You can also add videos you already have on your PC.
2. **Choose the videos** you want to recycle.
3. **Get the shorts**, with a new title and description. They wait in the queue and go out at the times you choose for each channel.

**The pages**

| Page | What for |
|---|---|
| **Criar** (Create) | Choose the videos, give them a new name and prepare them. |
| **Fila** (Queue) | The generated videos and the ones being published, at each channel's time. |
| **Pesquisa** (Research) | Viral and recent channels, from the most viewed to the least viewed. |
| **Estilos** (Styles) | The template that goes over each video: it is what gives them your brand. |
| **Referências** (References) | The channels and pages you saved to follow. |

**What you get at the end.** Shorts ready, in each channel's queue. Nothing is published without you saying yes.

## 🌑 Dark

**What it does.** Long films for faceless channels, from the idea to sending. The film goes through **14 steps**, and each step only closes with proof that it was done.

![Creating a film in Dark](docs/dark-criar.webp)

**How to use it**

1. In **Criar** (Create), you answer 5 questions, or pick a ready-made idea. There are three ways: **Complete (Completo)** (the 14 steps), **Quick (Rápido)** (you choose a model and the format, write a note and the agent does the rest) and **Ideas (Ideias)** (the ones you saved for later).
2. The Studio does each step, shows what it did and waits for you on the ones that ask for your approval.
3. In **Fila** (Queue) you see what is left on each film and continue from where it stopped.

![The Dark film queue](docs/dark-fila.webp)

On each film's bar, each stripe is a step: **gold** = done with proof, **light gold** = waiting for you, **red** = error.

**The 14 steps**

| # | Step | What happens |
|---|---|---|
| 1 | Script and audio | The script, with a hook in the first 5 seconds, and the narration. |
| 2 | Style ready | The film's style is fixed, with a 45 to 60 second sample. |
| 3 | Captions | You choose the style of the caption that stays in the video. The `.srt` file for YouTube is always produced. |
| 4 | Colour | The colour of the whole film: scenes, cards and animations all match. |
| 5 | Film texture | Grain, vignette and the slight flicker of a projector. |
| 6 | Sound | Clean voice, quiet music and effects; the voice volume is normalised. |
| 7 | On-screen cards | What appears over the scenes at the second the narration talks about it. |
| 8 | Name and number highlights | The label that appears when the narration mentions a place, a date or a name. |
| 9 | Breathing room and framing | A pause on black between chapters and cinema bars. |
| 10 | Transitions on the cuts | What happens when one scene changes to the next. |
| 11 | When the transition appears | On every cut, from time to time or only at the chapters. |
| 12 | Overlay textures | Dust, paper, VHS or light over the whole film. |
| 13 | Final assembly | You check the summary and the final file comes out, verified. |
| 14 | Review and send | Quality check, thumbnail and scheduling on YouTube through the Studio. |

**The pages**

| Page | What for |
|---|---|
| **Criar** (Create) | New film: Complete, Quick or from Ideas. |
| **Fila** (Queue) | The films, the **Linha do tempo** (Timeline) (voice, captions, scenes, cards, highlights and transitions on tracks) and **Fotos e material** (Photos and material). |
| **Pesquisa** (Research) | Videos that exploded on small, faceless channels: proof that the idea is strong. |
| **Estilos** (Styles) | More than 1300 videos made with AI, each with its own prompt, and the Dark recipes for long video (16:9) and Shorts (9:16). You can also teach a style with an example video. |
| **Canal e estratégia** (Channel and strategy) | Channel analysis with a score from 0 to 10 on each part, cloning what works on a reference channel and the step by step to the first video. |

![Dark channel research](docs/dark-pesquisa.webp)

You can also create a style of your own, from a video you like or with the agent:

![Creating a style in Dark](img/dark-modelos.webp)

**What you get at the end.** The final film, the captions in `.srt`, the thumbnail and the scheduled upload.

## ✂️ Editor

**What it does.** A timeline editor inside the Studio. It comes in every plan, with no limit on hours.

![The Editor panel](docs/editor-painel.webp)

**The Editor pages:** Panel (Painel), Projects (Projetos), Director (Realizador), Cuts (Cortes), Voices (Vozes), Library (Biblioteca), Exports (Exportações) and Usage (Uso).

### The timeline

![The Editor timeline, with the title templates](docs/editor-linha-do-tempo.webp)

1. Open or create a project in **Projetos** (Projects). You choose the format (for example 9:16).
2. On the left you have what you can put in the video: **Media, Audio, Text, Captions, Elements, Effects, Transitions and Filters**.
3. You drag it onto the timeline, adjust the properties on the right and see the result in the centre.
4. The **Assistente** (Assistant) button helps you put it together. At the end, **Exportar** (Export).

### Ready-made templates

Six templates that put the video together in one click: **Reels/TikTok, YouTube intro, Product promotion, Before and after, Quote and Tutorial**. Then you swap the background for your own video and change the texts.

### Results

![The Results screen](docs/resultados.webp)

The before and after of each ready-made template, side by side, with the assembly time and the steps you would do by hand. We measured them ourselves on a test instance, with example videos.

### Director (Realizador)

![The Director](docs/editor-realizador.webp)

From request to video, in 4 steps:

1. You write the idea.
2. You get the concept, the script and the storyboard by scenes.
3. You change what you want and approve.
4. The voice, the images, the music and the assembly happen by themselves. You watch the video in the editor and export.

### Cuts (Cortes)

![The Cuts](docs/editor-cortes.webp)

It takes the best moments from a long video and leaves them ready for the phone.

1. Paste the address of a video, or choose a file.
2. Choose the language of the captions.
3. Press **Criar cortes** (Create cuts).

## Captions and voice on your PC

- **Captions.** The Studio listens to the video's voice and writes the captions with the timing of each word, in Portuguese, English and 13 more languages.
- **Voice.** You choose the voice. The ones marked «no PC» (on the PC) are made on your computer and, once downloaded, work without Internet. The others need Internet: the narration text goes to the service that makes them.
- **The captions** have no per-use cost and, once downloaded, work **without Internet**.
- **They only download when you press the button.** The Studio tells you the size first (the captions are 486 MB) and checks each file before saving it.
- With a graphics card they are faster; without one, they run on the processor.
- **More voices** (since 1.9.7): each one only downloads when you press the button, and before that you see the size and the time.

## The assistant and your AI account

- The assistant works with you inside the Studio: it helps you put things together in the Editor and answers on Home.
- **It has no limit on our side**, because it uses your own AI account.
- For the agent to work with you, you need a **Claude (Pro or Max)** account, paid separately.
- What you ask the assistant is handled by your account's AI service.
- **Another compatible AI service** (since 1.9.7): address, key and model, with «Testar ligação» (Test connection). The key stays only in your PC's vault and only goes to the address where you pasted it; on the Internet the address has to start with `https://`.

## Publishing and channels

![Publications](docs/publicacoes.webp)

- **Publicações** (Publications) brings together the **Calendário** (Calendar), the **Histórico** (History), the **Meta** (Goal) and the **Avisos no telemóvel** (Phone notices). Videos still in the queue can be dragged to another day.
- To publish on a channel, you first have to **connect** it (the Studio warns you when a channel is not yet connected to YouTube).
- Each video goes out at the time you chose for the channel.
- **Nothing is published without you saying yes.**

## Money

![The Money area](docs/dinheiro.webp)

| Page | What for |
|---|---|
| **Resumo** (Summary) | How much you earned from invites and the next step. |
| **Convida e ganha** (Invite and earn) | Your link. You earn 40% of the first payment of each friend who buys through it, and your friend gets 10% off. The link appears after you activate a key bought on Whop. |
| **Monetizar** (Monetise) | Ways to earn money with each studio, step by step. |
| **Desafios** (Challenges) | The challenge of the month. It has not started yet. |

![Invite and earn in KCU Estúdio](img/convida.webp)

## Plans

There are three plans. The paid ones are monthly or yearly.

| Plan | What it opens |
|---|---|
| **Free** | The Editor, Personal and Cuts (up to 3 per video). No key, no card and no time limit. |
| **Creator (Criador)** | Everything Free has, plus unlimited Cuts, advanced voices, captions in other languages, scheduled publishing and «Trabalho» (Work). |
| **Complete** | Everything: also Dark, Copy & Paste and all the music, sounds, covers, transitions and styles. |

To try Complete you get **12 hours of free use**. The time only counts while you use the Studio, and you have 14 days to use it up. Ask for the key [in the shop](https://whop.com/kcu-estudio-8e1c/).

If a paid plan ends, you go to Free and all your work is still there. People who already had a plan keep the price and what they had.

Prices change, so they are not listed here: see the **[KCU Estúdio page](https://lab.gguerreiro232.com/estudio/#precos)**, where you go on to buy.

## Updates

The Studio updates itself. Each update is signed and is checked before it is installed. What is new in each version appears on Home.

## Privacy

- **It runs on your PC.** The Studio opens in the browser, but it is your computer that does the work.
- **Captions and voices marked «no PC» (on the PC)** are made on your computer and do not leave it. If you choose an Internet voice, the narration text goes to the service that makes it.
- **Editor projects** are saved on your PC.
- **Error reports** are only sent if you accept.
- **The assistant** uses your AI account: what you ask it is handled by that service.
- **The key** is checked by our licence server, which also delivers the updates.

## Frequently asked questions

**Does it work on Mac or Linux?**
No. It is for Windows 10 or 11.

**How much does it cost?**
There is a Free plan. The prices of the others are on the [KCU Estúdio page](https://lab.gguerreiro232.com/estudio/#precos).

**Do I need an AI account?**
Only for the assistant and the agent. The captions are made on your PC.

**Do I need a graphics card?**
Not for captions and voice: without a card they run on the processor, more slowly.

**Can I try it before paying?**
Yes. The Free plan has no time limit, and Complete has 12 hours of free use. See [Plans](#plans).

**Does the Studio publish by itself?**
Only what you approved, at the time you chose. Nothing is published without you saying yes.

**Is the code open?**
No. One part is open to the community: the [video styles](https://github.com/KCU-Estudio/kcu-estudio-comunidade).

## When something does not work

| What you see | What to do |
|---|---|
| The Editor does not open the first time | The first time it takes a few minutes to get ready. Wait and press «Tentar outra vez» (Try again). |
| The Dark Timeline is empty | It only fills in from the «Legendas» (Captions) step. Check the film's steps to see what is still missing. |
| A channel will not let you publish | It is not connected yet. Press «Ligar o canal» (Connect the channel). |
| A tool does not respond | In Conta & ligações › Ferramentas (Account & connections › Tools), green = installed and ready; the rest says what is left to connect. |
| You do not know what a page is for | Press the **?** in the corner. |

## Getting help

- 💬 **[KCU Estúdio Discord](https://discord.gg/PB48nVT9Ze):** questions and private help by ticket.
- 🐞 **A bug?** Open an [issue with the «Erro» (Bug) template](https://github.com/KCU-Estudio/kcu-studio/issues/new/choose).
- 💡 **An idea?** Leave it in the [Discussions](https://github.com/orgs/KCUuLAB/discussions/categories/ideas).

## Coming soon

In preparation, no date:

- **Creating your own voice.**
- **Challenges of the month.**

## What is new

### Version 1.9.9 (20 Dec 2026)

- **Three plans instead of five**, with a Free plan with no key and no time limit. The Editor no longer counts hours.
- **«Diz ao agente o que queres» (Tell the agent what you want):** you write in your own words, it shows what it understood and only starts when you say «É isto» (That's it).
- **New voice:** you choose the agent's voice and the narration voices. Numbers, dates and prices are read the way people say them.
- **Dark, Styles:** more than 1300 videos made with AI, each with its own prompt.
- **«Trabalho» (Work) and Appearance redone**, and you can save your own themes.
- **Inviting is worth more:** 2 hours for each friend who tries it, up to 5 friends.
- **Freshly formatted computers:** the first Personal video and the Editor export now work without you installing anything else.

### Version 1.9.8 (15 Dec 2026)

- **New typeface** in titles, buttons and menus: cleaner and easier to read, in the light theme, the dark theme and on the phone.
- **Lighter style catalogue:** each card shows its own video, and the tools appear with their initials.
- **Smaller installation and updates**, and faster to download.
- Small security and performance fixes.

### Version 1.9.7 (15 Dec 2026)

- **«Trabalho» (Work) screen:** one stage per channel, where you see who is making each video, who is waiting for you and when a video is ready.
- **Guided path** in Dark and in the Director, with the «Resumo do plano» (Plan summary) always in view (idea, length, style, voice, language and estimated time).
- **«Fazer noutra língua» (Make it in another language):** the same video in Brazilian Portuguese, English or Spanish, with only a new script, voice and captions.
- **More voices on your PC**, with no Internet after you activate them (before downloading we tell you the size and the time).
- **PC diagnostics** in Conta › Ferramentas (Account › Tools): it tells you whether your PC is recommended, enough or weak, and turns on Light mode with a button.
- **Another compatible AI service** (address, key and model), with «Testar ligação» (Test connection). The key stays only in your PC's vault and only goes to the address where you pasted it; on the Internet the address has to be `https://`.
- **«Pesquisar factos» (Research facts)** before the script, with the sources in view: the script only uses the ones you approve.
- **Help on every screen:** the «O que este ecrã faz» (What this screen does) box and the «?» in the side bar.

### Version 1.9.6 (14 Dec 2026)

- **New, lower prices, also inside the Studio:** the plan screens and the Editor subscription show the same prices as the [page](https://lab.gguerreiro232.com/estudio/#precos).

### Version 1.9.5

- **Focus on video:** the Editor is the centre of everything, with a new, golden look.
- **Ready-made templates in one click** and the **Results** screen.
- **Captions and voice on your PC.**
- **The Editor now counts hours.**
- **Money › Monetise:** a catalogue by studio.

### Version 1.9

- **One bar for everything:** each studio's tabs moved to the left bar.
- **Phone and tablet tidied up.**
- **Real-time activity**, with a bar and the time left.
- **Error reports with your yes.**
- **Community styles**, with the name of whoever made them. [Create yours](https://github.com/KCU-Estudio/kcu-estudio-comunidade).

## 💬 Community

| | |
|---|---|
| 💬 **[KCU Estúdio Discord](https://discord.gg/PB48nVT9Ze)** | Chat, ask questions and get private help by ticket. |
| 🛒 **[KCU Estúdio on Whop](https://whop.com/kcu-estudio-8e1c/)** | Plans, news and your key. |
| 📸 **[Instagram @kcuu.lab](https://www.instagram.com/kcuu.lab/)** | The news comes out here first. |
| 🏠 **[KCU Estúdio on GitHub](https://github.com/KCU-Estudio)** | The product's organisation. |
| 💡 **[Ideas on GitHub](https://github.com/orgs/KCUuLAB/discussions/categories/ideas)** | Suggest improvements: the good ones go in, with your name. |
| ▶️ **[KCU Lab on YouTube](https://www.youtube.com/@KCUuLab)** | Full videos, from start to finish, with no cuts. |
| 🧩 **[Style community](https://github.com/KCU-Estudio/kcu-estudio-comunidade)** | Create video styles for the Studio, with your name in the credits. |

Do you like what we are doing? Leave a ⭐ on this repository. It helps other people find the Studio.

## Licence and brand

The KCU Estúdio code is **not open**: only the presentation and the installer are here. The KCU name, the logos and all the images on this page (the Studio screenshots included) belong to KCU Lab, with **all rights reserved**. They cannot be copied or used in other products, pages or ads. See [MARCA.md](MARCA.md).

<div align="right">

[![][voltar]](#readme-top)

</div>

[voltar]: https://img.shields.io/badge/BACK_TO_TOP-151515?style=flat-square&labelColor=black
[discord]: https://img.shields.io/badge/Discord-community-5865F2?style=flat-square&labelColor=black&logo=discord&logoColor=white
[discord-link]: https://discord.gg/PB48nVT9Ze
[instagram]: https://img.shields.io/badge/Instagram-kcuu.lab-E4405F?style=flat-square&labelColor=black&logo=instagram&logoColor=white
[instagram-link]: https://www.instagram.com/kcuu.lab/
[youtube]: https://img.shields.io/badge/YouTube-KCU_Lab-FF0000?style=flat-square&labelColor=black&logo=youtube&logoColor=white
[youtube-link]: https://www.youtube.com/@KCUuLab
[loja]: https://img.shields.io/badge/Store-Whop-FA4616?style=flat-square&labelColor=black
[loja-link]: https://whop.com/kcu-services/
[licenca]: https://img.shields.io/badge/licence-PolyForm_NC_1.0-E2B04A?style=flat-square&labelColor=black
[commit]: https://img.shields.io/github/last-commit/KCU-Estudio/kcu-studio?style=flat-square&labelColor=black&color=E2B04A&label=updated
