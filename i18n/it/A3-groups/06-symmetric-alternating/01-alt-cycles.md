---
title: Cicli
source: content/A3-groups/06-symmetric-alternating/01-alt-cycles.md
source_hash: "8fb06d69"
translator: agent
reviewed_by: ""
---

Nel Capitolo 1 abbiamo scritto le permutazioni come prodotti di cicli mediante una passeggiata: si parte da un punto, si seguono le frecce finché la passeggiata non ritorna, e si riparte da un punto non ancora usato. Questa sezione rende precisa la passeggiata con le orbite del Capitolo 4 e dimostra che il risultato è unico. I cicli sono la forma di una permutazione, e il resto del capitolo legge da essi le proprietà di una permutazione.

## Cicli

::: definition def:alt-cycle (Ciclo)
Sia $X$ un insieme finito e siano $a_1, \dots, a_k$, con $k \geq 2$, punti distinti di $X$. Il **ciclo** $(a_1\ a_2\ \dots\ a_k)$ è la permutazione di $X$ che manda $a_i$ in $a_{i+1}$ per $i < k$, manda $a_k$ in $a_1$ e fissa tutti gli altri punti. La sua lunghezza è $k$ e un ciclo di lunghezza $k$ è un [$k$-ciclo]{.idx}. L'insieme $\{a_1, \dots, a_k\}$ è il [supporto]{.idx} del ciclo. Due cicli sono [disgiunti]{.idx} quando i loro supporti sono disgiunti.
:::

Lo stesso ciclo ha $k$ nomi, uno per ogni punto di partenza: $(1\ 5\ 9\ 4) = (5\ 9\ 4\ 1) = (9\ 4\ 1\ 5) = (4\ 1\ 5\ 9)$. Il supporto di un ciclo è l'insieme dei punti che esso sposta. Un $k$-ciclo ha ordine $k$ e il suo inverso percorre il ciclo in verso opposto: $(a_1\ a_2\ \dots\ a_k)^{-1} = (a_k\ \dots\ a_2\ a_1)$. I cicli disgiunti commutano, come abbiamo visto nella @sec:grp-order.

Prendiamo la permutazione $\sigma$ di $\{1, \dots, 9\}$ con riga inferiore $5\ 7\ 2\ 1\ 9\ 8\ 3\ 6\ 4$ in notazione a due righe. Il pannello sinistro della @fig:alt-cycle-arrows disegna una freccia da ogni punto alla sua immagine. Le frecce si chiudono in tre anelli, nel pannello destro:
$$ \sigma = (1\ 5\ 9\ 4)(2\ 7\ 3)(6\ 8) . $$

::: figure fig:alt-cycle-arrows {fig=a3-alt-cycle-arrows width=0.95}
La permutazione $\sigma$ di nove punti con riga inferiore $5\ 7\ 2\ 1\ 9\ 8\ 3\ 6\ 4$. A sinistra: una freccia da ogni punto alla sua immagine. A destra: le stesse frecce ordinate nei cicli $(1\ 5\ 9\ 4)$, $(2\ 7\ 3)$ e $(6\ 8)$. L'ordine di $\sigma$ è $\operatorname{lcm}(4, 3, 2) = 12$.
:::

## I cicli sono le orbite

Il gruppo ciclico $\langle \sigma \rangle$ agisce su $X$ e le sue orbite sono gli anelli del disegno. L'orbita di un punto $a$ è $\{a, \sigma(a), \sigma^2(a), \dots\}$, l'insieme dei punti che la passeggiata da $a$ visita. Per la @prop:act-orbits-partition le orbite formano una partizione di $X$. Questo è il motivo per cui la passeggiata non incontra mai un anello già disegnato.

::: theorem thm:alt-cycle-decomposition (Scomposizione in cicli)
Sia $X$ un insieme finito. Ogni permutazione $\sigma \neq e$ di $X$ è un prodotto di cicli disgiunti. I cicli sono le permutazioni che coincidono con $\sigma$ su un'orbita di $\langle \sigma \rangle$ con almeno due punti e fissano tutti gli altri punti. Quindi il prodotto è unico a meno dell'ordine dei fattori.
:::

::: proof
Sia $O$ un'orbita di $\langle \sigma \rangle$, sia $a \in O$ e sia $k$ il più piccolo $j \geq 1$ tale che $\sigma^j(a) = a$. Esiste, perché $\sigma$ ha ordine finito (@prop:grp-finite-order). I punti $a, \sigma(a), \dots, \sigma^{k-1}(a)$ sono distinti: se $\sigma^i(a) = \sigma^j(a)$ con $0 \leq i < j < k$, allora $\sigma^{j - i}(a) = a$ con $0 < j - i < k$. Ogni potenza $\sigma^m(a)$ è uno di essi, perché $\sigma^m(a) = \sigma^r(a)$, essendo $r$ il resto della divisione di $m$ per $k$. Quindi $O = \{a, \sigma(a), \dots, \sigma^{k-1}(a)\}$ ha $k$ punti e su $O$ la permutazione $\sigma$ coincide con il ciclo
$$ c_O = (a\ \ \sigma(a)\ \ \sigma^2(a)\ \dots\ \sigma^{k-1}(a)) $$
quando $k \geq 2$.

