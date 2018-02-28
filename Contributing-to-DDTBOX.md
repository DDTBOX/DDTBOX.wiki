## New features and extensions

User-contributed features and extensions to DDTBOX are welcome and encouraged.
If you would like to request or add a new feature, please first include a description of the proposed feature to the [DDTBOX Issue Tracker](https://github.com/DDTBOX/DDTBOX/issues).
This helps us coordinate development of the toolbox and ensure that multiple groups are not working independently on the same feature.

To make modifications to DDTBOX you can [fork the repository](https://help.github.com/articles/fork-a-repo/) and make the changes to your forked copy. 
Once you have made your changes you can submit a [pull request](https://help.github.com/articles/about-pull-requests/), which will be reviewed by the core developers.
When submitting a pull request, please include a detailed description of your new feature and changes to the code. 
Please also ensure that the code runs without errors before submitting your pull request.
If you have some useful information or advice to add to the DDTBOX wiki (to help people use your new feature) then please also supply this with the pull request.

For DDTBOX we use a [Gitflow workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow) to manage our project and our Git repository. We have 3 main branch types in our project: master, dev and feature branches. The master branch is only updated when we create a new release of the toolbox; all of the ongoing development happens on the dev branch. To add new features, we branch off of dev to create feature branches, which we then merge back into the dev branch.

When adding a new feature we should make a feature branch from the dev branch, and then make a pull request to merge your feature branch back into the dev branch. Please note that **we will not accept external pull requests that update the master branch**, unless they are critical bugfixes and we have discussed the changes with contributors beforehand.

So, when planning a new feature:

1) Describe your new feature using the [DDTBOX Issue Tracker](https://github.com/DDTBOX/DDTBOX/issues) so that we can discuss the new feature with you.

2) Fork the DDTBOX repository into your own account.

3) Add the new feature to your forked copy of the repository. Remember to make a feature branch off of the dev branch, and to make the changes to the feature branch.

4) Test your new method under a range of conditions/settings for which it will be used.

5) Make a pull request to merge the feature branch in your forked repository into the DDTBOX repository dev branch. Include a detailed description of the changes to the code, as well as a summary of the tests you have run to ensure that DDTBOX still works with your new feature.

6) If your pull request is approved, then feel happy that your new feature will be added to a future release, and that it will benefit the DDTBOX community! Also, let the core developers know how you would like to be acknowledged in the next release description.

## Variable/Function Naming and Style Guidelines

- Variable names should be in lowercase with underscores separating words in the name, for example `analysis_mode` or `window_width`.

- Structure names may either be in lowercase (e.g. `cfg`) or uppercase (e.g. `ANALYSIS`).

- Function names should be in lowercase with underscores separating words in the name, for example `decoding_erp` or `prepare_my_vectors_erp`.

The style guidelines are currently a work-in-progress. Where no specific style guidelines exist, please see how the code is written in the toolbox functions and adopt the same style wherever possible. 

## Bugfixes

If you have identified and fixed a bug, please submit a [pull request](https://help.github.com/articles/about-pull-requests/) with detailed information about the bug and what you have done to fix it.

Please log a description of the bug in the [DDTBOX Issue Tracker](https://github.com/DDTBOX/DDTBOX/issues) beforehand, so that we can be aware of the issue and notify users.







