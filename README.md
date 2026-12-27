---
pretty_name: Speech to text, Kiribathgoda Gnanananda Thero (Sinhala)
license: mit
language:
- si
tags:
- buddhism
- benchmark
- speech
size_categories:
- n<1K
configs:
- config_name: default
  data_files:
  - split: test
    path: data/v1/test.jsonl
---

# Speech to text, Kiribathgoda Gnanananda Thero (Sinhala) benchmark

**Version:** 0.1.0 · **Maturity:** Example · **Task:** speech-to-text · **Scorer:** `scorer/score.py` 0.2.0

This benchmark measures how well a model writes down the Sinhala speech of one teacher, Kiribathgoda Gnanananda Thero.
It is **not ready to use**: 150 candidate clips are cut, but nobody has listened to them and nothing is transcribed.

## Data

- `review/sources.jsonl`: 20 candidate videos (30.8 hours), 0 with human-made Sinhala subtitles.
- `review/clips.jsonl`: 150 candidate clips of 16 to 24 seconds (49 minutes) from 18 videos.
- `data/v1/test.jsonl`: one item per checked clip. Empty for now.
- `audio/`: the clips, 16 kHz mono FLAC. `python3 scripts/get_audio.py` can rebuild a missing clip from YouTube.

## Coverage target

About 150 kept clips of 16 to 24 seconds (50 minutes), from at least 12 videos.
Include formal teachings and questions and answers, older and newer recordings, and good and poor audio.

## How the clips are picked

By script, from the first 20 minutes of each video: cut at pauses, skipping the first minute, and kept only where Whisper detects Sinhala and the voice matches the one heard in the most videos of this set.
The script can be wrong. Check that every kept clip really is Kiribathgoda Gnanananda Thero, speaking Sinhala.

## Sources

