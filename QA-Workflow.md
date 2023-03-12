# Index

1. [Production Workflow](https://github.com/Fun-Makers-Studios/Project2_TheToyBox/wiki/QA-Workflow/#production-workflow)
2. [QA Software](https://github.com/Fun-Makers-Studios/Project2_TheToyBox/wiki/QA-Workflow/#qa-software)
3. [Milestone delivery protocol](https://github.com/Fun-Makers-Studios/Project2_TheToyBox/wiki/QA-Workflow/#milestone-delivery-protocol)
4. [Bugs](https://github.com/Fun-Makers-Studios/Project2_TheToyBox/wiki/QA-Workflow/#bugs)
5. [Process for QA & Testing](https://github.com/Fun-Makers-Studios/Project2_TheToyBox/wiki/QA-Workflow/#process-for-qa--testing)



----------------------------------------------------------

  
   

## Production Workflow

### Pre-production
We created the game concept, including its theme, storyline and characters, but since we were short on time, we couldn't get into prototyping to test if everything made sense and was fun.
This will have to be checked at a later stage, and the necessary adjustments will be done if necessary.

Weekly meetings.
Team lead checks tasks


### Production (vertical slice + alpha)
Main phase of development, where we will create the game's assets, such as art, audio, and code. The game is also tested throughout this phase to identify and fix issues.

2 weekly meetings.
Weekly release on Friday
Test release during weekend
+ Performance Report
+ Bug Reports


### Post-production (gold)
This phase involves finalizing the game and preparing it for release. This may include additional testing, bug fixing, and optimizing the game for different platforms.

2 weekly meetings.
Daily releases
+ Performance Report
+ Bug Reports

  


## QA Software

### Optick: C++ Profiler For Games

>"Optick is a super-lightweight C++ profiler for Games.
It provides access for all the necessary tools required for efficient performance analysis and optimization:
instrumentation, switch-contexts, sampling, GPU counters."

Check Optick's git repository [here](https://github.com/bombomby/optick).


### Visual Studio Memory Analysis

Visual Studio 2019 has a decent memory analysis tool, it may be used interactively while debugging or by programming.
The main idea is to take a snapshot of the heap at the beginning and at the end of the process, then to compare the states of memory to detect potential memory leaks.

More info on the subject [here](https://stackoverflow.com/questions/4790564/finding-memory-leaks-in-a-c-application-with-visual-studio).


  

## Milestone delivery protocol

**Deadlines:** To make sure deadlines are met, enough time should should be alocated for testing, bug fixing, and any other necessary changes before delivery.
* Sprint
* Deliveries

**Checklist:** Requirements that must be met before the milestone can be considered complete. This may include specific features that must be implemented, art assets that must be completed, and other quality assurance requirements.

**Conducting QA testing:** The QA team should conduct thorough testing of the milestone to identify any issues or bugs that need to be addressed. The testing should be conducted according to the QA plan, which outlines the testing methodology and criteria for acceptance.

**Reporting issues:** The QA team should report any issues or bugs that are identified during testing to the development team, along with detailed information on how to reproduce the issue and the expected outcome.

**Resolving issues:** The development team should work to resolve any issues or bugs that are identified, prioritizing those that are critical to the game's functionality or usability.

**Review and acceptance:** Once all of the requirements have been met and all issues have been resolved, the milestone should be reviewed by all stakeholders involved in the project. If the milestone meets all of the requirements and is considered acceptable, it can be delivered to the next stage of development.
  



## Bugs

The QA team should identify and report any bugs found in the game that impact its functionality, usability, or performance, providing detailed information on how to reproduce the issue and the expected outcome.

### Github Issues
During release tests, any issues will be reported on GitHub Issues. A template must be followed to keep it simple and understandable.
![](link1)

On GitHub.com, navigate to the main page of the repository.

Under your repository name, click  Issues.

Issues tab

Click New issue.
New Issues button

In this example, we will start with a blank issue. Your repository may use issue templates and issue forms to encourage contributors to provide specific information. If your repository uses issue templates, click Open a blank issue.

blank issue

Filling in information
Give your issue a descriptive title. The title should convey at a glance what the issue is about.

Add a description that explains the purpose of the issue, including any details that might help resolve the issue. For example, if this is a bug report, describe the steps to reproduce the bug, the expected result, and the actual result.

You can use markdown to add formatting, links, emojis, and more. For more information, see "[Writing on GitHub](https://docs.github.com/en/get-started/writing-on-github)."

issue title and body

Adding a task list
It can be helpful to break large issues into smaller tasks, or to track multiple related issues in a single larger issue. Add a task list to your issue by prefacing list items with [ ]. Reference existing issues by issue number or URL. You can use plain text to track tasks that don't have a corresponding issue and convert them to issues later. For more information, see "[About task lists](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/about-task-lists)."

issue with task list

Adding labels
Add a label to categorize your issue. For example, you might use a bug label and a good first issue label to indicate that an issue is a bug that a first-time contributor could pick up. Users can filter issues by label to find all issues that have a specific label.

You can use the default labels, or you can create a new label. For more information, see "[Managing labels](https://docs.github.com/en/issues/using-labels-and-milestones-to-track-work/managing-labels)."

issue with labels
More info [here](https://docs.github.com/en/issues/tracking-your-work-with-issues/quickstart).



## Process for QA & Testing

***
[< Previous page >](https://github.com/Fun-Makers-Studios/Project2_TheToyBox/wiki/Audio-Bible)