Here are the steps for preparing a medspacy release:

1. Get a clean checkout of the branch to be released

2. Make sure that the version number in this file matches what you expect to release:

`_version.py`

3. Run this command to build.  

`python setup.py build`

4. Run this command to prepare the distribution.  Note this is sdist only.  Otherwise, a WHL file will be built, which will fail on Windows due to quickumls and its dependencies (simstring, libiconv, etc)

`python setup.py sdist`

5. Run this to publish as long as you have the password for PyPI.  When asked for the password, copy it and then paste it right-click since Ctrl+V will add a newline and fail validation:

`twine upload dist/*`