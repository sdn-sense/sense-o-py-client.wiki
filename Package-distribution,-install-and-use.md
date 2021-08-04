1. Create account on pypi.org and obtain an API token.

2. Add ~/.pypirc 
```
[pypi]
  username = __token__
  password = pypi-AgEIcHlwaS5vcmcCJGMyYzViNjVjLT..... mZTE5OTAyMGM4MAACJXsicGVybWlzc2lvbnMiOiAidXNlciIsICJ2ZXJzaW9uIjogMX0AAAYg4JaBIHZk_XIu-R2k24ZTZ6jIfMU3TEJ2cu0EoPh5yAo
```

3. Check setup.py and modify file paths as needed.

4. Build and upload the distribution 
```
python3 -m pip install --upgrade build
python3 -m build
python3 -m twine upload --repository testpypi dist/*
```