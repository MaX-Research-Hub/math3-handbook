---
title: Caratteri di permutazione
source: content/A8-representations-of-finite-groups/05-induction-reciprocity/04-indr-permutation.md
source_hash: "51cd793c"
translator: agent
reviewed_by: ""
---

Supponiamo che $G$ agisca su un insieme finito $X$. La rappresentazione di permutazione $\mathbb{C}X$ della @def:rgal-permutation ha una base $e_x$ con $ge_x = e_{gx}$. La matrice di $g$ è una matrice di permutazione e la sua traccia conta i punti fissati da $g$. Questa sezione legge tali caratteri come caratteri indotti e usa la reciprocità per decomporli.

## Punti fissi

::: definition def:indr-permutation-character (Carattere di permutazione)
Supponiamo che $G$ agisca su un insieme finito $X$. Il **carattere di permutazione** dell'azione è il carattere $\pi$ di $\mathbb{C}X$, con
$$ \pi(g) = |\{x \in X : gx = x\}|. $$
:::

::: lean def:indr-permutation-character
:::

Supponiamo che l'azione sia transitiva, sia $x_0 \in X$ e sia $H$ lo stabilizzatore di $x_0$. L'applicazione $gH \mapsto gx_0$ è una biiezione $G/H \to X$ e commuta con l'azione di $G$. Per la @prop:indr-induced-perm,
$$ \pi = \operatorname{Ind}_H^G 1. $$
Se l'azione ha più orbite, $\pi$ è la somma dei caratteri di permutazione delle orbite. Per la reciprocità, $\langle \pi, 1 \rangle_G = \langle 1, \operatorname{Res}1 \rangle_H = 1$ per un'azione transitiva. In generale, $\langle \pi, 1 \rangle$ è il numero delle orbite, il che è il lemma di Burnside (@thm:act-burnside) nel linguaggio dei caratteri.

## Il rango di un'azione

Il gruppo $G$ agisce su $X \times X$ tramite $g(x, y) = (gx, gy)$. La diagonale $\{(x, x)\}$ è un'orbita quando $G$ è transitivo su $X$.

::: definition def:indr-rank (Rango)
Supponiamo che $G$ agisca transitivamente su un insieme finito $X$. Il **rango di un'azione transitiva** è il numero delle orbite di $G$ su $X \times X$.
:::

::: lean def:indr-rank
:::

::: definition def:indr-doubly-transitive (Azione doppiamente transitiva)
Supponiamo che $G$ agisca su un insieme finito $X$ con $|X| \ge 2$. L'azione è un'**azione doppiamente transitiva**, o $2$-transitiva, se per ogni due coppie $(x, y)$ e $(x', y')$ di punti distinti esiste un $g \in G$ con $gx = x'$ e $gy = y'$.
:::

::: lean def:indr-doubly-transitive
:::

Un'azione doppiamente transitiva è transitiva. Ha rango $2$: le orbite su $X \times X$ sono la diagonale e l'insieme delle coppie di punti distinti. Viceversa, un'azione transitiva di rango $2$ è doppiamente transitiva.

::: proposition prop:indr-rank (La norma di un carattere di permutazione)
Supponiamo che $G$ agisca transitivamente su un insieme finito $X$, con carattere di permutazione $\pi$, e sia $H$ lo stabilizzatore di un punto. Allora $\langle \pi, \pi \rangle$ è il rango dell'azione ed è anche il numero delle orbite di $H$ su $X$.
:::

::: proof
I valori di $\pi$ sono interi. L'elemento $g$ fissa la coppia $(x, y)$ esattamente quando fissa $x$ e $y$, quindi $g$ fissa $\pi(g)^2$ punti di $X \times X$. Per il lemma di Burnside su $X \times X$,
$$ \langle \pi, \pi \rangle = \frac{1}{|G|}\sum_{g \in G}\pi(g)^2 $$
è il numero delle orbite di $G$ su $X \times X$. Per la seconda affermazione, usiamo la reciprocità con $\pi = \operatorname{Ind}_H^G 1$:
$$ \langle \pi, \pi \rangle_G = \langle 1, \operatorname{Res}\pi \rangle_H = \frac{1}{|H|}\sum_{h \in H}\pi(h). $$
Questo è il numero delle orbite di $H$ su $X$, per il lemma di Burnside applicato a $H$.
:::

::: lean prop:indr-rank
:::

::: theorem thm:indr-doubly-transitive (Azioni doppiamente transitive) {lean="none: the proof needs that a permutation character of rank 2 is 1 plus an irreducible character, which rests on the decomposition into irreducible characters and is left to a later pass"}
Supponiamo che $G$ agisca transitivamente su un insieme finito $X$ con $|X| \ge 2$, con carattere di permutazione $\pi$. Allora $\pi - 1$ è un carattere, ed è irriducibile esattamente quando l'azione è doppiamente transitiva.
:::

