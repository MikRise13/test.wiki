### Start of work

It is necessary to clone the specification repository to the local developer’s computer.

`https://github.com/mobilemoneyapi/specification.git`.

Install Swagger editor contained in the repository : `path`

The specification file is located here: [API specification](/MikRise13/test/blob/master/openapi.yaml)

# Development of a new version of the API specification and rules for working with git branches

### Rules for working with projects and issues

* Use the projects provided by GitHub to separate tasks into scopes.
* When a issue is created, it must be assigned to a certain project.
* It is necessary to move the tasks on the board according to their status.
* It is necessary to close the project when all tasks have been transferred to the status done

### Сreating new feature branches and working with them

* Before developing a specific task, the developer must create a new feature branch from **dev** branch.
* Then ``ckeckout`` to new feature branch locally.


***

The specification API is developed using a local application **Swagger Editor**.

The editor checks the structure and syntax of the specification in real-time, notifies you of the problems found, and highlights the errors. You can learn more about it [Here](https://swagger.io/tools/swagger-editor/) and try it online [Here](https://editor.swagger.io/)

When editing a specification, all changes are automatically saved to the user's hard disk.

The developer has the ability to create and run stub locally for tests. Currently only Spring Boot server stubs can be generated via scripts files located in `stubs_generation/` folder, but many more can be done. You can check all possible options [Here](https://github.com/swagger-api/swagger-codegen)

Intermediate or final changes are sent to git using commits. All changes **should be applied only** to the current feature branch.

All commits should be linked to tasks. 
When you add a comment the first line should be the task number:

```
#2
your comment
```

***


### Pull Request rules for dev branch

* Before sending Pull Request, you need to make `pull` from **dev** branch to catch up with other developers.
After the resolution of all conflicts, it is necessary to create PR to **dev** branch.

* Your changes should be checked by other team members. After checking and confirming your changes, you will have the opportunity to merge into dev branch. **Developer must have at least 2 confirmations**.

* If during the review the reviewer left a comment with a question or found an error, he should mark the Pull Request as **need of improvement** before merging.

* The developer must answer all questions and correct all errors, after which the changes are reviewed again.

* The developer having two confirmations, can merge feature branch to dev branch.

* After the merge is successfully completed, the developer must delete the current feature branch.

### Work Rules for CI/SD

### Preparation for release

* After completing all tasks assigned to the current release, QA team tests the stub for dev branch.
* At this time, all requests for another release should not merge into dev branch.
* If the tests reveal problems, QA teem need to create a bug with a description of the problem and send the current version of the specification for revision.
* After passing all the tests created Pull Request to master branch.
* Create a branch for a specific version of the API specification.
* Add a **tag** with the name of the version of the current API specification.
* Сreate a release in GitHub control panel

# Support for specific specification versions and rules for working with specific version branches:

### Branch creation

* Before developing a specific task, the developer must create a new feature branch froom **dev for specific API version** branch.
* Locally need to do ``ckeckout`` to new feature branch.

### Pull Request rules for dev branch for specific API version

* Before sending Pull Request, you need to make `pull` from ***dev for specific API version** branch to catch up with other developers.
After the resolution of all conflicts, it is necessary to create PR to ***dev for specific API version** branch.

* Your changes should be checked by other team members. After checking and confirming your changes, you will have the opportunity to merge into ***dev for specific API version** branch. **Developer must have at least 2 confirmations**.

* If during the review the reviewer left a comment with a question or found an error, he should mark the Pull Request as **need of improvement** before merging.

* The developer must answer all questions and correct all errors, after which the changes are reviewed again.

* The developer having two confirmations, can merge feature branch to **dev for specific API version** branch.

* After the merge is successfully completed, the developer must delete the current feature branch.

### Preparation of improvements to a specific version of the API specification

* After completing all tasks assigned to the current release, QA team tests the stub for **dev for specific API version** branch.
* At this time, all requests for another release should not merge into **dev for specific API version** branch.
* If the tests reveal problems, QA teem need to create a bug with a description of the problem and send the current version of the specification for revision.
* After passing all the tests created Pull Request to **master for specific API version** branch.

![s](https://github.com/MikRise13/test/blob/master/p.jpg)

### Reference Documentation

Git documentation : [https://git-scm.com/doc](https://git-scm.com/doc)

Swagger documentation : [https://swagger.io/docs/](https://swagger.io/docs/)