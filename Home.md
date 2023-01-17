### Prerequisites
- GitHub account that is logged in.
- The automated workflow actions expect a default branch called ``main`` and a development branch called ``dev`` (follow the [Setup](https://github.com/agaertner/bhm-module-template/wiki#setup)).

**Note**: The branch ``actions/version-bump`` will be checked out from latest ``dev`` and renewed each time a version bump occurs. A version bump appears as a new Pull Request: ``dev <- actions/version-bump``. When work is done said PR should be merged before making a release PR: ``main <- dev``.

### Setup

#### Creating a brand new module using this workflow template

1. Click *[Use this template](https://github.com/agaertner/bhm-module-template/generate)* to create a module repo (requires GitHub account).
2. Clone your newly created repo locally
3. Add a start version tag
    ```
    git tag v0.0.1
    git push origin --tags
    ```

4. Check that the tag version matches your module's version in ``./src/manifest.json``.

5. Create a development branch called ``dev``.
    ```
    git checkout -b dev
    git push --set-upstream origin dev
    ```

6. Finally, create a branch protection rule for ``main`` that forbids pushes without PR (optional, but highly recommended).
    ```
    <your repo> -> Settings -> Branches -> Branch Protection Rules -> Add rule
    ```

#### Converting existing modules to this workflow template

1. Click *[Use this template](https://github.com/agaertner/bhm-module-template/generate)* to create a module repo (requires GitHub account).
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

8. Create a development branch called ``dev``.
    ```
    git checkout -b dev
    git push --set-upstream origin dev
    ```

9. Finally, create a branch protection rule for ``main`` that forbids pushes without PR (optional, but highly recommended).
    ```
    <your repo> -> Settings -> Branches -> Branch Protection Rules -> Add rule
    ```

### Workflow
- Collect work on ``dev`` and create a PR for release-ready versions to ``main``.
- Pipeline: ``<feature-branch>`` -> ``dev`` -> ``main``.
- PR contributions and any intermediate work should go to ``dev`` first.
- Pushes to ``dev`` will trigger an automated follow-up PR with version bumps (see [Automatic Actions](https://github.com/agaertner/bhm-module-template/wiki#automatic-actions)) that you can merge to bump your module version.

### Version Bumping
- GitVersion follows ``Major.Minor.Patch.Tag`` version scheme as defined in [GitVersion.yml](https://github.com/agaertner/bhm-module-template/blob/main/GitVersion.yml).  
- Releases and the module's ``manifest.json`` will just use ``Major.Minor.Patch``.  
- Commits can be prefixed with keywords to bump ``Major.Minor.Patch`` ([Conventional Commits](https://www.conventionalcommits.org/)):  
    For major: [^(BREAKING\sCHANGE)(\([\w\s-]*\))?:](https://regexr.com/6v7cc)  
    For minor: [^(feat)(\([\w\s-]*\))?:](https://regexr.com/6v7c6)  
    For patch: [^(build|chore|ci|docs|fix|perf|refactor|revert|style|test)(\([\w\s-]*\))?:](https://regexr.com/6v7bt)  
    No bump: [^((.+)?\((none|skip|nobump)\):)](https://regexr.com/6v7cl)
- If a commit does **not** contain a bump prefix message it increments just the tag part of the version.

### Automatic actions

- Only commits with changes in the project directory ``src/`` will trigger an action.

#### Integration
- On pushes to ``dev``:  
    1. Checks out a new branch ``actions/version-bump`` and bumps the version in  ``src/manifest.json`` (if major/minor/patch increment) and ``src/Properties/AssemblyInfo.cs``.
    2. Creates a new PR ``dev <- actions/version-bump`` that can be merged if work is done.

#### Staging

- On pull requests: 
    1. Creates an artifact as ``<namespace>.<version>-pr.<number>.bhm`` accessible under action summary to quickly download and test before merging.

#### Deployment

- On merged PRs to ``main``:  
    1. Creates a release draft with tag ``v<version>`` and change log
    2. Builds, uploads and attaches the module as ``<namespace>.<version>.bhm`` to the release draft.
