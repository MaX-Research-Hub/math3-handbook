---
title: Gli assiomi di Peano e il teorema di ricorsione
source: content/F1-proofs/11-n-to-q/01-peano-axioms.md
source_hash: "cd7017b0"
translator: agent
reviewed_by: ""
---

Il Capitolo 7 ha elencato quattro proprietà dei numeri naturali (@def:natural-numbers) e poi ha usato l'aritmetica della scuola. Questa sezione mantiene le quattro proprietà e lascia da parte il resto. Prendiamo un insieme con un primo elemento e un passo, e chiediamo che cosa segue da queste proprietà e da nient'altro. La risposta è: tutta l'aritmetica. Lo strumento che trasforma le proprietà in aritmetica è il teorema di ricorsione, e la sua dimostrazione è il lavoro principale di questa sezione.

## Sistemi di Peano

::: definition def:peano-system (Sistema di Peano)
Un **sistema di Peano** è un insieme $P$ con un elemento $z \in P$ e una funzione $s \colon P \to P$ tali che:

1. $s$ è iniettiva;
2. $z$ non è un valore di $s$: $s(n) \neq z$ per ogni $n \in P$;
3. se un insieme $S \subseteq P$ contiene $z$ e contiene $s(n)$ ogni volta che contiene $n$, allora $S = P$.

Chiamiamo $z$ l'inizio e $s$ la funzione successore del sistema. La proprietà 3 è l'assioma di induzione.
:::

L'insieme $\mathbb{N}$ con inizio 0 e la funzione $n \mapsto n + 1$ è un sistema di Peano: le tre proprietà sono le proprietà 3, 2 e 4 della @def:natural-numbers. Altri insiemi con altri nomi sono sistemi di Peano. I numeri pari $\{0, 2, 4, \dots\}$ con inizio 0 e passo $n \mapsto n + 2$ ne formano uno, così come i numeri $\{1, 2, 3, \dots\}$ con inizio 1 e passo $n \mapsto n + 1$. In ogni caso l'immagine è la catena della riga (a) della @fig:peano-chain: un primo punto, una freccia verso il punto successivo, e così via senza fine.

::: figure fig:peano-chain {fig=f1-peano-chain width=1.0}
Un sistema di Peano e tre sistemi che violano ciascuno un assioma. (a) La catena $0 \to 1 \to 2 \to \cdots$. (b) Il passo riporta 3 a 1, quindi $s$ non è iniettiva. (c) Il passo riporta 2 a 0, quindi l'inizio è un successore. (d) Una seconda catena di metà è affiancata alla prima. Nessuna catena di passi da 0 la raggiunge, quindi l'assioma di induzione non vale.
:::

Ciascuno dei tre assiomi è necessario. Le righe (b), (c) e (d) della @fig:peano-chain violano ciascuna un assioma e soddisfano gli altri due.

::: example ex:nq-not-peano (Tre sistemi che non sono sistemi di Peano)
1. Sia $P = \{0, 1, 2, 3\}$ con $z = 0$ e $s(0) = 1$, $s(1) = 2$, $s(2) = 3$, $s(3) = 1$. L'inizio 0 non è un valore di $s$. L'assioma di induzione vale: un insieme che contiene 0 ed è chiuso rispetto a $s$ contiene 1, 2 e 3. Ma $s(0) = s(3)$, quindi $s$ non è iniettiva.
2. Sia $P = \{0, 1, 2\}$ con $z = 0$ e $s(0) = 1$, $s(1) = 2$, $s(2) = 0$. Qui $s$ è una biiezione e l'assioma di induzione vale, ma $0 = s(2)$.
3. Sia $T$ l'insieme della @sec:natural-numbers: i numeri $0, 1, 2, \dots$ e le metà $\frac12, \frac32, \frac52, \dots$, con $z = 0$ e $s(x) = x + 1$. Allora $s$ è iniettiva e 0 non è un valore di $s$. L'insieme $\mathbb{N} \subseteq T$ contiene 0 ed è chiuso rispetto a $s$, ma $\mathbb{N} \neq T$, quindi l'assioma di induzione non vale.
:::