Siano $O_1, \dots, O_r$ le orbite con almeno due punti. I cicli $c_{O_1}, \dots, c_{O_r}$ sono disgiunti, quindi commutano. Il loro prodotto manda un punto $x$ di $O_i$ in $c_{O_i}(x) = \sigma(x)$, perché gli altri cicli fissano $x$ e $c_{O_i}(x)$. Inoltre fissa ogni punto che non appartiene a nessun $O_i$, e così pure $\sigma$. Quindi $\sigma = c_{O_1} \cdots c_{O_r}$.

Per l'unicità, sia $\sigma = d_1 \cdots d_s$ con cicli disgiunti $d_j$. Sul supporto $D_j$ di $d_j$ gli altri cicli agiscono come l'identità, quindi $\sigma$ coincide con $d_j$ su $D_j$. Quindi $D_j$ è chiuso rispetto a $\sigma$ ed è un anello di $d_j$, quindi un'orbita di $\langle \sigma \rangle$, e $d_j = c_{D_j}$. Ogni punto spostato da $\sigma$ appartiene a qualche $D_j$, quindi ogni orbita con due o più punti è un qualche $D_j$. Perciò i $d_j$ sono i $c_{O_i}$ in un certo ordine.
:::

Il teorema è la scomposizione promessa nel Capitolo 1. Le orbite di dimensione 1 sono i punti fissi di $\sigma$. Le escludiamo dal prodotto, ma le contiamo quando descriviamo la forma di $\sigma$ nella @sec:alt-conjugacy. Il programma del Capitolo 1, `Cycles` nel pacchetto `perm`, è la passeggiata della dimostrazione. Con la scomposizione, la @prop:grp-permutation-order dà l'ordine: la $\sigma$ qui sopra ha ordine $\operatorname{lcm}(4, 3, 2) = 12$.

## Potenze di un ciclo

Una potenza di un ciclo può non essere un ciclo. Sia $c = (1\ 2\ 3\ 4\ 5\ 6)$. Allora $c^2$ manda ogni punto di due passi lungo l'anello, e
$$ c^2 = (1\ 3\ 5)(2\ 4\ 6), \qquad c^3 = (1\ 4)(2\ 5)(3\ 6), \qquad c^4 = (1\ 5\ 3)(2\ 6\ 4) . $$
Il quadrato di un 6-ciclo si spezza in due 3-cicli e il cubo in tre trasposizioni. In generale, se $c$ è un $k$-ciclo e $d = \gcd(k, m)$, allora $c^m$ è un prodotto di $d$ cicli disgiunti di lunghezza $k/d$ (@exr:alt-cycle-powers).

::: example ex:alt-cycles (Scomposizioni in cicli)
1. In $S_6$, sia $\sigma$ la permutazione con riga inferiore $3\ 6\ 1\ 5\ 4\ 2$. La passeggiata da 1 dà $1 \mapsto 3 \mapsto 1$, poi $2 \mapsto 6 \mapsto 2$, poi $4 \mapsto 5 \mapsto 4$. Quindi $\sigma = (1\ 3)(2\ 6)(4\ 5)$, di ordine 2.
2. Il prodotto $(1\ 2\ 3)(3\ 4\ 5)$ non è un prodotto di cicli disgiunti così com'è scritto. Segui ogni punto da destra verso sinistra: $1 \mapsto 2$, $2 \mapsto 3$, $3 \mapsto 4$, $4 \mapsto 5$, e $5 \mapsto 3 \mapsto 1$. Quindi è il 5-ciclo $(1\ 2\ 3\ 4\ 5)$, di ordine 5.
3. La permutazione $(1\ 2)(3\ 4\ 5)$ ha ordine 6. Il suo quadrato è $(3\ 5\ 4)$ e il suo cubo è $(1\ 2)$.
:::

::: check chk:alt-cycles
1. Scrivi la permutazione di $\{1, \dots, 8\}$ con riga inferiore $4\ 8\ 6\ 1\ 3\ 5\ 7\ 2$ come prodotto di cicli disgiunti e trova il suo ordine.
2. Calcola $(1\ 3\ 5\ 7)^2$ e $(1\ 2\ 3\ 4\ 5\ 6\ 7\ 8)^6$.
3. Quante orbite ha $\langle (1\ 2)(3\ 4\ 5) \rangle$ su $\{1, \dots, 7\}$?
:::
