# folio - handoff 9.3

23/12/2026. Partenza: 9.2. Solo `index.html` (più versione in `sw.js` e `README.md`); `ponte.html` non cambia.

## Fatto

1. **Copia e taglia** [fatto]: gestore proprio su `copy` e `cut` (`suCopia`). Negli appunti vanno tre versioni: testo semplice scritto da folio (`testoDiCopia`: una riga per blocco, un solo a capo fra le voci, "- " per i punti, numero vero per le voci numerate anche se la selezione parte a metà elenco, "- [ ]" e "- [x]" per le caselle, rientro per i sottolivelli, tabulazioni fra le celle delle tabelle), html pulito (`htmlDiCopia`) e markdown di folio (tipo `text/x-folio-md`). Quello che a schermo è ripiegato non si copia.
2. **Incolla da folio a folio** [fatto]: se negli appunti c'è il markdown di folio, l'incolla lo usa: formati e immagini tornano com'erano. Dentro una tabella resta l'incolla di testo.
3. **Immagini nella copia** [fatto]: nell'html le immagini incorporate viaggiano come dati (`data:`), non con l'indirizzo provvisorio. I dati si preparano appena la selezione tocca un'immagine (`preparaDatiCopia`), con un tetto di 24 MB per copia; oltre il tetto l'immagine resta come percorso.
4. **Barra dell'immagine** [fatto]: due pulsanti nuovi. "Copia l'immagine" la mette negli appunti come PNG (per un'immagine collegata dal web, che il browser non lascia leggere, copia l'indirizzo). "Scarica l'immagine" scarica il file; su telefono apre il pannello di condivisione. Con un'immagine scelta e nessun testo selezionato, Ctrl+C copia l'immagine.
5. **Immagine e testo** [deciso]: un'immagine sta sempre in un paragrafo suo. I paragrafi misti si dividono alla resa (`separaImmagini` in `mdVersoHtml`), dopo un incolla e mentre si scrive accanto a un'immagine (`separaDoveScrivo`, a composizione finita su telefono). Un paragrafo di sole immagini resta com'è. Il file di un Foglio già esistente cambia solo alla prima modifica, come sempre.
6. **Tasto di sincronizzazione** [fatto]: `#stato` è ora un pulsante. Senza Dropbox resta il lampo del salvataggio [deciso]; con Dropbox è sempre visibile in alto a destra, gira durante l'allineamento, diventa rosso su errore (il motivo è nel suggerimento) e al tocco sincronizza (`toccoSync`, `aggiornaTastoSync`). L'allineamento all'apertura partiva già da solo: ora si vede.
7. **Backup** [fatto]: tolto l'avviso all'ingresso. Se c'è un backup da fare (`backupDaFare`: modifiche non esportate, più di 2 Fogli, oltre 7 giorni) compare un puntino sull'ingranaggio; aprendo le Impostazioni sparisce per 7 giorni (`backupVisto`, solo su quel dispositivo) e nel riquadro Backup resta l'avvertenza evidenziata finché non si esporta. Con Dropbox collegato nessun promemoria [proposto].
8. **Barra in verticale** [fatto]: posizioni nuove "A sinistra" e "A destra" (`barraPosizione`), dalle Impostazioni o trascinando la barra con il puntatore al bordo laterale (guida verticale). Attrezzi in colonna con scorrimento; la barra dell'immagine diventa una seconda colonna verso il testo. Il Foglio le lascia 64 px sul suo lato solo quando il margine non basta. Solo su schermi larghi (da 900 px) [deciso]: su schermo stretto la barra resta in alto e la scelta non si perde.
9. **Preferiti** [fatto]: "Chiudi tutti i Gruppi" e "Apri tutti" valgono anche per loro (`tuttoChiuso`).
10. **Righe che si spostano** [fatto]: presa nel margine sinistro (`avviaSpostaRighe`). Col mouse compare sulla riga su cui si passa; col dito sta accanto alla riga dove c'è il cursore. Trascinandola la riga cambia posto subito e le altre scivolano; vicino ai bordi il Foglio scorre. Un tocco senza trascinare sceglie tutta la riga. Da tastiera Alt + Maiuscole + freccia. Si annulla con Ctrl+Z.
11. **Cosa si sposta** [proposto]: paragrafi, titoli, immagini, tabelle, citazioni, blocchi di codice; negli elenchi la singola voce, dentro il suo elenco (con le sue sottovoci); un elenco di una voce sola si sposta intero. Dentro le tessere le righe si spostano nella loro tessera.
12. **Titoli chiusi** [proposto]: un titolo chiuso porta con sé tutto il suo paragrafo; una riga lasciata dentro a un paragrafo chiuso lo riapre.
13. **Benvenuto e dizionario**: righe nuove nel Foglio di benvenuto (italiano e inglese) e testi nuovi nel dizionario `EN`.
14. **Versione e impronte**: 9.3 in `VERSIONE_APP`, `sw.js` e `README.md`; impronte dei due script ricalcolate (punto 129 delle istruzioni).

