### Start of work

It is necessary to clone the specification repository to the local developer’s computer.

`https://github.com/mobilemoneyapi/simulator.git`.

# Development of a new version of the Simulator and rules for working with git branches

### Rules for working with projects and issues

* Use the projects provided by GitHub to separate tasks into scopes.
* When a issue is created, it must be assigned to a certain project.
* It is necessary to move the tasks on the board according to their status.
* It is necessary to close the project when all tasks have been transferred to the status done

### Сreating new feature branches and working with them

* Before developing a specific task, the developer must create a new feature branch from **dev** branch.
* Then ``ckeckout`` to new feature branch locally.


Intermediate or final changes are sent to git using commits. All changes **should be applied only** to the current feature branch.

All commits should be linked to tasks. 
When you add a comment the first line should be the task number:

```
#2
your comment
```

### Pull Request rules for dev branch

* Before sending Pull Request, you need to make `pull` from **dev** branch to catch up with other developers.
After the resolution of all conflicts, it is necessary to create PR to **dev** branch.

* Your changes should be checked by other team members. After checking and confirming your changes, you will have the opportunity to merge into dev branch. **Developer must have at least 2 confirmations**.

* If during the review the reviewer left a comment with a question or found an error, he should mark the Pull Request as **need of improvement** before merging.

* The developer must answer all questions and correct all errors, after which the changes are reviewed again.

* The developer having two confirmations, can merge feature branch to dev branch.

* After the merge is successfully completed, the developer must delete the current feature branch.

### Work Rules for CI/SD

* CI/SD tracks all changes in the branches and after each change performs the project build for each branch
* CI/SD sends report after all builds
* If the build was a failure **GitHub** blocks the merge from this branch
* CI/SD automatically deploys the application for branches **Staging** and **Master** on hosts [https://integration.simulator.mobilemoneyapi.io/](https://integration.simulator.mobilemoneyapi.io/)
and [https://simulator.mobilemoneyapi.io/](https://simulator.mobilemoneyapi.io/) 

### Preparation for release and stabilization

* After completing all tasks assigned to the current release, `dev` branch merges to `staging` branch
* Add `release candidate` **tag** for current commit
* QA team tests the release candidate version
* If the tests reveal problems, QA teem need to create a bug with a description of the problem and send the current release version for revision.
* After passing all the tests created Pull Request to `master` branch.
* Add a **tag** with the name of the version of the current API specification.
* Сreate a release in GitHub control panel

**Stabilization:**

* To fix bugs in the current release candidate, the developer must create a new staging fix branch from **staging** branch.
* The rules described above are used to commit and create Pull Request.
* All fixes merge to **staging** branche.
* After all fixes for current `release candidate`, **staging** branche merge to **dev** branche
* Add next `release candidate` **tag** for current commit

### Graphical process diagram

![simulator process](https://github.com/mobilemoneyapi/simulator/blob/dev/Simulator%20process.jpg)

### Reference Documentation

Git documentation : [https://git-scm.com/doc](https://git-scm.com/doc)