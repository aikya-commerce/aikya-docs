# IDE and Development Environment Standards

## 1. Purpose

This document defines the minimum development environment and recommended tools for contributing to the AIKYA Commerce project. The goal is to keep local development consistent across services and contributors.

These are project standards and recommendations. Install tools when they are needed by the implementation phase; not every supporting tool is required on day one.

## 2. Minimum requirements

| Component | Requirement | Notes |
|---|---|---|
| Operating system | Windows 10/11, macOS, or Linux | Use a supported 64-bit environment |
| Java Development Kit | JDK 21 (LTS) | Use the same major version across local development and CI |
| Build tool | Apache Maven | Use the Maven Wrapper in a repository when one is provided |
| Version control | Git | Required for branch and commit workflows |
| Source hosting | GitHub | AIKYA Commerce repositories are hosted in the `aikya-commerce` organization |
| IDE/editor | VS Code or IntelliJ IDEA Community | VS Code is the recommended primary workspace |
| API testing | REST Client extension or an equivalent API client | Used to exercise HTTP endpoints |

## 3. IDE recommendations

### 3.1 Visual Studio Code

VS Code is the recommended primary workspace for working across the AIKYA Commerce multi-repository project.

Install the following extensions or extension packs:

| Extension / pack | Purpose |
|---|---|
| Extension Pack for Java | Java language support, debugging, testing, and Maven/Gradle integration |
| Spring Boot Extension Pack | Spring Boot development support, Initializr, and Boot Dashboard |
| GitLens | Git history, blame, and repository insights |
| Docker | Work with container images and containers |
| REST Client | Send HTTP requests from request files |
| Red Hat YAML | YAML editing and validation |
| GitHub Pull Requests | Work with GitHub pull requests from VS Code |
| GitHub Actions | View and work with GitHub Actions workflows |
| SonarQube for IDE | Identify code-quality issues while editing |
| EditorConfig | Apply shared editor formatting conventions |
| Markdown All in One | Edit and navigate project documentation |
| OpenAI Codex | Optional AI-assisted development |
| Claude Code | Optional AI-assisted development |

**Avoid duplicate extensions.** The Java and Spring extension packs already include supporting extensions. Do not install separate extensions that duplicate functionality already provided by an installed pack unless a specific requirement justifies it.

AI coding assistants are optional. Review generated code, tests, commands, and configuration before accepting changes. Never provide secrets, credentials, tokens, or private keys to an AI assistant.

### 3.2 IntelliJ IDEA Community

IntelliJ IDEA Community is an acceptable alternative or complementary IDE for Java development. Use the IDE's Java and Maven support and configure the project to use JDK 21.

VS Code is the recommended primary workspace when working across all AIKYA repositories. Contributors may use either IDE, provided they follow the same Java, Maven, Git, and project conventions.

## 4. Java configuration

Install JDK 21 and configure `JAVA_HOME` to point to the JDK installation directory. Ensure the JDK's `bin` directory is available on `PATH`.

Verify the installation in a new terminal:

```powershell
java -version
javac -version
echo $env:JAVA_HOME
```

The Java runtime and compiler should report version 21.

## 5. Maven configuration

Install Apache Maven if the project is not using a Maven Wrapper. Configure `MAVEN_HOME` (or `M2_HOME`, where required by the environment) and add Maven's `bin` directory to `PATH`.

Verify:

```powershell
mvn -version
```

When a repository includes Maven Wrapper files (`mvnw`, `mvnw.cmd`, and `.mvn/wrapper`), prefer the wrapper so that the project selects its intended Maven version:

```powershell
.\mvnw.cmd -version
```

## 6. Git and GitHub

- Use Git for local version control.
- Use GitHub for remote repositories, pull requests, and code review.
- Confirm the remote URL points to the intended repository in the `aikya-commerce` organization.
- Keep commits focused and use descriptive commit messages.
- Create feature or fix branches rather than committing implementation work directly to `main`.
- Submit pull requests to `main` and review changes before merging.

Suggested branch prefixes:

| Prefix | Use |
|---|---|
| `feature/` | New functionality |
| `fix/` | Bug fixes |
| `hotfix/` | Urgent production fixes |
| `docs/` | Documentation-only changes |
| `refactor/` | Code restructuring without intended behavior change |
| `chore/` | Build, tooling, or maintenance work |

Example:

```text
feature/add-user-registration
fix/cart-quantity-validation
docs/update-local-setup
```

## 7. Supporting tools introduced by project phase

The following tools are not all prerequisites for the initial IDE setup. Add them when the corresponding project capability is introduced.

| Tool | When it is needed |
|---|---|
| Docker Desktop or Docker Engine | When building or running containerized services and dependencies |
| Kafka tooling | When implementing and testing event-driven messaging |
| Database client | When a service's database is introduced |
| Additional API client | If REST Client does not meet a testing need |
| Centralized logging/metrics tools | When observability infrastructure is introduced |

Use the versions and configuration documented by the relevant service or infrastructure documentation.

## 8. Network and VPN

A VPN is not a standard requirement for local AIKYA Commerce development. Use one only if a specific corporate network, private resource, or organizational policy requires it.

## 9. Environment readiness checklist

Before starting development, verify:

- [ ] JDK 21 is installed and selected.
- [ ] `JAVA_HOME` points to JDK 21.
- [ ] `java -version` and `javac -version` report version 21.
- [ ] Maven is installed, or the repository's Maven Wrapper is available.
- [ ] Git is installed and configured.
- [ ] GitHub access to the required AIKYA Commerce repositories is available.
- [ ] VS Code or IntelliJ IDEA is installed.
- [ ] The relevant Java and Spring development support is enabled in the IDE.
- [ ] The repository can be cloned, built, and tested using its documented instructions.

## 10. Maintenance

- Keep this document aligned with the Java and build-tool versions adopted by the project.
- Update extension recommendations when the team's workflow changes.
- Prefer repository-specific setup instructions when a service has additional requirements.
- Do not add infrastructure tools as mandatory prerequisites before the project actually needs them.
