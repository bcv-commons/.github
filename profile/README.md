# bcv-commons

**A data commons for Bible tools — anchored on the oldest, most universal addressing scheme there is: Book, Chapter, and Verse.**

## Why "BCV"

Long before APIs, databases, or even printing presses, Bible readers needed a
way to point at a specific passage and have anyone else — in any language,
any translation, any century — know exactly what they meant. That's what the
Book–Chapter–Verse (BCV) system does, and it's had roughly 800 years to
prove itself:

- **Chapters** go back to Archbishop **Stephen Langton**, who devised the
  division scheme in the early 1200s that is still, essentially unchanged,
  the basis of every modern Bible's chapter numbers.
- **Verses** have two separate lineages. The Hebrew Bible was already
  subdivided by the **Masoretes** (from at least the 10th century CE)
  using *sof passuq* marks — the ancestor of Old Testament verse divisions.
  For the New Testament, Italian scholar **Santes Pagnino** made an early
  attempt (1528) that didn't catch on; the version that stuck came from
  French printer-scholar **Robert Estienne (Stephanus)**, who numbered the
  verses of his 1551 Greek New Testament — reportedly while riding on
  horseback between Paris and Lyon.
- **Putting it together:** the **1560 Geneva Bible** was the first English
  Bible to combine chapter *and* verse numbers into the single addressing
  system we now take for granted — "John 3:16" means the same thing to
  everyone, everywhere.

That's the whole insight behind this project: BCV is a **free, universal,
already-adopted key**. Over 700 languages have complete Bible translations
and 2,000+ have at least some Scripture translated — and nearly all of them
are indexed the same way, verse for verse. That gives us something rare in
any data commons: a join key that already spans thousands of
languages and translations, with centuries of shared convention behind it,
and no committee required to agree on it.

