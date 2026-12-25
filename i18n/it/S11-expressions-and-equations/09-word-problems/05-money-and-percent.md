---
title: Denaro e percentuali
source: content/S11-expressions-and-equations/09-word-problems/05-money-and-percent.md
source_hash: "0766bee1"
translator: agent
reviewed_by: ""
---

Prezzi, sconti e risparmi danno molti problemi. Spesso ci sono decimali o percentuali, e allora servono le equazioni del Capitolo 8.

## Prezzi con decimali

::: example ex:wor-notebooks (Quaderni e una penna)
Compri 3 quaderni dello stesso prezzo e una penna da 1.60 euro. Paghi 9.40 euro. Quanto costa un quaderno?

Passo 1. Sia $n$ il prezzo di un quaderno in euro.

Passo 2. Il modello è $3n + 1.60 = 9.40$.

Passo 3. Togli 1.60: $3n = 7.80$. Dividi per 3: $n = 2.60$.

Passo 4. Un quaderno costa 2.60 euro. Verifica: $3 \cdot 2.60 + 1.60 = 7.80 + 1.60 = 9.40$.
:::

Se non ti piacciono i decimali, conta in centesimi. Allora il modello è $3m + 160 = 940$, dove $m$ è il prezzo in centesimi, e $m = 260$. È la stessa idea di quando si [[clearing-fractions|eliminano i denominatori]]: moltiplica entrambi i membri per 100.

## Sconti

Ai saldi una giacca costa il 20 per cento in meno. Il prezzo scontato è 48 euro. Qual era il prezzo pieno? La @fig:wor-discount divide il prezzo pieno in 5 parti uguali del 20 per cento ciascuna.

::: figure fig:wor-discount {fig=s11-wor-discount width=0.8}
Il prezzo pieno $p$ è il 100 per cento, in 5 parti del 20 per cento. Lo sconto toglie una parte, e le altre 4 parti sono il prezzo scontato di 48 euro. Quindi una parte è 12 euro.
:::

::: example ex:wor-discount (Prezzo pieno da un prezzo scontato)
Passo 1. Sia $p$ il prezzo pieno in euro.

Passo 2. Il prezzo scontato è l'80 per cento del prezzo pieno, quindi $0.8p = 48$.

Passo 3. Dividi per 0.8: $p = \frac{48}{0.8} = 60$.

Passo 4. Il prezzo pieno era 60 euro. Verifica: il 20 per cento di 60 è 12, e $60 - 12 = 48$.
:::

Puoi anche scrivere il modello come proporzione, $\frac{48}{p} = \frac{80}{100}$. La [[cross-multiplication|moltiplicazione in croce]] dà $80p = 4800$, quindi di nuovo $p = 60$. Le barre danno lo stesso risultato: 4 parti sono 48, quindi una parte è 12 e 5 parti sono 60.

L'equazione $p - 20 = 48$ non è un modello di questo sconto. Toglie 20 euro, non il 20 per cento. La sua soluzione $p = 68$ non supera la verifica, perché il 20 per cento di 68 è 13.60 e $68 - 13.60 = 54.40$.

::: pitfall pit:wor-percent-base (Percentuale di quale importo?)
Alcuni studenti aggiungono il 20 per cento di 48 al prezzo scontato: $48 + 9.60 = 57.60$. Questo è sbagliato, perché lo sconto è il 20 per cento del prezzo pieno, non del prezzo scontato. Confronta 57.60 con la storia: il 20 per cento di 57.60 è 11.52, e $57.60 - 11.52 = 46.08$, non 48. Chiedi sempre: percentuale di quale importo?
:::

Un prezzo che aumenta funziona nello stesso modo. Dopo un aumento del 10 per cento un biglietto costa 33 euro. Il nuovo prezzo è il 110 per cento del vecchio prezzo $p$, quindi $1.1p = 33$ e $p = 30$. Il vecchio prezzo era 30 euro.

## Risparmi

Ana ha 40 euro e risparmia 6 euro ogni settimana. Ben ha 70 euro e spende 4 euro ogni settimana. Dopo quante settimane hanno la stessa somma? La @fig:wor-savings mostra una tabella dei valori per le prime settimane.

::: figure fig:wor-savings {fig=s11-wor-savings width=0.8}
I soldi di Ana e di Ben dalla settimana 0 alla 6. Le due righe hanno lo stesso valore solo alla settimana 3, quando entrambi hanno 58 euro.
:::

::: example ex:wor-savings (Ana e Ben risparmiano)
Passo 1. Sia $w$ il numero di settimane.

Passo 2. Dopo $w$ settimane Ana ha $40 + 6w$ euro e Ben ha $70 - 4w$ euro. Il modello è $40 + 6w = 70 - 4w$.

Passo 3. Aggiungi $4w$ a entrambi i membri: $40 + 10w = 70$. Togli 40: $10w = 30$. Dividi per 10: $w = 3$.

Passo 4. Dopo 3 settimane hanno la stessa somma. Verifica: $40 + 18 = 58$ e $70 - 12 = 58$.
:::

Con la [[table-of-values|tabella]] cerchi la settimana giusta. L'equazione la trova subito, anche quando la risposta è fuori dalla tabella o non è un numero intero.

::: check chk:wor-money
1. Dopo uno sconto del 25 per cento, un gioco costa 30 euro. Qual era il prezzo pieno?
2. Un prezzo aumenta del 20 per cento e arriva a 54 euro. Qual era il vecchio prezzo?
3. Lea ha 25 euro e risparmia 5 euro ogni settimana. Max ha 60 euro e spende 2 euro ogni settimana. Dopo quante settimane hanno la stessa somma?
:::
