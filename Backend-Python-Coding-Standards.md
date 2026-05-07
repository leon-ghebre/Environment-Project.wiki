``## **Naming Conventions:**
* Variables: snake_case (e.g. site_id, start_date, water_temp)
* Functions: snake_case (e.g. filter_water_data(), get_trends())
* Constants: UPPER_SNAKE_CASE (e.g. MAX_EXPORT_ROWS)
* Classes: PascalCase (e.g. WaterQualityFilter)
* Files: snake_case (e.g. water_quality.py) - exceptions: ".pre-commit-config.yaml" as hyphens are mandates by the pre-commit tool.

***

## **Docstring Format**
We are using Google style docstrings - this is because they're more compact that numpy style and more structured than plain docstrings since the explicit args/returns/raises sections immediately clarifies what the function expects and produces to anyone reading the code. 
This format also links to our personas, for someone like Lebo Xhosa who is a non-tech native that makes time-critical decisions, a future developer could misunderstand what a function like filter_water_data() returns, introducing a bug. This would lead to Lebo getting incorrect safety information at exactly the moment he needs it to be correct. Clear docstrings reduce this probability.

Every file, class and function must have a docstring.

For functions:
1. Description of file/class/function
2. Parameters: {parameter list in dictionary format with arguments as key and description as value (no curly braces needed)}
3. Returns: description of what is returned
4. Raises: error name and explanation.

For files (top level):
1. File name
2. Description
3. Which personas are covered and how specifically in this file

***

## **Linting**
- Using flake8 to catch things like unused imports, undefined variables, and line length being too long etc and black to rewrite code to be consistent. Black over other tools because it's non configurable so it'll produce an identical style regardless of who is writing the code.

- We chose a 100 character limit over Black's default of 88 because our data processing functions often chain multiple pandas operations.

In backend folder: 
* setup.cfg is the flake8 configuration
* pyproject.toml is the black configuration

***

## Development Environment

To ensure that every developer uses the exact same development environment and tooling configuration, the repository includes a devcontainer setup located at .devcontainer/devcontainer.json. When the repository is opened in GitHub Codespaces, or another compatible devcontainer environment, the container is automatically built with all required backend tooling already configured. During container creation, setup commands automatically run to install the development dependencies from requirements_dev.txt and register the Git pre-commit hooks. This means developers do not need to manually install packages, configure linting tools, or set up Git hooks themselves before contributing to the project.

The devcontainer automatically installs the backend development tools used across the project, including Black, Flake8, pytest, and pre-commit. Because this setup is built directly into the container configuration, every developer receives identical Python tooling versions, formatting rules, linting behaviour, and pre-commit enforcement without requiring any manual configuration steps. This ensures the development environment remains fully consistent across the team regardless of the machine or operating system being used.

This approach directly enforces the backend coding standards described above. Since the pre-commit hooks are installed automatically as part of the container setup, Black and Flake8 run automatically before every commit on every developer’s machine. This removes reliance on developers remembering to manually run formatting or linting commands and helps ensure consistent code quality, formatting, and validation standards throughout the project lifecycle.

### .devcontainer configuration:
```json
{
    "name": "Water Quality Backend",
    "postCreateCommand": "pip install -r backend/requirements_dev.txt && cd backend && pre-commit install"
}
```

***

## Continuous Integration (CI)

We use GitHub Actions as a Continuous Integration (CI) tool to automatically run backend pytest tests whenever code is pushed or a pull request is opened

The workflow configuration is stored in 
`.github/workflows/backend-ci.yml`

The workflow automatically:

- installs backend dependencies
- starts a clean Python environment
- runs the backend pytest 

This helps ensure that API endpoints continue working throughout development and reduces the risk of broken code being merged into shared branches

This complements our local pre-commit hooks :

- pre commit handles formatting and linting before commits
- GitHub Actions verifies automated backend tests after pushes and pull requests

The CI workflow runs automatically on GitHub after a push or pull request and can be viewed in the repository’s Actions tab. Each run shows

- whether the workflow passed or failed
- which pytest tests were executed
- logs/output for each testing step

<img width="600" height="200" alt="image" src="https://github.com/user-attachments/assets/edd24275-f894-413c-bc5d-f56b497aa464" />

Developers can still run tests locally in the terminal using `pytest tests -v`

Using CI also provides evidence that automated testing was integrated into the development workflow rather than only being run manually at the end of the project

