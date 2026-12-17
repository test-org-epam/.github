# Contributing

This project is released under the Apache 2.0 license. Whether you want to report a bug, suggest an enhancement, or contribute code, this guide will help you get started.

## Code of Conduct

This project adheres to our [Code of Conduct](CODE_OF_CONDUCT.md). By participating, you are expected to uphold these standards. Please report any unacceptable behavior to **[TODO: contact email]**.

## Using the Issue Tracker

We use GitHub Issues to track bugs and feature requests. For general usage questions or discussions, please use **[TODO: GitHub Discussions / Slack / forum link]**.

When reporting a bug, please provide as much context as possible to speed up diagnosis—ideally including steps to reproduce and a minimal sample project.

## Reporting Security Vulnerabilities

If you discover a potential security vulnerability, **please do not disclose it publicly** or open a public issue. Instead, follow our **[TODO: Security Policy (`SECURITY.md`) / contact email]** to report it privately and responsibly.

## Code Conventions and Housekeeping

While not strictly mandatory to open a pull request, following these guidelines will help us review and merge your changes faster:

* **Code Style:** We follow the [Google Java Style Guide](https://github.io). The build enforces Checkstyle rules—run `mvn checkstyle:check` before submitting to verify compliance.
* **License Headers:** Add the Apache 2.0 license header to all new `.java` files (you can copy it from any existing source file in the repository).
* **Documentation:** Add Javadoc comments to all new public classes and public methods, including a brief summary of what the class is responsible for.
* **Tests and Pipelines:** Before requesting a review, ensure that all tests pass locally and that all CI pipelines are green.
* **Branch Maintenance:** If no one else is collaborating on your branch, please rebase it against the latest `main` branch (or the relevant target branch) before requesting a review.

## Branch Names and Commit Messages

Name your branch after the ticket identifier or short change name, and use that exact identifier as a prefix in your commit message:

```text
[ticket-name] Short description of what was done
```

Each commit message must clearly describe what exact changes were made. If additional context is needed, separate the summary line from the detailed body with a blank line.

## Working with the Code

For instructions on building the project and running the service locally, please refer to the repository's `README.md`.
