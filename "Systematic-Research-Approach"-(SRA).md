# How to do Literature Research using the SRA

This project's Web-App is an implementation utilizing the developed "Systematic Research Approach" (SRA). Its singular goal is to provide a useful application to make doing a literature research easier by

1. speeding up documentation
2. minimizing the chance of procrestiation
3. providing an overview for both the researcher and supervisor to track and complete the open literature researches
4. providing a coherent interface to store, process and share literature resources and approaches

# Research Procedure

The proposed research procedure builds on top of three information channels, namely:

- Content-specific information in form of source records (“Sources”)
- Search-specific information in form of “Source Retrieval Efforts (SREs)”
- Interpreted information in form of query-, process- and result-records (“Query-item”, “Process-item”, “Results-item”)

All three channels yield different kinds of research results: Not only the research task and -steps (SREs) and finally retrieved scientific material (sources), but also the initial questioning (queries) together with resource evaluations (process) and ultimately result interpretation and summarization (results) is being expressed.

For a detailed interaction overview, see Fig. 1 (BPMN-like) or Fig. 2 (example workflow) in "Research Protocol".

## Query-, Process- & Result-items

The three interpreted information items (query, process, result) are tightly connected, where a query-item requires a respective process-item which in turn requires a respective result-item. This connection holds over a single research instance, where multiple query-items spawn multiple (single) process- and research-items attached to their respective single query item.
As initial starting points, one either posts an initial query or (less often) post an intrinsic source-retrieval-effort. 

**Query-Item**: The ordinary research pipeline is intuitively instantiated with a query-item corresponding to a research question. The context of the question posed is described and respective sources collected from the source pool. A process-item is then spawned which is referred to by the query-item and the query-item is closed. (Note that if no sufficient number of sources can be obtained from the pool of available sources, a search-retrieval-effort can be engaged to obtain new sources.)

**Process-Item**: The process-item records the evaluation of the collected sources concerning quality criteria such as applicability to the initial query. A result-item is then spawned which is referred to by the process-item and the process-item is closed.

**Result-Item**: The result-item derives conclusions and formulates them broadly as well as in too-long-didn’t-read (TLDR) fashion. Scores concerning the concrete answering of the initially (in the query) posed research question are assigned and the result-item is closed.

New queries, and as such new research questions, may arise while working on any query-/process-/result-item and the initiating item(s) are referenced by the newly instantiated query-item. Thus any query-item may possess pointer to preceding items (query←qNew, process←qNew, result←qNew) together with its own instance-pointer (qNew→procNew).

## Sources & Source-Retrieval-Efforts (SREs)

Sources are primarily scientific research articles (papers), but may also be blogs, forum posts or newsletter depictions. As each source is initially evaluated concerning (subjective) information quality when being acquired, different platforms’ accountability can be described by the credibility quality score.
Sources do hold information regarding own quality (from a SRE). Quality is only saved for:

- a) SRE retrieving the source (see above), as the first intuition after e.g. reading a paper’s abstract gives most initial relevance-metrics; quality information is then stored in the respective source
- b) Process-item using the source, as quality w.r.t. the initial query / question can only be determined after having processed it regarding this exact question

Reference pointers are assigned optionally to sources indicating which source cites other used sources. The direction of referencing is hereby of no interest, as any reference connection between two sources is important, more so than which one cites which, as both “citing” and “cited in” depict connected subjects. Also, direction is implied by the publishing date of two connected sources (the older one being cited by the newer one).
Note also that regarding implementation, the sources may possibly be saved in a SQL DB compared to other items being saved in NoSQL document format. This is however only sensible if mostly (only) papers of concise format were to be considered. The usage of 2 different DB types does may introduce additional administrative overhead.

Source-retrieval-efforts (SREs) describe the process of retrieving sources (initiated from a query or independently) not already present in the corpus of collected sources.
SREs generally appear fine-grained, such that one rather utilizes multiple similar SREs than a single large, potentially contextually overarching one. This should make it easier to track the source retrieval process.
Each SRE queries within multiple platforms (channels) - e.g. search engines (Google, Google Scholar), forums, newsletters etc. - as most information platforms provide similar search patterns; namely keyword-search and referencing. Each SRE instance (a single SRE) also utilizes a single list of keywords though, for which all “viable” keyword-combinations are searched for in each platform / channel. Regarding references within a single given channel, the SRE instance will not only perform a depth-1 search, which would omit any references, but inspect references and respective follow-up references within inspected references up to “a reasonable degree”.
Note that both notions of “viable keyword combinations” as well as “crawling up to a reasonable degree of depth” imply a subjective reasoning of stopping criteria. This will be motivated through respective free-text explanations within each planning-item and given that the inherent choice of keywords is a subjective decision to begin with, the overall research effort does rely on personal, preferable educated, domain-specific assumptions which - given prior preparation, layd-out procedure definition and domain-specific task supervision - are to be well funded.

