- 1 . __Python Scrip Not working due to "import pandas" or "import geopandas".__

__Suggestion__: Uninstall Pandas, Geopandas and install Atlite again. Atlite has it's own dependency on these packages and due to version conflict of dependent packages similar issues could arise.

```console
pip uninstall pandas
pip uninstall geopandas
```
```console
pip install atlite
```
- 2 . __My Local package "_linkingtool_" is not working with updated script, even if I update the codes in Source folder '_src/linkingtool_'__

__Suggestion__: After you update the code in '_src/linkingtool_' , you have to install the package again in your working environment (i.e. _Linking_)

```console
pip install .
```

