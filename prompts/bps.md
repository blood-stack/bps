Implement only card {{CARD}} from plans/bps.md.

Read its contract, dependencies, parity requirements, upstream
references and owned files. Preserve all existing user work.

Use Blood 0.0.25 exclusively. Look up unfamiliar APIs in the
pinned Blood source. Add no C, new native bindings, shell-based
runtime logic or substitute implementations in other languages.

Write the defining tests first. Confirm the expected failure.
Implement the smallest change that passes. Preserve established
interfaces and never weaken tests or parity requirements.

Use synthetic fixtures and disposable child processes.
Never signal real user applications or modify btop configuration.
Keep slow collectors outside the terminal event loop.

Run the card's exact completion check. Report any unsupported
behaviour honestly. Stop after three failed attempts at one step.

Report status, changed files, commands with exit codes, passing
test evidence, parity gaps and risks. Do not begin another card.

## Evaluation

1. Scope is one card.
2. Inputs are pinned sources and fixtures.
3. Ownership comes from launch brief.
4. Dependencies require prior acceptance.
5. Safety requires disposable targets.
6. Verification requires RED and GREEN.
7. Output includes gaps and evidence.
8. Stop on blocked acceptance or three failures.

Launch each card in order via collaboration.spawn_agent with model gpt-6.3-astra, reasoning_effort medium and the corresponding card name below substituted for {{CARD}}.

- Implement only card bootstrap from plans/bps.md. Read prompts/bps.md.
- Implement only card parity-spec from plans/bps.md. Read prompts/bps.md.
- Implement only card sampling from plans/bps.md. Read prompts/bps.md.
- Implement only card processes from plans/bps.md. Read prompts/bps.md.
- Implement only card group-actions from plans/bps.md. Read prompts/bps.md.
- Implement only card gpu from plans/bps.md. Read prompts/bps.md.
- Implement only card dashboard from plans/bps.md. Read prompts/bps.md.
- Implement only card classic from plans/bps.md. Read prompts/bps.md.
- Implement only card configuration from plans/bps.md. Read prompts/bps.md.
- Implement only card parity-gate from plans/bps.md. Read prompts/bps.md.
- Implement only card cutover from plans/bps.md. Read prompts/bps.md.
