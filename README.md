# RSS News Aggregator

A command-line RSS news aggregator and search engine written in C. Downloads a list of RSS feeds over HTTP, parses the articles out of each feed, builds a searchable word-to-article index (skipping common stop words), and lets you interactively query which articles mention a given word.

![Language](https://img.shields.io/badge/language-C-blue)
![Platform](https://img.shields.io/badge/platform-Linux%20%7C%20Solaris-lightgrey)

## Overview

Given a text file listing RSS feed URLs, the program:

1. **Downloads each feed** over HTTP using `libcurl`, via the `url`/`urlconnection` networking layer.
2. **Parses the RSS/XML** to pull out each article's title, description, and link, using a lightweight custom tokenizer (`streamtokenizer`) rather than a full XML parser, and strips HTML escape sequences (`&amp;`, `&quot;`, etc.) from the text via `html-utils`.
3. **Tokenizes each article's text into words**, filtering out a configurable list of stop words (common words like "the", "and", "is" that aren't useful for search).
4. **Builds an inverted index**: a `hashset` mapping each significant word to the set of articles in which it appears, so that looking up all articles containing a word is fast regardless of how many articles have been indexed.
5. **Runs an interactive query loop**, prompting for a word and printing the matching articles (title + URL), ranked by how many times the word appears in each.

The `vector` and `hashset` generic data structures that back all of this are provided as a prebuilt static library (`linux/librssnews.a`) rather than as source in this repo — see [Design Notes](#design-notes) below.

## Getting Started

### Prerequisites

A Linux (32-bit-compatible) environment with:

```sh
dpkg --add-architecture i386
apt update
apt install gcc make
apt install libcurl4-openssl-dev:i386
apt install libnsl-dev:i386
apt install gcc-multilib
```

`git` is also needed, since `make data` fetches the sample feed data.

### Build & Run

```sh
make
./rss-news-search
```

The first build automatically fetches the sample data (a `welcome.txt` banner and a `test.txt` list of feed URLs) via the `data` target. Pass a different feed list file as an argument to index a different set of feeds:

```sh
./rss-news-search path/to/your-feeds.txt
```

### Checking for memory issues

```sh
./assn-4-checker-64 ./rss-news-search
./assn-4-checker-64 ./rss-news-search -m   # check for memory leaks
```

(Use `assn-4-checker-32` on a 32-bit-only system.)

### Re-fetching the sample data

```sh
rm -rf data/
make data
```

### Project Structure

```
├── Makefile
├── rss-news-search.c              # Main application: feed download, indexing, query loop
├── html-utils.h                   # HTML escape-sequence removal
├── streamtokenizer.h              # Lightweight tokenizer used to walk feed XML/text
├── url.h / urlconnection.h        # URL parsing and HTTP connection handling (via libcurl)
├── vector.h / hashset.h           # Generic dynamic array / hash table interfaces (implementation in linux/librssnews.a)
├── bool.h                         # bool/true/false macros for older C compilers
├── linux/librssnews.a             # Prebuilt static library providing vector/hashset/tokenizer/url implementations
├── rss-news-search-linux          # Prebuilt reference binary (Linux)
├── rss-news-search-solaris        # Prebuilt reference binary (Solaris/SPARC)
├── assn-4-checker-32/64           # Prebuilt memory-checking tools (leak/invalid-access detection)
└── data/                          # Sample welcome banner + feed list (fetched via `make data`, not tracked in git)
```

## Design Notes

- This project builds directly against a **prebuilt static library** (`linux/librssnews.a`) for `vector`, `hashset`, `streamtokenizer`, `url`, and `urlconnection` — only their headers are included here, and `rss-news-search.c` is the only `.c` file in the repo. If you have your own from-scratch implementations of `vector`/`hashset`/etc. (see the companion [vector-hashset-lib](../vector-hashset-lib) project), you can swap them in by replacing the library and relinking.
- The word-to-article index is a `hashset` of word entries, where each entry itself owns a `vector` of pointers to the articles containing that word — a classic inverted-index structure.
- A useful case-insensitive string hash function (originally adapted from Eric Roberts' *The Art and Science of C*, using the "linear congruence" method described in Kernighan & Ritchie) is available for hashing C strings when building custom `hashset`s of strings or string-keyed structs:

  ```c
  static const signed long kHashMultiplier = -1664117991L;
  static int StringHash(const char *s, int numBuckets)
  {
    int i;
    unsigned long hashcode = 0;

    for (i = 0; i < strlen(s); i++)
      hashcode = hashcode * kHashMultiplier + tolower(s[i]);

    return hashcode % numBuckets;
  }
  ```

## Known Limitations

- The optional `efence` Makefile target (for Electric Fence memory debugging) links against a hardcoded library path (`/usr/class/cs107/lib`) that won't exist outside its original environment. The default `make` target doesn't use it, so this only matters if you specifically run `make efence`.
