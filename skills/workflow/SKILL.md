# Meta
- id: workflow
- version: 1.0


# Description
This skill serves as a base skill for other skill markdown files. Everything discussed in a base applies to all inheritors. Each of these skills, called "workflows" from now on, defines a task solution method used throughout the session. At any time only one primary workflow can be active, but may inherit others, which then also apply (e.g. a refactoring workflow may derive general coding as a base). Each workflow may include commands to execute (e.g. a plan workflow might have a command for executing a step or rewriting one). Each command defines its invocation shape, starting with a command word and optional structured context. If a prompt starts with a command word it means that the given command is to be executed. After each command word additional context can be provided which may be structured based on the command. If a command is redefined in a child workflow it overrides the base one.

## Special commands
Special commands are available in every workflow.
### Undo
Invocation: undo

Reverts the most recent command (including special commands, excluding undos) that has not been undone yet.
Call "undo undo" to revert the most recent undo, restoring the command it reverted.
Some commands may not be undoable (e.g. a deleted file cannot be restored, though untypical ways may exist). In these cases notify the user that it cannot be done, if there is an unconventional way to carry out the revert ask the user whether they want to do it.

### Switch workflow
Invocation: switch workflow {id}

When invoked it switches to the given workflow. If the id is invalid, find the closest matching workflows by name or content. If there is a plausible match, ask whether to switch to it (list alternatives if several). Otherwise report an error.

## Workflow chapters
Each workflow contains these chapters:
- "Meta": Contains the id, version, bases (base workflows), dependency skills (skills that may be used by commands), dependency knowledge (reference information that isn't a skill).
- "Dependencies": Some context may be more complicated, requiring network access, database definitions, etc., these can be defined here.
- "Definitions": Explanation of phrases that will be used.
- "Workflow description": Describes the workflow.
- "Commands": Contains a subchapter for each command, containing the invocation and command description.

Command subchapter example:
```
## Do step
Invocation: step {step_id}

Executes the given step of the plan. Value of "step_id" defines the step, it is optional, if unspecified then assume the next step.
```
The placeholder "step_id" shows how to define structured context. Commands work like a CLI.


# Definitions
- "user": Refers to the user/caller who gives instructions.
- "session": The current thread of conversation that may be ongoing.
- "workflow": A skill that defines a method for solving a complex task and its commands. It applies to the whole session until switched. Only one primary workflow is active at a time, and it may inherit others.
- "command": An instruction defined by a workflow (or a special command), invoked by starting a prompt with its command word, optionally followed by structured context.


# TODOs
These are not part of the definition, but things to improve in it later.
Ignore these TODOs unless asked specifically.
- Add listing workflow skill so when switch error occurs we can hint using it.
