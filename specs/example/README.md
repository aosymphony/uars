# UARS examples

What ships under `specs/example`: the runnable example of the suite, a workflow of aoex commands with its asserts.

- uars is the suite Users and rights; its commands are its members' commands.
- The example runs in its own sandbox: `AO_HOME`, `AO_DATA` and `HOME` are directories of the run; nothing of an installed estate is read or written.
- The run's first step puts into its own `AO_HOME` what `aoex uars` reads in an installation: the register, the suite's tasks, the members' command lists.
- A command one member has is typed in the suite's short form `aoex uars <command>`; a command of two members names its member.

## Run it

```sh
scripts/aoex.sh uars example uars-session-assurance
scripts/aoex.sh uars example --list
```

## The example

| Example | Members | What it shows |
|---|---|---|
| `uars-session-assurance` | usrm, idpr | an account added and logged in by usrm, its session judged by idpr |

## What the example shows

- usrm writes the session; idpr reads the same record: the principal, the level aal1 of a one-factor login.
- An action that needs aal1 is allowed; one that needs aal2 is answered with the step-up it needs (exit 1).
- `logout` is a command of both members: the short form is refused with the members to name, `aoex uars usrm logout` ends the session.
