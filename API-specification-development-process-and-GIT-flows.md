***
### Start of work

It is necessary to clone the specification repository to the local developer’s computer.

`git clone https://github.com/mobilemoneyapi/specification.git`.

Install Swagger editor contained in the repository : `path`

### Development of a new version of the API specification and rules for working with git branches:

* Before developing a specific task, you must create a new feature branch froom **dev** branch.
* Locally need to do ``ckeckout`` to new feature branch.


The specification API is developed using a local application **Swagger Editor**.

The editor real-time checks the structure and syntax of the specification, notifies you of the problems found, highlights the erroneous parts of the specification.

When editing a specification, all changes are automatically saved to the user's hard disk.

The developer has the ability to create a stub and locally deploy it for tests

Intermediate or final changes are sent to git using commits. All changes **should be applied only** to the current feature branch.

### Pull Request rules for dev branch

* Before sending Pull Request, you need to make `pull` from **dev** branch to catch up with other developers.
After the resolution of all conflicts, it is necessary to create PR to **dev** branch.

* Your changes should be checked by other team members. After checking and confirming your changes, you will have the opportunity to merge into dev branch. **Developer must have at least 2 confirmations**.

* If during the review the reviewer left a comment with a question or found an error, he should mark the Pull Request as **need of improvement** before merging.

* The developer must answer all questions and correct all errors, after which the changes are reviewed again.

* The developer having two confirmations, can merge feature branch to dev branch.

* After the merge is successfully completed, the developer must delete the current feature branch.

### Work Rules for CI/SD

После обновления основной ветки разработки CI/SD создает заглушку и публикует ее по адресу host/stubs/{branch_name}
Как только все задачи текущего спринта выполнены, команда QA тестирует заглушку для основной ветки разработки.
В это время все PR к другому скоупу задач не должны мержиться в основную ветку разработки.
Если в ходе тестов выявлены проблемы, необходимо создать issue с описанием проблемы и отправить текущую версию спецификации на доработку.

После прохождения всех тестов создается PR в мастер ветку. Merge осуществляет сотрудник с правами на merge в master
Создается ветка для конкретной версии API спецификации
К текущему коммиту добавляется тег с обозначением версии API