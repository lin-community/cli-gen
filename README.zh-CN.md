# cli-gen

[English](README.md) | 简体中文

基于 `std.gen` 的纯 Lin 命令行源码生成器，为带注解的结构体自动生成强类型参数解析、对齐的 `--help` / `--version` 帮助文本以及子命令分发代码。

## 环境要求

- [Lin](https://github.com/linlang-dev/lin) `>= 0.22.0`

## 特性

- **零运行时样板**：生成自包含的 `cli.gen.lin`（提供 `TryParse`、`Parse`、`Help`、`HelpFor`、`ActiveSubcommand`），生成代码无额外运行时依赖。
- **强类型选项（`@Flag`）**：支持 `Bool`、`I64`、`I32`、`U64`、`F64`、`String`、可选类型 `?T` 及可重复选项 `List[String]` / `List[I64]`；支持 `--long`、`--long=val`、`-s`、`-s val`、`-s=val` 与短布尔组合 `-vq`。
- **位置参数（`@Arg`）**：支持必填、可选（`defaultVal` 或 `?T`）、末尾可变参数（`List[String]` / `List[I64]`）、`--` 选项终止符以及负数位置参数。
- **子命令分发（`@Subcommand`）**：通过 `?SubCmd` 字段声明嵌套子命令，自动支持全局选项解析、子命令路由、`ActiveSubcommand()`、子命令独立 `--help` 与内置 `help <subcommand>`。
- **编译期诊断**：基于 `std.gen` 精准定位到用户源码行，拦截重复/保留标志、非法短标志、非法默认值、位置参数顺序错误及无效子命令目标。

## 使用方法

1. 在 `lin.toml` 中添加 `cli-gen`（要求 Lin `>= 0.22.0`）并注册 `phase = "sem"` 生成器：

```toml
[dependencies]
cli_gen = { pkg = "lin-community/cli-gen", version = "^0.1.6" }

[[generators]]
name = "cli-gen"
phase = "sem"
entry = "tools/cligen"
```

2. 创建 5 行生成器入口 `tools/cligen/main.lin`：

```lin
import cli_gen

pub fun Main() -> I64 {
	cli_gen.RunGenerator()
}
```

3. 在 `src/main.lin` 中为 CLI 结构体添加注解：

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

## 公开 API

- **注解（`src/attrs.lin`）**：`@Cli`、`@Flag`、`@Arg`、`@Subcommand`
- **模型与校验（`src/model.lin`、`src/extract.lin`）**：`CliValueType`、`CliFlagSpec`、`CliArgSpec`、`CliSubcmdSpec`、`CliExtraFieldSpec`、`CliCommandSpec`、`ExtractResult`、`ExtractCommands`、`ClassifyValueType`、`IsBoolFlag`、`IsOptionalType`、`IsListType`、`DefaultValuePlaceholder`、`ValidateDefaultValue`、`ToKebabCase`、`ToUpperSnake`
- **代码生成（`src/codegen.lin`、`src/codegen_flags.lin`、`src/codegen_help.lin`、`src/codegen_helpers.lin`）**：`RunGenerator`、`GenerateFromJson`、`GenerateFromSnapshot`、`GenerateSource`、`GenerateCommandDef`、`FormatHelpText`、`EscapeLinString`

## 性能基准

在 `lin bench --opt speed --time 100ms --samples 3 .`（`Lin 0.22.0`，`aarch64-macos`，`v0.1.6`）下实测：

| 基准测试 | Median | B/op | allocs/op |
| --- | ---: | ---: | ---: |
| `BenchEscapeLinStringPlain` | `193.2 ns` | `0 B` | `0` |
| `BenchEscapeLinStringSpecial` | `411.3 ns` | `64 B` | `1` |
| `BenchToKebabCaseMixed` | `294.7 ns` | `32 B` | `1` |
| `BenchValidateDefaultValues` | `89.3 ns` | `0 B` | `0` |
| `BenchExtractCommands` | `6.4 us` | `3.6 KB` | `20` |
| `BenchFormatHelpText` | `1.9 us` | `1.0 KB` | `1` |
| `BenchGenerateSource` | `21.3 us` | `27.6 KB` | `5` |
| `BenchGenerateFromJson` | `204.6 us` | `93.9 KB` | `424` |

## 本地检查与测试

```bash
lin fmt --check .
lin check --deny-warnings --include-tests .
lin test --no-cache -v .
lin bench --opt speed --samples 5 --time 200ms .
```

## 许可证

[Apache-2.0](LICENSE)
