# cli-gen

[English](README.md) | 简体中文

基于 `std.gen` 的纯 Lin 命令行源码生成器，为带注解的结构体自动生成强类型参数解析、对齐的 `--help` / `--version` 帮助文本以及子命令分发代码。

## 环境要求

- [Lin](https://github.com/linlang-dev/lin) `>= 0.22.0-rc.1`

## 特性

- **零运行时样板**：生成自包含的 `cli.gen.lin`（提供 `TryParse`、`Parse`、`Help`、`HelpFor`、`ActiveSubcommand`），生成代码无额外运行时依赖。
- **强类型选项（`@Flag`）**：支持 `Bool`、`I64`、`I32`、`U64`、`F64`、`String`、可选类型 `?T` 及可重复选项 `List[String]` / `List[I64]`；支持 `--long`、`--long=val`、`-s`、`-s val`、`-s=val` 与短布尔组合 `-vq`。
- **位置参数（`@Arg`）**：支持必填、可选（`defaultVal` 或 `?T`）、末尾可变参数（`List[String]` / `List[I64]`）、`--` 选项终止符以及负数位置参数。
- **子命令分发（`@Subcommand`）**：通过 `?SubCmd` 字段声明嵌套子命令，自动支持全局选项解析、子命令路由、`ActiveSubcommand()`、子命令独立 `--help` 与内置 `help <subcommand>`。
- **编译期诊断**：基于 `std.gen` 精准定位到用户源码行，拦截重复/保留标志、非法短标志、非法默认值、位置参数顺序错误及无效子命令目标。

## 使用方法

1. 在 `lin.toml` 中添加 `cli-gen`（要求 Lin `>= 0.22.0-rc.1`）并注册 `phase = "sem"` 生成器：

```toml
[dependencies]
cli_gen = { pkg = "lin-community/cli-gen", version = "^0.1.4" }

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
- **模型与校验（`src/model.lin`）**：`CliValueType`、`CliFlagSpec`、`CliArgSpec`、`CliSubcmdSpec`、`CliExtraFieldSpec`、`CliCommandSpec`、`ExtractResult`、`ExtractCommands`、`ClassifyValueType`、`IsBoolFlag`、`IsOptionalType`、`IsListType`、`DefaultValuePlaceholder`、`ValidateDefaultValue`、`ToKebabCase`、`ToUpperSnake`
- **代码生成（`src/codegen.lin`）**：`RunGenerator`、`GenerateFromJson`、`GenerateFromSnapshot`、`GenerateSource`、`GenerateCommandDef`、`FormatHelpText`、`EscapeLinString`

## 性能基准

在 `lin bench --opt speed --samples 5 --time 200ms .`（`Lin 0.22.0-rc.1`，`aarch64-macos`）下实测：

| 基准测试 | 优化前（`0.1.3`） | 优化后（`0.1.4`） | 加速比 | B/op | allocs/op |
| --- | ---: | ---: | ---: | ---: | ---: |
| `BenchEscapeLinStringPlain` | 259.4 ns (0a) | 133.7 ns (0a) | 1.94x | 0 B | 0 |
| `BenchEscapeLinStringSpecial` | 452.5 ns (1a) | 313.7 ns (1a) | 1.44x | 64 B | 1 |
| `BenchToKebabCaseMixed` | 283.6 ns (1a) | 242.8 ns (1a) | 1.17x | 33 B | 1 |
| `BenchValidateDefaultValues` | 140.8 ns (0a) | 71.9 ns (0a) | 1.96x | 0 B | 0 |
| `BenchExtractCommands` | 14.1 us (40a) | 5.1 us (20a) | 2.76x | 3.6 KB | 20 |
| `BenchFormatHelpText` | 7.8 us (48a) | 1.5 us (1a) | 5.20x | 1.0 KB | 1 |
| `BenchGenerateSource` | 39.1 us (132a) | 16.0 us (5a) | 2.44x | 27.6 KB | 5 |
| `BenchGenerateFromJson` | 240.2 us (571a) | 176.0 us (424a) | 1.36x | 93.9 KB | 424 |

## 本地检查与测试

```bash
lin fmt --check .
lin check --deny-warnings --include-tests .
lin test --no-cache -v .
lin bench --opt speed --samples 5 --time 200ms .
```

## 许可证

[Apache-2.0](LICENSE)
