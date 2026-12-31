---
title: Esercizi
source: content/G17-geometric-group-theory/03-growth/exercises.md
source_hash: "00085049"
translator: agent
reviewed_by: ""
---

::: exercise exr:grow-line-dihedral {level=1}
Trova $b(n)$ per $\mathbb{Z}$ con $S = \{ \pm 1 \}$ e per il prodotto libero $\mathbb{Z}/2 * \mathbb{Z}/2$ con i suoi due generatori di ordine $2$.
:::

::: exercise exr:grow-free-times-z {level=1}
Calcola $b(n)$ e il tasso per $F_2 \times \mathbb{Z}$ con i generatori $x^{\pm 1}, y^{\pm 1}, z^{\pm 1}$.
:::

::: exercise exr:grow-short-ball {level=1}
Dimostra che un gruppo finitamente generato con $b(n) \leq n$ per un $n \geq 1$ è finito.
:::

::: exercise exr:grow-harmonic-line {level=1}
Trova tutte le funzioni armoniche su $\mathbb{Z}$ per $S = \{ \pm 1 \}$ e per $S = \{ \pm 1, \pm 2 \}$. Quante di esse sono lipschitziane?
:::

::: exercise exr:grow-z3-spheres {level=2}
Dimostra che la sfera di raggio $n \geq 1$ in $\mathbb{Z}^3$ ha $4n^2 + 2$ elementi, e che $b(n) = \frac13 (2n + 1)(2n^2 + 2n + 3)$.
:::

::: exercise exr:grow-free-subgroup {level=2}
Siano $x, y \in G$ tali che due parole diverse in $x$ e $y$, senza inversi, rappresentino sempre elementi diversi. Dimostra che $G$ ha crescita esponenziale e trova una minorazione per $\omega$. Dimostra che un gruppo finitamente generato con un sottogruppo libero di rango $2$ ha crescita esponenziale.
:::

::: exercise exr:grow-bs {level=2}
Trova $2^{n+1}$ elementi diversi di lunghezza al più $2n + 2$ in $BS(1, 2)$. Usa le applicazioni della @prop:wmet-bs-normal.
:::

::: exercise exr:grow-bounded-harmonic {level=2}
Dimostra che una funzione armonica limitata $f$ su $\mathbb{Z}^2$ è costante. Sia $M$ l'estremo superiore di $f(x + s) - f(x)$ per un fissato $s \in S$. Prendi un limite di traslate di $f$ per cui questo estremo superiore sia un valore.
:::

::: exercise exr:grow-one-sequence {level=3}
Sia $G$ finitamente generato, con $b(n) \leq Cn^d$ per infiniti $n$. Dimostra che $G$ è virtualmente nilpotente. Segui la dimostrazione del @thm:grow-gromov e indica quali passi cambiano.
:::

::: exercise exr:grow-square-root {level=3}
Sia $\sigma$ la sostituzione che scambia le lettere $a, b, c, d$ di una parola con $aca, d, b, c$. Dimostra che la seconda parte di $\sigma(w)$ è $w$, e che la sua prima parte appartiene a un gruppo con $8$ elementi. Concludi che $b(n)^2 \leq 64 \, b(4n + 4)$ per $\mathfrak{G}$, e che $b(n) \geq 2^{c\sqrt n}$ per un opportuno $c > 0$ e per ogni $n$ sufficientemente grande.
:::

::: exercise exr:grow-abac {level=3}
Trova gli ordini di $abac$, $abad$ e $acad$ in $\mathfrak{G}$ a partire dalle loro due parti.
:::

::: exercise exr:grow-linear {level=4 source=wilkievandendries1984}
Sia $G$ infinito, e sia $b(n) \leq Cn$ per un $n \geq 8C^2$, dove $C \geq 1$. Dimostra senza analisi che $G$ ha un sottogruppo ciclico infinito di indice al più $4C^2$. Trova prima una parola infinita le cui parti finite siano parole più corte e con al più $k$ parti diverse di una certa lunghezza $k$.
:::

::: exercise exr:grow-harmonic-dimension {level=2 compute=true}
Sia $\mathcal{H}_n$ lo spazio delle funzioni su $B(n)$ che sono armoniche nei punti di $B(n - 1)$, a meno di costanti. Sia $E_n(f)$ la somma di $|f(xs) - f(x)|^2$ sui lati di $B(n)$, divisa per $b(n)$. Quanto grande può essere $\sum_{|x| \leq 2} (f(x) - f(1))^2$ se $E_n(f) = 1$? Trova la matrice simmetrica i cui autovalori rispondono a questa domanda, e calcolali per $\mathbb{Z}^2$ e $H(\mathbb{Z})$ con $n = 3, 5, 9$. Che cosa dicono i numeri sulle funzioni armoniche lipschitziane?
:::

::: exercise exr:grow-lean-submultiplicative {level=2 lean=true}
Dimostra in Lean: se $b \colon \mathbb{N} \to \mathbb{N}$ soddisfa $b(0) = 1$, $b(1) = 2k + 1$ e $b(m + n) \leq b(m) \, b(n)$ per ogni $m, n$, allora $b(n) \leq (2k + 1)^n$ per ogni $n$.
:::

## Approfondimenti

1. Spiega a un amico perché una palla nel gruppo di Heisenberg ha circa $n^4$ elementi, benché una matrice abbia tre parametri liberi. Quale cammino usa pochi passi per cambiare molto l'elemento nell'angolo?
2. Un piccolo progetto: scegli cinque parole in $a, b, c, d$ di lunghezza $10$. Trova a mano l'ordine di ognuna in $\mathfrak{G}$ usando le parti, e confronta il lavoro per parole con e senza la lettera $d$.
