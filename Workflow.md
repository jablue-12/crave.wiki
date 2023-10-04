## Branching

When doing a dev task, make sure to branch off from `develop`. You can do this by:
- pulling the new changes from `develop` using the command `git pull` assuming that you are already in the `develop` branch.
- create a branch using the command `git checkout -b yourBranchName`. Check below for naming the branch name.

Naming Convention
- For frontend, the convention for naming the branch is `frontend/sprintN/title-of-task`, where N is the sprint number.
- For backend, the convention for naming the branch is `backend/sprintN/title-of-task`, where N is the sprint number.
- If the branch is not related to `frontend` or `backend`, the convention is `sprintN/title-of-task`, where N is the sprint number.

## Commit

The structure when committing is:
- Title of the task
- Description of the task/work done
- tagging the issue #

For example:

<img width="430" alt="sample-commit" src="https://github.com/jablue-12/crave/assets/59758243/26551044-b844-409a-9305-01ecf524a02f">

- `Update README.md` is the title of the commit
- `Adjusted the readme file for frontend` is the description
- `#18` is the issue that links to this [issue page](https://github.com/jablue-12/crave/issues/18)

## Pull Request

- Once you are done with your task, create a pull request by going to the `Pull Request` tab and click `New Pull Request`.
- Base your branch to `develop` as shown below and then click `Create Pull Request`: 

<img width="941" alt="image" src="https://github.com/jablue-12/crave/assets/59758243/f0c4a0d3-8115-4204-9dbd-bb83ec6a979e">

- Wait for approval from other team members.
- Once PR is approved, Select `Squash and Merge` so that it will squash many commits into a single commit for easily tracking the git logs as shown below:

![Squash and Merge](https://github.com/jablue-12/crave/assets/59758243/9a2e66e7-f3c2-40a2-928a-0d5572743b63)

- After successfully merging the changes to `develop`, open the issue related to your work and click `Close Issue` as shown below:

![Close Issue](https://github.com/jablue-12/crave/assets/59758243/215be310-e85f-4bb8-8481-99c57faab8d6)