::: proof
Poiché $\langle \pi, 1 \rangle = 1$, il carattere banale è una componente di $\pi$ con molteplicità $1$. Quindi $\theta = \pi - 1$ è un carattere, di grado $|X| - 1 \ge 1$. Sia $r$ il rango. Per la @prop:indr-rank,
$$ \langle \theta, \theta \rangle = \langle \pi, \pi \rangle - 2\langle \pi, 1 \rangle + \langle 1, 1 \rangle = r - 2 + 1 = r - 1. $$
Per il @thm:chor-irreducibility, $\theta$ è irriducibile esattamente quando $r - 1 = 1$, cioè quando l'azione ha rango $2$.
:::

Lo stesso conteggio dà di più. Se il rango è $3$, allora $\langle \pi, \pi \rangle = 3$ è una somma di quadrati di molteplicità, una delle quali è $1$ per il carattere banale. Quindi $\pi$ è la somma di $1$ e due caratteri irriducibili distinti.

## Calcolo dei caratteri di permutazione

::: algorithm alg:indr-perm-char (Carattere di permutazione e rango)
Ingressi: le classi di $G$ con le loro dimensioni e un rappresentante di ciascuna, come permutazioni di un insieme finito che contiene $X$, e i punti di $X$. Output: il carattere di permutazione $\pi$ sulle classi, e $\langle \pi, \pi \rangle$.

1. Parti con $s = 0$.
2. Per ogni classe $C$ con rappresentante $g$, conta i punti $x \in X$ con $gx = x$. Questo è $\pi(C)$. Aggiungi $|C|\,\pi(C)^2$ a $s$.
3. Restituisci $\pi$ e $s/|G|$.
:::

```go file=examples/A8/induce/induce.go region=perm-char
pi := make([]characters.Cyc, len(cl.Rep))
var sum int64
for c, x := range cl.Rep {
    var fixed int64
    for _, p := range pts {
        if cl.G.Elems[x][p] == p {
            fixed++
        }
    }
    pi[c] = characters.Int(m, fixed)
    sum += int64(cl.Size[c]) * fixed * fixed
}
return pi, sum / int64(len(cl.G.Elems))
```

Il costo è un confronto per ogni classe e ogni punto. Un test del pacchetto calcola l'azione di $S_5$ sulle $10$ coppie di punti, che è l'@exr:indr-compute.

## Tre azioni di $S_4$

Usiamo le classi $1$, $(1\ 2)$, $(1\ 2)(3\ 4)$, $(1\ 2\ 3)$, $(1\ 2\ 3\ 4)$ di dimensioni $1, 6, 3, 8, 6$, e i cinque caratteri irriducibili di $S_4$ dalla @sec:chor-decompose. La @fig:indr-permutation mostra tre azioni e gli oggetti fissati da $(1\ 2)$.

::: figure fig:indr-permutation {fig=a8-indr-permutation width=0.95}
Tre azioni di $S_4$ su parti di un tetraedro con vertici $1, 2, 3, 4$: sui vertici, sugli spigoli e sulle tre coppie di spigoli opposti. Gli oggetti fissati da $(1\ 2)$ sono disegnati nel colore in evidenza. Sotto ogni azione sono riportati il carattere di permutazione sulle cinque classi e il rango.
:::

Sui quattro punti, $\pi = 4, 2, 0, 1, 0$ e $\langle \pi, \pi \rangle = \frac{1}{24}(16 + 6 \cdot 4 + 8 \cdot 1) = 2$. L'azione di $S_n$ su $\{1, \dots, n\}$ è doppiamente transitiva per $n \ge 2$, quindi $\pi - 1$ è irriducibile. Per $S_4$ questo è $\chi_3$.

Sui sei spigoli, $\pi = 6, 2, 2, 0, 0$ e $\langle \pi, \pi \rangle = \frac{1}{24}(36 + 6 \cdot 4 + 3 \cdot 4) = 3$. Le tre orbite sulle coppie ordinate di spigoli sono visibili nella @fig:indr-rank: due spigoli uguali ($6$ coppie), due spigoli con un vertice comune ($24$ coppie) e due spigoli opposti ($6$ coppie). Lo stabilizzatore dello spigolo $\{1, 2\}$ è $\{1, (1\ 2), (3\ 4), (1\ 2)(3\ 4)\}$. Le sue orbite sugli spigoli sono $\{1, 2\}$, $\{3, 4\}$ e i quattro altri spigoli. Quindi $\pi$ è la somma di $1$ e due caratteri irriducibili distinti. La @sec:chor-decompose li ha trovati: $\pi = 1 + \chi_2 + \chi_3$.

::: figure fig:indr-rank {fig=a8-indr-rank width=0.95}
Le orbite di $S_4$ sulle coppie ordinate. A sinistra: le $16$ coppie $(i, j)$ di punti, in due orbite, $i = j$ e $i \ne j$. A destra: le $36$ coppie di spigoli, in tre orbite: spigoli uguali, spigoli con un vertice comune e spigoli opposti. Ogni orbita ha il proprio colore e i numeri indicati sono le dimensioni delle orbite.
:::

