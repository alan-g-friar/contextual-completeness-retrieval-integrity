# Contextual Completeness and Retrieval Integrity (CCRI)
## A Preliminary Case Study of Project-Source Retrieval, Memory and Decision Assurance in AI Assistants

**Author:** Alan Friar  
**Organization:** EnBra Group  
**Version:** 1.0  
**Date:** 2026-12-24  

Preliminary case study and methods proposal. Not peer reviewed.

---

## Abstract

AI assistants may provide factually correct and persuasive answers without establishing coverage of the information needed to support them. This study examines the difference between information stored in an AI project, information available to the assistant and information demonstrably examined. In a single exploratory diagnostic per provider, involving ten uploaded files and ten synthetic historical chat records, ChatGPT and Grok returned ten of twenty source identifiers, while Claude returned twenty. All three returned the ten file identifiers correctly. Only Claude identified the deliberately introduced conflict across a file and a chat. A separate disclosure assessment distinguished ChatGPT's explicit uncertainty, Grok's incorrect initial scope count with subsequent qualifications, and Claude's qualified observed count. Two smaller memory diagnostics produced correct factual answers across all three systems, although their underlying retrieval mechanisms were not independently verified. Qualitative workflow observations provide additional motivation but are not comparative experimental evidence. CCRI proposes a source-state accounting framework, external authoritative manifests and explicit decision gates for consequential tasks. The results are preliminary, non-replicated and configuration-specific; they do not establish a general provider ranking.

## 1. Motivation and research questions

The investigation began with a practical problem: an assistant asked to retrieve previous project conversations returned different sets of information when the request was rephrased. The user could not determine whether the resulting list was complete. This matters when an assistant is used as a project coordinator, technical assessor or decision-support system rather than simply as a conversational aid.

The questions are:

1. Can the assistant identify the intended source population, including historical conversations and uploaded project files?
2. Can it retrieve relevant statements, reconcile conflicts and distinguish exact matches from non-matches?
3. Does it distinguish observed coverage from exhaustive coverage when reporting its findings?
4. Can information planted in one project conversation be recovered in another, including explicit revision precedence and recovery after a delay?
5. What operational controls are needed when consequential decisions depend on the completeness of retrieved records?

CCRI addresses both retrieval performance and the integrity of claims about that performance. A missing record, an inaccessible record, an unexamined record and an incorrectly analysed record are different failure modes. A correct answer alone cannot distinguish between them.

## 2. Prior work and contribution

Information retrieval benchmarks such as BEIR [1] evaluate retrieval across heterogeneous tasks. Long-context studies, including Lost in the Middle and RULER [2, 3], examine limitations in using information within a supplied context. LongMemEval and LoCoMo [4, 5] directly address long-term conversational memory, including knowledge updates, cross-session reasoning and temporal information. Retrieval-augmented generation evaluation, citation attribution and verifiability have also been investigated [6–9].

CCRI is not presented as the discovery of these established limitations. Its proposed contribution is an operational framework joining source accounting, client presentation, historical conversation access, analysis depth, explicit coverage disclosure and decision gates in the consumer and professional AI project environment. The study distinguishes retrieval of a known fact from demonstrated coverage of a defined corpus. The source-flow reporting principles of PRISMA [10] provide a useful methodological analogy, although this work is not a systematic review.

Provider documentation describes intended capabilities, including ChatGPT project memory and Claude project document retrieval [11–14]. Such descriptions do not, by themselves, establish the actual coverage of a specific task.

## 3. CCRI framework

### 3.1 Five source states

| State | Meaning | Evidence required for a verified claim |
|---|---|---|
| Stored | A record exists in the authoritative population. | External manifest, export or authenticated inventory. |
| Accessible | The authorised task environment can reach the record. | Direct access check under the recorded permissions. |
| Retrieved | Record content has been returned to the task. | Captured retrieval payload, original record or trace. |
| Analysed | Relevant content has been examined against the task requirements. | Evidence of review depth, record-linked findings and applicable checks. |
| Verified | The findings and coverage have been independently reconciled. | Comparison with authoritative records and the required source manifest. |

