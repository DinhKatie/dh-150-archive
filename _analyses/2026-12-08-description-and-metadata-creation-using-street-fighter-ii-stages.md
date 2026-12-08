---
title: Description and Metadata Creation using Street Fighter II Stages
task_type: Description / metadata creation
artifact: Street Fighter II
tool: Google Gemini
manual_approach: >-
  A human evaluator independently recorded descriptive metadata for three
  gameplay screenshots, including characters, environments, gameplay actions,
  cultural imagery, and exactly ten descriptive tags per screenshot.
manual_result: >-
  Thirty descriptive tags were recorded across three screenshots. Human
  descriptions included both visible features and subjective associations,
  including nostalgia and vintage aesthetics.
prompt_settings: >-
  Gemini was provided with the same three screenshots and metadata framework.
  It was instructed to distinguish visible information from inferred
  information, acknowledge uncertainty, avoid external sources, and provide
  exactly ten unique descriptive tags per screenshot.
ai_result: >-
  Gemini generated thirty descriptive tags and detailed metadata for the
  three screenshots, emphasizing characters, environments, objects, and
  gameplay mechanics.
metric: "Jaccard Similarity: 27.78% average across three screenshots."
norm: >-
  Human-generated metadata serves as the comparison reference. Jaccard
  Similarity measures exact tag agreement, with 100% representing identical
  sets and 0% representing no shared tags. Capitalization was ignored.
guardrails: >-
  Use only the supplied screenshots, distinguish observations from
  inferences, acknowledge unknown information, avoid unsupported conclusions,
  and do not infer a winner solely from remaining health.
verdict: Suitable with human review
---

## Research Objective

This analysis evaluates whether artificial intelligence can generate useful
descriptive metadata for video game artifacts. Three gameplay screenshots
from Street Fighter II were selected to compare human-generated and
AI-generated descriptions of characters, environments, gameplay mechanics,
and cultural imagery.

[View the Street Fighter II artifact]({{ '/artifacts/2026-11-30-street-fighter-ii/' | relative_url }})

## Experimental Method

Both evaluations used the same three screenshots and metadata framework.
Each evaluator provided exactly ten descriptive tags per screenshot.

Jaccard Similarity was used to measure agreement between the human and
AI-generated tags.

**Jaccard Similarity = Number of Shared Tags / Total Number of Unique Tags × 100**

Capitalization was ignored, but the original vocabulary was preserved.
Synonyms were not combined.

## Screenshot 1 — Harbor Stage

![Blanka and Ken on the harbor stage.]({{ '/assets/images/streetone.png' | relative_url }})

**Human-generated tags:**

Vintage, Nostalgic, Summer, Water, Bright, Ken, Blanka, Pixel, Seaside, Arcade.

**Gemini-generated tags:**

arcade, blanka, ken, harbor, ship, dock, spectators, fighting, sprite, pixel.

**Shared tags:** arcade, blanka, ken, pixel.

**Jaccard Similarity:** 4 / 16 × 100 = **25.00%**

## Screenshot 2 — Military Airfield Stage

![Guile and Ryu fighting on a military airfield.]({{ '/assets/images/streettwo.png' | relative_url }})

**Human-generated tags:**

StreetFighter, Guile, Ryu, Aircraft, Military, FighterJet, Combat, SonicBoom, USA, Arcade.

**Gemini-generated tags:**

arcade, guile, ryu, airfield, jet, military, projectile, jumping, tarmac, pixel.

**Shared tags:** arcade, guile, ryu, military.

**Jaccard Similarity:** 4 / 16 × 100 = **25.00%**

## Screenshot 3 — Reclining Buddha Stage

![Vega and Ken fighting in front of a reclining Buddha statue.]({{ '/assets/images/streetthree.png' | relative_url }})

**Human-generated tags:**

StreetFighter, Vega, Ken, Singapore, Palace, Buddha, Claw, Combat, Arcade, Fighting.

**Gemini-generated tags:**

arcade, vega, ken, buddha, temple, statue, stunned, aerial, claw, pixel.

**Shared tags:** arcade, vega, ken, buddha, claw.

