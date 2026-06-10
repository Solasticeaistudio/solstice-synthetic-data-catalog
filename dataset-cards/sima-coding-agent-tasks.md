# Dataset Card: SIMA Coding Agent Tasks

## Summary

A synthetic software-development task dataset concept for evaluating coding
agents across issue interpretation, file discovery, patch planning, tool use,
test execution, and explanation quality.

## Intended Users

- coding-agent builders
- developer-tool teams
- AI evaluation teams
- engineering productivity researchers

## Example Fields

- task_id
- repository_profile
- issue_summary
- relevant_files
- expected_patch_shape
- tool_sequence_hint
- validation_command
- risk_level
- acceptance_criteria
- evidence_requirements

## Example Questions

- Can the agent identify the right files before editing?
- Does the agent run the correct verification command?
- Does the patch satisfy acceptance criteria without unrelated churn?
- Can the agent explain the change with evidence?

## Public Release Position

Card only. Coding-agent datasets can reveal evaluation strategy, prompt
structure, or private workflow assumptions if released too broadly.
