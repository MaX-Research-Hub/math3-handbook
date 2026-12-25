---
title: Funzioni rappresentabili
source: content/F2-logic/11-incompleteness/03-inc-representable.md
source_hash: "1856fe99"
translator: agent
reviewed_by: ""
---

La @sec:inc-beta ha mostrato che le funzioni definite per ricorsione hanno grafi che una formula definisce in $\mathfrak{N}$. Per i teoremi d'incompletezza serve di più: gli assiomi di una teoria, non solo la struttura $\mathfrak{N}$, devono dimostrare i valori della funzione. Usiamo la teoria debole $\mathsf{Q}$, così che i risultati valgano per ogni teoria che la contiene.

::: definition def:inc-representable (Funzione e insieme rappresentabili)
1. Una formula $\varphi(x_1, \dots, x_k, y)$ **rappresenta** una funzione $f : \mathbb{N}^k \to \mathbb{N}$ in $\mathsf{Q}$ quando per ogni $n_1, \dots, n_k \in \mathbb{N}$,
$$ \mathsf{Q} \vdash \forall y \, \bigl( \varphi(\bar{n}_1, \dots, \bar{n}_k, y) \leftrightarrow y = \overline{f(n_1, \dots, n_k)} \bigr) . $$
Una **funzione rappresentabile** è una funzione che qualche formula rappresenta in $\mathsf{Q}$.
2. Una formula $\varphi(x_1, \dots, x_k)$ rappresenta un insieme $R \subseteq \mathbb{N}^k$ in $\mathsf{Q}$ quando per ogni $n_1, \dots, n_k$: se $(n_1, \dots, n_k) \in R$, allora $\mathsf{Q} \vdash \varphi(\bar{n}_1, \dots, \bar{n}_k)$, e altrimenti $\mathsf{Q} \vdash \neg \varphi(\bar{n}_1, \dots, \bar{n}_k)$.
:::

Una formula che rappresenta $f$ definisce anche il grafo di $f$ in $\mathfrak{N}$, perché $\mathfrak{N} \models \mathsf{Q}$. Il viceversa non vale in generale: una formula può definire il grafo in $\mathfrak{N}$ senza che $\mathsf{Q}$ dimostri nulla al riguardo. La rappresentazione richiede dimostrazioni, una per ogni ingresso.

::: example ex:inc-representable (Funzioni e insiemi rappresentabili)
1. La formula $x_1 + x_2 = y$ rappresenta l'addizione. Per il punto 1 della @prop:pa-numerals, $\mathsf{Q} \vdash \bar{n} + \bar{m} = \overline{n + m}$, e allora le regole dell'uguaglianza danno $\mathsf{Q} \vdash \forall y \, (\bar{n} + \bar{m} = y \leftrightarrow y = \overline{n + m})$. La moltiplicazione si rappresenta nello stesso modo.
2. Ogni insieme che una formula limitata definisce in $\mathfrak{N}$ è rappresentato da quella formula, per la @prop:pa-delta-zero-absolute. Quindi i numeri pari, i primi e il grafo di $\beta$ sono insiemi rappresentabili.
3. La formula $y = x_1$ rappresenta la funzione identità, e $y = \bar{7}$ rappresenta la funzione costante di valore $7$.
:::

Nel secondo esempio la formula è limitata, quindi una ricerca finita decide ogni istanza, e la dimostrazione in $\mathsf{Q}$ segue questa ricerca. Un programma che calcola una funzione esegue anch'esso una ricerca, ma i suoi cicli possono non avere limiti noti in anticipo. Il suo calcolo su un dato ingresso, però, è un oggetto finito, una successione di passi. La funzione $\beta$ codifica questa successione, e la sua esistenza è un enunciato $\Sigma_1$ vero, che $\mathsf{Q}$ dimostra. Questa è l'idea del teorema seguente. La sua dimostrazione richiede una definizione esatta di programma, che si trova in F5, *Calcolabilità*.

::: proposition prop:inc-representability (Teorema di rappresentabilità, enunciato)
1. Ogni funzione $f : \mathbb{N}^k \to \mathbb{N}$ che un programma calcola è rappresentabile in $\mathsf{Q}$.
2. Ogni insieme $R \subseteq \mathbb{N}^k$ di cui un programma decide l'appartenenza a $R$ è rappresentabile in $\mathsf{Q}$.
:::

Qui «un programma calcola $f$» significa che un programma si ferma su ogni ingresso $(n_1, \dots, n_k)$ con uscita $f(n_1, \dots, n_k)$. Va bene qualsiasi linguaggio di programmazione con numeri di dimensione arbitraria, per esempio Go. F5 mostra che le definizioni esatte abituali danno la stessa classe di funzioni, le *funzioni calcolabili*. Un insieme è *decidibile* quando un programma decide se un numero gli appartiene, ed *elencabile* quando un programma stampa esattamente i suoi elementi.

## Le funzioni di codifica sono calcolabili

Servono due funzioni della @sec:inc-numbering. Sono calcolabili, quindi la @prop:inc-representability vale anche per loro.

1. La *funzione numerale* $\mathrm{num}(n) = \ulcorner \bar{n} \urcorner$. Il numerale $\bar{n}$ è la stringa ufficiale $S S \cdots S \, 0$ con $n$ copie di $S$, quindi $\mathrm{num}(n) = \langle 13, \dots, 13, 12 \rangle$, con $n$ elementi uguali a $13$.
2. La *funzione diagonale* $\mathrm{diag}$. Per il numero di Gödel $m$ di una formula $\chi(x)$, con $x = v_0$, sia $\mathrm{diag}(m) = \ulcorner \chi(\bar{m}) \urcorner$, il numero della formula che risulta quando si mette il numerale di $m$ al posto delle occorrenze libere di $x$. Per gli altri $m$, sia $\mathrm{diag}(m) = 0$.

Un programma calcola $\mathrm{diag}$: decodifica $m$ con l'@alg:inc-decode, sostituisce le occorrenze libere di $v_0$ con il numerale $\bar{m}$, e codifica il risultato con l'@alg:inc-encode. Nessuna variabile di $\bar{m}$ può essere catturata, poiché $\bar{m}$ è un termine chiuso. Per il punto 1 della @prop:inc-representability, una formula $\mathrm{Diag}(x, y)$ rappresenta $\mathrm{diag}$ in $\mathsf{Q}$.

Anche la relazione della @prop:inc-derivation-check è decidibile, per ogni teoria $T$ il cui insieme di assiomi è decidibile. Per il punto 2 della @prop:inc-representability, una formula la rappresenta. La @sec:inc-statements usa questa formula.

::: check chk:inc-representable
1. Dimostra che la formula $x_1 \cdot x_1 = y$ rappresenta la funzione $n \mapsto n^2$ in $\mathsf{Q}$.
2. Calcola $\mathrm{num}(2)$ e il numero di Gödel della formula $\neg (x = 0)$. Quale formula ha il numero $\mathrm{diag}(\ulcorner \neg (x = 0) \urcorner)$?
3. Una formula $\varphi(x)$ definisce un insieme $R$ in $\mathfrak{N}$, e $\mathsf{Q} \vdash \varphi(\bar{n})$ per ogni $n \in R$. La formula $\varphi$ rappresenta $R$ in $\mathsf{Q}$?
:::
