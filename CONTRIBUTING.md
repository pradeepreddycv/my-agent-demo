# Contributing to My Agent Demo

Thank you for considering contributing to this project! We welcome contributions of all kinds, including bug fixes, new features, documentation improvements, and more.

## Getting Started

1. **Fork the repository** – Click the "Fork" button at the top right of the repository page.
2. **Clone your fork** –
   ```bash
   git clone https://github.com/<your-username>/my-agent-demo.git
   cd my-agent-demo
   ```
3. **Create a new branch** – Use a descriptive name for your branch:
   ```bash
   git checkout -b <branch-name>
   ```
4. **Make your changes** – Follow the guidelines below.
5. **Run tests (if any)** – Ensure everything still works.
6. **Commit your changes** – Write clear, concise commit messages.
7. **Push to your fork** –
   ```bash
   git push origin <branch-name>
   ```
8. **Open a Pull Request** – Provide a description of what you changed and why.

## Code Style

- Use **Python 3.8+** syntax.
- Follow PEP 8 style guidelines. You can run `flake8` or `black` to format your code.
- Keep line length to 88 characters (or follow your formatter's defaults).
- Write docstrings for all public functions and classes using the Google style.

## Commit Messages

- Use the present tense (e.g., "Add feature X" not "Added feature X").
- Keep the subject line under 50 characters.
- Separate subject from body with a blank line.
- Explain *what* and *why* in the body if the change is not obvious.

## Pull Request Guidelines

- **One logical change per PR** – This makes review easier.
- Include a clear title and description.
- Reference any related issues using `closes #<issue-number>`.
- Ensure all tests pass (`pytest` is used if the project includes tests).
- If you add new functionality, include appropriate tests.

## Reporting Issues

- Search existing issues first.
- If you find a bug, open an issue with:
  - A clear title.
  - Steps to reproduce.
  - Expected vs. actual behavior.
  - Any relevant environment details.

## License

By contributing, you agree that your contributions will be licensed under the same license as the project (see `LICENSE`).

---

Happy coding!