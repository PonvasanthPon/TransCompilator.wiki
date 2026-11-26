# 4.2 Goldmine Harvesters and Provenance

> Source: https://deepwiki.com/PonvasanthPon/TransCompilator/4-2-goldmine-harvesters-and-provenance

# Goldmine Harvesters and Provenance

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [LICENSE](https://github.com/PonvasanthPon/TransCompilator/blob/main/LICENSE)
- [crates/tc-codegen-x86/Cargo.toml](https://github.com/PonvasanthPon/TransCompilator/blob/main/crates/tc-codegen-x86/Cargo.toml)
- [crates/tc-ir/Cargo.toml](https://github.com/PonvasanthPon/TransCompilator/blob/main/crates/tc-ir/Cargo.toml)
- [crates/tc-lexicon/Cargo.toml](https://github.com/PonvasanthPon/TransCompilator/blob/main/crates/tc-lexicon/Cargo.toml)
- [crates/tc-lexicon/src/generated/wordnet_concepts.rs](https://github.com/PonvasanthPon/TransCompilator/blob/main/crates/tc-lexicon/src/generated/wordnet_concepts.rs)
- [crates/tc-lexicon/src/lib.rs](https://github.com/PonvasanthPon/TransCompilator/blob/main/crates/tc-lexicon/src/lib.rs)
- [crates/tc-lexicon/tests/doc_consistency.rs](https://github.com/PonvasanthPon/TransCompilator/blob/main/crates/tc-lexicon/tests/doc_consistency.rs)
- [goldmines/PROVENANCE.md](https://github.com/PonvasanthPon/TransCompilator/blob/main/goldmines/PROVENANCE.md)
- [goldmines/tools/harvest_verbnet_r1.py](https://github.com/PonvasanthPon/TransCompilator/blob/main/goldmines/tools/harvest_verbnet_r1.py)
- [goldmines/tools/harvest_wordnet_r1.py](https://github.com/PonvasanthPon/TransCompilator/blob/main/goldmines/tools/harvest_wordnet_r1.py)

</details>



## Purpose and Scope

This page documents the offline lexical harvesting infrastructure used by `tc_r1` to populate the `tc-lexicon` crate with deterministic, zero-ML linguistic evidence [crates/tc-lexicon/src/lib.rs:1-4](). The compiler maintains strict zero-network and zero-ML invariants; therefore, raw upstream natural language corpora—specifically Open English WordNet 2025 and CU Boulder VerbNet 3.4—are never bundled or read at runtime [goldmines/PROVENANCE.md:3-6](). Instead, read-only Python scripts (`harvest_wordnet_r1.py` and `harvest_verbnet_r1.py`) process the upstream releases offline and emit sorted, provenance-carrying static Rust tables (`WORDNET_ENTRIES` and `VERBNET_FRAMES`) directly into `crates/tc-lexicon/src/generated/` [goldmines/PROVENANCE.md:3-6](), [crates/tc-lexicon/src/lib.rs:13-15](), [goldmines/tools/harvest_wordnet_r1.py:1-10]().

---

## 1. Open English WordNet 2025 Harvester and BFS Engine

The WordNet harvesting pipeline is implemented in `goldmines/tools/harvest_wordnet_r1.py` [goldmines/tools/harvest_wordnet_r1.py:1-10](). It parses the Open English WordNet 2025 WN-LMF XML release (`english-wordnet-2025.xml.gz`) read-only [goldmines/PROVENANCE.md:10-16](). 

The traversal mechanism begins with a compact set of exact concept anchor synsets (`ANCHORS` and `DIRECT_ANCHORS`) mapped to computational `SemanticConcept` variants (such as `SemanticConcept::Add`, `SemanticConcept::Assign`, `SemanticConcept::Transfer`) [goldmines/tools/harvest_wordnet_r1.py:28-91](). It executes a multi-source Breadth-First Search (BFS) over inverse-hypernym (hyponym) edges up to a maximum depth of 3 [goldmines/PROVENANCE.md:66-67]().

To prevent generic narrative, motion, or ambiguous lexical material from polluting computational semantics, the harvester evaluates an explicit exclusion list (`EXCLUDED_LEMMAS`) [goldmines/tools/harvest_wordnet_r1.py:98-111](). Excluded roots include physical actions (`walk`, `eat`, `drink`, `sleep`), emotional terms (`love`, `laugh`, `smile`), weather events (`rain`), and ambiguous light/measure verbs or adverbs (`be`, `have`, `do`, `go`, `come`, `get`, `run`, `very`, `last`, `plus`, `times`, `minus`, `equals`, `exists`, `series`, `bus`, `gas`, `class`, `diminish`, `lessen`, `fall`) [goldmines/tools/harvest_wordnet_r1.py:98-111]().

```mermaid
graph TD
    subgraph "Natural Language Corpus Space"
      WN["english-wordnet-2025.xml.gz"]
      XML["WN-LMF XML Synsets"]
    end

    subgraph "Harvester Script Space"
      PY["goldmines/tools/harvest_wordnet_r1.py"]
      ANCHORS["ANCHORS & DIRECT_ANCHORS"]
      BFS["Multi-Source BFS (Depth <= 3)"]
      FILTER["EXCLUDED_LEMMAS Filter"]
    end

    subgraph "Code Entity Space"
      GEN["crates/tc-lexicon/src/generated/wordnet_concepts.rs"]
      TABLE["pub static WORDNET_ENTRIES: &[WordNetEntry]"]
      STRUCT["tc_lexicon::WordNetEntry"]
    end

    WN --> XML
    XML --> PY
    PY --> ANCHORS
    ANCHORS --> BFS
    BFS --> FILTER
    FILTER --> GEN
    GEN --> TABLE
    TABLE --> STRUCT
```

*Sources: [goldmines/PROVENANCE.md:8-19](), [goldmines/tools/harvest_wordnet_r1.py:1-111](), [crates/tc-lexicon/src/generated/wordnet_concepts.rs:1-15]*

---

## 2. CU Boulder VerbNet 3.4 Harvester

The VerbNet harvesting pipeline is implemented in `goldmines/tools/harvest_verbnet_r1.py` [goldmines/tools/harvest_verbnet_r1.py:1-8]() and processes 329 XML class files from CU Boulder VerbNet 3.4 (`verbnet3.4/`) [goldmines/PROVENANCE.md:83-88](). 

The script scans class and subclass inheritance hierarchies, member group/function-mapping metadata (`grouping`/`fn_mapping`), syntax prepositions, thematic roles, and semantic `<PRED>` values [goldmines/tools/harvest_verbnet_r1.py:101-169](). These are mapped to closed `VerbPredicate` variants (`VerbPredicate::TransferAdd`, `VerbPredicate::Assign`, `VerbPredicate::Create`, `VerbPredicate::Destroy`, `VerbPredicate::Emit`, etc.) [goldmines/tools/harvest_verbnet_r1.py:21-32](), [crates/tc-lexicon/src/lib.rs:100-121]().

Preposition bindings are mapped to thematic roles (`PrepRole`) via `role_for()` [goldmines/tools/harvest_verbnet_r1.py:172-195]():
- `from`, `out_of`, `off` $\to$ `PrepRole::Source` [goldmines/PROVENANCE.md:96](), [goldmines/tools/harvest_verbnet_r1.py:174-175]()
- `to`, `into`, `in`, `onto` $\to$ `PrepRole::Destination` [goldmines/PROVENANCE.md:96](), [goldmines/tools/harvest_verbnet_r1.py:176-182]()
- `by` $\to$ `PrepRole::Extent` [goldmines/PROVENANCE.md:97](), [goldmines/tools/harvest_verbnet_r1.py:184-185]()
- `with`, `using` $\to$ `PrepRole::Instrument` [goldmines/PROVENANCE.md:97](), [goldmines/tools/harvest_verbnet_r1.py:186-187]()
- `of`, `about` $\to$ `PrepRole::Theme` [goldmines/PROVENANCE.md:97](), [goldmines/tools/harvest_verbnet_r1.py:188-189]()
- `for` $\to$ `PrepRole::Recipient` [goldmines/PROVENANCE.md:98](), [goldmines/tools/harvest_verbnet_r1.py:190-191]()
- `at`, `on`, `inside` $\to$ `PrepRole::Location` [goldmines/PROVENANCE.md:98](), [goldmines/tools/harvest_verbnet_r1.py:192-193]()

```mermaid
graph TD
    subgraph "Natural Language Corpus Space"
      VN_DIR["verbnet3.4/ (329 XML Classes)"]
      XML_CLS["VerbNet Class XML Elements"]
    end

    subgraph "Harvester Script Space"
      PY_VN["goldmines/tools/harvest_verbnet_r1.py"]
      PRED_FN["predicate_for()"]
      ROLE_FN["role_for()"]
    end

    subgraph "Code Entity Space"
      GEN_VN["crates/tc-lexicon/src/generated/verbnet_frames.rs"]
      TABLE_VN["pub static VERBNET_FRAMES: &[VerbNetFrame]"]
      STRUCT_VN["tc_lexicon::VerbNetFrame"]
    end

    VN_DIR --> XML_CLS
    XML_CLS --> PY_VN
    PY_VN --> PRED_FN
    PY_VN --> ROLE_FN
    PRED_FN --> GEN_VN
    ROLE_FN --> GEN_VN
    GEN_VN --> TABLE_VN
    TABLE_VN --> STRUCT_VN
```

*Sources: [goldmines/PROVENANCE.md:83-98](), [goldmines/tools/harvest_verbnet_r1.py:1-195](), [crates/tc-lexicon/src/lib.rs:123-140]*

---

## 3. Data Curation, Filtering, and Morphology Validation

Beyond open-class semantic harvesting, the lexicon subsystem manages closed-class tokens, irregular morphology, and derived lexical aliases [goldmines/PROVENANCE.md:100-113]().

### Closed-Class and Irregular Tables
- **Closed-Class Functions:** `crates/tc-lexicon/src/closed_class.rs` defines a hand-audited table of **279** English function words (`CLOSED_CLASS`) representing prepositions, conjunctions, determiners, auxiliaries, pronouns, negations, discourse fillers, and control anchors [goldmines/PROVENANCE.md:105-107](), [crates/tc-lexicon/src/lib.rs:6](), [crates/tc-lexicon/src/lib.rs:12]().
- **Irregular Morphology:** `goldmines/tools/harvest_wordnet_r1.py` contains an explicit `IRREGULAR` mapping of **103** standard irregular English verb and adjective forms (such as `went` $\to$ `go`, `better` $\to$ `good`) [goldmines/PROVENANCE.md:107-109](), [goldmines/tools/harvest_wordnet_r1.py:116-152]().

### Harvest-Time Data Curation
Certain operational verbs (such as `increment`, `decrement`, and `duplicate`) lack direct verb lemma representations in Open English WordNet 2025 (which may only carry noun entries for them) [goldmines/PROVENANCE.md:76-79](). The harvester applies explicit `DERIVED_ALIASES` to attach exact increase/decrease synset provenance to these imperative aliases [goldmines/tools/harvest_wordnet_r1.py:55-59](), [goldmines/PROVENANCE.md:76-79](). This curation ensures that computational operations map correctly to verifiable lexical entries without relying on runtime guesswork or heuristic string mutation [goldmines/PROVENANCE.md:76-79]().

*Sources: [goldmines/PROVENANCE.md:100-113](), [goldmines/tools/harvest_wordnet_r1.py:55-59](), [goldmines/tools/harvest_wordnet_r1.py:116-152](), [crates/tc-lexicon/src/lib.rs:6-16]*

---

## 4. Provenance Tracking, Audit Tests, and Reproducibility

The integrity of the generated lexicon tables is audited by documentation records and automated consistency tests [goldmines/PROVENANCE.md:1-122](), [crates/tc-lexicon/tests/doc_consistency.rs:1-72]().

### Provenance Audit Metadata
`goldmines/PROVENANCE.md` records the exact read-only sources, release tags, upstream URLs, and cryptographic hashes [goldmines/PROVENANCE.md:1-122](). For instance, Open English WordNet 2025 is pinned to release tag `2025-edition` with SHA-256 hash `9ca6d1dcb75f822fdd66617f7d9da48142ace38dd544d6ad5e2feca1674ad3fe`, covering 135,969 lexical entries, 107,519 synsets, 43 exact anchor synsets, and **777** emitted `WordNetEntry` rows [goldmines/PROVENANCE.md:8-19](). VerbNet 3.4 is pinned to commit `ae8e9cfdc2c0d3414b748763612f1a0a34194cc1`, yielding **10,845** deduplicated `VerbNetFrame` rows [goldmines/PROVENANCE.md:83-90]().

### Automated Consistency Testing
To guarantee that documentation never diverges from the compiled Rust library, `crates/tc-lexicon/tests/doc_consistency.rs` inspects `README.md`, `goldmines/PROVENANCE.md`, and the runtime `WORDNET_ENTRIES` slice length [crates/tc-lexicon/tests/doc_consistency.rs:28-49](). The test function `readme_lexicon_counts_match_generated_tables()` asserts exact equality between documented row counts and `WORDNET_ENTRIES.len()`, as well as validating anchor counts [crates/tc-lexicon/tests/doc_consistency.rs:28-49]().

### Regeneration Command
To reproduce or update the generated lexicon tables locally from upstream corpora, developers execute the deterministic harvest scripts [goldmines/PROVENANCE.md:114-122]():
```bash
python3 goldmines/tools/harvest_wordnet_r1.py --data-dir <wordnet-release-dir>
python3 goldmines/tools/harvest_verbnet_r1.py --data-dir <verbnet-repo-dir>
```
Both scripts write exclusively into `crates/tc-lexicon/src/generated/`, sort their output deterministically, and never modify the source corpus directories [goldmines/PROVENANCE.md:121-122]().

*Sources: [goldmines/PROVENANCE.md:1-122](), [crates/tc-lexicon/tests/doc_consistency.rs:1-73]*

---
