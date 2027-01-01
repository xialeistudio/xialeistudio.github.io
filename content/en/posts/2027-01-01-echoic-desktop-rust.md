---
title: "Repeat a Sentence, See Which Sound Was Off: Echoic for the Desktop"
date: 2027-01-01T17:00:00+08:00
slug: echoic-desktop-rust
categories:
- ai
tags:
- Rust
- GPUI
- Speech Recognition
- Pronunciation
- ONNX Runtime
featured: true
---

The hard part of practising spoken English is often not speaking. It is knowing what you got wrong. The original sounds fine, your version sounds close enough, and it is difficult to hear for yourself that the th in "think" came out as an s, or the v in "very" as a w.

[Echoic](https://echoic.ddhigh.com/) is made for exactly that: **listen to a sentence, repeat it, and it shows you which word and which sound were off.** It is free and open source. Recognition and scoring run on your own computer, with no account, and recordings are never uploaded.

The version I released [last April](/en/2026/04/10/echoic-ai-pronunciation-practice/) was a web app that needed Docker. The new desktop version runs on macOS and Windows straight after the download. This post shows what it does first, then covers a few decisions from building it.

<!--more-->

![Practising a sentence in Echoic](/img/echoic-desktop-en.gif)

## What Echoic does

A practice session has four steps:

1. **Pick a lesson.** The gallery has more than four thousand episodes from VOA and BBC Learning English, sorted by level and added with one click. You can also import your own audio, such as a podcast you like.
2. **Listen.** The audio is turned into text and cut into sentences, with phonetic symbols under every word. You can slow a sentence down or loop it.
3. **Repeat.** Recording stops by itself when you finish.
4. **See the result.** The sentence, every word and every sound get a score. Sounds that were off are marked, with a hint on how to make them, and you can play your recording against the original.

![The gallery](/img/echoic-desktop-gallery-en.jpg)

After some practice, the home page shows the sounds you miss most often. Start a drill and Echoic picks sentences containing that sound from your own lessons, then schedules a review based on how you did. Your streak, daily goal and practice calendar are on the same page (shown here with sample data).

![Practice statistics on the home page, with sample data](/img/echoic-desktop-home-en.jpg)

**Who it is for:** people who want better pronunciation and will repeat a few sentences a day, especially if they would rather not hand their recordings to a cloud service. **Who it is not for:** anyone looking for a human teacher, free conversation or an authoritative exam score.

Get it at [echoic.ddhigh.com](https://echoic.ddhigh.com/). You can listen to a sample sentence there and see what a result looks like before downloading.

The rest is about building it. The interface wasn't the most demanding part. More worth writing down are a build option that multiplied memory use by eight, a scoring change that cut false alarms to a fifth, and the many ways a Windows build made on a Mac can compile and still not work.

## Prove the inference before drawing a window

The web version has a Python back end: WhisperX for recognition, wav2vec2 for scoring, and phonemizer calling espeak-ng for the expected pronunciation. Wrapping that in a desktop shell would still leave users carrying a whole Python environment.

So the first step was not choosing a UI framework. It was a small command-line program with one question to answer: **without Python, are the scores still right, and does it use less?**

It runs the int8 version of the same wav2vec2 model on ONNX Runtime, with forced alignment rewritten in Rust. Here are 242 recordings, one at a time, on the same M4 Mac:

| | Python | Rust (int8) |
|---|---|---|
| Peak memory | 2.7 GB | 0.94 GB |
| Scoring a 3–7 s recording | 1.67 s | 0.17 s |
| All 242 recordings | 399 s | 42 s |

The language doesn't deserve all the credit. The Rust version uses a compressed model and drops a second model that only provided timings, taking them from the scoring model's own alignment instead. I measured what compression costs, too: with the same algorithm, accuracy moves by 0.9 points on average and 8 at most. I can live with that.

Only then was an interface worth writing. In the other order, a failure here would have thrown the interface away.

## One build option, eight times the memory

That 0.94 GB took some work. The first version used about 5 GB per process.

I suspected the memory arena first: ONNX Runtime keeps buffers for reuse, and recordings of different lengths could make them pile up. Turning it off didn't help. Then I suspected the prebuilt engine and swapped it. That didn't help either.

The cause was a feature flag in `ort`, the Rust binding. Flags such as `api-21` and `api-22` choose which version of the ONNX Runtime interface to use. From `api-22` on, `ort` lets the engine **pick a device by itself**, which on a Mac means handing part of the work to CoreML.

That sounds like a good thing, but this model doesn't split well. I reproduced it in Python with the same engine and the same model, changing only the automatic device choice:

| | CPU only | Automatic device |
|---|---|---|
| Memory | 0.44 GB | 3.7 GB |
| Time per run | 0.34 s | 1.17 s |

With hardware acceleration on, memory went up eightfold and speed dropped to a third. My guess is that the model is cut into many pieces that pass data back and forth between the CPU and CoreML, each with its own weights and buffers. I didn't count the pieces, but the fix is simple. Stay on 21:

```toml
# Stay below api-22: from there on ort picks a device by itself,
# which costs 8x the memory and 3x the time.
ort = { version = "=2.0.0-rc.15", features = ["api-21", ...] }
```

I took two lessons from it. **A dependency's smarter default is still a change in behaviour**, and the reason for not upgrading belongs in a comment. And hardware acceleration isn't the same as faster: measure it with your own model and your own input.

A desktop app also has to behave when nobody is using it. Echoic unloads the scoring model after three idle minutes, and loading it again takes about 0.35 seconds, which is hard to notice.

## Better scores came from the dictionary and the unit of scoring

Next came the licence. The web version gets its pronunciations from espeak-ng, which is GPL-3.0, while Echoic is MIT. That matters little when users install the dependency themselves. Compiled into a desktop package, it would put the whole program under the GPL.

The alternative is CMUdict, an American English pronunciation dictionary with a very permissive licence. The scoring model was trained on espeak's symbols, so replacing it ought to cost some accuracy.

To find out how much, I used the test set of speechocean762, a public dataset: 2,500 English sentences read by Chinese learners, with expert ratings for every word and sound. The model ran once, each method scored the same output, and whichever came closer to the experts won:

| | Web version | espeak-ng, whole sounds | CMUdict with variants |
|---|---|---|---|
| Telling wrong words from right (1 is perfect, 0.5 is guessing) | 0.82 | 0.91 | **0.93** |
| Good words flagged when half the wrong ones are caught | 14.1% | 5.1% | **2.8%** |
| Sentence score's correlation with the experts | 0.50 | 0.54 | **0.57** |

The replacement turned out to be more accurate. There are two improvements in this table, and they are worth separating.

**The first is the unit of scoring, and it is the bigger one.** The web version splits sounds like `oʊ` and `tʃ` into two characters and scores each. One sound counts twice, and if half of it is a little weak, the whole word suffers. Treating it as one sound cut false alarms from 14.1% to 5.1%. The problem had been sitting in the web version for more than half a year, and only real recordings exposed it.

**The second is letting a word have several pronunciations.** I got one per word from espeak-ng; CMUdict lists more. Saying `a` as /ə/ or /eɪ/ is right either way, so the closest one counts. I also added a few common American variations, such as the t in `water` that sounds like a d. That brought false alarms down to 2.8%.

There is a price. CMUdict covers American English only, so the desktop version teaches only English for now, and it may mark down a British accent. Words missing from the dictionary get no score and don't count towards the total, which beats inventing a number.

And to be frank, a correlation of 0.57 is only moderate. At the threshold the app actually uses, it finds 83% of the wrong words in 500 sentences and also flags 17% of the good ones. **It is good for saying "this sound may need work", not for grading an exam.**

## Cut sentences where it is quiet

When I released the web version, one user said the sentences were cut badly and were unpleasant to listen to. I replied that the recognition model was to blame and that it would be hard to fix.

Rewriting it showed that the model wasn't entirely at fault. Its timestamps are always slightly off, and cutting exactly there often lands in the middle of a word. The desktop version builds whole sentences from the punctuation, breaks long ones at a comma, then looks for silence near the timestamp and moves the cut there.

Where it still gets it wrong, you can split, merge or edit sentences by hand. Getting most of it right automatically and offering a way to correct the rest was a better deal than tuning parameters forever.

## Windows builds from a Mac: compiling is not working

The Windows version is cross-compiled on a Mac with `cargo-xwin`, without Visual Studio. Compiling went better than I expected. The problems started after it succeeded:

- **Slow recognition.** When cross-compiling, whisper.cpp can't probe the target machine, so AVX2 and similar instructions stay off. It runs, just much more slowly. They have to be turned on by hand, and the app then needs a processor with AVX2, roughly anything since 2013.
- **Shaders.** GPUI's Windows shaders can only be compiled with a component of Windows. They depend only on the GPUI version, so compiling them once in a virtual machine and committing the 16 files is enough.
- **Certificates.** Some sites failed verification on Windows, so lessons wouldn't download. Letting the system verify the chain fixed it.
- **The system proxy.** The browser was online but the app couldn't download its models, because the HTTP library reads environment variables and not the system settings. Nothing hinted at this on my Mac. It took a real Windows PC to show it.

Intel Macs have a story of their own. ONNX Runtime no longer ships prebuilt libraries for them, so that build uses 1.23.2, the last version that did. It can't run the compressed model the other builds use and needs a different variant, which shifts a word's score by about 3 points on average. That is why it is a separate download and not a universal app.

None of these broke the build, and the unit tests stayed green. **The cost of going cross-platform isn't compiling. It is actually using the thing on every platform.**

## Why GPUI

GPUI is the UI framework from the team behind the Zed editor, and it renders directly on the GPU. I picked it because I wanted pure Rust without a web view, with smooth waveforms, animation and scrolling.

Honestly, a web view could handle an interface as simple as Echoic's. What users wait for is recognition and scoring. GPUI's price is thin documentation and an interface that still changes, so you often end up reading its source. If your team already has a React front end, Tauri will be less work.

What it gave me is a program with no front-end build and no local server. Interface and inference share one process, with no data passed between two languages. On Windows I measured about 170 MB after opening and about 620 MB while scoring.

## Download and feedback

- **Download:** [echoic.ddhigh.com](https://echoic.ddhigh.com/), for macOS 13 or later (13.4 on Intel) and Windows
- **Source:** [github.com/xialeistudio/echoic](https://github.com/xialeistudio/echoic), MIT licensed, with the desktop version in `desktop/`

The first start downloads 466 MB of models. The packages aren't signed yet, so the system will stop you once; the download page explains what to do. The desktop version teaches English only. For other languages, speaking exercises or AI sentence analysis, use the web version.

If something doesn't work, or you miss a feature, please open an issue on GitHub. And if you find Echoic useful, a star helps other people find it.

If you are moving model inference from Python into a desktop app, I suggest this order: **prove the inference with a command-line program, find human-labelled data to act as the judge, and write the interface last.** The first two steps take little time, and they decide whether the rest is worth doing.

## References

- speechocean762, an open-source English speech corpus for pronunciation assessment, OpenSLR, CC BY 4.0
- The CMU Pronouncing Dictionary, Carnegie Mellon University
- The wav2vec2-lv-60-espeak-cv-ft model, Meta, Apache-2.0
