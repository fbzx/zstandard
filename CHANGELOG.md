# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Fixed

- The optimal parsers, level 16 and up on inputs over 256 KiB and level 13 and up below that, ended every block at a fixed 128 KiB. The pre-parse block splitter that every lower level already runs now runs there too, so a block ends where the content's statistics change, as it does upstream. Block boundaries at these levels now match upstream's, and so do the sizes they produce: on the benchmark corpora only `mixed-entropy` moves, up to 0.13% larger at level 16 and 78 bytes smaller at 18 through 22, each row landing on upstream's byte count exactly. Large mixed inputs, which is where the splitter earns its keep, close most of their remaining size gap to upstream. Encode speed is unchanged within measurement. Output at these levels changes for any input the splitter divides.
- The post-sequence block splitter priced a candidate sub-block's literals by rules of its own, each of them against splitting: it charged the literal section header on raw and RLE sections, never fell back to raw when a new Huffman description could not pay for itself, analysed short runs upstream declines to count, and at the btultra strategies priced a shallower table than the encoder then writes. It now prices them as `ZSTD_buildBlockEntropyStats_literals` and `ZSTD_estimateBlockSize_literal` do, so sub-block boundaries fall where upstream's do. On the benchmark corpora at 4 MiB the effect is a few bytes either way: `tabular-csv` 22 smaller at level 22 and 6 larger at 18, `binary-structured` 6 larger at 18 through 22, `trained-dictionary` 10 smaller at 14. Large mixed inputs, where a block splits several times, gain a little more.
- The same splitter priced a sub-block's sequence tables below what the encoder writes: a run-length coded part's one-byte table header was not charged, and a compressed part was priced from a table normalized without the last code decremented, which is not the table `ZSTD_buildCTable` produces. Both now price as upstream's estimator does, and on every block whose parse agrees with upstream's, every split decision is priced identically. `binary-structured` lands on upstream's exact size at levels 16 through 22 at 4 MiB, where it was 5 to 39 bytes over, and `raw-dictionary` at 18 through 22 goes from 2 bytes over to 9 under at 512 KiB. Two rows grow by 4 and 9 bytes, `trained-dictionary` at 16 and `tabular-csv` at 17, the latter onto upstream's exact size.
- Level 19 and up on inputs over 256 KiB, and the btultra2 strategy wherever a level selects it, demanded twice the gain upstream does before a compressed literals section or a compressed block was worth writing: the minimum is `srcSize >> 8` there, and this crate used `srcSize >> 7` because its parser did not distinguish btultra2 from btultra. Literals that compress by less than 0.8% now go out compressed at those levels, as upstream's do. No benchmark corpus row changes; on a body of near-incompressible literals at level 19, nineteen of 119 blocks that went raw now compress and the frame comes out 4 bytes under upstream where it was 3,641 over.
- The optimal parser (levels 16 and up on large inputs) could end a parse segment one position early. Upstream resets the node just past the parse frontier to the maximum price after every position it prices, so its check of whether a match plus one literal is cheaper than a run of literals at the frontier compares against nothing; this crate reset that node only when a segment began, and once the frontier moved the node held a price from an earlier segment, which could reject the extension and close the segment. Every block now parses as upstream's does where it did not before: `tabular-csv` is byte-identical to upstream at every optimal level at 512 KiB, where it was 38 bytes over at 19 through 21 and 15 over at 22, and within 20 bytes at 4 MiB. `trained-dictionary` at 4 MiB moves the other way, from 12% under upstream at levels 17 through 22 to byte-identical with it: the early segment end had, on that input, been producing a better parse than upstream's own.

## [0.1.8] - 2026-09-17

### Changed

- `io::Reader` decodes bulk reads 10 to 25% faster, with 50 to 65% fewer allocations and up to 58% less memory. Three costs went: the 128 KiB refill chunk was allocated and zeroed up front, which was most of what a short source paid, and is now taken lazily at 32 KiB and grown only when a refill fills it; `read_to_end` and `io::copy` went through the default `Read::read_to_end`, and now append straight from the decoder's buffer instead of bouncing through the chunk; and draining a finished frame in fixed pieces compacted the decoder's output buffer as it went, moving about one copy of the whole frame for bytes the caller was about to take.

### Fixed

- Small sequence sections chose a wider FSE table log than their size justifies, spending an extra byte or two per section on the normalized-count header. The table log is now bounded by the sequence count as well as the symbol range, and is derived before the last symbol's count is decremented — which is what the encoder's own cost estimate already assumed. Frames shrink by up to 4 bytes on affected sections; no measured row grows.

## [0.1.7] - 2026-09-16

### Changed

