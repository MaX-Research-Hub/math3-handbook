---
title: "Incompatibili non vuol dire indipendenti"
source: content/S21-counting-and-probability/09-independent-events/02-idp-disjoint.md
source_hash: "a30f5b52"
translator: agent
reviewed_by: ""
---

Le parole «incompatibili» e «indipendenti» sembrano dire tutte e due che gli eventi «non hanno niente a che fare l'uno con l'altro». Ma significano cose diverse. Due eventi incompatibili non possono verificarsi insieme. Due eventi indipendenti non cambiano la probabilità l'uno dell'altro. Questa sezione mostra che per eventi con probabilità positiva le due proprietà non valgono mai insieme.

## Il teorema

::: theorem thm:idp-disjoint (Gli eventi incompatibili sono dipendenti)
Siano $A$ e $B$ eventi incompatibili con $P(A) > 0$ e $P(B) > 0$. Allora $A$ e $B$ non sono indipendenti.
:::

::: proof
Poiché $A$ e $B$ sono incompatibili, $A \cap B = \emptyset$, quindi $P(A \cap B) = 0$. Poiché $P(A) > 0$ e $P(B) > 0$, il prodotto $P(A) \cdot P(B)$ è positivo. Quindi $P(A \cap B) \neq P(A) \cdot P(B)$ e gli eventi non sono indipendenti.
:::

La dimostrazione è breve, ma il significato è forte. Se $A$ e $B$ sono incompatibili, la notizia «$B$ si è verificato» ci dice che $A$ non si è verificato. Quindi $P(A \mid B) = 0$, benché $P(A) > 0$. Questa notizia cambia la probabilità di $A$ nel modo più radicale possibile.

La @fig:idp-square mostra le due situazioni. Gli eventi indipendenti devono sovrapporsi, e la sovrapposizione deve avere l'area giusta.

::: figure fig:idp-square {fig=s21-idp-square width=0.85}
Due disegni del quadrato di lato 1, dove l'area rappresenta la probabilità. A sinistra: $A$ e $B$ sono due strisce che non si incontrano, quindi $P(A \cap B) = 0$. A destra: $A$ è una striscia verticale di larghezza $P(A)$ e $B$ una striscia orizzontale di altezza $P(B)$. Si intersecano in un rettangolo di area $P(A) \cdot P(B)$, quindi sono indipendenti.
:::

## Esempi di entrambi i tipi

::: example ex:idp-even-odd (Incompatibili e dipendenti)
Si lancia un dado. Gli eventi «pari» e «dispari» sono incompatibili e ciascuno ha probabilità $\frac{1}{2}$. Quindi sono dipendenti: $P(\text{pari} \cap \text{dispari}) = 0$, ma $\frac{1}{2} \cdot \frac{1}{2} = \frac{1}{4}$. Infatti la notizia «dispari» decide del tutto la domanda «pari?».
:::

::: example ex:idp-two-sixes (Indipendenti e non incompatibili)
Si lanciano due dadi. Gli eventi «il dado rosso mostra 6» e «il dado blu mostra 6» sono indipendenti (@ex:idp-red-blue). Non sono incompatibili, perché si verificano tutti e due nell'esito $(6, 6)$.
:::

::: example ex:idp-neither (Né l'uno né l'altro)
Si lancia un dado. Gli eventi «pari» e «al massimo 3» non sono incompatibili, perché si verificano tutti e due con il 2. Non sono nemmeno indipendenti (@ex:idp-one-die). Molte coppie di eventi sono di questo tipo.
:::

Quindi ci sono tre tipi di coppie con probabilità positiva: incompatibili (e quindi dipendenti), indipendenti (e quindi non incompatibili) e né l'uno né l'altro. Non esiste un quarto tipo.

## Eventi con probabilità 0 o 1

Il teorema richiede probabilità positive. Senza questa ipotesi può non valere.

::: proposition prop:idp-trivial (Eventi certi e impossibili)
Un evento $Z$ con $P(Z) = 0$ è indipendente da ogni evento $A$. Un evento $S$ con $P(S) = 1$ è indipendente da ogni evento $A$.
:::

::: proof
Poiché $A \cap Z \subseteq Z$, si ha $0 \le P(A \cap Z) \le P(Z) = 0$. Quindi $P(A \cap Z) = 0 = P(A) \cdot P(Z)$. Per $S$, il complementare $S^{c}$ ha probabilità 0, quindi $A$ e $S^{c}$ sono indipendenti. Per il @thm:idp-complement, $A$ e $S$ sono indipendenti.
:::

Quindi l'evento impossibile $\emptyset$ è incompatibile con ogni evento e anche indipendente da ogni evento. Due eventi possono essere sia incompatibili sia indipendenti solo quando uno di loro ha probabilità 0.

## La «o» e la «e»

Le due proprietà sono legate a due regole di calcolo.

- Per eventi incompatibili, la regola della somma dà la «o»: $P(A \cup B) = P(A) + P(B)$.
- Per eventi indipendenti, la regola del prodotto dà la «e»: $P(A \cap B) = P(A) \cdot P(B)$.

Per eventi indipendenti la «o» richiede la regola generale dell'unione:
$$ P(A \cup B) = P(A) + P(B) - P(A) \cdot P(B). $$
Un altro modo è il complementare: $A \cup B$ non si verifica esattamente quando non si verifica né $A$ né $B$, quindi $P(A \cup B) = 1 - P(A^{c}) \cdot P(B^{c})$, per il @thm:idp-complement.

::: example ex:idp-or (Due tiri)
Due giocatori tirano in porta una volta ciascuno, in modo indipendente. Il primo segna con probabilità 0.6 e il secondo con probabilità 0.5. La probabilità che almeno uno segni è
$$ 1 - 0.4 \cdot 0.5 = 0.8 = 0.6 + 0.5 - 0.3. $$
La somma $0.6 + 0.5 = 1.1$ è maggiore di 1, e questo mostra che la regola della somma non si applica qui.
:::

::: pitfall pit:idp-exclusive (Sommare quando si dovrebbe moltiplicare)
Due errori sono comuni. Il primo è sommare le probabilità di eventi indipendenti per ottenere la «o». Il secondo è moltiplicare le probabilità di eventi incompatibili per ottenere la «e». Il primo dà risposte troppo grandi, a volte maggiori di 1. Il secondo dà una risposta positiva dove quella vera è 0. Prima di usare una regola, chiediti: i due eventi possono verificarsi insieme? Un evento cambia la probabilità dell'altro?
:::

::: check chk:idp-disjoint
1. $P(A) = 0.3$ e $P(B) = 0.4$. Calcola $P(A \cup B)$ se $A$ e $B$ sono incompatibili, e se sono indipendenti.
2. Si estrae una carta. «Cuori» e «picche» sono indipendenti?
3. Due eventi indipendenti con $P(A) = 0.6$ e $P(B) = 0.7$ possono essere incompatibili? Dai un motivo che non usi il teorema.
:::
