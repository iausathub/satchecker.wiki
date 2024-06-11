## Generating Documentation from Docstrings

1. From the `satchecker/api` directory run `sphinx-apidoc -o ../docs/source/ . ./satchecker.py`
2. From the `satchecker/docs` directory run `make html`
3. Make sure everything looks correct from `satchecker/docs/build/html/index.html`. Only the .rst files are part of source control - documentation is updated from the `main` branch only.
