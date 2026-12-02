# Regularize Harness Length Like an ML Objective

**Source:** [https://x.com/peterjliu/status/2105322316054053026](https://x.com/peterjliu/status/2105322316054053026)  
**Author:** @peterjliu  
**Date:** 2026-09-30 (America/New_York)  
**Found in:** likes

## Original Text

> To take a lesson from machine learning applied to harness/prompt engineering, for better generalization it’s important to have an L2 regularization term in your objective function based on the length of the code of the harness (including prompts). And the regularization weight should increase as the model gets better.

## Thread Context

A one-line idea borrowing from machine learning. Very few likes and no replies.

Thread fetch: conversation search returned 0 replies (the post shows 0 direct replies); 0 kept as useful.

## Extracted Tip / Why Useful

When tuning a harness or prompts, add a penalty on the code length of the harness (prompts included), for better generalization. Increase the penalty weight as models improve, so you strip scaffolding the model no longer needs.

**Caveats:**
- A heuristic, not a measured result.

## Topics

- Agent Harness
- Prompt Engineering
- Context Engineering
