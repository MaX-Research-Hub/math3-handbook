---
title: Algebre di Lie risolubili
source: content/A9-lie-algebras/03-nilpotent-solvable/02-nsol-solvable.md
source_hash: "1ee979e2"
translator: agent
reviewed_by: ""
---

Per sottospazi $A$ e $B$ di un'algebra di Lie $L$, $[A, B]$ è il sottospazio generato dalle parentesi $[a, b]$ con $a \in A$ e $b \in B$. Quindi $[L, L]$ è l'algebra derivata del Capitolo 1. Se $I$ e $J$ sono ideali di $L$, allora $[I, J]$ è un ideale. Infatti, per $x \in L$, $a \in I$ e $b \in J$ l'identità di Jacobi dà $[x, [a, b]] = [[x, a], b] + [a, [x, b]]$, ed entrambi i termini appartengono a $[I, J]$.

::: definition def:nsol-derived-series (Serie derivata di un'algebra di Lie)
Sia $L$ un'algebra di Lie. Poniamo $L^{(0)} = L$ e $L^{(i+1)} = [L^{(i)}, L^{(i)}]$ per $i \ge 0$. La catena $L = L^{(0)} \supseteq L^{(1)} \supseteq L^{(2)} \supseteq \dots$ è la **serie derivata di un'algebra di Lie** $L$.
:::

::: lean def:nsol-derived-series
:::

Per l'osservazione sopra e per induzione su $i$, ogni $L^{(i)}$ è un ideale di $L$. La catena decresce, poiché $L^{(1)} \subseteq L$, e se $L^{(i)} \subseteq L^{(i-1)}$ allora $L^{(i+1)} = [L^{(i)}, L^{(i)}] \subseteq [L^{(i-1)}, L^{(i-1)}] = L^{(i)}$. Inoltre $(L^{(i)})^{(j)} = L^{(i + j)}$ per ogni $i$ e $j$, per induzione su $j$. È l'analogo della serie derivata di un gruppo (@def:solv-derived-series). La @fig:nsol-derived-b3 mostra la serie di $\mathfrak{b}_3$ dall'@ex:nsol-b3-derived, con le parentesi che producono ogni termine.

::: figure fig:nsol-derived-b3 {fig=a9-nsol-derived-b3 width=0.9}
La serie derivata di $\mathfrak{b}_3$, con dimensioni $6$, $3$, $1$ e $0$. Ogni riga elenca una base di un termine, una casella per ogni vettore. Le frecce indicano le parentesi che danno la base del termine successivo: $[E_{11}, E_{12}] = E_{12}$, $[E_{22}, E_{23}] = E_{23}$ e $[E_{12}, E_{23}] = E_{13}$.
:::

::: definition def:nsol-solvable (Algebra di Lie risolubile)
Un'algebra di Lie $L$ è un'**algebra di Lie risolubile** quando $L^{(n)} = 0$ per un certo $n \ge 0$.
:::

::: lean def:nsol-solvable
:::

Un gruppo è risolubile quando possiede una serie subnormale con fattori abeliani (@def:solv-solvable), e la @prop:solv-derived-criterion mette in relazione ciò con la serie derivata. Lo stesso vale qui: $L$ è risolubile esattamente quando possiede una catena di sottoalgebre $L = L_0 \supseteq \dots \supseteq L_n = 0$, ciascuna ideale della precedente, con $[L_i, L_i] \subseteq L_{i+1}$. Infatti $L^{(i)} \subseteq L_i$ per induzione, e la serie derivata è una tale catena.

::: example ex:nsol-solvable-examples (Risolubili e non risolubili)
1. Un'algebra di Lie abeliana ha $L^{(1)} = 0$, quindi è risolubile.
2. In $\mathfrak{b}_n$, la diagonale è $0$ in ogni parentesi, come mostrato nella @sec:nsol-opening, quindi $L^{(1)} \subseteq N_1$. Per la regola dei livelli, se $L^{(i)} \subseteq N_a$ allora $L^{(i+1)} \subseteq N_{2a}$. Quindi $L^{(i)} \subseteq N_{2^{i-1}}$ per $i \ge 1$, e $N_a = 0$ quando $a \ge n$. Quindi $\mathfrak{b}_n$ è risolubile, e lo è anche la sua sottoalgebra $\mathfrak{n}_n$.
3. Il Capitolo 1 ha trovato l'algebra di Lie di dimensione $2$ con base $x, y$ e $[x, y] = y$. Qui $L^{(1)} = k y$ e $L^{(2)} = [ky, ky] = 0$, quindi $L$ è risolubile.
4. Sia $k$ di caratteristica diversa da $2$. In $\mathfrak{sl}_2$, $[h, e] = 2e$, $[h, f] = -2f$ e $[e, f] = h$, quindi $[\mathfrak{sl}_2, \mathfrak{sl}_2]$ contiene $e$, $f$ e $h$. Così $L^{(i)} = \mathfrak{sl}_2$ per ogni $i$, e $\mathfrak{sl}_2$ non è risolubile.
5. Per il Capitolo 1, $[\mathfrak{gl}_2, \mathfrak{gl}_2] = \mathfrak{sl}_2$. Quindi la serie derivata di $\mathfrak{gl}_2$ è $\mathfrak{gl}_2, \mathfrak{sl}_2, \mathfrak{sl}_2, \dots$, e $\mathfrak{gl}_2$ non è risolubile quando la caratteristica non è $2$.
:::

La parentesi è bilineare, quindi $[A, A]$ è generato dalle parentesi dei vettori di una base di $A$.

::: algorithm alg:nsol-derived-series (La serie derivata di un'algebra di Lie di matrici)
Ingressi: matrici $x_1, \dots, x_m$ in $\mathfrak{gl}_n(\mathbb{Q})$ il cui sottospazio generato $L$ è un'algebra di Lie. Uscita: le dimensioni di $L^{(0)}, L^{(1)}, \dots$, fino al primo termine che è $0$ o è uguale al termine precedente.

1. Riduci per righe le $x_j$, lette come vettori di lunghezza $n^2$, e conserva una base $B$ di $L$.
2. Forma le parentesi $[b, b']$ per tutte le coppie $b, b'$ in $B$, e riducile per righe a una base $B'$ di $[L^{(i)}, L^{(i)}]$, dove $B$ è una base di $L^{(i)}$.
3. Registra $|B'|$. Se $B'$ è vuota o $|B'| = |B|$, fermati. Altrimenti sostituisci $B$ con $B'$ e passa al passo 2.
:::

Dimensioni uguali al passo 3 significano termini uguali, poiché $L^{(i+1)} \subseteq L^{(i)}$. In quel caso la serie si ferma a un termine non nullo, e $L$ non è risolubile.

```go file=examples/A9/series/series.go region=derived-series
cur := Basis(ls)
dims := []int{len(cur)}
for len(cur) > 0 {
    next := BracketSpace(cur, cur) // L^(i+1) = [L^(i), L^(i)]
    dims = append(dims, len(next))
    if len(next) == len(cur) {
        break // L^(i+1) = L^(i)
    }
    cur = next
}
```

I test la eseguono su $\mathfrak{b}_n$ per $n = 2, \dots, 6$ e su $\mathfrak{sl}_2$.

Il risultato seguente segue il @thm:solv-closure.

::: proposition prop:nsol-solvable-closed (Sottoalgebre, quozienti ed estensioni)
Sia $L$ un'algebra di Lie.

1. Se $L$ è risolubile, allora ogni sottoalgebra di $L$ è risolubile.
2. Se $L$ è risolubile e $\varphi \colon L \to M$ è un omomorfismo di algebre di Lie, allora $\varphi(L)$ è risolubile. In particolare ogni quoziente $L/I$ è risolubile.
3. Se $I$ è un ideale di $L$ e sia $I$ sia $L/I$ sono risolubili, allora $L$ è risolubile.
4. Se $I$ e $J$ sono ideali risolubili di $L$, allora $I + J$ è un ideale risolubile di $L$.
:::

::: proof
1. Sia $K$ una sottoalgebra. Allora $K^{(0)} \subseteq L^{(0)}$, e se $K^{(i)} \subseteq L^{(i)}$ allora $K^{(i+1)} \subseteq [L^{(i)}, L^{(i)}] = L^{(i+1)}$. Quindi $K^{(n)} \subseteq L^{(n)} = 0$.
2. Poiché $\varphi[a, b] = [\varphi a, \varphi b]$ e $\varphi$ è lineare, $\varphi([A, B]) = [\varphi A, \varphi B]$ per sottospazi $A$ e $B$. Per induzione $\varphi(L)^{(i)} = \varphi(L^{(i)})$, e questo è $0$ per $i = n$. Il quoziente $L/I$ è l'immagine dell'applicazione $x \mapsto x + I$.
3. Sia $\pi \colon L \to L/I$ l'applicazione quoziente, e sia $(L/I)^{(n)} = 0$ e $I^{(m)} = 0$. Per il punto 2, $\pi(L^{(n)}) = (L/I)^{(n)} = 0$, quindi $L^{(n)} \subseteq I$. Per il punto 1 applicato alla sottoalgebra $L^{(n)}$ di $I$, $L^{(n + m)} = (L^{(n)})^{(m)} \subseteq I^{(m)} = 0$.
4. La somma $I + J$ è un ideale, poiché $[x, a + b] = [x, a] + [x, b]$. Per i teoremi di isomorfismo del Capitolo 1, $(I + J)/J$ è isomorfa a $I/(I \cap J)$, che è risolubile per il punto 2. Inoltre $J$ è un ideale risolubile di $I + J$. Quindi $I + J$ è risolubile per il punto 3.
:::

::: lean prop:nsol-solvable-closed
:::

::: pitfall
Attenzione: il punto 4 richiede ideali. In $\mathfrak{sl}_2$ le rette $k e$ e $k f$ sono sottoalgebre abeliane, quindi entrambe sono risolubili. Ma una sottoalgebra che contiene $e$ e $f$ contiene anche $h = [e, f]$, quindi la più piccola sottoalgebra che contiene entrambe le rette è $\mathfrak{sl}_2$, che non è risolubile.
:::

::: proposition prop:nsol-radical (Il radicale)
Sia $L$ un'algebra di Lie di dimensione finita. Allora $L$ possiede un ideale risolubile che contiene ogni ideale risolubile di $L$, e questo è unico.
:::

::: proof
L'ideale $0$ è risolubile, quindi esistono ideali risolubili. Poiché $L$ ha dimensione finita, possiamo scegliere un ideale risolubile $R$ di dimensione massima. Sia $S$ un ideale risolubile qualsiasi. Per la @prop:nsol-solvable-closed, punto 4, $R + S$ è un ideale risolubile. Contiene $R$ e ha dimensione al più $\dim R$, quindi $R + S = R$ e $S \subseteq R$. Se $R'$ ha la stessa proprietà, allora $R \subseteq R'$ e $R' \subseteq R$.
:::

::: lean prop:nsol-radical
:::

::: definition def:nsol-radical (Radicale di un'algebra di Lie)
L'ideale della @prop:nsol-radical è il **radicale di un'algebra di Lie** $L$, scritto $\operatorname{Rad} L$.
:::

::: lean def:nsol-radical
:::

Se $L$ è risolubile, allora $\operatorname{Rad} L = L$, come per $\mathfrak{b}_n$. Sia $k$ di caratteristica diversa da $2$. Il Capitolo 1 mostra che gli unici ideali di $\mathfrak{sl}_2$ sono $0$ e $\mathfrak{sl}_2$. Il secondo non è risolubile, quindi $\operatorname{Rad} \mathfrak{sl}_2 = 0$.

::: check chk:nsol-solvable
1. Nell'algebra di Lie con base $x, y$ e $[x, y] = y$, la retta $k x$ è un ideale? E $k y$?
2. Sia $L$ risolubile e $I$ un ideale. Quale punto della @prop:nsol-solvable-closed mostra che $I$ è risolubile?
3. Calcola $\operatorname{Rad} \mathfrak{b}_2$ e $\operatorname{Rad} \mathfrak{n}_3$.
:::
