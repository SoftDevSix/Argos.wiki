# [Commit best practices](https://www.conventionalcommits.org/en/v1.0.0/)

A commit should have the following body

	<type>: <description>
	[optional body]
	[optional footer(s)]

To create a commit with body, you can execute the following command `$ git commit`.

**Example**
	
    refactor: updated process input event notification

    Refactoring Reasons:
    - Maintainability:
        How many event types can there be?
        A mouse event has coordinates, but a keyboard event doesn't.
        Yet, there is only one EventType.

    Refactoring Effects:
        Game developers can choose to subscribe to a specific input device.
        Subscribers will be notified of every relevant event produced
        by the input device they subscribed to.


### Types
- fix: patches a bug in your codebase
- feat: introduces a new feature to the codebase

For more types, please review the [Angular coding convention](https://github.com/angular/angular/blob/22b96b9/CONTRIBUTING.md#-commit-message-guidelines)


# Branching workflow

We will use the [Gitflow workflow](https://nvie.com/posts/a-successful-git-branching-model/), with this convention each developer will branch off develop in order to develop a feature after she is done it will be merged to develop, and a release will come out of develop to main.

[Click me](https://github.com/user-attachments/assets/a469742f-0bf3-4240-8c8c-ee5b40640bda)

From the proposed workflow we will **only** use: master, develop and feature branches.

## Branch naming
A branch should have the following name:

`<type>/<ticket-id>/[short-description]`

There are only two available <type>: feature and internal. Feature is a change set that adds value directly to the end used. Internal is any kind of change that does not deal with the codebase, such as documentation or architecture updates.

<ticket-id> and [short description] is provided by the project management tool. The short description should be written in kebab-case also known as dashed-case

**Example**

	feature/cs-10/analysis-prints-wrong-analysis
	internal/cs-100/requirement-diagram



