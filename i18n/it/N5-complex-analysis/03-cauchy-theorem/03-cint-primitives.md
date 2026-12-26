---
title: Primitive
source: content/N5-complex-analysis/03-cauchy-theorem/03-cint-primitives.md
source_hash: "5f8a5d57"
translator: agent
reviewed_by: ""
---

Su un intervallo, ogni funzione continua ha una [[antiderivative|primitiva]], e il suo integrale è la differenza di due valori della primitiva. Nel piano, una funzione continua complessa può non avere una primitiva. Questa sezione mostra che ne esiste una esattamente quando gli integrali lungo curve chiuse si annullano.

## Integrali di derivate

::: definition def:cint-primitive (Primitiva)
Sia $U \subseteq \mathbb{C}$ aperto e sia $f \colon U \to \mathbb{C}$ continua. Una **primitiva** di $f$ su $U$ è una funzione olomorfa $F \colon U \to \mathbb{C}$ tale che $F' = f$ su $U$.
:::

::: lean def:cint-primitive
:::

Su una regione, due primitive di $f$ differiscono per una costante, poiché la loro differenza ha derivata $0$ (@thm:hol-zero-derivative). Ogni polinomio ha una primitiva su $\mathbb{C}$, e così ogni serie di potenze all'interno del suo disco di convergenza, per integrazione termine a termine (@thm:cps-holomorphic). Per un intero $n \ne -1$, la funzione $z^{n+1}/(n+1)$ è una primitiva di $z^n$, su $\mathbb{C}$ per $n \ge 0$ e su $\mathbb{C} \setminus \{0\}$ per $n \le -2$. Un ramo del logaritmo su una regione è una primitiva di $1/z$ in esso (@def:cps-branch-log).

