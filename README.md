# Affective Sonic Agents for Emotion Alignment

## **Listening Interface for Synthetic Sonic Logo Evaluation**

### Developed as part of an MSc Applied Artificial Intelligence dissertation at WMG, University of Warwick.

## About

This repository hosts the listening interface for a study investigating whether a multi-agent framework can measure alignment between a brand's intended emotional position and the emotional position associated with synthetic sonic logos.

The system generates short sonic logos toward target **valence–arousal (VA)** coordinates and iteratively optimises them using an affective estimator.

The listening set contains:

* **16 brand briefs**
* **3 independent generation runs per brief**
* **48 matched non-optimised/optimised pairs**
* **96 audio stimuli**

For each brief, the web interface groups the three independent runs together. Each run allows the listener to compare the **first candidate** with the **best candidate** produced by the optimisation process.

The interface also visualises the intended VA target, estimator predictions, distance changes, and the synthesiser parameters modified during optimisation.

## Repository structure

```text
.
├── index.html
├── README.md
├── .nojekyll
└── audio/
    ├── B01_run0_nonopt.mp3
    ├── B01_run0_opt.mp3
    ├── ...
    └── B16_run2_opt.mp3
```

`index.html` contains the interactive listening interface, while `audio/` contains the 96 MP3 stimuli used by the page.

## Research context

The broader research framework contains a brand-intent agent, a generative optimisation loop, independent affective estimators, and a synthetic audience represented through OCEAN personality profiles.

The listening page is provided as a transparent research artefact so that the generated sonic-logo pairs and their optimisation behaviour can be inspected directly.

## Note

The audio examples and estimator outputs shown here form part of a computational experiment. They should not be interpreted as human validation of the emotional meaning of the stimuli.
