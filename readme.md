# Third Codex

This is the source code of my personal blog.

https://gabdube.github.io/

## Useful commands

Compiling the typescript source of a demo

```
bun install
bun run watch
```

Starting the local server

```
cargo run --release -p local-server
```


## Tools

The tools folder includes a rust program that can preprocess assets. Unprocessed assets are not included with this project, however the `tools`
utility is still included for completeness sake.

```
cargo run --release -p tools -- [command_name] *command_args*
```

## License

All code in this project use the MIT License unless specified otherwise.
