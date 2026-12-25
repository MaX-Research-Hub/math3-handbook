---
title: Esercizi
source: content/A1-linear-algebra/06-linear-maps/exercises.md
source_hash: "ad7fb3b0"
translator: agent
reviewed_by: ""
---

::: exercise exr:which-linear {level=1}
Quali di queste applicazioni sono lineari? Per ciascuna applicazione che non è lineare, trova vettori che violano una delle due regole.

1. $T(x, y) = (x + y,\ xy)$ su $\mathbb{R}^2$
2. $T(x, y, z) = (2x - z,\ 0)$ da $\mathbb{R}^3$ a $\mathbb{R}^2$
3. $p \mapsto p(0) + p(1)$ da $\mathcal{P}_2$ a $\mathbb{R}$
4. $p \mapsto p^2$ da $\mathcal{P}_1$ a $\mathcal{P}_2$
5. $A \mapsto BA$ su $\mathbb{R}^{2 \times 2}$, per una matrice fissa $B$
6. $A \mapsto A^{\mathsf T}A$ su $\mathbb{R}^{2 \times 2}$
:::

::: exercise exr:standard-matrices {level=1}
Trova la matrice standard di ciascuna applicazione lineare.

1. La rotazione del piano di angolo $\theta$ in senso antiorario.
2. La proiezione del piano sulla retta $y = x$, che manda $\mathbf{v}$ nel punto più vicino della retta.
3. L'applicazione $(x, y, z) \mapsto (x - y,\ 2z)$ da $\mathbb{R}^3$ a $\mathbb{R}^2$.
4. L'applicazione $(x, y, z) \mapsto (z, x, y)$ da $\mathbb{R}^3$ a sé stessa. Qual è il suo cubo?
:::

::: exercise exr:matrix-in-bases {level=1}
Sia $T \colon \mathcal{P}_2 \to \mathbb{R}^2$ che manda $p$ in $(p(0), p(1))$.

1. Trova la matrice di $T$ nella base $1, x, x^2$ di $\mathcal{P}_2$ e nella base canonica di $\mathbb{R}^2$.
2. Trova la sua matrice nella base $1, x, x(x - 1)$ di $\mathcal{P}_2$ e nella base canonica di $\mathbb{R}^2$.
3. Leggi il nucleo di $T$ dalla seconda matrice, e verifica il teorema del rango.
:::

::: exercise exr:kernels-images {level=2}
Trova il nucleo e l'immagine di ciascuna applicazione, e le loro dimensioni. Verifica il teorema del rango in ogni caso.

1. $D^2$, la derivata seconda, su $\mathcal{P}_4$.
2. La traccia su $\mathbb{R}^{3 \times 3}$.
3. $A \mapsto A - A^{\mathsf T}$ su $\mathbb{R}^{n \times n}$.
4. $X \mapsto MX$ su $\mathbb{R}^{2 \times 2}$, con $M = \begin{bmatrix} 1 & 2 \\ 2 & 4 \end{bmatrix}$.
:::

::: exercise exr:shift-polynomial {level=2}
Sia $S \colon \mathcal{P}_2 \to \mathcal{P}_2$ che manda $p(x)$ in $p(x + 1)$.

1. Dimostra che $S$ è lineare, e trova la sua matrice nella base $1, x, x^2$.
2. Dimostra che $S$ è invertibile, e trova la matrice di $S^{-1}$.
3. Trova la matrice della derivata $D$ nella base $1,\ x + 1,\ (x + 1)^2$. Confrontala con la matrice nella base $1, x, x^2$, e spiega il risultato con $DS = SD$.
:::

::: exercise exr:x-derivative {level=2}
Sia $T \colon \mathcal{P}_3 \to \mathcal{P}_3$ che manda $p$ in $xp'$.

1. Trova la matrice di $T$ nella base $1, x, x^2, x^3$.
2. Trova il nucleo e l'immagine di $T$.
3. Per quali numeri $c$ l'applicazione $T - cI$ è un isomorfismo?
:::

::: exercise exr:projection-change {level=2}
Sia $T$ la proiezione del piano sulla retta $y = 2x$.

1. Trova la matrice di $T$ nella base $(1, 2)$, $(-2, 1)$.
2. Usa il @thm:change-of-basis per trovare la sua matrice standard $A$.
3. Verifica che $A^2 = A$, e spiega questo con il disegno.
:::

::: exercise exr:sequence-shifts {level=2}
Siano $L$ e $R$ gli spostamenti a sinistra e a destra sullo spazio di tutte le successioni dell'@ex:linear-map-examples.

