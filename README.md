# idau — the identity and authorisation suite

**idau is a suite: the envelope over its members, with nothing of its own.**

| Member | Class | What it does |
|---|---|---|
| [usrm](../usrm) | product | user management: local and global accounts, roles and rights, approvals, service accounts, break-glass, access governance (enterprise), the command-line login |
| [idpr](../idpr) | substrate | the identity provider interface every AO service authenticates through: the principal, assurance levels, the token rules, the provider manifest |
| [usrl](../usrl) | substrate (library) | the user library usrm and every family with authenticated activities compile in |

- Installing idau installs usrm: `aoex install idau`; idpr and usrl come with the families that use them.
- `aoex idau` shows the suite's commands by task: accounts, sign-in and sessions, roles and rights, approvals, access governance, service accounts and break-glass, configure.
- `aoex idau <member> <command> …` runs a member's command; `aoex idau <command> …` works where one member has the command.
- The sign-in host is sso.aomation.net, whichever identity provider runs behind it (a public host name names a role, never a family).
- AO's own sign-in server is the suite [idas](../idas): the identity provider idra; it is installed instead of Keycloak, never beside it.
- Still to come (designed in op/idra docs/md/design-identity-authorisation.md): aupr, the authorisation interface; auce, Cedar.
- The members, the groups and how the members work together: [docs/md/suite.md](docs/md/suite.md).
