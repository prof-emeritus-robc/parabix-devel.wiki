# Parabix

**Parabix** is a framework for high-performance streaming text processing. It turns
text into *parallel bit streams*, one bit per input character. These streams are
processed with SIMD instructions across several cores, and each program is compiled to
machine code by LLVM when it runs. The result is a set of command-line tools for
searching, transforming and converting text that are often many times faster than the
standard tools, with Unicode support throughout.

- Source: [prof-emeritus-robc/parabix-devel](https://github.com/prof-emeritus-robc/parabix-devel)
- Install: [README](https://github.com/prof-emeritus-robc/parabix-devel#installing) (DEB packages for Ubuntu 24.04, Homebrew on macOS, or a build from source)
- All documentation: [doc/README.md](https://github.com/prof-emeritus-robc/parabix-devel/blob/master/doc/README.md)

## The technology in brief

**Parallel bit streams.** A text of *n* bytes is transposed into 8 *basis* bit streams
of *n* bits each, where stream *k* holds bit *k* of every byte. A character class such as
`[a-z]` then becomes a short Boolean formula over the basis streams, computed for 128,
256 or 512 positions at once in a single SIMD register. Operations like "advance by one
position" and "scan through a run" (`MatchStar`, `ScanThru`) are done with shifts and
long-integer addition, so loops over characters become a few operations per block of
text.

**Kernels and pipelines.** A Parabix program is a pipeline of *kernels*. Each kernel
reads and writes stream sets at declared rates. Some rates are fixed, some depend on
popcounts (for compressing or expanding streams), and some allow lookahead. The pipeline
compiler handles buffering, segment scheduling and multithreading.

**Pablo and IDISA.** Many kernels are written in *Pablo*, a small bit-stream language
with its own optimizer and a carry manager that keeps additions and shifts correct
across block boundaries. Below it, *IDISA* is a portable SIMD abstraction over LLVM's
IRBuilder, with SSE, AVX2, AVX-512 and ARM back ends.

**JIT compilation and the object cache.** Kernels are generated for the exact task
given, such as a particular regular expression or CLDR transform, and compiled by LLVM
at run time. The compiled objects are cached in `~/.parabix/objcache`, or in a
system-wide cache for an installation. The first run of a new task pays the compile
time; later runs start in about a tenth of a second.

## Showcase applications

### 1. icgrep and the PXRE regular expression engine

[`icgrep`](https://github.com/prof-emeritus-robc/parabix-devel/blob/master/README-icgrep.md)
is a fast regular expression search tool. It has GNU grep's common options and is
particularly strong on complex and Unicode-heavy patterns. Its syntax is **PXRE**, the
Parabix regular expressions:

- **Linear-time matching, with no ReDoS.** An expression is compiled to bit-stream
  operations that match every position at once, without backtracking. The worst case is
  O(m·n). Patterns such as `^(a+)+$`, which make backtracking matchers give up, are
  answered in milliseconds.
- **Perl-style syntax.** PXRE has most PCRE features, including lookarounds in both
  directions and back-references (restricted to fixed length at a fixed distance, which
  keeps matching linear).
- **Unicode.** It meets the Level 1 requirements of UTS #18 and much of Level 2. That
  includes properties, grapheme clusters, case-insensitive matching, and canonical and
  compatibility equivalence.
- **Extensions found nowhere else:**
  - permutation phrases: `\A{x|y|z}` matches the terms in any order
  - property references: `(\p{bpt=o})…\p{bpb=\1}` matches a bracket pair
  - expressions as property values: `\p{name=/AIRPLANE/}`
  - property boundaries: `\b{script}`
  - radical wildcards: `人` matches every ideograph with that radical
  - named RFC regexes: `(?&RFC3986:URI)` matches a rule of an RFC's ABNF grammar

The engine chooses an indexing mode for each expression: bytes, UTF-8 code units with a
character index, or full code points. The same engine serves `grepcsv` and `xlit`.

Further reading: [doc/pxre.md](https://github.com/prof-emeritus-robc/parabix-devel/blob/master/doc/pxre.md)
(syntax and meaning),
[doc/re-modes.md](https://github.com/prof-emeritus-robc/parabix-devel/blob/master/doc/re-modes.md)
(how the engine works),
[doc/abnf-grammars.md](https://github.com/prof-emeritus-robc/parabix-devel/blob/master/doc/abnf-grammars.md)
(RFC grammars as regexes).

### 2. CSV tools

[`cutcsv`, `grepcsv` and `csv2json`](https://github.com/prof-emeritus-robc/parabix-devel/blob/master/README-csv.md)
process RFC 4180 CSV files. All three accept other delimiters and quote characters.

- `cutcsv` selects and reorders columns by name, index or range, and writes standardized
  CSV.
- `grepcsv` selects the rows whose fields (optionally only some columns, or only whole
  fields) match a PXRE pattern.
- `csv2json` converts CSV to a JSON array of objects.

Ill-formed UTF-8 is replaced, dropped or reported, as you choose. The output is always
well-formed. On 36 MB of NYT COVID-19 county data (Apple M3, 4 threads), the tools are
**18× to 67× faster** than their csvkit equivalents, and 1000× faster than `csvjson`
with type inference.

### 3. xlit: CLDR transforms

[`xlit`](https://github.com/prof-emeritus-robc/parabix-devel/blob/master/README-xlit.md)
applies the transforms of the Unicode CLDR: transliterations, script conversions,
normalization and case mappings.

```
$ echo 'Привет мир' | xlit Russian-Latin/BGN
Privet mir
```

- **Coverage.** xlit implements 424 of the 425 transforms defined by CLDR 49, and all 28
  built-in ones. A transform can be named by its CLDR ID, by an alias, or by a BCP 47
  `-t-` ID. `--rules-file` takes rules of your own.
- **Agreement with ICU.** xlit gives the expected results of every CLDR test file for
  the transforms it implements. It matches ICU4C and ICU4J apart from documented
  cases: issues in ICU, uconv or the CLDR data, and differences that are intended.
- **Speed.** On 20 MB inputs, xlit is faster than `uconv -x` (ICU 79.1) on all 447
  transforms both can run: **8.3× faster on the geometric mean**, and up to 25× faster
  (Latin-ASCII).

Each transform's rules are analysed, partitioned and compiled into a Parabix pipeline;
`xlit --plan <transform>` shows the plan chosen.

Further reading: [doc/xlit.md](https://github.com/prof-emeritus-robc/parabix-devel/blob/master/doc/xlit.md)
(how rules become pipelines),
[doc/xlit-ICU-comparison.md](https://github.com/prof-emeritus-robc/parabix-devel/blob/master/doc/xlit-ICU-comparison.md)
(agreement and speed, transform by transform),
[doc/ICU-uconv-CLDR-issues.md](https://github.com/prof-emeritus-robc/parabix-devel/blob/master/doc/ICU-uconv-CLDR-issues.md).

### 4. Command-line utilities

Parabix versions of everyday text utilities:

| Tool | Purpose |
|---|---|
| `u8u16`, `u32u8`, `u32u16` | Convert between UTF-8, UTF-16 (BE or LE) and UTF-32 |
| `x8u16` | Convert ISO 8859-5 to UTF-16 |
| `gb18030` | Convert GB 18030 to UTF-8 |
| `nfc`, `nfd`, `nfkd` | Unicode normalization |
| `wcount` | Count lines, words, characters and bytes, as `wc` does, with recursive traversal |
| `hexlines` | Write each line in hexadecimal, keeping the line feeds |

The transcoders and normalizers handle ill-formed input the same way as the other
tools: it can be replaced with U+FFFD, dropped, or treated as an error, and it can be
reported. See [README-transcoding.md](https://github.com/prof-emeritus-robc/parabix-devel/blob/master/README-transcoding.md),
[README-utilities.md](https://github.com/prof-emeritus-robc/parabix-devel/blob/master/README-utilities.md)
and [doc/normalization.md](https://github.com/prof-emeritus-robc/parabix-devel/blob/master/doc/normalization.md).

## Common conventions

All tools read a file or the standard input and write to the standard output, or to a
file given with `--output=<file>`. They take `-thread-num=N` to set the number of
threads and share the object cache. See
[doc/using-the-tools.md](https://github.com/prof-emeritus-robc/parabix-devel/blob/master/doc/using-the-tools.md)
and [doc/install.md](https://github.com/prof-emeritus-robc/parabix-devel/blob/master/doc/install.md).

## License

Parabix is under the [Open Software License 3.0](https://github.com/prof-emeritus-robc/parabix-devel/blob/master/LICENSE).
The CLDR data used by `xlit` is under the Unicode License v3.

