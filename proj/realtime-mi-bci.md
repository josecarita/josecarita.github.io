---
layout: project_page
title: "Real-Time Motor-Imagery BCI"
permalink: /proj/realtime-mi-bci
project_id: realtime-mi-bci
github_url: https://github.com/josecarita/realtime-mi-bci
---

A real-time Python pipeline that decodes imagined left- or right-hand movements from 22-channel EEG and uses them to steer a simulated robot car. I have no EEG headset yet, so a public dataset (BCI Competition IV 2a) is replayed as if it were a live wireless headset: 250 Hz, 40 ms data packets and event markers, all over Lab Streaming Layer (LSL). The decoder only asks LSL for "a stream of type EEG", so a real headset can replace the replay without code changes.

![The car steered by decoded motor imagery (replayed session of subject 1, a day the model never saw)](/static/projects/realtime-mi-bci/demo.gif)

### How it works

Three independent programs talk only through LSL, as they would in a lab:

- **Replay ("the headset"):** streams the recorded EEG at the real sampling rate, with channel labels in the stream metadata, plus a marker stream with the cues.
- **Online decoder:** filters each packet causally, keeps the last 2 s in a ring buffer and classifies a window every 0.5 s. It publishes a control command after an artifact check and a smoothing stage.
- **Car simulator:** steers the car with the commands and shows the live EEG, the class probabilities and the running accuracy against the cues.

The decoder trains on the calibration day and is tested on a different day, so the online data never touch training. The filters are causal (`sosfilt` with state carried between packets), and the model is trained on data filtered the same way, so training and online processing match exactly. Raw predictions flicker, so a moving average, a confidence threshold and a dwell time turn them into stable commands. A single wrong window never produces the opposite command.

I compared three models: CSP + LDA, Filter-Bank CSP, and a Riemannian tangent-space classifier. EEGNet is available as an optional extra.

### Results

Live run over LSL (subject 1, 6.4 min, held-out day):

| Metric | Value |
|---|---|
| Window accuracy | 90.7 % |
| Correct commands during imagery | 98.4 % |
| Latency, newest sample → command | 32 ms mean, 55 ms p95 |
| Processing per decision | 3.7 ms (budget: 50 ms) |
| Information transfer rate | 3.4 bits/min |

Over all 9 subjects, decoded online on the held-out day, FBCSP reached **80.1 % trial accuracy** and 3.0 bits/min. Subjects ranged from above 90 % to near chance, which is typical for motor-imagery BCIs.

I also compared the standard pipelines with my earlier MATLAB graph-signal-processing pipeline, in the harder cross-subject setting: 4 classes, leave-one-subject-out. My GSP pipeline (56.5 %) stayed ahead of the best Python one (52.7 %). In both, unsupervised per-subject alignment was the key ingredient, adding 7–12 percentage points.

![4-class leave-one-subject-out accuracy per subject: MATLAB GSP pipeline vs. best Python pipeline](/static/projects/realtime-mi-bci/loso4_vs_matlab.png)

### Limitations and next step

The data are replayed, so there is no closed loop: the recorded subjects never saw the car. A two-class decoder also always picks a side, even when the user is resting. The next step is a rest/idle-state detector, followed by a live wireless headset (for example OpenBCI over LSL). Moving to the headset only means editing the channel names and sampling rate in the config file.

**Tech:** Python, Lab Streaming Layer, MNE, MOABB, scikit-learn, pyRiemann, SciPy, pygame, PyTorch (optional).
