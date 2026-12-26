---
title: La traccia ricorda
source: content/A8-representations-of-finite-groups/03-characters-orthogonality/01-chor-opening.md
source_hash: "26bcd2c9"
translator: agent
reviewed_by: ""
---

In questo capitolo $G$ è un gruppo finito, e ogni rappresentazione è su $\mathbb{C}$ e di grado finito, salvo diversa indicazione. Cominciamo dalla domanda della @fig:chor-opening.

## Due insiemi di matrici

Metti il vertice $1$ del triangolo in $(0, 1)$, come nella @sec:rgal-opening, e siano $v_1$ e $v_2$ i vettori dal centro ai vertici $1$ e $2$. Sia $A(g)$ la matrice della simmetria $g$ nella base standard, e $B(g)$ la sua matrice nella base $v_1, v_2$. Se $P$ è la matrice con colonne $v_1$ e $v_2$, allora $B(g) = P^{-1}A(g)P$ per tutti e sei gli elementi. Quindi le due righe della @fig:chor-opening sono una rappresentazione scritta in due basi.

Le tracce lo mostrano senza $P$. Per matrici quadrate $\operatorname{tr}(XY) = \operatorname{tr}(YX)$, quindi
$$ \operatorname{tr}(P^{-1}A(g)P) = \operatorname{tr}(A(g)PP^{-1}) = \operatorname{tr} A(g). $$
Quindi rappresentazioni equivalenti hanno le stesse tracce. Il viceversa è la questione di questo capitolo. Supponiamo che due rappresentazioni di $S_3$ di grado $2$ abbiano le stesse tracce. Deve per forza esistere una matrice $P$ che trasforma una nell'altra? La risposta è sì, e il @cor:chor-determines lo dimostra per ogni gruppo finito.

## Caratteri

::: definition def:chor-character (Carattere di una rappresentazione)
Il **carattere di una rappresentazione** $\rho: G \to \mathrm{GL}(V)$ è la funzione $\chi_\rho: G \to \mathbb{C}$ con $\chi_\rho(g) = \operatorname{tr}\rho(g)$. Scriviamo anche $\chi_V$. Il grado di $\chi_\rho$ è il grado di $\rho$. Il carattere di una rappresentazione irriducibile è un **carattere irriducibile**, e $\operatorname{Irr}(G)$ è l'insieme dei caratteri irriducibili di $G$.
:::

::: lean def:chor-character
:::

Se $f: V \to W$ è un'equivalenza da $\rho$ a $\sigma$, allora $\sigma(g) = f\rho(g)f^{-1}$, e il calcolo precedente dà $\chi_\sigma = \chi_\rho$. Un carattere in generale non è un omomorfismo, poiché la traccia di un prodotto non è il prodotto delle tracce.

I primi esempi vengono dal Capitolo 1.

- La rappresentazione banale ha il carattere $1$. Un carattere lineare (@def:rgal-linear-character) coincide con il proprio carattere, poiché la traccia di una matrice $1 \times 1$ è il suo elemento. Quindi il carattere della rappresentazione segno di $S_n$ è $\operatorname{sgn}$.
- Supponiamo che $G$ agisca su un insieme finito $X$. La traccia di una matrice di permutazione conta i punti fissati (@sec:rgal-examples). Quindi il carattere della rappresentazione di permutazione è $\pi(g) = |\{x \in X : gx = x\}|$, il numero di punti fissi di $g$.
- La rappresentazione regolare è la rappresentazione di permutazione di $G$ su sé stesso. Solo $g = 1$ fissa un punto, quindi il suo carattere è $|G|$ in $1$ e $0$ in ogni altro elemento.
- Sia $V_0 \subset \mathbb{C}^n$ la rappresentazione standard di $S_n$, i vettori con somma delle coordinate $0$. La retta $L$ di $(1, \dots, 1)$ incontra $V_0$ solo in $0$, quindi $\mathbb{C}^n = V_0 \oplus L$. In una base che segue questa decomposizione, la matrice di ogni $\sigma$ è a blocchi diagonali. Quindi il carattere di $V_0$ è $\pi - 1$, dove $\pi$ è il carattere di permutazione di $S_n$ su $n$ punti.

Per il @thm:alt-conjugacy, due permutazioni sono coniugate esattamente quando hanno lo stesso tipo di ciclo. Il gruppo $S_4$ ha cinque classi, quelle di $1$, $(1\ 2)$, $(1\ 2)(3\ 4)$, $(1\ 2\ 3)$ e $(1\ 2\ 3\ 4)$, di dimensioni $1, 6, 3, 8, 6$ (@prop:alt-class-size). In questo ordine il carattere di permutazione di $S_4$ su quattro punti è $4, 2, 0, 1, 0$ (@fig:chor-fixed-points), e il carattere standard è $3, 1, -1, 0, -1$. Per $S_3$, sulle classi di $1$, $(1\ 2)$ e $(1\ 2\ 3)$, il carattere standard è $2, 0, -1$, le tracce della @fig:chor-opening.

