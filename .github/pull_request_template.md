## Description

<!-- Provide a brief description of the changes in this PR -->

## Type of Change

<!-- Mark the relevant option with an "x" -->

- [ ] Bug fix (non-breaking change which fixes an issue)
- [ ] New feature (non-breaking change which adds functionality)
- [ ] Breaking change (fix or feature that would cause existing functionality to not work as expected)
- [ ] Documentation update
- [ ] Refactoring (no functional changes)
- [ ] Performance improvement
- [ ] Dependency update
- [ ] Configuration change

## Related Issues

<!-- Link related issues using keywords like "Fixes #123", "Closes #456", "Relates to #789" -->

Fixes #

## Changes Made

<!-- Describe the changes you made in detail -->

-
-
-

## Motivation and Context

<!-- Why is this change required? What problem does it solve? -->

## Breaking Changes

<!-- If this PR introduces breaking changes, describe them here -->
<!-- Include migration steps if applicable -->

- [ ] This PR introduces breaking changes
- [ ] Migration guide has been provided

**Breaking changes details:**
<!-- Describe breaking changes and migration path -->

## Testing

### How Has This Been Tested?

<!-- Describe the tests you ran to verify your changes -->

- [ ] Helm lint
- [ ] Template rendering (`helm template`)
- [ ] Deployment to test cluster
- [ ] Manual testing
- [ ] Other (please describe):

### Test Environment

- Helm version:
- Kubernetes version:
- Platform:

### Test Configuration

<!-- Paste relevant test values.yaml used for testing -->

```yaml
# Test configuration
```

### Test Results

<!-- Describe the test results and any relevant output -->

```
# Paste test output here
```

## Screenshots

<!-- If applicable, add screenshots to help explain your changes -->

## Checklist

<!-- Mark completed items with an "x" -->

### Code Quality

- [ ] My code follows the project's coding standards
- [ ] I have performed a self-review of my own code
- [ ] I have commented my code, particularly in hard-to-understand areas
- [ ] My changes generate no new warnings or errors
- [ ] I have checked for and removed any debugging code

### Documentation

- [ ] I have updated the documentation accordingly
- [ ] I have updated the README.md if needed
- [ ] I have updated the values.yaml comments
- [ ] I have updated the CHANGELOG.md
- [ ] Any new configuration options are documented

### Testing

- [ ] I have tested this change locally
- [ ] I have added tests that prove my fix is effective or that my feature works
- [ ] New and existing unit tests pass locally with my changes
- [ ] I have tested with different values configurations

### Helm Chart Specific

- [ ] Chart version has been bumped (if needed)
- [ ] Template indentation is correct (2 spaces)
- [ ] All new parameters have default values
- [ ] Labels follow Kubernetes conventions
- [ ] Resource limits and requests are defined
- [ ] Security contexts are properly configured

### Dependencies

- [ ] I have updated chart dependencies if needed
- [ ] I have tested with the new dependencies
- [ ] Dependencies are from trusted sources

### Backwards Compatibility

- [ ] This change is backwards compatible
- [ ] OR migration documentation has been provided
- [ ] OR this is clearly marked as a breaking change

## Upgrade Notes

<!-- If this PR requires special steps during upgrade, describe them here -->

```bash
# Example upgrade steps
helm upgrade magento . -f values.yaml
```

## Deployment Notes

<!-- Any special deployment considerations? -->

## Additional Notes

<!-- Any additional information that reviewers should know -->

## Reviewer Notes

<!-- @maintainers: Please pay special attention to... -->

---

## Post-Merge Checklist

<!-- For maintainers - complete after merging -->

- [ ] Release notes updated
- [ ] Documentation site updated (if applicable)
- [ ] Announcement made (if significant change)
- [ ] Related issues closed
