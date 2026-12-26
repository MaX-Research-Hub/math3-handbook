---
title: Potenze esterne
source: content/A2-advanced-linear-algebra/12-exterior-algebra/02-wedge-powers.md
source_hash: "3d8369b8"
translator: agent
reviewed_by: ""
---

La dimostrazione della @prop:wedge-top-forms sviluppa una forma alternante sulle liste di vettori di base. Facciamo lo stesso per $k$ vettori di $F^n$ con $k < n$. Se $f$ è alternante e $k$-lineare, e $v_j = \sum_i a_{ij} e_i$ per $j = 1, \dots, k$, allora
$$ f(v_1, \dots, v_k) = \sum_{i_1, \dots, i_k} a_{i_1 1} \cdots a_{i_k k} \, f(e_{i_1}, \dots, e_{i_k}) . $$
I termini con un indice ripetuto sono 0. In ogni altro termine gli indici formano un insieme $S = \{s_1 < \dots < s_k\}$ in qualche ordine, e la parte 2 della @prop:wedge-alternating-rules li porta in ordine crescente al costo di un segno. Raccogliamo i termini con lo stesso insieme $S$. I loro coefficienti si sommano dando la somma sulle permutazioni di $S$ con i segni, che è il determinante della matrice $A_S$ di dimensione $k \times k$ formata dalle righe $s_1, \dots, s_k$ di $A = [v_1 \; \cdots \; v_k]$. Quindi
$$ f(v_1, \dots, v_k) = \sum_{S} \det(A_S) \, f(e_{s_1}, \dots, e_{s_k}) , $$ {#eq:wedge-expand}
dove $S$ varia tra i sottoinsiemi di $k$ elementi di $\{1, \dots, n\}$. Un'applicazione alternante è determinata dai suoi $\binom{n}{k}$ valori sulle liste crescenti di vettori di base. Costruiamo ora lo spazio in cui vivono queste liste di coefficienti.

::: definition def:wedge-exterior-power (Potenza esterna)
Sia $V$ uno spazio vettoriale su $F$ e $k \ge 1$. Una **potenza esterna** $\Lambda^k V$ è uno spazio vettoriale dotato di un'applicazione $k$-lineare alternante $V^k \to \Lambda^k V$, scritta $(v_1, \dots, v_k) \mapsto v_1 \wedge \dots \wedge v_k$. Gode della seguente proprietà universale: per ogni spazio vettoriale $W$ e ogni applicazione $k$-lineare alternante $f : V^k \to W$ esiste un'unica applicazione lineare $L : \Lambda^k V \to W$ tale che
$$ L(v_1 \wedge \dots \wedge v_k) = f(v_1, \dots, v_k) \quad \text{per ogni } v_1, \dots, v_k \in V . $$
Poniamo $\Lambda^0 V = F$ e $\Lambda^1 V = V$. Gli elementi di $\Lambda^k V$ si chiamano $k$-vettori, e gli elementi $v_1 \wedge \dots \wedge v_k$ sono i prodotti esterni di $k$ vettori.
:::

::: lean def:wedge-exterior-power
:::

Come nel @thm:tp-universal, due potenze esterne sono isomorfe per esattamente un isomorfismo che manda prodotti esterni in prodotti esterni, quindi possiamo parlare della potenza esterna.

::: proposition prop:wedge-construction (Costruzione di $\Lambda^k V$) {lean="none: Mathlib builds the exterior power inside the exterior algebra, not as this quotient of the tensor power"}
Sia $A_k$ il sottospazio di $V^{\otimes k} = V \otimes \dots \otimes V$ generato dai tensori $v_1 \otimes \dots \otimes v_k$ con $v_i = v_j$ per un certo $i \ne j$. Lo spazio quoziente $V^{\otimes k} / A_k$, con $v_1 \wedge \dots \wedge v_k$ definito come la classe di $v_1 \otimes \dots \otimes v_k$, è una potenza esterna di $V$.
:::

::: proof
La composizione di $(v_1, \dots, v_k) \mapsto v_1 \otimes \dots \otimes v_k$ con l'applicazione quoziente $\pi$ è $k$-lineare e alternante, poiché un tensore con due fattori uguali appartiene ad $A_k$. Un'applicazione alternante $f$ induce un'applicazione lineare $\tilde L$ su $V^{\otimes k}$ per la proprietà universale del prodotto tensoriale. Questa è 0 sui tensori che generano $A_k$, quindi il @thm:quo-universal fornisce $L$ sul quoziente. I prodotti esterni generano il quoziente, quindi $L$ è unica. L'@exr:wedge-symmetric-construction espone lo stesso ragionamento per le applicazioni simmetriche.
:::

Il prodotto esterno è lineare in ogni vettore e alternante, quindi valgono per esso le regole della @prop:wedge-alternating-rules. In particolare $v \wedge u = -u \wedge v$, $v \wedge v = 0$, e un prodotto esterno di vettori linearmente dipendenti è 0. Con queste regole, ogni prodotto esterno di vettori di base è $0$ oppure $\pm e_{s_1} \wedge \dots \wedge e_{s_k}$ con $s_1 < \dots < s_k$. Per un insieme $S = \{s_1 < \dots < s_k\}$ poniamo
$$ e_S = e_{s_1} \wedge e_{s_2} \wedge \dots \wedge e_{s_k} , $$
e $e_{\emptyset} = 1 \in \Lambda^0 V$. Per esempio $e_3 \wedge e_1 \wedge e_2 = -e_1 \wedge e_3 \wedge e_2 = e_1 \wedge e_2 \wedge e_3$: si mettono i fattori in ordine crescente e si contano gli scambi.

::: theorem thm:wedge-basis (Base della potenza esterna)
Siano $e_1, \dots, e_n$ una base di $V$ e $0 \le k \le n$. I $\binom{n}{k}$ elementi $e_S$, uno per ogni sottoinsieme $S$ di $\{1, \dots, n\}$ con $k$ elementi, formano una base di $\Lambda^k V$. Quindi $\dim \Lambda^k V = \binom{n}{k}$, e $\Lambda^k V = 0$ per $k > n$. In questa base, per vettori $v_1, \dots, v_k$ con matrice delle coordinate $A = [v_1 \; \cdots \; v_k]$,
$$ v_1 \wedge \dots \wedge v_k = \sum_{S} \det(A_S) \, e_S . $$ {#eq:wedge-coords}
:::

::: proof
L'applicazione $(v_1, \dots, v_k) \mapsto v_1 \wedge \dots \wedge v_k$ è alternante, quindi l'@eq:wedge-expand si applica ad essa con $f(e_{s_1}, \dots, e_{s_k}) = e_S$. Si ottiene così l'@eq:wedge-coords. I prodotti esterni generano $\Lambda^k V$, e ogni prodotto esterno è una combinazione degli $e_S$, quindi gli $e_S$ generano. Per $k > n$ non esiste alcun sottoinsieme di $k$ elementi, e $\Lambda^k V = 0$.

Per l'indipendenza, fissiamo un insieme $T$ con $k$ elementi. Il minore $\det(A_T)$ sulle righe $T$ è $k$-lineare e alternante in $v_1, \dots, v_k$, quindi induce un funzionale lineare $L_T$ su $\Lambda^k V$. Per $v_j = e_{s_j}$, la matrice $A_T$ è l'identità se $S = T$, e ha una riga nulla se $S \ne T$. Quindi $L_T(e_S)$ vale 1 per $S = T$ e 0 altrimenti. Se $\sum_S c_S e_S = 0$, applichiamo $L_T$ per ottenere $c_T = 0$, per ogni $T$.
:::

::: lean thm:wedge-basis
:::

I coefficienti nell'@eq:wedge-coords hanno un significato in $\mathbb{R}^n$. Per $k = 2$, il coefficiente di $e_i \wedge e_j$ è $u_i v_j - u_j v_i$, l'area orientata del parallelogramma sui vettori $(u_i, u_j)$ e $(v_i, v_j)$ del piano. Quel parallelogramma è la proiezione del parallelogramma generato da $u$ e $v$ sul piano delle coordinate $i$ e $j$.

::: example ex:wedge-r3 (Un prodotto esterno in $\mathbb{R}^3$)
Siano $u = (1, 2, 0)$ e $v = (0, 1, 3)$. La matrice $A = [u \; v]$ ha righe $(1, 0)$, $(2, 1)$, $(0, 3)$, e i suoi tre minori $2 \times 2$ danno
$$ u \wedge v = \det \begin{bmatrix} 1 & 0 \\ 2 & 1 \end{bmatrix} e_1 \wedge e_2 + \det \begin{bmatrix} 1 & 0 \\ 0 & 3 \end{bmatrix} e_1 \wedge e_3 + \det \begin{bmatrix} 2 & 1 \\ 0 & 3 \end{bmatrix} e_2 \wedge e_3 = e_1 \wedge e_2 + 3\, e_1 \wedge e_3 + 6\, e_2 \wedge e_3 . $$
La @fig:wedge-projections mostra le tre proiezioni. La @sec:wedge-volume mostra che l'area del parallelogramma stesso è $\sqrt{1^2 + 3^2 + 6^2} = \sqrt{46}$.
:::

::: figure fig:wedge-projections {fig=a2-wedge-projections width=1}
Il parallelogramma generato da $u = (1, 2, 0)$ e $v = (0, 1, 3)$, tratteggiato, e le sue proiezioni sui tre piani coordinati. Le proiezioni hanno per area 1, 3 e 6, i coefficienti di $u \wedge v$ su $e_1 \wedge e_2$, $e_1 \wedge e_3$ e $e_2 \wedge e_3$.
:::

Le dimensioni $\binom{n}{k}$ formano una riga del triangolo di Pascal, e la loro somma è $2^n$, il numero dei sottoinsiemi di $\{1, \dots, n\}$. La @fig:wedge-subsets mostra la base per $n = 3$. I due estremi $\Lambda^0 V = F$ e $\Lambda^n V$ sono rette.

::: figure fig:wedge-subsets {fig=a2-wedge-subsets width=1}
(a) Gli elementi della base $e_S$ per $V = F^3$, uno per ogni sottoinsieme $S$ di $\{1, 2, 3\}$, disposti per righe secondo la cardinalità di $S$. Un segmento unisce $e_S$ a $e_T$ quando $T$ ha un elemento in più di $S$. Le righe hanno $1, 3, 3, 1$ elementi. (b) Le dimensioni $\binom{n}{k}$ per $n = 0, \dots, 6$; la riga $n = 3$ è quella di (a), e i numeri a destra sono le somme $2^n$.
:::

::: pitfall pit:wedge-not-every (Non ogni $k$-vettore è un prodotto esterno)
Un elemento di $\Lambda^k V$ è una somma di prodotti esterni, e non è per forza un singolo prodotto esterno. In $\Lambda^2 F^4$ l'elemento $e_1 \wedge e_2 + e_3 \wedge e_4$ non è $u \wedge v$ per nessuna coppia $u, v$: il @thm:wedge-decomposable fornisce un criterio. Per $k = 1$ e per $k = n - 1$, ogni elemento è un prodotto esterno (@exr:wedge-n-minus-one).
:::

::: check chk:wedge-powers
1. Scrivi $(e_1 - e_3) \wedge (2e_1 + e_2 + e_3)$ nella base $e_1 \wedge e_2$, $e_1 \wedge e_3$, $e_2 \wedge e_3$ di $\Lambda^2 F^3$.
2. Quali sono le dimensioni di $\Lambda^k F^5$ per $k = 0, \dots, 5$?
3. Scrivi $e_4 \wedge e_2 \wedge e_1 \wedge e_3$ come $\pm e_1 \wedge e_2 \wedge e_3 \wedge e_4$.
:::
