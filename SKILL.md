---
name: Turn user interviews into a ranked feature backlog
description: Extract, dedupe and prioritize feature requests by frequency and segment
---

Description
Reads a set of user interview transcripts or research notes, extracts every distinct feature request, then deduplicates and prioritizes them by how many users asked and which segments they came from. It turns raw qualitative research into a ranked backlog a product manager can act on, with each request traceable back to the interviews that raised it.
Skill content
title: Turn user interviews into a ranked feature backlog
Setup
On first run, ask the user the following and remember the answers for the rest of the session:
Where the interview material lives (pasted transcripts, file paths, a folder, or a doc) and how many interviews are in scope.
What segment dimension matters most for prioritization (for example: plan tier, company size, role, industry, or use case) and, if known, which segment each interview belongs to. If segments are not tagged, ask whether to infer them from the transcript or skip segment analysis.
The prioritization lens: whether to rank primarily by raw request frequency, by number of distinct users, by weighted segment value (for example, requests from a target segment count more), or a blend. Default to distinct-user count with segment breakdown shown alongside.
Any features already on the roadmap or already shipped, so those requests can be flagged rather than presented as new.
The desired size of the final ranked list (for example, top 15) or whether to include the full long tail.
Goal
Produce a deduplicated, ranked backlog of Feature request objects, one per distinct underlying need, each carrying its demand signal (how many users, which segments), representative user quotes, and a priority rank. The run should let a product manager see at a glance what to build next and why, with every item traceable to source interviews.
Step 1 - Ingest and index the interviews
Collect all interview material from the source the user named. If it is a folder or multiple files, list them first and confirm the set before reading.
Assign each interview a short stable identifier (for example, INT-01, or the interviewee's role/segment if names must stay private - never expose personal identifiers in the final output unless the user asks).
Record the segment for each interview using the dimension chosen in Setup. If segments must be inferred, note that they are inferred so confidence can be weighed later.
Confirm the total interview count so denominators in the frequency math are correct.
Step 2 - Extract raw feature requests
Read each interview and pull out every distinct expressed need, pain point, or explicit feature ask. Capture requests that are phrased as complaints or workarounds, not just literal "I want X" statements - an unmet need is a feature request.
For each raw request, capture: the underlying need in your own words (one sentence), a verbatim quote, the source interview identifier, and that interview's segment.
Do not deduplicate yet. Keep every raw mention separate so the frequency count in Step 3 is accurate.
Distinguish a feature request from generic praise or off-topic commentary; discard the latter but keep a running note of anything ambiguous to review with the user later.
Step 3 - Deduplicate into distinct needs
Cluster the raw requests by underlying need, not by surface wording. "I wish I could export to CSV" and "there's no way to get my data out" are the same need.
For each cluster, write a single canonical Feature request statement describing the need.
Merge the evidence: list every source interview and segment that raised it, and keep the two or three strongest verbatim quotes.
Guard against over-merging: if two requests share a theme but imply genuinely different solutions (for example, "faster search" vs. "search filters"), keep them separate. When a merge is borderline, flag it for the user rather than deciding silently.
Count distinct users per need (not raw mentions - one interview mentioning it three times counts once) and the count of raw mentions separately; both are useful signals.
Step 4 - Compute demand and segment signal
For each distinct Feature request, compute: number of distinct users requesting it, that as a percentage of total interviews, and the raw-mention count.
Break the demand down by the segment dimension from Setup - for example "5 of 8 enterprise interviews, 1 of 6 self-serve." Concentration in a target segment is often more meaningful than a high raw total.
Note the strength of each ask: was it a blocking pain, a nice-to-have, or a passing wish? Weight blocking pains higher within the same frequency band.
Flag any request that matches something already shipped or on the roadmap (from Setup) so it is not double-counted as net-new demand.
Step 5 - Rank the backlog
Rank the Feature request items using the prioritization lens chosen in Setup. Apply the ranking rule consistently and state the rule at the top of the output.
When two items tie on the primary signal, break the tie with: concentration in the target segment, then strength of ask, then raw-mention count.
Separate a clear top tier (the items with strong, broad, or high-value demand) from the long tail of one-off requests, so the user is not misled into treating a single mention as equal to a widely-shared need.
Do not silently drop low-frequency requests that came entirely from a high-value target segment - surface them explicitly as "low frequency, high segment value" rather than burying them.
Step 6 - Present and validate
Output the ranked list of Feature request objects using the Format below.
Call out anything the user should sanity-check: borderline merges, inferred segments, and requests that conflict with the existing roadmap.
Offer to re-rank under a different lens (for example, switch from distinct-user count to target-segment weighting) so the user can see how the order shifts.
Format
Present a short header stating the ranking rule and the interview count, then one block per Feature request, ordered by rank.
Feature request
Rank: [n]
Request: [canonical one-sentence statement of the need]
Demand: [X of N interviews] ([%]); [raw mentions] total mentions
Segment breakdown: [e.g. Enterprise 5/8, Mid-market 2/5, Self-serve 0/6]
Strength: [blocking pain | strong want | nice-to-have]
Representative quotes: ["…" - INT-03, Enterprise]; ["…" - INT-07, Mid-market]
Sources: [INT-01, INT-03, INT-07 …]
Roadmap status: [net-new | overlaps shipped feature | already planned]
Notes: [any caveat - borderline merge, inferred segment, conflict]
Edge cases
Few interviews (under ~5): Frequency counts are too small to rank reliably. Say so, present requests grouped by segment and strength rather than a confident numeric ranking, and recommend more interviews before treating the order as decisive.
Untagged segments: If interviews have no segment and the user does not want inference, produce the ranking on frequency and strength alone and clearly mark segment breakdown as unavailable rather than fabricating one.
Vague or aspirational asks (e.g. "make it easier to use"): Do not invent a concrete feature. Record it as a themed pain, note it needs follow-up discovery, and keep it out of the actionable ranked tier.
A single very vocal interviewee who raises many requests: Weight by distinct users, not raw mentions, so one person cannot dominate the backlog. Make the distinction visible in the output.
Contradictory requests across segments (one segment wants a thing simplified, another wants it more powerful): Keep both as separate Feature request items and flag the tension explicitly - it is a product decision, not a merge.
Requests that describe existing functionality: Flag as a possible discoverability or UX gap rather than a net-new feature, and route it accordingly instead of ranking it as new demand.
Sensitive or identifying quotes: Strip personal identifiers from quotes and sources unless the user explicitly asks to keep them, using neutral interview identifiers instead.
