---
title: Omomorfismi di anelli
source: content/A4-rings/01-rings-ideals/05-rng-homomorphisms.md
source_hash: "676d28dd"
translator: agent
reviewed_by: ""
---

La riduzione modulo $5$ manda ogni intero nella sua classe di resto, e rispetta entrambe le operazioni: il resto di una somma è la somma dei resti, e lo stesso vale per i prodotti. In A3 abbiamo chiamato [[group-homomorphism|omomorfismo]] un'applicazione che rispetta una sola operazione. Un'applicazione tra anelli deve rispettare entrambe le operazioni e l'identità.

## La definizione

::: definition def:rng-homomorphism (Omomorfismo di anelli)
Siano $R$ e $S$ anelli. Un **omomorfismo di anelli** è un'applicazione $\varphi : R \to S$ tale che, per ogni $a, b \in R$,
$$ \varphi(a + b) = \varphi(a) + \varphi(b), \qquad \varphi(ab) = \varphi(a)\varphi(b), \qquad \varphi(1) = 1 . $$
:::

::: lean def:rng-homomorphism
:::

La prima regola afferma che $\varphi$ è un omomorfismo dei gruppi additivi. Quindi $\varphi(0) = 0$ e $\varphi(-a) = -\varphi(a)$ per A3 (@def:hom-homomorphism). La terza regola non segue dalle altre due. L'applicazione $\mathbb{Z} \to \mathbb{Z} \times \mathbb{Z}$, $a \mapsto (a, 0)$, rispetta somme e prodotti, ma manda $1$ in $(1, 0)$, che non è l'identità $(1, 1)$. Non la consideriamo un omomorfismo di anelli.

Un omomorfismo di anelli manda elementi invertibili in elementi invertibili: se $ab = 1$, allora $\varphi(a)\varphi(b) = \varphi(1) = 1$. Quindi $\varphi$ si restringe a un omomorfismo di gruppi $R^{\times} \to S^{\times}$.

## Esempi

::: example ex:rng-homomorphisms (Omomorfismi di anelli)
1. La riduzione $\mathbb{Z} \to \mathbb{Z}/n$, $a \mapsto a \bmod n$, è un omomorfismo di anelli, per la @prop:pc-congruence-arithmetic. La @fig:rng-reduction avvolge la retta degli interi su una circonferenza di cinque punti per $n = 5$.
2. Sia $R$ un anello commutativo e sia $c \in R$. La valutazione in $c$ è l'applicazione $R[x] \to R$, $f \mapsto f(c)$. È un omomorfismo di anelli, poiché $(f + g)(c) = f(c) + g(c)$ e $(fg)(c) = f(c)g(c)$. La seconda regola usa $ab = ba$ in $R$. La @fig:rng-evaluation mostra la valutazione in $2$ su polinomi a coefficienti reali.
3. La coniugazione complessa $\mathbb{C} \to \mathbb{C}$, $z \mapsto \bar z$, è un omomorfismo di anelli: $\overline{z + w} = \bar z + \bar w$ e $\overline{zw} = \bar z \bar w$. Manda $\mathbb{Z}[i]$ in sé stesso.
4. L'inclusione $S \to R$ di un sottoanello è un omomorfismo di anelli.
5. L'applicazione $\mathbb{Z}[i] \to \mathbb{Z}/5$, $a + bi \mapsto a + 2b \bmod 5$, è un omomorfismo di anelli. Rispetta le somme. Per i prodotti, $(a + bi)(c + di) = (ac - bd) + (ad + bc)i$ va in $ac - bd + 2(ad + bc)$, e $(a + 2b)(c + 2d) = ac + 2(ad + bc) + 4bd$. I due sono uguali modulo $5$, poiché $4bd \equiv -bd$. Il motivo è che $2^2 = 4 = -1$ in $\mathbb{Z}/5$, quindi $2$ gioca il ruolo di $i$.
6. Il determinante $M_n(\mathbb{R}) \to \mathbb{R}$ rispetta prodotti e identità, ma per $n \geq 2$ non rispetta le somme: $\det(I_2 + I_2) = 4$ mentre $\det I_2 + \det I_2 = 2$. Quindi non è un omomorfismo di anelli.
:::

