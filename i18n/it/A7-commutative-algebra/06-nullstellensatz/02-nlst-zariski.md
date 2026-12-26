---
title: Il lemma di Zariski
source: content/A7-commutative-algebra/06-nullstellensatz/02-nlst-zariski.md
source_hash: "b3f59e35"
translator: agent
reviewed_by: ""
---

::: definition def:nlst-affine-algebra (Algebra affine)
Sia $k$ un campo. Un'**algebra affine** su $k$ è una $k$-algebra commutativa $A$ generata come anello da $k$ e da un numero finito di elementi $a_1, \dots, a_n$. Scriviamo $A = k[a_1, \dots, a_n]$. Un **dominio affine** è un'algebra affine che è un dominio.
:::

::: lean def:nlst-affine-algebra
:::

Un altro nome è $k$-algebra finitamente generata. La valutazione $x_i \mapsto a_i$ è un omomorfismo da $k[x_1, \dots, x_n]$ su $A$, quindi
$$ A \cong k[x_1, \dots, x_n]/I , $$
dove $I$ è l'ideale dei polinomi $f$ tali che $f(a_1, \dots, a_n) = 0$. Viceversa ogni quoziente di questo tipo è un'algebra affine. Per il teorema della base di Hilbert, le algebre affini sono noetheriane (@cor:noeth-polynomials e la @prop:noeth-quotient). Se $A$ è affine e $f \in A$, allora la localizzazione $A[1/f] = A_f \cong A[x]/(fx - 1)$ è anch'essa affine, per la @prop:lclz-away-quotient.

::: pitfall
Attenzione: un'algebra finita su $k$ è finitamente generata come modulo, cioè come spazio vettoriale. Un'algebra affine è finitamente generata come anello. L'anello $k[x]$ è affine, ma non è un'algebra finita, perché le potenze di $x$ sono linearmente indipendenti.
:::

## Il teorema

Per i campi le due nozioni dell'avvertimento coincidono. Questo è il **lemma di Zariski**.

::: theorem thm:nlst-zariski (Lemma di Zariski)
Sia $k$ un campo e sia $K$ un campo che contiene $k$ ed è un'algebra affine su $k$. Allora $K$ è un'estensione finita di $k$.
:::

::: proof
Sia $K = k[a_1, \dots, a_n]$. Per il @thm:aclo-degree-invariant alcuni dei generatori formano una base di trascendenza di $K$ su $k$. Numeriamoli $a_1, \dots, a_r$. Mostriamo che $r = 0$.

Supponiamo $r \geq 1$ e poniamo $P = k[a_1, \dots, a_r]$. È un anello di polinomi, poiché $a_1, \dots, a_r$ sono algebricamente indipendenti. Gli elementi $a_{r+1}, \dots, a_n$ sono algebrici sul campo delle frazioni di $P$. Per il @lem:intx-denominators esiste per ciascuno di essi un elemento non nullo di $P$ il cui prodotto con $a_j$ è intero su $P$. Sia $f \in P$ il prodotto di questi elementi, con $f = 1$ quando $r = n$. Allora $f a_j$ è intero su $P$ per ogni $j > r$, quindi $a_j = (f a_j)/f$ è intero sull'anello $P[1/f]$. Per il punto 3 della @prop:intx-tower, $K$ è intero su $P[1/f]$. Poiché $K$ è un campo, $P[1/f]$ è un campo, per la @prop:intx-field.

Ora consideriamo $g = 1 + a_1 f \in P$. Ha grado positivo in $a_1$, quindi $g \neq 0$ e $g$ non è invertibile in $P$. Nel campo $P[1/f]$ ammette un inverso $h/f^N$ con $h \in P$, dunque $f^N = gh$. D'altra parte,
$$ 1 = (g - a_1 f)^N \in (g) + (f^N) = (g) $$
in $P$. Quindi $g$ è un elemento invertibile di $P$, una contraddizione.

