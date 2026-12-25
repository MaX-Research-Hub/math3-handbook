---
title: Esercizi
source: content/G2-classical-geometry/09-projective-maps/exercises.md
source_hash: "2cef3a68"
translator: agent
reviewed_by: ""
---

::: exercise exr:pmap-cross-ratio-example {level=1}
Calcola il birapporto $(0, 1; \infty, 2)$ sulla retta proiettiva reale. Quale punto $D$ dà $(0, 1; \infty, D) = -1$?
:::

::: exercise exr:pmap-diagonal {level=1}
Trova i punti e le rette di $\mathbf{P}^2(\mathbb{R})$ fissati dall'applicazione $[\operatorname{diag}(1, 2, 3)]$.
:::

::: exercise exr:pmap-polar-example {level=1}
Trova la polare del punto $(2, 0)$ rispetto alla circonferenza unitaria. Trova i due punti in cui interseca la circonferenza e verifica che le tangenti in tali punti passano per $(2, 0)$.
:::

::: exercise exr:pmap-six-values-example {level=2}
Per quali valori $\lambda \ne 0, 1$ in $\mathbb{C}$ i sei valori del @thm:pmap-six-values non sono tutti distinti? Quali di questi valori sono reali?
:::

::: exercise exr:pmap-fourth-harmonic {level=2}
Siano $A$, $B$, $C$ punti distinti di una retta $\ell$ in $\mathbf{P}^2(F)$, con $\operatorname{char} F \ne 2$. Scegli un punto $P$ fuori da $\ell$ e un punto $R$ sulla retta $PC$ diverso da $P$ e $C$. Siano $Q = PA \cap RB$, $S = PB \cap RA$ e $D = QS \cap \ell$. Dimostra che $(A, B; C, D) = -1$. Concludi che $D$ non dipende dalla scelta di $R$ e $P$.
:::

::: exercise exr:pmap-three-fixed {level=2}
Sia $A$ una matrice invertibile $2 \times 2$ tale che $[A]$ fissi tre punti distinti di $\mathbf{P}^1(F)$. Dimostra, mediante autovettori, che $A$ è un multiplo di $I$. Poi trova tutte le trasformazioni proiettive della retta reale che fissano $0$ e $\infty$, e tutte quelle che fissano $\infty$ e nessun altro punto.
:::

::: exercise exr:pmap-affine-types {level=2}
Trova una trasformazione proiettiva che mandi la circonferenza $x^2 + y^2 = z^2$ sulla conica $x^2 - y^2 = z^2$, e una che la mandi su $xz = y^2$. Nella carta $z = 1$ le immagini sono un'iperbole e una parabola. In ogni caso, quale retta va nella retta all'infinito, e in quanti punti interseca la circonferenza?
:::

::: exercise exr:pmap-pappus {level=2}
Siano $A$, $C$, $E$ punti della retta $x = 0$ e $B$, $D$, $F$ punti della retta $z = 0$ in $\mathbf{P}^2(\mathbb{R})$, tutti diversi da $[0 : 1 : 0]$. Trova punti $A_\varepsilon, \dots, F_\varepsilon$ della conica $xz = \varepsilon y^2$ che tendono a $A, \dots, F$ al variare di $\varepsilon \to 0$. Usa il @thm:pmap-pascal e il prodotto vettoriale per ottenere il @thm:rpp-pappus per questi punti, quando i sei punti e le rette dell'esagono sono distinti.
:::

::: exercise exr:pmap-conjugation {level=2}
Dimostra che la collineazione $[x : y : z] \mapsto [\bar{x} : \bar{y} : \bar{z}]$ di $\mathbf{P}^2(\mathbb{C})$ non è una trasformazione proiettiva. Usa il riferimento standard.
:::

::: exercise exr:pmap-pgl-count {level=3}
Conta i riferimenti ordinati di $\mathbf{P}^2(\mathbb{F}_q)$: scegli i quattro punti uno alla volta. Poi conta $\mathrm{GL}_3(\mathbb{F}_q)$ scegliendo le colonne una alla volta, e dividi per il nucleo della @prop:pmap-pgl-kernel. Verifica che entrambi i conteggi diano $q^3(q^3 - 1)(q^2 - 1)$.
:::

