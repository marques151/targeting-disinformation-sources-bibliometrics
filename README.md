# Targeting Disinformation Sources: bibliometric supplementary material

Supplementary material for the master's dissertation *Targeting Disinformation Sources: Tracking Hostile Networks from Telegram to Social Media* (Tiago Figueiredo Marques, Academia da Força Aérea, Sintra, 2026). It holds the Scopus search expressions and the VOSviewer thesaurus files of the bibliometric analysis reported in Chapter 2 and Appendices A and B of the dissertation.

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

## Reproducing a map

1. Run the query in Scopus and export its records as CSV, with the bibliographic information and the author keywords.
2. In VOSviewer, create a map based on bibliographic data, choose co-occurrence of author keywords with full counting, and select the thesaurus file of the query.
3. Apply the minimum number of occurrences reported for that query in Table A-4 of the dissertation.

The Scopus exports themselves are not redistributed, in line with the Scopus terms of use. Records indexed after 28 September 2026 will change the counts.

## How to cite

Cite the archived release through its DOI (see `CITATION.cff`), and the dissertation:

Marques, T. F. (2026). *Targeting disinformation sources: Tracking hostile networks from Telegram to social media* [Master's dissertation, Academia da Força Aérea].

## License

The search expressions and thesaurus files are released under the Creative Commons Attribution 4.0 International License (`LICENSE`).
