---
title: "La funzione inversa"
source: content/S17-functions-and-graphs/06-inverse/02-finv-inverse.md
source_hash: "de23e4fb"
translator: agent
reviewed_by: ""
---

Sia $f$ iniettiva. Ogni uscita $y$ di $f$ proviene da un solo ingresso $x$. La macchina inversa prende $y$ e restituisce quell'$x$. In questa sezione la definiamo, dimostriamo le due regole che la descrivono e impariamo a trovarne la formula.

## La definizione

::: definition def:finv-inverse (Funzione inversa)
Sia $f$ una funzione iniettiva con dominio $A$ e immagine $B$. L'inversa di $f$ è la funzione $f^{-1}$ con dominio $B$ tale che, per ogni $y$ in $B$, $f^{-1}(y)$ è il numero $x$ in $A$ con $f(x) = y$.
:::

Il numero $x$ nella definizione esiste, perché $y$ appartiene all'immagine di $f$. È unico, perché $f$ è iniettiva. Quindi $f^{-1}$ è una funzione. Si legge $f^{-1}$ come «$f$ inversa». L'**inversa** di $f$ scambia i ruoli di ingressi e uscite:
$$ f^{-1}(y) = x \quad \text{esattamente quando} \quad f(x) = y, $$
per $x$ in $A$ e $y$ in $B$. Quindi il dominio di $f^{-1}$ è l'immagine di $f$, e l'immagine di $f^{-1}$ è il dominio di $f$. Una funzione che non è iniettiva non ha inversa: un'uscita $y = f(x_1) = f(x_2)$ con $x_1 \ne x_2$ richiederebbe due valori $f^{-1}(y)$.

Per una funzione su un insieme finito, invertiamo le frecce. La @fig:finv-arrows mostra una funzione iniettiva $f$ su $\{1, 2, 3, 4\}$ con $f(1) = 3$, $f(2) = 1$, $f(3) = 4$ e $f(4) = 2$. Le frecce invertite danno $f^{-1}(3) = 1$, $f^{-1}(1) = 2$, $f^{-1}(4) = 3$ e $f^{-1}(2) = 4$.

::: figure fig:finv-arrows {fig=s17-finv-arrows width=0.8}
(a) Le frecce di una funzione iniettiva $f$. (b) Le stesse frecce invertite danno $f^{-1}$. (c) La funzione $g$ manda 1 e 3 sullo stesso valore 2, quindi le frecce invertite farebbero partire due frecce da 2: $g$ non ha inversa.
:::

## Le regole di annullamento

La macchina $f^{-1}$ annulla l'effetto di $f$, e $f$ annulla l'effetto di $f^{-1}$. Nel linguaggio del Capitolo 5, entrambe le composizioni sono funzioni identità.

::: proposition prop:finv-cancel (Le regole di annullamento)
Sia $f$ iniettiva con dominio $A$ e immagine $B$. Allora

1. $f^{-1}\big(f(x)\big) = x$ per ogni $x$ in $A$;
2. $f\big(f^{-1}(y)\big) = y$ per ogni $y$ in $B$.
:::

::: proof
1. Sia $x$ in $A$ e poni $y = f(x)$. Allora $y$ è in $B$, e $x$ è il numero in $A$ con $f(x) = y$. Per la @def:finv-inverse, $f^{-1}(y) = x$.
2. Sia $y$ in $B$ e poni $x = f^{-1}(y)$. Per la @def:finv-inverse, $x$ è in $A$ e $f(x) = y$.
:::

Le regole di annullamento ci dicono anche quando un candidato per $f^{-1}$ è quello giusto.

