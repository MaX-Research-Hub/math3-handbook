---
title: "Una tabella di 10 000 persone"
source: content/S21-counting-and-probability/10-bayes-rule/01-bay-test.md
source_hash: "720b8e5a"
translator: agent
reviewed_by: ""
---

Prima di scrivere qualsiasi formula, contiamo le persone. Questa sezione descrive un test medico con tre numeri e chiarisce che cosa significa un risultato positivo.

## Tre numeri

Ogni test medico può sbagliare in due modi. Può non rilevare la malattia in una persona che ce l'ha, e può dare un allarme per una persona che non ce l'ha.

::: definition def:bay-test-words (Le parole di un test) {lean="none: school names for P(T | I), P(T^c | I^c) and P(I) in a finite probability space"}
Sia $I$ (dall'inglese *ill*, «malato») l'evento «la persona ha la malattia» e $T$ l'evento «il test è positivo».

1. La **prevalenza** della malattia è $P(I)$, la parte del gruppo che ha la malattia.
2. La **sensibilità** del test è $P(T \mid I)$, la probabilità di un risultato positivo per una persona che ha la malattia.
3. La **specificità** del test è $P(T^{c} \mid I^{c})$, la probabilità di un risultato negativo per una persona che non ha la malattia.
4. Un **falso positivo** è un risultato positivo per una persona che non ha la malattia. Un falso negativo è un risultato negativo per una persona che ce l'ha.
:::

Un buon test ha sensibilità e specificità vicine a 1. Il tasso di falsi positivi $P(T \mid I^{c})$ è 1 meno la specificità. La prevalenza non è una proprietà del test. È una proprietà del gruppo di persone che sottoponiamo al test.

## La tabella

Prendiamo il test dell'inizio del capitolo: prevalenza 1%, sensibilità 90%, specificità 95%. Immagina 10 000 persone che fanno il test e compila una tabella in quattro passi.

1. Delle 10 000 persone, l'1% ha la malattia: 100 persone. Le altre 9900 sono sane.
2. Il test rileva il 90% delle 100 persone malate: 90 risultati positivi e 10 risultati negativi.
3. Il test è negativo per il 95% delle 9900 persone sane: 9405 risultati negativi. Le altre 495 sono falsi positivi.
4. Somma le colonne: $90 + 495 = 585$ risultati positivi e $10 + 9405 = 9415$ risultati negativi.

::: example ex:bay-table (La tabella di 10 000 persone)
I quattro passi danno questa tabella.

| | Positivo | Negativo | Totale |
|---|---|---|---|
| Malati | 90 | 10 | 100 |
| Sani | 495 | 9405 | 9900 |
| Totale | 585 | 9415 | 10 000 |

Una persona con risultato positivo è una delle 585 persone della prima colonna. Di queste, 90 sono malate. Quindi
$$ P(I \mid T) = \frac{90}{585} \approx 0.154. $$
Un risultato positivo alza la probabilità della malattia dall'1% a circa il 15%, ma una persona con risultato positivo ha comunque più probabilità di essere sana.
:::

La tabella è l'albero delle frequenze della @fig:bay-tree in un'altra forma. Ogni cella è un cammino dell'albero.

::: figure fig:bay-tree {fig=s21-bay-tree width=0.85}
Un albero delle frequenze per 10 000 persone. La prima diramazione è la malattia, con prevalenza 1%. La seconda diramazione è il risultato del test, con sensibilità 90% per i malati e specificità 95% per i sani. Le due foglie con risultato positivo contengono 90 e 495 persone.
:::

## Un risultato negativo

La stessa tabella risponde alla domanda per un risultato negativo. Una persona con risultato negativo è una delle 9415 persone della seconda colonna, e 10 di queste sono malate:
$$ P(I \mid T^{c}) = \frac{10}{9415} \approx 0.0011. $$
Per una malattia rara, un risultato negativo è un forte indizio. Un risultato positivo è un indizio più debole di quanto pensa la maggior parte delle persone, perché il gruppo dei sani è molto numeroso. Una piccola parte di un gruppo grande può essere più numerosa di una grande parte di un gruppo piccolo.

::: pitfall pit:bay-base-rate (Dimenticare la prevalenza)
La sensibilità 90% è $P(T \mid I)$. La domanda riguarda $P(I \mid T)$. Confonderle è l'errore della @pit:cnd-prosecutor, e ignora la prevalenza. Ogni volta che leggi «il test è affidabile al 90%», chiediti: quante persone nel gruppo hanno la malattia, e quanti falsi positivi vengono dai sani?
:::

::: check chk:bay-test
1. Un test ha sensibilità 80% e specificità 90%. Qual è la probabilità di un falso positivo per una persona sana?
2. Compila la tabella di 10 000 persone per prevalenza 5%, sensibilità 80% e specificità 90%.
3. Dalla tua tabella, trova $P(I \mid T)$ e $P(I \mid T^{c})$.
:::
