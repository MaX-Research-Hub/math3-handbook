---
title: "La definizione di probabilità condizionata"
source: content/S21-counting-and-probability/08-given-information/02-cnd-definition.md
source_hash: "d61dd20c"
translator: agent
reviewed_by: ""
---

La regola $\frac{|A \cap B|}{|B|}$ richiede esiti equiprobabili. Dividi numeratore e denominatore per $|\Omega|$:
$$ \frac{|A \cap B|}{|B|} = \frac{|A \cap B| / |\Omega|}{|B| / |\Omega|} = \frac{P(A \cap B)}{P(B)}. $$
Il secondo membro usa solo probabilità. Quindi ha senso in ogni modello, anche quando gli esiti non sono equiprobabili. La prendiamo come definizione.

## La definizione

::: definition def:cnd-conditional (Probabilità condizionata) {lean="none: the school form of ProbabilityTheory.cond, the measure restricted to B and scaled by the inverse of P(B)"}
Siano $A$ e $B$ eventi, con $P(B) > 0$. La **probabilità condizionata** di $A$ dato $B$ è
$$ P(A \mid B) = \frac{P(A \cap B)}{P(B)}. $$
Leggiamo $P(A \mid B)$ come «probabilità di $A$ dato $B$». L'evento $B$ è la condizione.
:::

La barra verticale non è una divisione. Separa l'evento di cui vogliamo sapere la probabilità, a sinistra, dall'evento che sappiamo verificato, a destra. La definizione richiede $P(B) > 0$. Non possiamo sapere che un evento impossibile si è verificato.

Quando gli esiti sono equiprobabili, la definizione dà di nuovo il conteggio della @sec:cnd-restrict: $P(A \mid B) = \frac{|A \cap B|}{|B|}$. In una tabella di frequenze, è il numero nella cella diviso per il totale della riga o della colonna della condizione.

::: example ex:cnd-numbers (Da tre probabilità)
Per due eventi, $P(A) = 0.5$, $P(B) = 0.4$ e $P(A \cap B) = 0.1$. Allora
$$ P(A \mid B) = \frac{0.1}{0.4} = 0.25, \qquad P(B \mid A) = \frac{0.1}{0.5} = 0.2. $$
La notizia «$B$ si è verificato» abbassa la probabilità di $A$ da 0.5 a 0.25.
:::

::: example ex:cnd-loaded (Un dado truccato)
Nell'@ex:eql-loaded, un dado truccato mostrava il sei con probabilità 0.25 e ciascuno degli altri numeri con probabilità 0.15. Sappiamo che il numero è pari. L'evento «pari» ha probabilità $0.15 + 0.15 + 0.25 = 0.55$, quindi
$$ P(\text{sei} \mid \text{pari}) = \frac{P(\text{sei})}{P(\text{pari})} = \frac{0.25}{0.55} = \frac{5}{11} \approx 0.45. $$
Qui non possiamo contare gli esiti, perché non sono equiprobabili. La definizione funziona comunque. Con un dado equilibrato la risposta sarebbe $\frac{1}{3}$.
:::

## Le probabilità condizionate rispettano le regole

Fissa un evento $B$ con $P(B) > 0$. Per ogni evento $A$ abbiamo ora un numero $P(A \mid B)$. Questi numeri rispettano le regole del Capitolo 7, con $B$ al posto di $\Omega$.

::: theorem thm:cnd-rules (Le regole, fissato B)
Sia $P(B) > 0$. Allora:

1. $0 \le P(A \mid B) \le 1$ per ogni evento $A$, e $P(B \mid B) = 1$;
2. se $A_1$ e $A_2$ sono incompatibili, allora $P(A_1 \cup A_2 \mid B) = P(A_1 \mid B) + P(A_2 \mid B)$;
3. $P(A^{c} \mid B) = 1 - P(A \mid B)$.
:::

