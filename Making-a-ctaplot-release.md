1. Make a PR to bump version number in `ctaplot/__init__.py` and merge
2. Prepare a release in GitHub
3. Prepare PyPi
   - `git checkout vx.y.z`
   - `python setup.py sdist`
       - note: Do not use `python setup.py bdist_wheel`, it does not create a .tar package and does not include data files 
   - `twine upload dist/mon_package-2.0.0.tar.gz -r pypitest`
       - Test if all ok
   - `twine upload dist/mon_package-2.0.0.tar.gz -r pypi`


***

Note: configuration in file `~/.pypirc`:

```
[distutils]
index-servers =
  pypi
  pypitest

[pypi]
repository: https://upload.pypi.org/legacy/
username: MON_LOGIN

[pypitest]
repository: https://test.pypi.org/legacy/
username: MON_LOGIN
```