Found by searching YouTube on 23 December 2026 and filtering titles and channel names by script.
Nobody has watched them yet, so some may contain another speaker, chanting, a translation or another language.
The videos belong to their publishers and do not state an open license. See [License and credit](#license-and-credit) before you reuse the audio.

| Video | Channel | Title | Minutes | Subtitles |
|---|---|---|---|---|
| [IQRM9VHAKOs](https://www.youtube.com/watch?v=IQRM9VHAKOs) | Kalana Mithura | Sadu Sadu Budu ruwana wadintai / සාදු සාදු බුදු රුවන වදින්ටයි / Ven. Kiribathgoda gnananan | 31 |  |
| [uhDnaFcbpQ0](https://www.youtube.com/watch?v=uhDnaFcbpQ0) | Shraddha TV | හිතන විදිහ වෙනස් කළ ගමන් පව්කම් නැතිවෙනවා. මෙන්න ක්‍රමය / Venerable Kiribathgoda Gnananand | 93 |  |
| [_tGJ0nLztYE](https://www.youtube.com/watch?v=_tGJ0nLztYE) | Shraddha TV | අද්භූත පුණ්‍ය විපාක - වස්තුව රැකෙන පින්කම් / Venerable Kiribathgoda Gnanananda Thero | 98 |  |
| [6iIieKGtox8](https://www.youtube.com/watch?v=6iIieKGtox8) | Mahamevnawa | බුදු ගුණ කවි සජ්ඣායනය ~ Ven. Kiribathgoda Gnanananda Thero | 32 |  |
| [Q7PKj40rvC0](https://www.youtube.com/watch?v=Q7PKj40rvC0) | Mahamevnawa Galle | ඔබේ ජීවිතයේ අවසන් දවස අද වුනොත්? / Most.Ven. Kiribathgoda Gnanananda thero | 74 |  |
| [-Hi3d8THWKk](https://www.youtube.com/watch?v=-Hi3d8THWKk) | Mahamevnawa | චතුරාර්ය සත්‍යය විස්තර වශයෙන් - Ven Kiribathgoda Gnanananda Thero | 78 |  |
| [V4CE_a5-6wo](https://www.youtube.com/watch?v=V4CE_a5-6wo) | Mahamevnawa | නරක සිතුවිලි වලට අකමැති නම් අහන්න  / Venerable Kiribathgoda Gnanananda Thero | 69 |  |
| [xxwsCRH5xKo](https://www.youtube.com/watch?v=xxwsCRH5xKo) | Mahamevnawa | සරණෙහි මනාකොට පිහිටන්න - බුදුගුණ මැනැවින් හඳුනාගන්න - Kiribathgoda Gnanananda Thero | 154 |  |
| [YdJ0EJ9uKHs](https://www.youtube.com/watch?v=YdJ0EJ9uKHs) | Mahamevnawa Galle | මීට වඩා වාසනාවක් වෙන නම් නෑ.../ Most Ven. Kiribathgoda Gnanananda thero | 97 |  |
| [4oRVBL7K_2Y](https://www.youtube.com/watch?v=4oRVBL7K_2Y) | Shraddha TV | ධර්මාවබෝධයට ආසානම් අවසානය තෙක් අහන්න /  Ven. Kiribathgoda Gnanananda Thero | 137 |  |
| [kup8eBdMVAE](https://www.youtube.com/watch?v=kup8eBdMVAE) | Shraddha TV | ​බලන්න, තේරුණේ නැති නිසා පැටලුණ හැටි.. / Venerable Kiribathgoda Gnanananda Thero | 72 |  |
| [ZZAyCS52fo4](https://www.youtube.com/watch?v=ZZAyCS52fo4) | Shraddha TV | 'ප්‍රඥාව' ගැන හරියට ම දැනගන්න / පූජ්‍ය කිරිබත්ගොඩ ඤාණානන්ද හිමි | 104 |  |
| [mYOkVWVnbek](https://www.youtube.com/watch?v=mYOkVWVnbek) | Shraddha TV | මේ අය කා කොටාගන්නේ ඇයි කියලා දන්නවා ද? / Venerable Kiribathgoda Gnanananda Thero | 107 |  |
| [Pcg0E2Eth-o](https://www.youtube.com/watch?v=Pcg0E2Eth-o) | Mahamevnawa | අති ගම්භීර පටිච්ච සමුප්පාද ධර්මය / Most Ven. Kiribathgoda Gnanananda Thero | 143 |  |
| [S8PcdoJ9ezM](https://www.youtube.com/watch?v=S8PcdoJ9ezM) | Mahamevnawa and Shraddha TV | පින් ඇත්තෝ අසත්වා! බක් පුන් පොහෝ දා විශේෂ ධර්ම දේශනාව - පූජ්‍ය කිරිබත්ගොඩ ඤාණානන්ද ස්වාමීන | 117 |  |
| [euVSlj-eVXI](https://www.youtube.com/watch?v=euVSlj-eVXI) | Mahamevnawa and Shraddha TV | සිතේ ඇවිලෙන ගිනි නිවන දහම - වෙසක් පොහෝදා විශේෂ ධර්ම දේශනය - කිරිබත්ගොඩ ඤාණානන්ද ස්වාමීන් ව | 115 |  |
| [FnT0LuyRNww](https://www.youtube.com/watch?v=FnT0LuyRNww) | සත්පුරුෂයා  | පින උපදින්න නම් කළ යුතු දේ / Most Venerable Kiribathgoda Gnanananda Thero / @සත්පුරුෂයා1 | 54 |  |
| [NA6b07SnMKU](https://www.youtube.com/watch?v=NA6b07SnMKU) | Mahamevnawa | කාමයන්ගේ සැබෑ තතු අවබෝධ කිරීම  / Kama Sutta (කාම සූත්‍රය) ~ Ven.Kiribathgoda Gnanananda Th | 83 |  |
| [lnsQdH2kREs](https://www.youtube.com/watch?v=lnsQdH2kREs) | සත්පුරුෂයා  | හිතන විදිහ වෙනස් කරන්න / Most Venerable Kiribathgoda Gnanananda Thero / @සත්පුරුෂයා1 | 92 |  |
| [A0QR_hNrzi8](https://www.youtube.com/watch?v=A0QR_hNrzi8) | සත්පුරුෂයා  | හිත පහදවාගන්න හොඳටම උපකාරී වන දේශනාවක්/Most Venerable Kiribathgoda Gnanananda Thero/@සත්පු | 84 |  |

## Transcribe and check

1. Download this repo with its `audio/` folder.
2. In `review/transcripts.tsv`, listen to each clip. Put `y` in `keep` if only the teacher speaks Sinhala in it. Fill in `setting`, `topic`, `audio_quality` and `transcript`.
3. Write what is said. Keep repeated words. Do not correct the grammar. A `draft`, taken from the video's subtitles where it has any, is only a starting point.
4. Run `python3 scripts/build_test.py`, then `python3 scripts/check.py`.

## Compare systems

```bash
python3 scorer/score.py --data data/v1/test.jsonl --predictions predictions.jsonl > scores.json
python3 scorer/compare.py systems/*.jsonl
```

`predictions.jsonl` has one line per item: `{"id": ..., "output": ...}`. Lower error rates are better. The main score is `wer`.

## License and credit

MIT for the code and lists in this repo. **The MIT license does not cover the audio.** The clips in `audio/` are short excerpts from public videos, shared here to test speech-to-text systems. The rights stay with their owners. If you own the rights to a clip and want it removed, open an issue in this repo. Transcribers and reviewers: none yet.