## Prove fatte

15. Chromium 1.280 x 800 e telefono emulato (Pixel 7): copia di elenchi puntati, numerati (anche da metà elenco), annidati, caselle, tabelle e citazioni; copia e incolla veri fra due Fogli con un'immagine; copia PNG e scaricamento dell'immagine; scrittura prima e dopo un'immagine; barra a sinistra, a destra, arrotolata, a 960 px, su schermo stretto, sganciata e riagganciata col trascinamento; spostamento di paragrafi, voci, voci annidate e titoli chiusi con mouse, dito e tastiera, con annulla; tessere e tema scuro; puntino del backup e avvertenza; tasto di sincronizzazione fermo, in giro e in errore (Dropbox irraggiungibile). Nessun errore in console.

## Da verificare

16. **Incolla in Word e Outlook** [da verificare]: le immagini incorporate nell'html funzionano negli editor web; nei programmi da scrivania va provato.
17. **iPhone e Android veri** [da verificare]: presa col dito con la tastiera aperta, copia dell'immagine (Safari chiede il gesto dell'utente), pannello di condivisione per "Scarica".
18. **Sincronizzazione vera** [da verificare]: tasto in alto a destra con un Dropbox collegato (giro all'apertura, errore, tocco).

## 9.3.1

19. **Aggancio laterale della barra** [fatto]: trascinandola verso un lato la barra si ferma contro il bordo e l'aggancio scattava solo portando il puntatore fino al bordo stesso. Ora basta spingerla 24 px oltre il punto in cui si ferma (`SPINTA_LATO`); resta valido anche il puntatore al bordo. Provato da "In alto" verso sinistra e verso destra a 1.440 x 800.

## 9.3.2

20. **Aggancio in verticale, regola nuova** [deciso]: su schermo largo la barra, spinta contro il bordo alto o basso, si mette in verticale sul lato della metà in cui la si rilascia (sinistra o destra) e si centra a metà altezza del riquadro del Foglio (sotto al sommario, senza la barra di scorrimento). Spinta di lato resta libera e orizzontale, accostata a quel lato, come nella 9.2. Sostituisce l'aggancio laterale dei punti 8 e 19. "In alto" e "Sopra la tastiera" su schermo largo si scelgono dalle Impostazioni; su schermo stretto il trascinamento aggancia in cima e in fondo come prima.
21. **Pressione senza spostamento** [fatto]: la barra tenuta premuta e rilasciata senza muoverla torna dov'era.
22. **Prove**: Chromium 1.440 x 800: da "In alto" e da "Libera" verso il bordo basso e alto, nelle due metà; rilascio di lato e al centro (resta libera); pressione senza spostamento.

## 9.3.3

1. hora ora si chiama zenit e sta su `https://zenit.nautargo.com`: il ponte risponde al nuovo indirizzo (e ancora al vecchio), "Apri in zenit" e i collegamenti di ritorno dei Fogli nuovi portano al nuovo indirizzo.
2. I Fogli nuovi nascono nel Gruppo "zenit"; se nel Quaderno c'è già il Gruppo "hora" si continua a usare quello.
3. Restano con il vecchio nome, per non rompere i dati: l'indirizzo `#hora?id=...`, il campo `hora` dei Fogli, i messaggi `{ hora: ... }` del ponte.
4. Nei Fogli già creati il collegamento scritto nel testo punta ancora al vecchio indirizzo: dal menu del Foglio "Apri in zenit" porta a quello giusto.
5. Impronte della regola di sicurezza ricalcolate in `index.html` e `ponte.html`.