::: exercise exr:pmap-perspectivity-fixed {level=3}
Siano $\ell \ne m$ rette di $\mathbf{P}^2(F)$ che si intersecano in $X_0$, e sia $\varphi \colon \ell \to m$ una trasformazione proiettiva con $\varphi(X_0) = X_0$. Dimostra che $\varphi$ è una prospettività.
:::

::: exercise exr:pmap-five-points {level=3}
Sia $\operatorname{char} F \ne 2$. Dimostra che cinque punti di $\mathbf{P}^2(F)$, a tre a tre non allineati, appartengono a una sola conica proiettiva. Usa il @thm:pmap-steiner con due dei punti come $P$ e $Q$, e il duale dell'@exr:pmap-perspectivity-fixed.
:::

::: exercise exr:pmap-polar-ruler {level=3}
Sia $P$ un punto fuori da una conica $C$. Traccia due rette per $P$ che intersecano $C$ in $A$, $B$ e in $C'$, $D'$. Dimostra che i punti $AC' \cap BD'$ e $AD' \cap BC'$ appartengono alla polare di $P$. Prima mostra che la polare interseca la retta $AB$ nel coniugato armonico di $P$ rispetto ad $A$ e $B$. Questo dà la polare con la riga e senza compasso.
:::

::: exercise exr:pmap-rectify {level=3 compute=true}
Una fotografia mostra un foglio rettangolare con vertici $(0, 0)$, $(2, 0)$, $(2, 1)$, $(0, 1)$. Nella fotografia i vertici sono in $(0, 0)$, $(4, 0)$, $(3, 2)$, $(1, 2)$. Usa l'@alg:pmap-four-points su $\mathbb{R}$ per trovare la trasformazione proiettiva $H$ dal foglio alla fotografia, e la sua inversa. Dove si trova nella fotografia il centro del foglio? Verifica che è l'intersezione delle diagonali. Trova l'immagine della retta all'infinito, l'orizzonte della fotografia.
:::

::: exercise exr:pmap-pascal-hexagram {level=4 source=pascal1640}
Sei punti distinti di una conica, presi in tutti gli ordini, danno $6!$ esagoni. Due ordini danno lo stesso esagono quando differiscono per una rotazione o per un'inversione. Mostra che gli esagoni sono $60$, e quindi le rette di Pascal sono $60$. Prendi sei punti di un'ellisse reale e calcola le $60$ rette con un programma. Trova i punti che appartengono a tre o più di queste rette, e conta quanti sono.
:::

::: exercise exr:pmap-von-staudt {level=4 source=staudt1847}
Von Staudt definì una proiettività della retta reale come una biiezione che manda quaterne armoniche in quaterne armoniche. Sia $f$ una biiezione di questo tipo di $\mathbf{P}^1(\mathbb{R})$ con $f(\infty) = \infty$, $f(0) = 0$ e $f(1) = 1$. Usa l'@ex:pmap-midpoint per mostrare che $f$ manda punti medi in punti medi, e deduci $f(x + y) = f(x) + f(y)$. Usa la quaterna armonica $(x, -x; 1, x^2)$ per $x > 0$ per mostrare $f(x^2) = f(x)^2$. Concludi che $f$ conserva l'ordine di $\mathbb{R}$, e quindi $f$ è l'identità.
:::

::: exercise exr:pmap-poncelet-reciprocal {level=4 source=poncelet1822}
Poncelet trasformò i teoremi sulla circonferenza in teoremi sulle coniche mediante le polari di una circonferenza fissa. Prendi la circonferenza unitaria come circonferenza fissa, e sia $K$ la circonferenza $(x - c)^2 + y^2 = r^2$ con $r > 0$. Dimostra che le polari dei punti di $K$ sono le tangenti di una conica. Dimostra che questa conica è un'ellisse, una parabola o un'iperbole nella carta $z = 1$ rispettivamente quando $|c| < r$, $|c| = r$ oppure $|c| > r$.
:::

## Parliamone

- Una trasformazione proiettiva può mandare una circonferenza su un'iperbole. Di quali proprietà di una figura in una fotografia puoi fidarti, e quali no?
- Il teorema di Pascal ha una dimostrazione di poche righe con le coordinate, e Pascal le coordinate non le aveva. Che cosa ti dice una dimostrazione con le coordinate, e che cosa nasconde?
