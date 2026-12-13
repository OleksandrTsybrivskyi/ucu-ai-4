---
title: Homework 4 -- Ukrainian School Math with Small LLMs
author: Oleksandr Tsybrivskyi
course: Artificial Intelligence · UCU
date: 2026-12-13
---

## IMPORTANT

The final commit to code was made before 2026-12-13 which is according to the rules. On 2026-12-13 commits only affected report.md or images/ and didnt make any other changes.

Report takes no more that 2 pages long: https://docs.google.com/document/d/1weijfTdzEx7rGTzN1dkZepdMxSbqmvaHAZS67MSq4F4/edit?usp=sharing

## Introduction

In this homework I tested approaches to solving 5 grade math problems with small LLMs like Gemma-3-4B-it MamayLM-Gemma-3-4B-IT v1.0. I used different strategies: from different prompting methods(z_cot, fs_cot, z_pal) to distilating Qwen3-4B into Gemma. The results show problems with only few classes of problems.

## Method


```

## Results

| Model    | Accuracy | F1   |
|----------|----------|------|
| Baseline | 0.71     | 0.68 |
| Ours     | 0.84     | 0.82 |

Images go into the `images/` folder:

<!-- ![Training loss](images/loss.png) -->

## Conclusion

> Summarize your findings here.
