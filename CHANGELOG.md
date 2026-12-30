# What is new in KCU Estúdio

**English** · [Português (Portugal)](CHANGELOG.pt-PT.md)

## Version 1.9.16 (30 Dec 2026)

- In Clips, each clip starts and ends on a full sentence whenever possible, even when the speaker pauses midway.
- With very large videos, such as 4K recordings of several GB, the Studio no longer gives up after 5 minutes of extracting the sound: the larger the file, the longer it waits.
- In the Editor, under “Prepare for the world” › “Thumbnails”, you can make the thumbnail with ChatGPT if you have OpenAI's Codex app on this PC. You describe the scene and add up to 3 images; the thumbnail only changes when you press “Use this”. The request goes to your ChatGPT account and counts towards its limit.
- This version's installer tries again when the Internet drops or is slow, and reuses what it had already downloaded.
- Repairing an installation now also finds Studio libraries with missing or incomplete files, and installs them again. At the end, it only says it repaired the ones that are working properly.

## Version 1.9.15 (27 Dec 2026)

- Choose which AI the Studio may use: “Advanced”, as before; “No cost”; “Only on this PC”; or “Mixed”, which asks before using a service that may be paid. It is in “Account & links” › “Tools”, under “AI engine”.
- In long Dark videos you can now use your own script: paste it into the new film and the voice says it word for word. The AI only touches it if you allow it, and the original is always kept.
- In long Dark videos you can also use your own narration: choose a sound or video file, up to 2 hours, and the film follows your voice. If a word was misheard, you correct just that one, without recording again.
- In the “No cost” and “Only on this PC” modes, the Editor's assistant works without Claude. Ask it, for example, to remove the pauses and raise the voice: it shows what will change and only touches the video when you press “Apply”.
- In those modes, the assistant, the clips, the chapters and the Director can use a model on your PC. In “No cost”, they can also use your free Gemini key or, except for clips, your Groq key, once you confirm under “AI engine” that it is free. The Director's edit is simpler and the music comes from the Studio's free list.
- In long Dark videos, turn on “Also use free images and footage” and the Studio looks for CC0 or public domain photos and footage for the scenes. You can replace or remove each one, and at the end the credits are ready for the video description.
- In “Check the video”, the “Fix and compare” button fixes, on a copy, whatever has a sure fix and shows you the difference. Your video only changes if you approve.
- In the Editor, cutting by text now also cuts the picture when you have separated the sound from the video, and the clips that follow stay in sync. If a track is locked, it cuts only the sound and tells you.
- If the Director stops halfway through the voices, “Continue” only makes the missing ones or the ones you changed.
- For community styles and templates, you can see when there is a newer version or when they are no longer there. The ones you have remain yours and keep working.
- From this version on, if you open a project made in a newer version of the Studio, the Editor warns you and touches nothing, so it does not get damaged.
- “Adapt measurements” treats a height in feet and inches, such as 6 ft 2 in, as a single measurement. And notices no longer cover the agent in smaller windows.
- With an NVIDIA card, “Performance” mode also speeds up exports in the Editor. At the highest quality, or if the card fails, the video is made on the processor.
- The agent now has a “YouTube creator”: it helps with the title, thumbnail, opening and retention, reviews the video before you deliver it and learns from each channel's results.
- In the Editor, “Prepare for the world” has a new “After” tab: it saves what each approved video teaches to your own files, with the questions ready for support, shows the published video's numbers and tells you what you can improve in the next one.
- In the Editor, “Prepare for the world” opens right away, even with long videos. For titles and descriptions it now reads parts of the whole video, from start to finish, and it writes the description when you have none.
- Captions no longer split “6.3”, “80%” or hyphenated words like “well-known”.
- If your recording is 60 fps and the video was going to export at 30, the Studio tells you when you export and you can switch right there. The article, questions and lesson made from the video can now be created in Portuguese too, in “Prepare for the world” › “Spin-offs”.

## Version 1.9.14 (25 Dec 2026)

- In Dark, with the free key or the Criador plan, you make up to 5 long videos a week, from topic to finished video. Before the first one, the Studio shows what it sends to count them and asks for your OK. With Completo there is no such limit. It works with your own AI: each video uses some of your account's limit or balance.
- In the Editor, long videos are easier: past 10 minutes everything stays in place, even with hundreds of cuts. “Sync by sound” lines up your screen recording with the camera one, and “Face in the corner” puts your face, small, over the screen.
- In the Editor, “Repeat along the video” shows an ad or a reminder every few minutes without covering the titles. For each brand, “Editing rules” keeps the pace of the cuts, the ads and the corner for your face.
- Captions follow what you do on the timeline: when you cut, change the speed or close gaps, the words you cut go away, the others stay in place and your corrections are kept.
- In Clips, you see how long your PC takes to choose the moments and, if it is slow, you can go straight for a simpler choice. If you use your own Gemini key, you see what is sent to Google before you start.
- “Check the video” now also warns you when the speech is cut too much and when a stray image shows up for an instant.
- In “Money” › “Monetise” you have 12 lessons in order, with what to do in each one, and YouTube's rules for earning money, including the ones that change on 1 February 2027. No lesson promises earnings.
- In Dark, the narration comes out in the film’s language without you changing anything, even without keys. There are four new voices: Andrew EN and Ava EN for English, Álvaro and Elvira for Spanish.
- In Dark, “Watch it being edited” shows every scene of the long video, drawn people move properly and the finished video appears right away in “How it looks”. You can ask for slower narration or another voice, and subtitles no longer leave a single word alone on screen.
- Two new helpers for your assistant, in “Tools”: “Long YouTube video” and “Thumbnail director”. They only step in when you ask for them.
- Captioning an online voice made in the app no longer needs any download. The “Voice” line always shows the voice that was used, and a ready-made style no longer changes it.
- In the bin, deleting and recovering either happens completely or changes nothing. Old recordings from Personal show up again, so you can recover or delete them whenever you like.
- Yellow captions in Personal and the Editor are easier to read on light backgrounds. The templates you already made only change if you press “Update to the latest style”.

