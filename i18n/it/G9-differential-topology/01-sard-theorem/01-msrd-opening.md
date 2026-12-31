---
title: Una funzione può crescere con derivata nulla?
source: content/G9-differential-topology/01-sard-theorem/01-msrd-opening.md
source_hash: "856ffbc9"
translator: agent
reviewed_by: ""
---

Sia $f \colon M \to N$ un'applicazione di classe $C^1$ tra varietà lisce. Come in G4, un punto $p \in M$ è critico se il differenziale $df_p$ non è suriettivo, e l'immagine di un punto critico è un [[critical-value-smooth-map|valore critico]] (@def:sie-critical-point, @def:sie-regular-value). Per una funzione reale, critico significa $df_p = 0$.

## Una variabile

::: example ex:msrd-circle (Una circonferenza di punti critici)
Sia $f(x, y) = (x^2 + y^2 - 1)^2$. Allora $df = 4(x^2 + y^2 - 1)(x \, dx + y \, dy)$. I punti critici sono l'origine e tutti i punti della circonferenza unitaria. Ci sono solo due valori critici: $f = 1$ nell'origine e $f = 0$ sulla circonferenza.
:::

Dobbiamo quindi contare i valori e non i punti. Prendi una funzione $f \colon [a, b] \to \mathbb{R}$ di classe $C^1$ e sia $\varepsilon > 0$. La derivata è uniformemente continua. Esiste quindi un $\delta > 0$ tale che $|f'| \leq \varepsilon$ su ogni intervallo di lunghezza al più $\delta$ che contiene un punto critico. Dividi $[a, b]$ in $s$ intervalli di lunghezza $(b - a)/s \leq \delta$. Un intervallo con un punto critico ha immagine di lunghezza al più $\varepsilon(b - a)/s$. Queste immagini hanno quindi lunghezza totale al più
$$ s \cdot \varepsilon \, \frac{b - a}{s} = \varepsilon(b - a) . $$ {#eq:msrd-line}
I valori critici hanno quindi misura nulla. Non è detto che siano numerabili.

::: example ex:msrd-uncountable (Un'infinità non numerabile di valori critici)
Sia $K$ l'insieme di Cantor dei terzi medi. Per la @prop:pou-zero-set esiste una funzione liscia $w \colon \mathbb{R} \to [0, 1]$ che è $0$ esattamente su $K$. Sia $W(x) = \int_0^x w(t) \, dt$. I punti critici della funzione liscia $W$ sono i punti di $K$. Se $x < y$, l'intervallo $(x, y)$ contiene un punto fuori da $K$, poiché $K$ non contiene intervalli. Quindi $w$ è positiva su qualche sottointervallo e $W(x) < W(y)$. Quindi $W$ è iniettiva e i suoi valori critici non sono numerabili (@thm:cpt-cantor-set).
:::

## Due variabili

Prova lo stesso conteggio per una funzione di classe $C^1$ sul quadrato unitario, con $s^2$ quadratini di lato $1/s$. L'immagine di un quadratino con un punto critico ha diametro al più $\varepsilon\sqrt{2}/s$ se $s$ è grande. La somma su tutti i quadratini è $\varepsilon\sqrt{2} \, s$, e $s$ tende all'infinito.

Con due derivate il conteggio migliora. Sia $f$ di classe $C^2$ e $df_p = 0$. Per la formula di Taylor (@thm:taylor-higher-order-rn) esiste una costante $c$ tale che $|f(q) - f(p)| \leq c|q - p|^2$ vicino a $p$. Un quadratino con un punto critico ha quindi immagine di diametro al più $4c/s^2$ e la somma è al più $4c$. Questo non è ancora zero. Ma ci servono solo i valori nei punti critici. Sia $q = p + v$ anch'esso critico. Le derivate prime di $f$ sono $0$ sia in $p$ sia in $q$. Con la matrice $D^2f(p)$ delle derivate seconde, la formula di Taylor per $\nabla f$ e per $f$ dà
$$ 0 = \nabla f(q) = D^2f(p)v + o(|v|) , \qquad f(q) - f(p) = \tfrac12 v \cdot D^2f(p)v + o(|v|^2) = o(|v|^2) . $$
I termini d'errore sono uniformi sul quadrato unitario, perché le derivate seconde sono uniformemente continue. Quindi se $s$ è grande, i punti critici in un quadratino hanno valori in un intervallo di lunghezza $\varepsilon/s^2$. La somma è al più $\varepsilon$ e i valori critici di una funzione di classe $C^2$ sul piano hanno misura nulla.

## Tre variabili

La difficoltà comincia dal terzo ordine. Nello spazio ci sono $s^3$ cubi, e vorremmo avere
$$ |f(q) - f(p)| \leq \varepsilon |q - p|^3 \qquad \text{per punti critici } p \text{ e } q \text{ vicini tra loro.} $$ {#eq:msrd-wish}
Ma tre derivate non danno questa stima.

::: example ex:msrd-third-order (Coppie di punti critici)
Sia $b(y) = y^8\bigl(2 + \sin\frac1y\bigr)$ e $b(0) = 0$. Questa funzione è di classe $C^3$, così come $f(x, y, z) = x^3 - 3b(y)x$. Vale $b'(y) = y^6\bigl(8y(2 + \sin\frac1y) - \cos\frac1y\bigr)$. La parentesi cambia segno infinite volte per $y \to 0$, quindi esistono punti $y_n \to 0$ con $y_n > 0$ e $b'(y_n) = 0$. Sia $a_n = \sqrt{b(y_n)}$. I punti $(a_n, y_n, 0)$ e $(-a_n, y_n, 0)$ sono critici e i loro valori sono $-2a_n^3$ e $2a_n^3$. La distanza è $2a_n$ e i valori differiscono di $4a_n^3 = \frac12(2a_n)^3$. Quindi l'@eq:msrd-wish è falsa vicino all'origine per $\varepsilon < \frac12$.
:::

Con tre o più variabili non possiamo trattare i punti critici come un unico insieme. La @sec:msrd-flat taglia questo insieme in una quantità numerabile di pezzi, e lungo ogni pezzo dà la stima di cui abbiamo bisogno.

In generale, un'applicazione da $\mathbb{R}^m$ a $\mathbb{R}^n$ ha $s^m$ cubetti di lato $1/s$. Se le immagini dei cubetti cattivi hanno diametro dell'ordine di $s^{-k}$, i loro volumi sono dell'ordine di $s^{-kn}$. La somma resta limitata se $kn \geq m$. Per una funzione, $n = 1$, ci si aspetta che servano $m$ derivate.

## Che cosa aggiunge questo capitolo a G4

Il teorema di Sard (@thm:pou-sard) afferma che i valori critici di un'applicazione liscia hanno misura nulla. La sua dimostrazione in G4 consuma una derivata a ogni cambio di coordinate, quindi richiede più derivate di quante ne richieda il teorema. In questo capitolo $k \geq m - n + 1$ derivate bastano se $m \geq n$, e una derivata basta se $m < n$ (@thm:msrd-morse-sard). La @sec:msrd-sharp mostra che una derivata in meno non basta.

::: check chk:msrd-opening
1. Trova i punti critici e i valori critici di $f(x, y) = x^2(y - 1)$.
2. La funzione di Cantor (N3, Capitolo 12) è costante su ogni intervallo complementare di $K$ e manda $K$ su $[0, 1]$. Perché questo non contraddice il conteggio dell'@eq:msrd-line?
3. Sia $f \colon \mathbb{R}^2 \to \mathbb{R}$ di classe $C^1$ con un numero finito di valori critici. I suoi punti critici possono formare un insieme aperto non vuoto?
:::
