# Maillage et Éléments Finis

## Requierement

This lecture note (in french, sorry) has been created using [Sphinx Documentation](https://www.sphinx-doc.org/), the [Sphinx-book theme](https://github.com/executablebooks/sphinx-book-theme) and the following plugins

* [sphinx-proof](https://github.com/executablebooks/sphinx-proof)
* [sphinx-exercise](https://github.com/executablebooks/sphinx-exercise)
* [sphinx-togglebutton](https://github.com/executablebooks/sphinx-togglebutton)
* [sphinx-copybutton](https://github.com/executablebooks/sphinx-copybutton)

You need to install all of them to make it work

```bash
pip install sphinx
pip install sphinx-book-theme
pip install sphinx-exercise sphinx-proof sphinx-togglebutton sphinx-copybutton
```

## Build

Compile using `make html` or `make dirhmlt` to build the html folder in `_build/html` or in `_build/dirhtml`. To build the pdf file, use `make latex` and `make latexpdf`.

A `.gitlab-ci.yml` file is also available to use it with Gitlab Page.