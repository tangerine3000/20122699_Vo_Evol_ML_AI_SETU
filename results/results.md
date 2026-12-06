# Metabolize Paracetomol: results

## Table 1 · Results

| Quantity | Value |
|---|---|
| Biggest error against the answer sheet | 2.07 |
| Success test | passed |
| Training time | 4 s |
| Model size | 1153 numbers |
| Example-learner, 64 examples: biggest error | 5.14 |
| Outside the range: law-learner / example-learner | 0.709 / 23.6 |
| Smallest model that passes | 1153 numbers at 8 bits = 1153 bytes |
| Language model (llama3.2:1b, about 1.3 GB): its 3 answers | 3.675, 2.971, 3.501 |
| Language model: biggest error / spread of its answers | 12.7 / 0.704 |
| Time per answer: language model / your model | about 96.0698 s / 6.9 µs |

## Table 2 · Checks

| Check | Result |
|---|---|
| New points | 2.08 at the checking points, 2.09 at 1,000 new points |
| Must always be true | holds at 88.6% of 2,000 moments |
| k changed by 20% | the answer moves by 7.13; the model's own score did not warn us |

**What the law leaves out:** individual metabolism rate, liver function, kidney function, food absorption effects.