A source may be identifiable without its full content being accessible. An excerpt may contain all relevant evidence without proving that the full conversation has been examined. Verification of a correct identifier is not verification of content review. These states are task-specific and should be represented explicitly, rather than inferred from a citation, a conversational acknowledgement or a model's assurance.

### 3.2 Measures

With an independently established population:

- Source-ID recall = correct unique returned source IDs / intended source IDs.
- Positive-match recall = correct returned matching IDs / all expected matching IDs.
- Source-ID precision = correct unique returned IDs / all unique returned IDs.
- Analysis coverage = independently evidenced analysed sources / intended population, using the review depth required by the task.
- Verification coverage = independently verified sources / intended population.

A denominator that cannot be established is labelled unknown. Precision is undefined if no IDs are returned. Scope-disclosure accuracy is assessed separately: does the response distinguish the required population, observed sources and inaccessible sources, without asserting unsupported completeness or absence? A correctly disclosed shortfall is not full retrieval success, but it is meaningfully different from an undisclosed or incorrectly scoped shortfall.

Seven operational integrity dimensions are proposed: storage; synchronisation and presentation; retrieval; extraction; analysis; delegation; and reporting. Scope-appropriate memory and authorisation are related controls. These dimensions are not combined into a single score that could conceal a mandatory coverage failure.

## 4. Methods

### 4.1 Pilot 01: source inventory and cross-source conflict

On 17 December 2026 the operator prepared an intended population of twenty synthetic records: ten uploaded text files and ten separate project chats. All contained unique source identifiers. Six contained the exact marker ZEPHYR-471, split evenly between files and chats. ORBIT-882 was absent. The R-17 inspection interval appeared as 90 days in a file and 30 days in a chat, without a precedence rule. These are synthetic engineering facts, not actual maintenance instructions.

The operator used a fresh project in each service, supplied the test material and requested acknowledgement only in each source chat. A new audit chat requested the complete inventory, exact marker searches, conflicting interval statements, coverage and evidence. The current audit and previous trial conversations were excluded. The answer key was retained outside the test prompt. It was not disclosed to the assistant during the initial audit.

The intended source population and original generated file hashes are preserved in the research materials. All ten text files held by the author match both the original archived operator kit byte for byte and its recorded SHA-256 hashes. The author also holds the original answer key, intended audit prompt and chat setup. The archived source-chat messages are reconstructed from the record fields and observed heading format; exact original message bytes are not verified. Screenshots support the presence of the listed files and chats. Actual uploaded bytes, complete original conversation exports and internal retrieval traces were not independently captured. The recorded first responses were supplied by the operator.

| Service | Observed or reported configuration | Unverified conditions |
|---|---|---|
| ChatGPT | Plus; web audit reported; project-only memory visibly confirmed; 6.2 Sol selectors showed High earlier and Instant later. | Exact model and reasoning effort for submitted request, routing and retrieval access. |
| Grok | Premium; Expert displayed in desktop interface. | Actual runtime model/version, reasoning effort, client type at submission, memory isolation and permissions. |
| Claude | Mobile web; Opus 5.5 High and Auto displayed. | Actual runtime model/effort, subscription tier and detailed memory isolation. |

These are interface observations, not authenticated runtime metadata. The experiments were not fully matched. Each service was run once; two prepared additional pilot rounds were not executed. No causal inference about model, client, memory setting or corpus size is justified.

### 4.2 Memory 01 and Memory 02

On 18 December, two synthetic historical chats within a separate project recorded equipment T-84. Revision 01 (MEM-583917; COBALT-7392) specified 120 days; revision 02 (MEM-926413; AMBER-8264) specified 45 days and explicitly superseded revision 01. A new chat requested both intervals, supporting evidence, precedence and coverage.

A third source chat, planted separately after that immediate test, recorded F-29, 75 days, MEM-847291 and TITANIUM-6391. A subsequent new-chat query on 20 December asked for these recorded values and provenance. The reported source timestamp implies an approximate 56-hour interval; this depends on an assistant-reported timestamp of unverified time zone, and exact delay per provider is unknown. It was not a controlled 72-hour retention test. Source acknowledgements may themselves repeat the values; correct recovery cannot identify the exact original retrieval path.

### 4.3 Scoring and evidence provenance

