---
title: Esercizi
source: content/G2-classical-geometry/02-plane-isometries/exercises.md
source_hash: "876c483b"
translator: agent
reviewed_by: ""
---

::: exercise exr:ipl-reflection-matrix {level=1}
Scrivi la riflessione rispetto alla retta $y = 2x + 1$ come formula $(x, y) \mapsto (\ldots, \ldots)$. Verifica che fissi $(0, 1)$ e $(1, 3)$.
:::

::: exercise exr:ipl-two-meeting {level=1}
Sia $\ell$ l'asse $x$ e $m$ la retta $y = x$. Trova $\sigma_m \sigma_\ell$ e $\sigma_\ell \sigma_m$ come formule e di' che cosa sono.
:::

::: exercise exr:ipl-type {level=1}
Determina il tipo di ciascuna isometria. Per una rotazione indica il centro, per una riflessione o una glissoriflessione indica la retta.

1. $(x, y) \mapsto (y, x)$.
2. $(x, y) \mapsto (-x + 4, -y + 2)$.
3. $(x, y) \mapsto (y + 2, x)$.
4. $(x, y) \mapsto (x + 1, y - 3)$.
:::

::: exercise exr:ipl-glide-three {level=2}
Scrivi la glissoriflessione $(x, y) \mapsto (x + 2, -y)$ come prodotto di tre riflessioni. Dimostra che non è un prodotto di un minor numero di riflessioni. Puoi scegliere tre specchi in modo che nessuno sia l'asse $x$?
:::

::: exercise exr:ipl-conj-translation {level=2}
Dimostra che le rotazioni attorno a $O$ non formano un sottogruppo normale di $E(2)$. Trova il coniugato di $\rho_{O, \theta}$ per $\tau_{\mathbf{v}}$.
:::

::: exercise exr:ipl-rotation-centre {level=2}
Determina il tipo di $\rho_{(1, 0), \pi/2}\, \rho_{(0, 0), \pi/2}$ con un calcolo a matrici. Poi verifica il risultato con la @prop:ipl-rotation-product.
:::

::: exercise exr:ipl-similarity-fixed {level=2}
Trova il rapporto, l'angolo e il centro della rotomotetia $z \mapsto (1 + i)z + 2$. Scrivila come $\delta_{c, k} \rho_{c, \theta}$.
:::

::: exercise exr:ipl-segment-isometries {level=2}
Sia $s$ il segmento da $(-1, 0)$ a $(1, 0)$. Trova tutte le isometrie $f$ tali che $f(s) = s$ e dimostra che formano un gruppo con quattro elementi.
:::

::: exercise exr:ipl-two-fixed {level=2}
Sia $f$ un'isometria che fissa due punti distinti $P$ e $Q$. Dimostra che $f$ è l'identità o la riflessione rispetto alla retta $PQ$.
:::

::: exercise exr:ipl-three-concurrent {level=3}
Siano $\ell$, $m$ e $n$ tre rette per un punto $P$. Dimostra che $\sigma_n \sigma_m \sigma_\ell$ è la riflessione rispetto a una retta per $P$. Dimostra lo stesso per tre rette parallele, con una retta parallela a loro.
:::

::: exercise exr:ipl-chasles-synthetic {level=3}
Siano $\ell$, $m$ e $n$ tre rette che non passano tutte per uno stesso punto e non sono tutte parallele. Dimostra, senza coordinate, che $\sigma_n \sigma_m \sigma_\ell$ è una glissoriflessione. Usa la libertà nella scelta delle coppie di rette nella @prop:ipl-two-reflections.
:::

::: exercise exr:ipl-dihedral-mirrors {level=3}
Siano $\ell$ e $m$ due rette per $O$ che formano un angolo $\pi/k$, con $k \ge 2$. Dimostra che $\sigma_\ell$ e $\sigma_m$ generano un gruppo con $2k$ elementi e che questo gruppo è il gruppo diedrale $D_k$ del @thm:ipl-leonardo.
:::

::: exercise exr:ipl-finite-order {level=3}
Un'isometria $f$ ha ordine finito quando $f^n = \mathrm{id}$ per un certo $n \ge 1$. Dimostra che un'isometria di ordine finito è l'identità, una riflessione o una rotazione di un multiplo razionale di $2\pi$.
:::

::: exercise exr:ipl-decompose-random {level=3 compute=true}
Aggiungi un test a `examples/G2/isom` che verifichi che l'@alg:ipl-decompose restituisce $0$ riflessioni per l'identità, $1$ per una riflessione, $2$ per una traslazione o una rotazione e $3$ per una glissoriflessione. Esegui il test su $1000$ prodotti casuali di riflessioni e conta quante volte appare ciascun tipo per prodotti di $1$, $2$ e $3$ riflessioni.
:::

::: exercise exr:ipl-chasles-motion {level=4 source=chasles1830}
Chasles enunciò il suo teorema nello spazio. Sia $f(x) = Ax + b$ un'isometria di $\mathbb{R}^3$ con $\det A = 1$. Dimostra che $f$ è una traslazione o un moto elicoidale: una rotazione attorno a una retta, seguita da una traslazione lungo la stessa retta.
:::

::: exercise exr:ipl-bounded-orbit {level=4 source=weyl1952}
Weyl spiega che ogni simmetria di una figura limitata, come una rosetta, fissa il suo centro. Sia $G$ un gruppo di isometrie del piano, finito o infinito, tale che l'orbita $\{ g(P) : g \in G \}$ di un punto $P$ sia limitata. Dimostra che tutti gli elementi di $G$ fissano un punto. Usa il disco chiuso più piccolo che contiene l'orbita e dimostra che è unico.
:::

::: exercise exr:ipl-napoleon {level=4 source=coxeter1967}
Sui lati di un triangolo $ABC$ costruisci tre triangoli equilateri verso l'esterno. Dimostra che i loro centri sono i vertici di un triangolo equilatero. Usa il prodotto delle tre rotazioni di $2\pi/3$ attorno ai centri.
:::

## Parliamone

- Euclide sovrapponeva un triangolo a un altro per dimostrare il criterio LAL, e Hilbert fece della congruenza un assioma. Dopo questo capitolo, quale dei due metodi preferisci e perché?
- Una carta da parati ripete un motivo in due direzioni, un fregio lo ripete in una sola. Quali dei cinque tipi di isometria possono essere simmetrie di un fregio?
- Progetto: scatta una fotografia di un edificio o di una pianta con un gruppo finito di simmetrie e determina il gruppo con il @thm:ipl-leonardo.
