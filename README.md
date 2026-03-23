# Forge

Research codebases with AI. Ask questions about any GitHub repository and get comprehensive answers with code examples and citations.

## Credits

This project is inspired by and built on top of [btca (better-context)](https://github.com/davis7dotsh/better-context) - a brilliant tool for managing local code resources. Forge is essentially a wrapper around btca's resource management that adds:

- **AI-powered research** - Uses [OpenCode](https://opencode.ai) to spawn research agents that explore codebases
- **Auto resource selection** - LLM automatically picks which codebases are relevant to your question
- **LLM-assisted package discovery** - Just say `forge add zod` and it finds the right GitHub repo
- **Ephemeral sessions** - Research sessions are cleaned up automatically, keeping your history tidy

## Prerequisites

- [Bun](https://bun.sh) runtime
- [OpenCode](https://opencode.ai) CLI installed and configured

## Installation

### Quick Install

```bash
# Download forge to your local bin
curl -fsSL https://raw.githubusercontent.com/Sebastian-Prisacariu/forge/main/forge -o ~/.local/bin/forge
chmod +x ~/.local/bin/forge
```

### Manual Install

```bash
# Clone the repo
git clone https://github.com/Sebastian-Prisacariu/forge.git
cd forge

# Copy to your PATH
cp forge ~/.local/bin/forge
chmod +x ~/.local/bin/forge
```

### Verify Installation

```bash
forge --help
```

## Usage

### Ask Questions (Auto-selects Resources)

```bash
# Forge automatically picks relevant codebases
forge "how to handle errors in Effect"
forge "Layer patterns in Effect-TS"
forge "Next.js API routes with tRPC"
```

### Research Specific Resources

```bash
# Target a specific codebase
forge research effect "how does Schema.decode work"
forge research nextjs "app router middleware"
```

### Add Resources

```bash
# LLM finds the right GitHub repo
forge add zod
forge add "react query"
forge add tanstack-router

# Or add a direct URL
forge add https://github.com/colinhacks/zod

# Add specific versions
forge add effect --branch v3.0 --name effect-v3
```

### Manage Resources

```bash
# List all configured resources
forge list

# Update all resources to latest
forge update

# Update specific resource
forge update effect

# Clean up bloat (node_modules, dist, etc.)
forge clean
```

### Configure Default Model

```bash
# Show current default model
forge model

# List common models
forge model list

# Set default model for research
forge model set anthropic/claude-sonnet-4-5

# Clear default (use OpenCode's default)
forge model clear
```

### Research Options

```bash
# Search all resources
forge --all "dependency injection patterns"

# Override model for a single query
forge --model anthropic/claude-opus-4-5 "complex architectural question"

# Custom timeout (default: 5min, max: 30min)
forge --timeout 10 "complex architectural question"
```

## How It Works

1. **Resource Management**: Forge uses btca's config format (`~/.config/btca/btca.config.jsonc`) to track GitHub repositories as local resources.

2. **Auto-Selection**: When you ask a question, an LLM analyzes it and selects which codebases are relevant.

3. **Research Agent**: OpenCode spawns a research agent that:
   - Uses glob patterns to find relevant files
   - Searches code with grep
   - Reads and analyzes source code
   - Returns comprehensive answers with citations

4. **Ephemeral Sessions**: Research sessions are automatically cleaned up to keep your OpenCode history tidy.

## Configuration

Resources are stored in `~/.config/btca/btca.config.jsonc`:

```jsonc
{
  "resources": [
    {
      "type": "git",
      "name": "effect",
      "url": "https://github.com/Effect-TS/effect",
      "branch": "main",
      "searchPath": "packages",
      "specialNotes": "Functional programming library for TypeScript"
    }
  ]
}
```

Cloned repositories are stored in `~/.local/share/btca/resources/`.

## Environment Variables

- `OPENCODE_SERVER` - Custom OpenCode server URL (default: `http://127.0.0.1:4096`)

## License

MIT