Quindi $r = 0$ e ogni $a_i$ è algebrico su $k$. Su un campo, algebrico significa intero. Perciò $K = k[a_1, \dots, a_n]$ è un'algebra finita su $k$, per il punto 2 della @prop:intx-tower.
:::

::: lean thm:nlst-zariski
:::

La dimostrazione si fonda su un fatto. L'anello di polinomi $P$ non diventa un campo quando si inverte un elemento $f$, poiché $1 + a_1 f$ non è invertibile e non ha fattori comuni con $f$. L'@exr:nlst-zariski dà una seconda dimostrazione.

Così, tra i campi che contengono $k$, le algebre affini sono esattamente le estensioni finite. Per esempio, $k(x)$ non è finitamente generata come $k$-algebra, benché sia generata da un elemento come campo.

## Campi residui

Sia $\mathfrak{m}$ un ideale massimale di un anello $A$. Il suo **campo residuo** è $A/\mathfrak{m}$.

::: proposition prop:nlst-residue-fields (Ideali massimali di algebre affini)
Sia $B$ un'algebra affine su un campo $k$.

1. Per ogni ideale massimale $\mathfrak{n}$ di $B$, il campo residuo $B/\mathfrak{n}$ è un'estensione finita di $k$. Se $k$ è algebricamente chiuso, l'applicazione $k \to B/\mathfrak{n}$ è un isomorfismo.
2. Sia $\varphi : A \to B$ un omomorfismo di $k$-algebre. Se $\mathfrak{n}$ è un ideale massimale di $B$, allora $\varphi^{-1}(\mathfrak{n})$ è un ideale massimale di $A$.
:::

::: proof
1. Il campo $B/\mathfrak{n}$ è generato su $k$ dalle immagini dei generatori di $B$. Quindi è un'estensione finita di $k$, per il @thm:nlst-zariski. Un campo algebricamente chiuso non ha estensioni finite tranne sé stesso, per il @thm:aclo-closed-equiv.
2. Poniamo $\mathfrak{p} = \varphi^{-1}(\mathfrak{n})$. L'applicazione $\varphi$ induce iniezioni $k \to A/\mathfrak{p} \to B/\mathfrak{n}$. Per il punto 1, il dominio $A/\mathfrak{p}$ è contenuto in un'estensione finita di $k$, quindi è intero su $k$. Per la @prop:intx-field è un campo.
:::

::: lean prop:nlst-residue-fields
:::

Il punto 2 non vale in generale per gli anelli. Nell'inclusione $\mathbb{Z} \to \mathbb{Q}$ la controimmagine dell'ideale massimale $(0)$ è $(0)$, che non è massimale. Per questo nel Capitolo 1 abbiamo lavorato con tutti i primi.

::: example ex:nlst-residue
In $\mathbb{Q}[x, y]$ sia $\mathfrak{m} = (x^2 - 2, y^2 - 3)$. I monomi $1, x, y, xy$ generano il quoziente su $\mathbb{Q}$. Il quoziente si manda suriettivamente sul campo $\mathbb{Q}(\sqrt 2, \sqrt 3)$, che ha grado $4$ su $\mathbb{Q}$. Quindi l'applicazione è un isomorfismo e $\mathfrak{m}$ è massimale, con campo residuo di grado $4$. L'ideale $(x^2 - 2, y^2 - 2)$ non è massimale. Contiene $(x - y)(x + y)$. Non contiene $x - y$, che non è nullo nello zero comune $(\sqrt 2, -\sqrt 2)$, né $x + y$, che non è nullo in $(\sqrt 2, \sqrt 2)$.
:::

::: check chk:nlst-zariski
1. Trova il campo residuo di $\mathbb{Q}[x, y]$ in $(x^2 + 1, y - x)$ e il suo grado su $\mathbb{Q}$.
2. Dimostra che l'anello locale $k[x]_{(x)}$ non è un'algebra affine su $k$. Che cosa succede quando si inverte $x$?
3. In quale punto della dimostrazione del @thm:nlst-zariski si usa che $K$ è un campo?
:::
