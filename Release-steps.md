1. Edit medspacy/medspacy/medspacy/VERSION and medspacy/medspacy/medspacy/_version.py with prerelease version.
2. run "Upload Python Package" workflow, and select **"develop"** branch
3. Once confirm that https://pypi.org/project/medspacy/#history updated with new prerelease, run "manual_test_pip" check the checkbox to install **prerelease** and run pytest.
4. If every tests past, revise the version to a formal release. 
5. Start a pull request from "develop" to "main"
6. run "Upload Python Package" workflow
7. run "manual_test_pip" workflow
8. create a tag named with corresponding version on main branch, and push the tag. This will trigger the workflow "Build Release" to publish a release on github (https://github.com/medspacy/medspacy/releases).