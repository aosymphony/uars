---
kind: analysis
topic: promises
area: common
---

# AO Users and Rights Suite — the promise ledger

Every value, proposition and maxim of [the manifesto](manifesto.md) is a promise; this ledger says which ones are kept today and which work keeps the rest. The suite has no code: its evidence is its members' and the registry's.
Paths are relative to the fleet's `op/` unless they name `cl/`.

| no | promise | state | evidence | the work that keeps it |
|---|---|---|---|---|
| V1 | The members' products over a suite's second copy of them | **kept** | this repo holds documents and `specs/deploy/host/repo.conf` only — no `Cargo.toml`, no `specs/run/` | — |
| V2 | One install over a list of parts to remember | **kept** | `specs/deploy/host/repo.conf: DEP_FAMILIES="usrm"` | — |
| V3 | One rights check over a rule set per product | **kept** | `aoex usrm compile access`, `check access`, `authorize` (`usrm/specs/run/cli/cli.yaml`); the access checks are the user library's, compiled into every family with authenticated activities (`ao/REPOS.toml`: `[repo.usrl]`) | — |
| 1 | The suite is an envelope: everything it offers, its members offer. | **kept** | `INSTALL_STEPS="owner docs"` (`specs/deploy/host/repo.conf`); the commands are usrm's and idpr's (`ao/specs/catalogs/suites.yaml`, suite `uars`) | — |
| 2 | Installing the suite installs its product; its substrates come with the families that use them. | **kept** | `specs/deploy/host/repo.conf: DEP_FAMILIES="usrm"` (“its substrates idpr and usrl come with their users”); `ao/specs/deploy/family-deps.yaml` (`family: uars`, `require: [uars, usrm, ao]`); `ao/REPOS.toml`: `[repo.usrl]` is a library, never installed by name | — |
| 3 | The suite has one command surface: its members' commands, grouped by task. | **kept** | `ao/specs/catalogs/suites.yaml` (suite `uars`: nine tasks over usrm and idpr; usrl is a library without commands); gates `check-suites.py` and `check-suite-groups.py` (`ao/gate`); [suite.md](suite.md) generated from it | — |
| 4 | The suite has one GUI: its products, and its commands by task. | **kept** | `guip/gui-svelte/src/lib/suiteproducts.ts` (the Products view, the members derived from the registry); gate `check-suite-gui.py` (`ao/gate`) | — |
| 5 | The members work together: user management stands on the user library, and every service reads a sign-in through the identity provider interface. | **partly kept** | `usrm/cli/Cargo.toml` (usrm on `usrl-lib`); `idpr/lib/user` (an AO session of user management becomes the AO principal; usrm's subject links are idpr's link table); [suite.md](suite.md), How the members work together. Missing: the suite has no scenario across its members (`specs/test/cli`) and no example workflow (`specs/example/wf`) | a suite scenario: an account, its role, a sign-in read through idpr, the access check |
| 6 | Whichever sign-in server runs, the accounts, the roles and the rights are managed here. | **kept** | `ao/REPOS.toml`: `[repo.uars]`, `[repo.usrm]`, `[repo.idpr]`, `[repo.usrl]` `need = "always"`; `aoex usrm add identity` for an outside provider, `aoex idpr login code`, `login saml` (`ao/specs/catalogs/suites.yaml`, task Sign-in and sessions) | — |
| M1 | An account list per product is a rights problem per product. | **kept** | one account plane: `usrl-lib` is the one crate every family with authenticated activities compiles in (`ao/REPOS.toml`: `[repo.usrl]`) | — |

kept 9 · partly kept 1 · not yet kept 0