::: figure fig:rng-reduction {fig=a4-rng-reduction width=0.55}
La riduzione $\mathbb{Z} \to \mathbb{Z}/5$ come avvolgimento. Gli interi $0, 1, \dots, 19$ stanno su una spirale che compie un giro ogni cinque interi. Ciascun raggio dal centro porta una classe di resto al punto $\bar 0, \bar 1, \dots, \bar 4$ sulla circonferenza esterna. Gli interi $0, 5, 10, 15$ sul raggio verso l'alto vanno tutti in $\bar 0$, e sono gli interi del nucleo nella figura.
:::

::: figure fig:rng-evaluation {fig=a4-rng-evaluation width=0.8}
Valutazione in $2$ su polinomi a coefficienti reali. Le curve spesse sono i grafici di $x - 2$, $x^2 - 4$ e $(x - 2)(x^2 - 1)$, e passano tutte per il punto cerchiato $(2, 0)$: questi polinomi stanno nel nucleo. Le curve sottili di $x^2 + 1$ e $x$ incontrano la retta tratteggiata $x = 2$ alle ordinate $5$ e $2$, che sono le loro immagini.
:::

## Omomorfismi a partire dagli interi

Gli interi hanno un posto speciale tra gli anelli. Per ogni anello $R$ c'è un solo modo di mandare $\mathbb{Z}$ in $R$.