1. Dimostra che $LR = I$ ma $RL \neq I$.
2. Trova il nucleo e l'immagine di $L$, di $R$ e di $RL$.
3. Spiega perché non esistono operatori $S$ e $T$ su uno spazio di dimensione finita tali che $ST = I$ e $TS \neq I$.
:::

::: exercise exr:isomorphism-basis {level=2}
Sia $T \colon V \to W$ un isomorfismo, e siano $\mathbf{v}_1, \dots, \mathbf{v}_k$ vettori di $V$. Dimostra:

1. se i $\mathbf{v}_i$ sono linearmente indipendenti, allora anche i $T\mathbf{v}_i$ lo sono;
2. se i $\mathbf{v}_i$ generano $V$, allora i $T\mathbf{v}_i$ generano $W$;
3. per ogni sottospazio $U$ di $V$ di dimensione finita, l'insieme $T(U)$ dei vettori $T\mathbf{u}$ è un sottospazio di $W$ con $\dim T(U) = \dim U$.
:::

::: exercise exr:affine-moves {level=2}
Usa matrici $3 \times 3$ in coordinate omogenee.

1. Trova la matrice della riflessione rispetto alla retta $y = 1$.
2. Trova la matrice della rotazione di $90^\circ$ in senso antiorario attorno al punto $(1, 2)$.
3. Dimostra che una rotazione di $\theta$ attorno a un punto, seguita dalla rotazione di $-\theta$ attorno a un altro punto, è una traslazione.
:::

::: exercise exr:rank-nullity-second-proof {level=3}
Ecco una seconda dimostrazione del @thm:rank-nullity-maps. Sia $\mathbf{w}_1, \dots, \mathbf{w}_r$ una base di $\operatorname{im} T$, scegli gli $\mathbf{u}_i$ con $T\mathbf{u}_i = \mathbf{w}_i$, e sia $\mathbf{k}_1, \dots, \mathbf{k}_q$ una base di $\ker T$. Dimostra che $\mathbf{u}_1, \dots, \mathbf{u}_r, \mathbf{k}_1, \dots, \mathbf{k}_q$ è una base di $V$. Perché questa dimostrazione ha bisogno di sapere in anticipo che $\operatorname{im} T$ ha dimensione finita?
:::

::: exercise exr:kernel-equals-image {level=3}
1. Dimostra che nessuna applicazione lineare $T \colon \mathbb{R}^3 \to \mathbb{R}^3$ ha $\ker T = \operatorname{im} T$.
2. Trova un'applicazione lineare $T \colon \mathbb{R}^4 \to \mathbb{R}^4$ con $\ker T = \operatorname{im} T$.
3. Dimostra che $\ker T = \operatorname{im} T$ implica $T^2 = 0$, e che $T^2 = 0$ implica $\operatorname{im} T \subseteq \ker T$.
:::

::: exercise exr:product-rank {level=3 lean=true}
Siano $T \colon V \to W$ e $S \colon W \to U$ lineari, con $V$ di dimensione finita.

1. Dimostra che $\operatorname{rank}(ST) \le \operatorname{rank} S$ e $\operatorname{rank}(ST) \le \operatorname{rank} T$.
2. Deduci che $\operatorname{rank}(AB) \le \min(\operatorname{rank} A, \operatorname{rank} B)$ per le matrici.
3. Trova matrici $2 \times 2$ $A$ e $B$ di rango 1 con $AB = 0$.
:::

::: exercise exr:st-and-ts {level=3 lean=true}
Siano $T \colon V \to W$ e $S \colon W \to V$ lineari. Supponiamo che $ST\mathbf{v} = \lambda\mathbf{v}$ per un numero $\lambda \neq 0$ e un vettore $\mathbf{v} \neq \mathbf{0}$.

1. Dimostra che $T\mathbf{v} \neq \mathbf{0}$ e $TS(T\mathbf{v}) = \lambda\,T\mathbf{v}$.
2. Mostra con un esempio con $V = \mathbb{R}^2$ e $W = \mathbb{R}$ che l'enunciato non vale per $\lambda = 0$.

Il Capitolo 8 chiama autovalore un $\lambda$ di questo tipo. L'esercizio mostra che $ST$ e $TS$ hanno gli stessi autovalori non nulli.
:::

::: exercise exr:space-of-maps {level=3}
Siano $V$ e $W$ spazi con basi $\mathcal{B}$ di $n$ vettori e $\mathcal{C}$ di $m$ vettori.

1. Mostra che $T \mapsto [T]_{\mathcal{C}\mathcal{B}}$ è un isomorfismo da $\mathcal{L}(V, W)$ a $\mathbb{R}^{m \times n}$.
2. Deduci che $\dim \mathcal{L}(V, W) = mn$.
3. Descrivi le applicazioni lineari che corrispondono alle matrici con un elemento uguale a 1 e tutti gli altri elementi uguali a 0.
:::

