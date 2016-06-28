Please following this process even if you are the only developer on a project.

## Start work on an issue
When you start work on an issue, create a branch off `master`:
```
git checkout master
git pull
git checkout -b feature/<issue-number>-textual-description
```

E.g.,
```
git checkout -b feature/208-thousands-separators
```

## Committing changes
When you have finished a bit of work, and all the locally run tests pass, commit changes and push the branch to github
```
git add <whatever>
git commit -m "[#<issue-number>] Description of what you did"
git push origin --set-upstream feature/<issue-number>-textual-description
```

E.g.,
```
git add inselect/gui/info_widget.py
git commit -m "[#208] Thousands separators using locale"
git push origin --set-upstream feature/208-thousands-separators
```

## Creating a Pull Request
If you have more changes to push onto the same branch, you do the same as above but without the `--set-upstream feature/208-thousands-separators` bit.

When you are happy with your changes - and only if all tests pass on Travis and whatever else has been setup for your repo - create a Pull Request (PR) on the github repo.
* In the comments box enter `Closes #208`
* If your changes either fix or apply to multiple issues

    ```
    Closes #208 Closes #209 Closes 210
    Work towards #215
    ```
* Press `Create Pull Reqeust`, which will notify the team

## Reviewer
* Examine the changes, either by commit (`Commits` tab) or as a whole (`Files changed` tab)
* Make comments on the code
* The author must answer each comment and include in the answer the hash of the commit that addresses the reviewer's comment
* When reviewer is happy with PR, enters a `LGTM` (Looks Good To Me)
* Author then merges the PR and removes the branch:
    * `Merge Pull Request`
    * `Confirm Merge`
    * `Delete branch`
* Pull changes

    ```
    git checkout master
    git pull
    ```

TODO Changelogs, releasing, tagging, packaging, code layout, docstrings.