- Compression at levels 16 and up is faster. The optimal parser pays each candidate's offset price once per length scan and reads the length's share from a table it recomputes once per stored sequence, instead of recomputing both at every length. Output is byte-identical at every level, and the benchmark corpora encode 3 to 14 % faster per level, most of it above level 19. The gain narrows on large inputs, where pricing is a smaller share of the encode.

## [0.1.6] - 2026-09-16

### Fixed

- One-shot compression with the fast and double-fast strategies no longer loses matches after the first 16 MiB of input. Their tagged tables now retain full source positions when the input needs them, while smaller inputs keep the existing packed tables and byte-identical output.

## [0.1.5] - 2026-09-15

### Fixed

- Decoding and encoding were wrong on 32-bit targets, wasm32 included. The entropy bit accumulator was `usize`, and the format needs 64 bits: one sequence can spend 63 of them between reloads (a 31-bit offset code, then 16 bits of match-length extra, then 16 of literal-length extra). A 32-bit build rejected valid frames with `sequence bitstream overflow`, wrote corrupt frames of its own, and read eight bytes from a four-byte bounds check on hostile input. The accumulator is now `u64` on every target, and at default parameters the frames a 32-bit build produces are byte-identical to a 64-bit one's. Parameters that ask for a table a 32-bit address space cannot hold still narrow there (`chain_log` above 28, `ldm_hash_log` above 27, `window_log` above 30), so a frame that sets one of those explicitly finds different matches on the two widths.
- A stream that pledged one block of content or less, which at default parameters is any pledge of 128 KiB or less, spent three bytes more than the one-shot encoder on the same input. The block size is capped at the pledge, so the only block filled on the last pledged byte and went out unflagged, and `finish` then closed the frame with an empty last block. `StreamingEncoder` and `io::Writer` now hold that block back for `finish` to flag, as C does with `inBuffTarget = blockSizeMax + (blockSizeMax == pledgedSrcSize)`, so the frame is byte-identical to `encode_all_with_options` and to upstream's streaming encoder under the same pledge. Frames were valid either way. Content that is an exact multiple of the block size and longer than one block still carries the empty last block, which is upstream's behavior too.

### Internal

- CI runs the test suite on wasm32-wasip1, in debug and release. Nothing had ever executed on a 32-bit target, which is how the above shipped.

## [0.1.4] - 2026-08-31

### Changed

- `StreamingDecoder` is 256 bytes by value instead of 35,520, and `io::Reader` 304 instead of 35,584. A frame's decoding tables now live behind one allocation the decoder holds and reuses across frames rather than inline, so a decoder embeds in an enum, a future, or a small stack without ceremony. Throughput is unchanged: a decoder allocates the tables once however many frames it decodes. Only a decoder discarded after every frame allocates per frame, and that costs about 1% on frames as small as 24 KiB.

### Documentation

- The encode types state their footprint. `io::Writer` and `StreamingEncoder` are ~25 KB by value and `Encoder` ~19 KB, because the Huffman and literals workspaces are inline arrays; each now says so and tells callers to box it when embedding. `tests/footprint.rs` pins the numbers.

## [0.1.3] - 2026-08-28

### Fixed

- A reused `Encoder` could produce different bytes for the same input and options. The row match finder's reset rotated its hash salt instead of restoring it, following C's `ZSTD_advanceHashSalt()`, and the salt feeds every row hash, so a second frame filed the same bytes into different rows. It also kept the previous frame's tables, which C clears on every reset. Frames stayed valid and round-tripped; they were simply not reproducible. Found by the `dictionary_encode_roundtrip` fuzz target.
- A dictionary frame could be encoded that this crate's own decoder refused, with `sequence offset exceeds the available history window`. A dictionary may be referenced in full while its last byte is inside the window, so an offset found then can legally exceed the window; it must not outlive the block that found it. C clamps the carried repeat offsets against each block's window under a guard that reads as "no dictionary" and also catches a dictionary just retired, since it recomputes that per block. This crate skipped the clamp for every parser but one. Needs a window narrower than the body and a dictionary still live in the first block. Found by the `dictionary_encode_roundtrip` fuzz target.
- Changing `min_match` between two encodes on one `Encoder` parsed the second frame at the first one's match length, and the same held for `chain_log` and `search_log`. Reuse was gated on a hand-listed subset of the parameters, so four of the five match finders accepted a state built for different ones. Reuse is now gated on the whole parameter set, which costs an allocation on a frame whose parameters changed and cannot fall out of date as parameters are added.

## [0.1.2] - 2026-08-28

### Fixed

