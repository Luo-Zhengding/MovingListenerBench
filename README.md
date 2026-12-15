# MovingListenerBench

**Spatial Audio Reasoning When the Source, the Listener, or Both Move**

Zhengding Luo, Haowen Li, Haozhe Ma, Yanghao Zhou, Boxiang Wang, Yang Xiao, Wenwu Wang, and Woon-Seng Gan.

<p align="center">
  <a href="https://arxiv.org/abs/2612.19604"><img src="assets/links/arxiv.png" alt="arXiv:2612.19604" width="123" height="42"></a>
  &nbsp;
  <a href="https://huggingface.co/datasets/LuoBoding2025/MovingListenerBench"><img src="assets/links/dataset.png" alt="Dataset on Hugging Face" width="123" height="42"></a>
</p>

Turn your head to the right and a stationary sound directly ahead shifts toward your left. Can an audio-language model hear that change, predict what the turn should sound like, and tell whether the source also had to move?

MovingListenerBench tests these abilities with **2,150 English questions across six task families and 22 subtypes**. Each scene has direct-path and reverberant recordings in both first-order Ambisonics (FOA) and binaural stereo. Pairing every question with all four recordings gives **8,600 question–audio pairs** with the same reference answer across conditions.

![Source and listener motion, four renderings of one scene, and three listener motion patterns](assets/figures/benchmark-highlights.png)

## Comparison with other spatial audio benchmarks

Table 1 compares MovingListenerBench with eight spatial audio benchmarks. The last two columns cover questions about whether listener motion alone explains a recording and which other movements could produce the same directional change. *Paired* means that the same question and scene are evaluated with and without room reflections.

[![Paper Table 1. Comparison of nine spatial audio benchmarks across audio formats, paired acoustic conditions, source and listener motion tasks, and motion reasoning. A dash denotes an unreported feature.](assets/figures/table-1-benchmark-comparison.png)](assets/figures/table-1-benchmark-comparison.png?raw=1)

## Example questions and answers

Listen with stereo headphones. Each row links to the original **direct-path** and **reverberant** binaural WAVs for the same question. The wording is shortened here. Use the question ID in `qa/test.jsonl` for the full prompt, options, reference answer, and corresponding FOA recordings.