## Research Protocol

Combining and visualizing the in the preceding two chapters described concepts, _Fig. 1_ displays the resulting procedural plan with entity pools, dependencies and actions.

**Fig. 1**: _Depiction of research procedure with actions and dependencies (BPMN-like)_

![Depiction of research procedure with actions and dependencies (BPMN-like)](https://drive.google.com/uc?id=12pCXVZlDvfI1IZahXTQtdA2nUS_enQqv)

The three information channels of “SRE”, “Source” and “Interpretation” are depicted as separate pools with the interpretation-line occupied with the 3 information items respectively. Starting points occur within the query- and SRE-lane, sources are accumulated in SREs, collected from queries and documented by SREs and processes. Separate documentation concerning question answering is dedicated to the result-lane.

This depiction however only captures the overall research procedure of a single instance. Thus _Fig. 2_ shows multiple entities as utilized by multiple instances (query+process+result (items) or SREs) and how the are getting referenced.


**Fig. 2**: _A continuous research procedure example_

![A continuous research procedure example](https://drive.google.com/uc?id=1WFEhdre5Q2tNP3byv7k6B2LEt9QeaPnO)

Blue (full) arrows depict instance pointer, and as such references within a single research instance. Blue (dashed) arrows also indicate references to earlier instances responsible for the spawning of new queries. Green (dashed) arrows indicate spawning of SREs due to the need of more sources, where orange arrows and entities represent sources and how they get employed.

## Modelling

What follows is the structural description of documents within the NoSQL datastore, together with an explanation of types and content formats.

### Attribute-Datastore-Format 

The depth-0 elements (SRE, Source, Query-Item, …) are document-names, depth-1 elements are attribute-names. Text in parenthesis is general information), values in brackets depict attribute types, question marks indicate optional attributes.

- Source-Retrieval-Effort (SRE)
  - id (unique identifier) [int]
  - prev_ptr (if initiated not independantly, which query initiated it) [int]
  - ts [date]
  - platforms (Google / Google Scholar / LinkedIn) [str]
  - key_/words (used keyword combinations within search) [list[str]]
  - ? srcs (list of accumulated sources with initial quality estimate) [list[int]]
  - backlog (browsing history of respective SRE as CSV stored (no info lost)) [obj]
    - (depending on CSV format)
- Source (“single (online) source: where to find, what type, misc. description”)
  - id (unique identifier) [int]
  - url [str]
  - urldate (also time of entering source into the docu-system) [date]
  - type (paper / blog / forum thread / newsletter / …) [str (enum)]
  - title [str]
  - ? authors [list[str]]
  - ? keywords [list[str]]
  - date [date]
  - abstract (paper→ abstract; otherwise short summary) [str]
  - ? src_ptrs (paper references / blog links / … to other (stored) sources; reference them here by respective src-id) [list[int]]
  - quality_info (bundle of subjective quality information assessed upon source retrieval in SRE) [obj]
    - quality_subject_relevance (how generally useful is the source expected to be concerning overall research question/task? 0(bad)-7(good)) [byte]
    - quality_informative_content (how much formal information is actually present in the source? 0(basically none)-7(only formal information)) [byte]
    - quality_context (how precisely does the source motivate its findings and respective context? 0(very general, no going in-depth)-7(well motivated, detailed, much cross-referencing)) [byte]
    - quality_illustration (how well is information processed to make it easy to understand / put into context? 0(no pre-processing / filtering / illustrating)-7(huge effort to explain concepts, many illustrations, much context overview provided)) [byte]
  - ? comment (free-text note to the respective source) [str]
- Query-Item (“what was being searched for”)
  - id (unique identifier) [int]
  - prev_ptr (pointer (ID) to respective previous (init. sparking) q-/p-/r-item) [int]
  - ts (time of final process specification) [date]
  - desrc (free-text description of why query was initiated) [str]
  - srcs (IDs of used sources) [list[int]]
- Process-Item (“how did the search go, what was being processed, what (kind of thing) was being found”)
  - id (unique identifier) [int]
  - prev_ptr (pointer (ID) to respective previous query-item) [int]
  - ts (time of final process specification) [date]
  - srcs_eval (evaluation of all used sources) [list[obj]]
    - src_id (ID of used source(all of assoc. query)) [int]
    - quality_applicability (how precisely did source apply to given query? 0(few/no query-specific insight)-7(exactly query-related info)) [byte]
    - quality_relevance (how relevant was the source to the result of the processing (as part of the complete corpus of (re)sources)? 0(no impact)-7(was fully utilized, helped a lot)) [byte]
    - quality_holism (how good would source answer query on its own? 0(needs many more srcs)-7(could give answer on its own)) [byte]
    - ? comment (free-text note to the respective source) [str]
  - proposition (free-text concerning adjustments, comments etc. that came up during query processing) [str]
- Result-Item (“insight”)
  - id (unique identifier) [int]
  - prev_ptr (pointer (ID) to respective previous process-item) [int]
  - ts (time of final result specification) [date]
  - tldr (free-text summary (short) what the result to the initial query is) [str]
  - dscr (free-text concerning findings (extensive applicable)) [str]
  - scores (accumulation of scores regarding overall query-answering task(all subjective; byte)) [obj]
    - research_effort (how difficult / time-consuming was answering the query? 0(simple)-7(hard)) [byte]
    - novelty (is it a rather new / uncommon topic? 0(common/overused)-7(unknown/new)) [byte]
    - qor (quality of result 0(low)-7(high)) [byte]

### Remarks

Concerning platforms / channels from which sources are being retrieved, their respective assessed quality is being recorded in SRE as source quality scores. The type of destination is furthermore recorded in the platform-attribute.

Note that the scoring procedure is (as mentioned) subjective. As to which quality criteria are being applied: 

<details><summary>This description</summary>
<p>


- Source:
  - Subject Relevance
    - How generally - subjectively - useful is the source expected to be (Topic, Research-Question)? [0-7]
    - Takes into account how relevant the source is expected to become concerning queries on the literature research subject.
  - Informative Content
    - How much formal information is actually present in the source (Descriptions, Autonomy)? [0-7]
    - Describes the amount of formal descriptions, motivations and generally coherent information present in the source. Thus a) the more descriptive a source the more formal information it holds, b) more referencing equals less information, c) more precise distinction (generally) indicates less information content.
  - Context
    - How precisely does the source motivate its findings and respective context (References, Topology)? [0-7]
    - This mainly focuses on cross references, where many references indicate a holistically covered research. The more concise a source appears, the more in-depth this source can be explored without running into blind ends not mentioned / thought of by the author(s).
  - Illustration
    - How well is information processed to make it easy to understand / put into context (Figures, Structures)? [0-7]
    - This - compared to conciseness - mainly focuses on the way the information is being presented concerning utility and understandability. The more illustration (figures, visualization, structures) a source uses to explains its motivation, the easier the source can be used by non-domain-experts.
