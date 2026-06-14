# Contributing to API Security Scanner

Thank you for your interest in contributing to the **API Security Scanner**! As an open-source project managed by **Shivay Bajaj**, we welcome contributions that improve scanner accuracy, UI capability, and documentation.

## Code of Conduct

Please be respectful and professional in all communications, issues, and pull requests.

## Getting Started

1. **Fork the Repository**: Create a fork of the [repository](https://github.com/IDropCoins/api-security-scanner) under your own GitHub account.
2. **Clone Locally**:
   ```bash
   git clone https://github.com/your-username/api-security-scanner.git
   cd api-security-scanner
   ```
3. **Set Up Environments**: Refer to the local setup instructions in the [README.md](README.md) to initialize backend virtual environments and install frontend packages.

## Guidelines for Code Contribution

### Backend Style
- Write Python code adhering to PEP 8 standards.
- Run linting and formatting tools before submitting code:
  - Formatting: `ruff format`
  - Linting: `pylint backend/` and `mypy backend/`
- Ensure all FastAPI endpoints have proper Pydantic schemas for request/response validation.

### Frontend Style
- Use TypeScript type guards and strict type checking.
- Clean up unused imports and structure components inside `frontend/src/components` and pages in `frontend/src/pages`.
- Ensure Vanilla CSS is used for styling to keep styling consistent with the existing layout.

### Submitting a Pull Request (PR)

1. **Create a Feature Branch**:
   ```bash
   git checkout -b feature/your-feature-name
   ```
2. **Commit Your Changes**: Keep commits atomic and write descriptive commit messages.
3. **Push to Your Fork**:
   ```bash
   git push origin feature/your-feature-name
   ```
4. **Open a PR**: Submit a pull request to the `main` branch of the upstream repository. Ensure you describe the problem solved and the tests performed.
