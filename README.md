# bloodchoose

A tiny [`choose`](https://github.com/theryangeary/choose) clone written in
[Blood](https://blood-lang.org/), the pre-alpha systems language from Anomaly
(the OpenCode team). Built on 2026-12-30 against **Blood 0.0.28**. Blood is
early pre-alpha with no backward compatibility, so expect this code to need
changes as the language moves.

## Usage

```
bloodchoose [OPTIONS] SELECTOR... [FILE]
  SELECTOR      column index (0-based, -1 = last), range 1:3 (inclusive),
                open range 2: or :2; repeatable, order is kept
  -f DELIM      input delimiter (default: runs of whitespace; \t works)
  -d DELIM      output delimiter (default: space, or DELIM when -f is set)
  --help        this help
  --version     version
```

Reads FILE, or stdin when no file is given (or FILE is `-`). Missing columns
are skipped rather than printed empty.

```sh
printf 'a b c d\n' | bloodchoose 0 2          # a c
printf 'a,b,c,d\n' | bloodchoose -f, -d'|' 1:3  # b|c|d
bloodchoose -f'\t' -1 data.tsv                # last column
```

## Limits, honestly

- Input must be valid UTF-8 and is read whole into memory.
- No field quoting/escaping: `-f,` splits on every comma, CSV quotes included.
- Ranges are inclusive (`1:3` is three columns), unlike the original
  `choose`, whose ranges follow Rust conventions.

## Build

```sh
blood check
blood test
blood build -o ./bloodchoose   # 164 KB on Linux x86-64
```

## License

MIT
