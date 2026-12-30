# cli-gen

English | [简体中文](README.zh-CN.md)

Pure-Lin `std.gen` source code generator that generates strongly typed CLI argument parsing, aligned `--help` / `--version` output, and subcommand dispatch for annotated structs.

## Requirements

- [Lin](https://github.com/linlang-dev/lin) `>= 0.22.0-rc.1`

## Features

- **Zero runtime boilerplate**: Generates self-contained `cli.gen.lin` methods (`TryParse`, `Parse`, `Help`, `HelpFor`, `ActiveSubcommand`) with zero external runtime dependencies.
- **Strongly typed flags (`@Flag`)**: Supports `Bool`, `I64`, `I32`, `U64`, `F64`, `String`, optional `?T`, and repeatable `List[String]` / `List[I64]` flags; handles `--long`, `--long=val`, `-s`, `-s val`, `-s=val`, and bundled short bool flags (`-vq`).
- **Positional arguments (`@Arg`)**: Required, optional (with `defaultVal` or `?T`), variadic (`List[String]` / `List[I64]`), `--` end-of-options separator, and negative numeric positional tokens.
- **Subcommand dispatch (`@Subcommand`)**: Nested `?SubCmd` fields with automatic parent-flag parsing, subcommand routing, `ActiveSubcommand()`, per-subcommand `--help`, and built-in `help <subcommand>`.
- **Compile-time diagnostics**: Validates duplicate/reserved flags, invalid short flags, malformed `defaultVal` literals, positional ordering, and invalid `@Subcommand` targets directly against user source lines via `std.gen`.

## Usage

1. Add `cli-gen` to your `lin.toml` (Lin `>= 0.22.0-rc.1`) and register a `phase = "sem"` generator:

```toml
[dependencies]
cli_gen = { pkg = "lin-community/cli-gen", version = "^0.1.4" }

[[generators]]
name = "cli-gen"
phase = "sem"
entry = "tools/cligen"
```

2. Create a 5-line generator entry `tools/cligen/main.lin`:

```lin
import cli_gen

pub fun Main() -> I64 {
	cli_gen.RunGenerator()
}
```

3. Annotate your CLI structs in `src/main.lin`:

```lin
import cli_gen
import std.os

@cli_gen.Cli(name: "mytool", about: "Developer CLI", version: "1.0.0")
pub struct AppCli {
	@cli_gen.Flag(short: "v", help: "Enable verbose logging")
	pub verbose: Bool

	@cli_gen.Subcommand(name: "serve", about: "Start local server")
	pub serve: ?ServeCmd
}

@cli_gen.Cli(name: "serve", about: "Start local server")
pub struct ServeCmd {
	@cli_gen.Flag(short: "H", defaultVal: "127.0.0.1", help: "Bind host")
	pub host: String

	@cli_gen.Flag(short: "p", defaultVal: "8080", help: "Listen port")
	pub port: I64
}

pub fun Main() -> I64 {
	let raw = os.Args()
	let args: List[String] = []
	var i = 1
	for i < raw.Len() {
		args.Push(raw[i])
		i += 1
	}
	match AppCli.TryParse(args) {
		.Parsed(cli) => {
			match cli.serve {
				.Some(s) => Println("Serving on " + s.host + ":" + I64ToString(s.port))
				.None => Println(AppCli.Help())
			}
			0
		}
		.Help(h) => { Println(h); 0 }
		.Version(v) => { Println(v); 0 }
		.Error(e) => { Println("error: " + e); 1 }
	}
}
```

## Public API

- **Attributes (`src/attrs.lin`)**: `@Cli`, `@Flag`, `@Arg`, `@Subcommand`
- **Model & Validation (`src/model.lin`)**: `CliValueType`, `CliFlagSpec`, `CliArgSpec`, `CliSubcmdSpec`, `CliExtraFieldSpec`, `CliCommandSpec`, `ExtractResult`, `ExtractCommands`, `ClassifyValueType`, `IsBoolFlag`, `IsOptionalType`, `IsListType`, `DefaultValuePlaceholder`, `ValidateDefaultValue`, `ToKebabCase`, `ToUpperSnake`
- **Code Generation (`src/codegen.lin`)**: `RunGenerator`, `GenerateFromJson`, `GenerateFromSnapshot`, `GenerateSource`, `GenerateCommandDef`, `FormatHelpText`, `EscapeLinString`

## Benchmarks

Measured with `lin bench --opt speed --samples 5 --time 200ms .` (`Lin 0.22.0-rc.1`, `aarch64-macos`):

| Benchmark | Before (`0.1.3`) | After (`0.1.4`) | Speedup | B/op | allocs/op |
| --- | ---: | ---: | ---: | ---: | ---: |
| `BenchEscapeLinStringPlain` | 259.4 ns (0a) | 133.7 ns (0a) | 1.94x | 0 B | 0 |
| `BenchEscapeLinStringSpecial` | 452.5 ns (1a) | 313.7 ns (1a) | 1.44x | 64 B | 1 |
| `BenchToKebabCaseMixed` | 283.6 ns (1a) | 242.8 ns (1a) | 1.17x | 33 B | 1 |
| `BenchValidateDefaultValues` | 140.8 ns (0a) | 71.9 ns (0a) | 1.96x | 0 B | 0 |
| `BenchExtractCommands` | 14.1 us (40a) | 5.1 us (20a) | 2.76x | 3.6 KB | 20 |
| `BenchFormatHelpText` | 7.8 us (48a) | 1.5 us (1a) | 5.20x | 1.0 KB | 1 |
| `BenchGenerateSource` | 39.1 us (132a) | 16.0 us (5a) | 2.44x | 27.6 KB | 5 |
| `BenchGenerateFromJson` | 240.2 us (571a) | 176.0 us (424a) | 1.36x | 93.9 KB | 424 |

## Development

```bash
lin fmt --check .
lin check --deny-warnings --include-tests .
lin test --no-cache -v .
lin bench --opt speed --samples 5 --time 200ms .
```

## License

[Apache-2.0](LICENSE)
