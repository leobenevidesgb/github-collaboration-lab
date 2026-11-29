# GitHub Collaboration Lab

A sandbox for experimenting with GitHub collaboration workflows.

## Objectives

- Explore repository collaboration.
- Practice branch management.
- Understand pull request workflows.
- Validate commit authorship and signing.

## Collaboration Workflow

1. Create a feature branch.
2. Implement and commit changes.
3. Open a pull request.
4. Review the proposed changes when required.
5. Merge and clean up the feature branch.

## Pull Request Reviews

- Review requests notify designated collaborators.
- Reviews may be optional or required by repository rules.
- Required reviews must be completed before merging.

## Commit Co-authorship

GitHub supports collaborative commits through the
Co-authored-by trailer.

### Best Practices

- Attribute all actual contributors.
- Use email addresses associated with GitHub accounts.
- Preserve commit signatures.
- Integrate collaborative changes through pull requests.

## Merge Strategies

GitHub supports different strategies for integrating
pull requests into the target branch.

### Merge Commit

Preserves individual commits and creates a merge commit.

### Squash and Merge

Combines multiple commits into a single commit.

### Rebase and Merge

Replays individual commits onto the target branch,
maintaining a linear commit history.

## Code Review Suggestions

GitHub allows reviewers to suggest changes directly
within a pull request.

Suggested changes can be applied directly, creating a commit that credits both contributors.