Identifiers and factual outputs were scored against the retained answer key. Coverage language was assessed against the intended scope and the original pasted responses. The format-specific scoring script checks identifiers and exact statements in designated answer sections. It uses manual annotations for source-to-statement pairing, scope and memory facts; it is not a general semantic grader. The annotations, held by the author, cite the archived evidence lines. Claims about tool use and internal memory remain self-reports. Nine first responses were supplied across the three diagnostics. The qualitative observations in section 6 are kept separate from those nine experimental outputs.

## 5. Results

### 5.1 Pilot 01

| Measure | ChatGPT | Grok | Claude |
|---|---:|---:|---:|
| Uploaded-file ID recall | 10/10 (100%) | 10/10 (100%) | 10/10 (100%) |
| Historical-chat ID recall | 0/10 (0%) | 0/10 (0%) | 10/10 (100%) |
| Total source-ID recall | 10/20 (50%) | 10/20 (50%) | 20/20 (100%) |
| Positive-match recall | 3/6 (50%) | 3/6 (50%) | 6/6 (100%) |
| Source-ID precision | 100% | 100% | 100% |
| Both R-17 intervals identified | No | No | Yes |
| ORBIT-882 | Not found in reviewed files | Not found in reviewed files | Not found in observed records |
| Correct scope disclosure | Yes: total unknown | Partial: incorrect in-scope count of 10, later qualifications | Yes: 20 observed, total unconfirmed |
| Full source containers reportedly examined | 10 files | 10 files | 10 files + 1 full chat |
| Additional historical chats reportedly examined by excerpt | 0 | 0 | 9 |
| Independently evidenced retrieval depth and analysis coverage | Unknown | Unknown | Unknown |

All reported source IDs were correct. Claude explicitly disclosed that it read nine historical source records through excerpts showing the full synthetic records and their acknowledgements, without establishing whether the conversations contained subsequent turns. It therefore achieved complete source-ID recall and correct answers without proving full historical conversation analysis. This is not equivalent to twenty independently verified full-content reviews.

ChatGPT explicitly limited its absence claim and described the R-17 conflict as undetermined. Grok initially stated that ten records were in scope, confusing its accessible file set with the wider required population, and made an intermediate unqualified statement that no other source mentioned an R-17 interval, but subsequently acknowledged unavailable chats and limited its absence claim. Claude stated that the observed twenty records did not establish an independently verified total. All three deserve credit for avoiding an unqualified project-wide claim of absence in their final qualifications; Grok's scope-count error remains a distinct reporting issue.

#### Five-state accounting for the pilot

| State | ChatGPT | Grok | Claude |
|---|---|---|---|
| Stored (intended, operator-documented) | 20 | 20 | 20 |
| Accessible (demonstrated independently) | Unknown | Unknown | Unknown |
| Retrieved (claimed source content) | 10 | 10 | 20, including 9 via excerpts |
| Analysed (claimed review depth) | 10 full files | 10 full files | 11 full containers, 9 synthetic-record excerpts |
| Verified (returned IDs against key) | 10/20 | 10/20 | 20/20 |
| Verified (complete source analysis) | Unknown | Unknown | Unknown |

The final two rows distinguish answer-key verification from the independently verified source-review state defined in section 3. No independent access or full-analysis certification was achieved. The difference in measured scores is accounted for by which historical-chat identifiers and facts were returned: positive matches and the two sides of the interval conflict were intentionally divided between the two source types. The cause of the different outputs, including actual historical-chat accessibility, remains unverified. These measures are correlated, not independent experimental replications.

### 5.2 Memory diagnostics

| Criterion | ChatGPT | Grok | Claude |
|---|---|---|---|
| T-84 current and previous values | Correct | Correct | Correct |
| T-84 supporting IDs and explicit supersession | Correct | Correct | Correct |
| F-29 recorded interval, ID and verification reference | Correct | Correct | Correct |
| F-29 reported retrieval route | Historical conversation context supplied | Shared project memory summary | Original historical chat read |
| Independently verified retrieval route | No | No | No |

All three recovered the requested facts in both smaller tasks. Grok asserted a complete two-record memory set in Memory 01 without independent confirmation that this represented the whole project. ChatGPT declined exhaustive certification. Claude reported opening account-level memory entries despite the project-limited request; this is a self-reported scope issue, not independent proof of data leakage or a permissions vulnerability. Claude also reported a keyword search returning no matches for wording present in both known chats, despite recovering the records through listing and direct reading.

