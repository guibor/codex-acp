# ACP adapter for Codex

Use [Codex](https://github.com/openai/codex) from [ACP-compatible](https://agentclientprotocol.com) clients such as [Zed](https://zed.dev)!

This tool implements an ACP adapter around the Codex CLI, supporting:

- Context @-mentions
- Images
- Tool calls (with permission requests)
- Following
- Edit review
- TODO lists
- Slash commands:
  - /review (with optional instructions)
  - /review-branch
  - /review-commit
  - /init
  - /compact
  - /logout
  - Custom Prompts
- Client MCP servers
- Auth Methods:
  - ChatGPT subscription (requires paid subscription and doesn't work in remote projects)
  - CODEX_API_KEY
  - OPENAI_API_KEY

Learn more about the [Agent Client Protocol](https://agentclientprotocol.com/).

## How to use

### Zed

The latest version of Zed can already use this adapter out of the box.

To use Codex, open the Agent Panel and click "New Codex Thread" from the `+` button menu in the top-right.

Read the docs on [External Agent](https://zed.dev/docs/ai/external-agents) support.

### Other clients

Or try it with any of the other [ACP compatible clients](https://agentclientprotocol.com/overview/clients)!

#### Installation

Install the adapter from the latest release for your architecture and OS: https://github.com/zed-industries/codex-acp/releases

You can then use `codex-acp` as a regular ACP agent:

```
OPENAI_API_KEY=sk-... codex-acp
```

Or via npm:

```
npx @zed-industries/codex-acp
```

#### Local GPT-5.5 macOS build

This branch includes a local package path for a macOS build that uses OpenAI Codex Rust `rust-v0.124.0`, matching the GPT-5.5-oriented Windows fork at `v0.11.1-gpt55.1`.

Build and pack the local npm package:

```
./script/build-gpt55-npm-package
```

The build needs network access the first time Cargo fetches OpenAI Codex Rust dependencies.

Install the resulting package globally:

```
npm install -g ./dist/npm/codex-acp-gpt55-0.11.1-gpt55.1.tgz
```

The package name is `codex-acp-gpt55`, but it installs the `codex-acp` binary so existing ACP client configuration can keep using `codex-acp`.

This branch also enriches ACP text prompts that contain `$skill-name` with Codex's structured `skill` input item when the skill is known, so Codex can inject the selected skill instructions instead of relying only on model-side name resolution.

If local Cargo downloads are unreliable, build the macOS package in GitHub Actions instead:

```
gh workflow run "Build GPT-5.5 macOS Package"
gh run download --name codex-acp-gpt55-darwin-arm64
./script/install-gpt55-tarball ./codex-acp-gpt55-0.11.1-gpt55.1-darwin-arm64.tgz
```

## License

Apache-2.0
