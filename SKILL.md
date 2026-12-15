---
name: ai-observatory-animation
description: Turn an AI paper or technical question into a source-checked Mandarin animated explainer and a reusable scene plan. Use for research storytelling, character dialogue, covers, storyboards, subtitles, or programmatic animation.
---

# AI Observatory Animation

## Intake
Use one primary source or a supplied excerpt, the audience, and the target length and format. Ask for indispensable missing source material. If preferences are missing, assume a 45–60 second Mandarin pilot with two fictional speakers. For a longer episode, plan scenes first and write one complete sample scene before expanding.

## Workflow
1. **Pick one question.** State what a viewer should understand afterward. Offer two cover/opening pairs: one grounded in a familiar situation, one led by the strongest verified finding. Recommend one for the audience. The first spoken exchange should pay off the cover's promise.
2. **Build the evidence ledger.** Give each material factual claim an ID. Record the primary link and exact locator, what the evidence supports, what qualifier must survive, and status: `supported`, `uncertain`, or `not checked`. Keep observations, interpretation, and fiction distinct. Check units, denominators, dates, and comparisons. If you cannot inspect the source, flag it and remove the claim from publishable copy.
3. **Write the scene for the ear.** One idea per line, natural Mandarin, a concrete example before terminology, and a meaningful objection or follow-up. Put dense numbers and citations on screen. Label invented dialogue as fictional, not as quotations or statements by model providers. Give each line a stable ID; do not recycle IDs on revision.
4. **Hand off to production.** Reuse approved art and voices. Generate and listen to each audio line independently. Set timing from actual selected recordings, not estimated speech speed. Keep dialogue, captions, visual cues and source IDs in one manifest; reframe for vertical rather than cropping. Replace affected lines and recompute downstream timing when audio changes.
5. **Review before release.** Check that the hook is answered, every factual line maps to a source, uncertainty is audible where it matters, technical terms sound right, captions match the selected audio, and charts remain legible on a phone. Treat unreviewed audio/rendering as pending. Keep publication, spending, and asset-sharing outside the skill.

## Return
- Audience, learning takeaway, two cover/opening options, and recommendation.
- Evidence ledger: `claim_id | claim | source + locator | qualifier | status`.
- Scene manifest: `line_id | speaker | spoken_zh | subtitle_zh | visual | claim_ids | audio_ref | duration_ms`. Leave audio fields empty until recordings exist.
- Human review checklist, unresolved claims, and the smallest preview worth rendering.

See [the probability episode example](references/example.md). This skill prepares source and production materials; it does not require a particular model or render a video by itself.