::: proposition prop:finv-check (Un criterio per l'inversa)
Sia $f$ con dominio $A$ e immagine $B$, e sia $g$ una funzione con dominio $B$. Supponiamo che $g(f(x)) = x$ per ogni $x$ in $A$, e che $f(g(y)) = y$ per ogni $y$ in $B$. Allora $f$ è iniettiva e $g = f^{-1}$.
:::

::: proof
Sia $f(x_1) = f(x_2)$. Applica $g$ a entrambi i membri: $x_1 = g(f(x_1)) = g(f(x_2)) = x_2$. Quindi $f$ è iniettiva e $f^{-1}$ esiste con dominio $B$. Sia $y$ in $B$ e poni $x = g(y)$. Poiché $y$ è nell'immagine di $f$, si ha $y = f(a)$ per qualche $a$ in $A$. Allora $x = g(f(a)) = a$, quindi $x$ è in $A$. Inoltre $f(x) = f(g(y)) = y$. Per la @def:finv-inverse, $f^{-1}(y) = x = g(y)$.
:::

## Trovare una formula

Per trovare una formula di $f^{-1}$, risolviamo l'equazione $y = f(x)$ rispetto a $x$. Ogni passo deve essere reversibile, in modo da trovare esattamente un $x$ per ogni $y$ nell'immagine. Il risultato è $x = f^{-1}(y)$. Molti libri poi rinominano la variabile e scrivono $f^{-1}(x)$, in modo che l'ingresso sia di nuovo chiamato $x$. Il nome dell'ingresso non conta, come spiegato nel Capitolo 5.

::: example ex:finv-linear (Una funzione lineare)
Sia $f(x) = 2x + 3$. Risolvi $y = 2x + 3$: $x = \frac{y - 3}{2}$. Quindi $f^{-1}(y) = \frac{y - 3}{2}$, oppure $f^{-1}(x) = \frac{x - 3}{2}$. Verifica con la @prop:finv-check: $f^{-1}(f(x)) = \frac{(2x + 3) - 3}{2} = x$ e $f(f^{-1}(x)) = 2 \cdot \frac{x - 3}{2} + 3 = x$.
:::

Il serbatoio dell'apertura del capitolo funziona nello stesso modo. Da $V = 200 + 15t$ si ricava $t = \frac{V - 200}{15}$. Nel contesto, il dominio di $f$ è l'intervallo di tempo in cui la pompa funziona, e il dominio di $f^{-1}$ è l'insieme dei volumi che il serbatoio raggiunge.

::: example ex:finv-fraction (Una frazione)
Sia $f(x) = \frac{x + 1}{x - 2}$ con $x \ne 2$. Trova $f^{-1}$ con il suo dominio.

Risolvi $y = \frac{x + 1}{x - 2}$ rispetto a $x$. Moltiplica per $x - 2$: $y(x - 2) = x + 1$, quindi $yx - 2y = x + 1$, e $x(y - 1) = 2y + 1$. Per $y \ne 1$ si ottiene $x = \frac{2y + 1}{y - 1}$. Per $y = 1$ l'equazione diventa $0 = 3$, che non ha soluzioni. Quindi l'immagine di $f$ è l'insieme di tutti i $y \ne 1$, ogni $y$ di questo insieme proviene da un solo $x$, e
$$ f^{-1}(x) = \frac{2x + 1}{x - 1}, \qquad x \ne 1. $$
Verifica: $f^{-1}(f(0)) = f^{-1}\left(-\frac12\right) = \frac{-1 + 1}{-\frac32} = 0$.
:::

Questo esempio mostra un vantaggio in più. Risolvere $y = f(x)$ rispetto a $x$ significa anche trovare l'immagine di $f$: l'immagine è l'insieme dei $y$ per i quali esiste una soluzione.

::: example ex:finv-cube-root (Un cubo)
Sia $f(x) = x^3 + 1$. Risolvi $y = x^3 + 1$: $x^3 = y - 1$. Per la @prop:finv-cube, il cubo assume ogni valore una sola volta, e il numero il cui cubo è $y - 1$ è la radice cubica $\sqrt[3]{y - 1}$. Quindi $f^{-1}(x) = \sqrt[3]{x - 1}$, con dominio $\mathbb{R}$.
:::

::: pitfall pit:finv-reciprocal (L'inversa non è il reciproco)
L'esponente $-1$ in $f^{-1}$ non è un esponente del valore. Per $f(x) = 2x$, l'inversa è $f^{-1}(x) = \frac x2$, ma il reciproco è $\frac{1}{f(x)} = \frac{1}{2x}$. Per $x = 4$ il primo vale 2 e il secondo vale $\frac18$. La notazione è coerente invece con le iterate del Capitolo 5: $f^2 = f \circ f$, e $f^{-1}$ è la funzione che annulla una $f$. Scriviamo il reciproco come $\frac{1}{f(x)}$ o $\big(f(x)\big)^{-1}$, con le parentesi.
:::

::: check chk:finv-inverse
1. Trova l'inversa di $f(x) = \frac{x - 4}{3}$ e verificala con entrambe le regole di annullamento.
2. Trova l'inversa di $f(x) = \frac{3x}{x + 2}$ con $x \ne -2$, e l'immagine di $f$.
3. Sia $f$ iniettiva con $f(2) = 7$ e $f(5) = -1$. Trova $f^{-1}(7)$, $f^{-1}(-1)$ e $f\big(f^{-1}(7)\big)$.
:::
