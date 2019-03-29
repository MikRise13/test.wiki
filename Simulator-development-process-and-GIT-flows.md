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