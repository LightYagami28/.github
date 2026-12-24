# File predefiniti della community

![Linguaggio](https://img.shields.io/badge/Linguaggio-Python-3776AB?logo=python&logoColor=white)
![Licenza](https://img.shields.io/badge/Licenza-Proprietaria-red)
[![Stelle][stars-badge]][repo-url]

Questo repository contiene i file di comunità che GitHub applica ai repository
dell'account che non ne hanno uno proprio: [codice di
comportamento](CODE_OF_CONDUCT.md), [guida ai contributi](CONTRIBUTING.md),
[politica di sicurezza](SECURITY.md), [supporto](SUPPORT.md), modelli di issue,
di pull request e di discussione.

Un repository che contiene un file con lo stesso nome usa il proprio e ignora
questo.

**Stato:** attivo. I file sono verificati dalla pipeline definita in
`.gitlab-ci.yml`.

**Requisiti:** Python 3 per lo script di verifica. La pipeline usa
l'immagine `python:3.14.10-alpine`.

**Verifica:**

```sh
python ci/verify_docs.py
```

Lo script controlla che i file obbligatori esistano e non siano vuoti, le
chiavi richieste di `CITATION.cff`, gli spazi finali nei Markdown e che i link
locali si risolvano.

**Percorsi:**

| Percorso | Cosa è |
| --- | --- |
| `CODE_OF_CONDUCT.md` | Contributor Covenant 2.1, in italiano |
| `CONTRIBUTING.md` | Flusso di lavoro per le modifiche |
| `SECURITY.md` | Come segnalare una vulnerabilità |
| `SUPPORT.md` | Dove chiedere aiuto |
| `CHANGELOG.md` | Registro delle modifiche |
| `CITATION.cff` | Come citare il progetto |
| `OBSERVABILITY.md` | Note di monitoraggio |
| `.github/ISSUE_TEMPLATE/` | Modelli issue e `config.yml` |
| `.github/PULL_REQUEST_TEMPLATE.md` | Modello di pull request |
| `.github/DISCUSSION_TEMPLATE/` | Moduli `ideas`, `q-a`, `announcements` |
| `ci/verify_docs.py` | Script di verifica della documentazione |
| `.gitlab-ci.yml` | Pipeline che esegue lo script |
| `.markdownlint.json` | Regole di stile Markdown |
| `sonar-project.properties` | Configurazione dell'analisi SonarCloud |

**Licenza:** il contenuto è distribuito con la licenza in [LICENSE](LICENSE):
copyright di Light Yagami, tutti i diritti riservati. Non è una licenza open
source. Le licenze non si ereditano: ogni repository ha la propria.

**Citazione:** se usi questi file, cita il progetto come descritto in
`CITATION.cff`.

**Manutenzione:** Light Yagami.

[license-badge]: https://img.shields.io/github/license/LightYagami28/.github
[stars-badge]: https://img.shields.io/github/stars/LightYagami28/.github
[repo-url]: https://github.com/LightYagami28/.github
