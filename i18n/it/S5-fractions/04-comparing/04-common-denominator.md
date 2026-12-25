---
title: Taglia di nuovo le parti
source: content/S5-fractions/04-comparing/04-common-denominator.md
source_hash: "7597c95a"
translator: agent
reviewed_by: ""
---

I metodi veloci non funzionano per ogni coppia. Guarda di nuovo $\frac{3}{4}$ e $\frac{5}{7}$. Hanno numeratori diversi e denominatori diversi. Entrambe sono più di metà. Entrambe sono minori di 1. E le parti mancanti, $\frac{1}{4}$ e $\frac{2}{7}$, non sono tutte e due una parte sola. Ci serve un metodo che funzioni per ogni coppia.

## La stessa quantità con parti più piccole

L'idea è tagliare di nuovo le parti, in parti uguali più piccole. Guarda la @fig:cmp-cut-strip. La striscia in alto mostra $\frac{2}{3}$. Nella striscia in basso, tagliamo ogni terzo in 2 parti uguali. Ora la striscia ha 6 parti uguali e 4 di esse sono colorate.

::: figure fig:cmp-cut-strip {fig=s5-cmp-cut-strip width=0.95}
La striscia in alto mostra $\frac{2}{3}$. Nella striscia in basso, ogni terzo è tagliato in 2 parti uguali, quindi mostra $\frac{4}{6}$. La parte colorata ha la stessa lunghezza.
:::

Non abbiamo aggiunto né tolto nulla dalla striscia. La parte colorata ha la stessa lunghezza. Solo i nomi delle parti sono cambiati. Quindi $\frac{2}{3}$ e $\frac{4}{6}$ sono la stessa quantità: $\frac{2}{3} = \frac{4}{6}$. Quando tagliamo ogni parte in 2, il numero totale delle parti raddoppia, e anche il numero delle parti colorate raddoppia. Le frazioni che indicano la stessa quantità le trovi nel Capitolo 3.

## Confronta due terzi e tre quarti

Ora confronta $\frac{2}{3}$ e $\frac{3}{4}$. Vogliamo che entrambe le frazioni abbiano parti della stessa grandezza.

- Taglia ogni terzo in 4 parti uguali. Così l'intero ha $3 \times 4 = 12$ parti, e 2 terzi diventano $2 \times 4 = 8$ parti. Quindi $\frac{2}{3} = \frac{8}{12}$.
- Taglia ogni quarto in 3 parti uguali. Così l'intero ha $4 \times 3 = 12$ parti, e 3 quarti diventano $3 \times 3 = 9$ parti. Quindi $\frac{3}{4} = \frac{9}{12}$.

Ora entrambe le frazioni sono dodicesimi, e confrontiamo i numeratori: $\frac{8}{12} < \frac{9}{12}$. Quindi $\frac{2}{3} < \frac{3}{4}$.

Un denominatore che entrambe le frazioni possono avere è un **denominatore comune**. Qui 12 è un denominatore comune di $\frac{2}{3}$ e $\frac{3}{4}$. La parola «comune» vuol dire «di tutti e due». Un denominatore comune è un multiplo comune dei due denominatori: 12 è un multiplo di 3 e un multiplo di 4.

## Le due brocche

Ora possiamo rispondere alla domanda sulle brocche. Confronta $\frac{3}{4}$ e $\frac{5}{7}$. Un multiplo comune di 4 e 7 è $4 \times 7 = 28$. Guarda la @fig:cmp-cut-again. Ogni quadrato è tagliato in 4 colonne e 7 righe, quindi in 28 piccoli rettangoli uguali.

::: figure fig:cmp-cut-again {fig=s5-cmp-cut-again width=0.9}
Due quadrati della stessa grandezza, ciascuno tagliato in 28 piccoli rettangoli uguali. (a) 3 delle 4 colonne sono colorate: 21 piccoli rettangoli. (b) 5 delle 7 righe sono colorate: 20 piccoli rettangoli.
:::

