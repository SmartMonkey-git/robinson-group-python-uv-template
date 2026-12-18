## How to use this template
To the top right-hand side of this repository, you will find a button labeled $${\color{green}Use \space this \space Template}$$. Press it and then click on ``Create a new repository``. This will copy the contents of the repository to your account.
## Robinson Group Python Template
This repo serves as a template for python projects in the [Robinson Group](https://robinsongroup.github.io/) of the BIH.
To get started copy or fork this project and follow the steps below.
## Install uv
This template uses [uv](https://docs.astral.sh/uv/) to manage Python versions, virtual environments and dependencies.
If you do not have uv installed yet, check out the [uv installation guide](https://docs.astral.sh/uv/getting-started/installation/). On macOS and Linux:

```
curl -LsSf https://astral.sh/uv/install.sh | sh
```

On Windows (PowerShell):

```
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

### Setup env
From the root of the repository execute:

```
uv sync
```

This creates a virtual environment in `.venv`, installs a matching Python version if needed, and installs
your package (in editable mode) together with all dependencies pinned in `uv.lock`.

You can either run commands inside the environment with `uv run` (e.g. `uv run pytest`) or activate it:

```
source .venv/bin/activate      # macOS / Linux
.venv\Scripts\activate         # Windows
```

### Managing dependencies
Dependencies live in `pyproject.toml` and are pinned in `uv.lock`. Do not edit the lock file by hand, and commit it together with `pyproject.toml`.

| Task                                                  | Command                        |
|-------------------------------------------------------|--------------------------------|
| Add a runtime dependency (shipped with your package)  | `uv add <package>`             |
| Add a development dependency (e.g. testing, linting)  | `uv add --dev <package>`       |
| Remove a dependency                                   | `uv remove <package>`          |
| Update the lock file after editing `pyproject.toml`   | `uv lock`                      |
| Upgrade all locked packages to their newest versions  | `uv lock --upgrade`            |

The CI installs exactly what is in `uv.lock` and fails if it is out of date with `pyproject.toml`, so run `uv lock` (or `uv sync`) before pushing.

## Basic Setup
As this is a template project, some of the directories and setting have generic names. To ensure the project is set up, that it aligns with your intended name please:

1. Rename the folder inside of src
2. Open the pyproject.toml
   - Rename all variables in the sections ``[project]`` and ``[project.urls]``
   - Adjust the path in ``version_file`` in the section ``[tool.setuptools_scm]`` to the new folder name
3. Depending on your needs, you should change the LICENSE of this repository. Default is MIT.
4. Run ``uv lock`` to update `uv.lock` with the new project name.

## Ruff Linting and Formatting
Ruff helps to maintain the same code style and prevent the most common bugs in our code base. Keeping the code style uniform simplifies the collaboration - it is much easier to review a pull request without hundreds of whitespace changes.

Please take a moment to learn how to use the IDE plugins. In PyCharm, the formatting action can be invoked with right-clicking at any code location and the same applies for VS Code. The keyboard shortcuts are also available. However, it is recommended to format and lint on saving a file.

Besides the IDE, Ruff can also be run as a command line tool. The following command will format/lint the entire project:

**Formatting**
```bash
uv run ruff format
```
**Linting**
```bash
uv run ruff check
```
(If the virtual environment is active, you can drop the `uv run` prefix.)
We recommend to run commit the resulting changes before opening a PR, because the unformatted code will fail the Continuous Integration (CI) pipeline. A PR cannot be merged until the code passes the CI.

### Ruff Plugins
This section will explain how to set up ruff for your choosen IDE.
#### Pycharm
To get ruff automatically running install the following Plugin:
- [Pycharm - Ruff Plugin](https://plugins.jetbrains.com/plugin/20574-ruff)

To use the plugin, make sure that PyCharm has the environment assigned that contains the ruff installation. Add it via *Settings → Python Interpreter → Add Interpreter → Add Local Interpreter* and either choose *uv* or select the existing environment at `.venv`.

##### **Configs:**

![img.png](readme_images/ruff_config.png)

You can find out if ruff works by violating one of the rules. Should you do so, you will see a yellow squirrelly line. An easy way to violate one of the rules is to put a 
``print`` statement somewhere.

Then you will see something like this:

![img.png](readme_images/ruff_violation.png)

#### VSCode
To get ruff automatically running install the following Plugin:
- [VSCode - Ruff Plugin](https://marketplace.visualstudio.com/items?itemName=charliermarsh.ruff)

Select the `.venv` interpreter via *Python: Select Interpreter* in the command palette.


## Testing

A test suite of a typical Python package consists of unit, integration, and documentation tests
(i.e. the code snippets embedded in the documentation).
It is important to write tests to ensure that your code works as intended.

This template provides a minimal setup for testing. Tests can be executed by invoking Pytest:

```shell
uv run pytest
```

The runner looks for tests in `src` and `tests` folders. On top of that, the Python code
in the top-level `README.md` file is also executed.
If `README.md` shows a snippet like this:

```python
>>> from project_name.foo import foo
>>> foo()
True

```

Pytest will execute the snippet to ensure that invoking `foo()` in fact returns `True`.

The snippets in `README.md` can document the typical use cases of the package.
Since the snippets are executed, any code changes that render the documentation obsolete will be picked up, forcing a documentation update.


## Continuous Delivery
You've done it! Your package has reached a point where you are happy for others to use it. Luckily, this repository features a CD-Pipeline, that will build and upload your packages to Pypi for you. To get the CD running you need to first follow these [instructions](https://docs.pypi.org/trusted-publishers/adding-a-publisher/). The pipeline uses [OIDC](https://openid.net/developers/how-connect-works/) to authenticate on Pypi. Make sure your [pyproject.toml](pyproject.toml) is set up correctly, which means take care of 2. of the section **Basic Setup**.

Then open your repository page on Github. To the right you should find **Create new Release**. Press it!

You will find this page:
![img.png](readme_images/release_page.png)

Create a new Tag for your release, add a title and a description. If you are still unsure what to do check out the [github release how-to](https://docs.github.com/en/repositories/releasing-projects-on-github/managing-releases-in-a-repository#creating-a-release). Press **Publish release**, watch the CD launch in the **Actions Tab** and enjoy your well deserved coffee. ☕
