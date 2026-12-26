---
title: Ogni spazio ha una base
source: content/A2-advanced-linear-algebra/01-vector-spaces/04-fld-zorn.md
source_hash: "3f906c04"
translator: agent
reviewed_by: ""
---

In uno spazio di dimensione finita A1 ha costruito una base passo dopo passo (@thm:basis-exists). Si parte da una lista indipendente e si aggiunge un vettore esterno al suo sottospazio generato finché ce n'è uno. Il lemma di scambio arresta il processo dopo un numero finito di passi. In $F^{\mathbb{N}}$ oppure in $\mathbb{R}$ su $\mathbb{Q}$ il processo può non arrestarsi, e nessuna lista di passi, nemmeno infinita, è sicura di raggiungere una base. Serve un principio che salti direttamente alla fine. Quel principio è il lemma di Zorn.

## Catene e lemma di Zorn

Richiamiamo dal Capitolo 6 di F1 l'idea di [[partial-order>|ordine parziale]] $\le$ su un insieme $P$ (@def:partial-order) e di [[upper-bound>|maggiorante]] di un sottoinsieme (@def:upper-bound). Un [[maximal-element>|elemento massimale]] di $P$ è un elemento $m$ per cui non esiste alcun $x$ in $P$ tale che $m < x$ (@def:maximal-element). I nostri ordini parziali saranno costituiti da famiglie di sottoinsiemi di $V$, ordinati per inclusione.

::: definition def:fld-chain (Catena)
Una **catena** in un insieme parzialmente ordinato $P$ è un sottoinsieme $C$ di $P$ in cui due elementi qualsiasi sono confrontabili: per $x$, $y$ in $C$, $x \le y$ oppure $y \le x$.
:::

::: lean def:fld-chain
:::

Per insiemi ordinati per inclusione, una catena è una famiglia di insiemi di cui due qualsiasi sono annidati, uno dentro l'altro. Gli insiemi $S_n = \{1, x, \dots, x^{n - 1}\}$ di $F[x]$ formano una catena, disegnata nella @fig:fld-zorn-chain. L'unione di una catena di insiemi è un maggiorante della catena, poiché contiene ogni suo membro.

::: figure fig:fld-zorn-chain {fig=a2-fld-zorn-chain width=0.95}
Una catena di insiemi indipendenti $S_1 \subseteq S_2 \subseteq S_3 \subseteq \cdots$ in $F[x]$, e la sua unione. L'insieme finito $\{1, x^2, x^3\}$ dell'unione, cerchiato, è già contenuto nel membro $S_4$. Poiché $S_4$ è indipendente, lo è anche l'insieme finito. Ecco perché l'unione di una catena di insiemi indipendenti è indipendente.
:::

::: theorem thm:fld-zorn (Lemma di Zorn)
Sia $P$ un insieme parzialmente ordinato non vuoto in cui ogni catena ha un maggiorante in $P$. Allora $P$ ha un elemento massimale.
:::

::: lean thm:fld-zorn
:::

Non dimostriamo il **lemma di Zorn**. È equivalente all'assioma di scelta, che F1, Sezione 10.8 enuncia (@rem:card-axiom-of-choice), e noi lo prendiamo come assioma, come fa la maggior parte della matematica. Per un $P$ finito il lemma è facile: si parte da un punto qualsiasi e si sale finché si può. Per un $P$ infinito la salita può continuare all'infinito, e il lemma afferma comunque che qualche elemento non sta sotto alcun altro. Non fornisce alcun metodo per trovarlo.

## Ogni spazio ha una base

Una base è un insieme indipendente massimale. Se un insieme indipendente $S$ non genera $V$, allora si può aggiungere un vettore $v$ esterno al suo sottospazio generato, e $S \cup \{v\}$ è ancora indipendente (A1, la @prop:add-vector, la cui dimostrazione usa una combinazione finita alla volta). Quindi un insieme indipendente che non è contenuto in alcun insieme indipendente più grande deve generare. Il lemma di Zorn garantisce l'esistenza di un tale insieme massimale.

::: theorem thm:fld-basis-exists (Esistenza delle basi)
Sia $V$ uno spazio vettoriale.

1. Ogni insieme indipendente $S$ in $V$ è parte di una base di $V$.
2. Ogni insieme generatore $T$ di $V$ contiene una base di $V$.
3. In particolare, $V$ ha una base.
:::