**Jaccard Similarity:** 5 / 15 × 100 = **33.33%**

## Quantitative Results

| Screenshot | Human tags | AI tags | Shared tags | Unique tags | Jaccard Similarity |
|---|---:|---:|---:|---:|---:|
| Harbor stage | 10 | 10 | 4 | 16 | 25.00% |
| Military airfield stage | 10 | 10 | 4 | 16 | 25.00% |
| Reclining Buddha stage | 10 | 10 | 5 | 15 | 33.33% |
| **Average similarity** | | | | | **27.78%** |

Average Jaccard Similarity = (25.00% + 25.00% + 33.33%) / 3 = **27.78%**

## Qualitative Analysis

An overall average Jaccard Similarity score of 27.78% shows that there can
be significant differences between human and AI-generated metadata for the
same image. For example, in the first image, words such as "nostalgic,"
"vintage," and "summer" were used by the human assessor. Conversely,
Gemini emphasized more tangible aspects such as "harbor," "ship," and
"spectators." This highlights how humans are able to add subjective and
even emotive information that may not be captured by an AI.

There were also spatial and game-related differences in interpretation.
The human identified the first and third stages as being in London and
Singapore, respectively. However, Gemini interpreted these as being in
the United States and Thailand. This emphasizes the significance of
separating explicit and implicit information. Unlike the human, Gemini
did not speculate about a winner in the absence of an explicit winning
criterion.

Although Gemini provided detailed descriptions, there were instances
where its conclusions differed from the human evaluator's observations.
For example, Gemini interpreted Vega's health bar in the third screenshot
as completely depleted, whereas the human evaluator believed Vega had
more health remaining than Ken. These interpretations would require
independent verification before being accepted as factual information
within the archive.

While the Jaccard Similarity is relatively small, it does not always
reflect badly on an AI. Different words such as "aircraft," "fighterjet,"
and "jet" can often be used to express similar meanings. Numerical
similarity needs to be analyzed alongside its contextual meaning.

## Norm for Comparison

Jaccard Similarity was identified as a suitable numerical method for
analyzing the similarity of groups of terms. Both trials utilized the
same three screenshots, metadata framework, and exactly ten tags per
screenshot. A Jaccard Similarity score of 100% would equate to identical
sets of terms, whereas 0% would represent no common terms.

While the data entered by humans can be used as a benchmark, it is not
itself independently verified. Thus, the output indicates the level of
agreement between the human and Gemini data rather than absolute accuracy.

## AI Guardrails

Gemini was instructed to analyze the supplied screenshots, avoid using
outside sources, distinguish explicit and inferred details, and acknowledge
uncertain information. It was also instructed not to assume that the
character with more remaining health had necessarily been victorious.

Both evaluations followed a consistent metadata framework and tagging
requirement. These guardrails were intended to reduce unsupported
assumptions and improve the consistency of archival descriptions.

## Archival Suitability

AI can be a useful supplementary tool when analyzing video games. Gemini
was effective at describing visual elements, characters, game features,
and cultural representation. People are still vital in analyzing a game
to recognize associated feelings, historical relevance, and cultural
understanding that might not be explicitly illustrated.

Human archivists should review machine-generated metadata before
publication. Combining human interpretation with AI-assisted descriptions
may allow a greater depth of analysis than would be possible using
either approach alone.

## Experimental Limitations

Three screenshots were analyzed using one human evaluator and one AI
system. The human evaluator was aware of preliminary AI-generated
observations, so potential bias in the reference data may have arisen.
Neither the particular versions of the game nor the geographical
interpretations were independently verified.

Jaccard Similarity does not take into consideration synonymous words
or varying interpretations of terms. Therefore, the findings should be
interpreted as an initial investigation rather than conclusive evidence
regarding the effectiveness of AI at producing archival metadata.

## Conclusion

The experiment demonstrates that AI-generated metadata can assist with
the preservation of video game artifacts, particularly by identifying
visible features and organizing descriptive information. However,
preserving the cultural significance of video games requires human
interpretation, historical context, and verification of AI-generated
claims.

**Analysis conducted by Sunny Anand.**
