---
title: Sottocampi
source: content/A5-galois-theory/05-finite-fields/04-ffld-subfields.md
source_hash: "a891c372"
translator: agent
reviewed_by: ""
---

I campi $\mathbb{F}_4$ e $\mathbb{F}_8$ contengono entrambi $\mathbb{F}_2$. Il campo $\mathbb{F}_{16}$ contiene $\mathbb{F}_4$? Contiene $\mathbb{F}_8$? Decidono i gradi, e la risposta è la più semplice possibile.

## I sottocampi di un campo finito

::: theorem thm:ffld-subfields (I sottocampi di un campo finito)
Sia $p$ un primo e $n \geq 1$.

1. Se $E$ è un sottocampo di $\mathbb{F}_{p^n}$, allora $E$ ha $p^m$ elementi per un qualche $m$ che divide $n$.
2. Per ogni $m$ che divide $n$, il campo $\mathbb{F}_{p^n}$ ha esattamente un sottocampo con $p^m$ elementi, cioè
$$ \{a \in \mathbb{F}_{p^n} : a^{p^m} = a\} . $$
:::

::: proof
1. $E$ contiene il campo primo $\mathbb{F}_p$, ed $E$ è finito, quindi $E$ ha $p^m$ elementi con $m = [E : \mathbb{F}_p]$. Per la legge della torre, $n = [\mathbb{F}_{p^n} : E] \cdot m$, quindi $m$ divide $n$ (@cor:fext-degree-divides).
2. Sia $m$ un divisore di $n$, diciamo $n = mk$. Allora $p^m - 1$ divide $p^n - 1 = (p^m)^k - 1$, con quoziente $s = 1 + p^m + \dots + p^{m(k-1)}$. Per l'identità $y^s - 1 = (y - 1)(1 + y + \dots + y^{s-1})$ con $y = x^{p^m - 1}$, il polinomio $x^{p^m - 1} - 1$ divide $x^{(p^m - 1)s} - 1 = x^{p^n - 1} - 1$. Quindi $x^{p^m} - x$ divide $x^{p^n} - x$.

Per la @prop:ffld-roots-xq, $x^{p^n} - x$ si spezza su $\mathbb{F}_{p^n}$ con radici distinte. Quindi il suo fattore $x^{p^m} - x$ ha $p^m$ radici distinte in $\mathbb{F}_{p^n}$. Come nella dimostrazione del @thm:ffld-existence, queste radici formano un sottocampo $E$ con $p^m$ elementi.

Per l'unicità, sia $E'$ un qualsiasi sottocampo con $p^m$ elementi. Per la @prop:ffld-roots-xq applicata a $E'$, ogni elemento di $E'$ è una radice di $x^{p^m} - x$, quindi $E' \subseteq E$. Entrambi hanno $p^m$ elementi, quindi $E' = E$.
:::

::: lean thm:ffld-subfields
:::

Quindi $\mathbb{F}_{16}$ contiene $\mathbb{F}_2$ e $\mathbb{F}_4$, ma non $\mathbb{F}_8$, poiché 3 non divide 4. Nell'@ex:ffld-f16 il sottocampo $\mathbb{F}_4$ è l'insieme delle soluzioni di $a^4 = a$: sono $0$ e gli elementi di ordine che divide 3, vale a dire $1$, $\alpha^5 = \alpha^2 + \alpha$ e $\alpha^{10} = \alpha^2 + \alpha + 1$. Puoi verificare che $\alpha^5$ è una radice di $x^2 + x + 1$, come deve essere un elemento di $\mathbb{F}_4 \setminus \mathbb{F}_2$.

Nel gruppo ciclico $\mathbb{F}_{p^n}^\times$ di ordine $p^n - 1$, il sottocampo $\mathbb{F}_{p^m}$ dà l'unico sottogruppo di ordine $p^m - 1$. Se $\alpha$ genera $\mathbb{F}_{p^n}^\times$, allora $\alpha^{(p^n - 1)/(p^m - 1)}$ genera $\mathbb{F}_{p^m}^\times$. Per $\mathbb{F}_4 \subset \mathbb{F}_{16}$ l'esponente è $15/3 = 5$.

## Due reticoli con la stessa forma

