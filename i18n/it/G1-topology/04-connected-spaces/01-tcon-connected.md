---
title: Spazi connessi
source: content/G1-topology/04-connected-spaces/01-tcon-connected.md
source_hash: "6d68d541"
translator: agent
reviewed_by: ""
---

N3 definisce una separazione di uno spazio metrico con gli insiemi aperti (@def:mcon-separation). La definizione non usa nessuna distanza, quindi vale in ogni spazio topologico.

::: definition def:tcon-connected (Spazio connesso)
Sia $X$ uno spazio topologico. Una separazione di $X$ è una coppia $(U, V)$ di insiemi aperti non vuoti e disgiunti con $U \cup V = X$. Lo spazio $X$ è **connesso** quando non ha separazioni. Un sottoinsieme di $X$ è connesso quando lo è come sottospazio.
:::

::: lean def:tcon-connected
:::

Per uno spazio metrico questa è la @def:mcon-connected, poiché le due definizioni usano gli stessi insiemi aperti. Per la @def:spq-subspace, un sottoinsieme $A$ di $X$ non è connesso esattamente quando esistono insiemi aperti $U$ e $V$ di $X$ che tutti e due incontrano $A$, con $A \subseteq U \cup V$ e $A \cap U \cap V = \varnothing$. La @fig:tcon-separation mostra una coppia di questo tipo. Gli insiemi $U$ e $V$ possono incontrarsi fuori da $A$.

::: figure fig:tcon-separation {fig=g1-tcon-separation width=0.8}
Un sottoinsieme $A$ del piano in due pezzi, con insiemi aperti $U$ e $V$ che lo separano. Gli insiemi $U$ e $V$ si incontrano, ma non in $A$.
:::

::: proposition prop:tcon-clopen (La connessione con gli insiemi clopen e con le applicazioni)
Per uno spazio topologico $X$, le seguenti condizioni sono equivalenti.

1. Lo spazio $X$ è connesso.
2. Gli unici sottoinsiemi di $X$ che sono sia aperti sia chiusi sono $\varnothing$ e $X$.
3. Ogni applicazione continua da $X$ allo spazio discreto $\{ 0, 1 \}$ è costante.
:::

::: proof
Se $(U, V)$ è una separazione, allora $U$ è aperto e chiuso come complementare di $V$. Viceversa, se $U$ è aperto e chiuso con $U \ne \varnothing, X$, allora $(U, X \setminus U)$ è una separazione. Quindi 1 e 2 sono equivalenti. Un'applicazione continua $g \colon X \to \{ 0, 1 \}$ dà l'insieme aperto e chiuso $g^{-1}(0)$, e un insieme aperto e chiuso $U$ dà l'applicazione continua che vale $0$ su $U$ e $1$ fuori da $U$. Quindi 2 e 3 sono equivalenti.
:::

::: lean prop:tcon-clopen
:::

Chiamiamo un insieme che è sia aperto sia chiuso un insieme clopen. Alcuni esempi:

- Uno spazio indiscreto è connesso, poiché i suoi unici insiemi aperti sono $\varnothing$ e $X$. Lo è anche lo spazio di Sierpiński $\{ 0, 1 \}$ con insiemi aperti $\varnothing$, $\{ 1 \}$ e $\{ 0, 1 \}$, poiché $\{ 1 \}$ non è chiuso.
- Uno spazio discreto con due o più punti non è connesso, poiché ogni punto è clopen.
- La retta di Sorgenfrey non è connessa: l'insieme $[0, \infty)$ è unione di insiemi della base $[a, b)$, e anche il suo complementare $(-\infty, 0)$ lo è.
- Un sottoinsieme di $\mathbb{R}$ con la topologia usuale è connesso esattamente quando è un intervallo (@thm:mcon-intervals).

Le dimostrazioni di N3 per immagini, unioni e chiusure usano applicazioni a $\{ 0, 1 \}$ e la chiusura, quindi valgono anche qui. Ecco le forme che useremo.

::: theorem thm:tcon-image (Immagini continue)
Sia $f \colon X \to Y$ continua e sia $A \subseteq X$ connesso. Allora $f(A)$ è connesso.
:::

::: proof
Sia $g \colon f(A) \to \{ 0, 1 \}$ continua. Allora $g \circ f$ è continua su $A$, quindi è costante, e $g$ è costante poiché ogni punto di $f(A)$ ha la forma $f(a)$.
:::

::: lean thm:tcon-image
:::

Quindi la connessione è una proprietà topologica: uno spazio omeomorfo a uno spazio connesso è connesso. Un quoziente di uno spazio connesso è connesso, come immagine dell'applicazione quoziente. La circonferenza, il toro e il piano proiettivo del Capitolo 3 sono connessi per questa ragione.

::: theorem thm:tcon-union (Unioni di insiemi connessi)
1. Sia $(A_i)_{i \in I}$ una famiglia di sottoinsiemi connessi di $X$ con un punto comune $p$. Allora $\bigcup_i A_i$ è connesso.
2. Sia $A_1, A_2, \dots$ una successione di sottoinsiemi connessi di $X$ con $A_n \cap A_{n+1} \ne \varnothing$ per ogni $n$. Allora $\bigcup_n A_n$ è connesso.
:::

::: proof
Per la parte 1, sia $g$ un'applicazione continua da $B = \bigcup_i A_i$ a $\{ 0, 1 \}$. Su ogni $A_i$ è costante con valore $g(p)$, quindi è costante su $B$. La parte 2 è l'@exr:tcon-union-proof.
:::

::: lean thm:tcon-union
:::

La @fig:tcon-chain mostra le due parti. Nella parte 2 gli insiemi possono non avere un punto comune.

::: figure fig:tcon-chain {fig=g1-tcon-chain width=0.95}
(a) Insiemi connessi con un punto comune $p$. (b) Una catena di insiemi connessi in cui ogni insieme incontra il successivo. In tutti e due i casi l'unione è connessa.
:::

::: theorem thm:tcon-closure (Chiusure)
Sia $A$ un sottoinsieme connesso di $X$ e sia $A \subseteq B \subseteq \overline{A}$. Allora $B$ è connesso.
:::

::: proof
Sia $g \colon B \to \{ 0, 1 \}$ continua e supponi che $g$ valga $0$ su $A$ e non sia costante su $B$. L'insieme $W = g^{-1}(1)$ è aperto in $B$, quindi $W = B \cap U$ per un insieme aperto $U$ di $X$. Un punto $b \in W$ appartiene a $\overline{A}$, quindi l'intorno aperto $U$ di $b$ incontra $A$. In un punto di $A \cap U$ il valore di $g$ sarebbe $1$, il che è falso. Quindi $g$ è costante su $B$.
:::

::: lean thm:tcon-closure
:::

La dimostrazione in N3 usava successioni. Qui abbiamo usato insiemi aperti, poiché in uno spazio topologico le successioni non sempre raggiungono la chiusura.

::: check chk:tcon-connected
1. L'insieme $\{ 0, 1 \}$ con insiemi aperti $\varnothing$, $\{ 0 \}$, $\{ 1 \}$, $\{ 0, 1 \}$ è connesso? E con insiemi aperti $\varnothing$, $\{ 0 \}$, $\{ 0, 1 \}$?
2. Sia $X$ connesso e sia $f \colon X \to \mathbb{R}$ continua. Dimostra che $f(X)$ è un intervallo.
3. Dimostra che l'unione delle due circonferenze della figura a otto è connessa.
:::