::: theorem thm:cint-primitive-integral (Integrali di derivate)
Sia $F$ una primitiva di $f$ su un insieme aperto $U$ e sia $\gamma \colon [a, b] \to U$ una curva liscia a tratti. Allora
$$ \int_\gamma f(z) \, dz = F(\gamma(b)) - F(\gamma(a)) . $$ {#eq:cint-primitive-integral}
In particolare $\oint_\gamma f(z) \, dz = 0$ per ogni curva chiusa $\gamma$ in $U$.
:::

::: proof
Su un tratto $[t_{j-1}, t_j]$ dove $\gamma$ è di classe $C^1$, la regola della catena dà $\frac{d}{dt} F(\gamma(t)) = f(\gamma(t)) \gamma'(t)$. Il teorema fondamentale dell'analisi, applicato alle parti reale e immaginaria, dà
$$ \int_{t_{j-1}}^{t_j} f(\gamma(t)) \, \gamma'(t) \, dt = F(\gamma(t_j)) - F(\gamma(t_{j-1})) . $$
La somma su $j$ è telescopica e vale $F(\gamma(b)) - F(\gamma(a))$.
:::

::: lean thm:cint-primitive-integral
:::

Questo è il teorema del gradiente (@thm:gradient-theorem) in forma complessa. Con esso, l'integrale di $z^2$ lungo qualsiasi curva da $0$ a $1 + i$ è $\frac{(1 + i)^3}{3} = \frac{-2 + 2i}{3}$.

::: example ex:cint-no-log (La funzione 1/z non ha primitiva sul piano privato dell'origine)
Per la @prop:cint-circle-powers, $\oint_{C(0,1)} dz/z = 2\pi i \ne 0$. Quindi $1/z$ non ha primitiva su $\mathbb{C} \setminus \{0\}$ e nessun ramo del logaritmo esiste su tutto $\mathbb{C} \setminus \{0\}$. Questa è la @prop:cps-no-global-log, ora dimostrata con un integrale. Sul piano tagliato $\mathbb{C} \setminus (-\infty, 0]$ il logaritmo principale è una primitiva di $1/z$, e la circonferenza attraversa il taglio.
:::

## Il viceversa

Una funzione continua i cui integrali lungo curve chiuse si annullano ha una primitiva: un integrale da un punto fisso a $z$. Il lemma successivo calcola la sua derivata.

::: lemma lem:cint-derivative-integral (Un rapporto incrementale)
Sia $f$ continua su un insieme aperto $U$, sia $z \in U$ e sia $D(z, \delta) \subseteq U$. Supponi che $F \colon U \to \mathbb{C}$ soddisfi
$$ F(z + h) - F(z) = \int_{[z, z + h]} f(w) \, dw \qquad (|h| < \delta) . $$ {#eq:cint-increment}
Allora $F'(z) = f(z)$.
:::

::: proof
Poiché $\int_{[z, z+h]} dw = h$, si ha $f(z) h = \int_{[z, z + h]} f(z) \, dw$. Quindi
$$ \Big| \frac{F(z + h) - F(z)}{h} - f(z) \Big| = \frac{1}{|h|} \Big| \int_{[z, z + h]} \big( f(w) - f(z) \big) \, dw \Big| \le \max_{w \in [z, z + h]} |f(w) - f(z)| , $$
per la stima con la lunghezza sul segmento di lunghezza $|h|$. Il secondo membro tende a $0$ per $h \to 0$, poiché $f$ è continua in $z$.
:::

::: lean lem:cint-derivative-integral
:::

::: theorem thm:cint-primitive-exists (Esistenza delle primitive) {lean="none: needs a primitive defined by integrals along polygons in a region; Mathlib has primitives only on discs"}
Sia $U$ una regione e sia $f \colon U \to \mathbb{C}$ continua. Le seguenti condizioni sono equivalenti.

1. La funzione $f$ ha una primitiva su $U$.
2. L'integrale di $f$ lungo ogni curva chiusa liscia a tratti in $U$ è $0$.
3. L'integrale di $f$ lungo ogni poligono chiuso in $U$ è $0$.
:::

::: proof
La condizione 1 implica la condizione 2 per il @thm:cint-primitive-integral, e la condizione 3 è un caso particolare della condizione 2.

Supponi la condizione 3 e fissa $z_0 \in U$. Poiché $U$ è aperto e connesso, per ogni $z \in U$ esiste un poligono $P_z$ in $U$ da $z_0$ a $z$ (@thm:mcon-open-path-connected). Sia $F(z) = \int_{P_z} f(w) \, dw$. Se $Q$ è un altro poligono in $U$ da $z_0$ a $z$, allora $P_z$ seguito da $-Q$ è un poligono chiuso in $U$. Per la condizione 3 il suo integrale è $0$, quindi $Q$ dà lo stesso valore e $F$ è ben definita.

Sia $z \in U$ e $D(z, \delta) \subseteq U$. Per $|h| < \delta$ il segmento $[z, z + h]$ è contenuto nel disco, quindi $P_z$ seguito da $[z, z + h]$ è un poligono da $z_0$ a $z + h$. Dunque $F(z + h) = F(z) + \int_{[z, z + h]} f$, e il @lem:cint-derivative-integral dà $F'(z) = f(z)$.
:::

La dimostrazione dà di più. Se $U$ è stellato rispetto a un punto $c$ (@def:star-shaped), si può prendere il segmento $[c, z]$ come $P_z$. La dimostrazione richiede allora solo gli integrali lungo i bordi dei triangoli con un vertice in $c$. La dimostrazione del teorema di Cauchy nella @sec:cint-disc usa questa forma.

::: corollary cor:cint-primitive-star (Primitive su insiemi stellati)
Sia $U$ aperto e stellato rispetto a $c$, e sia $f$ continua su $U$. Supponi che $\oint_{\partial T} f(z) \, dz = 0$ per ogni triangolo $T \subseteq U$ con un vertice in $c$. Allora $F(z) = \int_{[c, z]} f(w) \, dw$ è una primitiva di $f$ su $U$.
:::

::: proof
Sia $z \in U$ e $D(z, \delta) \subseteq U$, e sia $|h| < \delta$. Il triangolo $T$ con vertici $c$, $z$ e $z + h$ è contenuto in $U$. Ognuno dei suoi punti appartiene a un segmento da $c$ a un punto di $[z, z + h]$, e $U$ contiene tali segmenti. Il bordo $[c, z, z + h, c]$ ha integrale $0$, quindi
$$ F(z + h) = \int_{[c, z + h]} f = \int_{[c, z]} f + \int_{[z, z + h]} f = F(z) + \int_{[z, z + h]} f . $$
Per il @lem:cint-derivative-integral, $F'(z) = f(z)$.
:::

::: lean cor:cint-primitive-star
:::

::: check chk:cint-primitives
1. Calcola $\int_\gamma (3z^2 - 2z) \, dz$ lungo qualsiasi curva da $1$ a $2i$.
2. $1/z^2$ ha una primitiva su $\mathbb{C} \setminus \{0\}$? E $1/z$?
3. Nella dimostrazione del @thm:cint-primitive-exists, dove si usa che $U$ è connesso?
:::
