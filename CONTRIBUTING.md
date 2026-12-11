# Contributing to JobTrack

Thanks for considering a contribution!

## Before you start

- Read the root [README](README.md) and follow the local setup instructions.
- Check existing issues and pull requests to avoid duplicate work.
- For a large change, open an issue first to discuss the approach.

## Development workflow

1. Fork the repository.
2. Create a focused branch:

   ```bash
   git checkout -b feat/short-description
   ```

3. Make your change inside `New folder/` when working on the application.
4. Run the relevant checks:

   ```bash
   cd "New folder"
   npm install
   npm run build
   ```

   If you change backend behavior, also test the affected API routes with a configured MongoDB instance.

5. Commit with a clear message:

   ```bash
   git add .
   git commit -m "feat: describe the change"
   ```

6. Push your branch and open a pull request.

## Pull request checklist

- [ ] The change has a clear purpose and description.
- [ ] The UI remains usable on common screen sizes (when applicable).
- [ ] I ran the relevant build or tests.
- [ ] I did not commit `.env`, credentials, tokens, or personal user data.
- [ ] I included screenshots for visible UI changes, when useful.

## Reporting bugs

When opening an issue, include:
- What you expected to happen
- What actually happened
- Steps to reproduce the problem
- Relevant browser/Node.js version and error output

Please remove secrets and personal information from logs before sharing them.

## Code of conduct

Be respectful, constructive, and welcoming. Critique code and ideas, not people.
