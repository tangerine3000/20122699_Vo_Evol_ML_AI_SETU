# Metabolize Paracetomol: results

## Table 1 · Results

| Quantity | Value |
|---|---|
| Biggest error against the answer sheet | 0.535 |
| Success test | passed |
| Training time | 1 s |
| Model size | 1153 numbers |
| Example-learner, 64 examples: biggest error | 4.50 |
| Outside the range: law-learner / example-learner | 0.134 / 23.64 |
| Smallest model that passes | 321 numbers at 16 bits = 642 bytes |
| Language model (llama3.2:1b, about 1.3 GB): its 3 answers | 3.675, 2.971, 3.501 |
| Language model: biggest error / spread of its answers | 12.7 / 0.704 |
| Time per answer: language model / your model | about 96.0698 s / 6.9 µs |

## Table 2 · Checks

| Check | Result |
|---|---|
| New points | 0.536 at the checking points, 0.539 at 1,000 new points |
| Must always be true | holds at 100.0% of 2,000 moments |
| k changed by 20% | the answer moves by 7.82; the model's own score did not warn us |

**What the law leaves out:** no absorption phase (the full 500 mg is in the body at time 0), one shared half-life for everyone, plus individual metabolism, liver function, and kidney function.
