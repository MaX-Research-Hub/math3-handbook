---
title: Fibrati vettoriali
source: content/G4-manifolds/06-vector-bundles/index.md
source_hash: "740c9ff8"
translator: agent
reviewed_by: ""
---

Metti in piedi una copia della retta reale in ogni punto di una circonferenza. Le rette riempiono un cilindro, riquadro (a) della @fig:vbd-opening. Ora fai ruotare lentamente le rette man mano che percorri la circonferenza, in modo che dopo un giro completo la retta si sia capovolta. Riempiono un nastro di Möbius, riquadro (b). Vicino a ogni punto le due immagini si assomigliano: un arco breve della circonferenza con una retta sopra ogni punto, cioè una striscia. La differenza è globale. Sul cilindro la curva ad altezza $1$ compie un giro completo senza incontrare la circonferenza. Sul nastro ogni curva che compie un giro completo e incontra ogni retta una volta deve attraversare la circonferenza, come fa la curva nel riquadro (b).

::: figure fig:vbd-opening {fig=g4-vbd-opening width=1.0}
(a) Il cilindro $S^1 \times \mathbb{R}$ come famiglia di rette sulla circonferenza, con la sezione ad altezza $1$, che non ha zeri. (b) Il nastro di Möbius, in cui la retta si capovolge una volta durante il giro completo, con una sezione che attraversa la sezione nulla, la circonferenza centrale.
:::

Un fibrato vettoriale su una varietà $M$ è una famiglia di questo tipo. Ha uno spazio vettoriale $E_p$ per ogni punto $p$, e questi spazi sono incollati in un'unica varietà $E$, che su aperti piccoli $U$ sembra un prodotto $U \times \mathbb{R}^k$. Il fibrato tangente del Capitolo 2 è il primo esempio, con $E_p = T_pM$. Il fibrato cotangente è un altro esempio, così come la famiglia delle rette normali a una superficie in $\mathbb{R}^3$. Su $\mathbb{R}P^n$ esiste un fibrato la cui fibra sopra una retta è la retta stessa.

Due prodotti locali sono incollati con matrici invertibili, le funzioni di transizione, e queste soddisfano una regola sulle intersezioni triple, la condizione di cociclo. Viceversa, ogni famiglia di matrici che soddisfa la regola incolla un fibrato. Un fibrato è banale quando è globalmente un prodotto $M \times \mathbb{R}^k$. Ciò accade esattamente quando esistono $k$ sezioni che formano una base in ogni punto. I fibrati tangenti di $S^1$, $T^2$ e $S^3$ sono banali, mentre il fibrato tangente di $S^2$ non lo è. La dimostrazione in questo capitolo legge un numero dalla funzione di transizione di $TS^2$ lungo l'equatore: la matrice compie due giri mentre il punto ne compie uno.

## Obiettivi

Dopo questo capitolo potrai:

- definire un fibrato vettoriale liscio con banalizzazioni locali, e riconoscere $TM$, $T^*M$, il nastro di Möbius e i fibrati tautologici come esempi;
- calcolare funzioni di transizione, verificare la condizione di cociclo e costruire un fibrato da un cociclo;
- decidere se un fibrato è banale con un riferimento globale, e dimostrare che $TS^1$, $TT^2$ e $TS^3$ sono banali;
- formare sottofibrati, somme di Whitney, duali, prodotti tensoriali, fibrati Hom e pullback, e calcolare le loro funzioni di transizione;
- descrivere il fibrato normale di una sottovarietà di $\mathbb{R}^n$, e dimostrare il teorema dell'intorno tubolare per sottovarietà compatte;
- costruire fibrati su $S^2$ mediante incollamento, e dimostrare con il numero di avvolgimento dell'applicazione di incollamento che $TS^2$ non è banale;
- classificare i fibrati in rette sulla circonferenza;
- verificare la condizione di cociclo e calcolare un grado di incollamento con un programma.

## Prerequisiti

Dal Capitolo 1 servono le varietà lisce e il lemma sulle carte (@def:smf-smooth-manifold, @thm:smf-chart-lemma), le carte stereografiche di $S^2$ (@prop:smf-stereographic-transition), gli spazi proiettivi e le grassmanniane (@def:smf-real-projective-space, @def:smf-grassmannian). Dal Capitolo 2 servono le applicazioni lisce e i diffeomorfismi (@def:tgt-smooth-map, @def:tgt-diffeomorphism), il cambio di componenti @eq:tgt-change-components, i fibrati tangente e cotangente (@def:tgt-tangent-bundle, @def:tgt-cotangent-bundle) e il teorema della funzione inversa (@thm:tgt-inverse-function). Dal Capitolo 3 servono le sottovarietà regolari e i loro spazi tangenti (@def:sie-embedded-submanifold, @prop:sie-tangent-subspace) e gli insiemi di livello regolari (@thm:sie-regular-level-set). Dal Capitolo 4 servono le partizioni dell'unità (@thm:pou-partition-exists), e dal Capitolo 5 i campi vettoriali (@def:vff-vector-field) e i campi di $\mathbb{R}^N$ tangenti a una sottovarietà (@prop:vff-restriction). Da A2 servono gli [[dual-space|spazi duali]] e i [[tensor-product|prodotti tensoriali]], da G1 il nastro di Möbius come spazio quoziente (@fig:spq-mobius), e da N2 il [[winding-number|numero di avvolgimento]] di una curva chiusa rispetto a un punto.
