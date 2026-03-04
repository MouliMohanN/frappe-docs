# Understanding Project Files

While `pyproject.toml` defines the project's metadata and how to build it, `MANIFEST.in` defines the exact list of files that go into the final package. It ensures that all necessary non-Python files (like templates, styles, and data files) are shipped to the user, while keeping out junk files like compiled bytecode.

## `pyproject.toml`

`pyproject.toml` is the modern, standardized configuration file for Python projects (introduced in [PEP 518](https://peps.python.org/pep-0518/)). It aims to replace older configuration files like `setup.py`, `setup.cfg`, and `requirements.txt` by centralizing project metadata, dependencies, build configurations, and tool settings into a single place.

### Key Sections:

- **`[project]`**: Contains metadata such as the project `name`, `description`, `authors`, required Python version (`requires-python`), and core runtime `dependencies`. It can also specify `dynamic` fields (like a version number) that the build system computes automatically at build time.
- **`[build-system]`**: Specifies the build tools required to package the project (e.g., `flit_core`) and the backend used to execute the build.
- **`[tool.*]`**: Allows any development tool (like `black`, `pytest`, or custom framework tools) to define its own settings in one place. In Frappe projects, typical blocks include:
  - **`[tool.bench.frappe-dependencies]`**: Specifies compatible core `frappe` framework versions.
  - **`[tool.bench.assets]`**: Directs the `bench` command-line tool on where to find and build frontend assets (JS/CSS).
- **`[project.urls]`**: Defines helpful external links (Homepage, Repository, Bug Reports) displayed on package index repositories (like PyPI).

---

## `MANIFEST.in`

`MANIFEST.in` is a configuration file used by Python packaging tools (like `setuptools` or `flit`) to control exactly which files are included when packaging a project into a source distribution (sdist, typically a `.tar.gz` file).

By default, Python packaging tools only include standard Python files (`.py`) and a few standard files like a `README`. They typically ignore non-Python files such as HTML templates, CSS, JS, images, and data files unless told otherwise. `MANIFEST.in` solves this by explicitly declaring rules for inclusion and exclusion.

### Key Commands:

- **`include <pattern>`**: Tells the packager to include specific files located at the root of the project.
  - Example: `include MANIFEST.in`, `include requirements.txt`, or wildcards like `include *.json`.
- **`recursive-include <directory> <pattern>`**: Instructs the packager to look inside a specific folder (and all its subfolders) to include matching files. 
  - Example: `recursive-include helpdesk *.css`, `recursive-include helpdesk *.html`, `recursive-include helpdesk *.js`. 
  - *Context*: This is vital for Frappe apps to ensure all frontend assets, views, and JSON schemas (Doctypes) are packaged properly.
- **`recursive-exclude <directory> <pattern>`**: Explicitly blocks certain files from being packaged, even if they match an include rule. 
  - Example: `recursive-exclude helpdesk *.pyc` ensures that compiled Python bytecode files (which are machine-specific) are never distributed.