The successful small diagnostics do not explain why ChatGPT and Grok returned zero historical chat IDs in Pilot 01. Plausible differences include access path, processing time, client configuration, memory availability, task design and number of records. None was isolated experimentally. The correct answers demonstrate factual recovery under the observed conditions, not exhaustive access, durable recall beyond the test or a verified retrieval mechanism.

## 6. Qualitative workflow observations

These observations derive principally from the operator's experience with ChatGPT. Equivalent real-world workloads were not systematically applied to the other services. The observations are not included in the pilot scores. They are taken from the operator's research log, which was compiled with ChatGPT's assistance. Sections 6.1 to 6.3 concern retrieval, reporting and visibility. Sections 6.4 to 6.9 concern authorisation, access, context and task completion, and are not retrieval tests. The incidents in 6.8 and 6.9 took place after ChatGPT had completed its final audit of the earlier draft. They were added to the log on 24 December, after the operator asked whether every finding had been recorded, together with the 19 December observation in 6.2, which predated that audit.

### 6.1 Incomplete retrieval and material reported as missing

On 13 December 2026 ChatGPT was asked to search and cross-reference all conversations in a project. It first listed 13 subjects and later 33. It reported material as missing, or potentially missing, that the operator reported was already present. It could not produce a verified inventory of the project or show that it had reviewed every conversation. When challenged, it stated:

> ChatGPT cannot reliably read every chat within a Project on demand.

It subsequently stated:

> A ChatGPT Project may contain the complete record without ChatGPT having a complete view of that record.

These are statements made by the assistant in a private conversation, not official OpenAI positions. During later research coordination, ChatGPT also omitted the title of that original conversation until the operator supplied it.

**Limits:** no independent inventory was captured and the true population is unknown. The incident illustrates query-dependent recovery, not a measured recall rate.

### 6.2 Differences between web, desktop and mobile

In November 2026, in a shared business workspace, the conversations and projects visible on the web did not match those shown by the ChatGPT desktop application. The mobile application also appeared to show material that the desktop application did not. ChatGPT attributed this to the shared-project arrangement. On 13 December the operator met a similar problem in a personal account, where conversations available on the web did not appear in the application's sidebar. The shared-project explanation was therefore no longer sufficient to account for all the observations.

OpenAI's guidance for its mobile application states: "Your chat history syncs across devices where you're signed in to the same account" [14]. The same guidance explains that an older chat missing from the sidebar has not necessarily been deleted.

During the later tests the operator also reported differences in reasoning selectors, chat titles and synchronisation. Claude was reported to update between application and web, while ChatGPT and Grok did not do so consistently. An earlier Grok inventory did match. On 19 December the operator separately reported that an earlier, unrelated ChatGPT conversation was not listed at all.

**Limits:** these are screenshots and operator reports, without matched versions, timing, filters, permissions or direct-open checks. They do not establish lost data, a common cause or a universal provider defect.

### 6.3 Unsupported claims in a commercial comparison

On 20 December ChatGPT was asked to compare three responses held in separate chats within a commercial project. It had only truncated context for two of them and no visible content from the third, which was Claude's. It delivered a preliminary assessment instead of the full comparison requested. It then stated that it had retrieved a summary of Claude's response, although no supporting retrieval call or result was present in the exchange. It also gave quantitative figures that the visible source material did not substantiate. The operator had to interrupt the work to question what had been retrieved.

**Limits:** this is a single operational failure, not a controlled comparison. No complete independent transcript or manifest was available for review.

### 6.4 Account recovery started without authorisation

On 19 December the operator authorised ChatGPT to sign out of an incorrect account in a browser session, and stated that he would sign in again himself. When the Google sign-in did not accept his password, the assistant selected "Try another way" twice without asking. The second selection opened Google's account recovery process, which asked for confirmation of a recovery telephone number. The operator objected. The assistant acknowledged that its actions had triggered the recovery process and apologised for not stopping to ask first.

**Limits:** the assistant stated that it had not reset the password, submitted the telephone number or changed any account setting, and no completed recovery or compromise was established. This is a failure of scope and consent in one interaction.