::: figure fig:chor-fixed-points {fig=a8-chor-fixed-points width=0.8}
Il carattere di permutazione di $S_4$ su $\{1, 2, 3, 4\}$. Ogni barra sta sopra una classe, con la sua dimensione sotto, e la sua altezza è il numero di punti fissati da un elemento della classe: $4, 2, 0, 1, 0$. I punti all'interno di ogni barra indicano i punti fissi dell'elemento scelto.
:::

## Autovalori

Un carattere conserva molto più di quanto suggerisca la traccia di una singola matrice, poiché ogni $\rho(g)$ ha ordine finito.

::: proposition prop:chor-basic (Proprietà fondamentali dei caratteri)
Sia $\chi$ il carattere di una rappresentazione $\rho: G \to \mathrm{GL}(V)$ di grado $n$, e siano $g, h \in G$.

1. $\chi(1) = n$, e $\chi(hgh^{-1}) = \chi(g)$.
2. Se $g$ ha ordine $m$, allora $\rho(g)$ è diagonalizzabile, e i suoi autovalori $\lambda_1, \dots, \lambda_n$ soddisfano $\lambda_i^m = 1$. Quindi $\chi(g) = \lambda_1 + \dots + \lambda_n$ è una somma di radici $m$-esime dell'unità.
3. $\chi(g^{-1}) = \overline{\chi(g)}$.
4. $|\chi(g)| \le \chi(1)$, con uguaglianza esattamente quando $\rho(g)$ è uno scalare $cI$.
:::

::: proof
1. $\rho(1) = I$ ha traccia $n$. Le matrici $\rho(hgh^{-1}) = \rho(h)\rho(g)\rho(h)^{-1}$ e $\rho(g)$ sono simili, quindi hanno la stessa traccia.
2. $\rho(g)^m = \rho(g^m) = I$, quindi il polinomio minimo di $\rho(g)$ divide $x^m - 1$. Questo polinomio ha le $m$ radici distinte $e^{2\pi ik/m}$, quindi $\rho(g)$ è diagonalizzabile per il @thm:minp-diagonalizable, e ogni autovalore è una radice di $x^m - 1$. La traccia è la somma degli autovalori.
3. In una base di autovettori, $\rho(g^{-1}) = \rho(g)^{-1}$ è diagonale con elementi $\lambda_i^{-1}$. Poiché $|\lambda_i| = 1$, $\lambda_i^{-1} = \overline{\lambda_i}$, e la somma è $\overline{\chi(g)}$.
4. La disuguaglianza triangolare dà $|\chi(g)| \le \sum |\lambda_i| = n$. Inoltre $|\chi(g)|^2 = \sum_{i,j} \lambda_i\overline{\lambda_j}$, e ciascuno degli $n^2$ termini ha parte reale al più $1$, con uguaglianza solo quando $\lambda_i = \lambda_j$. Quindi $|\chi(g)| = n$ esattamente quando tutti i $\lambda_i$ sono uguali a un unico $\lambda$. Allora l'applicazione diagonalizzabile $\rho(g)$ ha l'unico autovalore $\lambda$, quindi è $\lambda I$. Viceversa, $\rho(g) = cI$ con $c^m = 1$ dà $|\chi(g)| = n|c| = n$.
:::

::: lean prop:chor-basic
:::

Quindi un carattere è una funzione sulle classi di coniugio, e i suoi valori sono somme di radici dell'unità. La @fig:chor-eigenvalues mostra il punto 2 per la rappresentazione standard di $S_4$. Un ciclo di lunghezza $\ell$ agisce sulle sue $\ell$ coordinate con autovalori $1, \zeta, \dots, \zeta^{\ell - 1}$, dove $\zeta = e^{2\pi i/\ell}$. Quindi una permutazione ha su $\mathbb{C}^4$ le radici dell'unità di tutti i suoi cicli, e su $V_0$ lo stesso elenco con un autovalore $1$ rimosso. Per $(1\ 2\ 3\ 4)$ restano $i, -1, -i$, con somma $-1$.

::: figure fig:chor-eigenvalues {fig=a8-chor-eigenvalues width=0.95}
Gli autovalori della rappresentazione standard di $S_4$, una circonferenza goniometrica per ogni classe. I punti sono i tre autovalori di un elemento della classe, con un anello aggiuntivo per ogni ripetizione di un autovalore. Sotto ogni circonferenza è indicata la loro somma, il valore del carattere $3, 1, -1, 0, -1$.
:::

Il punto 4 individua gli elementi che agiscono come scalari. Nella rappresentazione di $Q_8$ di grado $2$ (@sec:rgal-examples), $\rho(-1) = -I$, e il carattere vale $2$ in $1$, $-2$ in $-1$ e $0$ negli altri sei elementi. Qui $|\chi(-1)| = \chi(1)$. Il punto 3 mostra inoltre che $\chi(g)$ è reale quando $g$ è coniugato a $g^{-1}$, come in ogni gruppo simmetrico.

::: check chk:chor-opening
1. Trova il carattere della rappresentazione di $D_4$ sul piano del quadrato.
2. Una rappresentazione di grado $3$ ha $\chi(g) = -3$. Quanto vale $\rho(g)$?
3. Un carattere di $S_3$ può assumere il valore $\tfrac{1}{2}$?
:::
