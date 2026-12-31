---
title: Esercizi
source: content/G17-geometric-group-theory/01-cayley-graphs/exercises.md
source_hash: "07118b11"
translator: agent
reviewed_by: ""
---

::: exercise exr:wmet-two-five {level=1}
Elenca gli elementi della palla di raggio $2$ centrata in $0$ in $\mathbb{Z}$ con generatori $2$ e $5$. Il numero $1$ ne fa parte?
:::

::: exercise exr:wmet-plane-sphere {level=1}
Dimostra che $\mathbb{Z}^2$ ha $4n$ elementi di lunghezza $n \ge 1$ rispetto ai generatori $(1, 0)$ e $(0, 1)$. Quanti sono se aggiungi il generatore $(1, 1)$? Disegna la palla di raggio $2$ in tutti e due i casi.
:::

::: exercise exr:wmet-six {level=1}
Disegna il grafo di Cayley semplice di $\mathbb{Z}/2 \times \mathbb{Z}/3$ rispetto ai generatori $(1, 0), (0, 1)$ e rispetto all'unico generatore $(1, 1)$.
:::

::: exercise exr:wmet-loop-eight {level=1}
Trova una parola ridotta di lunghezza $8$ in $x$ e $y$ che sia uguale a $1$ in $\mathbb{Z}^2$ e abbia area $4$ in $\langle x, y \mid [x, y] \rangle$.
:::

::: exercise exr:wmet-triangle-tree {level=2}
Sia $G = \mathbb{Z}/2 * \mathbb{Z}/3$, con generatori $c$ di ordine $2$ e $u$ di ordine $3$. Dimostra che il grafo di Cayley semplice per $S = \{ c, u \}$ è fatto di triangoli disgiunti, uno per ogni classe laterale $g\langle u \rangle$, uniti da lati singoli. Dimostra che diventa un albero se contrai ogni triangolo in un punto.
:::

::: exercise exr:wmet-more-isometries {level=2}
Trova un'isometria di $\mathbb{Z}$ con la metrica delle parole di $\{ 1 \}$ che fissa $0$ e non è l'identità. Deduci che non ogni isometria della metrica delle parole è una moltiplicazione a sinistra. Quali sono tutte le isometrie di $\mathbb{Z}$?
:::

::: exercise exr:wmet-heisenberg-plane {level=2}
In $H(\mathbb{Z})$ dimostra che $\langle x \rangle$ è non distorto e che $\langle x, z \rangle \cong \mathbb{Z}^2$ è distorto.
:::

::: exercise exr:wmet-rationals {level=2}
Dimostra che il gruppo $\mathbb{Q}$ con l'addizione non è residualmente finito, ma che è hopfiano. Perché questo non contraddice il @thm:wmet-malcev?
:::

::: exercise exr:wmet-finite-dehn {level=3}
Sia $G$ un gruppo finito. Dimostra che la funzione di Dehn di ogni presentazione finita di $G$ soddisfa $\delta(n) \le Cn$ per una costante $C$ e per ogni $n$.
:::

::: exercise exr:wmet-extension {level=3}
Sia $N$ un sottogruppo normale di $G$ tale che $N$ e $G/N$ siano finitamente presentati. Dimostra che $G$ è finitamente presentato. Deduci con il @thm:wmet-finite-index e il @lem:wmet-finitely-many: se un sottogruppo di indice finito in $G$ è finitamente presentato, allora anche $G$ lo è.
:::

::: exercise exr:wmet-simple-group {level=3}
Dimostra che un gruppo semplice finitamente presentato ha problema della parola risolubile.
:::

::: exercise exr:wmet-automorphisms {level=4 source=baumslag1963}
Sia $G$ finitamente generato e residualmente finito. Dimostra che il suo gruppo $\operatorname{Aut}(G)$ di automorfismi è residualmente finito.
:::

::: exercise exr:wmet-heisenberg-spheres {level=2 compute=true}
Calcola il numero di elementi di lunghezza $0, 1, \dots, 9$ in $H(\mathbb{Z})$ rispetto ai generatori $x, y$ e rispetto ai generatori $x, y, z$. Confronta i due elenchi.
:::

::: exercise exr:wmet-lean-heisenberg {level=2 lean=true}
Scrivi in Lean le matrici $X$ e $Y$ della @sec:wmet-dehn e dimostra che $X^nY^m = Z^{nm}Y^mX^n$ per tutti i numeri naturali $n$ e $m$. Concludi che $X^nY^mX^{-n}Y^{-m} = Z^{nm}$.
:::

## Approfondimenti

1. Un amico dice: «Il grafo di Cayley è solo un disegno della tabella di moltiplicazione.» Quali fatti di questo capitolo puoi vedere nel grafo, ma a fatica nella tabella?
2. La pianta di una città con le distanze lungo le strade è uno spazio metrico che fa pensare alla metrica delle parole. Quale ruolo svolgono i generatori? Che cosa si perde se alcune strade sono a senso unico?
3. Per dimostrare che una parola è uguale a $1$ si può dare un certificato, cioè un elenco di relatori. Per dimostrare che non è uguale a $1$ si può dare un quoziente finito. Quale dei due è più facile da controllare per un'altra persona?
