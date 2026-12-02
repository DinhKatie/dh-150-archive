---
title: Sentiment toward connection in ACNH excerpts
task_type: Sentiment analysis
artifact: "Animal Crossing: New Horizons"
tool: Gemini, gemini-3.5-flash-lite
prompt_settings: >-
  Classify the sentiment of the following text about how well the game Animal
  Crossing: New Horizons helped people maintain social connections during
  Covid-19 quarantine. Choose positive, negative, or neutral." Output was
  limited by a schema to one of three labels plus a one-sentence reason. VADER
  used the compound score with thresholds of ±0.33 (positive above, negative
  below, neutral between). A 5-second pause was required between requests to
  avoid hitting the limit.
manual_approach: >-
  I read each excerpt and labeled it positive, negative, or neutral based only
  on what it said about the game's ability to maintain social connection or the
  general attitude toward the game. Positive meant the game helped people stay
  connected or feel less isolated. Negative meant its social features failed or
  frustrated people. Neutral meant no stance on connection, such as descriptive
  text or complaints about something else. It took about 20 minutes excluding
  the time taken to collect the excerpts.
manual_result: 9 positive, 7 negative, 4 neutral.
ai_result: >-
  Gemini: 10 positive, 9 negative, 1 neutral. VADER: 14 positive, 6 negative, 0
  neutral.
metric: >-
  Percent agreement with my manual labels. Gemini 17/20 = 85%. VADER 11/20 =
  55%.
norm: >-
  My own manual labels, made before running either tool. Sentiment is
  subjective, so this is not an objective evaluation. "Good enough" is about an
  80% agreement, meaning most of rows labels matched what I myself would give
  them. 
guardrails: >-
  For Gemini: the prompt asked about connection specifically and general
  sentiment as a fallback, I structured output limited answers to three specific
  labels and a short reason, and a 5-second pause between requests was needed to
  avoid overloading on the free tier. For VADER: the thresholds are a choice we
  made in class, (±0.33).
verdict: Ready for archives
---
Gemini matched my labels on every clearly positive or negative excerpt and missed only three neutral ones. In two of those it labeled negative: the Nintendo Life piece about feeling too busy to play (#11), and a Metacritic review that praised the missions but called the game overrated (#18). In the third it labeled positive: a library blog post (#12) that described the game and said it lets you connect with friends. In each case the text had an emotional tone, and Gemini picked up the tone even though I had labeled the text neutral about connection if it had both positive or negative things to say. So the labeling prompt should be very specific when using AI. 

VADER had a much lower matching percentage score (55%). This is likely due to it analyzing individual words. Long complaints about multiplayer, such as the SVG article (#9), scored +0.93 because of words like "friends" and "best." It also scored the Reddit wedding post (#13) as negative at -0.60, probably because of "couldn't have the party," even though the post is warm. It never chose neutral, but that's probably from vague rules about what neutral means. Therefore, VADER is not as ready for archives as AI.

Texts and my manual labels found here: [https://docs.google.com/spreadsheets/d/1c4YYaJMvn1hhAUa7p03NWJBph6OuNCfUjaxmiIpBx2Y/edit?usp=sharing](https://docs.google.com/spreadsheets/d/1c4YYaJMvn1hhAUa7p03NWJBph6OuNCfUjaxmiIpBx2Y/edit?usp=sharing)