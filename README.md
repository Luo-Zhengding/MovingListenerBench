# MovingListenerBench

**Spatial Audio Reasoning When the Source, the Listener, or Both Move**

Turn your head to the right and a stationary sound directly ahead shifts toward your left. Can an audio-language model hear that change, predict what the turn should sound like, and tell whether the source also had to move?

MovingListenerBench tests these abilities with **2,150 English questions across six task families and 22 subtypes**. Each scene has direct-path and reverberant recordings in both first-order Ambisonics (FOA) and binaural stereo. Pairing every question with all four recordings gives **8,600 question–audio pairs** with the same reference answer across conditions.

![Source and listener motion, four renderings of one scene, and three listener motion patterns](assets/figures/benchmark-highlights.png)

**Paper** · Zhengding Luo, Haowen Li, Haozhe Ma, Yanghao Zhou, Boxiang Wang, Yang Xiao, Wenwu Wang, and Woon-Seng Gan. *arXiv link forthcoming.*

**Dataset** · [MovingListenerBench on Hugging Face](https://huggingface.co/datasets/LuoBoding2025/MovingListenerBench)

## Example questions and answers

These six examples come from the released test split. The wording below is shortened for display. Each ID identifies the full prompt, options, reference answer, and four recordings in `qa/test.jsonl`.

| Task | Question | Reference answer |
| --- | --- | --- |
| Static perception | **Is the stationary source on your left or your right?** <br>`q_e7332478dc522c18429edf4f` | **B. Left.** |
| Source motion | **Your position and facing direction stay fixed. How does the source direction change over the eight-second recording?** <br>`q_06a0d8d4798f0b6f2e141355` | **A. From left to right.** |
| Head rotation | **You turned your head 90° to the right without changing position. Can that turn alone explain the sound directions before and after it?** <br>`q_cec1f9302330506cfb30f165` | **Yes.** |
| Listener translation | **The source stayed fixed. You moved straight ahead, back, left, or right without turning. Which way did you move between the recordings?** <br>`q_b8ac909fa37e156d7662c5b6` | **C. Straight to your left.** |
| Multistage motion | **A fixed source starts directly ahead. You make two head turns. How does the sound direction change in each stage?** <br>`q_2ed7e5685f2ad016e69b46bd` | **0–3 s:** from directly ahead toward your right. **3–10 s:** back leftward toward directly ahead. |
| Joint motion | **The source starts directly ahead at a fixed distance. Which movements could produce the recorded direction change? Select all that apply.** <br>`q_b772edf60b35f6d65a1e4e98` | **A and D.** The source circles right while you stay still, or you turn your head left while the source stays fixed. |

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

Overall exact-match accuracy (%) across the six task families, from paper Table 2. Each column covers the same 2,000 questions. Uniform random selection averages **41.04%** across their answer formats. A dash marks a format outside that model’s reported evaluation.

| Model / configuration | FOA direct | FOA reverb. | Binaural direct | Binaural reverb. |
| --- | ---: | ---: | ---: | ---: |
| Qwen3.8-Omni-Flash (reasoning off) | 55.6 | 56.1 | 49.9 | 50.4 |
| Qwen3.8-Omni-Flash (low) | 79.5 | 71.6 | 59.6 | 57.9 |
| Qwen3.8-Omni-Flash (medium) | 80.7 | 73.1 | 61.3 | 61.5 |
| Gemini 3.8 Flash | 47.2 | 47.4 | 47.9 | 49.2 |
| GPT-audio-1.5 | 28.4 | 28.5 | 29.1 | 29.4 |
| Spatial-Omni SO-7B-MIX | 47.2 | 46.5 | — | — |
| Spatial-Omni SO-30B | 46.1 | 45.7 | — | — |
| AURA | — | — | 42.5 | 41.4 |
| MiDashengLM-Spatial | — | — | 41.5 | 42.3 |

<details>
<summary>Show the remaining 12 model configurations from Table 2</summary>

| Model / configuration | FOA direct | FOA reverb. | Binaural direct | Binaural reverb. |
| --- | ---: | ---: | ---: | ---: |
| Spatial-Omni SO-7B | 45.1 | 45.5 | — | — |
| Spatial-Omni SO-AF3 | 42.7 | 44.4 | — | — |
| Spatial-Omni SO-4B | 41.9 | 41.0 | — | — |
| JAEGER (audio-only, Neural IV) | 40.0 | 39.6 | — | — |
| ST-AudioLM | 35.4 | 31.1 | — | — |
| BAT | — | — | 20.9 | 20.1 |
| OWL | — | — | 3.8 | 3.7 |
| Qwen2.5-Omni-7B | 41.7 | 42.1 | 41.8 | 41.9 |
| Audio Flamingo 3 | 40.4 | 41.2 | 41.4 | 40.9 |
| Phi-4-multimodal-instruct | 41.1 | 41.4 | 42.0 | 41.6 |
| MiDashengLM-7B-1021-BF16 | 41.0 | 41.9 | 41.1 | 41.1 |
| Qwen3-Omni-30B-A3B-Instruct | 40.1 | 40.7 | 42.2 | 41.8 |

</details>

On direct-path FOA, Qwen3.8-Omni-Flash with reasoning off scored **96.0%** on static perception and **50.2%** on head rotation. Its medium-reasoning run scored **82.7%** on head rotation. The figure shows how the six tasks differ even when the overall model scores are close.

![Task-family accuracy for selected models in FOA and binaural audio, with the random baseline on each axis](assets/figures/task-profiles.png)

*Paper Figure 5. Each point averages direct-path and reverberant accuracy for one task family.*

### Open-ended explanations

Selected results from paper Table 3, expressed as **effective rubric credit (%)**. Each cell gives **direct-path / reverberant** scores. Each task contributes 50 responses and 400 possible points per condition.

| Model / configuration | Input | Head-turn explanation | Translation explanation | Multistage description |
| --- | --- | ---: | ---: | ---: |
| Qwen3.8-Omni-Flash (off) | FOA | 80.25 / 68.25 | 49.25 / 47.50 | 63.00 / 58.25 |
| Qwen3.8-Omni-Flash (low) | FOA | 76.75 / 49.75 | 61.50 / 73.25 | 43.00 / 46.00 |
| Qwen3.8-Omni-Flash (medium) | FOA | 70.50 / 56.50 | 60.25 / 75.25 | 42.25 / 43.00 |
| Gemini 3.8 Flash | FOA | 24.25 / 31.75 | 17.75 / 20.25 | 37.50 / 41.00 |
| GPT-audio-1.5 | FOA | 15.25 / 10.50 | 0.25 / 1.50 | 19.50 / 18.75 |
| Spatial-Omni SO-30B | FOA | 29.00 / 21.75 | 24.75 / 10.88 | 0.00 / 0.00 |
| Qwen3.8-Omni-Flash (off) | Binaural | 40.25 / 36.25 | 48.50 / 51.50 | 50.00 / 43.50 |
| Qwen3.8-Omni-Flash (low) | Binaural | 58.50 / 48.75 | 66.75 / 74.75 | 39.50 / 31.75 |
| Qwen3.8-Omni-Flash (medium) | Binaural | 65.25 / 62.25 | 65.00 / 71.50 | 34.00 / 33.25 |
| Gemini 3.8 Flash | Binaural | 23.25 / 31.75 | 19.25 / 15.50 | 39.00 / 48.00 |
| GPT-audio-1.5 | Binaural | 9.00 / 10.25 | 1.50 / 1.25 | 16.50 / 19.75 |
| MiDashengLM-Spatial | Binaural | 7.25 / 12.25 | 12.00 / 14.63 | 10.50 / 15.75 |

On direct-path FOA, the Qwen medium-reasoning run earned more translation credit than the reasoning-off run (**60.25% vs. 49.25%**) but less multistage credit (**42.25% vs. 63.00%**). The two runs used identical translation prompts. The medium run revised 40 of the 50 multistage prompts, so both the prompt and the reasoning setting matter when interpreting that comparison.

<details>
<summary>See reasoning settings and the text-only observation control (paper Figure 7)</summary>

![Qwen task accuracy by reasoning setting and acoustic condition, and text-only accuracy before and after supplying spatial observations](assets/figures/reasoning-analysis.png)

</details>

### What do the spatial channels contribute?

For five spatial models the paper also compares the **same checkpoint** on monaural and full spatial input. This pairs the same questions across both acoustic conditions. Restoring the spatial channels increased closed-set accuracy by **2.63 to 17.78 percentage points**. SO-4B showed the largest change, from **23.63%** to **41.40%**.

![Monaural versus spatial accuracy for five checkpoints and the paired gain with 95% confidence intervals](assets/figures/spatial-input-gains.png)

*Paper Figure 8. The intervals are paired bootstrap intervals that keep both acoustic versions of each question together.*
