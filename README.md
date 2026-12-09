# Sonic logo alignment · H1 confirmation

H1: Optimisation of synthetic sonic logos will improve their emotional alignment with brand-intended valence–arousal targets.

This page presents the final H1 test: 48 sealed briefs, each generated in a bank run and two repeat runs, with a starting
sound, an optimised logo and an equal-budget random-search logo per run (432 WAV files, every melody unique within a run).

Result: H1 is supported. Judge distance to the target fell from 0.444 (starting sounds) to
0.136 (optimised logos); mixed model b = -0.308, p = 2.6e-47; all 48 briefs moved closer, and 139 of 144
optimised logos land in the intended emotion (35 of the starting sounds). The optimised logos are also slightly closer
than an equal-budget random search (+0.022, p = 0.033); that comparison is not part of H1.

The page lets you play every sound, switch run and quadrant, compare four emotion readers, see what each search tried, and
listen blind. `audio/h1-confirmation/` holds unmodified copies of the WAVs, listed with hashes in `results/audio_sha256.json`;
`results/` holds the conclusion and each run's evaluation.

Research artefact for the MSc Applied Artificial Intelligence dissertation at WMG, University of Warwick. These are model-based
evaluations, not human perceptual validation.
