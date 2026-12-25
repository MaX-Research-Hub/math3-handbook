---
title: Riepilogo
source: content/S13-data-and-chance/04-range-quartiles/summary.md
source_hash: "521fc2a3"
translator: agent
reviewed_by: ""
---

- All'inizio del capitolo, due linee di autobus avevano lo stesso ritardo medio, 6 minuti, ma i ritardi della linea B erano molto più dispersi. Un indice di posizione centrale ha bisogno di un indice di dispersione accanto.
- Il campo di variazione è il valore massimo meno il valore minimo. Aggiungere un numero a ogni valore non lo cambia, e moltiplicare ogni valore per un numero positivo $k$ lo moltiplica per $k$ (@prop:spr-range-shift). Un valore anomalo può cambiare molto il campo di variazione.
- Il quartile inferiore $Q_1$ è la mediana della metà inferiore dei dati in ordine, e il quartile superiore $Q_3$ è la mediana della metà superiore. Quando il numero di valori è dispari, la mediana non appartiene a nessuna delle due metà. Altri libri e calcolatrici possono usare regole leggermente diverse.
- Il valore minimo, $Q_1$, la mediana, $Q_3$ e il valore massimo sono in ordine (@prop:spr-order). Circa un quarto dei dati si trova in ciascuna delle quattro parti.
- Lo scarto interquartile $Q_3 - Q_1$ è la dispersione della metà centrale. Con almeno 6 valori, un valore massimo più grande cambia il campo di variazione ma non lo scarto interquartile (@prop:spr-iqr-resists).
- Lo scarto medio assoluto è la media delle distanze dei valori dalla loro media. È 0 esattamente quando tutti i valori sono uguali, e non è mai maggiore del campo di variazione (@prop:spr-mad-zero). La somma delle differenze con segno è sempre 0, quindi non misura nulla.
- Usa la mediana con lo scarto interquartile per dati asimmetrici o con valori anomali, e la media con lo scarto medio assoluto per dati senza valori anomali.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $Q_1$ | il quartile inferiore, la mediana della metà inferiore dei dati in ordine | @sec:spr-quartiles |
| $Q_3$ | il quartile superiore, la mediana della metà superiore dei dati in ordine | @sec:spr-quartiles |
