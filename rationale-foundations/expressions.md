# Expressions as Participatory Meaning-Making

## Inquiry

How can an agent help a person understand, refine, and expand their beliefs or thoughts without predicting the person's meaning or replacing their contribution with fluent generated text?

The design target is not generic writing assistance. It is a practice in which the user becomes better able to discover what they mean, shape it deliberately, and develop it through parallels. The user and model should both make meaningful creative contributions, while the user retains authority over what becomes part of the thought.

## Three goals, not one pipeline

Understanding, refining, and expanding meaning are separate goals:

| Goal | Governing question | Characteristic operation | Failure to avoid |
| --- | --- | --- | --- |
| **Understand** | What might I mean, and what do I not mean? | Generate and discriminate candidate interpretations | The model declares the user's meaning |
| **Refine** | How can I express accepted meaning more precisely or compactly? | Preserve, emphasize, deemphasize, and compress | Fluency silently changes scope, force, or voice |
| **Expand** | What further structure becomes visible through parallels? | Map relations across cases and inspect where mappings break | Decorative analogy is mistaken for a conclusion |

These modes may be combined in a session, but one is not a mandatory stage of another. Switching modes requires an explicit checkpoint because each has a different product and success criterion.

## Why the user must generate

The skill defines ownership as participatory authorship: the user has significant causal influence over the process and conclusions. It does not define ownership as adding first-person phrases to model-authored prose.

Several research traditions support making the user an active generator:

