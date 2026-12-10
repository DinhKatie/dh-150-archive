---
title: Mother 3 Script Translation & Semantic Similarity
task_type: Translation
artifact: Script sample entry for Mother 3 (2006)
tool: Gemini Hydrogen 4
prompt_settings: >-
  Please translate the following Japanese passage in katakana to English under
  the context that you are a localizer for a major video game company.
manual_approach: >-
  Our group derived our translation using a passage from a fan-made translation
  of the game's script created by user spookychee posted on the public gaming
  forums website GameFAQs alongside a more widely accepted translation led by
  professional translator Clyde "Tomato" Mandelin utilized in the fan release of
  Mother 3.
manual_result: >-
  Spookychee's translation compared to the original text scored a
  0.6988326907157898. Tomato's translation scored a 0.7193821668624878.
ai_result: >-
  Gemini Hydrogen 4's translation compared to the original text scored a
  0.6767721772193909.
metric: >-
  Cosine similarity between multilingual SBERT embeddings of the original text
  and its translation.
norm: >-
  Our benchmark is the Semantic Textual Similarity Benchmark (STS-B), introduced
  in the research article "SemEval-2017 Task 1: Semantic Textual Similarity
  Multilingual and Cross-lingual Focused Evaluation" (2017). In Table 1, the
  authors establish that a score of 4 out of 5 indicates semantic equivalence
  with only minor differences. With this in mind, we decided to consider a
  cosine similarity score of 0.80 or higher acceptable for our purposes. This is
  in parallel with the standards established by the similar experiment in the
  article.
guardrails: No guardrails were required in acquiring usable input.
verdict: Ready for archives
---
View the original text and the three translations: [Text](https://docs.google.com/document/d/1Otb6MP3uhtG4xC7_lqAHh7UfQQGbjxVJ9CaA7_4pAas/edit?tab=t.0)

Having played the game, all three translations successfully communicate the meaning of the original Japanese passage. However, they differ slightly in specific language choices. Tomato’s translation received the highest semantic similarity score (0.7194), followed by Spookychee’s (0.6988) and Gemini’s (0.6768). Qualitatively, Tomato’s translation preserves Bronson’s hesitation through dramatic pauses while maintaining natural English dialogue. Spookychee’s translation communicates the same information but omits several pauses, while Gemini varies its language a bit more in subtle ways.

None of the translations met our benchmark of 0.80, despite all three satisfiably preserving the passage's central meaning. Our experiments demonstrated that the model was sensitive to creator Shigesato Itoi’s unconventional use of phonetic kana as compared to traditional Japanese writing; this was a creative choice by Itoi which likely influenced our quantitative results. The results remind us of the limitations of relying on computational measures a translation's ability to preserve meaning. With this in mind, Gemini is not far behind considering all three translations were subject to the same circumstances. Input was usable right away and the translation suffices; although we do emphasize that the role of authorial supervision remains important.