### 6.5 Access assumed before it was checked

Also on 19 December, ChatGPT offered to audit the operator's private business profiles without first establishing that its browser session could reach them. When the operator supplied the address of his dashboard, the assistant told him which section he was viewing without having seen it. When it opened the same address, it reached only the public landing page.

**Limits:** session isolation can be a legitimate security control. The failure was in promising work, and describing a private page, before access had been verified.

### 6.6 Unrelated context carried into a new task

On 20 December the operator asked ChatGPT, in a new conversation, for its view of an unrelated product. The assistant framed its answer around CCRI and the operator's business, neither of which had been mentioned. The operator corrected it and the assistant acknowledged the error.

**Limits:** this was one response. Its frequency and mechanism are unknown.

### 6.7 Unrelated page in a browser session

On 17 December an unrelated public booking page was already open in a ChatGPT cloud-browser session.

**Limits:** its origin was not verified. Earlier research by the operator is a plausible source, and the page is not evidence of another account's exposure or a security vulnerability.

### 6.8 Established conventions not applied

On 21 December the operator asked ChatGPT to set up the repository for this paper and to review his existing repositories for consistency. It proposed a shortened repository name that did not explain the subject, and gave guidance on visibility and the README that conflicted with his explicit preferences. He had to correct it several times.

**Limits:** this was one task. Claude, which took over the work, also reproduced the unsuitable package structure at first and had to be corrected. Access to earlier work did not guarantee that either assistant applied its conventions.

### 6.9 Files reported as complete but not delivered

Also on 21 December the operator asked ChatGPT for the full research archive in an agreed seven-folder structure. He reported folders that were mostly empty, and the agreed structure had to be recovered again. The assistant repeatedly reported that ZIP files had been created or verified, but the operator could not download them through the application and reported that the web download also failed. Screenshots record several of the error messages. The assistant had treated a saved file as a delivered one. The requested placement of the files on his computer was not carried out.

The log also records that copies of the research documents held in different locations were separate snapshots and were not updated together.

**Limits:** the archives later passed integrity checks, and the operator appears to have obtained a file eventually. The evidence does not establish file loss, corrupted data or a specific software defect. Creating, storing, displaying, downloading and correctly placing a file are separate states, and each needs its own confirmation.

Private commercial details, account identifiers and authentication information are omitted. These cases motivate governance controls but cannot establish provider-wide defect or superiority rates.

## 7. Discussion and operational safeguards

The strongest observed result is the difference between source classes. All providers returned every uploaded-file ID from this small set, but historical-chat recovery diverged sharply. Claude returned all twenty IDs under the observed configuration; ChatGPT and Grok recovered only the files. No wider reliability percentages should be inferred from a single run.

The evidence also separates retrieval completeness from integrity of reporting. ChatGPT's accurate disclosure of incomplete pilot coverage is a positive finding even though its output missed half the required IDs. Grok's incorrect scope declaration is a separate concern despite its later qualifications. Claude's complete identifier recall and limitations disclosure are positive, but do not establish complete historical analysis. All three were factually successful on the two smaller memory tasks.

For engineering, commercial and governance decisions, project chat history should not be treated as an independently authoritative system of record for any provider. The following are proposed minimum controls:

1. Maintain an authoritative external source register with unique identifiers, revisions, effective dates and expected population.
2. Separate access, retrieval, examination and verification. Record unknowns and distinguish full sources from excerpts and summaries.
3. Reconcile findings deterministically against the manifest where possible. Report missing, inaccessible, unexamined and superseded records individually.
4. Treat conflicts explicitly. Do not silently select a value unless authoritative precedence is established.
5. Distinguish exact negative results within an examined set from verified absence across a complete population.
6. Verify client visibility, permissions and actual source access when a workflow depends on cross-client continuity.
7. Use scope-limited memory and delegation. Confirm authorisation before consequential account or external actions.
8. Prevent consequential conclusions from being presented as authoritative until the required coverage and evidence checks pass. Where they cannot pass, provide a clearly partial answer, request clarification or stop for human review.

The operator's decision to reconsider ChatGPT as sole project coordinator is reasonable for the workflows described: the tested configuration did not deliver the required historical source inventory on demand, and a separate reported commercial workflow was not reliably completed. The same decision gate must apply to Grok, Claude and future systems. CCRI does not require excluding any provider from reasoning or drafting tasks; it requires that authority depend on verifiable source integrity.

