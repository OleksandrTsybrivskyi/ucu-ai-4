---
title: Homework 4 -- Ukrainian School Math with Small LLMs
author: Oleksandr Tsybrivskyi
course: Artificial Intelligence · UCU
date: 2026-12-13
---

## IMPORTANT

The final commit to code was made before 2026-12-13 which is according to the rules. On 2026-12-13 commits only affected report.md or images/ and didnt make any other changes.

Report takes no more that 2 pages long: https://docs.google.com/document/d/1weijfTdzEx7rGTzN1dkZepdMxSbqmvaHAZS67MSq4F4/edit?usp=sharing

Model Card: https://huggingface.co/alex312312/gemma3-4b-ukr-math-pal-lora

## Introduction

In this homework I tested approaches to solving 5 grade math problems with small LLMs like Gemma-3-4B-it MamayLM-Gemma-3-4B-IT v1.0. I used different strategies: from different prompting methods(zs_cot, fs_cot, zs_pal) to distilating Qwen3-4B into Gemma. The results show problems with only few classes of problems.

## Method

I made  Stratified 5 fold CV on train, to make proportions of problem classes equal. 

After, I checked different prompting methods(zs_cot, fs_cot, zs_pal) and fs_cot (91%) with arithmetic errors together with zs_pal (81%) with syntax errors gave best results = 97% using Oracle disjunction which showed methods do complementary errors so I used zs_pal only. MamayLM-Gemma-3-4B-IT v1.0 lost or drawn to Gemma in all three methods and was not used.

After that I trained LORA SFT Gemma and it had problems only on few classes of problems. The process was the following: Qwen solwed tasks except for fold 0 and test.csv and wrote code. Code with correct output was used for training. If Qwen mistaken, he was given 3 tries with hints and steps columns known.

For model hardest were U-MASS and D-MUL10. I generated 320 new exammples which were solved with script and SFT v2 was learned from the beginning. The test results were 99%


## Problems

Gemma cannot use float 16 without overflow so bfloat 16, which is slower was used.

Qwen was told not to use quantize() but he did it anyway so instructions were replced to positive from negative.

Qwen used ukrainian comma instead dot in decimal point numbers


## Conclusion

The best results gave Gemma with distillation from Qwen. Results:

Етап / Модель	Стратегія / Дані	Val Fold 0 (n=306)	Unseen (n=18)	Code OK	Public LB
MamayLM-4B	zs_cot	0.8137 (249/306)	1.0000	—	—
MamayLM-4B	fs_cot (3-shot)	0.8235 (252/306)	1.0000	—	—
MamayLM-4B	zs_pal (Python)	0.8039 (246/306)	0.8889	91.5%	—
Gemma-3-4B	zs_cot	0.8007 (245/306)	0.9444	—	—
Gemma-3-4B	zs_pal (Python)	0.8105 (248/306)	0.8333	91.2%	—
Gemma-3-4B	fs_cot (best prompt)	0.9183 (281/306)	1.0000	—	—
Gemma-3-4B + LoRA	SFT v1 (1,215 Qwen3 PAL)	0.9771 (299/306)	1.0000	100%	0.98876
Gemma-3-4B + LoRA	SFT v2 (+320 synthetic = 1,535)	0.9967 (305/306)	1.0000	100%	0.99906

Run instructions on HF model card
