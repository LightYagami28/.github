# Observability

Questo repository contiene solo file di documentazione e modelli: non c'è un
servizio in esecuzione, quindi non ci sono metriche, log o tracce da
raccogliere.

Gli unici segnali da guardare sono quelli del repository stesso:

- **Pipeline** (`.gitlab-ci.yml`): esito di `python ci/verify_docs.py`, che
  controlla file obbligatori, `CITATION.cff`, spazi finali e link locali.
- **Analisi statica**: la configurazione in `sonar-project.properties`, quando
  il progetto è collegato a SonarCloud.
- **Stato dei file**: `CHANGELOG.md` per cosa è cambiato e `CITATION.cff` per
  come citare il repository.

Non ci sono soglie o avvisi automatici oltre all'esito della pipeline: una
pipeline rossa è il segnale che qualcosa nella documentazione va sistemato.
