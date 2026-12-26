# uars — the users and rights suite

**uars is a suite: the envelope over its members, with nothing of its own.**
It is AO's users and rights: who may sign in, and what each account may do.
Users and rights (usrm, idpr) are part of the base that is in every installation; the sign-in server is chosen at install.

| Member | Class | What it does |
|---|---|---|
| [usrm](../usrm) | product | user management: local and global accounts, roles and rights, approvals, service accounts, break-glass, access governance (enterprise), the command-line login |
| [idpr](../idpr) | substrate | the identity provider interface every AO service authenticates through: the principal, assurance levels, the token rules, the provider manifest |
| [usrl](../usrl) | substrate (library) | the user library usrm and every family with authenticated activities compile in |

- Installing uars installs usrm: `aoex install --family uars`; idpr and usrl come with the families that use them.
- `aoex uars` shows the suite's commands by task: accounts, sign-in and sessions, roles and rights, approvals, access governance, service accounts and break-glass, configure.
- `aoex uars <member> <command> …` runs a member's command; `aoex uars <command> …` works where one member has the command.
- The sign-in host is sso.aomation.net, whichever identity provider runs behind it (a public host name names a role, never a family).
- AO's own sign-in server is the suite [idas](../idas): the identity provider idra; it is installed instead of Keycloak, never beside it.
- Still to come (designed in op/idra docs/md/design-identity-authorisation.md): aupr, the authorisation interface; auce, Cedar.
- The members, the groups and how the members work together: [docs/md/suite.md](docs/md/suite.md).
- [The manifesto](docs/md/manifesto.md) and [its promises](docs/md/promises.md) — the suite's.
- [The configuration](docs/md/configs.md) — none of its own; the members'.
- [Why we win](docs/md/why-we-win.md) — where the suite leads, each claim with the row of the gap analysis it rests on.
