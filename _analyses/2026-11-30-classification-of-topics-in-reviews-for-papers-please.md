---
title: Classification of Topics In Reviews For Papers, Please
task_type: Classification / tagging
artifact: Papers, Please
tool: Claude Sonnet 5.5
prompt_settings: >-
  Immigration/borders

  Government/authoritarianism

  Moral dilemma/ethics

  Social commentary (real-world relevance)

  Gameplay/mechanics

  Other/none


  Using the codebook, tag each row through classification. Each row can have
  multiple tags. For each excerpt, return JSON: {"id":..., "themes":[...],
  "evidence":"a short phrase from the text supporting each theme"} Tag based on
  main themes and not simply if a relevant word appears.
manual_approach: >-
  I tagged the same ~20 excerpts (reviews and essays) with the same six-theme
  codebook.
metric: Number of tags matched / included
norm: >-
  I used my own tags as the benchmark for comparison, seeing how similar the
  AI's tags were to mine. Claude tended to add more tags than I did, but my tags
  were almost always included in its tags. Multiple humans providing their own
  tags would create a less noisy benchmark.
guardrails: >-
  Note that tagging had to be done on main themes and not just if a relevant
  word appeared. Specify that multiple tags were possible.
verdict: Ready with guardrails
---
Against my tags, agreement was moderate (Cohen's kappa 0.59 and 0.45). Claude kept 81 to 85% of my tags but added extras, so its main flaw was over-tagging, especially in "Social commentary," its weakest category (F1 0.33 to 0.40). The two runs agreed with each other (kappa 0.76) more than with me: tags both runs gave matched mine 65% of the time. All 40 evidence quotes were verbatim, though a real quote did not always justify its tag. Claude finished in about 3 minutes, while reading and manually tagging took me about 20 (not counting the time to find sources). Again, Claude tended to add more tags than I did, but my tags were almost always included in its tags. Thus, AI is sufficient as a first-pass, since it tends to include more tags that humans can cut out if necessary.

A spreadsheet of the excerpts, sites, and my tags can be found here: [https://docs.google.com/spreadsheets/d/1R8gFA16lvjupQ7KdToprKJYc8n8ALwN-FmZYdQiISt4/edit?usp=sharing](https://docs.google.com/spreadsheets/d/1R8gFA16lvjupQ7KdToprKJYc8n8ALwN-FmZYdQiISt4/edit?usp=sharing)