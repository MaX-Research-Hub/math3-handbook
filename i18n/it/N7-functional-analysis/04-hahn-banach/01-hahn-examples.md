---
title: Il problema dell'estensione
source: content/N7-functional-analysis/04-hahn-banach/01-hahn-examples.md
source_hash: "7924cace"
translator: agent
reviewed_by: ""
---

Sia $X$ uno spazio normato, sia $M$ un sottospazio di $X$ e sia $f$ un funzionale lineare limitato su $M$. Un'estensione di $f$ è un funzionale $F$ su $X$ tale che $F(m) = f(m)$ per ogni $m \in M$. Vogliamo un'estensione $F \in X^*$ con $\lVert F \rVert = \lVert f \rVert$.

L'algebra lineare dà subito un'estensione. Prendi una base di $M$, estendila a una base di $X$ per il lemma di Zorn, e poni $F$ uguale a $0$ sui vettori della nuova base. Ma questa $F$ può non essere limitata, e la sua norma può essere maggiore della norma di $f$. Ogni estensione soddisfa $\lVert F \rVert \ge \lVert f \rVert$, poiché $\lVert F \rVert$ è un estremo superiore su un insieme più grande. La domanda allora è se la norma può restare la stessa.

## Tre norme sul piano

::: example ex:hahn-plane (Le estensioni sul piano)
Sia $M$ il primo asse di $\mathbb{R}^2$ e $f(t, 0) = t$, quindi $\lVert f \rVert = 1$ per ciascuna delle tre norme. Ogni estensione è $F(x, y) = x + c y$ per un numero reale $c$. Per le norme duali del Capitolo 3, la norma di $F$ rispetto a $\lVert \cdot \rVert_1$ è $\max(1, |c|)$, rispetto a $\lVert \cdot \rVert_2$ è $\sqrt{1 + c^2}$ e rispetto a $\lVert \cdot \rVert_\infty$ è $1 + |c|$. Dunque le estensioni con norma $1$ sono le $F$ con $|c| \le 1$ per $\lVert \cdot \rVert_1$, e solo $F(x, y) = x$ per le altre due norme.
:::

Le tre risposte nell'@ex:hahn-plane mostrano le due situazioni che possono verificarsi. O l'estensione è unica, oppure esiste un intero intervallo di estensioni. La Sezione 4.2 mostra che ogni passo della dimostrazione generale incontra un intervallo di questo tipo, e che l'intervallo non è mai vuoto.

## Sottospazi densi e spazi di Hilbert

Due casi sono già risolti. Se $M$ è denso in $X$, allora $f$ è uniformemente continua su $M$ e $\mathbb{R}$ è completo. Dunque $f$ ha una sola estensione continua $F$ a $X$, per il teorema di estensione (@thm:cmpl-extension). Questa $F$ è lineare, per passaggio al limite nelle relazioni lineari su $M$. Si ha $|F(x)| \le \lVert f \rVert \lVert x \rVert$, per passaggio al limite nella stessa disuguaglianza su $M$. Dunque $\lVert F \rVert = \lVert f \rVert$ e non esiste altra estensione limitata. Il Capitolo 3 ha usato questo fatto per $c_{00}$ in $c_0$, $\ell^1$ e $\ell^p$.

Se $X$ è uno spazio di Hilbert e $M$ è chiuso, allora il Capitolo 2 dà la risposta (@prop:hilb-extension). Il funzionale $F = f \circ P_M$ è l'unica estensione con la stessa norma, dove $P_M$ è la proiezione ortogonale su $M$. Questa è la risposta per $\lVert \cdot \rVert_2$ nell'@ex:hahn-plane: $P_M(x, y) = (x, 0)$ e $F(x, y) = x$.

Uno spazio normato generale non ha proiezione ortogonale, e un sottospazio $M$ può non essere denso. Nell'esempio successivo nessuno dei due strumenti serve.

::: example ex:hahn-limit (Il limite su $c$)
Sia $X = \ell^\infty$ e $M = c$, lo spazio delle successioni convergenti. Il funzionale $f(x) = \lim_k x_k$ soddisfa $|f(x)| \le \lVert x \rVert_\infty$ e $f(\mathbf{1}) = 1$, quindi $\lVert f \rVert = 1$. Il sottospazio $c$ è chiuso in $\ell^\infty$ e non è denso, poiché ogni $x \in c$ ha $\lVert x - y \rVert_\infty \ge 1$ per $y = (1, -1, 1, -1, \ldots)$.
:::

Il limite dell'@ex:hahn-limit ha un'estensione a $\ell^\infty$ con norma $1$? Una formula non si vede. Una somma $F(x) = \sum_k b_k x_k$ con $b \in \ell^1$ non va bene. Se estendesse $f$, allora $b_k = F(e_k) = f(e_k) = 0$ per ogni $k$, quindi $F = 0$, mentre $f(\mathbf{1}) = 1$. La Sezione 4.7 trova un'estensione, e mostra che ogni estensione di questo tipo è un elemento nuovo del duale di $\ell^\infty$.

::: check chk:hahn-examples
1. In $\mathbb{R}^2$ con $\lVert \cdot \rVert_\infty$, sia $M$ la retta per $(1, 1)$ e $f(t, t) = t$. Trova $\lVert f \rVert$ e tutte le estensioni di $f$ con la stessa norma.
2. In $\mathbb{R}^2$ con $\lVert \cdot \rVert_1$, sia $M$ la retta per $(1, 1)$ e $f(t, t) = t$. Trova $\lVert f \rVert$ e tutte le estensioni di $f$ con la stessa norma.
3. Nell'@ex:hahn-limit, dimostra che $\lVert x - y \rVert_\infty \ge 1$ per ogni $x \in c$.
:::
