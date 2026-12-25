---
title: Conteggio e costo
source: content/F2-logic/01-propositional-formulas/07-plf-counting.md
source_hash: "e4babffb"
translator: agent
reviewed_by: ""
---

Una tavola di verità di $n$ variabili ha $2^n$ righe. Questa sezione conta le funzioni di verità, le formule di una data forma e il costo del metodo di F1. L'ultimo conteggio porta ai due capitoli successivi.

## Funzioni di verità

Una *funzione di verità* di $n$ variabili è una funzione da $\{0, 1\}^n$ a $\{0, 1\}$. Ogni formula $\varphi$ con $\operatorname{var}(\varphi) \subseteq \{p_1, \dots, p_n\}$ ne definisce una: assegna a $(a_1, \dots, a_n)$ il valore $\overline{v}(\varphi)$, dove $v(p_i) = a_i$. Per la @prop:plf-coincidence i valori di $v$ sulle altre variabili non contano. La funzione di verità di $\varphi$ è la sua tavola di verità letta come funzione, e due formule sono equivalenti esattamente quando definiscono la stessa funzione di verità.

::: proposition prop:plf-truth-function-count (Il numero delle funzioni di verità)
Esistono $2^{2^n}$ funzioni di verità di $n$ variabili. Quindi le formule in $p_1, \dots, p_n$ ricadono in al massimo $2^{2^n}$ classi di formule equivalenti.
:::

::: proof
L'insieme $\{0, 1\}^n$ ha $2^n$ elementi. Una funzione da questo insieme a $\{0, 1\}$ sceglie uno dei 2 valori in ciascuno di questi $2^n$ elementi, in modo indipendente, quindi esistono $2^{2^n}$ funzioni di questo tipo. Formule equivalenti definiscono la stessa funzione, e formule che definiscono la stessa funzione sono equivalenti; quindi le classi corrispondono ad alcune delle funzioni.
:::

::: lean prop:plf-truth-function-count
:::

Per $n = 1$ ci sono 4 funzioni di verità: le costanti 0 e 1, l'identità e la negazione. Corrispondono a $\bot$, $\neg \bot$, $p$ e $\neg p$. Per $n = 2$ ce ne sono 16, tra cui le funzioni di $\wedge$, $\vee$, $\to$ e $\leftrightarrow$, e quella di «non entrambi», che F1 chiama NAND. Il Capitolo 2 dimostra che ogni funzione di verità è la funzione di qualche formula, quindi il numero delle classi è esattamente $2^{2^n}$.

La @fig:plf-truth-function-growth confronta i due conteggi su scala logaritmica. Il numero delle righe cresce come $2^n$, che lì è una retta. Il numero delle funzioni di verità cresce come $2^{2^n}$, che a sua volta è esponenziale su quella scala: per $n = 5$ ci sono più di quattro miliardi di funzioni di verità, ciascuna con una tavola di sole 32 righe.

::: figure fig:plf-truth-function-growth {fig=f2-plf-truth-function-growth width=0.5}
Il numero di righe $2^n$ di una tavola di verità e il numero di funzioni di verità $2^{2^n}$, per $n = 1, \dots, 5$, su scala logaritmica.
:::

## Contare le formule

Le formule sono infinite, anche in una sola variabile: $p$, $\neg p$, $\neg \neg p$, e così via. Sia $T_n$ il numero delle formule costruite solo con la variabile $p$ e il connettivo $\wedge$, con esattamente $n$ occorrenze di $\wedge$. Allora $T_0 = 1$, per la formula $p$, e $T_1 = 1$, per $(p \wedge p)$. Per $n = 2$ ci sono $((p \wedge p) \wedge p)$ e $(p \wedge (p \wedge p))$, quindi $T_2 = 2$.

