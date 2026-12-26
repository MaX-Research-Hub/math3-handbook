---
title: Sottogruppi normali
source: content/A3-groups/03-homomorphisms-quotients/03-hom-normal.md
source_hash: "43ca7ce1"
translator: agent
reviewed_by: ""
---

Nella @sec:cos-cosets le classi laterali sinistre e destre di $\langle (1\ 2) \rangle$ in $S_3$ sono diverse (@fig:cos-left-right). Per le rotazioni $A_3 = \langle (1\ 2\ 3) \rangle$ coincidono: entrambe le partizioni sono $A_3$ e l'insieme delle tre trasposizioni. I sottogruppi le cui classi laterali sinistre e destre coincidono sono quelli per cui possiamo dividere, come mostra la @sec:hom-quotients.

## Definizione e criteri

::: definition def:hom-normal (Sottogruppo normale)
Un sottogruppo $N$ di un gruppo $G$ è un **sottogruppo normale** quando $gNg^{-1} = N$ per ogni $g$ in $G$, dove $gNg^{-1} = \{gng^{-1} : n \in N\}$. Scriviamo $N \trianglelefteq G$.
:::

::: proposition prop:hom-normal-test (Criteri di normalità)
Per un sottogruppo $N$ di $G$ le seguenti condizioni sono equivalenti:

1. $gng^{-1} \in N$ per ogni $g \in G$ e $n \in N$;
2. $gNg^{-1} = N$ per ogni $g \in G$, quindi $N$ è normale;
3. $gN = Ng$ per ogni $g \in G$;
4. ogni classe laterale sinistra di $N$ è una classe laterale destra di $N$.
:::

::: proof
($1 \Rightarrow 2$) La condizione 1 dà $gNg^{-1} \subseteq N$ per ogni $g$. Applicata a $g^{-1}$ dà $g^{-1}Ng \subseteq N$, e coniugando per $g$ si ottiene $N \subseteq gNg^{-1}$.

($2 \Rightarrow 3$) Moltiplicando $gNg^{-1} = N$ a destra per $g$: ogni elemento $gn$ di $gN$ è uguale a $(gng^{-1})g$, che sta in $Ng$, e nello stesso modo $Ng \subseteq gN$.

($3 \Rightarrow 4$) La classe laterale sinistra $gN$ è la classe laterale destra $Ng$.

($4 \Rightarrow 1$) Supponiamo che $gN = Ng'$ per un certo $g'$. La classe laterale $gN$ contiene $g$, e lo stesso vale per la classe laterale destra $Ng$. Le classi laterali destre formano una partizione, quindi $Ng' = Ng$, e dunque $gN = Ng$. Allora per $n$ in $N$, $gn = n'g$ per un certo $n'$ in $N$, e $gng^{-1} = n' \in N$.
:::

Il criterio 1 è quello da usare in pratica. Afferma che $N$ è chiuso rispetto al coniugio per ogni elemento di $G$: un sottogruppo normale è unione di classi di coniugio intere. Nella @fig:hom-conjugation la riflessione $s$ dell'esagono ha tra le coniugate $r^2 s$, quindi $\langle s \rangle$ non è normale in $D_6$.

::: proposition prop:hom-kernel-normal (I nuclei sono normali)
Il nucleo di un omomorfismo $\varphi : G \to H$ è un sottogruppo normale di $G$.
:::

::: proof
Se $\varphi(n) = e$, allora $\varphi(gng^{-1}) = \varphi(g)\,e\,\varphi(g)^{-1} = e$.
:::

::: proposition prop:hom-index-two (Indice due)
Un sottogruppo $N$ di indice 2 in $G$ è normale.
:::

::: proof
Esistono due classi laterali sinistre, $N$ e il suo complementare $G \setminus N$, e nello stesso modo due classi laterali destre, $N$ e $G \setminus N$. Quindi per $g$ in $N$, $gN = N = Ng$, e per $g$ non in $N$, $gN = G \setminus N = Ng$. Il criterio 3 della @prop:hom-normal-test è soddisfatto.
:::