- An overlapping match with an offset of 3, 5, 6 or 7 could decode to the wrong bytes past its first 32. A dedicated short-offset expander stamped a 32-byte pattern buffer out repeatedly, which restarts the period out of phase for the offsets that do not divide 32. Two routes reach it: any match in the final bytes of a `decode_into_slice` destination, and any match that starts in a dictionary and runs on into the frame, so `decode_all_with_dict` and the streaming decoder were affected as well. Found by the `slice_decode` fuzz target.

### Internal

- A `dictionary_decode` fuzz target feeds arbitrary bytes to the dictionary decode paths, which nothing did before, and `dictionary_encode_roundtrip` gains seeds pairing a dictionary that ends in a short period with a body that opens on the same one. That pairing is what reaches the dictionary boundary; without it the defect above survived five days of fuzzing.

## [0.1.1] - 2026-08-27

Documentation only. The library is unchanged from 0.1.0.

- The install snippet names the published crate instead of the git repository.
- The benchmark chart and the README's figures are regenerated and stamped with the revision they were measured at.

## [0.1.0] - 2026-08-27

First release. A Zstandard encoder and decoder in pure Rust, with no C dependency on either path.

Correctness is measured against the reference library rather than asserted. Frames produced here decode with `zstd` and frames produced by `zstd` decode here, and the interop suite holds compressed size to the same standard, comparing exact byte counts against a pinned upstream revision across 11 corpora at every level. Current figures are in [BENCHMARKS.md](BENCHMARKS.md).

### Added

**Encoding and decoding**

- One-shot `encode_all` / `decode_all`, with `_with_options`, `_with_dict`, and `_with_prepared_dict` variants.
- Streaming `StreamingEncoder` and `StreamingDecoder`, with `flush`, `finish`, and `reset`; both contexts are reusable across frames.
- `io::Writer` and `io::Reader` for `std::io` interoperability.
- `encode_into_slice` for encoding into a caller-owned buffer, with `compress_bound` to size it.
- `decode_into_slice` for decoding into one, upstream's `ZSTD_decompress`, with `decompressed_size` and `decompress_bound` to size it. Exactly the decompressed size is enough: the match copy's wildcopy overshoot is handled by a byte-exact tail path rather than by asking the caller for padding, as upstream's `ZSTD_execSequenceEnd` does. A warm `Decoder` writing into a slice makes no allocations at all.
- `StreamingEncoder::read` drains compressed bytes into a caller-owned buffer, the counterpart to `StreamingDecoder::read` and to upstream's `ZSTD_outBuffer`. `pending_output` and `consume_output` do the same without the copy. Unlike `take_output`, which hands over the buffer, these keep its capacity: a warm `io::Writer` or `read` pump makes no allocation per block, which `tests/allocation.rs` measures.
- `RECOMMENDED_INPUT_SIZE` and `RECOMMENDED_OUTPUT_SIZE` on both streaming types, upstream's `ZSTD_CStreamInSize` and its three siblings.
- Compression levels `-131072..=22`. `1..=22` selects progressively more thorough parsers; the negative levels are Zstandard's fast mode.

**Dictionaries**

- Raw-content and formatted dictionaries, on both the encode and decode side.
- `EncoderDictionary` and `DecoderDictionary` parse a dictionary once and reuse it across calls. `new` borrows; `from_shared` takes ownership and yields a `'static`, `Send + Sync` value that can be stored and cloned.
- The two directions are separate types, as upstream separates `ZSTD_CDict` and `ZSTD_DDict`, because each needs different tables built from the same bytes: 11 KiB of encoding tables against 22.5 KiB of decoding tables. Building both over one `Arc<[u8]>` uses a dictionary in both directions while storing its content once.
- `EncoderDictionary::prepare` builds the match-state tables up front instead of inside the first compression that needs them.
- `train_dictionary` builds a dictionary from sample data.

**Tuning**

- `ParameterOverrides` replaces the parameters a level would pick: window, hash and chain sizes, search depth, minimum match, target length, and the parser `Strategy`. Ranges are published as `ParameterBounds` constants, and an out-of-range value is reported rather than clamped.
- Long-distance matching (`long_distance_matching` and the four `ldm_*` table parameters).
- Three-state switches for the row match finder (`use_row_match_finder`) and literal compression (`literal_compression`), each defaulting to the rule the level would have applied.

**Frames**

- Content checksums, content-size declaration, dictionary-ID emission, and a pledged source size for streams.
- Magicless frames, concatenated frames, and skippable frames.
- `parse_frame_header`, `parse_block_header`, and `write_skippable_frame`.
- `find_frame_compressed_size`, `decompress_bound`, and `decompressed_size`, matching upstream's `ZSTD_findFrameCompressedSize`, `ZSTD_decompressBound`, and `ZSTD_findDecompressedSize`. Each walks block headers rather than decoding, and each has a `_with_format` variant. Both size answers come from the input's own headers, so `DecoderOptions::max_output_size` is still what bounds a decode of untrusted input.

