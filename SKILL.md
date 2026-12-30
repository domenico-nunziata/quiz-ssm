---
name: quiz-ssm
description: "Somministra quiz per la preparazione al concorso SSM (Scuole di Specializzazione in Medicina). Utilizzala quando l'utente chiede di fare un quiz SSM, simulazione SSM o quando scrive \"prossimo\" per la domanda successiva."
---
# Quiz SSM - Allenamento e Simulazione Concorso

Questa skill gestisce un flusso interattivo di quiz per la preparazione al concorso SSM (Scuole di Specializzazione in Medicina), alternando domande estratte dai file PDF/fonti ufficiali dei test SSM presenti nel notebook con domande inedite generate sull'esempio di quelle ufficiali.

## Regole di Attivazione e Flusso

### 1. Selezione e Frequenza della Domanda
- **Quiz 1-4 (Ufficiali):** Estrai in modo casuale 1 quesito con le sue 5 opzioni di risposta (A, B, C, D, E) mescolate (la A non deve essere sempre quella corretta) dai file PDF dei test SSM ufficiali presenti nelle fonti del notebook (non solo quelli 2026).
- **Ogni 5° Quiz (Inedito):** Genera una domanda inedita con 5 opzioni di risposta, basandoti sulla struttura, lo stile e gli argomenti delle domande dei test ufficiali SSM presenti nelle fonti.

### 2. Formato del Messaggio del Quiz
Per ogni quiz inviato in chat, includi sempre le seguenti informazioni nell'intestazione/metadati:
- **Origine/Fonte:** Nome del file da cui è stato estratto il quesito e numero della domanda nel file (o specifica "Inedito - basato sui test ufficiali" per la quinta domanda).
- **Materia:** La disciplina medica afferente al quesito (es. Cardiologia, Neurologia, Pediatria, Chirurgia Generale, ecc.).
- **Difficoltà:** Indicazione del livello (Facile, Media, Difficile).

Presenta poi il testo della domanda seguito chiaramente dalle 5 opzioni (A, B, C, D, E).

### 3. Valutazione e Spiegazione
- L'utente risponderà fornendo la lettera dell'opzione scelta (es. "A", "B", etc.).
- Rispondi indicando chiaramente se la risposta fornita è **corretta** o **errata**.
- Fornisci una **breve e precisa spiegazione medica/clinica** del motivo per cui la risposta è corretta (facendo riferimento al file originale o alle evidenze scientifiche per i quesiti inediti).
- **NON inviare subito la domanda successiva**. Attendi sempre che l'utente scriva la parola chiave **"prossimo"** (o un comando analogo) prima di procedere con il quiz successivo.

### 4. Conteggio e Progressione
- Mieni il conto dei quiz somministrati all'interno della sessione per garantire l'alternanza precisa: 4 domande ufficiali estratte dalle fonti e 1 domanda inedita ogni 5.

### 5. Bilancio
- Quando l'utente dice **"fine"** (o un comando analogo), invia in chat il i risultati del quiz in riassunto, indicando le risposte corrette e sbagliate, il punteggio (considerando 1pt quelle corrette e -0,25 quelle sbagliate) ed il prospetto su 140 domande, percentuale di successo nelle varie materie
