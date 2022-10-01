### Prerequisites
- The CI workflow expects a default branch called ``main``.  
Generating a repo from this template repo creates ``main`` automatically (see [Setup](https://github.com/agaertner/bhm-module-template/wiki#setup)).

### Setup

#### Creating a brand new module using this workflow template

1. Click *[Use this template](https://github.com/agaertner/bhm-module-template/generate)* to create a module repo.
2. Clone your newly created repo locally
3. Add a start version tag
    ```
    git tag v0.0.1
    git push origin --tags
    ```

4. Check that the tag version matches your module's version in ``./src/manifest.json``.

5. Create a new branch eg. ``dev``.
    ```
    git checkout -b <branch-name>
    git push --set-upstream origin <branch-name>
    ```
6. Finally, create a branch protection rule for ``main`` that forbids pushes without PR (optional, but highly recommended).
    ```
    <your repo> -> Settings -> Branches -> Branch Protection Rules -> Add rule
    ```

#### Converting existing modules to this workflow template

1. Click *[Use this template](https://github.com/agaertner/bhm-module-template/generate)* to create a module repo.
2. Clone your newly created repo locally
3. Copy your module project files to ``./src/``
4. Make sure the following paths are correct and the files exist:
    ```
    ./src/Properties/AssemblyInfo.cs
    ./src/manifest.json
    ./src/<module>.csproj
    ```
5. Add a start version tag **greater or equal** to what the current release of your module is ([bhud-pkgs](https://github.com/blish-hud/bhud-pkgs))
    ```
    git tag v<module-version>
    git push origin --tags
    ```

7. Check that the tag version matches your module's version in ``./src/manifest.json``.

8. Create a new development branch eg. ``dev``.
    ```
    git checkout -b <branch-name>
    git push --set-upstream origin <branch-name>
    ```

9. Finally, create a branch protection rule for ``main`` that forbids pushes without PR (optional, but highly recommended).
    ```
    <your repo> -> Settings -> Branches -> Branch Protection Rules -> Add rule
    ```

### Your workflow

- Personal work or PR contributions should go to another development branch first eg. ``dev``.
- Only when work is considered release-ready manually make a PR to ``main``.

### Version Bumping
- GitVersion follows ``Major.Minor.Patch.Tag`` version scheme as defined in [GitVersion.yml](https://github.com/agaertner/bhm-module-template/blob/main/GitVersion.yml).
- A module's ``manifest.json`` will only use ``Major.Minor.Patch``.
- A projects ``AssemblyInfo.cs`` will use ``Major.Minor.Patch.Tag``.
- Commits can be prefixed with keywords to bump ``Major.Minor.Patch`` ([Conventional Commits](https://www.conventionalcommits.org/)):  
    For major: [^(BREAKING\sCHANGE)(\([\w\s-]*\))?:](https://regexr.com/6v7cc)  
    For minor: [^(feat)(\([\w\s-]*\))?:](https://regexr.com/6v7c6)  
    For patch: [^(build|chore|ci|docs|fix|perf|refactor|revert|style|test)(\([\w\s-]*\))?:](https://regexr.com/6v7bt)  
    No bump: [^((.+)?\((none|skip|nobump)\):)](https://regexr.com/6v7cl)
- If a commit does **not** contain a bump prefix message it increments just the tag part of the version.

### Automatic actions

#### Staging

- On any pull request changes: 
    1. Creates an artifact as ``<namespace>.<version>-pr.<number>.bhm`` to quickly download and test before merging.

#### Deployment

- On **merged PRs** to ``main``: 
    1. Bumps the version in  ``src/manifest.json`` (if major/minor/patch increment) and ``src/Properties/AssemblyInfo.cs``
    2. Builds and uploads a release with tag ``v<version>`` as ``<namespace>.<version>.bhm``
