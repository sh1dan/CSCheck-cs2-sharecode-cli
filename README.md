# CSCheck CS ShareCode CLI

A small CLI that gets Counter-Strike (CS2/CS:GO) demo download links from share codes.
This tool is extracted and adapted from the [CS Demo Manager](https://github.com/akiver/cs-demo-manager) project.

## Features

- Get **full match information** from a CS:GO/CS2 share code
- Get **only the demo URL** (for scripts/bots)
- Output in **human-readable** or **JSON** format

## Prerequisites

- Node.js 18 or higher
- Steam must be running and logged in
- Counter-Strike must be **closed** while you run the tool

## Install dependencies

From the project directory:

```bash
npm install
```

## Build (Windows)

This will compile TypeScript and copy the native helper binary and DLLs into `dist/`:

```bash
npm run build:win
```

## Usage

From the project root:

```bash
node dist/index.js <sharecode>
```

### Full info (default)

```bash
node dist/index.js CSGO-xxxxx-xxxxx-xxxxx-xxxxx-xxxxx
```

### Explicit `info` command

```bash
node dist/index.js info CSGO-xxxxx-xxxxx-xxxxx-xxxxx-xxxxx
```

### Demo URL only

```bash
node dist/index.js demo-url CSGO-xxxxx-xxxxx-xxxxx-xxxxx-xxxxx
```

### JSON output

```bash
node dist/index.js info CSGO-xxxxx-xxxxx-xxxxx-xxxxx-xxxxx --json
```

### Verbose

```bash
node dist/index.js info CSGO-xxxxx-xxxxx-xxxxx-xxxxx-xxxxx --verbose
```

## Global install (optional)

You can also install it globally so you can call it as a real CLI:

```bash
npm install -g .
```

Then:

```bash
my-cs-sharecode info CSGO-xxxxx-xxxxx-xxxxx-xxxxx-xxxxx
```

