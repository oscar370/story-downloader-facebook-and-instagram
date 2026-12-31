# Story Downloader - Facebook & Instagram

A user script to download **stories (videos & images)** from Facebook and Instagram

## Install

[Install directly from GreasyFork](https://greasyfork.org/en/scripts/507431-story-downloader-facebook-and-instagram)

[Or use the file in release](https://github.com/oscar370/story-downloader-facebook-and-instagram/releases/latest/download/script.user.js)

**Features**:

- Works on Facebook and Instagram web
- Downloads stories in one click
- Automatically detects videos and images
- Lightweight and open-source

## Development

### Requirements

- Node.js & bun

### Steps

Clone repository:

```bash
git clone https://github.com/oscar370/story-downloader-facebook-and-instagram.git
```

Install dependencies

```bash
bun i
```

Start the script in development mode

```bash
bun dev
```

The script will be created inside `dist`, copy it to Tampermonkey.

### Release

The version lives only in `package.json`. Don't edit it or create tags by hand.

With your changes committed on an up-to-date `main`, run one of these:

```bash
bun pm version patch # 2.2.2 -> 2.2.3
bun pm version minor # 2.2.2 -> 2.3.0
bun pm version major # 2.2.2 -> 3.0.0
```

This builds the script, updates the version, creates the commit and the tag, and pushes both. GitHub Actions then creates a **draft** release, which must be reviewed and published manually.

If it fails with `Git tag failed`, the tag already exists. Nothing was pushed, but the version commit was created locally. Check that it is the last commit with `git log -1` and undo it:

```bash
git reset --hard HEAD~1
```