## Version 1.9.13 (24 Dec 2026)

- Write a conversation and give each character a voice: the narration comes out as a dialogue, with the right captions, and changing one line doesn't mean redoing the others. It's in the “Voice” window (Ctrl K), under “Record”, and in “Narration”, in the Editor.
- The Editor and Copy & Paste now take videos up to 4 GB and, if the disk is full, tell you how many GB you need. Phone and 4K videos edit smoothly and come out with the right colors and the picture in step with the sound. Copy & Paste comes with the Completo plan.
- Your first video is easier: in the Editor and in Personal, the Studio says what's missing and takes you to the finished video. If you export with nothing on the timeline, it explains what to do instead of giving you a black video.
- In “Channel numbers”, “See retention and watch time” shows where people stop watching each YouTube video and how many subscribers you gained. It only reads the channels you authorize, and the numbers stay on your PC.
- The Studio suggests the best times for your Shorts based on your own channel's videos. Nothing changes unless you press “Use these times”. And Shorts scheduled for after the clocks change go out at the right time. Scheduling posts needs the Criador or Completo plan.
- In the Editor, under “Captions”, write the names and brands you use once: the Editor, Clips and Personal then hear them better. Uncertain words are marked so you can confirm them before translating. Translating needs the Criador or Completo plan.
- Captions no longer make up sentences when nobody is speaking and, in Personal, they come out in the language you speak. In Chinese and Japanese, words, names and numbers stay whole.
- In the Editor, captions for the voices you create in the app appear as each word is spoken, even after you cut, move or speed up the voice, and you can now download them as SRT and VTT. If the internet drops halfway through a voice, the Studio tells you and you can try again.
- In “Prepare for the world” › Folder, turn on “Prepare new videos on its own”: while the Editor is idle, it makes the captions and languages for the videos you put in the folder and waits for your approval. It needs the Criador or Completo plan.
- “Prepare for the world” now gives you captions in ASS and JSON too. “Adapt measurements” adds the country's measurement next to the original, and you see which words from Portugal are best changed for Brazil. It needs the Criador or Completo plan.
- In the Editor, “Speech pace” now has “Custom”: you choose the speeds, the pauses and how many seconds longer the video can get. In “Voice and effects”, “No clicks” and “Soft S sounds” clean up the voice.
- On large monitors and in 4K, the Studio and the Editor appear bigger and are easy to read. On small laptops, the video is no longer covered and the main buttons are always in view.
- In the Editor, undo and redo always restore what you see on the timeline, Esc cancels a drag halfway, and the scissors cut the video under the line without selecting it first. The sample text no longer shows up in exported videos.
- In the Editor, you can now delete a project right after importing a large video: it goes to the bin in an instant and you can recover it whole.
- “Check my KCU Estúdio”, in “Account & links” › Tools, looks at the computer, the components and the connections, tells you how to fix what's missing and prepares a summary for support.
- You can open the Studio in a window of its own, with no tabs or address bar. Choose it in “Account & links” › Appearance, under “How the Studio opens”.
- In “Channel numbers”, a Short with unknown views no longer counts as zero. And large numbers appear the way your language writes them: 46K in English, 4.6万 in Japanese.

## Version 1.9.12 (23 Dec 2026)

- In Personal, downloading the captions works again. You only do this once; then they work on your PC, offline and at no cost.
- “Cancel” in the Editor's tasks works again: you can stop an export halfway or take a job out of the queue.

## Version 1.9.11 (22 Dec 2026)

- **Find a voice in your own words:** type "female, deep and calm" and the Studio shows the closest ones and says why. It works without Internet.
- **No Internet? Keep editing:** open, import, cut, caption and export. Whatever needs the Internet tells you right away, and waiting Shorts carry on when it comes back.
- **Accessible videos**, in **Export › Accessibility**: add sounds such as music to the delivery captions, for people who cannot hear, and have a voice read what you write in the pauses of the speech, for people who cannot see. It goes in a separate video.
- **AMD and Intel graphics cards:** in Performance mode, the Studio tests your card first and only records Personal videos with it if it passes.
- **Lighter Editor on slower PCs:** the timeline appears without waiting for every file.
- **Speech pace learns from your choices** in each channel or project. It stays on your PC and you can erase it whenever you like.
- **Check the video** warns you when the picture flashes too fast, when a caption goes by too quickly to read, and when the file is incomplete or damaged.
- **Prepare for the world** also writes a short news piece, the steps and a lesson, using only what your video says.
- **Chinese, Japanese and Korean captions** have shorter lines, to fit a phone screen.
- **A better installer:** it warns you about what is missing before it starts and carries on with an interrupted download.

