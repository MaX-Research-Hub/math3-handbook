---
title: "Il teorema di Bayes"
source: content/S21-counting-and-probability/10-bayes-rule/02-bay-rule.md
source_hash: "aeb15d39"
translator: agent
reviewed_by: ""
---

La tabella dell'@ex:bay-table ha fatto tre cose: ha trovato il numero di persone in ciascun cammino, ha sommato i cammini con esito positivo e ha diviso. Questa sezione scrive gli stessi tre passi in un'unica formula.

## La regola

::: theorem thm:bay-rule (Teorema di Bayes)
Siano $A$ e $B$ eventi con $0 < P(A) < 1$ e $P(B) > 0$. Allora
$$ P(A \mid B) = \frac{P(B \mid A) \cdot P(A)}{P(B \mid A) \cdot P(A) + P(B \mid A^{c}) \cdot P(A^{c})}. $$
:::

::: proof
Per il @thm:cnd-swap, $P(A \mid B) \cdot P(B) = P(B \mid A) \cdot P(A)$, quindi $P(A \mid B) = \frac{P(B \mid A) \cdot P(A)}{P(B)}$. Gli eventi $A$ e $A^{c}$ formano una partizione, quindi la formula della probabilità totale (@thm:cnd-total) dà $P(B) = P(B \mid A) \cdot P(A) + P(B \mid A^{c}) \cdot P(A^{c})$. Sostituiamo questa espressione al denominatore.
:::

Questa formula è il **teorema di Bayes**. Dà $P(A \mid B)$ a partire dai tre numeri $P(A)$, $P(B \mid A)$ e $P(B \mid A^{c})$. Ogni parte della formula ha un posto nella tabella o nel diagramma ad albero.

- Il numeratore $P(B \mid A) \cdot P(A)$ è la probabilità del cammino che passa per $A$ e arriva a $B$: le persone malate con esito positivo.
- Il denominatore è la somma dei due cammini che terminano in $B$: tutte le persone con esito positivo.

::: example ex:bay-rule-test (Di nuovo il test)
Con $A = I$ e $B = T$, la prevalenza è $P(I) = 0.01$, la sensibilità è $P(T \mid I) = 0.9$ e il tasso di falsi positivi è $P(T \mid I^{c}) = 1 - 0.95 = 0.05$. Allora
$$ P(I \mid T) = \frac{0.9 \cdot 0.01}{0.9 \cdot 0.01 + 0.05 \cdot 0.99} = \frac{0.009}{0.009 + 0.0495} = \frac{0.009}{0.0585} \approx 0.154. $$
Moltiplica il numeratore e il denominatore per 10 000 per ottenere $\frac{90}{585}$, i conteggi della tabella.
:::

## La risposta dipende dalla prevalenza

La sensibilità e la specificità descrivono il test. La prevalenza descrive il gruppo. Il teorema di Bayes ha bisogno di tutti e tre i numeri, e la prevalenza può cambiare la risposta più del test.

::: example ex:bay-groups (Un test, tre gruppi)
Usa lo stesso test, con sensibilità 90% e specificità 95%, in tre gruppi.

| Prevalenza | $P(I \mid T)$ |
|---|---|
| 0.1% | circa 0.018 |
| 1% | circa 0.154 |
| 10% | $\frac{0.09}{0.09 + 0.045} = \frac{2}{3}$ |

In uno screening di massa di adulti in buona salute la prevalenza è bassa, e la maggior parte degli esiti positivi è un falso positivo. In una clinica, i pazienti arrivano con sintomi della malattia, la prevalenza è più alta e un esito positivo significa molto di più.
:::

La @fig:bay-rate mostra l'intera curva. Cresce rapidamente per basse prevalenze e poi più lentamente.

::: figure fig:bay-rate {fig=s21-bay-rate width=0.85}
La probabilità $P(I \mid T)$ della malattia dopo un esito positivo, per il test con sensibilità 90% e specificità 95%, in funzione della prevalenza da 0 a 0.5. Con una prevalenza dell'1% è circa 0.154, e al 10% è $\frac{2}{3}$.
:::

::: example ex:bay-casscells (Una domanda per i medici)
Nel 1978, a medici e studenti della Harvard Medical School fu posta questa domanda: una malattia ha prevalenza $\frac{1}{1000}$ e un test per questa malattia ha un tasso di falsi positivi del 5%. Qual è la probabilità che una persona con esito positivo sia malata? Supponiamo che la sensibilità sia 1. Allora
$$ P(I \mid T) = \frac{1 \cdot 0.001}{1 \cdot 0.001 + 0.05 \cdot 0.999} = \frac{0.001}{0.05095} \approx 0.020. $$
Su 100 000 persone, 100 sono malate e risultano positive, e anche circa 4995 persone sane risultano positive. La risposta più comune fu 95% [@casscells1978; @manrai2014]. Le note raccontano la storia.
:::

::: pitfall pit:bay-swap (Due domande diverse)
«Il test è positivo nel 90% dei malati» e «il 90% delle persone con test positivo sono malate» sembrano dire la stessa cosa. La prima è $P(T \mid I)$, una proprietà del test. La seconda è $P(I \mid T)$ e dipende dalla prevalenza. Il teorema di Bayes è il ponte dalla prima alla seconda, e il ponte richiede $P(I)$.
:::

::: check chk:bay-rule
1. $P(A) = 0.2$, $P(B \mid A) = 0.7$ e $P(B \mid A^{c}) = 0.1$. Trova $P(B)$ e $P(A \mid B)$.
2. Un test ha sensibilità 99% e specificità 99%, e la prevalenza è 1%. Trova $P(I \mid T)$.
3. Nell'@ex:bay-rule-test, quale numero della formula corrisponde al 495 della tabella, diviso per 10 000?
:::
