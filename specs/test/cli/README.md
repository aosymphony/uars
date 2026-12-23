# uars — the CLI scenario suite

- `scenarios.tab` is the table: one row per scenario, with its tier (a single command, or a journey); it is generated from the scenario files, never edited.
- `scripts/aoex.sh uars test cli all` runs them, one sandbox each, reporting by name; exit 77 from a case means SKIP.
- Scenarios are workflows: `wf/<name>.yaml` is the scenario.
- uars has no command of its own: `aoex uars` is the router's answer over the fleet register and the suites' groups, and every command is a member's.
- Every scenario runs in its own `$CASE_TMP` with a scratch AO_HOME and AO_DATA; its first step puts there what an installation holds and `aoex uars` reads: the register, the suites' groups, and the command list of every member built on the host.
- A member a scenario needs and the host has not built makes the case a SKIP, not a failure.

## The scenarios

| Scenario | What it proves |
|---|---|
| `suite-members-and-self-test` | the members with role and installed state, the tasks in their order; of every task and member the first command answers through the suite with the member's own help, in the long form `aoex uars <member> <command>` and in the short form `aoex uars <command>`; a command of two members is refused with the members to name, an unknown word is refused |
| `set-policy-through-the-suite` | a parameter policy of `usrm list roles` set (dry run first), read back as the member's own `get policy` gives it, used with `--policy` and deleted — all through the suite, in the member's one store |
