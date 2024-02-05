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

### Authentication
***

#### Login
##### Actor: User
##### Basic flow:
1. Fill in the **e-mail**, **password** fields on the form;
2. Click the "Login" button.

***

#### Registration
##### Actor: User
##### Basic flow:
1. Fill in the **e-mail**, **password** fields on the form;
2. Click the "Register" button.

***
#### Logout
##### Actor: User
##### Basic flow:
1. Click the "Logout" button.

***
#### Remove
##### Actor: User
##### Basic flow:
1. Click the "Remove account" button.

***
#### Restore password
##### Actor: User
##### Basic flow:
1. Click the "Restore password" button;
2. Open e-mail;
3. Fill in the **new password** and **confirm password** fields on the form.

### Tasks
***

#### List tasks
##### Actor: User
##### Preconditions: The user is authenticated in the system.
##### Basic flow:
1. On the main page, you will see a list of existing tasks (if any).
***

#### Create task
##### Actor: User
##### Preconditions: The user is authenticated in the system.
##### Basic flow:
1. Click the "Add Task" button;
2. Fill in the **title**, **content** and **date** fields on the form;
3. Click the "Save" button.
***

#### Edit task
##### Actor: User
##### Preconditions: The user is authenticated in the system.
##### Basic flow:
1. Click the "Edit" button;
2. Fill in the **title**, **content** and **date** fields on the form;
3. Click the "Update" button.
***

#### Complete task
##### Actor: User
##### Preconditions: The user is authenticated in the system.
##### Basic flow:
1. Click the "Checkbox" button.
***

#### Remove task
##### Actor: User
##### Preconditions: The user is authenticated in the system.
##### Basic flow:
1. Click the "Remove" button.
***

## Iframes

![Iframes](https://raw.githubusercontent.com/MatheusHonorato/tasks/feature/initial-repository-documentation/iframes.png)
