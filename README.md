# PLanQC Authors Atlas

**Open the atlas: https://atlas-science.github.io/PLanQC_atlas/**

A map of the people of **PLanQC, the International Workshop on Programming Languages for Quantum Computing**: a workshop on programming languages for quantum computers.

- Every circle is a person who took part in PLanQC.
- A line joins two people who wrote a paper together; a thicker line means more joint papers.

Click a circle to see what the person did at PLanQC.
Type a name or a word of a title in the search box.

## Where it was held

PLanQC has its own organizers. It met with POPL in 2020, 2024, 2025 and 2026, with PLDI in 2021 and with ICFP in 2022.

| Host | Conference | Years in this atlas |
|---|---|---|
| POPL | The ACM SIGPLAN Symposium on Principles of Programming Languages | 2020, 2024, 2025, 2026 |
| PLDI | The ACM SIGPLAN Conference on Programming Language Design and Implementation | 2021 |
| ICFP | The ACM SIGPLAN International Conference on Functional Programming | 2022 |

## Where the data come from

- The programme comes from the pages of the workshop (https://popl20.sigplan.org/home/planqc-2020, https://pldi21.sigplan.org/home/planqc-2021, https://icfp22.sigplan.org/home/planqc-2022, https://popl24.sigplan.org/home/planqc-2024, https://popl25.sigplan.org/home/planqc-2025, https://popl26.sigplan.org/home/planqc-2026). Each file in `data/programs/` names its source.
- The people are matched with [dblp](https://dblp.org/), which gives every author an id of their own. A name that
  fits no single person in dblp is written as printed.
- **Not complete yet**: the organizers of 2020.

## Files

| File | What it is |
|---|---|
| `data/sources/editions.tsv` | one row per edition: year, own number, host, dates, place, page |
| `data/sources/items.tsv` | one row per paper or talk: year, kind, title, people (with their dblp ids), source |
| `data/programs/*.txt` | the programme of each year, written by `tools/import_items.py` |
| `data/workshops.yaml` | the list of editions, written by `tools/import_items.py` |
| `data/people.yaml` | our own decisions about people, and the dblp ids |
| `docs/` | the web page (GitHub Pages) |

Build: `python3 tools/import_items.py && python3 tools/check_atlas.py && python3 tools/build_atlas.py`.
The tools and the page are the same in every conference atlas: see [CONFERENCE-ATLAS.md](CONFERENCE-ATLAS.md).

Corrections are welcome: use the button "Suggestions & corrections" on the atlas page.
