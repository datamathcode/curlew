# Prior-art search log — 2026-12-19

This is an auditable record of the **captured ranked retrieval outputs**, not an exhaustive systematic bibliographic database export. See [review method](SYSTEMATIC-REVIEW.md). Searches were run in successive batches with general queries, narrowing by mechanism, then named primary sources, followed by queries designed to challenge alternate hypotheses. No lower date limit was used; sources accessible by the review cut-off were considered. Literature search searched arXiv full text; web queries searched ranked indexed web records, including domain-scoped publisher/venue queries where listed.

- **158 queries**, 8 arXiv full-text literature queries and 150 ranked web queries.
- **825 captured result appearances**, 644 distinct normalized URLs; no parseable-result-empty queries. A result appearance is a captured search citation header; snippets, duplicate records, irrelevant hits and mirrors can appear. These are not independent study counts.
- [QUERY-RESULTS.tsv](QUERY-RESULTS.tsv) contains exact query, route, number of captured appearances and ordered source IDs. [SOURCE-INDEX.tsv](SOURCE-INDEX.tsv) contains captured titles/links, query and retrieval reference IDs, and disposition. Retrieval IDs are tool-run identifiers for audit, not stable citations; follow the source URL. URL normalization strips trailing slash and PDF page fragments, maps arXiv PDF and literature snippet references onto abstract URLs where possible; canonical aliases/mirrors remain. Search result truncation or unusual header formatting could omit records.
- **67 URL records tagged named in synthesis or primary project** (mechanical link/repository match, not a count of peer-reviewed papers, full-text reads, or appraised studies). Other results are discovery-only unless explicitly escalated as unresolved priority leads. The matrix differentiates targeted paper sections, abstracts and primary project docs. No invented study-level exclusion or replication counts.
- [CATALOGUE-SCREEN.md](CATALOGUE-SCREEN.md) preserves discovery from the external AI-first language catalogue.
- Repo snapshots used in documentary comparison (README at SHA if available; not a software build):
  - [anthropics/rattle @ 3237c1496bb7](https://github.com/anthropics/rattle/tree/3237c1496bb7566637d2bacf51c67d8c984d4e56)
  - [aallan/vera @ 903a6ff4552f](https://github.com/aallan/vera/tree/903a6ff4552ff4e39d5f5ca744829fa747d73a8d)
  - [contrario/nous @ 279ee8bc7922](https://github.com/contrario/nous/tree/279ee8bc79225a5316916db64d449e124aa4c23c)
  - [DavisPL/PCCC @ 331ebdfe173e](https://github.com/DavisPL/PCCC/tree/331ebdfe173e6ea90de50fc723ef268010d113ba)
  - [Sowiedu/Edict @ e5ba51ad9bf6](https://github.com/Sowiedu/Edict/tree/e5ba51ad9bf670a60163a3f83ec2e95b13062920)
  - [rfunix/kodo @ a39961b478b0](https://github.com/rfunix/kodo/tree/a39961b478b0b7999ef19307e6844f2fc1f9c81a)
  - [forgeopslabs/aicore @ 75d94f2fe846](https://github.com/forgeopslabs/aicore/tree/75d94f2fe846be77ac09333d78612b67a870f64c)
  - [vow-lang/vow @ a9f4a90822bd](https://github.com/vow-lang/vow/tree/a9f4a90822bdb2d1cda266eb0ef91037b42e6d25)
  - [lhaig/intent @ c8933f0a461d](https://github.com/lhaig/intent/tree/c8933f0a461db854597328f609464dac695ef7d1)
  - [umbraaeternaa/loom @ edf99dfb88f1](https://github.com/umbraaeternaa/loom/tree/edf99dfb88f168174aa67ddb74ee510a1f3c9265)
  - [FriendMachine/jacquard-lang @ 07add54c1eb7](https://github.com/FriendMachine/jacquard-lang/tree/07add54c1eb7ad6a81a9c471009f12c427a6fc2c)
  - [Corvidae-Coding-Projects/Thermite @ 84d276e76ed0](https://github.com/Corvidae-Coding-Projects/Thermite/tree/84d276e76ed02509ea58812efc15861d58580a42)
  - [finiteloop/truss @ 281b9611f459](https://github.com/finiteloop/truss/tree/281b9611f459b8e43b5934046649de40edeff162)
  - [quod-lang/quodlang @ 2c19921bf98e](https://github.com/quod-lang/quodlang/tree/2c19921bf98eba7270bd1ebcf1ed7ebd227218f3)
  - [murolang/muro @ 23a34a67e2b3](https://github.com/murolang/muro/tree/23a34a67e2b3ea8a281201decc35e3eaf13b937e)
  - [jasisz/aver @ e5122da6ea32](https://github.com/jasisz/aver/tree/e5122da6ea329b94a8bba10f169e66b8aa600b19)
  - [wavect/semaprax @ b9da4c83f1d0](https://github.com/wavect/semaprax/tree/b9da4c83f1d0003609bc2b7a50e19ebd5d78b3e3)
  - [graydon/millipede @ 113ff3e3e09c](https://github.com/graydon/millipede/tree/113ff3e3e09cb0c638897a203c6fea35d13910f4)
  - Boruna and AILANG: primary README examined, exact revision not established in this capture; pin before comparing experimentally.
- Search was performed through available indexes; there are no direct complete subscription-index exports. In particular full ACM DL/IEEE Xplore/OpenAlex/Semantic Scholar/DBLP citation closure, independent dual screening, study-quality scoring and complete primary-text reading remain outstanding. The decision is a conservative **negative development gate**. For a future affirmative novelty claim, narrow the thesis and finish those steps. Newly found contrary leads stay visible rather than being dropped.

## Reproduction
Run the strings in QUERY-RESULTS.tsv using their listed routes, record the date and any filters/ranking, export all accessible results, deduplicate by DOI/arXiv ID/project plus revision, record exclusions explicitly, and compare the close-source results against the prior snapshot. Search indexes evolve; reruns are not expected to return identical rankings. No test or proof result is being reported.
