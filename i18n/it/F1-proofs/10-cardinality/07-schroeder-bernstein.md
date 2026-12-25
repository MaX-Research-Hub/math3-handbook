---
title: Il teorema di Schröder-Bernstein
source: content/F1-proofs/10-cardinality/07-schroeder-bernstein.md
source_hash: "197541ed"
translator: agent
reviewed_by: ""
---

L'intervallo $[0, 1]$ è equinumeroso a $(0, 1)$? L'intervallo chiuso ha due punti in più, e non è facile trovare una biiezione (@exr:card-closed-open-interval chiede di trovarne una). Ma le iniezioni in entrambe le direzioni sono facili: l'inclusione $(0, 1) \to [0, 1]$, e la funzione $x \mapsto \frac{x}{2} + \frac14$ da $[0, 1]$ in $[\frac14, \frac34] \subseteq (0, 1)$. Per gli insiemi finiti, avere iniezioni in entrambe le direzioni significa che hanno lo stesso numero di elementi. Il teorema di questa sezione dice che lo stesso vale per tutti gli insiemi.

## Il teorema

::: theorem thm:schroeder-bernstein (Teorema di Schröder-Bernstein)
Siano $A$ e $B$ insiemi. Se esistono funzioni iniettive $f \colon A \to B$ e $g \colon B \to A$, allora $A \approx B$. In simboli: $A \preceq B$ e $B \preceq A$ implicano $A \approx B$.
:::

::: lean thm:schroeder-bernstein
:::

L'idea della dimostrazione è usare $f$ su una parte di $A$ e l'inversa di $g$ sul resto. L'inversa di $g$ è definita solo su $g(B)$, quindi gli elementi di $A \setminus g(B)$ devono usare $f$. Se $x$ usa $f$, allora l'elemento $g(f(x))$ deve usare $f$ a sua volta: altrimenti andrebbe in $g^{-1}(g(f(x))) = f(x)$, lo stesso posto di $x$. Questo forza un'intera catena di elementi a usare $f$, e la dimostrazione raccoglie queste catene.

::: proof
Definiamo i sottoinsiemi $C_0, C_1, C_2, \dots$ di $A$ per ricorsione:
$$ C_0 = A \setminus g(B), \qquad C_{n + 1} = g(f(C_n)) , $$
e sia $C = \bigcup_{n \in \mathbb{N}} C_n$. Definiamo $h \colon A \to B$ ponendo
$$ h(x) = \begin{cases} f(x) & \text{se } x \in C, \\ g^{-1}(x) & \text{se } x \notin C. \end{cases} $$
Qui $g^{-1}(x)$ significa l'unico $b \in B$ tale che $g(b) = x$. Esiste, perché $x \notin C$ implica $x \notin C_0$, quindi $x \in g(B)$, ed è unico perché $g$ è iniettiva. Quindi $h$ è una funzione. Dimostriamo che $h$ è una biiezione.

Iniettiva. Siano $x, y \in A$ con $h(x) = h(y)$. Se $x, y \in C$, allora $f(x) = f(y)$, quindi $x = y$. Se $x, y \notin C$, allora $g^{-1}(x) = g^{-1}(y)$, e applicando $g$ si ottiene $x = y$. Supponiamo $x \in C$ e $y \notin C$. Allora $f(x) = g^{-1}(y)$, quindi $y = g(f(x))$. Poiché $x \in C_n$ per un certo $n$, si ha $y \in g(f(C_n)) = C_{n + 1} \subseteq C$, una contraddizione. Il caso $x \notin C$, $y \in C$ è analogo.

Suriettiva. Sia $b \in B$ e consideriamo l'elemento $g(b)$ di $A$. Se $g(b) \notin C$, allora $h(g(b)) = g^{-1}(g(b)) = b$. Se $g(b) \in C$, allora $g(b) \in C_n$ per un certo $n$. Qui $n \neq 0$, perché $g(b) \in g(B)$ e $C_0 = A \setminus g(B)$. Quindi $g(b) \in C_n = g(f(C_{n - 1}))$, cioè $g(b) = g(f(x))$ per un certo $x \in C_{n - 1}$. Poiché $g$ è iniettiva, $b = f(x)$, e poiché $x \in C$, si ha $h(x) = f(x) = b$.
:::

La dimostrazione non fa nessuna scelta: l'insieme $C$ e la funzione $h$ sono dati da regole. Quindi il teorema vale senza l'assioma della scelta.

::: example ex:card-sb-shift (La dimostrazione per uno spostamento)
Sia $A = B = \mathbb{N}$ e $f(n) = g(n) = n + 1$. Entrambe sono iniettive, e il teorema fornisce una biiezione, anche se l'identità ne era già una. La dimostrazione ne costruisce una diversa. Qui $g(B) = \{1, 2, 3, \dots\}$, quindi $C_0 = \{0\}$. Poi $C_1 = g(f(\{0\})) = \{2\}$, $C_2 = \{4\}$, e $C_n = \{2n\}$. Quindi $C$ è l'insieme dei numeri pari. La funzione $h$ è $f$ sui numeri pari e $g^{-1}$ sui numeri dispari:
$$ h(x) = \begin{cases} x + 1 & \text{se } x \text{ è pari}, \\ x - 1 & \text{se } x \text{ è dispari}. \end{cases} $$
Scambia 0 con 1, 2 con 3, 4 con 5, e così via. La @fig:schroeder-bernstein-chains disegna le due iniezioni e la biiezione $h$.
:::

