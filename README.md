# NLP Project: Cloze Task con Modelli LSTM

Questo progetto implementa una soluzione di Natural Language Processing (NLP) per il **Cloze Task** (attività di completamento del testo), dove il modello deve prevedere la parola mancante (mascherata) in una data frase. L'architettura principale è basata su reti **LSTM (Long Short-Term Memory)** in PyTorch.

---

## ⚙️ Struttura del Repository

Il repository contiene il codice necessario per la preparazione dei dati, l'addestramento e la valutazione del modello:

* **`train.txt` / `test.txt`**: File di testo grezzo contenenti il corpus utilizzato per l'addestramento e il testing del modello.
* **`vocab.json`**: Dizionario JSON che mappa ogni parola unica del corpus a un ID numerico (`word_to_index`), essenziale per l'embedding e la rete neurale.
* **`esempio_1.ipynb` / `project2.ipynb`**: Notebook Jupyter per l'esecuzione del training, l'analisi del dataset e la valutazione intermedia del modello.
* **`test_project.ipynb`**: Notebook specifico per testare il modello finale con input mascherato e visualizzare le predizioni.

---

## Esclusione dei File di Grandi Dimensioni (Importante)

I file del modello addestrato (pesi) sono stati **esclusi** dal repository tramite il file `.gitignore` per rispettare il limite di dimensione di 100 MB imposto da GitHub.

### File Esclusi dalla Cronologia:

* **Modelli Addestrati:** `best_model.pth`, `best_cloze_model.pth`, `cbt_cloze_model.pth`, `cloze_lstm_model.pth`
* **Dataset Voluminosi:** Se il file `train.txt` supera i 100 MB, è stato rimosso dalla cronologia.
* **Ambienti:** Qualsiasi cartella di ambiente virtuale (`venv/` o `myenv/`) è stata esclusa.

### Come Eseguire il Progetto (Requisiti)

Per eseguire e riprodurre i risultati del progetto in locale:

1.  **Dipendenze:** Installare le librerie necessarie (principalmente **PyTorch** e le dipendenze NLP).
2.  **Dataset:** Se il file `train.txt` supera i 100 MB, devi scaricarlo da una fonte esterna e posizionarlo nella directory radice del progetto.
3.  **Rigenerazione del Modello:** Eseguire i Notebook (`project2.ipynb` o `esempio_1.ipynb`) per addestrare il modello e rigenerare i file di vocabolario e il modello addestrato (`.pth`).

---

## Architettura del Modello (LSTM per Cloze)

Il modello segue la classica architettura Sequence-to-Sequence (o un semplice modello Encoder-LSTM) adattato per il Cloze Task:

1.  **Embedding Layer:** Mappa i token numerici (`vocab.json`) in vettori densi.
2.  **LSTM Layer:** Elabora la sequenza di token (la frase con il token `<mask>`) per comprendere il contesto circostante.
3.  **Fully Connected Layer:** Il layer di output prevede la probabilità per ciascuna parola nel vocabolario (`vocab_size`) di essere la parola mascherata.
