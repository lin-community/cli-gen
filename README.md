# cli-gen

Pure-Lin `std.gen` source code generator that generates strongly typed CLI argument parsing, aligned `--help` / `--version` output, and subcommand dispatch for annotated structs.

基于 `std.gen` 的纯 Lin 命令行源码生成器，为带注解的结构体自动生成强类型参数解析、对齐的 `--help` / `--version` 帮助文本以及子命令分发代码。

[English](#english) | [简体中文](#简体中文)

---

## English

### Features

- **Zero runtime boilerplate**: Generates self-contained `cli.gen.lin` methods (`TryParse`, `Parse`, `Help`, `HelpFor`, `ActiveSubcommand`) with zero external runtime dependencies.
- **Strongly typed flags (`@Flag`)**: Supports `Bool`, `I64`, `I32`, `U64`, `F64`, `String`, optional `?T`, and repeatable `List[String]` / `List[I64]` flags; handles `--long`, `--long=val`, `-s`, `-s val`, `-s=val`, and bundled short bool flags (`-vq`).
- **Positional arguments (`@Arg`)**: Required, optional (with `defaultVal` or `?T`), variadic (`List[String]` / `List[I64]`), `--` end-of-options separator, and negative numeric positional tokens.
- **Subcommand dispatch (`@Subcommand`)**: Nested `?SubCmd` fields with automatic parent-flag parsing, subcommand routing, `ActiveSubcommand()`, per-subcommand `--help`, and built-in `help <subcommand>`.
- **Compile-time diagnostics**: Validates duplicate/reserved flags, invalid short flags, malformed `defaultVal` literals, positional ordering, and invalid `@Subcommand` targets directly against user source lines via `std.gen.GenOutput`.

### Usage

1. Add `cli-gen` to your `lin.toml` (Lin `0.20.0+`) and register a `phase = "sem"` generator:

```toml
[dependencies]
cli_gen = { pkg = "lin-community/cli-gen", version = "0.1.2" }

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

### Public API

- **Attributes (`src/attrs.lin`)**: `@Cli`, `@Flag`, `@Arg`, `@Subcommand`
- **Model & Validation (`src/model.lin`)**: `CliValueType`, `CliFlagSpec`, `CliArgSpec`, `CliSubcmdSpec`, `CliExtraFieldSpec`, `CliCommandSpec`, `ExtractResult`, `ExtractCommands`, `ClassifyValueType`, `IsBoolFlag`, `IsOptionalType`, `IsListType`, `DefaultValuePlaceholder`, `ValidateDefaultValue`, `ToKebabCase`, `ToUpperSnake`
- **Code Generation (`src/codegen.lin`)**: `RunGenerator`, `GenerateFromJson`, `GenerateFromSnapshot`, `GenerateSource`, `GenerateCommandDef`, `FormatHelpText`, `EscapeLinString`

### Development

```bash
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache -v .
lin bench . --samples 5 --time 200ms
```

---

## 简体中文

### 特性

- **零运行时样板**：生成自包含的 `cli.gen.lin`（提供 `TryParse`、`Parse`、`Help`、`HelpFor`、`ActiveSubcommand`），生成代码无额外运行时依赖。
- **强类型选项（`@Flag`）**：支持 `Bool`、`I64`、`I32`、`U64`、`F64`、`String`、可选类型 `?T` 及可重复选项 `List[String]` / `List[I64]`；支持 `--long`、`--long=val`、`-s`、`-s val`、`-s=val` 与短布尔组合 `-vq`。
- **位置参数（`@Arg`）**：支持必填、可选（`defaultVal` 或 `?T`）、末尾可变参数（`List[String]` / `List[I64]`）、`--` 选项终止符以及负数位置参数。
- **子命令分发（`@Subcommand`）**：通过 `?SubCmd` 字段声明嵌套子命令，自动支持全局选项解析、子命令路由、`ActiveSubcommand()`、子命令独立 `--help` 与内置 `help <subcommand>`。
- **编译期诊断**：基于 `std.gen.GenOutput` 精准定位到用户源码行，拦截重复/保留标志、非法短标志、非法默认值、位置参数顺序错误及无效子命令目标。

### 本地检查与测试

```bash
lin fmt --check .
lin check --deny-warnings .
lin test --no-cache -v .
lin bench . --samples 5 --time 200ms
```

## License

[Apache-2.0](LICENSE)
