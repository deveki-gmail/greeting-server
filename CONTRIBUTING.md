# Contributing to the Greeting Server Project

Thank you for considering contributing to this project! We welcome contributions of all kinds – bug reports, feature suggestions, documentation improvements, and code changes.

## Getting Started

1. **Fork the repository** – Click the "Fork" button at the top right of the repository page.
2. **Clone your fork** –
   ```bash
   git clone https://github.com/<your-username>/greeting-server.git
   cd greeting-server
   ```
3. **Create a new branch** – Use a descriptive name for your branch, e.g.
   ```bash
   git checkout -b feature/add-new-greeting
   ```
4. **Make your changes** – Follow the coding style used in the existing code (Java 17, Spring Boot). Ensure the project builds and tests pass.
5. **Run the tests** –
   ```bash
   ./mvnw test
   ```
6. **Commit your changes** – Write clear commit messages.
   ```bash
   git add .
   git commit -m "Add new greeting endpoint"
   ```
7. **Push to your fork** –
   ```bash
   git push origin feature/add-new-greeting
   ```
8. **Open a Pull Request** – Go to the original repository and open a PR from your branch. Provide a concise description of what the PR does and reference any related issues.

## Code Style & Guidelines

- Use **Java 17** and **Spring Boot** conventions.
- Follow the existing package structure (`com.example.greeting.server`).
- Keep methods short and focused; extract reusable logic into separate classes when appropriate.
- Include unit tests for new functionality (see existing tests in `src/test/java`).
- Format code using the project's Maven formatter plugin (run `./mvnw spotless:apply`).

## Documentation

- Update `README.md` if your changes affect how the project is built, run, or used.
- Add Javadoc comments for public classes and methods.

## Issues

- Search existing issues before opening a new one.
- When filing a bug, include steps to reproduce, expected behavior, and actual behavior.
- For feature requests, describe the problem being solved and any relevant design considerations.

## Pull Request Checklist

- [ ] Code builds with `./mvnw clean package`.
- [ ] All tests pass (`./mvnw test`).
- [ ] New functionality is covered by unit tests.
- [ ] Documentation is updated where needed.
- [ ] Follows the code style guidelines.

## Community

We aim to maintain a welcoming and inclusive environment. Please be respectful and constructive in all communications.

---

*This file was added to provide guidance for contributors. If you have suggestions for improvement, feel free to submit a PR.*