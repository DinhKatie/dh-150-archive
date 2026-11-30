---
title: Mother 3 Script Translation & Semantic Similarity
task_type: Translation
artifact: Script sample entry for Mother 3 (2006)
tool: Gemini Hydrogen 4
prompt_settings: Please translate the following Japanese passage in katakana to
  English under the context that you are a localizer for a major video game
  company.
manual_approach: Our group derived our translation using a fan-made translation
  of the game's script created by user spookychee posted on the public gaming
  forums website GameFAQs alongside a more widely accepted translation led by
  professional translator Clyde "Tomato" Mandelin utilized in the fan release of
  Mother 3.
manual_result: Spookychee's translation compared to the original text scored a
  0.6988326907157898. Tomato's translation scored a 0.7193821668624878.
ai_result: Gemini Hydrogen 4's translation compared to the original text scored
  a 0.6767721772193909.
metric: Cosine similarity between multilingual SBERT embeddings of the original
  text and its translation.
norm: 'Our benchmark is the Semantic Textual Similarity Benchmark (STS-B),
  introduced in the research article "SemEval-2017 Task 1: Semantic Textual
  Similarity Multilingual and Cross-lingual Focused Evaluation" (2017). In Table
  1, the authors establish that a score of 4 out of 5 indicates semantic
  equivalence with only minor differences. With this in mind, we decided to
  consider a cosine similarity score of 0.80 or higher acceptable for our
  purposes. This is in parallel with the standards established by the similar
  experiment in the article.'
guardrails: No guardrails were required in acquiring usable input.
verdict: Ready for archives
---


NOTE: Creator Shigesato Itoi intentionally writes the game's text entirely in the phonetic kana syllabary.