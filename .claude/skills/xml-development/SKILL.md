---
name: xml-development
description: Develop or integrate zig-xml — lenient, allocation-light XML/HTML pull tokenizer with HTML5 character-reference decoding and incremental std.Io.Reader bounded streaming. Use when editing src/xml.zig, src/entity.zig, src/root.zig, or hardening untrusted markup parsing.
---

# zig-xml development

`zig-xml` (exported module `xml`, Zig `0.17.0-dev.1857+3c46da14d` in
`build.zig.zon`) is a small, lenient, allocation-light XML/HTML pull tokenizer
with HTML5 character-reference decoding, built specifically for untrusted
markup.

## 1. Source map

- Public API: [`src/root.zig`](../../../src/root.zig) (`Reader`, `Event`, `Element`, `Attribute`, `decode`, `decodeInto`, `Error`, `entity`)
- Pull tokenizer & streaming reader: [`src/xml.zig`](../../../src/xml.zig)
- HTML5 character references: [`src/entity.zig`](../../../src/entity.zig)

## 2. Security and design invariants

1. **No DTDs, no XXE, no entity expansion bombs:** Never resolve external
   entities, DOCTYPE entity definitions, or unbounded recursive expansions.
2. **Bounded incremental streaming:** Tokenization over `std.Io.Reader` must
   operate within a fixed/bounded caller buffer with zero unbounded lookahead.
3. **Lenient on malformed markup:** Never panic, OOB-read, or infinite-loop on
   truncated tags, unclosed attributes, or broken entity references — emit
   deterministic events or typed `Error`s.

## 3. Commands

```bash
zig build check
zig build test --summary all
zig build test -Doptimize=ReleaseSafe
```

## 4. Commit conventions

- Push small conventional commits directly to `origin/main` as the human author,
  with no `Co-Authored-By` trailers.
