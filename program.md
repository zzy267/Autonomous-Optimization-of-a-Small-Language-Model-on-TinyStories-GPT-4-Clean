# TinyStories Autoresearch Program

This document defines an autonomous research workflow for improving a small language model trained on the TinyStories GPT-4 Clean dataset.

The agent's job is to modify only `train.py`, run fixed-budget experiments, evaluate each change using validation bits per byte, and keep only changes that improve the model under the same evaluation conditions.

---

## 1. Research Objective

Research question:

Can an autonomous LLM agent improve a small Transformer language model trained on TinyStories GPT-4 Clean under a fixed 5-minute training budget?

The single optimization metric is:

```text
val_bpb
