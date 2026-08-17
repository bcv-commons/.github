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

| Repo | What it is |
|---|---|
| **[bibles](https://github.com/bcv-commons/bibles)** | The discovery layer for Bible content (text today; audio, video, images over time), unifying what's published across several outside sources into one compact index — so a client doesn't have to reconcile each source itself. |
| **[bcv-query](https://github.com/bcv-commons/bcv-query)** | Bible study search that understands the original languages: retrieval-augmented Q&A over translations and study resources, plus an original-language engine (interlinear, concordance, morphology, semantic search). Anchors everything on the Hebrew/Greek lexeme and Strong's numbers so the rest — glosses, alignments, senses — derives from that one granular original. |
| **[lexeme-aligner](https://github.com/bcv-commons/lexeme-aligner)** | Word-level alignments between Bible translations and their Strong's-tagged Hebrew/Greek original, growing in language coverage over time. Published as open datasets on Hugging Face, derived from the same underlying alignment work. |
| **[strongs](https://github.com/bcv-commons/strongs)** | Given a Hebrew/Greek Strong's number, the actual words each language uses for it — multilingual, provenance-marked (manual / transfer / lexicon / LLM). Full dataset on Hugging Face; this repo holds samples. |
| **[interlinear](https://github.com/bcv-commons/interlinear)** | A web word-by-word Hebrew/Greek interlinear Bible reader with synced scrolling and tap-a-word gloss lookups — a web port of the [Global Bible Tools Study App](https://github.com/globalbibletools/study-app). |
| **[audio-sync](https://github.com/bcv-commons/audio-sync)** | A batch alignment worker that produces word-level timing for Bible audio, fusing speech transcription with forced alignment to the reference text, publishing the result for other tools to use. |
| **[bible-story-builder](https://github.com/bcv-commons/bible-story-builder)** | Curated Bible story templates — themed passage collections with images and per-language titles/descriptions, packaged for reading/listening apps. |
| **[vocab](https://github.com/bcv-commons/vocab)** | A spaced-repetition trainer for Biblical Hebrew, Aramaic & Greek vocabulary — a web reimplementation of [ch-jensen/Vocab](https://github.com/ch-jensen/Vocab), backed by BHSA data. |
| **[demo-client](https://github.com/bcv-commons/demo-client)** | A console app that reads bcv-query's live API schemas and lets you browse and try every endpoint directly — useful as a quick way to see what the services above can actually do. |

*(A couple of `-bak` repos exist as historical/reference snapshots and aren't part of the active set above.)*

## The common thread

Nearly every tool here does one of three things:

1. **Anchors on the original languages** — Hebrew/Greek lexemes and Strong's
   numbers as the stable key that ties together translations, glosses,
   morphology, and alignments across languages (`bcv-query`, `strongs`,
   `lexeme-aligner`, `interlinear`, `vocab`).
2. **Indexes or aligns content by BCV** — so that a chapter/verse reference
   is enough to locate the matching text, audio, or story passage across
   any source (`bibles`, `audio-sync`, `bible-story-builder`).
3. **Publishes what it produces** — as open datasets, open APIs, or open
   source, so the next tool (yours, or ours) doesn't have to redo the work.

## What's possible from here

Because everything keys off BCV, and because the underlying data and APIs
are meant to be reused rather than locked into one app, a few things fall
out almost for free:

- A Bible **reading or listening app** for a language with little or no
  existing tooling can pull audio, timing, interlinear glosses, and
  cross-references from these services rather than building each from
  scratch.
- A **translation-checking tool** can lean on `lexeme-aligner` and `strongs`
  to see how a Strong's-tagged original word has actually been rendered
  across many languages, with confidence and provenance attached.
- A **study or Q&A assistant** (chat, voice, or MCP-based) can be built
  directly on `bcv-query`'s retrieval and original-language endpoints
  instead of standing up its own search stack.
- New languages and translations **inherit the tooling automatically** —
  adding coverage is a data problem, not a rebuild-the-app problem, because
  every tool already scales along the same BCV axis.

The four web apps below show what this looks like in practice — each one
is a real, running starting point built on the repos above, not just a
concept.

## Live starting points

These are working web apps, each built on top of one or more repos in this
commons — a good way to see what "possible" actually looks like before
you decide what to build next.

### 📖 Bible story navigation — [bibel.wiki](https://bibel.wiki/)

A browsable, language- and region-aware way to navigate Bible stories and
translations, built on **[bible-story-builder](https://github.com/bcv-commons/bible-story-builder)**'s
curated story templates. Pick a language (autocomplete search across a
very large set of options) and a region, and read or listen your way
through story collections rather than a raw chapter list.
Source: [larsgson/bibel-wiki](https://github.com/larsgson/bibel-wiki)

### 🗣️ Language training — [duo.bibel.wiki](https://duo.bibel.wiki/)

A Duolingo-style language-learning app that also builds on
**[bible-story-builder](https://github.com/bcv-commons/bible-story-builder)** —
same underlying story/audio data, aimed at a different job: pick a
language you're learning and your mother-tongue language as reference,
then read verses side-by-side with synchronized audio and work through
exercises (listen & reveal, word ordering, fill-the-gap, sentence
building).
Source: [larsgson/duo-bibel-wiki](https://github.com/larsgson/duo-bibel-wiki)

### 🔀 Combined app — [demo.bibel.wiki](https://demo.bibel.wiki/)

An early merge of the two ideas above into one PWA: chapter-by-chapter
scripture reading with audio and a Hebrew/Greek parallel view, *plus* the
same story templates, *plus* search and Q&A on top — a preview of what
navigation and training look like once they share one app instead of two.
Source: [larsgson/demo-bibel-wiki](https://github.com/larsgson/demo-bibel-wiki)

### 🔤 Original-language reading — [interlinear](https://github.com/bcv-commons/interlinear)

The fourth starting point, and the odd one out in a good way: instead of
building on `bible-story-builder`, it's a direct demo of
**[bcv-query](https://github.com/bcv-commons/bcv-query)**'s original-language
side — a word-by-word Hebrew/Greek interlinear reader with synced
scrolling and tap-a-word gloss lookups. Worth a look if what you want to
build leans toward study tools rather than story navigation or
language-learning.

If you're exploring what to build next, start with
[`demo-client`](https://github.com/bcv-commons/demo-client) to see the live
APIs in action, look through the four apps above for a working example
closest to what you have in mind, or pick a repo from the table above and
read its own README — each one goes deeper into its specific piece.

## License / contributing

Licenses vary by repo and by dataset (see each repo's own `LICENSE`) — several
datasets are CC0 or CC-BY(-SA) and published openly on Hugging Face. Source
in each repo is generally open; check the repo's own README for specifics
before reusing.