- In (a), 3 delle 4 colonne sono colorate. La parte colorata è $\frac{3}{4}$. Ogni colonna ha 7 piccoli rettangoli, quindi i rettangoli colorati sono $3 \times 7 = 21$ piccoli rettangoli: $\frac{3}{4} = \frac{21}{28}$.
- In (b), 5 delle 7 righe sono colorate. La parte colorata è $\frac{5}{7}$. Ogni riga ha 4 piccoli rettangoli, quindi i rettangoli colorati sono $5 \times 4 = 20$ piccoli rettangoli: $\frac{5}{7} = \frac{20}{28}$.

21 è più di 20. Quindi $\frac{3}{4} > \frac{5}{7}$. La brocca A ha più succo. La differenza è di un piccolo rettangolo, $\frac{1}{28}$ di una brocca. Ecco perché a occhio non si vedeva. L'idea di Kim, «numeri più grandi, frazione più grande», ha dato la risposta sbagliata.

::: proposition prop:cmp-common-denominator (Ogni coppia si può confrontare)
Per confrontare due frazioni, scrivile con un denominatore comune. Il prodotto dei due denominatori è sempre un denominatore comune. Allora la frazione con il numeratore più grande è la frazione più grande.
:::

::: proof (Perché funziona)
Prendi il quadrato della @fig:cmp-cut-again. Taglialo in colonne per il primo denominatore e in righe per il secondo. Tutti i piccoli rettangoli hanno la stessa grandezza, e il loro numero è il prodotto dei denominatori. Ora ogni frazione copre un certo numero di piccoli rettangoli interi. Quindi tutte e due le frazioni contano la stessa piccola parte, e confrontiamo quante sono, come nella @sec:same-size-parts.
:::

## Un denominatore comune più piccolo

Il prodotto dei denominatori funziona sempre, ma a volte va bene anche un numero più piccolo. Per confrontare $\frac{5}{6}$ e $\frac{3}{4}$, il prodotto è 24. Ma anche 12 è un multiplo di 6 e di 4, ed è più piccolo.

::: example ex:cmp-twelfths (Cinque sesti e tre quarti)
Confronta $\frac{5}{6}$ e $\frac{3}{4}$. I multipli di 6 sono 6, 12, 18, 24. I multipli di 4 sono 4, 8, 12, 16. Il primo multiplo comune è 12. Taglia ogni sesto in 2 parti: $\frac{5}{6} = \frac{10}{12}$. Taglia ogni quarto in 3 parti: $\frac{3}{4} = \frac{9}{12}$. Quindi $\frac{5}{6} > \frac{3}{4}$, di $\frac{1}{12}$.
:::

::: example ex:cmp-one-is-multiple (Un denominatore è un multiplo dell'altro)
Confronta $\frac{3}{5}$ e $\frac{7}{10}$. 10 è un multiplo di 5, quindi 10 è un denominatore comune. Cambia solo la prima frazione: taglia ogni quinto in 2 parti, $\frac{3}{5} = \frac{6}{10}$. Allora $\frac{6}{10} < \frac{7}{10}$, quindi $\frac{3}{5} < \frac{7}{10}$.
:::

::: pitfall pit:cmp-change-both (Cambia anche il numeratore)
Quando cambi il denominatore, cambia il numeratore nello stesso modo. Se ogni parte è tagliata in 3, allora sia il numero totale delle parti sia il numero delle parti che prendi diventano il triplo. $\frac{3}{4}$ non è $\frac{3}{12}$. È $\frac{9}{12}$.
:::

::: check chk:cmp-common-denominator
1. Dai a $\frac{1}{3}$ e $\frac{2}{5}$ il denominatore comune 15. Quale frazione è più grande?
2. Trova il più piccolo denominatore comune di $\frac{3}{8}$ e $\frac{5}{12}$.
3. Qual è più grande, $\frac{4}{9}$ o $\frac{1}{3}$?
:::
