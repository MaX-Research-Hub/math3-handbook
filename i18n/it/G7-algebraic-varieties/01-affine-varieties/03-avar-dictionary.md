---
title: Il dizionario
source: content/G7-algebraic-varieties/01-affine-varieties/03-avar-dictionary.md
source_hash: "09ab2c49"
translator: agent
reviewed_by: ""
---

Nel piano conosciamo tre tipi di insieme chiuso irriducibile: il piano, le curve irriducibili e i punti. L'anello dei polinomi $k[x, y]$ ha tre tipi di ideali primi: $(0)$, gli ideali $(f)$ con $f$ irriducibile e gli ideali massimali $(x - a, y - b)$ (A7, @ex:nlst-plane-primes). La @fig:avar-dictionary mette i due elenchi uno accanto all'altro. Questa sezione dimostra che gli elenchi corrispondono sempre, per ogni varietà affine.

::: figure fig:avar-dictionary {fig=g7-avar-dictionary width=0.95}
Il piano, la curva $y^2 = x^3 + x^2$ e il punto $(3, 6)$ su di essa, disegnati con punti reali, accanto ai loro ideali in $k[x, y]$. Dall'alto in basso gli insiemi diventano più piccoli e gli ideali più grandi.
:::

## Due fatti di algebra

L'ideale di un insieme di punti può essere più grande dell'ideale di partenza: $V(x^2) = V(x)$ in $\mathbb{A}^1$. Il [[radical-of-ideal|radicale]] descrive la differenza. Poiché $k$ è algebricamente chiuso, il [[hilbert-nullstellensatz|Nullstellensatz]] forte (A7, @thm:nlst-strong) afferma che per ogni ideale $J$ di $k[x_1, \dots, x_n]$,
$$ I(V(J)) = \operatorname{rad}(J) = \{ f : f^N \in J \text{ per qualche } N \geq 1 \} . $$ {#eq:avar-nullstellensatz}
Quindi se $f$ si annulla in ogni zero comune di $J$, allora una potenza di $f$ appartiene a $J$. In particolare $V(J) = \emptyset$ comporta $1 \in J$.

L'[[coordinate-ring|anello delle coordinate]] di una varietà $X \subseteq \mathbb{A}^n$ è
$$ k[X] = k[x_1, \dots, x_n]/I(X) $$ {#eq:avar-coordinate-ring}
(A7, @def:nlst-coordinate-ring). Due polinomi hanno la stessa classe esattamente quando hanno gli stessi valori su $X$. Quindi $k[X]$ è l'anello delle funzioni $X \to k$ date da polinomi, e un suo elemento ha un valore $f(p)$ in ogni $p \in X$. Chiamiamo i suoi elementi le funzioni polinomiali su $X$. Le classi di $x_1, \dots, x_n$ sono le funzioni coordinate, e le indichiamo ancora con $x_1, \dots, x_n$. Se $f^N$ è $0$ su $X$, allora $f$ è $0$ su $X$, quindi $k[X]$ è ridotto.

Per la cubica nodale $C$ della @sec:avar-opening, $k[C] = k[x, y]/(y^2 - x^3 - x^2) \cong k[t^2 - 1, t^3 - t]$ per la @prop:avar-node-ring.

## Il teorema

Possiamo parlare di insieme degli zeri e ideali all'interno di $X$, con $k[X]$ al posto dell'anello dei polinomi. Per un ideale $J$ di $k[X]$ e un sottoinsieme $Y$ di $X$ poni
$$ V(J) = \{ p \in X : f(p) = 0 \text{ per ogni } f \in J \} , \qquad I_X(Y) = \{ f \in k[X] : f(q) = 0 \text{ per ogni } q \in Y \} . $$ {#eq:avar-relative}
Per un punto $p \in X$ sia $\mathfrak{m}_p = I_X(\{p\})$, il nucleo della valutazione $k[X] \to k$, $f \mapsto f(p)$. Poiché $k[X]/\mathfrak{m}_p \cong k$ è un campo, $\mathfrak{m}_p$ è un ideale massimale.

::: theorem thm:avar-dictionary (Il dizionario di una varietà affine)
Sia $X \subseteq \mathbb{A}^n$ una varietà affine.

1. Per ogni ideale $J$ di $k[X]$, $I_X(V(J)) = \operatorname{rad}(J)$. Le applicazioni $J \mapsto V(J)$ e $Y \mapsto I_X(Y)$ sono biiezioni inverse tra gli ideali radicali di $k[X]$ e le sottovarietà chiuse di $X$. Tutte e due invertono le inclusioni.
2. Una sottovarietà chiusa $Y$ è irriducibile esattamente quando $I_X(Y)$ è un ideale primo.
3. L'applicazione $p \mapsto \mathfrak{m}_p$ è una biiezione dai punti di $X$ agli ideali massimali di $k[X]$.
4. Per una sottovarietà chiusa $Y$ di $X$, la restrizione delle funzioni dà $k[X]/I_X(Y) \cong k[Y]$.
:::

::: proof
Sia $P = k[x_1, \dots, x_n]$ e sia $\pi : P \to k[X]$ l'applicazione quoziente. Per $X = \mathbb{A}^n$ le parti da 1 a 3 sono A7, @thm:nlst-strong e @prop:nlst-varieties. Le estendiamo a $X$.

1. Sia $J$ un ideale di $k[X]$. L'ideale $\pi^{-1}(J)$ contiene $I(X)$ e ha gli stessi zeri di $J$. Quindi $V(J)$ è chiuso. Per l'@eq:avar-nullstellensatz un polinomio $F$ si annulla su $V(J)$ esattamente quando $F^N \in \pi^{-1}(J)$ per qualche $N \geq 1$, cioè quando $\pi(F)^N \in J$. Questo dimostra che $I_X(V(J)) = \operatorname{rad}(J)$. Per $J$ radicale questo è $J$. Ogni $I_X(Y)$ è radicale, poiché $f^N = 0$ su $Y$ implica $f = 0$ su $Y$. Ora sia $Y$ un sottoinsieme chiuso di $X$. Allora $I_X(Y) = \pi(I(Y))$ ha gli stessi zeri in $X$ di $I(Y)$, quindi $V(I_X(Y)) = V(I(Y)) = Y$. Quindi le applicazioni sono inverse. Un ideale più grande ha meno zeri, e meno funzioni si annullano su un insieme più grande.

2. Poiché $\pi^{-1}(I_X(Y)) = I(Y)$, l'applicazione $\pi$ induce un isomorfismo $P/I(Y) \cong k[X]/I_X(Y)$. Quindi $I_X(Y)$ è primo esattamente quando $I(Y)$ è primo. Per A7, @prop:nlst-varieties, questo vale esattamente quando $Y$ è irriducibile.

3. La controimmagine con $\pi$ dà una biiezione dagli ideali massimali di $k[X]$ agli ideali massimali di $P$ che contengono $I(X)$. Gli ideali massimali di $P$ sono gli ideali $I(\{p\})$ con $p \in \mathbb{A}^n$, uno per ogni punto. Un tale ideale contiene $I(X)$ esattamente quando $p \in V(I(X)) = X$, e allora è $\pi^{-1}(\mathfrak{m}_p)$.

4. Nella parte 2 l'anello $P/I(Y)$ è $k[Y]$, e l'inverso dell'isomorfismo è la restrizione delle funzioni.
:::

::: lean thm:avar-dictionary
:::

Il teorema ha una forma sintetica:

| Geometria di $X$ | Algebra di $k[X]$ |
| --- | --- |
| un punto $p$ | un ideale massimale $\mathfrak{m}_p$ |
| una sottovarietà chiusa $Y$ | un ideale radicale $I_X(Y)$ |
| una sottovarietà chiusa irriducibile | un ideale primo |
| $Y \cap Z$ | $\operatorname{rad}(I_X(Y) + I_X(Z))$ |
| $Y \cup Z$ | $I_X(Y) \cap I_X(Z)$ |
| $X$ è irriducibile | $k[X]$ è un dominio |

La riga con $Y \cap Z$ vale perché $V(I_X(Y) + I_X(Z)) = Y \cap Z$. Lì il radicale serve, come mostra l'esempio seguente.

::: example ex:avar-tangent-lost (Che cosa il dizionario dimentica)
Sia $Y = V(y - x^2)$ una parabola e $Z = V(y)$ la sua retta tangente nell'origine. Allora $Y \cap Z = \{(0, 0)\}$. L'ideale $I(Y) + I(Z) = (y - x^2, y) = (x^2, y)$ non è radicale, e il suo radicale è $(x, y)$. La retta $V(y - x)$ incontra la parabola in $(0, 0)$ e $(1, 1)$. Lì $(y - x^2, y - x) = (x^2 - x, y - x)$ è un ideale radicale (@exr:avar-two-points).

In tutti e due i casi $k[x, y]/(I(Y) + I(Z))$ ha dimensione $2$ su $k$. Quindi l'ideale conta ancora due punti comuni, mentre l'insieme dei punti no. Il Capitolo 7 rende esatto questo conteggio.
:::

## Curve nel piano

Per $X = \mathbb{A}^2$ il teorema trasforma l'elenco dei primi di $k[x, y]$ in un elenco di insiemi. Ogni sottoinsieme chiuso irriducibile di $\mathbb{A}^2$ è il piano, una curva $V(f)$ con $f$ irriducibile, oppure un punto.

Sia $Z \neq V(f)$ un sottoinsieme chiuso di una curva irriducibile $V(f)$. Esiste un $g \in I(Z)$ che non è divisibile per $f$, quindi $Z \subseteq V(f, g)$ è finito per la @prop:avar-plane-closed. Quindi una curva piana irriducibile ha la topologia cofinita, come la retta affine.

## Lo spettro

A7 associava a ogni anello $A$ lo spazio $\operatorname{Spec} A$ dei suoi ideali primi. I suoi punti chiusi sono gli ideali massimali (A7, @sec:prsp-correspondence). Quindi per $A = k[X]$ i punti chiusi sono i punti di $X$. Anche le topologie corrispondono.

::: proposition prop:avar-closed-points (Una varietà come punti chiusi di uno spettro) {lean="none: Mathlib has the closed points of PrimeSpectrum, but not the homeomorphism from an affine variety as a set of points onto them"}
Sia $X$ una varietà affine. L'applicazione $\mu : X \to \operatorname{Spec} k[X]$, $p \mapsto \mathfrak{m}_p$, è un omeomorfismo da $X$ al sottospazio dei punti chiusi di $\operatorname{Spec} k[X]$. L'applicazione $Z \mapsto \mu^{-1}(Z)$ è una biiezione dai sottoinsiemi chiusi di $\operatorname{Spec} k[X]$ ai sottoinsiemi chiusi di $X$.
:::

::: proof
Per il @thm:avar-dictionary, $\mu$ è una biiezione da $X$ all'insieme $M$ degli ideali massimali, che sono i punti chiusi. Un sottoinsieme chiuso di $\operatorname{Spec} k[X]$ è l'insieme $\mathcal{V}(J)$ dei primi che contengono un ideale $J$. Per $p \in X$,
$$ \mu(p) \in \mathcal{V}(J) \iff J \subseteq \mathfrak{m}_p \iff f(p) = 0 \text{ per ogni } f \in J \iff p \in V(J) . $$ {#eq:avar-closed-match}
Quindi $\mu^{-1}(\mathcal{V}(J)) = V(J)$, e $\mu$ è continua. L'insieme chiuso $V(J)$ di $X$ ha immagine $\mathcal{V}(J) \cap M$, che è chiuso in $M$. Quindi $\mu : X \to M$ è un omeomorfismo.

Gli ideali radicali $J$ corrispondono agli insiemi $\mathcal{V}(J)$ per A7, @thm:prsp-correspondence, e agli insiemi $V(J)$ per il @thm:avar-dictionary. Quindi $\mathcal{V}(J) \mapsto V(J)$ è una biiezione.
:::

Lo spettro ha più punti di $X$: un punto $I_X(Y)$ per ogni sottovarietà chiusa irriducibile $Y$ con più di un punto. Lo spettro di $k[C]$ è la curva $C$ e un punto generico. In questo libro i punti di una varietà sono i suoi punti chiusi.

::: check chk:avar-dictionary
1. Sia $X = V(y - x^2) \subseteq \mathbb{A}^2$ e $p = (1, 1)$. Dimostra che $\mathfrak{m}_p \subseteq k[X]$ è generato da un elemento.
2. L'ideale $(x^2 + y^2)$ di $\mathbb{C}[x, y]$ è primo? Rispondi con l'algebra e con la varietà.
3. Quali sottoinsiemi chiusi della retta $\mathbb{A}^1$ corrispondono agli ideali $(x^3 - x^2)$, $(0)$ e $(1)$ di $k[x]$? Quali degli ideali sono radicali?
:::
