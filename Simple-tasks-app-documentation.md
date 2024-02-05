# Introduction

Task List app is a simple application to help users manage their daily tasks efficiently.

## Main Features
### Authentication
* Login: users authenticate themselves using email and password;
* Registration: users register using email and password;
* Logout: user must be able to log out of their account;
* Remove: user must be able to remove their own account;
* Verify email: user must receive email to confirm account;
* Two-factor: authentication must implement two-factor;
* Restore password: user restores password via email.

### Tasks
* List task: allows the user to list their own tasks;
* Add Task: Allows users to add a new task to the list;
* Edit Task: Edit **title**, **content** and **date** task;
* Mark Task as Complete: Allows users to mark a task as complete;
* Remove Task: Allows users to remove a task from the list;
* Tasks must be ordered from the nearest to the most distant date;
* Tasks with dates that have already passed must be disabled;
* Push notification: Users are reminded of tasks via push notification.

## Use cases

### Tasks

***
#### List tasks
##### Actor: User
##### Preconditions: The user is authenticated in the system.
##### Basic flow:
1. On the main page, you will see a list of existing tasks (if any);
***

#### Create task
##### Actor: User
##### Preconditions: The user is authenticated in the system.
##### Basic flow:
1. Click the "Add Task" button;
2. Fill in the **title**, **description** and **date** fields on the form;
3. Click the "Save" button;

***
* To edit a new task, click the "EditTask" button and fill out the form;
* To mark a task as complete, click the check button next to the task;
* To remove a task, click the "Remove" button next to the task;

## Iframes

![Iframes](https://raw.githubusercontent.com/MatheusHonorato/tasks/feature/initial-repository-documentation/iframe.png)
