# Project Gamma

## Updated. Again. (I finished the math tho.)

Z3r0_DaYz Software Group & Z3r0_DaYz Intelligence Research Group (Aka just one person) <br>
Research Initiative for Free Thought, Education, and Learning. (RIFTEL).

---

## Ideas

- Causal + Casual Inference (Did these happen at the same time? + Did X force Y or is it a coincidence?)
- LLM Memory Matrix for Linear Attention or State Space Attention
- Pigeonhole Principle (How does this apply to Project Orange River?)
- Concurrency through Asynchronous Parallelism (Efficiency?)
- Decaying Linear Attention
- Energy-based Linear Attention
- Efficient Attention
- Softmax Alternatives
- Open Knowledge Format (for training data, RAG, etc.)
- Vector Databases
- Mixture of Recursions (X unique layers, {0|1|J} round min each, N round max each. Layer-Time = {0|X}-{X*N|K} rounds.)
- Mixture of Experts
- Contrastive Predictive Coding
- TurboQuant
- VectorDBs

---

Our research started with Linear Attention Models, and z-Normalization, to make what we call **Double-Filter Attention**.

Currently, we are on track to create 4 types of models.  
However, we’ll only cover the flagship and add to it.

## Flagship

The plan is for gamma-1-pros-480m-\[mmdd\] to be the flagship model by... whenever the last Wednesday of May is. That seems like a good arbitrary date!    
For now, we're making gamma-1-mini-{250|280|300|350}m with:    
128M dedicated parameters for the 8 Unique "Blocks." 16M each.   
In the future, when I have money and stuff, I plan to make gamma-1-pros-1b, pros-2b, prom-3b, prom-7b, and prol-12b. Alongside gamma-1-self-1b (basically just a mimic of myself ig), gamma-1-nano-80m (simpler), gamma-1-lite-ti (IF I can get it on the TI-84 Plus CE, natively), and gamma-1-media-3b (trained on Social Media, 4chan, CS2, Degeneracy, etc. because, and I quote, "What can go wrong?").   
For context and as a disclaimer: I am not a professional at anything except being stupid and trying stupid things.

We will use:
- Training Checkpoints
- Intermediate Checkpoints
- Final/base Model Checkpoints
- Fine-tuning Checkpoints
- Quantized Checkpoints
- Experimental Checkpoints (For ablations!)

Also, I am personally running Distillation and RLHF in Kaggle!!! (Yay?)   
I personally wish to attempt ArXiv publication once I finish all my experiments and ablations.

##**Decaying Energetic Remembering Selective Stateful Space Double Filter v3.3**    
**DERS3DFv3.3**

Math being re-added soon.

---

## Other development ideas

### Reactivating Intelligent Sliding Window Attention (KEPT)

Base: Grouped Query Latent Attention  
By default: W=3, NetLayerDepth=2, causal.

If a token repeats, this reactivates past instances.  
To improve this, reactivate only key-words and use a Semantic Routing Gate to activate related tokens.  
Tokens are placed into semantic blocks (e.g., cat/rat together, mat instances together).  
Upon reactivation, two neighbor tokens on either side are also reactivated from cache.

Reactivation decays based on:
- semantic similarity
- context
- cosine distance
- token distance

Blocks are also separated into context groups.

### Dual Mixture of Recursions (KEPT: OG by Deepmind)

Some X unique layers.  
Each layer loops recursively Jx minimum, Nx maximum.

Example:

```text
(11-222-4)-(11-222-4)-(11-222-4) (it can fully skip some layers) 
3*(2[1],3[2],0[3],1[4]) with 4 unique layers
```

### Example Explanation:

- **Distinct layers:** 4 (`L1`–`L4`)
- **One cycle:** `L1 → L1 → L2 → L2 → L2 → L4` (`L3` is skipped)
- **Per-cycle counts:** `L1: 2, L2: 3, L3: 0, L4: 1`
- **Repetition:** Up to 3 cycles
- **Routing:** Per-Token!

An outer loop runs up to M times, limited to 32 total loops including inner loops.
Basically...
A combination that can be dubbed: "Cycled Middle-Sequence"

Originally Inspired by Bae et al.’s Mixture-of-Recursions. ([Bae et al., 2025](https://arxiv.org/abs/2507.10524)).

God I suck at writing.

### Mixture of Experts (KEPT!)

8 routed + 1 shared.

(LERCM_Recog + ArtithLang) + Abstract

Routed:
- Logic - Formal Logic and all that
- Emotion - How emotions work and synthetic sympathy
- Rationality - Rational Thought and stuff
- Creativity - How to be creative and test stuff
- (vague/general) Morality - General Ethics
- Recog/Memory-Recall - Remembering things
- Arithmetic - Math stuff
- Human Language - NLP/Reading stuff.

Shared:
- Abstract Shared Expert

Routing limits:
- minimum 1 expert per round (excluding shared)
- maximum 3 experts per round (excluding shared)

### Engram Hash Storage (KEPT)

- Cold: base training data
- Global: general learned information and RAG
- Learned: current learned information
- Active: affective information and data

### DeepEmbeddings (KEPT, but used differently)

Vector factorization of matrices for disk storage and temporary use in RAM.

---

Copyright 2026 Z3r0_DaYz Research Group

   Licensed under the Apache License, Version 2.0 (the "License");
   you may not use this file except in compliance with the License.
   You may obtain a copy of the License at

       http://www.apache.org/licenses/LICENSE-2.0

   Unless required by applicable law or agreed to in writing, software
   distributed under the License is distributed on an "AS IS" BASIS,
   WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
   See the License for the specific language governing permissions and
   limitations under the License.