Il teorema mette in corrispondenza i sottocampi di $\mathbb{F}_{p^n}$ con i divisori di $n$. La corrispondenza rispetta l'inclusione: $\mathbb{F}_{p^m} \subseteq \mathbb{F}_{p^{m'}}$ dentro $\mathbb{F}_{p^n}$ esattamente quando $m$ divide $m'$. Quindi il reticolo dei sottocampi ha la forma del reticolo dei divisori di $n$ (@fig:ffld-lattices).

::: figure fig:ffld-lattices {fig=a5-ffld-lattices width=0.95}
A sinistra: i sei sottocampi di $\mathbb{F}_{2^{12}}$, da $\mathbb{F}_2$ in basso a $\mathbb{F}_{4096}$ in cima, con un segmento quando un campo contiene l'altro senza campi intermedi. A destra: i divisori 1, 2, 3, 4, 6, 12 di 12, con un segmento per ogni divisibilità senza divisori intermedi. I due diagrammi hanno la stessa forma.
:::

Nel reticolo, l'intersezione di $\mathbb{F}_{p^a}$ e $\mathbb{F}_{p^b}$ dentro $\mathbb{F}_{p^n}$ è $\mathbb{F}_{p^{\gcd(a, b)}}$, e il più piccolo sottocampo che contiene entrambi è $\mathbb{F}_{p^{\operatorname{lcm}(a, b)}}$. Quindi $\mathbb{F}_{16} \cap \mathbb{F}_{64} = \mathbb{F}_4$ dentro $\mathbb{F}_{2^{12}}$, e il composto di $\mathbb{F}_8$ e $\mathbb{F}_{16}$ è tutto $\mathbb{F}_{2^{12}}$.

Il Capitolo 6 disegnerà un secondo diagramma accanto ai sottocampi: i sottogruppi del gruppo degli automorfismi. Per $\mathbb{F}_{p^n}$ tale gruppo è ciclico di ordine $n$ (@sec:ffld-frobenius), e i sottogruppi di un gruppo ciclico di ordine $n$ sono anch'essi in corrispondenza con i divisori di $n$, ma capovolti.

## Punti fissi di una potenza di un'applicazione

Il sottocampo $\mathbb{F}_{p^m}$ è l'insieme dei punti fissi dell'applicazione $a \mapsto a^{p^m}$. L'insieme dei punti fissi ha senso per ogni $m$, non solo per i divisori di $n$.

::: example ex:ffld-fixed-points (Punti fissi di $a \mapsto a^{2^m}$ nel campo con 4096 elementi)
In $\mathbb{F}_{2^{12}}$, le soluzioni di $a^{2^5} = a$ sono le radici di $x^{32} - x$ che giacciono nel campo. Sono i punti fissi dell'omomorfismo $\operatorname{Fr}^5$, quindi formano un sottocampo $E$. Sia $\operatorname{Fr}^5$ sia $\operatorname{Fr}^{12}$ sono l'identità su $E$, e $1 = 5 \cdot 5 - 2 \cdot 12$. Quindi $\operatorname{Fr} = (\operatorname{Fr}^5)^5 \circ (\operatorname{Fr}^{12})^{-2}$ è l'identità anche su $E$. Perciò $E = \mathbb{F}_2$, e solo $0$ e $1$ soddisfano $a^{32} = a$. In generale le soluzioni di $a^{2^m} = a$ in $\mathbb{F}_{2^{12}}$ formano $\mathbb{F}_{2^{\gcd(m, 12)}}$. Il pacchetto `gf` le conta per $m = 1, 2, 3, 4, 5, 6, 8$ e $12$.
:::

::: check chk:ffld-subfields
1. Elenca i sottocampi di $\mathbb{F}_{3^{6}}$ e disegna il loro reticolo.
2. Dentro $\mathbb{F}_{2^{12}}$, quali sono $\mathbb{F}_8 \cap \mathbb{F}_{64}$ e il composto di $\mathbb{F}_4$ e $\mathbb{F}_8$?
3. In $\mathbb{F}_{16}$ dell'@ex:ffld-f16, dimostra che $\alpha^{10}$ è l'altra radice di $x^2 + x + 1$.
:::
