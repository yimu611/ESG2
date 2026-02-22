Central-Bank Communications, Financing Frictions, and the Evolution of ESG and Digital Transformation: Evidence from China’s A-Share Firms
 
Online Supplement

This folder contains replication-style materials that mirror the structure of the paper:
- Time-stamped PBoC communications -> quarterly indices (tone_q, green_q, digital_q)
- Event-study timestamp mapping -> event day tau=0 and event-time window construction
- Lexicon and topic dictionaries -> measurement documentation
- Diagnostics and placebo checks -> falsification logic

Files
1) OS_CommunicationCorpus.csv
   Full corpus list (doc_id, timestamp, category, url stub, token_count, flags).
2) OS_TimestampMapping_Examples.csv
   Worked examples for mapping release timestamps to event day tau=0.
3) OS_ToneLexicon.csv
   Hawkish/Dovish lexicon used for tone scoring.
4) OS_TopicDictionaries.csv
   Keyword dictionaries for green, digital, and placebo topics.
5) OS_TopicModel_Diagnostics.csv
   Topic-count diagnostics (coherence, perplexity) for selecting K.
6) OS_TopicTopWords.csv
   Top words by topic for K=60.
7) OS_TopicMapping.csv
   Mapping of selected topics to the green and digital themes.
8) OS_PlaceboResults.csv
   Placebo-topic falsification results for the medium-run panel interactions.
9) OS_PlaceboEventStudy.csv
   Placebo-topic event-time coefficients.
10) OS_Figure_OS1_TopicDiagnostics.png
   Figure used in the appendix.