**Decoder limits**

- `max_window_size` (128 MiB by default, matching upstream's `ZSTD_WINDOWLOG_LIMIT_DEFAULT`), `max_output_size`, and `single_frame`.

### Fixed before release

- **The hash-chain parsers ignored their search depth.** The chain walk stopped at a 64-byte match, which is the optimal parsers' `sufficient_len` and has no counterpart in upstream's `ZSTD_HcFindBestMatch`. It fired on 40% of searches, capped the parse at short matches where upstream kept walking to matches thousands of bytes long, and because it fired before the depth ran out it made the parse insensitive to `search_log` altogether: forced `Lazy` on 256 KiB gave byte-identical output at search depth 8, 32 and 128 while upstream halved over the same range. Forced `Lazy` and `Lazy2` ran at 1.99x upstream's size and now match it exactly; forced `Greedy` ran at 1.67x and now comes in 29% under.

  Only reachable with `use_row_match_finder` off or a window of `1 << 14` or narrower, so no compression level was affected. It went unnoticed because nothing covered those parsers; they are now in the regression baseline.

- **Greedy parsing in front of a dictionary weighed a repeat match against a search it should not have run.** Upstream takes the repeat at `ip+1` immediately at depth 0 and never searches. Three of the five prefixed parse paths searched anyway and kept whichever match was longer, which is a different choice: a repeat costs one offset code where an explicit offset costs its own bits, so the longer match is often the more expensive sequence. Worst measured was 1.16x upstream's size; the affected paths now come in at or under it.

- **Double-fast parsing alongside a dictionary looked two bytes ahead for a longer match.** Upstream's ladder stops one byte past the short match. The extra rung took a match at `ip+2` whenever it was longer, ignoring that starting two bytes later abandons those bytes to literals and gives up the short match entirely. Worst measured was 1.14x upstream's size across a sweep of every level and dictionary size that reaches this parser; all of it is now at or under upstream, and the total across that sweep moved from 0.1% above to 0.1% below.

### Safety

The crate root is `#![deny(unsafe_code)]`. The 145 individually annotated exceptions in shipping code are confined to the entropy coders, the match finders, the sequence execution loop, and the decoder's output destination, and one more sits in the off-by-default `asm-inspect` maintainer tool; CI counts all 146 and fails if the total grows. The frame, block, and dictionary layers use none.

The decoder is treated as a security boundary: soundness on adversarial input is a bug, not a hardening opportunity. Eight fuzz targets cover both codec paths, the `unsafe` paths run under Miri in CI, and [docs/THREAT_MODEL.md](docs/THREAT_MODEL.md) records what is and is not guaranteed.

### Known limitations

- No multithreaded compression and no seekable frame format.
- `ZSTD_c_targetCBlockSize` is not implemented. Both of upstream's block splitters are, and run on upstream's own automatic rules, but neither is settable.
- `LdmMode::Auto` is not wired up: long-distance matching must be asked for explicitly. The rule is implemented and verified against C, but nothing consults it yet.
- Long-distance matching alongside a dictionary is refused rather than encoded without it, since a frame that quietly omits it is indistinguishable from one that used it.
- Streaming output is held to a ratio bound against upstream rather than to byte parity.
- Compressed size still differs from upstream in a handful of measured configurations, listed with their byte counts in the interop suite. Most are in this crate's favour; the largest against it is 1.8%, on one corpus at one level with the row match finder turned off.

### Requirements

Rust 1.96 (2024 edition), `std`. `wasm32-unknown-unknown` is checked in CI. Licensed under `MIT OR Apache-2.0`.

---

Development history from before this release is in [dev/PRERELEASE_LOG.md](dev/PRERELEASE_LOG.md). None of it is release history, since `0.1.0` is the first published version, but it records why much of the code is shaped the way it is.

[0.1.8]: https://github.com/stephenberry/zstandard/releases/tag/v0.1.8
[0.1.7]: https://github.com/stephenberry/zstandard/releases/tag/v0.1.7
[0.1.6]: https://github.com/stephenberry/zstandard/releases/tag/v0.1.6
[0.1.5]: https://github.com/stephenberry/zstandard/releases/tag/v0.1.5
[0.1.4]: https://github.com/stephenberry/zstandard/releases/tag/v0.1.4
[0.1.3]: https://github.com/stephenberry/zstandard/releases/tag/v0.1.3
[0.1.2]: https://github.com/stephenberry/zstandard/releases/tag/v0.1.2
[0.1.1]: https://github.com/stephenberry/zstandard/releases/tag/v0.1.1
[0.1.0]: https://github.com/stephenberry/zstandard/releases/tag/v0.1.0
