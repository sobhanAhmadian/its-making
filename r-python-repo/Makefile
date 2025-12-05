.DEFAULT_GOAL := setup

setup: pixi-init pixi-add-deps renv-init change-r-lang r-deps vscode-r-settings make-templates

pixi-init:
	pixi init --format pyproject
	pixi workspace platform add linux-64
	pixi workspace platform add osx-arm64

pixi-add-deps:
	pixi add gdal gettext
	pixi add r-essentials radian r-languageserver 
	pixi add jupyter ipykernel r-irkernel
	pixi add r-renv

renv-init:
	pixi run Rscript -e "renv::init()"
	pixi run Rscript -e "renv::update()"

change-r-lang:
	echo "Sys.setenv(LANG = \"en\")" >> .Rprofile

r-deps:
	pixi run Rscript -e 'install.packages("remotes")'
	pixi run Rscript -e 'install.packages("AsioHeaders")'
	pixi run Rscript -e 'install.packages("systemfonts")'
	pixi run Rscript -e 'remotes::install_github("nx10/httpgd")'
	pixi run Rscript -e 'renv::snapshot(type = "all")'

vscode-r-settings:
	mkdir -p .vscode
	R_PATH=$$(pixi run which R); \
	echo '{' > .vscode/settings.json; \
	echo "    \"r.rterm.linux\": \"$$R_PATH\"," >> .vscode/settings.json; \
	echo "    \"r.rterm.mac\": \"$$R_PATH\"," >> .vscode/settings.json; \
	echo "    \"r.rpath.linux\": \"$$R_PATH\"," >> .vscode/settings.json; \
	echo "    \"r.rpath.mac\": \"$$R_PATH\"," >> .vscode/settings.json; \
	echo "    \"r.alwaysUseActiveTerminal\": true" >> .vscode/settings.json; \
	echo '}' >> .vscode/settings.json

make-templates:
	mkdir notebooks
	mkdir notebooks/r
	mkdir notebooks/python
	mkdir scripts
	mkdir scripts/r
	mkdir scripts/python

	touch notebooks/r/your_code.ipynb
	touch notebooks/python/your_code.ipynb
	touch scripts/r/your_code.R
	touch scripts/python/your_code.py
