# devcommit 🚀

**devcommit** is an AI-powered Conventional Commit message generator that understands your code changes.

## ✨ Features

- **Conventional Commits**: Automatically chooses the right type (`feat`, `fix`, `docs`, etc.).
- **Smart Scoping**: Infers the scope from your file changes.
- **Shell Integration**: Designed to be used in shell scripts and aliases.
- **AI-Powered**: Uses LLMs to generate meaningful context for your commits.

## 🛠 Installation

```bash
# Clone the repo and install dependencies
npm install
npm run build
npm link
```

Now you can use `devcommit` anywhere!

## 🚀 Usage

### Simple Usage
Prints the generated commit message to stdout.
```bash
devcommit
```

### With Confirmation
Interactive mode to confirm or edit the message before committing.
```bash
devcommit --confirm
```

### Flags
- `-c, --confirm`: Confirm before committing.
- `-s, --short`: Header only (no body).
- `-t, --type <type>`: Force a specific commit type (e.g., `fix`).

## 🔥 Shell Integration

### Basic Alias
Add this to your `.zshrc` or `.bashrc`:
```bash
alias gca='git commit -m "$(devcommit)"'
```

### Short Header Only
```bash
alias gcs='git commit -m "$(devcommit --short)"'
```

### Specific Type
```bash
alias gcf='git commit -m "$(devcommit --type fix)"'
```

### How it works
The CLI sends all informational logs (like "Reading staged changes...") to `stderr`, and only the final commit message to `stdout`. This allows clear shell interpolation like `$(devcommit)`.

---
Built with ❤️ for developers.