| Task | Question | Reference answer | Listen (binaural) |
| --- | --- | --- | --- |
| Static perception | **Is the stationary source on your left or your right?** <br>`q_e7332478dc522c18429edf4f` | **B. Left.** | [▶ Direct](https://cdn.jsdelivr.net/gh/Luo-Zhengding/MovingListenerBench@0ed7d24e431b14c9d02192f230abb5e39144335f/assets/audio/static-perception-direct.wav) · [▶ Reverb](https://cdn.jsdelivr.net/gh/Luo-Zhengding/MovingListenerBench@0ed7d24e431b14c9d02192f230abb5e39144335f/assets/audio/static-perception-reverberant.wav)<br>4 s each |
| Source motion | **Your position and facing direction stay fixed. How does the source direction change over the eight-second recording?** <br>`q_06a0d8d4798f0b6f2e141355` | **A. From left to right.** | [▶ Direct](https://cdn.jsdelivr.net/gh/Luo-Zhengding/MovingListenerBench@0ed7d24e431b14c9d02192f230abb5e39144335f/assets/audio/source-motion-direct.wav) · [▶ Reverb](https://cdn.jsdelivr.net/gh/Luo-Zhengding/MovingListenerBench@0ed7d24e431b14c9d02192f230abb5e39144335f/assets/audio/source-motion-reverberant.wav)<br>8 s each |
| Head rotation | **You turned your head 90° to the right without changing position. Can that turn alone explain the sound directions before and after it?** <br>`q_cec1f9302330506cfb30f165` | **Yes.** | [▶ Direct](https://cdn.jsdelivr.net/gh/Luo-Zhengding/MovingListenerBench@0ed7d24e431b14c9d02192f230abb5e39144335f/assets/audio/head-rotation-direct.wav) · [▶ Reverb](https://cdn.jsdelivr.net/gh/Luo-Zhengding/MovingListenerBench@0ed7d24e431b14c9d02192f230abb5e39144335f/assets/audio/head-rotation-reverberant.wav)<br>8 s each |
| Listener translation | **The source stayed fixed. You moved straight ahead, back, left, or right without turning. Which way did you move between the recordings?** <br>`q_b8ac909fa37e156d7662c5b6` | **C. Straight to your left.** | [▶ Direct](https://cdn.jsdelivr.net/gh/Luo-Zhengding/MovingListenerBench@0ed7d24e431b14c9d02192f230abb5e39144335f/assets/audio/listener-translation-direct.wav) · [▶ Reverb](https://cdn.jsdelivr.net/gh/Luo-Zhengding/MovingListenerBench@0ed7d24e431b14c9d02192f230abb5e39144335f/assets/audio/listener-translation-reverberant.wav)<br>8 s each |
| Multistage motion | **A fixed source starts directly ahead. You make two head turns. How does the sound direction change in each stage?** <br>`q_2ed7e5685f2ad016e69b46bd` | **0–3 s:** from directly ahead toward your right. **3–10 s:** back leftward toward directly ahead. | [▶ Direct](https://cdn.jsdelivr.net/gh/Luo-Zhengding/MovingListenerBench@0ed7d24e431b14c9d02192f230abb5e39144335f/assets/audio/multistage-motion-direct.wav) · [▶ Reverb](https://cdn.jsdelivr.net/gh/Luo-Zhengding/MovingListenerBench@0ed7d24e431b14c9d02192f230abb5e39144335f/assets/audio/multistage-motion-reverberant.wav)<br>10 s each |
| Joint motion | **The source starts directly ahead at a fixed distance. Which movements could produce the recorded direction change? Select all that apply.** <br>`q_b772edf60b35f6d65a1e4e98` | **A and D.** The source circles right while you stay still, or you turn your head left while the source stays fixed. | [▶ Direct](https://cdn.jsdelivr.net/gh/Luo-Zhengding/MovingListenerBench@0ed7d24e431b14c9d02192f230abb5e39144335f/assets/audio/joint-motion-direct.wav) · [▶ Reverb](https://cdn.jsdelivr.net/gh/Luo-Zhengding/MovingListenerBench@0ed7d24e431b14c9d02192f230abb5e39144335f/assets/audio/joint-motion-reverberant.wav)<br>6 s each |

<details>
<summary>See the six task families illustrated (paper Figure 2)</summary>

![Six illustrated tasks with source and listener trajectories, candidate recordings, and a two-stage timeline](assets/figures/task-overview.png)

</details>

## Use the benchmark

**1. Download the test split and recordings.** Sign in on the [dataset page](https://huggingface.co/datasets/LuoBoding2025/MovingListenerBench) and request access. Approval is automatic. With the Hugging Face CLI installed, run the following in a shell. Allow about **70 GB** if you keep both the four archives and their extracted WAVs.

```bash
hf auth login
hf download LuoBoding2025/MovingListenerBench --repo-type dataset --local-dir MovingListenerBench-data
cd MovingListenerBench-data
sha256sum -c SHA256SUMS
tar -xf audio_direct_foa.tar
tar -xf audio_reverberant_foa.tar
tar -xf audio_direct_binaural.tar
tar -xf audio_reverberant_binaural.tar
```

**2. Pair one prompt with one WAV.** Run this Python example from the extracted dataset directory. It prints one complete model prompt and locates its four recordings. Evaluate each condition separately, using only `prompt_en` and that condition’s WAV as model inputs. Save the question ID and condition with each prediction.

```python
import json
from pathlib import Path

root = Path(".")
with (root / "qa/test.jsonl").open(encoding="utf-8") as questions:
    item = json.loads(next(questions))

print(item["prompt_en"])
for condition, view in item["audio_views"].items():
    wav = root / view["path"]
    assert wav.is_file(), wav
    print(item["id"], condition, wav)
```

The release contains **8,300 distinct 44.1 kHz WAVs**. Some questions share a recording. FOA uses four ACN/SN3D channels in `[W, Y, Z, X]` order. Binaural uses left and right channels. Preserve channel order when preparing model inputs and report any resampling or downmixing. A condition label identifies the waveform submitted to a model; individual frontends may handle its channels differently. The index also records the sample rate and SHA-256 of the WAV used in the formal evaluation.

**3. Score the predictions by condition.**

| Output | What to score | Denominator per condition |
| --- | --- | ---: |
| Closed-set accuracy | Compare with the released answer key. Single-choice and yes/no require the correct answer. Multiple-select requires the entire correct set. Unresolved responses count as incorrect. | 2,000 questions (1,650 single-choice, 200 yes/no, 150 multiple-select) |
| Open-ended explanation score | Use the reference and rubric in the answer field. Score each observation, prediction, comparison, or stage description. Apply the rubric dependencies before summing effective credit. | 150 responses × 8 points = 1,200 points |

For example, a correct conclusion about source motion can lose effective credit when the preceding observations do not support it. On a multistage question, timing credit for each stage is capped by its spatial credit. The study used GPT-6.1 Sol to judge individual scoring units and applied the dependency rules in code.

## Evaluation results

The paper evaluates **19 models in 21 configurations**. The tables below report closed-set accuracy and open-ended explanation scores separately.

### Closed-set accuracy

Table 2 reports exact-match accuracy (%) for all six task families and overall. Each audio condition contains 2,000 closed-set questions. The overall random-selection baseline is **41.04%**, rounded to 41.0% in the table. D and R denote direct-path and reverberant audio.

[![Paper Table 2. Closed-set accuracy for every evaluated model configuration, grouped by FOA and binaural input, with six task columns, overall accuracy, and the random-selection baseline.](assets/figures/table-2-closed-set-accuracy.png)](assets/figures/table-2-closed-set-accuracy.png?raw=1)

On direct-path FOA, Qwen3.8-Omni-Flash with reasoning off scored **96.0%** on static perception and **50.2%** on head rotation. Its medium-reasoning run scored **82.7%** on head rotation. The figure shows how the six tasks differ even when the overall model scores are close.

![Task-family accuracy for selected models in FOA and binaural audio, with the random baseline on each axis](assets/figures/task-profiles.png)

*Paper Figure 5. Each point averages direct-path and reverberant accuracy for one task family.*

### Open-ended explanations

Table 3 reports **effective rubric credit (%)** for head-turn explanations, translation explanations, and multistage descriptions. Each task has 50 responses and 400 possible points per audio condition. D and R denote direct-path and reverberant audio.

[![Paper Table 3. Effective explanation scores for every evaluated model configuration, grouped by FOA and binaural input, with separate direct-path and reverberant scores for each of the three tasks.](assets/figures/table-3-open-ended-explanations.png)](assets/figures/table-3-open-ended-explanations.png?raw=1)

On direct-path FOA, the Qwen medium-reasoning run earned more translation credit than the reasoning-off run (**60.25% vs. 49.25%**) but less multistage credit (**42.25% vs. 63.00%**). The two runs used identical translation prompts. The medium run revised 40 of the 50 multistage prompts, so both the prompt and the reasoning setting matter when interpreting that comparison.

<details>
<summary>See reasoning settings and the text-only observation control (paper Figure 7)</summary>

![Qwen task accuracy by reasoning setting and acoustic condition, and text-only accuracy before and after supplying spatial observations](assets/figures/reasoning-analysis.png)

</details>

### What do the spatial channels contribute?

For five spatial models the paper also compares the **same checkpoint** on monaural and full spatial input. This pairs the same questions across both acoustic conditions. Restoring the spatial channels increased closed-set accuracy by **2.63 to 17.78 percentage points**. SO-4B showed the largest change, from **23.63%** to **41.40%**.

![Monaural versus spatial accuracy for five checkpoints and the paired gain with 95% confidence intervals](assets/figures/spatial-input-gains.png)

*Paper Figure 8. The intervals are paired bootstrap intervals that keep both acoustic versions of each question together.*

## Citation

```bibtex
@misc{luo2026movinglistenerbench,
  title  = {{MovingListenerBench}: Spatial Audio Reasoning When the Source, the Listener, or Both Move},
  author = {Luo, Zhengding and Li, Haowen and Ma, Haozhe and Zhou, Yanghao and
            Wang, Boxiang and Xiao, Yang and Wang, Wenwu and Gan, Woon-Seng},
  year   = {2026},
  eprint = {2612.19604},
  archivePrefix = {arXiv},
  primaryClass = {cs.SD},
  url    = {https://arxiv.org/abs/2612.19604}
}
```
