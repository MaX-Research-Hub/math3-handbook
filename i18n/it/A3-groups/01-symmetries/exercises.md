---
title: Esercizi
source: content/A3-groups/01-symmetries/exercises.md
source_hash: "5d3979a7"
translator: agent
reviewed_by: ""
---

::: exercise exr:grp-fill-tables {level=1}
Scrivi la tabella di Cayley di ciascun gruppo e trova l'inverso di ogni elemento.

1. $\mathbb{Z}/3$ con l'addizione.
2. $U(10) = \{1, 3, 7, 9\}$ con la moltiplicazione modulo 10.
3. $\{1, -1, i, -i\}$ con la moltiplicazione tra numeri complessi.
:::

::: exercise exr:grp-test-axioms {level=1}
Quali di questi sono gruppi? Per ciascuno che non lo è, indica un assioma che non vale.

1. $\mathbb{Z}$ con la sottrazione.
2. I numeri razionali positivi con la moltiplicazione.
3. Gli interi dispari con l'addizione.
4. $\{0, 1, 2, 3\}$ con la moltiplicazione modulo 4.
5. I numeri reali diversi da $-1$, con l'operazione $a * b = a + b + ab$.
:::

::: exercise exr:grp-orders-small {level=1}
1. Trova l'ordine di ogni elemento di $\mathbb{Z}/8$.
2. Trova l'ordine di ogni elemento di $U(10)$. Esiste un elemento le cui potenze danno tutti gli elementi di $U(10)$?
:::

::: exercise exr:grp-permutation-products {level=1}
In $S_4$ sia $\sigma = (1\ 2\ 3)$ e $\tau = (2\ 4)$. Calcola $\sigma\tau$, $\tau\sigma$, $\sigma^{-1}$ e $(\sigma\tau)^{-1}$ in notazione ciclica. Verifica che $(\sigma\tau)^{-1} = \tau^{-1}\sigma^{-1}$.
:::

::: exercise exr:grp-roots-of-unity {level=1}
Sia $\zeta = \cos(2\pi/6) + i \sin(2\pi/6)$.

1. Scrivi $\zeta^k$ per $k = 0, 1, \dots, 5$ nella forma $a + bi$.
2. Trova l'ordine di ogni $\zeta^k$ in $\mathbb{C}^\times$.
3. Dimostra che $\{1, \zeta^2, \zeta^4\}$ è un gruppo con la moltiplicazione.
:::

::: exercise exr:grp-table-d4 {level=2}
Scrivi la tabella di Cayley di $D_4$, con gli elementi nell'ordine $e, r, r^2, r^3, s, rs, r^2 s, r^3 s$. Usa le regole dell'@eq:grp-dihedral-products e non disegnare quadrati. Poi trova l'ordine di ogni elemento.
:::

::: exercise exr:grp-order-of-power {level=2}
1. Sia $g$ di ordine 18. Trova gli ordini di $g^4$, $g^6$, $g^9$ e $g^{10}$.
2. Dimostra che $g$ e $g^{-1}$ hanno lo stesso ordine, per ogni elemento $g$ di un gruppo.
3. Dimostra che $g$ e $hgh^{-1}$ hanno lo stesso ordine, per ogni coppia di elementi $g$ e $h$ di un gruppo.
:::

::: exercise exr:grp-exponent-two {level=2}
Sia $G$ un gruppo in cui $g^2 = e$ per ogni $g$. Dimostra che $G$ è abeliano. Dai un esempio di un tale gruppo con quattro elementi.
:::

::: exercise exr:grp-square-of-product {level=2}
Dimostra che un gruppo $G$ è abeliano esattamente quando $(ab)^2 = a^2 b^2$ per ogni $a$ e $b$ in $G$.
:::

::: exercise exr:grp-units-isomorphic {level=2}
1. Dimostra che $U(10)$ è isomorfo a $\mathbb{Z}/4$. Dai l'isomorfismo.
2. Dimostra che $U(8)$ è isomorfo a $U(12)$. Dai l'isomorfismo.
3. Dimostra che $U(16)$ non è isomorfo a $\mathbb{Z}/8$.
:::

::: exercise exr:grp-dihedral-reflections {level=2}
Sia $n \geq 3$.

