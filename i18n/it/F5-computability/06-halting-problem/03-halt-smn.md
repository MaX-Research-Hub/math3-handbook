---
title: Il teorema s-m-n
source: content/F5-computability/06-halting-problem/03-halt-smn.md
source_hash: "71bb5cd9"
translator: agent
reviewed_by: ""
---

Il programma universale prende un programma come ingresso. Il **teorema s-m-n** va nella direzione opposta: fissa alcuni ingressi di un programma e restituisce un nuovo programma, calcolato a partire dal precedente. Insieme, i due permettono di costruire programmi da altri programmi mediante un calcolo sui loro numeri. Questo è lo strumento alla base di ogni riduzione nel resto del volume.

::: theorem thm:halt-smn (Teorema s-m-n)
Per ogni $m, n \ge 1$ esiste una funzione ricorsiva primitiva $s^m_n \colon \mathbb{N}^{m + 1} \to \mathbb{N}$ tale che per ogni $e$, ogni $a \in \mathbb{N}^m$ e ogni $y \in \mathbb{N}^n$,
$$ \varphi^{(n)}_{s^m_n(e, a)}(y) \simeq \varphi^{(m + n)}_e(a, y). $$ {#eq:halt-smn}
:::

::: lean thm:halt-smn
:::

Il programma $P_{s^m_n(e, a)}$ è $P_e$ con i suoi primi $m$ ingressi fissati a $a$. È costruito in tre parti.

::: algorithm alg:halt-smn (Fissare i primi ingressi)
1. ingressi: un programma $P$ con $p$ istruzioni, $n$ e $a_1, \dots, a_m$
2. $z \leftarrow$ uno più del massimo tra $m + n$ e i registri che $P$ nomina; $Q \leftarrow$ il programma vuoto
3. per $i = n, n - 1, \dots, 1$: con $s$ la lunghezza di $Q$ più uno, aggiungere $\mathrm{dec}(i, s + 3)$, $\mathrm{inc}(i + m)$, $\mathrm{dec}(z, s)$
4. per $j = 1, \dots, m$: aggiungere $a_j$ copie di $\mathrm{inc}(j)$
5. $h \leftarrow$ la lunghezza di $Q$; aggiungere le istruzioni di $P$, con ogni destinazione di salto $k \ge 1$ di un $\mathrm{dec}$ sostituita con $k + h$
6. restituire $Q$
:::

Il blocco del passo 3 sposta $R_i$ in $R_{i + m}$: il test $\mathrm{dec}(i, s + 3)$ sottrae un'unità oppure esce dal blocco, e $\mathrm{dec}(z, s)$ è «vai a $s$», poiché nulla aumenta $R_z$. I blocchi vengono eseguiti da $i = n$ verso il basso, così $R_{i + m}$ è vuoto quando $R_i$ vi viene spostato. Il passo 4 scrive $a$ in $R_1, \dots, R_m$, e il passo 5 esegue $P$, con i suoi salti spostati della lunghezza $h$ del prefisso. Un salto a $0$ resta a $0$ e un salto oltre la fine di $P$ resta oltre la fine di $Q$, quindi $Q$ si ferma esattamente dove lo fa $P$. La funzione Go `Smn` costruisce $Q$.

La @fig:halt-smn mostra Add con il suo primo ingresso fissato a $2$. I test del pacchetto verificano l'@eq:halt-smn per Add, Mult, Monus e Rem, e per ogni $e < 5000$ con $(m, n) = (2, 1)$ e $(1, 2)$ su ingressi fino a $2$.

::: figure fig:halt-smn {fig=f5-halt-smn width=1.0}
A sinistra, il programma Add. A destra, $s^1_1(e_{\mathrm{Add}}, 2)$: un blocco che sposta $R_1$ in $R_2$ con $R_4$ come registro vuoto, due istruzioni $\mathrm{inc}(1)$, e Add con ogni salto spostato di $5$. Le frecce indicano i salti. Sull'ingresso $y$ calcola $2 + y$.
:::

::: proof (del @thm:halt-smn)
Per il ragionamento sopra, il programma $Q$ dell'@alg:halt-smn con ingresso $y$ raggiunge l'istruzione $h + 1$ con $a$ in $R_1, \dots, R_m$, $y$ in $R_{m + 1}, \dots, R_{m + n}$ e ogni altro registro uguale a $0$. Da lì si esegue come $P_e$ su $(a, y)$, quindi calcola $\varphi^{(m + n)}_e(a, y)$. Sia $s^m_n(e, a)$ il numero di $Q$ per cui $P = P_e$.

Resta da vedere che $s^m_n$ è ricorsiva primitiva. Per la @prop:prec-coding, $z$ è un massimo limitato sugli elementi di $e$, come nel @thm:murec-step-primitive. Il numero della $\ell$-esima istruzione di $Q$ è dato da casi ricorsivi primitivi in $\ell$. È una funzione ricorsiva primitiva di $\ell$, $m$, $n$ e $z$ nel passo 3, $2j + 1$ nel passo 4, e nel passo 5 l'elemento $\operatorname{entry}(e, \ell - h)$ con la sua destinazione di salto spostata. Il numero di $Q$ è quindi costruito mediante una ricorsione dall'ultima delle sue $3n + \sum a_j + \operatorname{lh}(e)$ istruzioni alla prima (@thm:prec-closure).
:::

Mathlib ha il caso $m = n = 1$ per i suoi codici, con coppie al posto di più ingressi. `Nat.Partrec.Code.curry c n` è un codice la cui funzione manda $x$ nel valore di `c` sulla coppia `Nat.pair n x`, e `Nat.Partrec.Code.smn` afferma che esiste un `f` calcolabile che lo fa per tutti i codici.

Il teorema viene usato con uno stesso schema, più volte. Per dimostrare che una funzione $g(a)$ che ha per valori numeri di programmi è calcolabile, si scrive un programma con $m + n$ ingressi che, su $(a, y)$, faccia ciò che $P_{g(a)}$ deve fare su $y$; sia $e$ il suo numero; allora $g(a) = s^m_n(e, a)$. Per esempio, se $P_e$ su $(a, y)$ esegue $\Phi(a, a)$ e poi restituisce $0$, allora $P_{g(a)}$ con $g(a) = s^1_1(e, a)$ si ferma su ogni $y$ se $\varphi_a(a) \downarrow$, e su nessun $y$ altrimenti. Il Capitolo 7 costruisce le sue riduzioni in questo modo.

::: check chk:halt-smn
1. Scrivi il programma $s^1_1(e_{\mathrm{Add}}, 0)$. Quante istruzioni ha?
2. Perché i blocchi del passo 3 vengono eseguiti da $i = n$ a $1$? Trova un ingresso per cui l'ordine $i = 1, \dots, n$ non funziona, con $m = 1$ e $n = 2$.
3. Sia $P_e$ un programma che calcola $x \cdot y$. Quale funzione calcola $s^1_1(e, 3)$?
:::