::: exercise exr:rank-normal-form {level=3}
Sia $T \colon V \to W$ lineare di rango $r$, con $\dim V = n$ e $\dim W = m$.

1. Trova basi $\mathcal{B}$ di $V$ e $\mathcal{C}$ di $W$ in cui $[T]_{\mathcal{C}\mathcal{B}}$ ha gli elementi $1$ nelle posizioni $(1, 1), \dots, (r, r)$ e $0$ altrove. Usa la dimostrazione del @thm:rank-nullity-maps.
2. Deduci che due matrici $m \times n$ $A$ e $B$ hanno lo stesso rango esattamente quando $B = Q^{-1}AP$ per matrici invertibili $P$ e $Q$.
:::

::: exercise exr:hermite-interpolation {level=3}
Sia $H \colon \mathcal{P}_3 \to \mathbb{R}^4$ che manda $p$ in $(p(0), p'(0), p(1), p'(1))$.

1. Dimostra che $H$ è un isomorfismo. Basta mostrare che il suo nucleo è $\{\mathbf{0}\}$.
2. Trova il polinomio $p$ tale che $Hp = (1, 0, 0, 0)$.
3. Spiega che cosa significa il risultato per una curva che deve passare per due punti con pendenze date, come nel disegno dei caratteri tipografici e delle carrozzerie delle automobili.
:::

::: exercise exr:sylvester-rank {level=4 lean=true source=hornjohnson2013}
Sia $A$ una matrice $m \times n$ e $B$ una matrice $n \times p$. Dimostra la [disuguaglianza di Sylvester sul rango]{.idx}
$$ \operatorname{rank} A + \operatorname{rank} B - n \le \operatorname{rank}(AB) . $$
Applica il @thm:rank-nullity-maps all'applicazione di $A$ sul sottospazio $C(B)$, la cui immagine è $C(AB)$. Deduci che $AB = 0$ impone $\operatorname{rank} A + \operatorname{rank} B \le n$, e trova, per ogni $r \le n$, matrici con $AB = 0$ e uguaglianza.
:::

::: exercise exr:rodrigues-rotation {level=4 compute=true source=foley1990}
Sia $\mathbf{k}$ un versore di $\mathbb{R}^3$, e sia $K$ la matrice dell'applicazione $\mathbf{v} \mapsto \mathbf{k} \times \mathbf{v}$ dell'@ex:standard-matrix.

1. Scrivi $\mathbf{v} = (\mathbf{k} \cdot \mathbf{v})\mathbf{k} + \mathbf{v}_\perp$, con $\mathbf{v}_\perp$ ortogonale a $\mathbf{k}$. Mostra che la rotazione di angolo $t$ attorno all'asse $\mathbf{k}$ manda $\mathbf{v}$ in
$$ (\cos t)\,\mathbf{v} + (\sin t)\,\mathbf{k} \times \mathbf{v} + (1 - \cos t)(\mathbf{k} \cdot \mathbf{v})\,\mathbf{k} . $$
2. Deduci la formula di Rodrigues per la sua matrice, $R = (\cos t)I + (\sin t)K + (1 - \cos t)\,\mathbf{k}\mathbf{k}^{\mathsf T}$.
3. Calcola $R$ per la rotazione di $120^\circ$ attorno all'asse passante per $(1, 1, 1)$, e mostra che essa manda $\mathbf{e}_1$ in $\mathbf{e}_2$, $\mathbf{e}_2$ in $\mathbf{e}_3$ e $\mathbf{e}_3$ in $\mathbf{e}_1$.
4. Scrivi un programma che restituisce la matrice $4 \times 4$ della rotazione di $t$ attorno alla retta passante per un punto $\mathbf{c}$ con direzione $\mathbf{k}$. Verificalo: i punti della retta non devono muoversi, e la matrice applicata tre volte con $t = 120^\circ$ deve dare l'identità.
:::

## Parliamone

- Spiega a un amico perché la derivata è un'applicazione lineare, e perché la costante di integrazione è il suo nucleo. Quali regole dell'analisi sono le due regole della linearità?
- Discuti con un compagno che cos'è una matrice: una tabella di numeri, oppure un'applicazione lineare scritta in due basi. Che cosa cambia quando si cambiano le basi, e che cosa resta?
- Spiega con un disegno perché una traslazione del piano non è lineare, e come una coordinata in più la rende lineare.
- Un piccolo progetto: scrivi un programma che disegna un cubo in prospettiva da diverse posizioni della telecamera, usando le matrici della @sec:graphics, e stampa le immagini. Trova i punti di fuga degli spigoli.
