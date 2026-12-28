# eider-compression

**gzip, zlib, deflate and zstd for [Eider](https://github.com/eider-lang/eider-lang) programs, written in Eider, with limits against decompression bombs.**

[Reference](docs/reference.md) · [In an HTTP server](docs/http.md) · [Development](docs/development.md) · [Changelog](CHANGELOG.md)

> [!WARNING]
> **Alpha.** The API changes with Eider's minor versions. It has had no outside security audit.
> It is slower than zlib and libzstd, and its zstd encoder compresses less than libzstd ([Limits](#limits)).

- **Bombs are stopped early.** Output size, ratio, zstd window and gzip header size have limits, and a decoder stops before the output
  exists, not after.
- **Bad input is an error.** Every failure is a `Result` with a kind, a message and the input offset. The tests cut and alter every byte of
  the test vectors, and a fuzzer runs under ASan and UBSan.
- **Works with the usual tools.** The tests exchange data both ways with the system's `gzip`, Python's `zlib` and libzstd.
- **Whole buffers or streams.** Compress a list of bytes in one call, feed a decoder in pieces of any size, or wrap a `std/stream`
  Reader or Writer.
- **Ready for HTTP.** `compression.codec` picks a coding from `Accept-Encoding` and decodes by `Content-Encoding`.

## Get started

You need [Eider](https://github.com/eider-lang/eider-lang#get-started) 0.11. In a project (`eider new app` makes one):

```sh
eider add compression --git https://github.com/eider-lang/eider-compression.git --version 0.11.1
```

It prints that the package uses `clock` and `io`, and grants them in `eider.toml`. Only `compression.streams` needs them; the other modules are pure. Then import the modules you use, such as `compression.gzip`.

## Examples

The test suite covers these examples too, in [tests/readme_test.ei](tests/readme_test.ei).

### Whole buffers

```rust
import compression
import compression.gzip as gzip
import compression.zstd as zstd
import core.sys

fn main() uses io {
    let text = sys.lit("hello hello hello hello hello")
    let packed = gzip.compress(text, 6)               // level 1..9
    match gzip.decompress(packed) {                   // Result[List[u8], compression.Error]
        Ok(back) => print("gzip: {back.len()} bytes back from {packed.len()}")
        Err(e) => print("gzip failed: {e}")
    }
    let z = zstd.compress(text, 3)                    // level 0..3
    match zstd.decompress(z) {
        Ok(back) => print("zstd: {back.len()} bytes back")
        Err(e) => print("zstd failed: {e}")
    }
}
```

```text
gzip: 29 bytes back from 28
zstd: 29 bytes back
```

### Data that arrives in pieces

A decoder takes pieces of any size and appends to a `List` you own. Here the output may be at most 1,000,000 bytes.

```rust
import compression
import compression.gzip as gzip
import core.sys

fn decode_pieces(pieces: List[List[u8]]) -> Result[List[u8], compression.Error] {
    let mut dec = gzip.decoder(compression.limit_output(1000000))
    let mut out: List[u8] = List.new()
    for piece in pieces {
        dec.feed(piece, inout out)?
    }
    dec.finish()?                 // Truncated if the stream was cut short
    Ok(out)
}

fn main() uses io {
    let packed = gzip.compress(sys.lit("streamed in pieces, streamed in pieces"), 6)
    match decode_pieces(List[packed.slice(0, 7), packed.slice(7, packed.len())]) {
        Ok(o) => print("pieces: {o.len()} bytes")
        Err(e) => print("pieces failed: {e}")
    }
    match decode_pieces(List[packed.slice(0, 7)]) {
        Ok(o) => print("pieces: {o.len()} bytes")
        Err(e) => print("pieces failed: {e}")
    }
}
```

```text
pieces: 38 bytes
pieces failed: gzip: stream ends before the end of the member (7)
```

## What is in the box

| module | what |
|---|---|
| `compression` | `Limits`, `limits()`, `unlimited()`, `limit_output(n)`, `Error`, `Kind` |
| `compression.deflate` | raw deflate: `inflate`, `inflate_with`, `Inflater`, `deflate`, `Deflater` |
| `compression.zlib` | `compress`, `decompress`, `Decoder`, `Encoder`, preset dictionaries on decode |
| `compression.gzip` | `compress`, `decompress`, `Decoder`, `Encoder` (name, comment, mtime), `Header` |
| `compression.zstd` | `compress`, `decompress`, `Decoder`, `Encoder` |
| `compression.codec` | one interface over all of them, by Content-Encoding name; `negotiate` for Accept-Encoding |
| `compression.streams` | `DecodeReader[R]` and `EncodeWriter[W]` for `std.stream` |
| `compression.checksum` | `crc32`, `adler32`, `xxh64` and their incremental forms |

The formats are RFC 1951 (deflate), RFC 1950 (zlib), RFC 1952 (gzip) and RFC 8878 (zstd). The [reference](docs/reference.md) covers
streams, the default limits, what each format supports and the throughput table.

## Limits

- **Not done:** zstd dictionaries (decode and encode), zstd Huffman literal encoding, zstd levels
  above 3, multi-threaded compression, deflate64, brotli.
- **Speed:** in the [throughput table](docs/reference.md#throughput) deflate is 2 to 3 times slower than zlib. At level 3, zstd decodes about
  4 times slower than libzstd and encodes about 15 times slower, with a lower ratio.
- **Default output limit:** a decoder refuses more than 64 MiB. Pass your own limits for larger data, and always pass explicit limits for
  data from the network.

## Development

```sh
sh scripts/test.sh      # every test, sanitizer runs, and the exchange with gzip and Python
sh scripts/bench.sh     # the throughput table
```

More is in [docs/development.md](docs/development.md).

## License

Copyright 2026 klxdev. Licensed under the [Apache License, Version 2.0](LICENSE).
