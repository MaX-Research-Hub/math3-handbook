---
title: Componenti
source: content/G7-algebraic-varieties/01-affine-varieties/04-avar-components.md
source_hash: "29084128"
translator: agent
reviewed_by: ""
---

Le equazioni $xz = 0$ e $yz = 0$ in $\mathbb{A}^3$ sono soddisfatte quando $z = 0$, e anche quando $x = y = 0$. Quindi $V(xz, yz)$ è un piano insieme a una retta che nella figura reale gli è perpendicolare (@fig:avar-components). Due equazioni nello spazio non devono necessariamente dare una curva, e una varietà può avere pezzi di dimensioni diverse.

::: figure fig:avar-components (Componenti) {fig=g7-avar-components width=0.62}
La varietà $V(xz, yz)$ nello spazio. Le sue componenti irriducibili sono il piano $z = 0$ e la retta $x = y = 0$, che si incontrano nell'origine.
:::

## La decomposizione

Ogni varietà $X$ è uno spazio topologico noetheriano (@sec:avar-topology). Quindi si applica A7, @thm:prsp-components: $X$ ha un numero finito di componenti irriducibili $X_1, \dots, X_r$, e
$$ X = X_1 \cup \dots \cup X_r . $$ {#eq:avar-components}
Sono i sottoinsiemi chiusi irriducibili massimali di $X$. Lo stesso teorema fornisce un criterio. Se $X$ è scritto come unione finita di insiemi chiusi irriducibili e nessuno di essi è contenuto in un altro, allora questi insiemi sono le componenti.

Nel dizionario del @thm:avar-dictionary, gli insiemi irriducibili più grandi corrispondono ai primi più piccoli. Quindi le componenti di $X$ sono gli insiemi $V(\mathfrak{p})$ per i primi minimali $\mathfrak{p}$ di $k[X]$. Un polinomio si annulla su $X$ esattamente quando si annulla su ogni componente, quindi
$$ I(X) = I(X_1) \cap \dots \cap I(X_r) . $$ {#eq:avar-components-ideal}

::: example ex:avar-plane-line (Un piano e una retta)
Sia $X = V(xz, yz)$. Un punto di $\mathbb{A}^3$ appartiene a $X$ esattamente quando $z = 0$ oppure $x = y = 0$, quindi $X = V(z) \cup V(x, y)$. Gli ideali $(z)$ e $(x, y)$ di $k[x, y, z]$ sono primi, poiché i quozienti sono $k[x, y]$ e $k[z]$. Quindi tutti e due gli insiemi sono irriducibili per il @thm:avar-dictionary, e nessuno contiene l'altro. Sono le due componenti di $X$.

L'ideale di $X$ è $(z) \cap (x, y)$ per l'@eq:avar-components-ideal. Sia $f = zg$ un elemento di $(x, y)$. Questo ideale è primo e non contiene $z$, quindi $g \in (x, y)$ e $f \in (xz, yz)$. Quindi $I(X) = (xz, yz)$, e le due equazioni con cui abbiamo iniziato generano l'ideale intero. In $k[X]$ il prodotto delle funzioni non nulle $x$ e $z$ è $0$: la prima si annulla sulla retta, la seconda sul piano.
:::

## Ipersuperfici

::: definition def:avar-hypersurface (Ipersuperficie affine)
Un'**ipersuperficie affine** in $\mathbb{A}^n$ è una varietà $V(f)$ per un polinomio $f \in k[x_1, \dots, x_n]$ non costante. Per $n = 2$ si chiama curva affine piana, e per $n = 3$ una superficie in $\mathbb{A}^3$.
:::

::: lean def:avar-hypersurface
:::

L'anello $k[x_1, \dots, x_n]$ è un dominio a fattorizzazione unica (A4, @cor:pring-z-ufd). Quindi $f = c\,f_1^{e_1} \cdots f_r^{e_r}$ con una costante $c \neq 0$, esponenti $e_i \geq 1$ e polinomi irriducibili $f_i$ di cui nessuno differisce da un altro per un fattore costante.

::: proposition prop:avar-hypersurface (Le componenti di un'ipersuperficie) {lean="none: the components of a hypersurface from the factorization of f need the Nullstellensatz for principal ideals and unique factorization in k[x_1, ..., x_n], which Mathlib does not combine"}
Sia $f = c\,f_1^{e_1} \cdots f_r^{e_r}$ come sopra.

1. Le componenti di $V(f)$ sono $V(f_1), \dots, V(f_r)$. Sono diverse tra loro, e $I(V(f_i)) = (f_i)$.
2. $I(V(f)) = (f_1f_2 \cdots f_r)$.
3. Due polinomi non costanti definiscono la stessa ipersuperficie esattamente quando hanno gli stessi fattori irriducibili, a meno di costanti. In particolare, un'ipersuperficie irriducibile $V(f)$ determina $f$ a meno di un fattore costante e a meno di un esponente.
:::

::: proof
1. Un prodotto è $0$ in un punto esattamente quando un fattore lo è, quindi $V(f) = V(f_1) \cup \dots \cup V(f_r)$. In un dominio a fattorizzazione unica un elemento irriducibile genera un ideale primo. Quindi $(f_i)$ è primo, quindi radicale, e il @thm:avar-dictionary mostra che $V(f_i)$ è irriducibile con ideale $(f_i)$. Se $V(f_i) \subseteq V(f_j)$, allora $(f_j) \subseteq (f_i)$, quindi $f_i$ divide $f_j$. Poiché tutti e due sono irriducibili, differiscono per un fattore costante, e $i = j$. Quindi i $V(f_i)$ sono le componenti.
2. Per l'@eq:avar-components-ideal l'ideale è $(f_1) \cap \dots \cap (f_r)$. Un polinomio è divisibile per ogni $f_i$ esattamente quando è divisibile per il loro prodotto, poiché gli $f_i$ sono elementi irriducibili distinti.
3. Per la parte 1 l'insieme $V(f)$ determina gli ideali $(f_i)$, quindi determina gli $f_i$ a meno di costanti. Viceversa, gli $f_i$ determinano $V(f)$.
:::

La proposizione non vale su $\mathbb{R}$: lì $x^2 + y^2$ è irriducibile e il suo insieme degli zeri è un singolo punto (@sec:avar-computing).

Ad esempio, $x^4 - y^4 = (x - y)(x + y)(x^2 + y^2)$ definisce quattro rette in $\mathbb{A}^2$ su $\mathbb{C}$, poiché $x^2 + y^2 = (x + iy)(x - iy)$. In caratteristica $2$ si ha $x^4 - y^4 = (x - y)^4$, e c'è una sola retta.

::: check chk:avar-components
1. Trova le componenti di $V(x^2y^3 - x^2y^2) \subseteq \mathbb{A}^2$, e l'ideale di questa varietà.
2. Trova le componenti di $V(xy - x, \; y^2 - y) \subseteq \mathbb{A}^2$.
3. Siano $f$ e $g$ polinomi irriducibili in $k[x, y]$ con $g \notin (f)$. Quanto grande può essere $V(f) \cap V(g)$?
:::
