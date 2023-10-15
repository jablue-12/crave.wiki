## Branching

### Branching Strategy 

[Gitflow Documentation](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow#:~:text=What%20is%20Gitflow%3F,lived%20branches%20and%20larger%20commits.)


> How Gitflow works is there will be 2 branches that will be used to record the history of the project. The first is *main* and the second is *develop*. The *main* branch stores the official release history for every sprint (2-4) while *develop* branch serves as an integration branch for features. Every commit (dev-task) that we push and merge to the develop will be tagged to the related issue.


### Procedures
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

- Provide a descriptive title and description, including the issue # as shown below:

![PR-message-example](https://github.com/jablue-12/crave/assets/59758243/5f61bbe7-8eab-4449-9aa2-be7d75f24567)


- Wait for approval from other team members.
- Once PR is approved, squash your commits and rebase the branch to develop. See the steps below.

### Squash and Rebase

We should squash and rebase our working branch so that the working branch only has single commit when merging to `develop` for easily tracking the git logs.

1. Go to your working branch.
2. Get the latest changes from `develop` branch. You can do this by doing the following `git fetch origin develop:develop`
- This step gets the changes from `develop` even if you are in a different branch. This avoids the step of switching to `develop` and doing a `git pull`
3. Do `git rebase -i develop` to open the interface for rebasing

![rebase-interface](https://github.com/jablue-12/crave/assets/59758243/bc20434b-e3ed-4c88-ad1b-a1019dbb1602)

4. If you only have 1 commit, then simply hit `esc` key and exit the terminal by using `wq` and proceed to step 6. If you have more than 1 commit, select the commit that you want to keep by adding `pick` or `p` for shortcut, and add `f` to the commits that you want to squash.
- If you want to reword the commit that you want to keep, simply change `pick` to `r` for `reword`ing the commit.

<img width="737" alt="image" src="https://github.com/jablue-12/crave/assets/59758243/16b3b766-ddb4-4f23-ba28-b7af27d47277">

5. Once done, exit the interface by hitting `esc` key and doing the command `wq`
6. Wait for the rebase to complete, and running the command `git log` should only display one commit and it should be ahead of `develop`.

<img width="479" alt="image" src="https://github.com/jablue-12/crave/assets/59758243/ce9d3fb0-f508-400b-94b4-71a0582cf580">

7. Finally, push the squashed commit in your PR by doing `git push --force-with-lease` and then you can select `Merge Pull Request` to merge your changes.



