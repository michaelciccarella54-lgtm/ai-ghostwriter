# AI Ghostwriter – Generazione automatica di testo

## Descrizione del progetto

Progetto di Deep Learning sviluppato in Python e TensorFlow
per la generazione automatica di testo attraverso reti
neurali ricorrenti GRU (Gated Recurrent Unit).

L'obiettivo è riprodurre alcune caratteristiche dello stile
letterario di William Shakespeare e Dante Alighieri.

## Tecnologie utilizzate

- Python
- TensorFlow
- Keras
- NumPy
- Requests
- Matplotlib
- Jupyter Notebook
- Visual Studio Code

## Funzionalità

- Download automatico dei testi letterari.
- Tokenizzazione a livello di carattere.
- Creazione dei dataset di addestramento.
- Costruzione e addestramento di reti neurali GRU.
- Generazione automatica di testo.
- Sperimentazione con differenti temperature.
- Salvataggio dei modelli tramite checkpoint.
- Visualizzazione e confronto della training loss.

## Risultati

| Caratteristica | Shakespeare | Dante |
|---|---:|---:|
| Caratteri totali | 1.115.394 | 551.846 |
| Caratteri unici | 65 | 69 |
| Parametri | 428.097 | 430.149 |
| Lunghezza sequenze | 100 | 80 |
| Epoche | 10 | 20 |
| Tempo di training | 214,22 s | 208,31 s |
| Loss finale | 1,3978 | 1,3541 |

## Analisi della temperatura

Sono state sperimentate tre temperature per la generazione
del testo di Dante:

- 0.2: testo più prevedibile e ripetitivo.
- 1.0: maggiore varietà del testo.
- 2.0: maggiore casualità e minore coerenza.

## Installazione

Installare le dipendenze necessarie:

    pip install -r requirements.txt

Aprire il notebook ai_ghostwriter.ipynb ed eseguire
le celle in ordine.

## Conclusioni

Entrambi i modelli hanno mostrato una progressiva
riduzione della loss durante l'addestramento.

Le reti neurali sono riuscite ad apprendere alcune
caratteristiche linguistiche dei rispettivi autori.

I testi generati presentano ancora limiti grammaticali
e semantici. Inoltre, l'assenza di un dataset di
validazione non permette di valutare la capacità
di generalizzazione dei modelli.

## Possibili sviluppi futuri

- Introduzione di un dataset di validazione.
- Ottimizzazione degli iperparametri.
- Sperimentazione con architetture LSTM e Transformer.
- Creazione di un'interfaccia interattiva.
- Addestramento su ulteriori autori.

## Contesto

Progetto realizzato durante il percorso formativo EPICODE,
nell'ambito del Deep Learning e del Natural Language
Processing (NLP).
