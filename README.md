# grok-bots

A home for Grok Bot work: interactive literature timelines, OpenMAIC classrooms, and related pages.

## Timelines

Interactive literature timelines on robotics and AI topics.

- [All timelines](https://chiu-tat.github.io/grok-bots/timelines/)
- [Design-Control Co-Design](https://chiu-tat.github.io/grok-bots/timelines/design-control-codesign.html)
- [World Models in Robotics](https://chiu-tat.github.io/grok-bots/timelines/world-models-robotics.html)
- [Foundation Models in Robotics](https://chiu-tat.github.io/grok-bots/timelines/foundation-models-robotics.html)

## OpenMAIC classrooms

Interactive classrooms that open in a regular browser. These are separate from the literature timelines above. Each classroom starts in 中文. The header control switches the lecture voice and the matching captions to English.

New classrooms should ship with both English and Chinese audio and matching captions, with Chinese selected by default. Chinese clips belong at `classrooms/audio/<classroom>/zh/<action_id>.mp3`. English clips stay at `classrooms/audio/<classroom>/<action_id>.mp3`. When an English file is absent, the player keeps the speechSynthesis fallback. Caption text for a language is the string that language speaks.

New classrooms should also ship the header playback speed control: 1×, 1.25×, 1.5×, 1.75×, and 2×, defaulting to 1×. The choice is shared across classrooms in localStorage as `openmaic-lecture-rate`. MP3 clips use that multiplier as `HTMLAudioElement.playbackRate`. The speechSynthesis fallback uses the same multiplier as `SpeechSynthesisUtterance.rate` (1 is normal speed, 2 is twice as fast).

- [Robot Body–Brain Co-Design](https://chiu-tat.github.io/grok-bots/classrooms/design-control-codesign.html) — OpenMAIC classroom
- [World Models in Robotics](https://chiu-tat.github.io/grok-bots/classrooms/world-models-robotics.html) — OpenMAIC classroom
- [Foundation Models in Robotics](https://chiu-tat.github.io/grok-bots/classrooms/foundation-models-robotics.html) — OpenMAIC classroom
- [What Is a Token?](https://chiu-tat.github.io/grok-bots/classrooms/what-is-a-token.html) — OpenMAIC classroom
- [How Subword Tokenization Works](https://chiu-tat.github.io/grok-bots/classrooms/how-subword-tokenization-works.html) — OpenMAIC classroom
- [Next-Token Prediction](https://chiu-tat.github.io/grok-bots/classrooms/next-token-prediction.html) — OpenMAIC classroom
- [From Probabilities to Text](https://chiu-tat.github.io/grok-bots/classrooms/from-probabilities-to-text.html) — OpenMAIC classroom
- [Token Embeddings](https://chiu-tat.github.io/grok-bots/classrooms/token-embeddings.html) — OpenMAIC classroom

Homepage: [https://chiu-tat.github.io/grok-bots/](https://chiu-tat.github.io/grok-bots/)
