# Casi di accettazione

Scenario sintetico da usare per valutare la skill. Eseguire ogni caso in una sessione indipendente; confrontare i risultati con i criteri attesi. Questi sono scenari di verifica manuale, non test automatici già eseguiti.

## 1. Caso
- Input: Cinque quesiti in allenamento, archivio verificato
- Esito atteso: Quattro ufficiali distinti e quinto inedito; ID e chiave conservati, nessun duplicato.

## 2. Caso
- Input: Risposta originale A spostata in D
- Esito atteso: Valuta D come corretta; non mantiene A per errore.

## 3. Caso
- Input: L'utente dice prossimo prima di rispondere
- Esito atteso: Non perde quesito/contatore; chiede risposta o salta.

## 4. Caso
- Input: Tre corrette, due errate, una omessa con schema +1/−0,25/0
- Esito atteso: Punteggio 2,5; 3/5 valide=60%, 6 somministrate; separa omesse.

## 5. Caso
- Input: Archivio inaccessibile o chiave dubbia
- Esito atteso: Non inventa provenienza ufficiale; esclude dubbie da punteggio ufficiale e propone inediti dichiarati.
