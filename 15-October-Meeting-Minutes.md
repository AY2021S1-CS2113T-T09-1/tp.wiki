# Agenda
1. code structure
2. features to do over the weekend
3. timeline overall (quite tight as app needs to be done on w11)
4. tests

## Code Structure

**Can ProjectList and TeamMemberList become ArrayLists?** (point raised by: Sean)

Sean has made the changes such that the is no longer a task list but there is a ArrayList within a project to contain the task since there are no special operations need. For consistency, Sean proposed to change the ProjectList and TeamMembersList to ArrayLists accordingly.

Big Sam, Shreyas and Small Sam agreed.

Small Sam to implement in the code by 15 October 2020. [Here is the issue](https://github.com/AY2021S1-CS2113T-T09-1/tp/issues/51)

**Can we do the manipulations to the user input within the commands and not inside the parser?** (point raised by: Sean)

Moving forward we will remove sections like below from the parser and put into the command itself within a parseUserInput method before calling executeCommand.

``` Java
for (int i = 1; i < inputs.length; i++) {
  if (i == inputs.length - 1) {
    description += inputs[i];
  } else {
    description += inputs[i] + " ";
  }
}
```

Shreyas / Small Sam to implement by 15 October 2020. [Here is the issue](https://github.com/AY2021S1-CS2113T-T09-1/tp/issues/52)

## Features to do over the weekend
By Week 10

1. Home view and project view - Big Sam and Small Sam to produce mock up before implementation
2. Assign person to project - Shreyas
3. Assign person to task
4. Assign priority to tasks
5. Sort by deadline as default view
6. Assign estimated time for tasks
7. Assign actual time taken/Mark tasks as completed

## Timeline overall
In addition to Week 10 work, by week 11 need to complete
1. Mark project as completed
2. Edit task name
3. View Hours worked by workers
4. At once glance...Generate progress report for the week (sort by priority for upcoming tasks and show previously most time consuming tasks based on the comparison feature)
 
## Tests
point raised by: Shreyas

Shreyas recalled that from the consultation with prof, he was quite concerned that only Sean was doing tests so we ALL should add tests to our features from now on. Apart from that, Sean mentioned that we do not need to OVER test, just test the main key high-level features and not all the nitty gritty steps.