---
title: Che cosa si dimentica di un punto doppio
source: content/G13-schemes/01-locally-ringed-spaces/01-lrs-opening.md
source_hash: "843a32e1"
translator: agent
reviewed_by: ""
---

## Due rette che attraversano una parabola

Sia $k$ un campo e $c \in k$. La parabola $y = x^2$ ha anello delle funzioni $k[x, y]/(y - x^2) \cong k[x]$, poiché possiamo scrivere $x^2$ al posto di $y$. I punti sulla retta $y = c$ soddisfano entrambe le equazioni, quindi l'anello naturale per essi è
$$ k[x, y]/(y - x^2, \ y - c) \cong k[x]/(x^2 - c) . $$ {#eq:lrs-parabola}
La divisione per $x^2 - c$ lascia un resto $a + bx$. Quindi le classi di $1$ e $x$ formano una base, e la dimensione è $2$ per ogni $k$ e ogni $c$.

::: example ex:lrs-parabola (Quattro intersezioni con una parabola)
1. *La retta $y = 1$, con $1 + 1 \ne 0$ in $k$.* Qui $x^2 - 1 = (x - 1)(x + 1)$ con due fattori distinti. Per il teorema cinese dei resti (@thm:rcrt-crt), $p \mapsto (p(1), p(-1))$ dà un isomorfismo con $k \times k$. Ci sono due punti, e una funzione è una coppia di valori.
2. *La retta $y = 0$.* L'anello è $k[x]/(x^2)$. Scrivi $\varepsilon$ per la classe di $x$. Allora $\varepsilon \ne 0$ e $\varepsilon^2 = 0$. C'è un solo punto.
3. *La retta $y = 1$, con $1 + 1 = 0$ in $k$.* Ora $x^2 - 1 = (x - 1)^2$, e con $u = x - 1$ l'anello è $k[u]/(u^2)$. Questa retta è tangente alla parabola, e infatti la derivata $2x$ è $0$ in ogni punto.
4. *La retta $y = -1$ su $k = \mathbb{R}$.* L'anello è $\mathbb{R}[x]/(x^2 + 1) \cong \mathbb{C}$. Una figura mostra una retta che non incontra la parabola. Ma l'anello non è $0$, e la sua dimensione è comunque $2$.
:::

G7 conserva solo l'insieme degli zeri, e lì $k$ è algebricamente chiuso. Vede due punti nel primo caso e un solo punto nel secondo e nel terzo, e non conosce il quarto. L'anello contiene il numero $2$ in tutti i casi.

## Una funzione con valore zero ovunque

Un polinomio $p$ è una funzione sulla parabola. La sua restrizione al punto doppio è la sua classe in $k[\varepsilon] = k[x]/(x^2)$, e per lo sviluppo di $p$ in potenze di $x$ tale classe è
$$ p(\varepsilon) = p(0) + p'(0) \, \varepsilon . $$ {#eq:lrs-derivative}
Quindi il punto doppio ricorda il valore nell'origine e la derivata lungo la retta tangente. L'insieme $\{0\}$ ricorda solo il valore.

Quali sono i valori di una funzione nel punto doppio? Un valore in $k$ in un punto è l'immagine della funzione con un omomorfismo di $k$-algebre a valori in $k$. Per $k[x]/(x^2 - 1)$ ce ne sono due, $x \mapsto 1$ e $x \mapsto -1$. Per $k[\varepsilon]$ c'è solo $a + b\varepsilon \mapsto a$, poiché l'immagine di $\varepsilon$ ha quadrato $0$. Quindi la funzione $\varepsilon$ ha valore $0$ nell'unico punto, e $\varepsilon \ne 0$.

::: pitfall pit:lrs-values (I valori non determinano una funzione)
In G7 una funzione regolare è $0$ quando tutti i suoi valori sono $0$. In questo libro una funzione è un elemento di un anello, e questo può non valere. Per dimostrare che due funzioni sono uguali, confronta i loro germi, non i loro valori.
:::

## Che cosa dobbiamo costruire

Il punto doppio non è uno spazio con funzioni nel senso di G7 (@def:vspc-space). Abbiamo bisogno di tre cose al suo posto.

- *Un anello per ogni aperto.* Costruiamo fasci di anelli da una base (@sec:lrs-basis) e dai pezzi di un ricoprimento (@sec:lrs-gluing), e li trasportiamo lungo applicazioni (@sec:lrs-images). Uno spazio con un fascio di questo tipo è uno spazio anellato (@sec:lrs-ringed).
- *Un luogo per i valori.* Richiediamo che ogni spiga abbia esattamente un ideale massimale (@sec:lrs-local). Allora una funzione ha un valore in ogni punto, in un campo che può variare col punto (@sec:lrs-values).
- *Le applicazioni giuste.* Un'applicazione deve rispettare i valori. Quando le funzioni non sono applicazioni, questa è una condizione separata (@prop:lrs-vanish).

::: check chk:lrs-opening
1. Taglia la curva $y = x^3$ con la retta $y = 0$. Qual è la dimensione dell'anello su $k$, e che cosa ricorda l'anello di un polinomio $p(x)$?
2. Sia $1 + 1 \ne 0$ in $k$. Quale elemento di $k[x]/(x^2 - 1)$ ha valore $1$ in $x = 1$ e valore $0$ in $x = -1$?
3. Taglia la parabola con la retta $y = 2$ su $k = \mathbb{Q}$. Quale anello ottieni, e quanti omomorfismi di $\mathbb{Q}$-algebre in $\mathbb{Q}$ ha?
:::
