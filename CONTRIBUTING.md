# Contributing to Magento2 Helm Chart

Thank you for your interest in contributing to the Magento2 Helm Chart project! This document provides guidelines and instructions for contributing.

## Table of Contents

- [Code of Conduct](#code-of-conduct)
- [Getting Started](#getting-started)
- [How to Contribute](#how-to-contribute)
- [Development Setup](#development-setup)
- [Submitting Changes](#submitting-changes)
- [Reporting Bugs](#reporting-bugs)
- [Suggesting Enhancements](#suggesting-enhancements)
- [Coding Standards](#coding-standards)
- [Testing](#testing)
- [Documentation](#documentation)

## Code of Conduct

This project and everyone participating in it is governed by our [Code of Conduct](CODE_OF_CONDUCT.md). By participating, you are expected to uphold this code. Please report unacceptable behavior through the project's issue tracker.

## Getting Started

1. Fork the repository on GitHub
2. Clone your fork locally:
   ```bash
   git clone https://github.com/YOUR-USERNAME/magento-helm-chart.git
   cd magento-helm-chart
   ```
3. Add the upstream repository:
   ```bash
   git remote add upstream https://github.com/ORIGINAL-OWNER/magento-helm-chart.git
   ```

## How to Contribute

### Types of Contributions

We welcome various types of contributions:

- **Bug fixes**: Fix issues reported in the issue tracker
- **Feature enhancements**: Add new features or improve existing ones
- **Documentation**: Improve or add documentation
- **Testing**: Add or improve tests
- **Examples**: Provide example configurations or use cases
- **Performance improvements**: Optimize chart performance or resource usage

### Before You Start

1. Check if an issue already exists for what you want to work on
2. If not, create an issue to discuss your proposed changes
3. Wait for feedback from maintainers before starting significant work
4. Assign the issue to yourself or comment that you're working on it

## Development Setup

### Prerequisites

- [Helm](https://helm.sh/) 3.x or later
- [Kubernetes](https://kubernetes.io/) cluster (local or remote)
- [kubectl](https://kubernetes.io/docs/tasks/tools/) configured
- Basic understanding of Kubernetes and Helm charts

### Local Development

1. Make your changes to the chart files
2. Validate the chart syntax:
   ```bash
   helm lint .
   ```
3. Test template rendering:
   ```bash
   helm template magento . -f values.yaml
   ```
4. Deploy to a test cluster:
   ```bash
   helm upgrade -i -f values.yaml --create-namespace -n magento-test magento .
   ```

## Submitting Changes

### Pull Request Process

1. Create a new branch for your changes:
   ```bash
   git checkout -b feature/your-feature-name
   ```

2. Make your changes following our [Coding Standards](#coding-standards)

3. Commit your changes with clear, descriptive commit messages:
   ```bash
   git commit -m "Add feature: description of your changes"
   ```

4. Update documentation if needed (README.md, values.yaml comments, etc.)

5. Push to your fork:
   ```bash
   git push origin feature/your-feature-name
   ```

6. Open a Pull Request against the `main` branch

### Pull Request Guidelines

- **Title**: Use a clear, descriptive title
- **Description**: Explain what changes you made and why
- **Reference Issues**: Link related issues using `Fixes #123` or `Relates to #123`
- **Testing**: Describe how you tested your changes
- **Screenshots**: Include screenshots for UI changes if applicable
- **Breaking Changes**: Clearly mark any breaking changes

### Commit Message Format

Follow conventional commits format:

```
<type>: <subject>

<body>

<footer>
```

Types:
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `refactor`: Code refactoring
- `test`: Adding or updating tests
- `chore`: Maintenance tasks

Example:
```
feat: add support for custom TLS certificates

Added configuration options to use custom TLS certificates
instead of cert-manager generated ones.

Fixes #123
```

## Reporting Bugs

### Before Submitting a Bug Report

1. Check the [existing issues](../../issues) to avoid duplicates
2. Verify you're using the latest version of the chart
3. Collect relevant information about your environment

### Bug Report Template

When creating a bug report, include:

- **Description**: Clear description of the bug
- **Steps to Reproduce**: Detailed steps to reproduce the issue
- **Expected Behavior**: What you expected to happen
- **Actual Behavior**: What actually happened
- **Environment**:
  - Helm version
  - Kubernetes version
  - Chart version
  - Cloud provider (if applicable)
- **Configuration**: Relevant parts of your `values.yaml`
- **Logs**: Error messages or relevant logs
- **Screenshots**: If applicable

## Suggesting Enhancements

### Enhancement Request Template

When suggesting an enhancement:

- **Use Case**: Describe the use case or problem
- **Proposed Solution**: Describe your proposed solution
- **Alternatives**: Describe alternatives you've considered
- **Additional Context**: Any other context or screenshots

## Coding Standards

### Helm Chart Standards

1. **Values File**:
   - Use clear, descriptive names for values
   - Add comments explaining each value
   - Group related values together
   - Provide sensible defaults

2. **Templates**:
   - Use consistent indentation (2 spaces)
   - Add comments for complex logic
   - Use named templates for reusable components
   - Follow Kubernetes naming conventions

3. **Labels and Annotations**:
   - Use standard Kubernetes labels
   - Include `app.kubernetes.io/*` labels
   - Add meaningful annotations

4. **Resource Limits**:
   - Always define resource requests and limits
   - Provide reasonable defaults
   - Allow customization through values

### YAML Style

- Use 2 spaces for indentation
- Use lowercase for keys
- Use camelCase for multi-word keys
- Align values for readability
- Add blank lines between major sections

### Example

```yaml
# Good
magento:
  enabled: true
  replicaCount: 1
  image:
    repository: custom/magento
    tag: "2.4.7-p6"
    pullPolicy: IfNotPresent

# Bad
magento:
  Enabled: true
  replica_count: 1
  Image:
    repository: custom/magento
    Tag: 2.4.7-p6
```

## Testing

### Manual Testing

Before submitting a PR, test your changes:

1. **Syntax validation**:
   ```bash
   helm lint .
   ```

2. **Template rendering**:
   ```bash
   helm template magento . -f values.yaml
   ```

3. **Deployment test**:
   ```bash
   helm upgrade -i -f values.yaml --create-namespace -n test magento .
   ```

4. **Verify resources**:
   ```bash
   kubectl get all -n test
   kubectl logs -n test deployment/magento
   ```

5. **Clean up**:
   ```bash
   helm uninstall magento -n test
   kubectl delete namespace test
   ```

### Test Different Scenarios

- Test with different values configurations
- Test with minimal configuration
- Test with all features enabled
- Test upgrade scenarios

## Documentation

### When to Update Documentation

Update documentation when you:
- Add new features or configuration options
- Change existing behavior
- Fix bugs that affect documented behavior
- Add new examples or use cases

### Documentation Guidelines

- Keep documentation up-to-date with code changes
- Use clear, concise language
- Provide examples where helpful
- Update the CHANGELOG.md for significant changes
- Add comments to values.yaml for new options

## Questions?

If you have questions:
1. Check existing [issues](../../issues) and [pull requests](../../pulls)
2. Review the [README.md](README.md)
3. Open a new issue with the `question` label

## License

By contributing, you agree that your contributions will be licensed under the same license as the project.

## Acknowledgments

Thank you for contributing to make this project better!

---

**Note**: This is a living document. If you have suggestions for improving this guide, please open an issue or submit a pull request.
