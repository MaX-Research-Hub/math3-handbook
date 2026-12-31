---
title: L'equazione di Pell negativa e quella generale
source: content/T1-elementary-number-theory/08-pell/06-pell-general.md
source_hash: "6db7b53f"
translator: agent
reviewed_by: ""
---

## L'equazione negativa

L'equazione $x^2 - d y^2 = -1$ è l'**equazione di Pell negativa**. Per $d = 2$ ammette la soluzione $(1, 1)$, mentre per $d = 3$ non ne ha nessuna: un quadrato è $0$ oppure $1$ modulo 3, quindi $x^2 \equiv -1 \pmod 3$ è impossibile. La frazione continua decide ogni caso.

::: theorem thm:pell-negative (L'equazione di Pell negativa)
L'equazione $x^2 - d y^2 = -1$ ha una soluzione intera se e solo se il periodo di $\sqrt d$ ha lunghezza dispari $k$. Allora la sua soluzione positiva minima $\eta = p_{k-1} + q_{k-1}\sqrt d$ soddisfa $\eta^2 = \varepsilon$.
:::

::: proof
Una soluzione ha $y \neq 0$, quindi cambiando i segni se ne ottiene una positiva. Per il @thm:pell-from-cf le soluzioni positive di $\pm 1$ sono $(p_{jk-1}, q_{jk-1})$ con segno $(-1)^{jk}$. Se $k$ è pari ogni segno è $+1$, e non esiste soluzione di $-1$. Se $k$ è dispari, $j = 1$ dà la soluzione positiva minima $\eta$ di $-1$, e $j = 2$ dà $\varepsilon$. Ora $\eta^2 > 1$ ha norma $(-1)^2 = 1$, quindi $\eta^2 = \varepsilon^n$ con $n \geq 1$ per il @thm:pell-all-solutions. Poiché $1 < \eta < \varepsilon$, si ha $\eta^2 < \varepsilon^2$, quindi $n = 1$.
:::

Per $d = 61$ ottieni $\eta = 29718 + 3805\sqrt{61}$ e $\eta^2 = 1766319049 + 226153980\sqrt{61}$. La @fig:pell-period-parity mostra i valori $d \leq 100$ con periodo dispari. Una condizione semplice ne esclude molti.

::: figure fig:pell-period-parity {fig=t1-pell-period-parity width=0.95}
I numeri $d \leq 100$ per i quali $x^2 - d y^2 = -1$ ha una soluzione, in arancione, e i quadrati, in grigio. Il numero piccolo in ogni cella è la lunghezza del periodo di $\sqrt d$; è dispari esattamente nelle celle arancioni. Ogni primo $p \equiv 1 \pmod 4$ è arancione.
:::

Se $x^2 - d y^2 = -1$, allora $x^2 \equiv -1$ modulo ogni primo $p \mid d$. Per la prima legge supplementare (@thm:qres-supplements), $-1$ è quadrato modulo un primo dispari $p$ solo per $p \equiv 1 \pmod 4$. Inoltre $x^2 \equiv -1 \pmod 4$ è impossibile. Quindi un $d$ con $4 \mid d$, o con un fattore primo $p \equiv 3 \pmod 4$, non ha soluzione. Il viceversa non vale: $d = 34 = 2 \cdot 17$ supera questo controllo, ma $\sqrt{34} = [5; \overline{1, 4, 1, 10}]$ ha periodo pari. Per un primo $d = p \equiv 1 \pmod 4$ esiste sempre una soluzione (@exr:pell-prime-negative).

## L'equazione generale

Ora sia $N \neq 0$ un intero qualsiasi e considera $x^2 - d y^2 = N$. Moltiplicare una soluzione $\beta = x + y\sqrt d$ per una soluzione $\varepsilon^n$ dell'equazione di Pell dà un'altra soluzione, poiché $N(\beta \varepsilon^n) = N(\beta)$. Due soluzioni di norma $N$ si dicono equivalenti se il loro quoziente è $\pm\varepsilon^n$. Ogni classe contiene una soluzione in una finestra di dimensione limitata.

::: proposition prop:pell-general-classes (Classi di soluzioni)
Sia $N \neq 0$. Ogni soluzione $\alpha > 0$ di $N(\alpha) = N$ in $\mathbb{Z}[\sqrt d]$ è $\beta \varepsilon^n$ per un unico $n \in \mathbb{Z}$ e un'unica soluzione $\beta$ con
$$
\sqrt{|N|} \leq \beta < \varepsilon \sqrt{|N|} .
$$
Un $\beta = u + v\sqrt d$ di questo tipo soddisfa $|u| \leq (\varepsilon + 1)\sqrt{|N|}/2$ e $|v| \leq (\varepsilon + 1)\sqrt{|N|}/(2\sqrt d)$. Quindi le classi sono in numero finito, e la finestra contiene un rappresentante di ognuna.
:::

::: proof
Come nel @thm:pell-all-solutions, esiste un unico $n$ tale che $\varepsilon^n \sqrt{|N|} \leq \alpha < \varepsilon^{n+1} \sqrt{|N|}$. Poni $\beta = \alpha \varepsilon^{-n}$: ha norma $N$ e appartiene alla finestra. Allora $|\beta'| = |N|/\beta$ appartiene a $(\sqrt{|N|}/\varepsilon, \sqrt{|N|}]$. Quindi $|u| = |\beta + \beta'|/2$ e $|v| = |\beta - \beta'|/(2\sqrt d)$ sono al massimo $(\varepsilon + 1)\sqrt{|N|}/2$ e $(\varepsilon + 1)\sqrt{|N|}/(2\sqrt d)$. Due soluzioni nella finestra che differiscono per un fattore $\varepsilon^j$ hanno $j = 0$, poiché la finestra è più corta di un fattore $\varepsilon$.
:::

Per trovare tutte le soluzioni, si elencano le coppie $(u, v)$ ammesse da queste stime, che sono in numero finito, si tengono quelle di norma $N$ e si moltiplica ognuno per $\pm\varepsilon^n$. Se l'elenco è vuoto, l'equazione non ha soluzione.

::: example ex:pell-general-7 (L'equazione $x^2 - 2y^2 = 7$)
Qui $\varepsilon = 3 + 2\sqrt 2 \approx 5.83$ e $\sqrt 7 \approx 2.65$, quindi $|v| \leq 6.83 \cdot 2.65/(2\sqrt 2) < 6.4$. Provando $v = 0, \dots, 6$, i numeri $7 + 2v^2$ sono quadrati solo per $v = 1$ e $v = 3$. La finestra $[2.65, 15.42)$ contiene $3 + \sqrt 2 \approx 4.41$ e $5 + 3\sqrt 2 \approx 9.24$, ma non $3 - \sqrt 2$ né $5 - 3\sqrt 2$. Quindi ci sono due classi, e ogni soluzione è $\pm(3 + \sqrt 2)\varepsilon^n$ oppure $\pm(5 + 3\sqrt 2)\varepsilon^n$. La @fig:pell-general le mostra.
:::

::: figure fig:pell-general {fig=t1-pell-general width=0.7}
Il ramo destro di $x^2 - 2y^2 = 7$ con i suoi punti a coordinate intere. La classe di $3 + \sqrt 2$ è blu e la classe di $5 + 3\sqrt 2$ è arancione; i rappresentanti nella finestra $(3, 1)$ e $(5, 3)$ sono disegnati più grandi. Salendo lungo il ramo, i colori si alternano.
:::

Il coniugato di una classe è ancora una classe: $3 - \sqrt 2 = (5 + 3\sqrt 2)\varepsilon^{-1}$, quindi qui le due classi sono coniugate tra loro. Per $N = \pm 1$ c'è una sola classe, per il @thm:pell-all-solutions. Il Capitolo 9 incontra altre equazioni di grado 2, e T2 spiega le classi attraverso gli ideali nei campi quadratici.

::: check chk:pell-general
1. Dimostra che $x^2 - 7y^2 = -1$ non ha soluzione in due modi: modulo 7 e con il periodo di $\sqrt 7$.
2. $\sqrt{17}$ ha periodo dispari? Trova la soluzione positiva minima di $x^2 - 17y^2 = -1$.
3. Trova la stima di $|v|$ data dalla finestra per $x^2 - 3y^2 = -2$.
:::
