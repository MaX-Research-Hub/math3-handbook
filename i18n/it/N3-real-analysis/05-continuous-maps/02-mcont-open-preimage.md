---
title: Insiemi aperti e continuità
source: content/N3-real-analysis/05-continuous-maps/02-mcont-open-preimage.md
source_hash: "3259f123"
translator: agent
reviewed_by: ""
---

Per un'applicazione $f \colon X \to Y$ e un insieme $V \subseteq Y$, la controimmagine di $V$ è l'insieme
$$ f^{-1}(V) = \{ x \in X : f(x) \in V \} . $$
La notazione non richiede che $f$ abbia un'inversa. Le controimmagini rispettano le operazioni sugli insiemi: la controimmagine di un'unione è l'unione delle controimmagini, lo stesso vale per le intersezioni, e $f^{-1}(Y \setminus V) = X \setminus f^{-1}(V)$. Le immagini dirette conservano le unioni, ma non sempre le intersezioni o i complementari.

::: theorem thm:mcont-open-preimage (Continuità tramite insiemi aperti)
Per un'applicazione $f \colon X \to Y$ tra spazi metrici, le condizioni seguenti sono equivalenti.

1. L'applicazione $f$ è continua.
2. Per ogni insieme aperto $V$ di $Y$, la controimmagine $f^{-1}(V)$ è aperta in $X$.
3. Per ogni insieme chiuso $F$ di $Y$, la controimmagine $f^{-1}(F)$ è chiusa in $X$.
:::

::: proof
*(1) implica (2).* Sia $V$ aperto in $Y$ e sia $x \in f^{-1}(V)$. Poiché $f(x) \in V$ e $V$ è aperto, una palla $B(f(x), \varepsilon)$ sta in $V$. Per la continuità in $x$, una palla $B(x, \delta)$ ha immagine contenuta in $B(f(x), \varepsilon)$, quindi $B(x, \delta) \subseteq f^{-1}(V)$. Dunque ogni punto di $f^{-1}(V)$ è il centro di una palla contenuta in $f^{-1}(V)$, e l'insieme è aperto.

*(2) implica (1).* Sia $x \in X$ e $\varepsilon > 0$. La palla $V = B(f(x), \varepsilon)$ è aperta, quindi $f^{-1}(V)$ è un insieme aperto che contiene $x$. Una palla $B(x, \delta)$ sta al suo interno, e ciò significa che $f(B(x, \delta)) \subseteq B(f(x), \varepsilon)$.

*(2) è equivalente a (3).* Un insieme è chiuso esattamente quando il suo complementare è aperto, e $f^{-1}(Y \setminus V) = X \setminus f^{-1}(V)$.
:::

::: lean thm:mcont-open-preimage
:::

Il teorema dà un modo rapido per vedere se un insieme è aperto o chiuso: scriverlo come controimmagine. Per una funzione continua $g \colon X \to \mathbb{R}$ e un numero $c$, l'insieme $\{ x : g(x) < c \}$ è la controimmagine dell'intervallo aperto $(-\infty, c)$, quindi è aperto. Gli insiemi $\{ x : g(x) \le c \}$ e $\{ x : g(x) = c \}$ sono controimmagini di insiemi chiusi, quindi sono chiusi. In particolare, l'insieme degli zeri di una funzione continua è chiuso.

::: example ex:mcont-preimage-sets (Insiemi definiti da disuguaglianze)
1. La circonferenza unitaria $\{ (x, y) : x^2 + y^2 = 1 \}$ è chiusa in $\mathbb{R}^2$, e l'insieme $\{ (x, y) : xy > 1 \}$ è aperto, poiché $x^2 + y^2$ e $xy$ sono continue.
2. L'insieme delle matrici reali $2 \times 2$ con determinante $0$ è chiuso in $\mathbb{R}^4$. Le matrici invertibili formano un insieme aperto.
3. In $C[0, 1]$ con $d_\infty$, l'insieme delle $f$ con $f(\tfrac12) > 0$ è aperto, per l'@ex:mcont-evaluation. In $C[0, 1]$ con $d_1$ lo stesso insieme non è aperto: sia $f(\tfrac12) > 0$ e $c = f(\tfrac12) + 1$, e siano $g_n$ le funzioni a tenda dell'@ex:mcont-evaluation centrate in $t = \tfrac12$. Allora $d_1(f - c g_n, f) \le c/n$, quindi ogni palla attorno a $f$ contiene qualche $f - c g_n$, e $(f - c g_n)(\tfrac12) = -1$.
:::

