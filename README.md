# ML — Classificazione dei funghi con Machine Learning

Progetto del corso di Machine Learning e Data Mining: usa il dataset
[Secondary Mushroom](https://archive.ics.uci.edu/dataset/848/secondary+mushroom)
dell'UCI Machine Learning Repository per classificare i funghi come commestibili
o velenosi. Il dataset contiene 61.068 istanze e 20 caratteristiche.

## Metodologia

Il notebook esegue il caricamento e la pulizia dei dati, la gestione dei valori
mancanti e dei duplicati, la codifica delle variabili e la costruzione di
pipeline di preprocessing. Confronta modelli supervisionati (tra cui alberi
decisionali, Random Forest, boosting, SVM, reti neurali e metodi ensemble) e
metodi di clustering; usa Optuna per l'ottimizzazione degli iperparametri e
valuta le pipeline sul dataset.

## Contenuto

- `MLDM_complete_proj.ipynb` — notebook Python con analisi, esperimenti e
  risultati.
- `requirements.txt` — dipendenze per eseguire il notebook in locale.

La relazione PDF e i sorgenti LaTeX non sono inclusi nella versione pubblica
perché contengono dati identificativi degli autori.

## Installazione ed esecuzione

È richiesto Python 3. Dalla cartella del progetto, creare e attivare un ambiente
virtuale, quindi installare le dipendenze:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

Avviare Jupyter e aprire `MLDM_complete_proj.ipynb`:

```powershell
jupyter notebook MLDM_complete_proj.ipynb
```

Il notebook recupera il dataset online tramite `ucimlrepo`; è quindi necessaria
una connessione Internet. Alcuni esperimenti di ottimizzazione possono
richiedere tempo e risorse di calcolo.