- Process-Item:
  - Overall 
    - How generally useful was the source for the given query? [0-7]
  - Applicability
    - How well does the source apply to the given query (Topic, Aspect)? [0-7]
    - This is connected to the “Subject Relevance” score of a source, but applied to the respective query instead.
  - Relevance
    - How important is the insight retrieved from the source to answering the query (Preciseness, Specialized)? [0-7]
    - This partly refers to how much of the final answer was due to this specific source, but not how much of the source could be used (which partly results from the holism score). Relevance focuses on the speciality of insight and how groundbreaking a source appears to be.
  - Holism 
    - How good would the source answer the query on its own (Generality, Spanning)? [0-7]
    - A general metric for how extensive a source tackles the questions posed by the given query. Thus, a) a relevant, ‘high-quality’ source performs better, b) a more ubiquitous source is expected to score higher. This is connected to the “Informative Content” score of a source, but here applied to the answering of a query.
- Result-Item:
  - Research Effort 
    - How difficult / time-consuming was answering the query? [0-7]
    - This should reflect the difficulty level and/or efficiency of the query.
  - Novelty 
    - Is it a rather new / uncommon topic? [0-7]
    - A high score indicates a new, previously not quite researched subject, which is answered only by composing insight from multiple connected fields of study. As such, a novel result relies more on source (re-)interpretation as it does on providing precompiled answers by precise sources with matching research questions.
  - Quality of Result (QoR)
    - How satisfying is the result? [0-7]
    - Subjectively speaking, this scores whether or not the query was processed to an extent that answers the underlying question in a satisfying and meaningful way.

</p>
</details>
<br>

aims to explain the thought process behind the evaluation and distribution of scores for the different types of scores recorded in the datastore. The structure is Type → Quality-Criterium → (Descr. short + Range), (Descr. long / explained).