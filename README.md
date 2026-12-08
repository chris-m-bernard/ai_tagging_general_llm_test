# Technical Spike: Token Minimization
## Why the tech spike?
Explore minimizing token expenditure while ensuring category outputs remain effective for scoring. We have a limited budget for LLM spending.
## Targeted Technologies:
GPT OSS-20B
Gemini-3.5-flash-lite
qwen3.8-27b
## What data was used?
The MohlerASAG dataset on Hugging Face, using 3 of the given questions.
## How did it work?
The notebook compares GPT-OSS, Qwen and Gemini on 87 student answers to three CS questions from the MohlerASAG dataset. For each model, it identifies recurring themes and misconceptions, then validates the categories it returns. The categories are then exported for review against the original student answers. The charts compare the estimated API cost, input and output token usage and the benchmark price per million tokens.
## Outcomes
Gemini 3.5 Flash Lite was the best fit for the spike’s objective. In the December 1st run that we looked at, it used the fewest tokens and was the only model where every category that it generated had at least two student answers to back it up.
Gemini used 3,447 tokens across the three questions (that's 12% less than GPT-OSS and 9% less than Qwen). Its estimated API cost was 58% less than Qwen’s.
The review found support for 14 of the 14 Gemini categories, 16 of the 18 GPT-OSS categories and 17 of the 18 Qwen categories. As an example, GPT-OSS suggested that students would confuse prototypes with finished products. The review found no evidence of that recurring.
We're recommending Gemini as the default for the next eval. GPT-OSS was the cheapest option; Gemini was the best combination of token efficiency and category coverage on this sample. The next eval should test whether that advantage holds across a wider range of questions and whether it translates into accurate student-level scoring.
