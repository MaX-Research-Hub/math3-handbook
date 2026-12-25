---
title: Esercizi
source: content/G2-classical-geometry/05-affine-geometry/exercises.md
source_hash: "4120010a"
translator: agent
reviewed_by: ""
---

::: exercise exr:afg-centroid-incentre {level=1}
Sia $A = (0, 0)$, $B = (4, 0)$, $C = (0, 3)$. Trova le coordinate baricentriche del baricentro di $ABC$. L'incentro è $(a A + b B + c C)/(a + b + c)$, con $a$, $b$, $c$ le lunghezze dei lati. Trovalo e verifica che dista $1$ dalla retta di ciascun lato.
:::

::: exercise exr:afg-triangle-map {level=1}
Trova la trasformazione affine di $\mathbb{R}^2$ che manda $(1, 0)$, $(0, 1)$, $(1, 1)$ in $(0, 0)$, $(2, 0)$, $(0, 2)$, nella forma $x \mapsto Mx + t$. Dove manda $(0, 0)$?
:::

::: exercise exr:afg-span-three {level=1}
Trova l'inviluppo affine dei punti $(1, 0, 0)$, $(0, 1, 1)$, $(2, 1, 0)$ di $\mathbb{R}^3$ come insieme delle soluzioni di un'equazione lineare.
:::

::: exercise exr:afg-medians {level=2}
Dimostra la @prop:afg-centroid per i triangoli in $\mathbb{R}^2$ con il metodo della @sec:afg-ceva-menelaus: verificala per il triangolo $(0, 0)$, $(2, 0)$, $(1, \sqrt3)$ e usa una trasformazione affine.
:::

::: exercise exr:afg-varignon-area {level=2}
Sia $ABCD$ un quadrilatero convesso in $\mathbb{R}^2$. Dimostra che l'area del parallelogramma di Varignon $KLMN$ della @prop:afg-varignon è la metà dell'area di $ABCD$.
:::

::: exercise exr:afg-area-ratio {level=2}
Sia $f(x) = Mx + t$ una trasformazione affine di $\mathbb{R}^2$. Dimostra che $f$ moltiplica le aree per $|\det M|$. Deduci che le tre mediani dividono un triangolo in sei triangoli con la stessa area.
:::

::: exercise exr:afg-agl-line {level=2}
Dimostra che $|\mathrm{AGL}_1(\mathbb{F}_p)| = p(p - 1)$ per $p$ primo. Trova $|\mathrm{AGL}_2(\mathbb{F}_q)|$.
:::

::: exercise exr:afg-helly-nonconvex {level=2}
Trova tre insiemi in $\mathbb{R}^2$, ciascuno unione di due dischi, tali che due qualsiasi si intersechino, ma i tre non abbiano un punto comune. Poi trova quattro insiemi connessi in $\mathbb{R}^2$, tre qualsiasi dei quali si intersecano, senza un punto comune a tutti e quattro. Quale passo della dimostrazione del @thm:afg-helly non funziona?
:::

::: exercise exr:afg-fundamental-rationals {level=3}
Dimostra che una biiezione di $\mathbb{Q}^2$ che manda ogni retta su una retta è affine. Adatta la dimostrazione del @thm:afg-fundamental.
:::

::: exercise exr:afg-caratheodory {level=3}
Dimostra il @thm:afg-caratheodory. Sia $X = \sum_{i=1}^{k} \lambda_i X_i$ una combinazione convessa con tutti i $\lambda_i > 0$ e $k \ge n + 2$. Prendi una dipendenza $\sum_i c_i X_i = 0$ con $\sum_i c_i = 0$ e mostra che $\lambda_i - t c_i$ per un opportuno $t > 0$ dà una combinazione convessa con meno punti.
:::

::: exercise exr:afg-helly-infinite {level=3}
1. Dimostra il @thm:afg-helly per gli intervalli chiusi di $\mathbb{R}$ direttamente.
2. Sia $\mathcal{F}$ una famiglia infinita di insiemi convessi compatti in $\mathbb{R}^n$, $n + 1$ qualsiasi dei quali si intersecano. Dimostra che tutti gli insiemi di $\mathcal{F}$ hanno un punto comune.
3. Mostra che la parte 2 non vale per gli insiemi chiusi $[k, \infty)$, $k = 1, 2, 3, \dots$ di $\mathbb{R}$.
:::

::: exercise exr:afg-f2-bijections {level=3}
In $\mathbb{F}_2^n$ ogni retta ha esattamente due punti, quindi ogni biiezione manda rette su rette.

1. Mostra che ogni biiezione di $\mathbb{F}_2^2$ è affine.
2. Mostra che la biiezione di $\mathbb{F}_2^3$ che scambia $(0, 0, 0)$ e $(1, 0, 0)$ e fissa gli altri sei punti non è affine.
3. Quale passo della dimostrazione del @thm:afg-fundamental non funziona su $\mathbb{F}_2$? Mostra che la biiezione della parte 2 non manda ogni piano su un piano.
:::

::: exercise exr:afg-helly-discs {level=3 compute=true}
Scriviamo un programma che disegna $m$ dischi casuali e decide se tre qualsiasi di essi, e tutti gli $m$, hanno un punto comune. Esegui il programma molte volte e verifica il @thm:afg-helly.
:::

::: exercise exr:afg-mobius-areas {level=4 source=mobius1827}
Siano $X_1$, $X_2$, $X_3$ con coordinate baricentriche $(x_i, y_i, z_i)$ rispetto al triangolo $ABC$.

1. Dimostra che l'area orientata di $X_1 X_2 X_3$ è $\det [x_i \ y_i \ z_i]$ volte l'area orientata di $ABC$.
2. Siano $P$, $Q$, $R$ i punti dei lati $BC$, $CA$, $AB$ tali che $\overline{BP}/\overline{PC} = \overline{CQ}/\overline{QA} = \overline{AR}/\overline{RB} = 2$. Dimostra che le ceviane $AP$, $BQ$, $CR$ delimitano un triangolo che ha un settimo dell'area di $ABC$.
:::

::: exercise exr:afg-helly-sharp {level=4 source=helly1923}
Mostra che il numero $n + 1$ nel @thm:afg-helly non si può rendere più piccolo: trova $n + 1$ insiemi convessi in $\mathbb{R}^n$, $n$ qualsiasi dei quali si intersecano, senza un punto comune a tutti.
:::

::: exercise exr:afg-radon-sharp {level=4 source=radon1921}
Mostra che il numero $n + 2$ è il minimo possibile: $n + 1$ punti affinemente indipendenti di $\mathbb{R}^n$ non ammettono una partizione di Radon. Poi mostra che quattro punti nel piano, a tre a tre non allineati, hanno esattamente una partizione di Radon, e che questa ha la forma (a) o (b) della @fig:afg-radon.
:::

## Parliamone

- Quali fatti della geometria della scuola sopravvivono in geometria affine e quali richiedono una distanza?
- Il teorema fondamentale è vero su $\mathbb{R}$ e $\mathbb{Q}$, falso su $\mathbb{C}$ e $\mathbb{F}_2$, e quasi vero sugli altri campi. Che cosa dice ciascuna di queste anomalie sul campo?
- Progetto: disegna le immagini di un esagono regolare mediante trasformazioni affini casuali. Quali proprietà dell'esagono sopravvivono?
