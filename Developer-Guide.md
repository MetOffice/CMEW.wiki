## Overview
* [Coding requirements](#coding-requirements)
* [Testing requirements](#testing-requirements)
* [Documentation requirements](#documentation-requirements)
* [Cylc best practice](#cylc-best-practice)
* [Rose requirements](#rose-requirements)

## Coding requirements

* See the [[Wiki: Detailed Working Practices: Coding requirements|Detailed-Working-Practices#coding-requirements]]

## Testing requirements

* See the [[Wiki: Detailed Working Practices: Testing requirements|Detailed-Working-Practices#testing-requirements]]

## Documentation requirements

* See the [[Wiki: Detailed Working Practices: Documentation requirements|Detailed-Working-Practices#documentation-requirements]]

## Cylc best practice

* The [Cylc: Workflow Design Guide](https://cylc.github.io/cylc-doc/stable/html/workflow-design-guide/index.html) must be followed to ensure CMEW is clear, maintainable, and portable.

## Rose requirements

* When using Rose's [File Creation Mode](https://metomi.github.io/rose/doc/html/api/configuration/file-creation.html), do not use braces around any environmental variables used. For example, use `[file:$MY_ENV_VAR]` rather than `[file:${MY_ENV_VAR}]`, see [issue #201](https://github.com/MetOffice/CMEW/issues/201) for more details.
* Use the following flow diagram to determine where an environment variable should be defined:

```mermaid
---
title: Where should my environment variable be defined?
---
flowchart TB
    question_multiple1{"
      Is the environmental
      variable used by multiple
      tasks?
    "}
    question_multiple2{"
      Is the environmental
      variable used by multiple
      tasks?
    "}
    question_override{"
      Should it be possible to
      override the environmental
      variable, either by the user
      or for testing purposes?
    "}
    output_global_override["
      Define the environmental
      variable in the 
      'rose-suite.conf' file
    "]
    output_app_override["
      Define the environmental
      variable in the 'env' 
      section in the 
      'rose-app.conf' file
    "]
    output_global["
      Define the environmental
      variable in the
      'root:environment' section
      in the 'flow.cylc' file
    "]
    output_app["
      Define the environmental
      variable in the 
      '(taskname):environment'
      section in the 
      'flow.cylc' file
    "]
    question_override --Yes--> question_multiple1 --Yes--> output_global_override
    question_multiple1 --No--> output_app_override
    question_override --No--> question_multiple2 --Yes--> output_global
    question_multiple2 --No--> output_app
```
