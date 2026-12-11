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
  using *sof passuq* marks — the ancestor of the Tanakh's verse divisions.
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

There are two "head" repos. **bibles** *gathers* the Bible text and audio
that already exist. **make-tanakh** *makes* new Bible text, drafting directly
from the Hebrew and Greek. Most of the other repos feed one of these two or
build on them.

### Existing Bibles, and what is built on them

Thousands of Bible translations already exist. This group makes them usable
together. It has two sides. **bibles** knows the translations: which Bibles
exist and where to get them. **geza** knows the original text they were all
translated from, in Hebrew, Aramaic and Greek, word by word. **anaf** connects
the two: for each verse, it links the words of a translation to the original
words they render (a *word alignment*). **lashon** keeps what those links
teach about how each language works.

Once every translation is linked to the same original words, work done once
serves all of them. A study note (**gilyon**), an audio timing or a search
does not have to be redone for each Bible.

The Hebrew names follow a tree: *geza* is the trunk, *shoresh* the root,
*anaf* a branch and *alim* the leaves. The first five rows are the data; the
rows after them are an app and helpers that build on it.

| Repo | What it is |
|---|---|
| **[bibles](https://github.com/bcv-commons/bibles)** | The catalog of Bible editions: which Bibles exist in which language, where their text and audio can be fetched, and under which licence. It compares editions by their actual text, so the same Bible from two sources is not listed twice. It also sets one shared way to read an edition and maps between verse numberings, so every project means the same word and the same verse. Sources: PKF, helloAO, openbible, eBible, CrossWire, Door43, the Digital Bible Society and the Digital Bible Platform. |
| **[lashon](https://github.com/bcv-commons/lashon)** | *Tongue.* Learns how a language works from texts that exist in translation, and keeps the result as a **language kit**, one per language: how its words are built from parts, grammar rules, lists of its small grammatical words. Every item says how well it was tested and where it came from. Any text that exists in two languages can feed a kit, not only the Bible. New in December 2026 and still being set up. |
| **[geza](https://github.com/bcv-commons/geza)** | *Trunk.* The Bible's original text (Hebrew, Aramaic and Greek), word by word, as open data: the parts of each word, its meaning in context, the clauses, who is speaking, and how the Hebrew and the Greek correspond. On top of the data run two services: **shoresh** (*root*), for looking up the original words behind any verse (interlinear, concordance, word study), and **alim** (*leaves*), search and Q&A over translations and study resources, which is not running publicly at the moment. Formerly bcv-query. |
| **[anaf](https://github.com/bcv-commons/anaf)** | *Branch.* Word alignments: for each verse, which words of a translation render which Hebrew or Greek word. Made by software for 2,375 Bibles in 1,808 languages, and each link says how sure it is. From the links come further datasets, such as every way a language renders a given Hebrew or Greek word. All of it is open data on Hugging Face, and you can align a text of your own on your own machine. Formerly lexeme-aligner. |
| **[gilyon](https://github.com/bcv-commons/gilyon)** | *Margin.* [Gilyon](https://gilyon.org) is an open format for notes on the Bible: study notes, translation notes, cross references, people and places. A note is attached to the Hebrew or Greek words it is about, not to one translation, so it is written once and can be shown in any Bible that has a word alignment. A working draft, with five collections of notes on the book of Joshua published so far. |
| **[bibel-wiki](https://github.com/bcv-commons/bibel-wiki)** | The app behind [bibel.wiki](https://bibel.wiki/): read and listen to the Bible and to Bible stories in thousands of languages. It can show the Hebrew or Greek beside a translation with the matching words linked, and notes inside the text. Built on bibles, anaf, geza, Gilyon, audio-sync and video-sync. |
| **[audio-sync](https://github.com/bcv-commons/audio-sync)** | A batch worker that produces word-level timing for Bible and Open Bible Stories audio (Whisper transcription fused with MMS forced alignment), published to `cdn.bibel.wiki/align/`. |
| **[video-sync](https://github.com/bcv-commons/video-sync)** | Timing for Open Bible Stories videos, for the languages where OBS exists only as video, published to `cdn.bibel.wiki/obs-video/`. |
| **[spine-releases](https://github.com/bcv-commons/spine-releases)** | geza's original-language databases (SQLite, zstd), one immutable release per build with checksums, so other repos can pin the exact data they were built on. |

### Drafting new translations: the make-tanakh family

Many languages have a New Testament and no Old Testament (the Tanakh). This
family writes a first draft of the missing books, translated from the Hebrew
with the help of a language model, for the language's own translators to
review and correct. The team's existing translation is the model of how the
language speaks. The drafts are free to use (CC0), and they are published as
drafts, not as finished Bibles.

| Repo | What it is |
|---|---|
| **[make-tanakh](https://github.com/bcv-commons/make-tanakh)** | The toolkit and template for drafting new Bible translations chapter by chapter, **directly from the Hebrew and Greek**, with the BSB (or MSB) as the only assisting translation and existing translations in the language as style models. An onboarding wizard, Claude Code skills, per-chapter checks, alignments back to the original and a website builder. Drafts are CC0. |
| **[make-tanakh-work](https://github.com/larsgson/make-tanakh-work)** | A work copy of the template, where the real projects live: Danish, Bernese Swiss German, Jamaican Creole, Kuni and more. Data only: drafts, language stores, alignments, the website. Any team makes its own work copy the same way. |
| **[make-tanakh-grammar](https://github.com/bcv-commons/make-tanakh-grammar)** | Drafts Tanakh chapters from the Hebrew in a translation team's own wording, for a language with a team translation to learn from (usually a New Testament): takes the language to "ready to draft", drafts any chapter, makes alternative drafts beside the main one, and packs them for reviewers. |
| **[make-tanakh-review](https://github.com/bcv-commons/make-tanakh-review)** | Clause-by-clause editing of drafted chapters, for anybody: a save is a proposal, reviewers merge it into the working text, and the language team approves chapters. All text is CC0. Runs as a local test so far. |

### Also in the commons

Smaller apps and libraries that show what can be built on the data above:
Bible songs, study tools and story collections.

| Repo | What it is |
|---|---|
| **[studio-bibel-wiki](https://github.com/bcv-commons/studio-bibel-wiki)** | [studio.bibel.wiki](https://studio.bibel.wiki/): make songs from the Bible in your language. Pick a language, a Bible and a chapter, and the studio writes the lyrics (the Bible text itself, word for word) and style notes, ready to copy into the AI music service Suno. The finished songs are for [music.bibel.wiki](https://music.bibel.wiki/). |
| **[bible-song-builder](https://github.com/bcv-commons/bible-song-builder)** | The library behind the studio. Where the lines break, who sings them and the mood of each part are decided once, from the Hebrew and Greek. Through the word alignments the same decisions then fit any Bible in any language. |
| **[strongs](https://github.com/bcv-commons/strongs)** | Given a Hebrew/Greek Strong's number, the words each language uses for it, provenance-marked. Full dataset on Hugging Face; this repo holds samples. |
| **[interlinear](https://github.com/bcv-commons/interlinear)** | A word-by-word Hebrew/Greek interlinear reader with tap-a-word gloss lookups, a web port of the [Global Bible Tools Study App](https://github.com/globalbibletools/study-app). |
| **[vocab](https://github.com/bcv-commons/vocab)** | A spaced-repetition trainer for Biblical Hebrew, Aramaic and Greek vocabulary, a web reimplementation of [ch-jensen/Vocab](https://github.com/ch-jensen/Vocab). |
| **[demo-client](https://github.com/bcv-commons/demo-client)** | A console app that reads geza's live API schemas and lets you try every endpoint. |
| **[bible-story-builder](https://github.com/bcv-commons/bible-story-builder)** | Curated Bible story templates (OBS, John, TGS, DBS). The templates now live in bibel-wiki. |
| **[veritas-chat](https://github.com/bcv-commons/veritas-chat)** | An example chat app for people with hard questions about Christianity, built on the Gamaliel API. |

## The common thread

Nearly every tool here does one of three things:

1. **Anchors on the original languages**: Hebrew/Greek lexemes and Strong's
   numbers as the stable key that ties together drafts, translations, glosses,
   morphology, alignments and annotations across languages (`lashon`, `geza`,
   `anaf`, `gilyon`, `make-tanakh`, `bible-song-builder`, `strongs`,
   `interlinear`, `vocab`).
2. **Indexes or aligns content by BCV**: so that a chapter/verse reference is
   enough to locate the matching text, audio, video or story passage across
   any source (`bibles`, `audio-sync`, `video-sync`).
3. **Publishes what it produces**: as open datasets, open APIs, open formats,
   versioned releases or open source, so the next tool (yours, or ours)
   doesn't have to redo the work (`spine-releases`, the Hugging Face datasets,
   Gilyon, CC0 drafts).

## What's possible from here

Because everything keys off BCV, and because the underlying data and APIs
are meant to be reused rather than locked into one app, a few things fall
out almost for free:

- A team with a New Testament and no Tanakh can **draft the rest of
  the Bible** from the Hebrew with make-tanakh, using its own NT as the
  model of how the language speaks.
- A Bible **reading or listening app** for a language with little or no
  existing tooling can pull text, audio, timing, interlinear glosses and
  cross-references from these services rather than building each from
  scratch.
- A **translation-checking tool** can lean on `anaf` and `strongs`
  to see how a Strong's-tagged original word has actually been rendered
  across many languages, with confidence and provenance attached.
- **Study notes written once** in Gilyon can be shown in every translation
  that has a word alignment, in any language.
- A **study or Q&A assistant** (chat, voice, or MCP-based) can be built
  on `geza`'s original-language endpoints instead of standing up its own
  search stack.
- New languages and translations **inherit the tooling automatically**:
  adding coverage is a data problem, not a rebuild-the-app problem, because
  every tool already scales along the same BCV axis.

## Live starting points

### 📖 Read, listen and explore: [bibel.wiki](https://bibel.wiki/)

The main app of the commons: a reader for every language with text from any
source, audio with verse-synced highlighting, Bible stories with pictures,
audio and video, a Hebrew/Greek parallel view with word alignment, Gilyon
notes inside the text, the Tanakh drafts, and regional landing pages. It
reads bibles' catalogs and uses anaf, geza, Gilyon, audio-sync and
video-sync. It is early days, and it
will show more of the commons as the repos above mature.
Source: [bcv-commons/bibel-wiki](https://github.com/bcv-commons/bibel-wiki)

### ✍️ Draft a new translation: [make-tanakh](https://github.com/bcv-commons/make-tanakh)

Clone the template, run `python3 scripts/onboard.py`, and the wizard sets up a
language project step by step. Two small demo projects (Danish and Jamaican
Creole) show a project after some work.

### Earlier apps

[demo.bibel.wiki](https://demo.bibel.wiki/) (the app bibel.wiki was rebuilt
from, [source](https://github.com/larsgson/demo-bibel-wiki)) and
[duo.bibel.wiki](https://duo.bibel.wiki/) (Duolingo-style language training,
[source](https://github.com/larsgson/duo-bibel-wiki)) are still live; much of
what they do now lives in bibel.wiki.

If you're exploring what to build next, start with bibel.wiki to see
the data in action, or with [`demo-client`](https://github.com/bcv-commons/demo-client)
to try the APIs directly. Then pick a repo above and read its own README;
each one goes deeper into its own piece.

## License / contributing

Licenses vary by repo and by dataset (see each repo's own `LICENSE`). Several
datasets are CC0 or CC-BY(-SA) and published openly on Hugging Face, and
make-tanakh's drafts are CC0. Source in each repo is generally open; check
the repo's own README for specifics before reusing.
