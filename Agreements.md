## [Commit best practices](https://www.conventionalcommits.org/en/v1.0.0/)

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
