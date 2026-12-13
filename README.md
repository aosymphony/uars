# idau — the identity and authorisation suite

**idau is a suite: the envelope over its members, with nothing of its own.**

| Member | Class | What it does |
|---|---|---|
| [usrm](../usrm) | product | user management: local and global accounts, roles and rights, approvals, service accounts, break-glass, access governance (enterprise), the command-line login |
| [idra](../idra) | product | AO's own identity provider: extensions beside unmodified upstream Rauthy — web single sign-on, passkeys, Kerberos, OIDC |
| [idpr](../idpr) | substrate | the identity provider interface every AO service authenticates through: the principal, assurance levels, the token rules, the provider manifest |
| [usrl](../usrl) | substrate (library) | the user library usrm and every family with authenticated activities compile in |

- Installing idau installs usrm and idra: `aoex install idau`; idpr and usrl come with the families that use them.
- `aoex idau` shows the suite's commands by task: accounts, sign-in and sessions, roles and rights, approvals, access governance, service accounts and break-glass, federation, configure.
- `aoex idau <member> <command> …` runs a member's command; `aoex idau <command> …` works where one member has the command.
- The sign-in host is sso.aomation.net, whichever identity provider runs behind it (a public host name names a role, never a family).
- Still to come (designed in op/idra docs/md/design-identity-authorisation.md): aupr, the authorisation interface; idka, Kanidm; auce, Cedar; idsa, the SAML gateway.
- The members, the groups and how the members work together: [docs/md/suite.md](docs/md/suite.md).
