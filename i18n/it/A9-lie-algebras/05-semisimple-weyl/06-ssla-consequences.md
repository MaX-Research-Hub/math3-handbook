---
title: Conseguenze
source: content/A9-lie-algebras/05-semisimple-weyl/06-ssla-consequences.md
source_hash: "d1eebc9e"
translator: agent
reviewed_by: ""
---

Applichiamo il teorema di Weyl a $\mathfrak{gl}(V)$ e a un modulo costruito da una derivazione.

## Le parti di una matrice stanno in $L$

::: proposition prop:ssla-parts-in-l (Le parti di una matrice stanno in $L$) {lean="none: needs the abstract Jordan decomposition, which Mathlib does not have"}
Sia $V$ uno spazio di dimensione finita su $\mathbb{C}$ e sia $L \subseteq \mathfrak{gl}(V)$ una sottoalgebra semisemplice. Sia $x \in L$ con la decomposizione di Jordan-Chevalley $x = s + n$ come operatore su $V$. Allora $s, n \in L$. Quindi $x_s = s$ e $x_n = n$.
:::

::: proof
Sia $M$ lo spazio di tutti gli $y \in \mathfrak{gl}(V)$ con le due proprietà:

1. $[y, L] \subseteq L$;
2. per ogni $L$-sottomodulo $W$ di $V$, $yW \subseteq W$ e $\operatorname{tr}(y|_W) = 0$.

Innanzitutto, $L \subseteq M$. Per $y \in L$ solo la traccia richiede una dimostrazione. È $0$ perché $L = [L, L]$ (@cor:kill-ideals), e la traccia di un commutatore su $W$ è $0$.

In secondo luogo, $s, n \in M$. Per l'@eq:ssla-ad-parts, $\operatorname{ad} s$ e $\operatorname{ad} n$ sono le parti di $\operatorname{ad} x$ su $\mathfrak{gl}(V)$. Quindi sono polinomi in $\operatorname{ad} x$ e mandano $L$ in $L$. Inoltre $s$ e $n$ sono polinomi in $x$, quindi mandano ogni $W$ in $W$. L'operatore $n|_W$ è nilpotente e ha traccia $0$. Quindi $\operatorname{tr}(s|_W) = \operatorname{tr}(x|_W) - \operatorname{tr}(n|_W) = 0$.

In terzo luogo, $M = L$. La proprietà 1 dà $[L, M] \subseteq L \subseteq M$, quindi $M$ è un $L$-modulo rispetto al commutatore, e $L$ è un sottomodulo. Per il @thm:ssla-weyl, $M = L \oplus N$ con un sottomodulo $N$. Allora $[L, N] \subseteq L \cap N = 0$. Sia $y \in N$ e sia $W$ un sottomodulo irriducibile di $V$. L'operatore $y|_W$ commuta con $L$. Un autospazio di $y|_W$ è un sottomodulo, quindi $y|_W$ è uno scalare. La sua traccia è $0$, quindi $y|_W = 0$. Per il @thm:ssla-weyl, $V$ è una somma di sottomoduli irriducibili. Quindi $y = 0$, $N = 0$ e $M = L$.

Quindi $s$ e $n$ stanno in $L$. Per l'osservazione dopo l'@eq:ssla-ad-parts, essi sono $x_s$ e $x_n$.
:::

La proposizione può non valere per altre algebre. Nell'@ex:ssla-line-types, la retta generata da $I + E_{12}$ non contiene le parti $I$ ed $E_{12}$.

## Le rappresentazioni conservano la decomposizione

::: theorem thm:ssla-preserve-jordan (Le rappresentazioni conservano le parti) {lean="none: needs the abstract Jordan decomposition and Weyl's theorem, which Mathlib does not have"}
Sia $L$ un'algebra di Lie semisemplice su $\mathbb{C}$ e sia $\varphi : L \to \mathfrak{gl}(V)$ una rappresentazione di dimensione finita. Per ogni $x \in L$, la parte diagonalizzabile dell'operatore $\varphi(x)$ è $\varphi(x_s)$ e la sua parte nilpotente è $\varphi(x_n)$.
:::

