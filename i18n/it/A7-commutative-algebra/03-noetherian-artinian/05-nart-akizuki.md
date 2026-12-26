---
title: Artiniano equivale a noetheriano di dimensione 0
source: content/A7-commutative-algebra/03-noetherian-artinian/05-nart-akizuki.md
source_hash: "c128ce37"
translator: agent
reviewed_by: ""
---

Le due implicazioni del teorema principale si basano su un lemma, che riguarda una catena di ideali i cui fattori sono spazi vettoriali. Uno spazio vettoriale $V$ su un campo di dimensione infinita ha una catena crescente e una catena decrescente di sottospazi che non terminano mai. Basta scegliere vettori indipendenti $v_1, v_2, \dots$ e prendere i sottospazi generati da $v_1, \dots, v_n$ e da $v_{n + 1}, v_{n + 2}, \dots$. Quando $\dim V = n$ è finito, $V$ ha lunghezza $n$ (@prop:flen-vector-space). Quindi uno spazio vettoriale soddisfa una delle due condizioni sulle catene esattamente quando la sua dimensione è finita.

::: lemma lem:nart-chain-length (Un prodotto di ideali massimali uguale a zero)
Sia $A$ un anello con ideali massimali $\mathfrak{m}_1, \dots, \mathfrak{m}_n$, non necessariamente distinti, tali che $\mathfrak{m}_1 \mathfrak{m}_2 \cdots \mathfrak{m}_n = 0$. Allora $A$ è noetheriano esattamente quando è artiniano, e in tal caso $A$ ha lunghezza finita.
:::

::: proof
Poniamo $I_0 = A$ e $I_j = \mathfrak{m}_1 \cdots \mathfrak{m}_j$, così che
$$ A = I_0 \supseteq I_1 \supseteq \dots \supseteq I_n = 0 . $$ {#eq:nart-chain}
Il fattore $V_j = I_{j - 1}/I_j$ è un $A$-modulo annullato da $\mathfrak{m}_j$, quindi è uno spazio vettoriale sul campo $A/\mathfrak{m}_j$. I suoi $A$-sottomoduli sono i suoi sottospazi, quindi $V_j$ è un $A$-modulo noetheriano esattamente quando è artiniano, cioè esattamente quando la sua dimensione è finita. Per la @prop:flen-extension, applicata a $I_j \subseteq I_{j - 1}$ per $j = n, n - 1, \dots, 1$, l'anello $A$ è noetheriano esattamente quando lo è ogni $V_j$. Allo stesso modo $A$ è artiniano esattamente quando lo è ogni $V_j$. Quindi le due condizioni coincidono. Un modulo noetheriano e artiniano ha lunghezza finita (@thm:flen-finite-length).
:::

::: lean lem:nart-chain-length
:::

Per $\mathbb{Z}/12$ la catena dell'@eq:nart-chain con $\mathfrak{m}_1 = \mathfrak{m}_2 = (2)$ e $\mathfrak{m}_3 = (3)$ è l'@eq:nart-chain-z12 letta dall'alto. I suoi fattori sono $\mathbb{Z}/2$, $\mathbb{Z}/2$, $\mathbb{Z}/3$, ciascuno di dimensione $1$ sul proprio campo. Per $k[x]/(x^3)$ la catena è $A \supseteq (x) \supseteq (x^2) \supseteq 0$, una serie di composizione con tre fattori uguali a $k$ (@fig:nart-length).

::: figure fig:nart-length {fig=a7-nart-length width=0.65}
Una serie di composizione di $A = k[x]/(x^3)$. Ogni casella è un ideale con una base di monomi, e ogni freccia elimina un monomio. Quindi ogni fattore è una copia di $k$, e $\ell(A) = 3$.
:::

::: theorem thm:nart-akizuki (Teorema di Akizuki)
Un anello $A$ è artiniano esattamente quando è noetheriano e ogni ideale primo di $A$ è massimale. Per $A \neq 0$ la seconda condizione dice che $\dim A = 0$.
:::

::: proof
Sia $A$ artiniano. Ogni ideale primo è massimale per la @prop:nart-primes-maximal. Per il @cor:nart-artinian-radical esistono un numero finito di ideali massimali con $(\mathfrak{m}_1 \cdots \mathfrak{m}_r)^N = 0$. Questo è un prodotto di $rN$ ideali massimali uguale a $0$, quindi $A$ è noetheriano per il @lem:nart-chain-length.

Viceversa, sia $A \neq 0$ noetheriano con ogni ideale primo massimale. Per la @sec:prsp-noetherian, $A$ ha un numero finito di ideali primi minimali $\mathfrak{m}_1, \dots, \mathfrak{m}_r$, e sono massimali. Ogni ideale massimale contiene un ideale primo minimale per la @prop:prsp-minimal-exist, quindi è uno dei $\mathfrak{m}_i$. Con $I = 0$, l'@eq:prsp-radical-minimal dà $\operatorname{nil}(A) = \mathfrak{m}_1 \cap \dots \cap \mathfrak{m}_r$. È nilpotente per la @prop:nart-radical-power, diciamo $\operatorname{nil}(A)^N = 0$. Allora $(\mathfrak{m}_1 \cdots \mathfrak{m}_r)^N = 0$, e il @lem:nart-chain-length mostra che $A$ è artiniano.
:::

::: lean thm:nart-akizuki
:::

Così manteniamo la promessa della @sec:noeth-artinian: un anello artiniano è noetheriano. Per la prima metà della dimostrazione si può anche citare il teorema di Hopkins-Levitzki di A6, che vale per anelli non commutativi (@thm:jrad-hopkins-levitzki). Dà di più: un anello artiniano ha lunghezza finita come modulo su sé stesso, e lo stesso vale per ogni modulo finitamente generato su di esso.

La seconda metà non vale per anelli non commutativi. La prima algebra di Weyl su $\mathbb{Q}$ è noetheriana e semplice, quindi $(0)$ è il suo unico ideale primo ed è massimale, ma non è artiniana. La seconda metà non vale nemmeno senza la condizione noetheriana. L'anello $k[x_1, x_2, \dots]/(x_1^2, x_2^2, \dots)$ ha dimensione $0$ e non è artiniano.

::: example ex:nart-akizuki-tests (Verifiche con il teorema)
1. $k[x, y]/(x^2, xy)$ è noetheriano. I suoi ideali primi contengono $x$, quindi corrispondono agli ideali primi di $k[y]$, e $(x) \subsetneq (x, y)$ è una catena di lunghezza $1$. Quindi non è artiniano. È la retta con un punto immerso dell'@ex:prsp-embedded (@exr:nart-embedded).
2. $\mathbb{Z}[x]/(4, x^2)$ è noetheriano, e i suoi ideali primi contengono $2$ e $x$, quindi $(2, x)$ è il suo unico ideale primo. Quindi è artiniano, con $16$ elementi.
3. $(\mathbb{Z}/12)[x]$ è noetheriano, e $(2) \subsetneq (2, x)$ è una catena di ideali primi. Quindi la sua dimensione è almeno $1$, e non è artiniano.
:::

::: check chk:nart-akizuki
1. Scrivi la catena dell'@eq:nart-chain per $\mathbb{Z}/360$ e i suoi fattori.
2. $\mathbb{Z}_{(p)}/(p^n)$ è artiniano? Qual è la sua lunghezza?
3. Quale passo della dimostrazione del @thm:nart-akizuki non vale per $k[x_1, x_2, \dots]/(x_1^2, x_2^2, \dots)$?
:::
