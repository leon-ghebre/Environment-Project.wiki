## **Naming Conventions:**
* Variables: snake_case (e.g. site_id, start_date, water_temp)
* Functions: snake_case (e.g. filter_water_data(), get_trends())
* Constants: UPPER_SNAKE_CASE (e.g. MAX_EXPORT_ROWS)
* Classes: PascalCase (e.g. WaterQualityFilter)
* Files: snake_case (e.g. water_quality.py) - exceptions: ".pre-commit-config.yaml" as hyphens are mandates by the pre-commit tool.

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

## **Linting**
- Using flake8 to catch things like unused imports, undefined variables, and line length being too long etc and black to rewrite code to be consistent. Black over other tools because it's non configurable so it'll produce an identical style regardless of who is writing the code.

- We chose a 100 character limit over Black's default of 88 because our data processing functions often chain multiple pandas operations.

In backend folder: 
* setup.cfg is the flake8 configuration
* pyproject.toml is the black configuration

## Development Environment

To ensure that every developer runs the same linting tools automatically, the repository includes a devcontainer configuration at .devcontainer/devcontainer.json. When the repository is opened in github codespaces, the container automatically runs: 
* cd backend && pip install -r requirements_dev.txt && pre-commit install

This installs Black, Flake8, pytest and pre-commit and then registers the pre-commit hooks with Git. No developer will need to run any setup commands manually.

This directly enforces the linting standards as described above. Because pre-commit hooks are installed automatically, Black and Flake8 run before every commit on every developer's machine without relying on anyone remembering to run them.