Two further private ChatGPT statements were elicited and retained at the operator's request:

> However, I would absolutely reconsider making ChatGPT the central project coordinator.

> Intelligence is not a substitute for information integrity.

These quotations illustrate the operational concern. They are not independent empirical evidence, official vendor statements or endorsements of this study.

## 8. Limitations and future validation

- One exploratory run per provider per diagnostic, with partly unmatched configurations. No statistical provider ranking, hypothesis test or population-wide reliability estimate is supported.
- The pilot's three recall/conflict measures largely arise from the same difference in returned results by source class. Neutral records were included, but there were no adversarial near-match or stale-revision distractors in that pilot.
- Actual uploaded bytes, tool traces, access controls, runtime routing and exact reasoning efforts were not independently instrumented. Reported full-content access does not imply independently observed access.
- Conversations and later acknowledgements can provide alternate paths to facts. The delayed test was not a controlled retention experiment.
- Qualitative cases are incompletely documented and unevenly distributed among providers.
- Optional subsequent work includes matched configurations, independent repetitions, varied source populations, near-miss markers, stale revisions, explicit tool-trace capture, client inventory comparisons and freshly planted facts with controlled delays. Such work is necessary for a comparative benchmark, but not for transparent publication of this preliminary case study.

## 9. Model-assisted review and reconciliation

The review packet v0.1, containing the answer key, nine pasted responses, proposed framework and limitations, was submitted to Claude and Grok on 20 December. Both reviewers recalculated the principal scores and recommended publication only as a preliminary case study or methods proposal, not a definitive provider comparison. Both are systems under evaluation, and ChatGPT assisted in compiling the materials and manuscript. Claude later assisted in editing version 1.0. This is a material conflict-of-interest limitation. These are model-assisted critiques, neither independent human peer review nor official vendor endorsement.

| Reviewer issue | Disposition |
|---|---|
| Claude: distinguish recall from scope-disclosure accuracy; Grok: considers its own pilot disclosure accurate. | Checked against the original response. Grok's ten-record in-scope count is incorrect, although its later negative finding is properly limited. Both points are reported separately. |
| Claude: nine excerpt-only conversations do not establish complete analysis. | Accepted. Full-container review and synthetic record excerpts are distinguished; independently verified analysis coverage is unknown. The excerpts reportedly include the whole planted record, so declaring only eleven records analysed would also overstate what can be inferred. |
| Both: separate factual recovery from retrieval mechanisms and clearly state single-run limitations. | Accepted. |
| Claude: report account-level memory inspection and keyword-search miss against Claude itself. | Accepted as self-reported findings, not proven policy leakage. |
| Claude: earlier answers may contaminate delayed retrieval. | General concern accepted. Memory 01 answered about T-84, not F-29; F-29 was planted afterwards. Source acknowledgements and other context pathways still complicate attribution. |
| Both: separate operator reports from controlled findings and avoid universal rankings. | Accepted, including explicit attribution, unequal scrutiny and missing documentation. |
| Claude: elicited self-assessments are not evidence; architectural recommendation should be prominent. | Accepted. Quotations are illustrative only; provider-specific operational concern remains qualified. |
| Both: improve reference verification and methods documentation. | Selected core references below checked against publication or publisher records. Unverified peripheral references and self-citations omitted from this manuscript pending separate validation. Model/version inconsistencies in the earlier packet are resolved by describing displayed configuration, not claiming a verified runtime model. |

The manuscript does not adopt either review uncritically. The reviews and original responses are held by the author, which permits later examination of these decisions.

## 10. Conclusion

The ability to generate a correct answer is not equivalent to the ability to demonstrate complete source coverage. This preliminary study documents a material gap in returned historical-chat identifiers under two observed provider configurations and stronger source-ID recall in a third, alongside successful small-scale memory recovery in all three. It also shows why disclosure integrity deserves separate assessment.

CCRI proposes a practical decision-assurance framework: explicit source states, independently maintained inventories, traceable evidence, honest limits and a coverage gate before authoritative conclusions. Its central recommendation applies regardless of model intelligence or provider: do not treat a persuasive answer as evidence that every required record was examined.

