---
title: Cambia l'unità
source: content/S6-decimals-and-percent/08-metric-system/03-metric-convert.md
source_hash: "a1f425ff"
translator: agent
reviewed_by: ""
---

L'altezza di Ben è 1.32 m, 132 cm oppure 1320 mm. Quando cambiamo l'unità, la lunghezza resta la stessa, ma il numero cambia. In questa sezione impari come cambia il numero, e perché.

## Unità più piccola, più numeri

Un metro è lungo e un centimetro è corto. Quindi una lunghezza ha bisogno di più centimetri che di metri. Un metro è 100 cm, quindi ogni metro dà 100 centimetri. Due metri danno $2 \times 100 = 200$ cm, e 1.32 m danno $1.32 \times 100 = 132$ cm.

La @fig:metric-ladder mostra le unità di lunghezza come i gradini di una scala. Il chilometro (km) è in cima: 1 km è 1000 m. Per scendere di un gradino, a un'unità più piccola, moltiplica. Per salire di un gradino, a un'unità più grande, dividi.

::: figure fig:metric-ladder {fig=s6-metric-ladder width=0.85}
Una scala con le unità km, m, cm e mm. Scendendo di un gradino si moltiplica per 1000, poi per 100, poi per 10. Salendo di un gradino si divide per gli stessi numeri.
:::

::: proposition prop:metric-change (Cambia l'unità)
Per cambiare una misura in un'unità 10, 100 o 1000 volte più piccola, moltiplica il numero per 10, 100 o 1000. Per cambiarla in un'unità 10, 100 o 1000 volte più grande, dividi il numero per 10, 100 o 1000.
:::

::: proof (Perché funziona)
Prendi il passaggio da metri a centimetri. Ogni metro è 100 cm. Quindi una lunghezza di $n$ metri è $n$ gruppi di 100 cm, cioè $n \times 100$ cm. Questo vale anche quando $n$ è un numero decimale: 0.01 m è 1 cm, quindi ogni centesimo di metro dà 1 cm. La @fig:metric-move mostra 2.45 m nella tabella del valore posizionale. 2 m danno 200 cm, 4 decimi di metro danno 40 cm e 5 centesimi di metro danno 5 cm. Quindi ogni cifra si sposta di due posizioni verso sinistra: 2.45 m è 245 cm. Per tornare indietro, ogni centimetro è $\frac{1}{100}$ m, quindi 245 cm è $245 \div 100 = 2.45$ m. Le altre unità funzionano nello stesso modo.
:::

::: figure fig:metric-move {fig=s6-metric-move width=0.9}
Una tabella del valore posizionale. La prima riga è 2.45 m. La seconda riga è 245 cm. Ogni cifra si sposta di due posizioni verso sinistra, perché moltiplichiamo per 100.
:::

La virgola non si muove nella tabella. Si muovono le cifre. Questa è la regola del Capitolo 2 per una moltiplicazione per 10, 100 o 1000.

::: example ex:metric-km (A scuola a piedi)
Lan cammina 1.4 km per andare a scuola. Quanti metri sono? Un metro è più piccolo di un chilometro, quindi moltiplichiamo: $1.4 \times 1000 = 1400$. Lan cammina 1400 m.
:::

::: example ex:metric-cm-to-m (Un salto in lungo)
Ben salta 285 cm. Scrivi la lunghezza in metri. Un metro è più grande di un centimetro, quindi dividiamo: $285 \div 100 = 2.85$. Ben salta 2.85 m.
:::

::: example ex:metric-mm-to-cm (Una vite)
Una vite è lunga 35 mm. In centimetri è $35 \div 10 = 3.5$ cm.
:::

## Controlla la direzione

Prima di scrivere la risposta, fatti una domanda: «La nuova unità è più grande o più piccola?» Se è più piccola, te ne servono di più, quindi il numero deve crescere. Se è più grande, te ne servono meno, quindi il numero deve diminuire.

::: pitfall pit:metric-wrong-way (Moltiplicare o dividere?)
Kim cambia 250 cm in metri e scrive 25000 m. Sono 25 km, quanto una lunga strada. Un nastro di 250 cm non è così lungo. Kim ha moltiplicato, ma un metro è più grande di un centimetro, quindi deve dividere: $250 \div 100 = 2.5$ m. Un controllo veloce fa trovare l'errore: 250 cm è un po' più di 2 m.
:::

::: pitfall pit:metric-two-steps (Due gradini in giù)
Per cambiare chilometri in centimetri, scendi di due gradini: moltiplica per 1000 e poi per 100. Quindi 0.3 km è 300 m, che è $300 \times 100 = 30000$ cm. Non basta moltiplicare per 100.
:::

::: check chk:metric-convert
1. Scrivi in centimetri: 3 m, 0.75 m, 4.2 m.
2. Scrivi in metri: 600 cm, 2500 mm, 3.6 km.
3. Ben dice che 45 mm è 450 cm. Ha ragione? Usa la scala delle unità per spiegare.
:::
