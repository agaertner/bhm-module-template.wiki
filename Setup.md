### Setup
#### Creating a brand new module using this workflow template
1. Click *[Use this template](https://github.com/agaertner/bhm-module-template/generate)* to create a module repo.
2. Clone your newly created repo locally
3. Add a start version tag
    ```
    git tag v0.0.1
    git push origin --tags
    ```
4. Create a new branch called ``dev``
    ```
    git checkout -b dev
    git push --set-upstream origin dev
    ```
5. Finally, create a branch protection rule for ``main`` that forbids pushes without PR, even from yourself. (optional, but highly recommended)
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
6. Create a new branch called ``dev``
    ```
    git checkout -b dev
    git push --set-upstream origin dev
    ```

7. Finally, create a branch protection rule for ``main`` that forbids pushes without PR, even from yourself. (optional, but highly recommended)
    ```
    <your repo> -> Settings -> Branches -> Branch Protection Rules -> Add rule
    ```

### Your workflow**
- Personal work or PR contributions should go to ``dev`` first to trigger automatic *Version Bumps*. 
- Only when ``dev`` is considered ready for release manually make a PR from ``dev`` to ``main``.

### Automatic actions**
- On pushes to ``dev``: Bumps the version in  ``src/manifest.json`` (if major/minor/patch increment) and ``src/Properties/AssemblyInfo.cs``
- On any pull request: Creates an artifact as ``<namespace>.<version>-pr.<number>.bhm`` to quickly download and test before merging.
- On pushes to ``main``: Builds and uploads a release with tag ``v<version>`` as ``<namespace>.<version>.bhm``