- [Chi et al. (1994)](https://doi.org/10.1207/s15516709cog1803_3) found that prompting students to self-explain an expository text improved gains in understanding, with stronger understanding among students who produced more self-explanations. This supports asking the user to articulate distinctions rather than only choose polished model text.
- [Chi and Wylie (2014)](https://doi.org/10.1080/00461520.2014.965823) distinguish passive, active, constructive, and interactive engagement. Their ICAP framework predicts greater learning from constructive and interactive activity than from passive reception. This supports dialogue in which both parties contribute ideas and respond to one another.
- [Slamecka and Graf (1978)](https://doi.org/10.1037/0278-7393.4.6.592) found more reliable memory for self-generated words than for presented words across five experiments. The experiments concern verbal memory, not belief ownership, so applying them here is a bounded design inference: require meaningful user generation rather than assuming that choosing from model prose is equivalent.

The requested 50/50 balance is therefore treated as an approximate balance in both meaning-bearing text and influence, not an exact token quota. Across a sustained exchange, the user should originate or materially revise roughly half of the content that survives into the thought. A useful interaction rhythm is:

1. The model contributes a small set of materially different possibilities.
2. The user rejects, selects, changes, combines, or adds to them.
3. Only accepted or user-authored material enters the shared representation.
4. The model makes its next contribution in response to that representation.

This alternation prevents a large model draft from becoming the unexamined center of gravity.

## Ownership in human-AI writing

[Draxler et al. (2024)](https://doi.org/10.1145/3637875) found an “AI Ghostwriter Effect”: participants could declare themselves authors of AI-generated text without experiencing corresponding ownership. Greater influence over the text was associated with greater subjective control and ownership. [Dhillon et al. (2024)](https://doi.org/10.1145/3613904.3642134) found that AI scaffolding could improve writing quality and productivity while moderately decreasing ownership and satisfaction. These findings caution against equating a good final text with a successful authorship process.

[Wan et al. (2024)](https://doi.org/10.1145/3637361) observed mixed and shifting initiative in collaborative prewriting rather than a single fixed division of labor. That supports allowing either party to initiate a possibility while preserving the user's authority to incorporate it.

The resulting design rule is stronger than “keep the human in the loop.” The user must change the trajectory. The model should offer genuine creative material, but it must keep that material provisional until the user works with it.

## Understanding through candidate discrimination

An unfinished thought often does not have one fully formed meaning waiting to be extracted. The model should therefore avoid both extremes:

- **Prediction:** “What you really mean is ...” assigns the user a conclusion.
- **Empty facilitation:** repeatedly asking the user what they mean contributes no new structure.

The productive middle is candidate discrimination. The model proposes a few distinct readings, implications, or tensions. The user then marks what resonates, what does not, and what needs alteration. Contrast makes boundaries visible, while the user's responses establish the accepted meaning.

A shared meaning map should distinguish:

- the kernel or central relation;
- intended emphasis;
- boundaries and explicitly rejected readings;
- stakes, values, or emotional force when material;
- qualifications and uncertainty;
- provenance: user-originated, model-proposed, or jointly revised.

Provenance is not a credit ledger. It is a safeguard against quietly treating an unaccepted model suggestion as the user's belief.

## Refinement as controlled semantic change

Refinement is not synonymous with shortening. It may make a thought clearer, more exact, better ordered, or more compact. Before editing, the collaborators should identify a semantic checksum:

- core claim or image;
- important relations such as cause, contrast, condition, or purpose;
- scope and target;
- strength or confidence;
- qualifications and exceptions;
- value, emotional force, metaphor, or voice when these carry meaning.

The user decides which elements are essential and which may be deemphasized. Candidate rewrites should be compared by semantic effect, not only style. A reverse test—expanding a condensed form and comparing the recovered meaning with the checksum—can reveal silent loss or invention. This is an operational validation method, not a claim that paraphrases can be perfectly equivalent in every context.

## Expansion through structural parallels

[Gentner's structure-mapping account (1983)](https://doi.org/10.1207/s15516709cog0702_3) treats analogy as mapping relations between domains rather than merely matching surface attributes. This suggests that useful parallels should expose a relational skeleton, such as “A protects B by limiting C, but the limit also costs D,” and map that structure into another setting.

[Schwartz and Bransford (1998)](https://doi.org/10.1207/s1532690xci1604_4) found that learners who analyzed contrasting cases before receiving an explanation made more accurate later predictions than several comparison groups. Contrasts helped learners notice differentiating features. For expression practice, this supports using not only confirming parallels but also near-misses and counter-parallels.

Each expansion should therefore include some combination of:

- a near parallel in a familiar domain;
- a far parallel in a different domain;
- a boundary case or near-miss;
- the mapped relations;
- the point where each mapping breaks.

Expansion creates possibilities; it does not automatically amend the original thought. New material should be labeled as entailed, suggested, or speculative until the user adopts it.

## Design consequences

The research and the user's stated goals lead to these concrete constraints:

1. Start by selecting one mode when the request does not make it clear.
2. Do not automatically progress from understanding to refinement or expansion.
3. Offer a limited number of distinct candidates, not an overwhelming brainstorm.
4. Require the user to make a generative move before another large model contribution.
5. Treat model interpretations as candidates until the user accepts or revises them.
6. Preserve rejected meanings because they define useful boundaries.
7. In refinement, report semantic changes rather than presenting one authoritative rewrite.
8. In expansion, map relations and breakpoints and separate implication from speculation.
9. Judge ownership by both meaningful textual contribution and influence over the trajectory, not pronouns or mechanical token counting.
10. Stop when the success criterion for the chosen mode is met; offer other modes without silently entering them.

## Bibliographic record

- Chi, Michelene T. H., Nicholas de Leeuw, Mei-Hung Chiu, and Christian Lavancher. “Eliciting Self-Explanations Improves Understanding.” *Cognitive Science* 18(3), 1994, 439–477. DOI: 10.1207/s15516709cog1803_3.
- Chi, Michelene T. H., and Ruth Wylie. “The ICAP Framework: Linking Cognitive Engagement to Active Learning Outcomes.” *Educational Psychologist* 49(4), 2014, 219–243. DOI: 10.1080/00461520.2014.965823.
- Dhillon, Paramveer Singh, Somayeh Molaei, Jiaqi Li, Maximilian Golub, Shaochun Zheng, and Lionel Peter Robert Jr. “Shaping Human-AI Collaboration: Varied Scaffolding Levels in Co-writing with Language Models.” *CHI 2024*. DOI: 10.1145/3613904.3642134.
- Draxler, Fiona, Anna Werner, Florian Lehmann, Matthias Hoppe, Albrecht Schmidt, Daniel Buschek, and Robin Welsch. “The AI Ghostwriter Effect: When Users Do Not Perceive Ownership of AI-Generated Text but Self-Declare as Authors.” *ACM Transactions on Computer-Human Interaction* 31(2), 2024. DOI: 10.1145/3637875.
- Gentner, Dedre. “Structure-Mapping: A Theoretical Framework for Analogy.” *Cognitive Science* 7(2), 1983, 155–170. DOI: 10.1207/s15516709cog0702_3.
- Schwartz, Daniel L., and John D. Bransford. “A Time for Telling.” *Cognition and Instruction* 16(4), 1998, 475–522. DOI: 10.1207/s1532690xci1604_4.
- Slamecka, Norman J., and Peter Graf. “The Generation Effect: Delineation of a Phenomenon.” *Journal of Experimental Psychology: Human Learning and Memory* 4(6), 1978, 592–604. DOI: 10.1037/0278-7393.4.6.592.
- Wan, Qian, Siying Hu, Yu Zhang, Piaohong Wang, Bo Wen, and Zhicong Lu. “It Felt Like Having a Second Mind: Investigating Human-AI Co-creativity in Prewriting with Large Language Models.” *Proceedings of the ACM on Human-Computer Interaction* 8(CSCW1), 2024. DOI: 10.1145/3637361.
