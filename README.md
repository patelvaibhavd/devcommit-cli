# devcommit 🚀

**devcommit** is an AI-powered Conventional Commit message generator that understands your code changes.

## ✨ Features

- **Conventional Commits**: Automatically chooses the right type (`feat`, `fix`, `docs`, etc.).
- **Smart Scoping**: Infers the scope from your file changes.
- **Shell Integration**: Designed to be used in shell scripts and aliases.
- **AI-Powered**: Supports multiple agents including **OpenAI**, **Anthropic**, **Google Gemini**, and **Groq**.

## 🛠 Configuration

Before using `devcommit`, you need to set up your environment variables.

1.  **Create an `.env` file** in the project root:
    ```bash
    cp .env.example .env
    ```
2.  **Edit the `.env` file** with your preferred provider and API key:
    ```env
    DEVCOMMIT_PROVIDER=groq # or openai, anthropic, google
    GROQ_API_KEY=your_key_here
    ```

## 🛠 Installation

### From npm (Recommended)
```bash
npm install -g devcommit-cli
```

### From Source (Development)
```bash
# Clone the repo and install dependencies
npm install
npm run build
npm link
```

Now you can use `devcommit` anywhere!

## 🚀 Usage Examples

### Header Only
Generate only the conventional commit header.
```bash
devcommit --short
```

### Force Fix Type
Force the generator to use 'fix' as the type.
```bash
devcommit --type fix
```

### Interactive Confirmation
Review and edit the message before it is committed.
```bash
devcommit --confirm
```

## 🔥 Pro Tip: Alias Setup

Add these to your `.zshrc`, `.bashrc`, or `.fish` config for maximum speed:

```bash
# Full commit with AI-generated body
alias gca='git commit -m "$(devcommit)"'

# Short header-only commit
alias gcs='git commit -m "$(devcommit --short)"'

# Force fix type for quick bug fixes
alias gcf='git commit -m "$(devcommit --type fix)"'
```

### How it works
The `devcommit` CLI is designed for shell interpolation. It sends progress logs (e.g., "Reading staged changes...") to `stderr` and only the final commit message to `stdout`. This ensures that `$(devcommit)` captures nothing but the commit text.

---
Built with ❤️ for developers.
