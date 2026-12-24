---
title: "Regole per le inverse"
source: content/S17-functions-and-graphs/06-inverse/05-finv-rules.md
source_hash: "0d0afe56"
translator: agent
reviewed_by: ""
---

Le inverse seguono alcune regole, simili alle regole per i reciproci dei numeri. In questa sezione le dimostriamo con il criterio della @prop:finv-check, e incontriamo funzioni che sono la propria inversa.

## L'inversa dell'inversa

::: theorem thm:finv-double (L'inversa dell'inversa)
Sia $f$ iniettiva con dominio $A$ e immagine $B$. Allora $f^{-1}$ è iniettiva con immagine $A$, e $(f^{-1})^{-1} = f$.
:::

::: proof
Applica la @prop:finv-check alla funzione $f^{-1}$, con dominio $B$ e immagine $A$, e al candidato $g = f$, con dominio $A$. Per la @prop:finv-cancel, $f(f^{-1}(y)) = y$ per ogni $y$ in $B$, e $f^{-1}(f(x)) = x$ per ogni $x$ in $A$. Queste sono le due condizioni della @prop:finv-check. Quindi $f^{-1}$ è iniettiva e la sua inversa è $f$.
:::

Nel linguaggio delle macchine: se si fa funzionare la macchina inversa al contrario, si ottiene la macchina originale. Nel linguaggio dei grafici: due simmetrie rispetto alla stessa retta restituiscono il grafico originale.

## L'inversa di una composizione

Prima le calze, poi le scarpe. Per annullare questa sequenza, togliti prima le scarpe e poi le calze. L'ultimo passo si annulla per primo. Lo stesso vale per le macchine in fila.

