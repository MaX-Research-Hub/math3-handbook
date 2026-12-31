---
title: Esercizi
source: content/T1-elementary-number-theory/03-quadratic-residues/exercises.md
source_hash: "226dd602"
translator: agent
reviewed_by: ""
---

::: exercise exr:qres-list {level=1}
Elenca i residui quadratici modulo 11, 19 e 23, e verifica che ogni elenco abbia $(p - 1)/2$ elementi. Per quali di questi primi è $-1$ un residuo?
:::

::: exercise exr:qres-euler-compute {level=1}
Usa il criterio di Eulero per calcolare $\left(\frac{3}{17}\right)$, $\left(\frac{5}{19}\right)$, $\left(\frac{6}{23}\right)$ e $\left(\frac{-2}{13}\right)$. Calcola ogni potenza con l'elevamento al quadrato ripetuto.
:::

::: exercise exr:qres-solve-11 {level=1}
Risolvi $x^2 \equiv 5 \pmod{11}$ con la @prop:qres-root-3-mod-4. Dimostra che $x^2 \equiv 7 \pmod{11}$ non ha soluzioni.
:::

::: exercise exr:qres-gauss-count {level=1}
Usa il lemma di Gauss per calcolare $\left(\frac{3}{13}\right)$ e $\left(\frac{7}{13}\right)$. Dai il numero $\mu$ in ogni caso.
:::

::: exercise exr:qres-three-table {level=2}
Dalla @fig:qres-pattern o da una tabella, trova i primi $5 \leq p < 50$ con $\left(\frac{3}{p}\right) = 1$. Indovina una regola in termini di $p$ modulo 12. Il Capitolo 4 dimostra la regola.
:::

::: exercise exr:qres-8k7 {level=2}
Siano $p_1, \dots, p_r$ primi $\equiv 7 \pmod 8$, e sia $N = (p_1 \cdots p_r)^2 - 2$. Dimostra che ogni fattore primo $q$ di $N$ soddisfa $q \equiv \pm 1 \pmod 8$, e che almeno uno soddisfa $q \equiv 7 \pmod 8$. Deduci che ci sono infiniti primi $\equiv 7 \pmod 8$.
:::

::: exercise exr:qres-product {level=2}
Sia $p$ un primo dispari. Dimostra che il prodotto dei residui quadratici tra $1, \dots, p - 1$ è $\equiv (-1)^{(p+1)/2} \pmod p$. Qual è il prodotto dei non residui? Verifica i due risultati per $p = 7$ e $p = 13$.
:::

::: exercise exr:qres-lift-7 {level=2}
Risolvi $x^2 \equiv 2 \pmod 7$, e solleva le soluzioni a $x^2 \equiv 2 \pmod{49}$ e $x^2 \equiv 2 \pmod{343}$ come nella @sec:qres-mod-n.
:::

::: exercise exr:qres-quadratic-congruence {level=2}
Risolvi $2x^2 + 3x + 4 \equiv 0 \pmod{13}$ completando il quadrato. Trova il numero di soluzioni di $x^2 \equiv 49 \pmod{120}$ con la @prop:qres-mod-n-count.
:::

::: exercise exr:qres-three-by-gauss {level=3}
Sia $p > 3$ un primo. Dimostra che il numero $\mu$ del lemma di Gauss per $a = 3$ è $\lfloor p/3 \rfloor - \lfloor p/6 \rfloor$. Deduci che $\left(\frac{3}{p}\right) = 1$ esattamente quando $p \equiv \pm 1 \pmod{12}$.
:::

::: exercise exr:qres-minus-three {level=3}
Sia $p > 3$ un primo.

1. Dimostra che $\left(\frac{-3}{p}\right) = 1$ esattamente quando esiste un elemento invertibile $x$ di ordine 3 modulo $p$. Usa $(2x + 1)^2 = 4(x^2 + x + 1) - 3$.
2. Deduci che $\left(\frac{-3}{p}\right) = 1$ esattamente quando $p \equiv 1 \pmod 6$.
3. Con $N = (2 p_1 \cdots p_r)^2 + 3$, mostra che ci sono infiniti primi $\equiv 1 \pmod 6$.
:::

