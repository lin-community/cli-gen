# cli-gen

English | [简体中文](README.zh-CN.md)

Pure-Lin `std.gen` source code generator that generates strongly typed CLI argument parsing, aligned `--help` / `--version` output, and subcommand dispatch for annotated structs.

## Requirements

- [Lin](https://github.com/linlang-dev/lin) `>= 0.22.0`

## Features

- **Zero runtime boilerplate**: Generates self-contained `cli.gen.lin` methods (`TryParse`, `Parse`, `Help`, `HelpFor`, `ActiveSubcommand`) with zero external runtime dependencies.
- **Strongly typed flags (`@Flag`)**: Supports `Bool`, `I64`, `I32`, `U64`, `F64`, `String`, optional `?T`, and repeatable `List[String]` / `List[I64]` flags; handles `--long`, `--long=val`, `-s`, `-s val`, `-s=val`, and bundled short bool flags (`-vq`).
- **Positional arguments (`@Arg`)**: Required, optional (with `defaultVal` or `?T`), variadic (`List[String]` / `List[I64]`), `--` end-of-options separator, and negative numeric positional tokens.
- **Subcommand dispatch (`@Subcommand`)**: Nested `?SubCmd` fields with automatic parent-flag parsing, subcommand routing, `ActiveSubcommand()`, per-subcommand `--help`, and built-in `help <subcommand>`.
- **Compile-time diagnostics**: Validates duplicate/reserved flags, invalid short flags, malformed `defaultVal` literals, positional ordering, and invalid `@Subcommand` targets directly against user source lines via `std.gen`.

## Usage

1. Add `cli-gen` to your `lin.toml` (Lin `>= 0.22.0`) and register a `phase = "sem"` generator:

```toml
[dependencies]
cli_gen = { pkg = "lin-community/cli-gen", version = "^0.1.6" }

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
- **Model & Validation (`src/model.lin`, `src/extract.lin`)**: `CliValueType`, `CliFlagSpec`, `CliArgSpec`, `CliSubcmdSpec`, `CliExtraFieldSpec`, `CliCommandSpec`, `ExtractResult`, `ExtractCommands`, `ClassifyValueType`, `IsBoolFlag`, `IsOptionalType`, `IsListType`, `DefaultValuePlaceholder`, `ValidateDefaultValue`, `ToKebabCase`, `ToUpperSnake`
- **Code Generation (`src/codegen.lin`, `src/codegen_flags.lin`, `src/codegen_help.lin`, `src/codegen_helpers.lin`)**: `RunGenerator`, `GenerateFromJson`, `GenerateFromSnapshot`, `GenerateSource`, `GenerateCommandDef`, `FormatHelpText`, `EscapeLinString`

## Benchmarks

Measured with `lin bench --opt speed --time 100ms --samples 3 .` (`Lin 0.22.0`, `aarch64-macos`, `v0.1.6`):

| Benchmark | Median | B/op | allocs/op |
| --- | ---: | ---: | ---: |
| `BenchEscapeLinStringPlain` | `193.2 ns` | `0 B` | `0` |
| `BenchEscapeLinStringSpecial` | `411.3 ns` | `64 B` | `1` |
| `BenchToKebabCaseMixed` | `294.7 ns` | `32 B` | `1` |
| `BenchValidateDefaultValues` | `89.3 ns` | `0 B` | `0` |
| `BenchExtractCommands` | `6.4 us` | `3.6 KB` | `20` |
| `BenchFormatHelpText` | `1.9 us` | `1.0 KB` | `1` |
| `BenchGenerateSource` | `21.3 us` | `27.6 KB` | `5` |
| `BenchGenerateFromJson` | `204.6 us` | `93.9 KB` | `424` |

## Development

```bash
lin fmt --check .
lin check --deny-warnings --include-tests .
lin test --no-cache -v .
lin bench --opt speed --samples 5 --time 200ms .
```

## License

[Apache-2.0](LICENSE)