::: proof
Sia $L' = \varphi(L)$. Se $L' = 0$, tutti gli operatori sono $0$. Sia $L' \neq 0$. Allora $L' \cong L/\ker \varphi$ è semisemplice (@cor:kill-ideals).

Mostriamo innanzitutto che $\varphi(x) = \varphi(x_s) + \varphi(x_n)$ è la decomposizione di Jordan astratta in $L'$. Per $y, z \in L$ si ha $\operatorname{ad} \varphi(y)(\varphi(z)) = \varphi([y, z])$. Quindi $\varphi$ manda un autovettore di $\operatorname{ad} x_s$ in $0$ o in un autovettore di $\operatorname{ad} \varphi(x_s)$ su $L'$. Gli autovettori di $\operatorname{ad} x_s$ generano $L$, quindi le loro immagini generano $L'$, e $\operatorname{ad} \varphi(x_s)$ è diagonalizzabile su $L'$. Allo stesso modo $(\operatorname{ad} x_n)^k = 0$ dà $(\operatorname{ad} \varphi(x_n))^k = 0$ su $L'$. Inoltre $[\varphi(x_s), \varphi(x_n)] = \varphi([x_s, x_n]) = 0$. L'unicità nel @thm:ssla-abstract-jordan dimostra l'enunciato.

Per la @prop:ssla-parts-in-l con $L' \subseteq \mathfrak{gl}(V)$, le parti astratte di $\varphi(x)$ sono le sue parti come operatore su $V$.
:::

Quindi la risposta alla prima domanda del capitolo è sì. Un [[semisimple-element-lie|elemento semisemplice]] agisce come un operatore diagonalizzabile su ogni modulo di dimensione finita, e un elemento ad-nilpotente agisce come un operatore nilpotente. Possiamo determinare il tipo di $x$ su qualsiasi modulo fedele, come $\mathbb{C}^n$ per $\mathfrak{sl}_n$.

::: corollary cor:ssla-integer-eigenvalues (Autovalori interi) {lean="none: needs Weyl's theorem and the modules of sl2, which Mathlib does not have"}
Sia $L$ un'algebra di Lie su $\mathbb{C}$ con elementi $e, h, f$ tali che $[h, e] = 2e$, $[h, f] = -2f$ e $[e, f] = h$. Su ogni $L$-modulo $V$ di dimensione finita, $h$ è diagonalizzabile con autovalori interi. Gli autovalori $a$ e $-a$ hanno autospazi della stessa dimensione.
:::

::: proof
I tre elementi definiscono un omomorfismo $\mathfrak{sl}_2(\mathbb{C}) \to L$, quindi $V$ è un $\mathfrak{sl}_2$-modulo. Per il @thm:ssla-weyl esso è una somma diretta di moduli irriducibili, e per il @thm:sltw-classification ciascuno di questi è un $V(m)$. Su $V(m)$ l'elemento $h$ è diagonale con autovalori $m, m - 2, \dots, -m$, ciascuno una volta sola.
:::

## Lemma di Whitehead

Una derivazione di $L$ è un'applicazione lineare $\delta : L \to L$ con $\delta([x, y]) = [x, \delta(y)] - [y, \delta(x)]$. In questa forma possiamo sostituire il secondo $L$ con un qualsiasi modulo.