::: exercise exr:qres-consecutive {level=3}
Sia $p$ un primo dispari. Dimostra che il numero di $a$ con $1 \leq a \leq p - 2$ tali che $a$ e $a + 1$ sono tutti e due residui è $\bigl(p - 4 - \left(\frac{-1}{p}\right)\bigr)/4$. Parti dalla somma di $\bigl(1 + \left(\frac{a}{p}\right)\bigr)\bigl(1 + \left(\frac{a+1}{p}\right)\bigr)$, e usa la @prop:qres-quadratic-sum per $\sum_a \left(\frac{a(a+1)}{p}\right)$.
:::

::: exercise exr:qres-five-mod-eight {level=3}
Sia $p \equiv 5 \pmod 8$ un primo e $a$ un residuo modulo $p$. Dimostra che $a^{(p-1)/4} \equiv \pm 1$. Se è $+1$, mostra che $x = a^{(p+3)/8}$ risolve $x^2 \equiv a$. Se è $-1$, mostra che $x = 2a (4a)^{(p-5)/8}$ lo risolve, con $\left(\frac{2}{p}\right) = -1$. Risolvi $x^2 \equiv 10 \pmod{13}$ in questo modo.
:::

::: exercise exr:qres-mod-n-count {level=3}
Sia $n > 2$. Dimostra che $x^2 \equiv 1 \pmod n$ ha esattamente due soluzioni se e solo se $n$ è 4, $p^k$ oppure $2 p^k$ con $p$ primo dispari. Confronta con l'elenco dei moduli che hanno una radice primitiva nel Capitolo 2.
:::

::: exercise exr:qres-gauss-two {level=4 source=gauss1801}
Gauss non aveva il lemma di Gauss quando dimostrò per la prima volta che 2 è un non residuo modulo i primi $p \equiv \pm 3 \pmod 8$ [@gauss1801]. Usò un ragionamento del tipo seguente. Supponi che $p$ sia il più piccolo primo $\equiv \pm 3 \pmod 8$ per cui 2 è un residuo.

1. Dimostra che $x^2 - 2 = pm$ per un $x$ dispari con $0 < x < p$ e un $0 < m < p$.
2. Dimostra che $m \equiv \pm 3 \pmod 8$ e che $m$ ha un fattore primo $q \equiv \pm 3 \pmod 8$ con $q < p$.
3. Concludi che 2 è un residuo modulo $q$, in contraddizione con la scelta di $p$.
:::

::: exercise exr:qres-burgess {level=4 source=burgess1957}
Questo esercizio spiega l'idea alla base delle stime di Vinogradov e Burgess.

1. Sia $y < n_p$. Mostra che ogni numero minore di $p$ i cui fattori primi sono tutti al più $y$ è un residuo.
2. Per $p = 366791$, ogni primo fino a 41 è un residuo. Conta i numeri minori di $p$ i cui fattori primi sono tutti al più 41, e confronta con i $(p - 1)/2$ residui.
3. Supponi due fatti: $\bigl| \sum_{n \leq x} \left(\frac{n}{p}\right) \bigr| < \sqrt{p} \ln p$ (la disuguaglianza di Pólya-Vinogradov), e che il numero di $n \leq x$ con un fattore primo in $(x^{1/u}, x]$ è circa $x \ln u$ per $1 \leq u \leq 2$. Sia $n_p > x^{1/u}$ con $u < \sqrt{e}$. Mostra che $\sum_{n \leq x} \left(\frac{n}{p}\right)$ è almeno circa $(1 - 2 \ln u) x$. Deduci la stima di Vinogradov: $n_p < p^{c}$ per ogni $c > 1/(2\sqrt{e})$ e $p$ sufficientemente grande.
:::

::: exercise exr:qres-least-nonresidue-compute {level=2 compute=true}
Con la funzione `LeastNonresidue` del pacchetto `qres`, calcola $n_p$ per ogni primo dispari $p < 10^6$. Quale primo ha il valore massimo di $n_p$? Elenca i primi per cui $n_p$ stabilisce un nuovo record. Per quale frazione dei primi vale $n_p = 2$, e qual è la media di $n_p$? Confronta il valore massimo con $\sqrt{p} + 1$ e con $2 (\ln p)^2$.
:::