::: example ex:hom-normal-examples (Sottogruppi normali)
1. Ogni sottogruppo di un gruppo abeliano è normale, poiché $gng^{-1} = n$. I sottogruppi $\{e\}$ e $G$ di qualsiasi gruppo sono normali.
2. Il centro $Z(G)$ è normale, poiché $gzg^{-1} = z$ per ogni suo elemento $z$.
3. $\mathrm{SL}_n(\mathbb{R})$ è normale in $\mathrm{GL}_n(\mathbb{R})$, e $A_n$ è normale in $S_n$, come nuclei rispettivamente di $\det$ e $\operatorname{sgn}$.
4. Le rotazioni $\langle r \rangle$ hanno indice 2 in $D_n$, quindi formano un sottogruppo normale.
5. $\langle (1\ 2) \rangle$ non è normale in $S_3$: il suo coniugato $(1\ 3)(1\ 2)(1\ 3)^{-1} = (3\ 2)$ non vi appartiene.
6. In $S_4$ il sottogruppo $V = \{e, (1\ 2)(3\ 4), (1\ 3)(2\ 4), (1\ 4)(2\ 3)\}$ è normale. Per l'@ex:hom-conjugate-permutations un coniugato di un prodotto di due trasposizioni disgiunte è ancora un prodotto di due trasposizioni disgiunte, e $V$ contiene tutte e tre.
:::

## La normalità non è transitiva

::: pitfall pit:hom-normal-not-transitive (Un sottogruppo normale di un sottogruppo normale)
Se $K \trianglelefteq N$ e $N \trianglelefteq G$, allora $K$ non è necessariamente normale in $G$. In $D_4$, sia $N = \{e, r^2, s, r^2 s\}$ e $K = \langle s \rangle = \{e, s\}$. Allora $N$ ha indice 2 in $D_4$ e $K$ ha indice 2 in $N$, quindi entrambi sono normali per la @prop:hom-index-two. Ma $rsr^{-1} = r^2 s$ non appartiene a $K$, quindi $K$ non è normale in $D_4$.
:::

## Un criterio con generatori

Per verificare la normalità di un sottogruppo mediante la condizione 1 della @prop:hom-normal-test, non è necessario provare ogni $g$ e ogni $n$.

::: algorithm alg:hom-normal-test (Criterio di normalità)
Ingressi: un gruppo finito $G$ con generatori $g_1, \dots, g_k$, e un sottogruppo $N$ con generatori $n_1, \dots, n_l$. Output: se $N$ è normale in $G$.

1. Per ogni $i$ da 1 a $k$ e ogni $j$ da 1 a $l$:
2. | se $g_i n_j g_i^{-1}$ non appartiene a $N$, restituisci «non normale».
3. Restituisci «normale».
:::

Il criterio è corretto. Se ogni $g_i n_j g_i^{-1}$ appartiene a $N$, l'omomorfismo $c_{g_i}$ manda un insieme di generatori di $N$ in $N$. Quindi manda in $N$ ogni parola scritta in essi, e $g_i N g_i^{-1} \subseteq N$. Poiché $c_{gh} = c_g c_h$, l'insieme dei $g$ tali che $gNg^{-1} \subseteq N$ è chiuso rispetto al prodotto. In un gruppo finito l'inverso di $g$ è una potenza di $g$, quindi questo insieme contiene $\langle g_1, \dots, g_k \rangle = G$. Il pacchetto `quotient` esegue il ciclo su una tabella di Cayley, dove `t[a][b]` è il prodotto $ab$:

```go file=examples/A3/quotient/quotient.go region=normal
for _, g := range gGens {
    for _, x := range nGens {
        y := t[t[g][x]][inv[g]] // g x g^(-1)
        if !slices.Contains(n, y) {
            return false
        }
    }
}
```

I test del pacchetto confrontano questo criterio con il criterio completo che verifica ogni $g$ e ogni $n$ su tutti i sottogruppi di quattro gruppi. Dei 6 sottogruppi di $S_3$, 3 sono normali. Dei 10 sottogruppi di $D_4$, 6 sono normali, dei 10 sottogruppi di $A_4$, 3 lo sono, e dei 30 sottogruppi di $S_4$, 4 lo sono: $\{e\}$, $V$, $A_4$ e $S_4$.

::: check chk:hom-normal
1. $\langle r^2 \rangle$ è normale in $D_4$? E $\langle s \rangle$?
2. Dimostra che $\{1, -1, i, -i\}$ è normale in $Q_8$.
3. Sia $N \le G$ e supponi che $N$ sia l'unico sottogruppo del suo ordine. Perché $N$ è normale?
:::