Esiste un sistema di Peano? Non possiamo dimostrarlo a partire dai tre assiomi, poiché essi descrivono un sistema senza costruirne uno. In questo libro prendiamo come dati i numeri naturali del Capitolo 7, quindi un sistema di Peano esiste. La teoria degli insiemi ne costruisce uno a partire dal suo assioma dell'infinito, con l'insieme vuoto come inizio e $s(n) = n \cup \{n\}$ come passo. Le note del capitolo dicono di più.

D'ora in poi, $(\mathbb{N}, 0, s)$ è un sistema di Peano, e non usiamo nient'altro su $\mathbb{N}$. Denotiamo gli elementi $1 = s(0)$, $2 = s(1)$, $3 = s(2)$, e così via. Il principio di induzione (@thm:induction) vale con $s(k)$ al posto di $k + 1$, con la stessa dimostrazione. Ecco un primo uso.

::: lemma lem:nq-zero-or-successor (Ogni numero diverso da 0 è un successore)
Per ogni $n \in \mathbb{N}$, $n = 0$ oppure $n = s(m)$ per un certo $m \in \mathbb{N}$.
:::

::: proof
Sia $S$ l'insieme dei numeri $n$ che sono 0 o un valore di $s$. Allora $0 \in S$. Per ogni $n \in S$, il numero $s(n)$ è un valore di $s$, quindi $s(n) \in S$. Per l'assioma di induzione, $S = \mathbb{N}$.
:::

::: lean lem:nq-zero-or-successor
:::

## Il teorema di ricorsione

Il Capitolo 7 ha definito successioni per ricorsione e ha dimostrato che ogni ricorsione ha al più una soluzione (@prop:recursion-unique). Ha lasciato aperta la questione dell'esistenza. La risposta «calcola $f(0)$, poi $f(1)$, e vai avanti» è giusta, ma non è ancora una dimostrazione. Una funzione su $\mathbb{N}$ è un insieme di coppie (@def:function), e ogni passo del calcolo fornisce solo un numero finito di coppie. Ci serve un insieme che contenga tutte le coppie in una volta, e dobbiamo dimostrare che è il grafico di una funzione. Il **teorema di ricorsione** dice che questo insieme esiste ed è unico.