::: proof
Per la parte 1, sia $P$ l'insieme dei sottoinsiemi indipendenti di $V$ che contengono $S$, ordinato per inclusione. Non è vuoto, poiché $S$ vi appartiene. Sia $C$ una catena in $P$ e sia $U$ l'unione dei suoi membri (se $C$ è vuota, poniamo $U = S$). Mostriamo che $U$ è indipendente. Prendiamo un insieme finito $u_1, \dots, u_k$ di vettori distinti di $U$ e una combinazione $\sum c_j u_j = 0$. Ciascun $u_j$ appartiene a un qualche membro $A_j$ di $C$. Gli insiemi $A_1, \dots, A_k$, in numero finito, sono annidati, quindi il più grande di essi contiene tutti gli $u_j$. Quell'insieme è indipendente, dunque tutti i $c_j$ sono nulli. Quindi $U$ appartiene a $P$ ed è un maggiorante di $C$. Per il lemma di Zorn, $P$ ha un elemento massimale $B$. Se $B$ non generasse $V$, un vettore $v$ esterno al suo sottospazio generato darebbe l'insieme indipendente più grande $B \cup \{v\}$ in $P$. Quindi $B$ genera $V$, ed è una base che contiene $S$.

Per la parte 2, si ripete la stessa dimostrazione con $S$ vuoto e con $P$ l'insieme dei sottoinsiemi indipendenti di $T$. Un $B$ massimale in questo $P$ ha ogni $t$ di $T$ nel suo sottospazio generato, altrimenti $B \cup \{t\}$ sarebbe più grande. Il sottospazio generato da $B$ contiene allora $T$ e quindi coincide con $V$. La parte 3 è la parte 1 con $S = \emptyset$.
:::

::: lean thm:fld-basis-exists
:::

::: example ex:fld-basis-r-over-q (Una base dei reali sui razionali)
Per il @thm:fld-basis-exists, $\mathbb{R}$ ha una base $(h_i)_{i \in I}$ come spazio su $\mathbb{Q}$, e possiamo prendere $h_1 = 1$ e $h_2 = \sqrt{2}$, poiché $1$ e $\sqrt{2}$ sono indipendenti su $\mathbb{Q}$. Allora ogni numero reale si scrive in modo unico come combinazione finita $q_1h_{i_1} + \dots + q_kh_{i_k}$ con coefficienti razionali $q_j$. Una tale base è una **base di Hamel**, dal nome di Georg Hamel, che ne costruì una nel 1905 [@hamel1905]. Nessuno può scriverla esplicitamente. La sua esistenza si fonda sull'assioma di scelta: i teorici degli insiemi hanno dimostrato che senza tale assioma è coerente che $\mathbb{R}$ non abbia alcuna base su $\mathbb{Q}$ [@moore1982].
:::

::: remark rem:fld-hamel-additive (Strane soluzioni di f(x + y) = f(x) + f(y))
Una base di Hamel ha un uso famoso. Definisci un'applicazione lineare su $\mathbb{Q}$, $f \colon \mathbb{R} \to \mathbb{R}$, dai suoi valori sulla base, $f(h_1) = 1$ e $f(h_i) = 0$ per $i \neq 1$ (il @thm:fld-free-on-basis lo rende preciso). Allora $f(x + y) = f(x) + f(y)$ per tutti i reali $x$, $y$. Ma $f$ non è della forma $f(x) = cx$, poiché $f(1) = 1$ e $f(\sqrt{2}) = 0$, e l'@exr:fld-hamel-cauchy mostra che non è continua in nessun punto.
:::

## Complementi

Un complemento di un sottospazio $U$ di $V$ è un sottospazio $W$ tale che $V = U \oplus W$, una somma diretta come in A1, Sezione 4.6. In dimensione finita un complemento esiste, e lo stesso vale in ogni spazio. Prendi una base $(u_j)$ di $U$, estendila per la parte 1 del @thm:fld-basis-exists a una base di $V$, e sia $W$ il sottospazio generato dai nuovi vettori. L'@exr:fld-complements verifica i dettagli. Il complemento non è unico: in $\mathbb{R}^2$ ogni retta diversa da $U$ stessa è un complemento della retta $U$. Il Capitolo 2 trova un sostituto che è unico, il quoziente $V/U$.

::: pitfall pit:fld-zorn-not-algorithm (Il lemma di Zorn non è un algoritmo)
La dimostrazione del @thm:fld-basis-exists non costruisce una base. Per $F[x]$ possiamo indicarne una, i monomi. Per $F^{\mathbb{N}}$, per $\mathbb{R}$ su $\mathbb{Q}$ e per le funzioni continue su $[0, 1]$, nessuno può indicarne una. In questi casi l'analisi dei volumi successivi usa altri strumenti: limiti di combinazioni, basi ortonormali e serie di Fourier.
:::

::: check chk:fld-zorn
1. Nell'insieme delle parti di $\{1, 2, 3\}$ ordinato per inclusione, è $\{\{1\}, \{1, 2\}, \{1, 2, 3\}\}$ una catena? È $\{\{1\}, \{2\}, \{1, 2\}\}$?
2. Estendi l'insieme indipendente $\{(1, 1, 0)\}$ a una base di $\mathbb{R}^3$.
3. Perché la dimostrazione del @thm:fld-basis-exists richiede che gli insiemi di una catena siano annidati? Trova due insiemi indipendenti in $\mathbb{R}^2$ la cui unione è dipendente.
:::