::: figure fig:schroeder-bernstein-chains {fig=f1-schroeder-bernstein-chains width=1.0}
La dimostrazione per $f(n) = g(n) = n + 1$ su $\mathbb{N}$. (a) Le frecce di $f$ scendono da $A$ a $B$, e le frecce di $g$ salgono da $B$ a $A$. Gli elementi di $C$ in colore partono da $C_0 = \{0\}$, l'elemento non raggiunto da $g$, e seguono $g \circ f$. (b) La biiezione $h$: su $C$ segue $f$, e fuori da $C$ segue $g$ all'indietro.
:::

## Usare il teorema

Con il teorema, due iniezioni bastano per dimostrare che due insiemi hanno la stessa cardinalità, e un'iniezione è spesso più facile da trovare di una biiezione.

::: example ex:card-closed-open (Intervalli chiusi e aperti)
Le due iniezioni dell'apertura del capitolo, $(0, 1) \to [0, 1]$ e $[0, 1] \to (0, 1)$, danno $[0, 1] \approx (0, 1)$ per il @thm:schroeder-bernstein. Con l'@ex:card-interval-line, $[0, 1] \approx \mathbb{R}$. Allo stesso modo, qualsiasi intervallo con più di un punto è equinumeroso a $\mathbb{R}$.
:::

::: example ex:card-reals-power-set (La retta e i sottoinsiemi dei numeri naturali)
Mostriamo che $\mathbb{R} \approx \mathcal{P}(\mathbb{N})$. In una direzione, la @sec:diagonal-argument fornisce un'iniezione da $\{0, 1\}^{\mathbb{N}}$ in $[0, 1)$, quindi $\mathcal{P}(\mathbb{N}) \preceq \mathbb{R}$ per il @cor:card-power-nat-uncountable. Nell'altra direzione, manda ogni numero reale $x$ nell'insieme $\{q \in \mathbb{Q} \mid q < x\}$, un sottoinsieme di $\mathbb{Q}$. Se $x < y$, esiste un numero razionale $q$ con $x < q < y$ (lo dimostra N1, Capitolo 1), e $q$ sta nell'insieme di $y$ ma non in quello di $x$. Quindi la funzione è iniettiva, e $\mathbb{R} \preceq \mathcal{P}(\mathbb{Q})$. Infine $\mathcal{P}(\mathbb{Q}) \approx \mathcal{P}(\mathbb{N})$, poiché $\mathbb{Q} \approx \mathbb{N}$ (@exr:card-equinumerous-power). Per il teorema, $\mathbb{R} \approx \mathcal{P}(\mathbb{N})$.
:::

::: example ex:card-pairs-sb (Coppie senza la formula di accoppiamento)
La funzione $n \mapsto (n, 0)$ è un'iniezione $\mathbb{N} \to \mathbb{N} \times \mathbb{N}$, e $(m, n) \mapsto 2^m 3^n$ è un'iniezione $\mathbb{N} \times \mathbb{N} \to \mathbb{N}$, per l'unicità della scomposizione in primi. Quindi $\mathbb{N} \times \mathbb{N} \approx \mathbb{N}$ per il teorema, senza la formula della @prop:card-pairing.
:::

::: pitfall pit:card-sb-two-directions
Il teorema richiede un'iniezione in ciascuna direzione. Due iniezioni nella stessa direzione non dimostrano nulla. L'inclusione $\mathbb{N} \to \mathbb{R}$ e la funzione $n \mapsto -n$ sono due iniezioni da $\mathbb{N}$ a $\mathbb{R}$, ma $\mathbb{N} \not\approx \mathbb{R}$. Prima di applicare il teorema, scrivi entrambe le iniezioni con i loro domini e codomini.
:::

::: pitfall pit:card-sb-inverse-domain
Nella dimostrazione, $g^{-1}(x)$ non è l'inversa di una biiezione, perché $g$ non deve essere suriettiva. È definita solo per $x \in g(B)$. La dimostrazione deve verificare che ogni $x \notin C$ appartenga a $g(B)$ prima di usare $g^{-1}(x)$, e lo fa grazie a $C_0 \subseteq C$.
:::

::: check chk:card-sb
1. Nell'@ex:card-sb-shift, calcola $h(6)$ e $h(7)$.
2. Sia $A = B = \mathbb{N}$, $f(n) = 2n$ e $g(n) = 2n$. Calcola $C_0$, $C_1$ e $C_2$.
3. Dai iniezioni in entrambe le direzioni tra $\mathbb{N}$ e $\mathbb{Z}$.
:::