::: proof
(1) L'evento $A \cap B$ è un sottoinsieme di $B$, quindi $0 \le P(A \cap B) \le P(B)$. Dividiamo per $P(B)$. Inoltre $P(B \mid B) = \frac{P(B)}{P(B)} = 1$.

(2) Gli eventi $A_1 \cap B$ e $A_2 \cap B$ sono incompatibili, e la loro unione è $(A_1 \cup A_2) \cap B$. Per la regola della somma,
$$ P((A_1 \cup A_2) \cap B) = P(A_1 \cap B) + P(A_2 \cap B). $$
Dividiamo per $P(B)$.

(3) Gli eventi $A$ e $A^{c}$ sono incompatibili, e la loro unione è $\Omega$. Per (2), $P(A \mid B) + P(A^{c} \mid B) = P(\Omega \mid B) = \frac{P(B)}{P(B)} = 1$.
:::

Quindi tutte le regole della probabilità valgono dopo la notizia, purché ogni probabilità abbia la stessa condizione. Per esempio, nell'@ex:cnd-revision la probabilità che uno studente del corso non sia promosso è $1 - 0.9 = 0.1$, e infatti $\frac{8}{80} = 0.1$.

::: example ex:cnd-two-sixes (Almeno un sei, dato che i numeri sono diversi)
Si lanciano due dadi e si sa che mostrano numeri diversi. Calcola la probabilità di almeno un sei.

La condizione $B$ ha $36 - 6 = 30$ esiti. L'evento «nessun sei» ha $5 \cdot 5 = 25$ esiti e 5 di questi sono doppi, quindi $|\text{nessun sei} \cap B| = 20$. Per la regola del complementare dato $B$,
$$ P(\text{almeno un sei} \mid B) = 1 - \frac{20}{30} = \frac{1}{3}. $$
Senza la notizia la probabilità è $\frac{11}{36} \approx 0.31$, un po' meno di $\frac{1}{3}$.
:::

## Dirlo a parole

La maggior parte degli errori con la probabilità condizionata viene dal linguaggio. Ognuna delle seguenti frasi indica una condizione, l'evento dopo la barra:

- «la probabilità di $A$ dato $B$», «la probabilità di $A$ se $B$»;
- «la quota dei $B$ che sono anche $A$»;
- «di quelli che hanno fatto $B$, quanti hanno fatto $A$?».

Nell'@ex:cnd-revision, «la quota di studenti del corso che sono stati promossi» è $P(\text{promosso} \mid \text{corso}) = 0.9$. «La quota di studenti che hanno fatto il corso e sono stati promossi» è $P(\text{promosso} \cap \text{corso}) = \frac{72}{200} = 0.36$. Nel primo caso l'insieme di riferimento è formato dagli 80 studenti del corso. Nel secondo l'insieme di riferimento è formato da tutti i 200 studenti.

::: pitfall pit:cnd-and-given (Dato non è e)
$P(A \mid B)$ e $P(A \cap B)$ sono numeri diversi. Il primo divide per $P(B)$, quindi è grande almeno quanto il secondo: $P(A \cap B) = P(B) \cdot P(A \mid B) \le P(A \mid B)$. Prima di calcolare, chiediti: qual è il totale? Se il totale è il gruppo dei $B$, la probabilità è condizionata. Se il totale sono tutti, è la probabilità dell'intersezione.
:::

::: check chk:cnd-definition
1. Per due eventi, $P(A) = 0.6$, $P(B) = 0.5$ e $P(A \cap B) = 0.2$. Trova $P(A \mid B)$ e $P(B \mid A)$.
2. Usa l'@ex:cnd-revision per trovare $P(\text{bocciato} \mid \text{nessun corso})$ e $P(\text{nessun corso} \mid \text{bocciato})$.
3. Una ruota della fortuna mostra 1 con probabilità 0.5, 2 con probabilità 0.2, 3 con probabilità 0.2 e 4 con probabilità 0.1. Trova $P(1 \mid \text{dispari})$.
4. Perché $P(A \mid B)$ non ha significato quando $P(B) = 0$?
:::