1. Dimostra che ogni elemento $r^k s$ ha ordine 2.
2. Dimostra che il prodotto di due riflessioni è una rotazione: $(r^a s)(r^b s) = r^{a-b}$.
3. Dimostra che ogni elemento di $D_n$ è un prodotto delle due riflessioni $s$ e $rs$.
:::

::: exercise exr:grp-closure-compute {level=2 compute=true}
Usa i pacchetti `perm` e `cayley` dell'@alg:grp-closure.

1. Trova tutti i prodotti di $(1\ 2\ 3\ 4)$ e $(1\ 2)$ in $S_4$. Quanti sono? Conta gli elementi di ciascun ordine.
2. Ripeti per $(1\ 2\ 3\ 4)$ e $(1\ 3)$. Quale gruppo ottieni?
3. Trova i prodotti di $(1\ 2\ 3)$ e $(1\ 2)(3\ 4)$. Quanti sono?
:::

::: exercise exr:grp-cancellation-group {level=3}
Sia $G$ un insieme finito con un'operazione associativa che soddisfa entrambe le leggi di cancellazione: $ab = ac$ implica $b = c$, e $ba = ca$ implica $b = c$.

1. Dimostra che $G$ è un gruppo, se non è vuoto.
2. Mostra con un esempio che ciò non vale per gli insiemi infiniti.
:::

::: exercise exr:grp-cube-rotations {level=3}
Una rotazione di un cubo è una simmetria del cubo che è una rotazione attorno a un asse passante per il suo centro.

1. Dimostra che il cubo ha 24 rotazioni. Conta le posizioni di una faccia e poi le rotazioni attorno al suo asse.
2. Classifica le rotazioni secondo gli assi: attraverso i centri di due facce opposte, attraverso due vertici opposti, e attraverso i punti medi di due spigoli opposti. Trova l'ordine di ogni rotazione.
3. Confronta il numero di elementi di ciascun ordine con la tua risposta all'@exr:grp-closure-compute.
:::

::: exercise exr:grp-bracketings {level=3}
Un prodotto $abcd$ di quattro fattori può avere le parentesi in cinque modi, come $((ab)c)d$ e $a(b(cd))$. Sia $b_n$ il numero di modi di mettere le parentesi in un prodotto di $n$ fattori, con $b_1 = b_2 = 1$.

1. Dimostra che $b_n = b_1 b_{n-1} + b_2 b_{n-2} + \dots + b_{n-1} b_1$ per $n \geq 2$. Usa l'ultima moltiplicazione da eseguire, come nella dimostrazione della @prop:grp-general-associativity.
2. Trova $b_5$ e $b_6$.
:::

::: exercise exr:grp-gl2-f2 {level=3}
Sia $\mathbb{F}_2 = \{0, 1\}$ il campo con due elementi.

1. Dimostra che $\mathrm{GL}_2(\mathbb{F}_2)$ ha sei elementi, ed elencali.
2. Ogni matrice $A$ in $\mathrm{GL}_2(\mathbb{F}_2)$ permuta i tre vettori non nulli $(1, 0)$, $(0, 1)$ e $(1, 1)$ di $\mathbb{F}_2^2$. Dimostra che ciò dà un isomorfismo da $\mathrm{GL}_2(\mathbb{F}_2)$ a $S_3$.
:::

::: exercise exr:grp-cayley-1854 {level=4 source=cayley1854}
Il primo articolo di Cayley sui gruppi afferma che un gruppo di ordine 4 ha una di due tabelle, e lo stesso vale per un gruppo di ordine 6. Dimostra entrambe le affermazioni, senza usare il teorema di Lagrange.

1. Sia $G$ di ordine 4. Dimostra che nessun elemento ha ordine 3. Poi dimostra che $G \cong \mathbb{Z}/4$ oppure $G \cong V_4$.
2. Sia $G$ di ordine 6. Dimostra che nessun elemento ha ordine 4 o 5, e poi che $G$ ha un elemento di ordine 3 o di ordine 6. Usa l'@exr:grp-exponent-two per escludere il caso in cui $g^2 = e$ per ogni $g$.
3. Sia $a$ di ordine 3 e $b \notin \{e, a, a^2\}$. Dimostra che $G = \{e, a, a^2, b, ab, a^2 b\}$, che $b^2 = e$ oppure $G$ è ciclico, e che $ba = ab$ oppure $ba = a^2 b$. Concludi che $G \cong \mathbb{Z}/6$ oppure $G \cong S_3$.
:::