**References:**
- [Chapters and verses of the Bible — Wikipedia](https://en.wikipedia.org/wiki/Chapters_and_verses_of_the_Bible)
- [Why are Biblical Chapters and Verses Numbered? — Bible Odyssey](https://www.bibleodyssey.org/articles/why-are-bible-chapters-and-verses-numbered/)
- [When Was the Bible Divided Into Chapter and Verse? — St. Paul Center](https://stpaulcenter.com/posts/when-was-the-bible-divided-into-chapter-and-verse)
- [The Bible's Fascinating Journey: Why Chapters and Verses? — Christian History Institute](https://christianhistoryinstitute.org/blog/post/bible-journey-chapters-and-verses)

## What this commons is

**bcv-commons** is a growing set of small, focused, mostly-free tools and
datasets that all key off BCV — so that a feature built once (an
alignment, a search index, an audio sync) automatically scales to every
language and translation that shares the same addressing scheme. The bet is
that a well-designed piece of infrastructure here doesn't just serve one
language pair — it serves however many of the 2,000+ languages have the
underlying Bible text or audio available.

Everything is built to be shared: source is open, and where it makes sense
the underlying data is published openly too (several datasets are CC0 /
CC-BY / CC-BY-SA on Hugging Face) — the point of a *commons* is that other
people's tools and translation efforts can build on this work instead of
starting from scratch.

## What's in the library today

There are two "head" repos. **make-tanakh** *makes* new Bible text, drafting
directly from the Hebrew and Greek. **bibles** *gathers* the text and audio
that already exist. Most of the other repos feed one of these two or build on
them.

### Drafting new translations: the make-tanakh family

| Repo | What it is |
|---|---|
| **[make-tanakh](https://github.com/bcv-commons/make-tanakh)** | The toolkit and template for drafting new Bible translations chapter by chapter, **directly from the Hebrew and Greek**, with the BSB (or MSB) as the only assisting translation and existing translations in the language as style models. An onboarding wizard, Claude Code skills, per-chapter checks, alignments back to the original and a website builder. Drafts are CC0. |
| **[make-tanakh-work](https://github.com/larsgson/make-tanakh-work)** | A work copy of the template, where the real projects live: Danish, Bernese Swiss German, Jamaican Creole, Kuni and more. Data only: drafts, language stores, alignments, the website. Any team makes its own work copy the same way. |
| **[make-tanakh-grammar](https://github.com/bcv-commons/make-tanakh-grammar)** | The lab: a rules engine that measures how Hebrew and Greek grammar is rendered in a target language, the language analysis published on Hugging Face, and the place where new tools start. It matters most for languages the model has barely heard. Start with [learning to speak](https://github.com/bcv-commons/make-tanakh-grammar/blob/main/docs/learning-to-speak.md). |

### Existing Bibles, and what is built on them

| Repo | What it is |
|---|---|
| **[bibles](https://github.com/bcv-commons/bibles)** | The authoritative catalog of Bible editions: which exist, where their text and audio are, how they relate, and one shared way to read them (tokenizer and fingerprints, in Python and JavaScript). Collects from PKF, helloAO, openbible, eBible, CrossWire, Door43 and the Digital Bible Platform, and coordinates the projects that build on the editions. |
| **[demo-bibel-wiki](https://github.com/larsgson/demo-bibel-wiki)** | The app behind [demo.bibel.wiki](https://demo.bibel.wiki/): reading, listening and Bible stories for thousands of languages, built on bibles, bcv-query, lexeme-aligner, audio-sync and video-sync. |
| **[audio-sync](https://github.com/bcv-commons/audio-sync)** | A batch worker that produces word-level timing for Bible and Open Bible Stories audio (Whisper transcription fused with MMS forced alignment), published to `cdn.bibel.wiki/align/`. |
| **[video-sync](https://github.com/bcv-commons/video-sync)** | Timing for Open Bible Stories videos, for the languages where OBS exists only as video, published to `cdn.bibel.wiki/obs-video/`. |
| **[lexeme-aligner](https://github.com/bcv-commons/lexeme-aligner)** | Word-level alignments between Bible translations and their Strong's-tagged Hebrew/Greek original, growing in language coverage over time, plus datasets mined from the same work (senses, stopwords, morphology). All open on Hugging Face; it can also align your own draft. |
| **[bcv-query](https://github.com/bcv-commons/bcv-query)** | Bible study search that understands the original languages: retrieval-augmented Q&A over translations and study resources (bcv-RAG), and an original-language engine (shoresh: interlinear, concordance, morphology, Septuagint bridge, clause search). |
| **[spine-releases](https://github.com/bcv-commons/spine-releases)** | bcv-query's original-language databases (SQLite, zstd), one immutable release per build with checksums, so other repos can pin the exact data they were built on. |

### Also in the commons

| Repo | What it is |
|---|---|
| **[strongs](https://github.com/bcv-commons/strongs)** | Given a Hebrew/Greek Strong's number, the words each language uses for it, provenance-marked. Full dataset on Hugging Face; this repo holds samples. |
| **[interlinear](https://github.com/bcv-commons/interlinear)** | A word-by-word Hebrew/Greek interlinear reader with tap-a-word gloss lookups, a web port of the [Global Bible Tools Study App](https://github.com/globalbibletools/study-app). |
| **[vocab](https://github.com/bcv-commons/vocab)** | A spaced-repetition trainer for Biblical Hebrew, Aramaic and Greek vocabulary, a web reimplementation of [ch-jensen/Vocab](https://github.com/ch-jensen/Vocab). |
| **[demo-client](https://github.com/bcv-commons/demo-client)** | A console app that reads bcv-query's live API schemas and lets you try every endpoint. |
| **[bible-story-builder](https://github.com/bcv-commons/bible-story-builder)** | Curated Bible story templates (OBS, John, TGS, DBS). The templates now live in demo-bibel-wiki. |
| **[veritas-chat](https://github.com/bcv-commons/veritas-chat)** | An example chat app for people with hard questions about Christianity, built on the Gamaliel API. |

## The common thread

Nearly every tool here does one of three things:

1. **Anchors on the original languages**: Hebrew/Greek lexemes and Strong's
   numbers as the stable key that ties together drafts, translations, glosses,
   morphology and alignments across languages (`make-tanakh`, `bcv-query`,
   `lexeme-aligner`, `strongs`, `interlinear`, `vocab`).
2. **Indexes or aligns content by BCV**: so that a chapter/verse reference is
   enough to locate the matching text, audio, video or story passage across
   any source (`bibles`, `audio-sync`, `video-sync`).
3. **Publishes what it produces**: as open datasets, open APIs, versioned
   releases or open source, so the next tool (yours, or ours) doesn't have to
   redo the work (`spine-releases`, the Hugging Face datasets, CC0 drafts).

## What's possible from here

Because everything keys off BCV, and because the underlying data and APIs
are meant to be reused rather than locked into one app, a few things fall
out almost for free:

- A team with a New Testament and no Old Testament can **draft the rest of
  the Bible** from the Hebrew with make-tanakh, using its own NT as the
  model of how the language speaks.
- A Bible **reading or listening app** for a language with little or no
  existing tooling can pull text, audio, timing, interlinear glosses and
  cross-references from these services rather than building each from
  scratch.
- A **translation-checking tool** can lean on `lexeme-aligner` and `strongs`
  to see how a Strong's-tagged original word has actually been rendered
  across many languages, with confidence and provenance attached.
- A **study or Q&A assistant** (chat, voice, or MCP-based) can be built
  directly on `bcv-query`'s retrieval and original-language endpoints
  instead of standing up its own search stack.
- New languages and translations **inherit the tooling automatically**:
  adding coverage is a data problem, not a rebuild-the-app problem, because
  every tool already scales along the same BCV axis.

## Live starting points

### 📖 Read, listen and explore: [demo.bibel.wiki](https://demo.bibel.wiki/)

The main demo of the commons: a reader for every language with text from any
source, audio with verse-synced highlighting, Bible stories with pictures,
audio and video, a Hebrew/Greek parallel view with word alignment, regional
landing pages, and search and Q&A on top. It reads bibles' catalogs and uses
bcv-query, lexeme-aligner, audio-sync and video-sync. It is early days, and
it will show more of the commons as the repos above mature.
Source: [larsgson/demo-bibel-wiki](https://github.com/larsgson/demo-bibel-wiki)

### ✍️ Draft a new translation: [make-tanakh](https://github.com/bcv-commons/make-tanakh)

Clone the template, run `python3 scripts/onboard.py`, and the wizard sets up a
language project step by step. Two small demo projects (Danish and Jamaican
Creole) show a project after some work.

### Earlier apps

[bibel.wiki](https://bibel.wiki/) (story navigation,
[source](https://github.com/larsgson/bibel-wiki)) and
[duo.bibel.wiki](https://duo.bibel.wiki/) (Duolingo-style language training,
[source](https://github.com/larsgson/duo-bibel-wiki)) are still live; much of
what they do now lives in demo.bibel.wiki.

If you're exploring what to build next, start with demo.bibel.wiki to see
the data in action, or with [`demo-client`](https://github.com/bcv-commons/demo-client)
to try the APIs directly. Then pick a repo above and read its own README;
each one goes deeper into its own piece.

## License / contributing

Licenses vary by repo and by dataset (see each repo's own `LICENSE`). Several
datasets are CC0 or CC-BY(-SA) and published openly on Hugging Face, and
make-tanakh's drafts are CC0. Source in each repo is generally open; check
the repo's own README for specifics before reusing.
