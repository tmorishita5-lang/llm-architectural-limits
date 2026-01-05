Why Large Language Models Cannot Draw a Circle
A Structural Limitation, Not a Capability Issue
Abstract

This document examines a structural limitation of current Large Language Models (LLMs):
their inability to autonomously perform circular thinking—that is, self-referential, recursive, and meta-cognitive reasoning.

The argument presented here is not about intelligence, performance, or scale.
It is about architectural constraints during inference.

Background

While developing and evaluating written content using multiple generative AI systems (including GPT-based models and Copilot), an inconsistency emerged:

Some systems evaluated the same content as “structurally coherent”, while others labeled it as “personal,” “ideological,” or “poetic.”

This discrepancy led to a core question:

Is this difference caused by stylistic interpretation,
or by a deeper structural limitation in how LLMs process reasoning?

This document explores the latter.

The Central Question

Can an LLM autonomously perform circular thinking?

Here, circular thinking does not mean repetition or looping text.
It refers to the following cognitive processes:

Self-reference

Meta-cognition

Perspective switching

Reclassification and restructuring of concepts

Iterative updating of hypotheses based on outcomes

These processes are natural in human cognition.
The claim here is that they do not arise autonomously within current LLM inference architectures.

Architectural Constraints of LLM Inference

LLMs operate under a fundamentally non-circular inference process.

At inference time, the system performs a repeated, one-directional sequence:

Input (prompt)

Internal representation (probability distribution)

Output (next-token prediction)

While previous tokens are referenced, the model does not:

Re-evaluate its own conclusions

Revise prior assumptions

Validate correctness against an internal belief state

This is not a limitation of training data or model size, but a consequence of design.

Key architectural elements include:

Feedforward-only computation during inference

Causal masking in attention mechanisms

Autoregressive generation

All of these enforce a forward-only information flow.

There is no intrinsic mechanism for information to circulate backward into a self-updating reasoning loop.

Why Circular Thinking Does Not Emerge Autonomously

This limitation can be reduced to two structural facts.

1. Outputs Are Not Stored as Belief States

For an LLM, generated output is not a belief, hypothesis, or judgment.

It is simply part of the token sequence used to predict the next token.

As a result, the model cannot:

Treat its own conclusions as objects of reflection

Update its reasoning criteria

Reconsider assumptions as internal state

Self-reference exists only externally—through user prompts—not internally.

2. No Iterative Internal Re-evaluation Loop

Transformer-based models do not perform iterative internal reasoning loops during inference.

Hidden states and KV caches preserve prior information, but they do not:

Reinterpret that information

Evaluate it under new criteria

Decide to retract or revise conclusions

Once a token is generated, it is final.
The model cannot internally decide, “That was wrong—let me go back.”

On System Prompts and Self-Reflection Techniques

Advanced prompting techniques—such as system prompts, chain-of-thought guidance, or self-reflection prompts—can simulate circular reasoning.

However, these methods work by externally constraining the probability trajectory of token generation.

They do not introduce:

Persistent belief states

Autonomous self-correction

Genuine recursive cognition

In other words, the circle is drawn from the outside.

At the moment of inference, no enduring ideological or conceptual core is formed.

Implications for Human–AI Collaboration

Given these constraints, a clear role separation emerges.

Humans

Define and preserve the central axis (values, intent, judgment)

Perform evaluative and circular reasoning

Revisit, reinterpret, and restructure outputs

LLMs

Generate high-precision vectors and candidate structures

Expand ideas linearly and efficiently

Offer alternative formulations and paths

AI excels at directional expansion.
Humans provide orientation and closure.

Conclusion

The inability of LLMs to autonomously perform circular thinking is not a flaw.
It is a structural characteristic.

Human–AI collaboration should therefore be understood not as substitution, but as complementary cognition based on fundamentally different reasoning architectures.

When this distinction is respected, AI becomes a powerful instrument—
not a thinker that replaces human judgment, but one that amplifies it.

Scope and Limitations

This analysis applies to current autoregressive LLM architectures at inference time

Future models with persistent internal state or recursive evaluation may differ

The discussion excludes speculative AGI architectures by design

Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)

This work is licensed under the Creative Commons Attribution-NonCommercial 4.0 International License.

You are free to:
- Share — copy and redistribute the material in any medium or format
- Adapt — remix, transform, and build upon the material

Under the following terms:
- Attribution — You must give appropriate credit to T/MORIO.
- NonCommercial — You may not use the material for commercial purposes.

No additional restrictions apply beyond those specified in the license.

© 2026 T/MORIO