Sulle tre coppie di spigoli opposti, $\pi = 3, 1, 3, 0, 1$, e $\langle \pi, \pi \rangle = \frac{1}{24}(9 + 6 + 27 + 6) = 2$. Quindi questa azione di $S_4$ è doppiamente transitiva e $\pi - 1 = 2, 0, 2, -1, 0 = \chi_2$.

## I sottogruppi di Sylow di $A_5$

Il gruppo $A_5$ ha $24$ elementi di ordine $5$, quindi ha $6$ sottogruppi di ordine $5$, e $A_5$ agisce su di essi per coniugio. L'azione è transitiva per il secondo teorema di Sylow (@thm:syl-second). Per il terzo teorema di Sylow (@thm:syl-third), lo stabilizzatore $N(P)$ di uno di essi, $P$, ha ordine $60/6 = 10$. I suoi elementi sono i $5$ elementi di $P$ e $5$ elementi di ordine $2$.

Un elemento $g$ fissa il sottogruppo $Q$ esattamente quando $g \in N(Q)$. I $6$ normalizzatori contengono $6 \cdot 5 = 30$ coppie formate da un'involuzione e da un normalizzatore che la contiene. Le $15$ involuzioni di $A_5$ sono coniugate, quindi ciascuna appartiene a $2$ normalizzatori. Un elemento di ordine $3$ non appartiene a nessun normalizzatore, poiché $3$ non divide $10$. Un elemento di ordine $5$ appartiene solo al normalizzatore del sottogruppo che genera. Sulle classi di $1$, $(1\ 2)(3\ 4)$, $(1\ 2\ 3)$, $(1\ 2\ 3\ 4\ 5)$ e $(1\ 3\ 5\ 2\ 4)$, di dimensioni $1, 15, 20, 12, 12$,
$$ \pi = 6, 2, 0, 1, 1, \qquad \langle \pi, \pi \rangle = \tfrac{1}{60}(36 + 15 \cdot 4 + 12 + 12) = 2. $$
Quindi l'azione è doppiamente transitiva e $\pi - 1 = 5, 1, -1, 0, 0$ è un carattere irriducibile di grado $5$ di $A_5$. È una riga della tabella di $A_5$ nel Capitolo 4.

## Rette in un piano su un campo finito

Sia $q$ una potenza di un primo e facciamo agire $\mathrm{GL}_2(\mathbb{F}_q)$ sulle $q + 1$ rette per $0$ in $\mathbb{F}_q^2$. Due rette distinte $\langle u \rangle$ e $\langle v \rangle$ danno una base $u, v$, e ogni base può essere mandata in ogni altra base. Quindi l'azione è doppiamente transitiva e $\pi - 1$ è un carattere irriducibile di grado $q$.

Per $q = 3$, ci sono $4$ rette e $|\mathrm{GL}_2(\mathbb{F}_3)| = 48$ (@fig:indr-lines). Lo stabilizzatore della retta $\langle (1, 0) \rangle$ è il gruppo delle matrici triangolari superiori, di ordine $2 \cdot 2 \cdot 3 = 12$, e $48/12 = 4$. Una matrice fissa una retta esattamente quando la retta è generata da un autovettore. Le matrici $\pm I$ fissano tutte e $4$ le rette. Le $12$ matrici con autovalori $1$ e $-1$ fissano $2$ rette. Le $16$ matrici con un solo autovalore e una sola retta di autovettori fissano $1$ retta, e le $18$ matrici senza autovalori in $\mathbb{F}_3$ non ne fissano nessuna. Allora $\langle \pi, \pi \rangle = \frac{1}{48}(2 \cdot 16 + 12 \cdot 4 + 16) = 2$, come prevede il teorema. Il nucleo dell'azione è $\{I, -I\}$, quindi l'azione dà un'applicazione suriettiva su un sottogruppo di ordine $24$ di $S_4$, che è $S_4$.

::: figure fig:indr-lines {fig=a8-indr-lines width=0.8}
I nove punti di $\mathbb{F}_3^2$ e le quattro rette per $0$. La matrice $U = \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$ fissa la retta $\langle (1, 0) \rangle$, disegnata nel colore in evidenza, e permuta le altre tre rette in un ciclo, come mostrano le frecce. Quindi $\pi(U) = 1$.
:::

::: check chk:indr-permutation
1. Lo stabilizzatore in $S_4$ della coppia $\{\{1, 2\}, \{3, 4\}\}$ di spigoli opposti ha ordine $8$. Trova le sue orbite sulle tre coppie e il rango dell'azione.
2. Trova il rango dell'azione di $C_n$ su sé stesso per moltiplicazione a sinistra.
3. Supponiamo che $G$ agisca in modo doppiamente transitivo su un insieme di $n$ punti. Dimostra che $n(n - 1)$ divide $|G|$.
:::
