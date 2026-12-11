# Animations for short videos

**The problem.** A talking-to-camera video is easier to follow with animations at the key moments, but making them by hand takes hours per video.

**What I built.** A system that edits reels automatically: it takes the video, finds the key moments and adds full-screen animations while the voice keeps going.

## How it works
1. Transcribes the video word by word and detects pauses and cuts.
2. Picks the moments: concepts, contrasts, questions and the punchline.
3. Builds the animations, including 3D scenes, and places them right over the cuts so the transition isn't noticed.
4. Tests each transition separately before exporting, and won't export the whole video if something changed without being tested.

## Result
- About 22 reels edited for an online course brand, in five batches.
- A two-minute video comes out edited in about 15 minutes.