::: proposition prop:ssla-whitehead (Primo lemma di Whitehead) {lean="none: Mathlib has no Lie algebra cohomology in degree one with the Casimir element"}
Sia $L$ un'algebra di Lie semisemplice su $\mathbb{C}$ e sia $V$ un $L$-modulo di dimensione finita. Sia $\delta : L \to V$ un'applicazione lineare tale che
$$ \delta([x, y]) = x\delta(y) - y\delta(x) \quad \text{per ogni } x, y \in L . $$ {#eq:ssla-cocycle}
Allora esiste un vettore $v \in V$ tale che $\delta(x) = xv$ per ogni $x \in L$.
:::

::: proof
Sullo spazio $E = V \oplus \mathbb{C}$ facciamo agire $x \in L$ mediante
$$ x(u, t) = (xu + t\delta(x), 0) . $$
Questo è un modulo: $x(y(u, t)) - y(x(u, t))$ è $([x, y]u + t(x\delta(y) - y\delta(x)), 0)$, e per l'@eq:ssla-cocycle questo è $[x, y](u, t)$. Lo spazio $V \oplus 0$ è un sottomodulo di codimensione $1$. Per il @lem:ssla-codim-one esso ha un complemento banale. È una retta con un vettore di base $(u, 1)$. Per ogni $x$ si ottiene $0 = x(u, 1) = (xu + \delta(x), 0)$. Quindi $\delta(x) = -xu$, e $v = -u$ è il vettore cercato.
:::

Un'applicazione lineare con l'@eq:ssla-cocycle è detta derivazione da $L$ a $V$, e $x \mapsto xv$ è detta interna (@fig:ssla-whitehead). Per $V = L$, la proposizione è il @thm:kill-derivations-inner.

::: figure fig:ssla-whitehead {fig=a9-ssla-whitehead width=0.8}
Una derivazione $\delta$ da $\mathfrak{sl}_2$ a $V(1)$ con $\delta(e) = v_0$, $\delta(h) = -v_1$ e $\delta(f) = 0$. Un singolo vettore dà tutti e tre i valori: $\delta(x) = xv_1$. La proposizione afferma che ogni derivazione ha questa forma.
:::

::: example ex:ssla-whitehead (Una derivazione che non è interna)
Sia $L = \mathbb{C}x$ di dimensione $1$, sia $V = \mathbb{C}$ il modulo banale e sia $\delta(x) = 1$. Allora l'@eq:ssla-cocycle è soddisfatta, poiché entrambi i membri sono $0$. Ma $xv = 0$ per ogni $v \in V$, quindi $\delta$ non è interna. Il modulo $E$ della dimostrazione è $\mathbb{C}^2$ con $x$ che agisce tramite $E_{12}$, il secondo modulo dell'@ex:ssla-line-types.
:::

## Componenti isotipiche

Per il @thm:ssla-weyl, un modulo $V$ di $\mathfrak{sl}_2$ su $\mathbb{C}$ è una somma diretta di moduli $V(m)$. Sia $n_m$ il numero di addendi isomorfi a $V(m)$. Per $a \in \mathbb{Z}$ sia $V_a$ l'autospazio di $h$ relativo a $a$. Quando $m \ge 0$, l'addendo $V(l)$ ha l'autovalore $m$ esattamente quando $l \ge m$ e $l - m$ è pari. Quindi gli addendi che hanno $m$ ma non $m + 2$ sono proprio i $V(m)$, e
$$ n_m = \dim V_m - \dim V_{m+2} \quad \text{per } m \ge 0 . $$ {#eq:ssla-multiplicity}
Quindi i numeri $n_m$ non dipendono dalla scelta degli addendi. La somma di tutti i sottomoduli isomorfi a $V(m)$ è la [[isotypic-component|componente isotipica]] (@def:ssm-isotypic). Per l'@ex:ssla-casimir-sl2 essa è l'autospazio di $ef + \tfrac12h^2 + fe$ relativo al valore $\tfrac12m(m + 2)$.

::: example ex:ssla-isotypic (L'algebra $\mathfrak{sl}_3$ come modulo di $\mathfrak{sl}_2$)
Mettiamo $\mathfrak{sl}_2$ nell'angolo in alto a sinistra di $\mathfrak{sl}_3$, con $h = E_{11} - E_{22}$. Agisce su $\mathfrak{sl}_3$ tramite il commutatore. L'autovalore di $h$ su $E_{12}$ è $2$, su $E_{13}$ e $E_{32}$ è $1$, sulle matrici diagonali è $0$, su $E_{23}$ e $E_{31}$ è $-1$, e su $E_{21}$ è $-2$. Quindi le dimensioni di $V_2$, $V_1$, $V_0$ sono $1$, $2$, $2$. Per l'@eq:ssla-multiplicity, $n_2 = 1$, $n_1 = 2$ e $n_0 = 2 - 1 = 1$, e
$$ \mathfrak{sl}_3 \cong V(2) \oplus V(1) \oplus V(1) \oplus V(0) . $$
L'addendo $V(2)$ è il blocco stesso, e $V(0)$ è generato da $\operatorname{diag}(1, 1, -2)$. I due moduli $V(1)$ sono lo spazio generato da $E_{13}, E_{23}$ e lo spazio generato da $E_{31}, E_{32}$. Formano una componente isotipica di dimensione $4$ (@fig:ssla-isotypic).
:::

::: figure fig:ssla-isotypic {fig=a9-ssla-isotypic width=0.9}
L'algebra $\mathfrak{sl}_3$ come modulo del blocco $\mathfrak{sl}_2$. Le colonne sono gli autovalori di $h$, e ogni punto è un vettore di base, con $z = \operatorname{diag}(1, 1, -2)$. Le tre bande ombreggiate sono le componenti isotipiche per $V(2)$, $V(1)$ e $V(0)$, con le dimensioni $3$, $4$ e $1$.
:::

::: example ex:ssla-isotypic-sl3 (Due moduli di $\mathfrak{sl}_3$)
Sia $V = \mathbb{C}^3$ per $L = \mathfrak{sl}_3(\mathbb{C})$. Per l'@ex:ssla-casimir-tensor, l'elemento di Casimir scompone $V \otimes V$ nei tensori simmetrici, di dimensione $6$, e nei tensori antisimmetrici, di dimensione $3$. I tensori antisimmetrici sono irriducibili. Infatti, sia $W$ un sottomodulo. Le matrici diagonali hanno tre sistemi di autovalori diversi su $e_i \otimes e_j - e_j \otimes e_i$, quindi un sottomodulo $W \neq 0$ contiene uno di questi vettori, e le $E_{kl}$ lo portano agli altri.

I tensori simmetrici sono anch'essi irriducibili. Su $e_i \otimes e_j + e_j \otimes e_i$ con $i \le j$ i sei sistemi di autovalori sono distinti, quindi un sottomodulo $W \neq 0$ contiene uno di questi vettori. Da $e_i \otimes e_j + e_j \otimes e_i$ con $i \neq j$ la matrice $E_{ij}$ dà $2e_i \otimes e_i$. Da $e_i \otimes e_i$ le matrici $E_{ki}$ danno tutti gli altri, uno dopo l'altro. Quindi $V \otimes V$ è la somma di due moduli irriducibili non isomorfi, e ciascuno è una componente isotipica. Allo stesso modo $V \otimes V^* \cong \mathfrak{sl}_3 \oplus \mathbb{C}$.
:::

::: check chk:ssla-consequences
1. Sia $x \in \mathfrak{sl}_n(\mathbb{C})$ una matrice nilpotente. L'operatore $x \otimes 1 + 1 \otimes x$ è nilpotente su $\mathbb{C}^n \otimes \mathbb{C}^n$? Fornisci due motivazioni.
2. Su un modulo $V$ di $\mathfrak{sl}_2$ l'elemento $h$ ha autovalori $3, 1, 1, 1, -1, -1, -1, -3$. Trova gli addendi.
3. Sia $\delta(x) = xv$ e anche $\delta(x) = xv'$ per ogni $x \in L$. Che cosa sai di $v - v'$?
:::