::: proposition prop:rng-from-z (L'omomorfismo da Z)
Per ogni anello $R$ esiste esattamente un omomorfismo di anelli $\mathbb{Z} \to R$. Esso manda $k$ nel multiplo $k \cdot 1$ dell'identità di $R$.
:::

::: proof
Sia $\varphi : \mathbb{Z} \to R$ un omomorfismo di anelli. Allora $\varphi(1) = 1$, quindi $\varphi(k) = \varphi(1 + \dots + 1) = k \cdot 1$ per $k \geq 1$, $\varphi(0) = 0$ e $\varphi(-k) = -(k \cdot 1)$. Quindi ce n'è al più uno. Viceversa, l'applicazione $k \mapsto k \cdot 1$ rispetta le somme per le leggi dei multipli nel gruppo $(R, +)$. Rispetta i prodotti, poiché $(j \cdot 1)(k \cdot 1) = jk \cdot (1 \cdot 1) = jk \cdot 1$ per le leggi distributive, e manda $1$ in $1$.
:::

::: lean prop:rng-from-z
:::

Per $R = \mathbb{Z}/n$ questo omomorfismo è la riduzione modulo $n$. Per $R = M_2(\mathbb{R})$ manda $k$ nella matrice scalare $kI_2$. Il Capitolo 3 usa il suo nucleo per definire la caratteristica di un anello.

## Nucleo e immagine

::: definition def:rng-kernel (Nucleo di un omomorfismo di anelli)
Il **nucleo di un omomorfismo di anelli** $\varphi : R \to S$ è l'insieme $\ker \varphi = \{a \in R : \varphi(a) = 0\}$. La sua immagine è $\operatorname{im} \varphi = \{\varphi(a) : a \in R\}$.
:::

::: lean def:rng-kernel
:::

Il nucleo è il nucleo di $\varphi$ come omomorfismo dei gruppi additivi (@def:hom-kernel). Quindi $\varphi$ è iniettiva esattamente quando $\ker \varphi = \{0\}$, per la @prop:hom-injective-kernel. L'immagine è un sottoanello di $S$: contiene $\varphi(1) = 1$, e $\varphi(a) - \varphi(b) = \varphi(a - b)$ e $\varphi(a)\varphi(b) = \varphi(ab)$ vi stanno.

Il nucleo non è un sottoanello, tranne quando $S$ è l'anello nullo. Contiene $1$ solo se $\varphi(1) = 0$, cioè se $1 = 0$ in $S$. Ma il nucleo ha una proprietà di chiusura più forte, che la sezione successiva prende come definizione.

::: example ex:rng-kernels (Nuclei)
1. Il nucleo della riduzione $\mathbb{Z} \to \mathbb{Z}/n$ è $n\mathbb{Z}$, i multipli di $n$. L'immagine è tutto $\mathbb{Z}/n$.
2. Il nucleo della valutazione in $2$ su $\mathbb{R}[x]$ contiene $x - 2$, $x^2 - 4 = (x - 2)(x + 2)$ e ogni multiplo $(x - 2)g$. Viceversa, se $f(2) = 0$, allora $x - 2$ divide $f$ per il teorema del fattore. Quindi il nucleo è l'insieme dei multipli di $x - 2$. L'immagine è $\mathbb{R}$, poiché le costanti vanno in sé stesse.
3. Il nucleo della coniugazione complessa è $\{0\}$, e la sua immagine è $\mathbb{C}$.
4. Il nucleo dell'applicazione $\mathbb{Z}[i] \to \mathbb{Z}/5$ dell'@ex:rng-homomorphisms contiene $5$ e $2 - i$, e $(2 + i)(2 - i) = 5$. Il Capitolo 2 mostra che il nucleo è l'insieme dei multipli di $2 - i$.
:::

## Isomorfismi

::: definition def:rng-isomorphism (Isomorfismo di anelli)
Un **isomorfismo di anelli** è un omomorfismo di anelli che è una biiezione. Due anelli $R$ e $S$ sono **anelli isomorfi** quando esiste un isomorfismo di anelli $R \to S$, e allora scriviamo $R \cong S$.
:::

::: lean def:rng-isomorphism
:::

L'applicazione inversa di un isomorfismo di anelli $\varphi$ è un isomorfismo di anelli. Infatti, per $x = \varphi(a)$ e $y = \varphi(b)$ si ha $\varphi(ab) = xy$, quindi $\varphi^{-1}(xy) = ab = \varphi^{-1}(x)\varphi^{-1}(y)$. Lo stesso vale per le somme. Anelli isomorfi hanno la stessa struttura: lo stesso numero di elementi invertibili, di divisori dello zero e di elementi nilpotenti, e gli stessi ideali nel senso della sezione successiva.

::: example ex:rng-isomorphisms (Anelli isomorfi)
1. L'applicazione $\mathcal{P}(S) \to (\mathbb{Z}/2)^S$, $A \mapsto \chi_A$, della @sec:rng-examples è un isomorfismo di anelli.
2. L'applicazione $a + bi \mapsto \begin{bmatrix} a & -b \\ b & a \end{bmatrix}$ è un isomorfismo di anelli da $\mathbb{C}$ a un sottoanello di $M_2(\mathbb{R})$. Il prodotto di due di queste matrici è la matrice del prodotto dei numeri complessi.
3. L'applicazione $\mathbb{Z}/6 \to \mathbb{Z}/2 \times \mathbb{Z}/3$, $a \mapsto (a \bmod 2, a \bmod 3)$, è un omomorfismo di anelli. È iniettiva, poiché un numero divisibile per $2$ e per $3$ è divisibile per $6$. Entrambi gli anelli hanno sei elementi, quindi è una biiezione, e $\mathbb{Z}/6 \cong \mathbb{Z}/2 \times \mathbb{Z}/3$.
4. $\mathbb{Z}/4$ e $\mathbb{Z}/2 \times \mathbb{Z}/2$ non sono isomorfi. Entrambi hanno quattro elementi, ma $\mathbb{Z}/4$ ha il nilpotente non nullo $2$, mentre in $\mathbb{Z}/2 \times \mathbb{Z}/2$ ogni elemento soddisfa $a^2 = a$.
:::

::: check chk:rng-homomorphisms
1. $\mathbb{Z} \to \mathbb{Z}$, $a \mapsto 2a$, è un omomorfismo di anelli? E $\mathbb{Z}/6 \to \mathbb{Z}/3$, $a \mapsto a \bmod 3$?
2. Trova il nucleo e l'immagine della valutazione in $0$ su $\mathbb{Z}[x]$.
3. Esiste un omomorfismo di anelli $\mathbb{Z}/6 \to \mathbb{Z}$?
4. Dimostra che $\mathbb{Z}[i] \to \mathbb{Z}/5$, $a + bi \mapsto a + 3b \bmod 5$, è anch'esso un omomorfismo di anelli.
:::
