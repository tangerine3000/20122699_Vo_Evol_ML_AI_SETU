# Metabolize Paracetamol

**Question:** Can a model that learns only from first-order paracetamol elimination, with no measured data, predict the amount remaining after 10 hours (from a 500 mg dose) to within 0.5 mg?

**Author:** Tanya Vo, 20122699 · The Evolution of Machine Learning and AI, SETU

## The law

In plain words: the paracetamol amount falls by the same fraction each hour, so it never goes below zero and only ever decreases.

\[
\frac{dA}{dt} = -kA,\quad k = 0.3465\ \text{h}^{-1},\quad A(0)=500\ \text{mg}
\]

## How to run it

1. Open each notebook in Google Colab (Upload notebook), then save a copy in Drive.
2. Run cells from top to bottom in each notebook.
3. Use the same law cell (Part 2) across Weeks 8 to 10.

| Notebook | What it does |
|---|---|
| `notebooks/week7-lab/capstone_step1.ipynb` | Defines the law, numbers, start value, and answer sheet |
| `notebooks/week8-lab/capstone_step2.ipynb` | Trains the first law-learner model |
| `notebooks/week9-lab/capstone_step3.ipynb` | Compares law-learner vs example-learner and shrinks the model |
| `notebooks/week10-lab/capstone_step4.ipynb` | Runs the three honest tests and prints the README checks table |

## Results

| | My model | Example-learner (best) |
|---|---|---|
| Error against the answer sheet | 0.5347 | 4.497 (64 examples) |
| Time per answer | 2.5 µs | 1.3 µs |
| Size (numbers) | 1153 | 1153 |

**Answer to my question:** Yes. At 10 hours, the model gives 15.59 mg versus 15.64 mg on the answer sheet (difference 0.0474 mg, within 0.5 mg).

**Smallest model that passes my success test:** width 16, 321 numbers, 16 bits each (642 bytes).

## Checks

| Check | Result |
|---|---|
| New points | Biggest error 0.536 at the checking points, 0.539 at 1,000 new points |
| Must always be true | Holds at 100.0% of 2,000 moments |
| 20% wrong-law test | The answer moves by 7.82; the model's own score did not warn us |

## Limits

This law leaves out an absorption phase (it assumes the full 500 mg is in the body at time 0), uses one shared half-life for everyone, and does not model person-level effects such as metabolism, liver function, or kidney function.

The wrong-law test shows that even when the model obeys its law very well, wrong law numbers can still produce very wrong answers.

## How I used AI tools

See [AI_USE_LOG.md](./AI_USE_LOG.md).