La @fig:mcont-preimage mostra la controimmagine di un insieme tramite un'applicazione del piano. L'applicazione è $f(z) = z^2$, nei numeri complessi, e l'insieme aperto $V$ è un disco attorno a $1$. La sua controimmagine ha due pezzi, poiché $z$ e $-z$ hanno lo stesso quadrato. Entrambi i pezzi sono aperti.

::: figure fig:mcont-preimage {fig=n3-mcont-preimage width=0.95}
L'applicazione $f(z) = z^2$ del piano, scritta con i numeri complessi. A destra, il disco aperto $V$ di raggio $0.8$ centrato in $1$. A sinistra, la sua controimmagine $f^{-1}(V)$, l'insieme degli $z$ con $|z^2 - 1| < 0.8$. È formato da due pezzi aperti, uno intorno a $1$ e uno intorno a $-1$.
:::

Le immagini di insiemi aperti non sono sempre aperte, e le immagini di insiemi chiusi non sono sempre chiuse. La funzione $x \mapsto x^2$ manda l'intervallo aperto $(-1, 1)$ su $[0, 1)$, che non è aperto in $\mathbb{R}$. La funzione $x \mapsto e^x$ manda l'insieme chiuso $\mathbb{R}$ su $(0, \infty)$, che non è chiuso. Quindi il teorema riguarda solo le controimmagini.

## La continuità dipende solo dagli insiemi aperti

Le condizioni (2) e (3) del @thm:mcont-open-preimage non nominano le metriche, ma solo gli insiemi aperti e gli insiemi chiusi. Dunque due metriche con gli stessi insiemi aperti danno le stesse applicazioni continue.

::: corollary cor:mcont-equivalent-metrics (Metriche equivalenti danno le stesse applicazioni continue)
Siano $d$ e $d'$ metriche equivalenti su $X$ (@def:mtop-equivalent-metrics), e siano $e$ ed $e'$ metriche equivalenti su $Y$. Un'applicazione $f \colon X \to Y$ è continua rispetto a $d$ ed $e$ esattamente quando è continua rispetto a $d'$ ed $e'$. Due metriche $d$ e $d'$ su $X$ sono equivalenti esattamente quando l'applicazione identità da $(X, d)$ a $(X, d')$ e la sua inversa sono entrambe continue.
:::

::: proof
La prima affermazione segue dalla (2) del @thm:mcont-open-preimage, poiché gli insiemi aperti sono gli stessi. Per la seconda, l'applicazione identità da $(X, d)$ a $(X, d')$ è continua esattamente quando ogni insieme aperto rispetto a $d'$, che coincide con la propria controimmagine, è aperto rispetto a $d$. Con l'applicazione inversa, le due metriche hanno gli stessi insiemi aperti.
:::

Ad esempio, le metriche $d_1$, $d_2$ e $d_\infty$ su $\mathbb{R}^m$ danno le stesse applicazioni continue. Su $C[a, b]$, le metriche $d_1$ e $d_\infty$ non sono equivalenti. Per l'@eq:ms-l1-uniform, l'applicazione identità da $(C[a, b], d_\infty)$ a $(C[a, b], d_1)$ è continua. La sua inversa non è continua, poiché la valutazione in un punto è continua rispetto a $d_\infty$ e non rispetto a $d_1$.

## Applicazioni su sottospazi

Sia $A \subseteq X$ munito della metrica indotta. La restrizione di un'applicazione continua $f \colon X \to Y$ ad $A$ è continua, poiché le palle di $A$ sono intersezioni di palle di $X$ con $A$. Nel linguaggio degli insiemi aperti, la controimmagine di un insieme aperto $V$ tramite la restrizione è $A \cap f^{-1}(V)$, che è aperto in $A$ per la @prop:mtop-relatively-open.

Un'applicazione $f \colon X \to Y$ è continua su un insieme $A \subseteq X$ quando la sua restrizione ad $A$ è continua. Ciò è più debole della continuità in ogni punto di $A$. La funzione uguale a $1$ su $\mathbb{Q}$ e a $0$ altrove è continua su $\mathbb{Q}$, dove è costante, e non è continua in nessun punto di $\mathbb{R}$.

::: check chk:mcont-open-preimage
1. Dimostra che l'insieme dei punti $(x, y, z)$ di $\mathbb{R}^3$ con $x + y + z = 1$ e $x, y, z \ge 0$ è chiuso.
2. Trova una funzione continua $f \colon \mathbb{R} \to \mathbb{R}$ e un insieme chiuso e limitato $F$ con $f^{-1}(F)$ non limitato.
3. L'insieme delle $f \in C[0, 1]$ con $\int_0^1 f > 0$ è aperto rispetto a $d_1$? Rispetto a $d_\infty$?
:::
