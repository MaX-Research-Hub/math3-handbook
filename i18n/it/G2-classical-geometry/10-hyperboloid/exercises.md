---
title: Esercizi
source: content/G2-classical-geometry/10-hyperboloid/exercises.md
source_hash: "328c1fd8"
translator: agent
reviewed_by: ""
---

::: exercise exr:hyb-distance-example {level=1}
Solleva i punti $(1, 0)$ e $(0, 1)$ del piano a $\mathbf{H}^2$ e trova la loro distanza.
:::

::: exercise exr:hyb-vector-type {level=1}
Classifica $(1, 2, 2)$, $(2, 1, 3)$ e $(0, 3, 3)$ come di tipo tempo, di tipo spazio o di tipo luce. Scala quello di tipo tempo fino a ottenere un punto di $\mathbf{H}^2$.
:::

::: exercise exr:hyb-reflection-branch {level=1}
Sia $n = (\cosh s, 0, \sinh s)$. Dimostra che $r_n$ manda $p(t)$ in $p(2s - t)$.
:::

::: exercise exr:hyb-lightlike-product {level=2}
Siano $\ell$ e $\ell'$ di tipo luce con ultima coordinata positiva. Dimostra che $\langle \ell, \ell' \rangle \le 0$, con uguaglianza esattamente quando $\ell' = a \ell$.
:::

::: exercise exr:hyb-transitive {level=2}
Trova una matrice di $\mathrm{O}^+(2,1)$ che mandi $e_3$ in $(1, 1, \sqrt{3})$.
:::

::: exercise exr:hyb-translation-distance {level=2}
Sia $x = (0, \sinh y, \cosh y)$, un punto alla distanza $y$ dall'asse di $B_t$. Dimostra che $\cosh d(x, B_t x) = 1 + \cosh^2 y \, (\cosh t - 1)$. Quali punti si muovono meno?
:::

::: exercise exr:hyb-pythagoras-compare {level=2}
Dimostra che un triangolo rettangolo iperbolico soddisfa $c^2 > a^2 + b^2$. Usa la funzione $f(u) = \ln \cosh \sqrt{u}$ e il fatto che $\tanh(s) / s$ decresce.
:::

::: exercise exr:hyb-equilateral {level=2}
Trova il lato del triangolo equilatero con tre angoli di $\pi / 4$ e il suo difetto.
:::

::: exercise exr:hyb-two-reflections-type {level=2}
Sia $m = (1, 0, 0)$. Indica il tipo di $r_m r_n$ e il suo angolo o la sua distanza, per $n = (\cosh 1, 0, \sinh 1)$, $n = (0, 1, 0)$ e $n = (1, 1, 1)$.
:::

::: exercise exr:hyb-solve-sss {level=2 compute=true}
Risolvi il triangolo con lati $1$, $1.5$ e $2$. Trova il suo difetto, confrontalo con quello del triangolo euclideo con gli stessi lati e verifica il teorema dei seni.
:::

::: exercise exr:hyb-classification-proof {level=3}
Dimostra le parti 2 e 3 del @thm:hyb-classification. Per una traslazione, mostra che $A$ manda ciascuno dei due estremi del suo asse in un multiplo di sé stesso. Per $A$ parabolica, mostra prima che tutti e tre gli autovalori valgono $1$.
:::

::: exercise exr:hyb-ultraparallel-distance {level=3}
Sia $|\langle m, n \rangle| > 1$. Dimostra che la retta $L_k$ con $k$ multiplo di $J(m \times n)$ è perpendicolare a $L_m$ e $L_n$, e che i punti in cui le incontra si trovano alla distanza $\delta$ con $\cosh \delta = |\langle m, n \rangle|$.
:::

::: exercise exr:hyb-aaa {level=3}
Dimostra che $\cosh c = (\cos \gamma + \cos \alpha \cos \beta) / (\sin \alpha \sin \beta)$. Deduci che due triangoli iperbolici con gli stessi angoli sono congruenti.
:::

::: exercise exr:hyb-plane-separation {level=3}
Sia $L_n$ una retta. Dimostra che un segmento con estremi fuori da $L_n$ incontra $L_n$ esattamente quando $\langle x, n \rangle$ ha segni opposti ai suoi estremi. Deduci l'assioma B4 per $\mathbf{H}^2$.
:::

::: exercise exr:hyb-lobachevsky-unit {level=4 source=lobachevsky1840}
Dimostra che $\Pi$ è una biiezione decrescente da $(0, \infty)$ a $(0, \pi / 2)$, e che $\tan(\Pi(d_1 + d_2) / 2) = \tan(\Pi(d_1) / 2) \tan(\Pi(d_2) / 2)$. Lobačevskij scrisse $\tan(\Pi(x) / 2) = a^{-x}$. Trova $a$ quando l'unità di lunghezza è $k$ nelle nostre unità.
:::

::: exercise exr:hyb-circle-length {level=4 source=bolyai1832}
La lunghezza di una curva $\gamma$ in $\mathbf{H}^2$ è $\int \sqrt{\langle \gamma'(t), \gamma'(t) \rangle} \, dt$. Dimostra che la circonferenza di raggio $r$ centrata in $e_3$ ha lunghezza $2 \pi \sinh r$. Confronta con $2 \pi r$.
:::

::: exercise exr:hyb-stereographic {level=4 source=reynolds1993}
Sia $\sigma(x) = (x_1, x_2) / (1 + x_3)$, la proiezione di $\mathbf{H}^2$ da $(0, 0, -1)$ al piano $x_3 = 0$. Dimostra che $\sigma$ manda $\mathbf{H}^2$ sul disco unitario aperto, e ogni retta in un diametro o in un arco di circonferenza che incontra la circonferenza unitaria ad angoli retti.
:::

## Parliamone

- In fisica un punto di $\mathbf{H}^2$ è la velocità di un osservatore, e $B_t$ cambia l'osservatore. Perché la somma di velocità vicine a quella della luce somiglia alla somma di distanze in $\mathbf{H}^2$?
- Ogni carta di $\mathbf{H}^2$ su un disco piano deforma qualcosa. Quali carte di questo capitolo conservano le rette, e quali conservano gli angoli? Confronta con le carte della Terra.