## Version 1.9.10 (22 Dec 2026)

- **The Studio speaks your language:** Portuguese (Portugal and Brazil), English, Spanish, French, German, Chinese, Hindi, Arabic, Japanese and Russian. Choose it in **Account & links › Appearance**.
- **Prepare for the world**, in the Editor: chapters, titles, descriptions, captions and dubbing of your video in other languages. You review and approve: nothing is published without your yes.
- **Create music**, in the Editor: describe the mood and the length and you get an original instrumental piece. Then change instruments and volumes as many times as you like. It uses your Claude account.
- **Speech pace**, in the Editor: do you talk fast? It slows down only where you rush, in your own voice. You listen to before and after and choose what stays.
- **Check the video** shows what is worth fixing before you export, and **Versions of this video** lets you compare and go back.
- **Prepare delivery** gathers the video's files with the right names, ready to send to the client.
- **Project for another editor (in testing)** takes the timeline and the captions so you can carry on in Premiere or DaVinci Resolve. Titles and effects are left out.
- **The assistant knows your PC:** before you say yes, it tells you how much time and disk space the job usually takes. What it remembers about one channel or project never mixes with the others.
- **Help answers you:** write the problem in your own words and read a short article, even without Internet.
- **Integrations**, in Account & links: every connected service in one place, with the status of each one and the button to set it up.
- **"Ready" only appears when the work really finished well.** If something fails, the Studio tells you what.
- **Easier to use without a mouse**, and when something is missing the error shows next to the field.
- **Dark, Styles:** every base video now shows the name of the person who made it.

## Version 1.9.9 (20 Dec 2026)

- **Three plans instead of five**, with a Free plan with no key and no time limit. The Editor no longer counts hours.
- **«Diz ao agente o que queres» (Tell the agent what you want):** you write in your own words, it shows what it understood and only starts when you say «É isto» (That's it).
- **New voice:** you choose the agent's voice and the narration voices. Numbers, dates and prices are read the way people say them.
- **Dark, Styles:** more than 1300 videos made with AI, each with its own prompt.
- **«Trabalho» (Work) and Appearance redone**, and you can save your own themes.
- **Inviting is worth more:** 2 hours for each friend who tries it, up to 5 friends.
- **Freshly formatted computers:** the first Personal video and the Editor export now work without you installing anything else.

## Version 1.9.8 (15 Dec 2026)

- **New typeface** in titles, buttons and menus: cleaner and easier to read, in the light theme, the dark theme and on the phone.
- **Lighter style catalogue:** each card shows its own video, and the tools appear with their initials.
- **Smaller installation and updates**, and faster to download.
- Small security and performance fixes.

## Version 1.9.7 (15 Dec 2026)

- **«Trabalho» (Work) screen:** one stage per channel, where you see who is making each video, who is waiting for you and when a video is ready.
- **Guided path** in Dark and in the Director, with the «Resumo do plano» (Plan summary) always in view (idea, length, style, voice, language and estimated time).
- **«Fazer noutra língua» (Make it in another language):** the same video in Brazilian Portuguese, English or Spanish, with only a new script, voice and captions.
- **More voices on your PC**, with no Internet after you activate them (before downloading we tell you the size and the time).
- **PC diagnostics** in Conta › Ferramentas (Account › Tools): it tells you whether your PC is recommended, enough or weak, and turns on Light mode with a button.
- **Another compatible AI service** (address, key and model), with «Testar ligação» (Test connection). The key stays only in your PC's vault and only goes to the address where you pasted it; on the Internet the address has to be `https://`.
- **«Pesquisar factos» (Research facts)** before the script, with the sources in view: the script only uses the ones you approve.
- **Help on every screen:** the «O que este ecrã faz» (What this screen does) box and the «?» in the side bar.

## Version 1.9.6 (14 Dec 2026)

- **New, lower prices, also inside the Studio:** the plan screens and the Editor subscription show the same prices as the [page](https://lab.gguerreiro232.com/estudio/#precos).

## Version 1.9.5

- **Focus on video:** the Editor is the centre of everything, with a new, golden look.
- **Ready-made templates in one click** and the **Results** screen.
- **Captions and voice on your PC.**
- **The Editor now counts hours.**
- **Money › Monetise:** a catalogue by studio.

## Version 1.9

- **One bar for everything:** each studio's tabs moved to the left bar.
- **Phone and tablet tidied up.**
- **Real-time activity**, with a bar and the time left.
- **Error reports with your yes.**
- **Community styles**, with the name of whoever made them. [Create yours](https://github.com/KCU-Estudio/kcu-estudio-comunidade).