::: theorem thm:recursion-theorem (Il teorema di ricorsione)
Sia $(\mathbb{N}, 0, s)$ un sistema di Peano. Sia $X$ un insieme, sia $a \in X$ e sia $g \colon X \to X$ una funzione. Esiste esattamente una funzione $f \colon \mathbb{N} \to X$ tale che
$$ f(0) = a \quad \text{e} \quad f(s(n)) = g(f(n)) \text{ per ogni } n \in \mathbb{N} . $$ {#eq:nq-recursion}
:::

L'idea della dimostrazione è descrivere il grafico di $f$ mediante le due regole che deve soddisfare, e prendere l'insieme più piccolo che le soddisfa. Chiamiamo chiuso un insieme $R \subseteq \mathbb{N} \times X$ se

1. $(0, a) \in R$, e
2. se $(n, x) \in R$, allora $(s(n), g(x)) \in R$.

Il grafico di una soluzione $f$ è chiuso, per l'@eq:nq-recursion. L'intero prodotto $\mathbb{N} \times X$ è chiuso, quindi gli insiemi chiusi esistono. L'insieme chiuso più piccolo contiene esattamente le coppie che le due regole impongono.

::: proof
Sia $F$ l'intersezione di tutti gli insiemi chiusi. La coppia $(0, a)$ appartiene a ogni insieme chiuso, quindi appartiene a $F$. Se $(n, x) \in F$, allora $(n, x)$ appartiene a ogni insieme chiuso $R$, quindi $(s(n), g(x))$ appartiene a ogni insieme chiuso $R$, e dunque appartiene a $F$. Quindi $F$ è chiuso, e $F \subseteq R$ per ogni insieme chiuso $R$.

Mostriamo che per ogni $n \in \mathbb{N}$ esiste esattamente un $x \in X$ con $(n, x) \in F$. Sia $S$ l'insieme dei numeri $n$ per cui ciò è vero. Usiamo l'assioma di induzione.

Primo, $0 \in S$. Sappiamo che $(0, a) \in F$. Supponiamo che $(0, b) \in F$ con $b \neq a$. Sia $R = F \setminus \{(0, b)\}$. Allora $(0, a) \in R$. Se $(n, x) \in R$, allora $(s(n), g(x)) \in F$, e questa coppia non è $(0, b)$, poiché $s(n) \neq 0$. Quindi $(s(n), g(x)) \in R$. Allora $R$ è chiuso, quindi $F \subseteq R$, il che è falso, poiché $(0, b) \in F$ e $(0, b) \notin R$. Quindi $b = a$.

Poi, sia $n \in S$ e sia $x$ l'unico elemento con $(n, x) \in F$. Allora $(s(n), g(x)) \in F$. Supponiamo che $(s(n), y) \in F$ con $y \neq g(x)$. Sia $R = F \setminus \{(s(n), y)\}$. Allora $(0, a) \in R$, poiché $s(n) \neq 0$. Sia $(m, w) \in R$. Allora $(s(m), g(w)) \in F$. Se questa coppia fosse $(s(n), y)$, allora $s(m) = s(n)$, quindi $m = n$ poiché $s$ è iniettiva. Allora $w = x$, poiché $x$ è l'unico elemento con $(n, x) \in F$, e quindi $g(w) = g(x) \neq y$, una contraddizione. Quindi $(s(m), g(w)) \in R$. Allora $R$ è chiuso, e come prima $F \subseteq R$ è falso. Quindi $y = g(x)$, e $s(n) \in S$.

Per l'assioma di induzione, $S = \mathbb{N}$. Quindi $F$ è il grafico di una funzione $f \colon \mathbb{N} \to X$. Poiché $(0, a) \in F$, si ha $f(0) = a$. Poiché $(n, f(n)) \in F$ e $F$ è chiuso, $(s(n), g(f(n))) \in F$, il che dice $f(s(n)) = g(f(n))$. Quindi $f$ soddisfa @eq:nq-recursion.

Se $f'$ è una seconda soluzione, allora $f'(0) = f(0)$, e $f'(k) = f(k)$ dà $f'(s(k)) = g(f'(k)) = g(f(k)) = f(s(k))$. Per induzione, $f' = f$.
:::

La dimostrazione usa ogni assioma una volta. L'assioma di induzione porta l'enunciato a ogni $n$. Il fatto $s(n) \neq 0$ rende unico il valore in 0, e l'iniettività di $s$ rende unico il valore in $s(n)$. Senza di essi il teorema non vale. Nel sistema (2) dell'@ex:nq-not-peano, prendi $X = \mathbb{N}$ con i suoi abituali numeri, $a = 0$ e $g(x) = x + 1$. Una soluzione avrebbe $f(0) = 0$, $f(1) = 1$, $f(2) = 2$, e poi $f(0) = f(s(2)) = g(f(2)) = 3$. Quindi nessuna soluzione esiste.

::: example ex:nq-recursion-powers (Potenze di 2)
Prendi $X = \mathbb{N}$, $a = 1$ e $g(x) = 2x$, usando per ora i soliti numeri. Il teorema di ricorsione dà una funzione $f$ con $f(0) = 1$ e $f(s(n)) = 2 f(n)$. I suoi valori sono $1, 2, 4, 8, \dots$, quindi $f(n) = 2^n$. La sezione successiva definisce l'addizione nello stesso modo, con $X = \mathbb{N}$ e $g = s$, e da lì in poi l'aritmetica deriva dagli assiomi.
:::

Il teorema copre regole della forma «il valore successivo dal valore precedente». Alcune ricorsioni usano anche la posizione $n$, come fa $(n + 1)! = (n + 1) \cdot n!$, e alcune usano due valori precedenti, come fanno i numeri di Fibonacci. Queste seguono dal teorema con un insieme $X$ più grande: per il fattoriale, prendi $X = \mathbb{N} \times \mathbb{N}$ e calcola le coppie $(n, n!)$ insieme. L'@exr:nq-recursion-parameter chiede i dettagli. Quindi ogni definizione ricorsiva del Capitolo 7 definisce esattamente una successione.

::: check chk:nq-peano
1. $\mathbb{N}$ con inizio 1 e passo $n \mapsto n + 1$ è un sistema di Peano? Se no, quali assiomi non valgono?
2. Nella dimostrazione del @thm:recursion-theorem, dove entra l'iniettività di $s$?
3. Prendi $X = \mathbb{N}$, $a = 5$ e $g(x) = x + 3$. Quale funzione $f$ dà il teorema di ricorsione?
:::