::: proposition prop:plf-catalan (Una ricorsione per il conteggio)
$T_0 = 1$, e per $n \geq 1$,
$$ T_n = \sum_{k=0}^{n-1} T_k \, T_{n-1-k} . $$ {#eq:plf-catalan}
:::

::: proof
Una formula di questa forma con $n \geq 1$ connettivi è $(\psi \wedge \chi)$, dove $\psi$ e $\chi$ hanno la stessa forma. Se $\psi$ ha $k$ connettivi, allora $\chi$ ne ha $n - 1 - k$, e $k$ varia da 0 a $n - 1$. Per ogni $k$ ci sono $T_k$ scelte di $\psi$ e $T_{n-1-k}$ scelte di $\chi$. Scelte diverse danno formule diverse, per il @thm:plf-unique-readability: la formula determina $\psi$ e $\chi$. Quindi il conteggio è la somma.
:::

::: lean prop:plf-catalan
:::

La ricorsione dà $1, 1, 2, 5, 14, 42, 132$ per $n = 0, \dots, 6$. Questi sono i numeri di Catalan, e la forma chiusa è $T_n = \frac{1}{n+1} \binom{2n}{n}$ (@exr:plf-catalan). La dimostrazione ha usato la leggibilità unica nel passo «scelte diverse danno formule diverse». Senza di essa, la somma conterebbe letture, non stringhe. I numeri di Catalan contano i modi di mettere parentesi in $p \wedge p \wedge \dots \wedge p$, e questo è lo stesso conteggio, letto dall'altra parte.

Prendi tutti e quattro i connettivi binari e $m$ variabili. Ognuno degli $n$ nodi con un connettivo ha 4 etichette e ciascuna delle $n + 1$ foglie ha $m$ etichette. Quindi ci sono $T_n \, 4^n \, m^{n+1}$ formule con $n$ connettivi binari e senza $\neg$ né $\bot$. Il test Go del pacchetto examples/F2/formula conta le formule in $p$ e $q$ costruite con $\neg$ e $\wedge$. Per ogni numero di connettivi confronta il conteggio con una ricorsione di questo tipo (@exr:plf-count-neg-and).

## Il costo delle tavole di verità

La tavola di verità decide ogni domanda di questo capitolo. $\varphi$ è una tautologia? $\Gamma$ è soddisfacibile, per un $\Gamma$ finito? Vale $\Gamma \models \varphi$? Ogni domanda diventa una verifica di tutte le $2^n$ assegnazioni alle $n$ variabili coinvolte, per la @prop:plf-coincidence e la @prop:plf-consequence-unsat. Con un costo dell'ordine di $2^n \ell$ per una formula di lunghezza $\ell$, questo va bene per $n = 10$ e non serve a nulla per $n = 100$: $2^{100}$ è più di $10^{30}$, e nessun computer può elencare tante righe.

Le formule con centinaia di variabili sono comuni. Un circuito che somma due numeri di 64 bit ha 128 ingressi, e l'affermazione che la somma è corretta è una tautologia in quelle variabili. Ci sono due strade da percorrere, e i due capitoli successivi le seguono.

- Cerca con più cura. Molte righe di una tavola sono simili, e un buon metodo esclude molte righe insieme. Il Capitolo 2 sviluppa le forme normali e l'algoritmo DPLL, che decide la soddisfacibilità rapidamente per molte formule che si incontrano in pratica, anche se nel caso peggiore resta esponenziale.
- Dimostra invece di verificare. Una dimostrazione che $\varphi$ è una tautologia può essere molto più breve della sua tavola. Il Capitolo 3 definisce le dimostrazioni come oggetti formali, e il Capitolo 4 mostra che ogni tautologia ne ha una.

Per quanto se ne sa, nessuna delle due vie elimina il costo esponenziale in tutti i casi. Se un programma possa decidere la soddisfacibilità in tempo polinomiale nella lunghezza della formula è la questione P contro NP, che è aperta. Il Capitolo 2 espone il problema con più cura.

::: check chk:plf-counting
1. Quante funzioni di verità di 3 variabili esistono? Quante di esse prendono il valore 1 in esattamente una riga?
2. Usa l'@eq:plf-catalan per calcolare $T_4$, ed elenca le cinque formule contate da $T_3$.
3. Una formula ha 20 variabili, e ogni valutazione richiede un microsecondo. Quanto tempo richiede la sua tavola di verità?
:::
