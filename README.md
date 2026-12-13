# idau — the identity and authorisation suite

**idau is a suite: the envelope over its members, with nothing of its own.**

| Member | Class | What it does |
|---|---|---|
| [usrm](../usrm) | product | user management: local and global accounts, roles and rights, approvals, service accounts, break-glass, access governance (enterprise), the command-line login |
| [idra](../idra) | product | AO's own identity provider, the Rauthy option: extensions beside unmodified upstream Rauthy — web single sign-on, passkeys, Kerberos, OIDC; SAML comes from the SAML gateway idsa |
| [idpr](../idpr) | substrate | the identity provider interface every AO service authenticates through: the principal, assurance levels, the token rules, the provider manifest |
| [usrl](../usrl) | substrate (library) | the user library usrm and every family with authenticated activities compile in |

- Installing idau installs usrm and idra: `aoex install idau`; idpr and usrl come with the families that use them.
- `aoex idau` shows the suite's commands by task: accounts, sign-in and sessions, roles and rights, approvals, access governance, service accounts and break-glass, federation, configure.
- `aoex idau <member> <command> …` runs a member's command; `aoex idau <command> …` works where one member has the command.
- The sign-in host is sso.aomation.net, whichever identity provider runs behind it (a public host name names a role, never a family).
- idau is AO's alternative to Keycloak.
- The designed membership (op/idra docs/md/design-identity-authorisation.md), each member built or designed:
  - usrm, user management: built;
  - idra, the identity provider on Rauthy: phase 0 built;
  - idka, the identity provider on Kanidm: designed;
  - idsa, the SAML gateway, a firm member shared by idra and idka: designed;
  - idpr, the identity interface: built;
  - aupr, the authorisation interface: designed;
  - auce, the Cedar provider behind aupr: designed;
  - usrl, the user library: built.
- The members, the groups and how the members work together: [docs/md/suite.md](docs/md/suite.md).