::: theorem thm:finv-composite (L'inversa di una composizione)
Sia $f$ iniettiva con dominio $A$ e immagine $B$, e sia $g$ iniettiva con dominio $B$ e immagine $C$. Allora $g \circ f$ è iniettiva con dominio $A$ e immagine $C$, e
$$ (g \circ f)^{-1} = f^{-1} \circ g^{-1}. $$
:::

::: proof
Il dominio di $g \circ f$ è $A$, poiché ogni $f(x)$ appartiene a $B$, il dominio di $g$. Ogni $z$ in $C$ è $g(y)$ per qualche $y$ in $B$, e questo $y$ è $f(x)$ per qualche $x$ in $A$. Quindi l'immagine di $g \circ f$ è $C$. La funzione $h = f^{-1} \circ g^{-1}$ ha dominio $C$. Per il @thm:fcomp-assoc e la @prop:finv-cancel, per ogni $x$ in $A$,
$$ h\big((g \circ f)(x)\big) = f^{-1}\Big(g^{-1}\big(g(f(x))\big)\Big) = f^{-1}\big(f(x)\big) = x, $$
e per ogni $z$ in $C$,
$$ (g \circ f)\big(h(z)\big) = g\Big(f\big(f^{-1}(g^{-1}(z))\big)\Big) = g\big(g^{-1}(z)\big) = z. $$
Per la @prop:finv-check, $g \circ f$ è iniettiva e la sua inversa è $h$.
:::

La @fig:finv-socks mostra le due file di macchine. La fila diretta applica $f$ e poi $g$. La fila inversa applica $g^{-1}$ e poi $f^{-1}$.

::: figure fig:finv-socks {fig=s17-finv-socks width=1}
In alto, la fila $f$ poi $g$ porta $x$ a $z = g(f(x))$. In basso, la fila inversa $g^{-1}$ poi $f^{-1}$ riporta $z$ a $x$. La macchina che agisce per ultima nella fila diretta agisce per prima nella fila inversa.
:::

::: example ex:finv-linear-rows (Una funzione lineare come fila)
La funzione $f(x) = 3x - 5$ è la fila «moltiplica per 3, poi sottrai 5». Per il @thm:finv-composite, l'inversa è la fila «aggiungi 5, poi dividi per 3». Quindi $f^{-1}(x) = \frac{x + 5}{3}$. In generale, $ax + b$ con $a \ne 0$ è la fila $m_a$ poi $s_b$, nella notazione del Capitolo 5, e la sua inversa è la fila $s_{-b}$ poi $m_{1/a}$:
$$ (s_b \circ m_a)^{-1} = m_{1/a} \circ s_{-b}, \qquad \text{cioè} \qquad (ax + b) \text{ ha inversa } \frac{x - b}{a}. $$
:::

::: example ex:finv-moved (L'inversa di una funzione traslata)
Sia $f$ iniettiva e sia $g(x) = f(x - h) + k$. Trova $g^{-1}$.

Per la @prop:fcomp-moves, $g = s_k \circ f \circ s_{-h}$. L'inversa di $s_c$ è $s_{-c}$. Per il @thm:finv-composite, applicato due volte, $g^{-1} = s_h \circ f^{-1} \circ s_{-k}$, cioè
$$ g^{-1}(x) = f^{-1}(x - k) + h. $$
Il grafico di $g$ è il grafico di $f$ traslato di $h$ a destra e di $k$ in alto. Il grafico di $g^{-1}$ è il grafico di $f^{-1}$ traslato di $k$ a destra e di $h$ in alto. La simmetria rispetto alla retta $y = x$ scambia le due direzioni delle traslazioni.
:::

## Funzioni che sono la propria inversa

Alcune macchine si annullano da sole. La macchina «cambia il segno» porta 5 a $-5$ e $-5$ di nuovo a 5.

::: proposition prop:finv-self (Funzioni inverse di sé stesse)
Sia $f$ una funzione con dominio $A$ tale che $f(x)$ appartenga ad $A$ per ogni $x$ in $A$, e $f(f(x)) = x$ per ogni $x$ in $A$. Allora $f$ è iniettiva, la sua immagine è $A$, e $f^{-1} = f$. Il suo grafico è simmetrico di sé stesso rispetto alla retta $y = x$.
:::

::: proof
Ogni $x$ in $A$ è uguale a $f(f(x))$, quindi è un valore di $f$. Poiché tutti i valori appartengono ad $A$, l'immagine di $f$ è $A$. Applica ora la @prop:finv-check con $B = A$ e $g = f$: entrambe le condizioni dicono $f(f(x)) = x$. Quindi $f$ è iniettiva e $f^{-1} = f$. L'ultima frase segue dal @thm:finv-mirror.
:::

Le funzioni $x \mapsto -x$, $x \mapsto c - x$ e $x \mapsto \frac1x$ per $x \ne 0$ sono la propria inversa. Lo è anche $f(x) = \frac{x + 1}{x - 1}$ per $x \ne 1$, che hai incontrato nel Capitolo 5. La @fig:finv-self mostra due grafici di questo tipo. Entrambi sono simmetrici rispetto alla retta $y = x$.

::: figure fig:finv-self {fig=s17-finv-self width=1}
(a) Il grafico di $y = \frac1x$ e (b) il grafico di $y = \frac{x + 1}{x - 1}$. Ciascun grafico è simmetrico di sé stesso rispetto alla retta $y = x$ (tratteggiata), quindi ciascuna funzione è la propria inversa.
:::

::: example ex:finv-self-check (Una funzione che si annulla da sola)
Dimostra che $f(x) = \frac{2x + 5}{x - 2}$ con $x \ne 2$ è la propria inversa.

Prima di tutto, $f(x) \ne 2$: l'equazione $\frac{2x + 5}{x - 2} = 2$ dà $2x + 5 = 2x - 4$, che è impossibile. Quindi $f(x)$ appartiene al dominio. Allora
$$ f(f(x)) = \frac{2 \cdot \frac{2x + 5}{x - 2} + 5}{\frac{2x + 5}{x - 2} - 2} = \frac{2(2x + 5) + 5(x - 2)}{(2x + 5) - 2(x - 2)} = \frac{9x}{9} = x. $$
Nel passo intermedio abbiamo moltiplicato il numeratore e il denominatore per $x - 2$. Per la @prop:finv-self, $f^{-1} = f$.
:::

::: pitfall pit:finv-composite-order (L'ordine delle inverse)
L'inversa di $g \circ f$ è $f^{-1} \circ g^{-1}$, non $g^{-1} \circ f^{-1}$. Per $f(x) = x + 1$ e $g(x) = 2x$, si ottiene $(g \circ f)(x) = 2x + 2$ con inversa $\frac x2 - 1$. La fila corretta $f^{-1} \circ g^{-1}$ dà $\frac x2 - 1$. La fila sbagliata $g^{-1} \circ f^{-1}$ dà $\frac{x - 1}{2}$, che è diverso per ogni $x$.
:::

::: check chk:finv-rules
1. Scrivi $f(x) = \frac{x}{4} + 7$ come fila di due macchine e trova $f^{-1}$ dalla fila invertita.
2. Sia $f(x) = x^3$ e $g(x) = 2x - 1$. Trova $(g \circ f)^{-1}$ e $(f \circ g)^{-1}$.
3. Dimostra che $f(x) = 6 - x$ è la propria inversa. Dove il suo grafico incontra la retta $y = x$?
:::
