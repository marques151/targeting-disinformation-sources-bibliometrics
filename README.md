# Targeting Disinformation Sources: bibliometric supplementary material

Supplementary material for the master's dissertation *Targeting Disinformation Sources: Tracking Hostile Networks from Telegram to Social Media* (Tiago Figueiredo Marques, Academia da Força Aérea, Sintra, 2026). It holds the Scopus search expressions and the VOSviewer thesaurus files of the bibliometric analysis (Chapter 2 and Appendices A and B of the dissertation), and four record-level tables that support Appendices A and C.

## Search expressions

`search_expressions.txt` reproduces the five Scopus search expressions (Q1 to Q5) exactly as executed on 28 September 2026, with the number of records each returned.

| Query | Role | Records |
|---|---|---:|
| Q1 | Reference field | 16,474 |
| Q2 | Cross-platform dimension | 166 |
| Q3 | Telegram dimension | 218 |
| Q4 | Intersection of Q2 and Q3 | 13 |
| Q5 | Retrieval control (without the phenomenon block) | 63 |

## Thesaurus files

`thesaurus/` holds one VOSviewer thesaurus file per query. Each file is tab-separated with the header `label` and `replace by`: a variant in `label` is merged into the canonical term in `replace by`, and a row with an empty `replace by` removes a descriptor without topical content. The same canonical form is used for each concept in all five files.

| File | Entries | Merged variants | Canonical terms | Removed descriptors |
|---|---:|---:|---:|---:|
| `thesaurusQ1.txt` | 2,091 | 2,063 | 1,528 | 28 |
| `thesaurusQ2.txt` | 62 | 61 | 49 | 1 |
| `thesaurusQ3.txt` | 70 | 69 | 53 | 1 |
| `thesaurusQ4.txt` | 1 | 1 | 1 | 0 |
| `thesaurusQ5.txt` | 18 | 18 | 16 | 0 |

## Appendix tables

`appendix_tables/` holds four record-level tables, in UTF-8 CSV, whose summaries are reported in the dissertation. Each file is named after the appendix of the dissertation that summarizes it.

| File | Content | Rows | Summary in the dissertation |
|---|---|---:|---|
| `A2_messenger_records.csv` | Q1 records matching block O (platforms and media) only through the truncated term messenger*, with the sense of the term | 38 | Section 2.7 and Appendix A |
| `A6_q5_screening.csv` | Screening of the 50 records retrieved only by the retrieval-control query (Q5) | 50 | Chapter 2 and Appendix A |
| `A7_eligibility_academic_records.csv` | Eligibility decision for the 32 academic records screened against the inclusion criteria of the qualitative corpus | 32 | Chapter 3 and Appendix A |
| `C4_disarm_correspondence.csv` | Correspondence between the 22 TTPs of the taxonomy and the techniques of the DISARM Red Framework, version 1.6.1 | 22 | Section 3.6 and Appendix C |

Record titles and bibliographic data are as indexed by Scopus. DISARM technique identifiers and names are those of the DISARM Red Framework (DISARM Foundation, CC BY-SA 4.0).

## Reproducing a map

1. Run the query in Scopus and export its records as CSV, with the bibliographic information and the author keywords.
2. In VOSviewer, create a map based on bibliographic data, choose co-occurrence of author keywords with full counting, and select the thesaurus file of the query.
3. Apply the minimum number of occurrences reported for that query in Appendix A of the dissertation (keyword co-occurrence parameters).

The Scopus exports themselves are not redistributed, in line with the Scopus terms of use. Records indexed after 28 September 2026 will change the counts.

## How to cite

Cite the archived release through its DOI (see `CITATION.cff`), and the dissertation:

Marques, T. F. (2026). *Targeting disinformation sources: Tracking hostile networks from Telegram to social media* [Master's dissertation, Academia da Força Aérea].

## License

The search expressions, thesaurus files and appendix tables are released under the Creative Commons Attribution 4.0 International License (`LICENSE`); the DISARM technique names in `C4_disarm_correspondence.csv` remain under the license of the DISARM Foundation.
