---
translated_from: {source: ../README.md, sha256: 7416c8ecc42b96aa8e4a1b64bf1f949fa52fb732c53bbcc1574f2c2acef4e751, lang: de}
---

# uars — die Suite für Benutzer und Rechte

**uars ist eine Suite: die Hülle um ihre Mitglieder, ohne etwas Eigenes.**

| Mitglied | Klasse | Was es tut |
|---|---|---|
| [usrm](../usrm) | Produkt | Benutzerverwaltung: lokale und globale Konten, Rollen und Rechte, Freigaben, Dienstkonten, Break-Glass, Zugriffs-Governance (Enterprise), die Anmeldung auf der Kommandozeile |
| [idpr](../idpr) | Substrat | die Identity-Provider-Schnittstelle, über die sich jeder AO-Dienst authentifiziert: der Principal, Vertrauensstufen, die Token-Regeln, das Provider-Manifest |
| [usrl](../usrl) | Substrat (Bibliothek) | die Benutzerbibliothek, die usrm und jede Familie mit authentifizierten Tätigkeiten einkompilieren |

- uars zu installieren installiert usrm: `aoex install --family uars`; idpr und usrl kommen mit den Familien, die sie nutzen.
- `aoex uars` zeigt die Kommandos der Suite nach Aufgabe: Konten, Anmeldung und Sitzungen, Rollen und Rechte, Freigaben, Zugriffs-Governance, Dienstkonten und Break-Glass, Konfigurieren.
- `aoex uars <member> <command> …` führt ein Kommando eines Mitglieds aus; `aoex uars <command> …` funktioniert, wo ein Mitglied das Kommando hat.
- Der Anmelde-Host ist sso.aomation.net, egal welcher Identity-Provider dahinter läuft (ein öffentlicher Host-Name nennt eine Rolle, nie eine Familie).
- Der eigene Anmeldeserver von AO ist die Suite [idas](../idas): der Identity-Provider idra; er wird statt Keycloak installiert, nie daneben.
- Noch ausstehend (entworfen in op/idra docs/md/design-identity-authorisation.md): aupr, die Autorisierungsschnittstelle; auce, Cedar.
- Die Mitglieder, die Gruppen und wie die Mitglieder zusammenarbeiten: [docs/md/suite.md](docs/md/suite.md).
