# Publishing Guide 🚀

This guide explains how to publish **devcommit-cli** to npm and GitHub so others can use it.

## 1. Publish to GitHub (Source Code)

GitHub is where your code lives and where people can contribute or report issues.

1.  **Create a new repository** on GitHub named `devcommit`.
2.  **Link your local repo** to GitHub:
    ```bash
    git remote add origin https://github.com/your-username/devcommit.git
    git branch -M main
    git push -u origin main
    ```

## 2. Publish to npm (CLI Tool)

npm is where users will download and install your tool using `npm install -g devcommit-cli`.

### Prerequisites
- An account on [npmjs.com](https://www.npmjs.com/signup).
- Verified email address for your npm account.

### Steps to Publish

1.  **Login to npm** from your terminal:
    ```bash
    npm login
    ```
2.  **Verify the Package Name**:
    The name in `package.json` is set to `devcommit-cli`. If this name is already taken, you may need to change it to something unique like `@your-username/devcommit`.
3.  **Dry Run** (Optional):
    See exactly what files will be uploaded without actually publishing:
    ```bash
    npm publish --dry-run
    ```
4.  **Publish**:
    ```bash
    npm publish
    ```

---

## 3. How Users Will Use It

Once published, anyone in the world can use your tool with these simple steps:

### Installation
```bash
npm install -g devcommit-cli
```

### Setup
Users are recommended to set up a global config:
```bash
mkdir -p ~/.devcommit
echo "DEVCOMMIT_PROVIDER=groq" >> ~/.devcommit/.env
echo "GROQ_API_KEY=your_key_here" >> ~/.devcommit/.env
```

Alternatively, they can create a `.env` file in their project root.

### Execution
```bash
# Generate and commit
devcommit --confirm

# Or use aliases as mentioned in README.md
```

## 4. Releasing Updates
When you make changes and want to release a new version:

1.  **Update the version** in `package.json`:
    ```bash
    npm version patch   # 1.0.0 -> 1.0.1 (bug fixes)
    npm version minor   # 1.0.0 -> 1.1.0 (new features)
    npm version major   # 1.0.0 -> 2.0.0 (breaking changes)
    ```
2.  **Publish again**:
    ```bash
    npm publish
    ```
