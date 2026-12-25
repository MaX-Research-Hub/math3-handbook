---
title: I programmi come numeri
source: content/F5-computability/06-halting-problem/01-halt-indices.md
source_hash: "d3eb22cd"
translator: agent
reviewed_by: ""
---

Il Capitolo 1 ha assegnato a ogni programma a registri un numero, e a ogni numero un programma: $\#\mathrm{halt} = 0$, $\#\mathrm{inc}(r) = 2r + 1$, $\#\mathrm{dec}(r, k) = 2\pi(r, k) + 2$, e al programma $I_1, \dots, I_n$ va $\operatorname{code}(\# I_1, \dots, \# I_n)$ (@prop:rgm-numbering). Questa sezione nomina le parti di quella numerazione che il resto del volume utilizza.

::: definition def:halt-index (Indice, dominio)
Sia $f \colon \mathbb{N}^k \rightharpoonup \mathbb{N}$ calcolabile. Un numero $e$ tale che $\varphi^{(k)}_e = f$ è un **indice** di $f$. Il dominio di $\varphi_e$ è
$$ W_e = \{ x \in \mathbb{N} : \varphi_e(x) \downarrow \}, $$
l'insieme degli ingressi su cui $P_e$ si ferma.
:::

::: lean def:halt-index
:::

La @fig:halt-numbering elenca i primi venti programmi. Quasi tutti si fermano subito. $P_2$ è $\mathrm{inc}(0)$ e calcola la costante $1$, quindi $W_2 = \mathbb{N}$. Più avanti, $P_{22} = \mathrm{dec}(0, 1)$ va in ciclo su ogni ingresso, quindi $W_{22} = \emptyset$. $P_{56} = \mathrm{dec}(1, 1)$ va in ciclo esattamente quando $x = 0$, quindi $W_{56} = \{ x : x \ge 1 \}$, e $P_{3566} = \mathrm{dec}(1, 0), \mathrm{dec}(0, 2)$ si ferma solo su $0$, quindi $W_{3566} = \{ 0 \}$. I numeri crescono rapidamente con la lunghezza di un programma: il programma Add del Capitolo 1 ha sette istruzioni e un numero di $99$ cifre.

::: figure fig:halt-numbering {fig=f5-halt-numbering width=1.0}
I programmi $P_0, \dots, P_{19}$ nell'ordine dei loro numeri, con la funzione di un argomento che ciascuno calcola. Un programma si ferma quando raggiunge $\mathrm{halt}$ o un numero di istruzione che non è presente nel programma, quindi $\mathrm{dec}(0, 0)$ si ferma subito con $R_0 = 0$.
:::

Due fatti sulla numerazione sorreggono il capitolo. Le funzioni $e \mapsto P_e$ e $P \mapsto$ il suo numero sono calcolate da algoritmi, le funzioni `ProgramOf` e `ProgramCode` del Capitolo 1. E ogni funzione calcolabile compare infinite volte nella lista.

::: proposition prop:halt-padding (Lemma di riempimento)
Esiste una funzione ricorsiva primitiva $\operatorname{pad}$ tale che $\varphi^{(k)}_{\operatorname{pad}(e)} = \varphi^{(k)}_e$ e $\operatorname{pad}(e) > e$ per ogni $e$ e $k$. Quindi ogni funzione calcolabile ha infiniti indici: $e < \operatorname{pad}(e) < \operatorname{pad}(\operatorname{pad}(e)) < \cdots$.
:::

::: proof
Sia $\operatorname{pad}(e)$ il numero di $P_e$ seguito da un $\mathrm{halt}$. Se $P_e$ ha $n$ istruzioni, il nuovo programma ha $\mathrm{halt}$ come istruzione $n + 1$. Un'esecuzione di $P_e$ si ferma a un $\mathrm{halt}$ o a un numero di istruzione fuori da $1, \dots, n$, e il nuovo programma si ferma in ciascuno di questi casi, poiché l'istruzione $n + 1$ è $\mathrm{halt}$. Quindi le esecuzioni coincidono passo per passo.

Sui codici, $\operatorname{pad}$ sostituisce lo $0$ più interno di $e = 1 + \pi(a_1, 1 + \pi(a_2, \dots 1 + \pi(a_n, 0)))$ con $\operatorname{code}(0) = 1$. Poiché $\pi(m, n)$ cresce con $n$, ogni livello della nidificazione aumenta, e $\operatorname{pad}(e) > e$. La funzione è ricorsiva primitiva per la @prop:prec-coding: decodifica $e$, aggiunge $0$ e ricoda, con cicli limitati dalla lunghezza di $e$.
:::

::: lean prop:halt-padding
:::

Il Capitolo 1 chiedeva infiniti indici nell'@exr:rgm-padding; il **lemma di riempimento** aggiunge che una funzione ricorsiva primitiva li produce, e che essa cresce. Il Capitolo 8 usa questa forma nel teorema di ricorsione.

::: check chk:halt-indices
1. Quali programmi della @fig:halt-numbering calcolano la costante $0$, e quali la costante $1$?
2. Quanto vale $W_{11}$? Calcola $\operatorname{pad}(2)$.
3. Perché aggiungere $\mathrm{halt}$ all'inizio di un programma non è un modo di riempirlo?
:::
