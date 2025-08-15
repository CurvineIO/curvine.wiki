# Contribute convention
To make the project more standardized and ensure commit message traceability, we have implemented normalization constraints for issue submissions and commit messages. Commit messages must be associated with an issue ID.

## commit message

    type: commit message ($issueid)

Where type can be:
- `feat`:     New feature
- `fix`:     Bug fix
- `docs`:     Documentation updates
- `style`:    Code style changes (no logic changes)
- `refactor`: Code refactoring
- `perf`:    Performance optimization
- `test`:   Test related
- `chore`:  Build process or auxiliary tool changes
- `ci`:   CI/CD related
- `build`:  Build system or external dependency changes
- `revert`:  Revert commit


## Pull Request Title
It is also recommended that you adhere to the conventions for the PR title and commit message, as this will help us track changes more easily. You can directly modify current pull request title through the Pull Request WebPage Edit button without needing to create a new one.


More commit specification and how to debug the commit message format reference: https://github.com/CurvineIO/curvine/blob/main/COMMIT_CONVENTION.md