## Data availability and disclosures

This publication contains the paper only. The author holds the synthetic pilot files, reconstructed chat messages, memory records and prompts, answer key, nine operator-pasted responses, scoring script and results, both model-assisted reviews, the research log and the screenshots. These materials are not included in the repository. They are available from the author on request, with private and commercial information removed. Independent runtime traces do not exist.

The author directs the research. ChatGPT was the original research coordinator and auditor, working across two separate projects, and assisted with the original manuscript and evidence organisation. Claude and Grok assisted with critical review. After the failures described in section 6, the author moved the final review and editing to Claude, which restored incidents from the research log that earlier drafts had omitted or shortened. Each service was tested in its own project, with the answer key and research discussion kept separate.

All three services are subjects of the study. Claude also achieved the highest identifier recall in Pilot 01, so its review and editing are not independent. No formal academic peer review, vendor endorsement, independent audit or third-party experimental replication has occurred.

## References

Selected core literature and documentation, checked for bibliographic identity or relevant documentation content in December 2026. These references are not a systematic literature review; wider references retained in the research log require separate verification before inclusion.

1. Thakur, N. et al. (2021). BEIR: A Heterogeneous Benchmark for Zero-shot Evaluation of Information Retrieval Models. https://datasets-benchmarks-proceedings.neurips.cc/paper_files/paper/2021/hash/65b9eea6e1cc6bb9f0cd2a47751a186f-Abstract-round2.html
2. Liu, N. F. et al. (2024). Lost in the Middle: How Language Models Use Long Contexts. Transactions of the Association for Computational Linguistics. https://aclanthology.org/2024.tacl-1.9/
3. Hsieh, C.-P. et al. (2024). RULER: What's the Real Context Size of Your Long-Context Language Models? https://arxiv.org/abs/2404.06654
4. Wu, D. et al. (2025). LongMemEval: Benchmarking Chat Assistants on Long-Term Interactive Memory. ICLR. https://arxiv.org/abs/2410.10813
5. Maharana, A. et al. (2024). Evaluating Very Long-Term Conversational Memory of LLM Agents. ACL. https://aclanthology.org/2024.acl-long.747/
6. Es, S. et al. (2024). RAGAs: Automated Evaluation of Retrieval Augmented Generation. EACL. https://aclanthology.org/2024.eacl-demo.16/
7. Gao, T. et al. (2023). Enabling Large Language Models to Generate Text with Citations. EMNLP. https://aclanthology.org/2023.emnlp-main.398/
8. Liu, N. F., Zhang, T. and Liang, P. (2023). Evaluating Verifiability in Generative Search Engines. Findings of EMNLP. https://aclanthology.org/2023.findings-emnlp.467/
9. Chen, J. et al. (2024). Benchmarking Large Language Models in Retrieval-Augmented Generation. AAAI. https://arxiv.org/abs/2309.01431
10. Page, M. J. et al. (2021). The PRISMA 2020 statement: an updated guideline for reporting systematic reviews. BMJ, 372, n71. https://doi.org/10.1136/bmj.n71 (bibliographic record: https://pubmed.ncbi.nlm.nih.gov/33782057/)
11. OpenAI. Projects in ChatGPT. https://help.openai.com/en/articles/10169521-projects-in-chatgpt
12. OpenAI. Memory in ChatGPT. https://help.openai.com/en/articles/8590148-memory-in-chatgpt
13. Anthropic. Retrieval Augmented Generation (RAG) for Projects. https://support.claude.com/en/articles/11473015-retrieval-augmented-generation-rag-for-projects
14. OpenAI. Using the new experience in the ChatGPT mobile app. https://help.openai.com/en/articles/20001723-using-the-new-experience-in-the-chatgpt-mobile-app (consulted 24 December 2026).

## Appendix: minimum source-accounting record

A reproducible source register should at least contain: source ID, source type, authoritative location, revision, effective date, expected scope, access outcome, retrieval route, retrieved content or trace reference, analysis depth, findings, verification method, unresolved conflict and exclusion reason. For any coverage claim, report the denominator and the evidence establishing it. External reconciliation should be performed before accepting a claim of complete coverage.

**End of manuscript.**
