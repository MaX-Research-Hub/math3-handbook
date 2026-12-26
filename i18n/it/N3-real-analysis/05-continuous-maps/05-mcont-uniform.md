---
title: Continuità uniforme e applicazioni lipschitziane
source: content/N3-real-analysis/05-continuous-maps/05-mcont-uniform.md
source_hash: "e6947411"
translator: agent
reviewed_by: ""
---

Nella @def:mcont-continuous il numero $\delta$ può dipendere dal punto $x$. Su $(0, 1]$ la funzione $1/x$ è continua, e vicino a $0$ servono $\delta$ sempre più piccoli per lo stesso $\varepsilon$. Il Capitolo 3 ha introdotto le applicazioni per cui un solo $\delta$ vale in tutti i punti e le ha usate per estendere applicazioni al completamento (@thm:cmpl-extension). Questa sezione le studia.

::: definition def:mcont-uniformly-continuous (Applicazione uniformemente continua)
Un'applicazione $f \colon X \to Y$ è un'**applicazione uniformemente continua** quando per ogni $\varepsilon > 0$ esiste un $\delta > 0$ tale che
$$ d_Y(f(x), f(y)) < \varepsilon \quad \text{per ogni } x, y \in X \text{ con } d_X(x, y) < \delta . $$
:::

::: lean def:mcont-uniformly-continuous
:::

L'unica differenza rispetto alla continuità è l'ordine delle parole. La continuità dice: per ogni $x$ e ogni $\varepsilon$ esiste un $\delta$. La continuità uniforme dice: per ogni $\varepsilon$ esiste un $\delta$ che funziona per tutti gli $x$. Per le funzioni reali su un intervallo questo è la @def:uniformly-continuous di N1. Una funzione uniformemente continua è continua.

Due successioni mostrano che un'applicazione non è uniformemente continua. Se esistono un $\varepsilon > 0$ e punti $x_n, y_n$ tali che $d(x_n, y_n) \to 0$ e $d(f(x_n), f(y_n)) \ge \varepsilon$, allora nessun $\delta$ va bene per questo $\varepsilon$. Su $(0, 1]$, i punti $x_n = 1/n$ e $y_n = 1/(n + 1)$ lo mostrano per $1/x$, con $\varepsilon = 1$. Su $\mathbb{R}$, i punti $x_n = n$ e $y_n = n + 1/n$ lo mostrano per $x^2$ (@exr:mcont-square-not-uniform).

::: theorem thm:mcont-heine-cantor (Teorema di Heine-Cantor)
Sia $K$ uno spazio metrico compatto. Ogni applicazione continua $f \colon K \to Y$ è uniformemente continua.
:::

::: proof
Supponiamo che $f$ non sia uniformemente continua. Allora esiste un $\varepsilon > 0$ per cui non esiste alcun $\delta$, quindi per ogni $n$ ci sono punti $x_n, y_n \in K$ tali che $d(x_n, y_n) < 1/n$ e $d(f(x_n), f(y_n)) \ge \varepsilon$. Poiché $K$ è sequenzialmente compatto (@thm:cpt-sequential-equivalence), una sottosuccessione $x_{n_k}$ converge a un punto $x \in K$. Allora $d(y_{n_k}, x) \le d(y_{n_k}, x_{n_k}) + d(x_{n_k}, x) \to 0$, quindi anche $y_{n_k} \to x$. Per la continuità in $x$, sia $f(x_{n_k})$ che $f(y_{n_k})$ tendono a $f(x)$. Dunque $d(f(x_{n_k}), f(y_{n_k})) \to 0$, il che contraddice $d(f(x_{n_k}), f(y_{n_k})) \ge \varepsilon$.
:::

::: lean thm:mcont-heine-cantor
:::

Per $K = [a, b]$ questo è il teorema di N1 (@thm:heine-cantor). L'@exr:mcont-heine-cantor-lebesgue dà una seconda dimostrazione con un numero di Lebesgue, più vicina alla dimostrazione di Heine del 1872.

## Applicazioni di Lipschitz e di Hölder

Il modo più semplice di dimostrare la continuità uniforme è una disuguaglianza tra distanze.

::: definition def:mcont-lipschitz (Applicazione lipschitziana)
Un'applicazione $f \colon X \to Y$ è un'**applicazione lipschitziana** quando esiste un numero $L \ge 0$ tale che
$$ d_Y(f(x), f(y)) \le L\, d_X(x, y) \quad \text{per ogni } x, y \in X . $$
Un $L$ di questo tipo è una costante di Lipschitz di $f$.
:::

::: lean def:mcont-lipschitz
:::

Un'applicazione lipschitziana con costante $L > 0$ è uniformemente continua, con $\delta = \varepsilon / L$. Gli esempi della @sec:mcont-continuity sono applicazioni lipschitziane. La distanza da un insieme ha costante $1$, e lo stesso vale per la valutazione in un punto di $C[a, b]$ con $d_\infty$. L'integrale ha costante $b - a$ per $d_\infty$ e $1$ per $d_1$. Un'isometria ha costante $1$. In N1, il teorema di Picard usava una condizione di Lipschitz in una variabile (@def:lipschitz).

Per una funzione derivabile $f$ su un intervallo con $|f'(x)| \le L$ per ogni $x$, il teorema di Lagrange (@thm:mean-value) dà $|f(x) - f(y)| = |f'(\xi)|\, |x - y| \le L |x - y|$. Quindi $\sin$ è una funzione lipschitziana su $\mathbb{R}$ con costante $1$, e $x^2$ lo è su $[-R, R]$ con costante $2R$. Viceversa, una funzione lipschitziana e derivabile soddisfa $|f'| \le L$, poiché ogni rapporto incrementale ha valore assoluto al più $L$.

Alcune funzioni sono uniformemente continue senza una costante di Lipschitz. La radice quadrata su $[0, 1]$ è continua su un insieme compatto, quindi è uniformemente continua per il @thm:mcont-heine-cantor. Non è una funzione lipschitziana, poiché $\sqrt{x}/x = 1/\sqrt{x}$ non è limitata vicino a $0$. Soddisfa però una disuguaglianza con una potenza della distanza al posto della distanza.

::: definition def:mcont-holder (Applicazione hölderiana)
Sia $0 < \alpha \le 1$. Un'applicazione $f \colon X \to Y$ è **hölderiana** con esponente $\alpha$ quando esiste un numero $C \ge 0$ tale che
$$ d_Y(f(x), f(y)) \le C\, d_X(x, y)^\alpha \quad \text{per ogni } x, y \in X . $$
:::

::: lean def:mcont-holder
:::

L'esponente $1$ dà le applicazioni lipschitziane. Un'applicazione hölderiana è uniformemente continua, con $\delta = (\varepsilon/C)^{1/\alpha}$ quando $C > 0$. L'esponente è al più $1$ perché esponenti maggiori non danno nulla di nuovo su un intervallo: una funzione con $|f(x) - f(y)| \le C|x - y|^\alpha$ e $\alpha > 1$ ha derivata $0$ in ogni punto, quindi è costante.

::: example ex:mcont-powers (Le potenze $x^\alpha$)
Sia $0 < \alpha \le 1$. Per $0 \le y \le x$,
$$ x^\alpha - y^\alpha \le (x - y)^\alpha . $$
Per vederlo, poniamo $s = y$ e $t = x - y$, e dividiamo per $(s + t)^\alpha$. L'affermazione diventa $1 \le u^\alpha + v^\alpha$ con $u = s/(s + t)$ e $v = t/(s + t)$, due numeri in $[0, 1]$ tali che $u + v = 1$. Ciò vale poiché $u^\alpha \ge u$ e $v^\alpha \ge v$. Quindi $x \mapsto x^\alpha$ è hölderiana su $[0, \infty)$ con esponente $\alpha$ e $C = 1$. Su $[0, 1]$ non è hölderiana con un esponente $\beta > \alpha$, poiché $x^\alpha / x^\beta$ non è limitata vicino a $0$.
:::

La @fig:mcont-holder mostra tre di queste funzioni. Più piccolo è l'esponente, più ripido è il grafico vicino a $0$.

::: figure fig:mcont-holder {fig=n3-mcont-holder width=0.5}
I grafici di $x$, $x^{1/2}$ e $x^{1/4}$ su $[0, 1]$. Ciascuna soddisfa $|x^\alpha - y^\alpha| \le |x - y|^\alpha$ con il proprio esponente $\alpha$. Esponenti più piccoli permettono una crescita più ripida in $0$.
:::

## Il modulo di continuità

I numeri $\delta$ della continuità uniforme possono essere raccolte in un'unica funzione. Per ogni passo $\delta$, prendiamo la massima variazione di $f$ su quel passo.

::: definition def:mcont-modulus (Modulo di continuità)
Il **modulo di continuità** di un'applicazione $f \colon X \to Y$ è la funzione
$$ \omega_f(\delta) = \sup \{ d_Y(f(x), f(y)) : x, y \in X, \ d_X(x, y) \le \delta \} , \qquad \delta \ge 0 . $$
I suoi valori appartengono a $[0, \infty]$.
:::

::: lean def:mcont-modulus
:::

Il modulo non decresce al crescere di $\delta$, e $\omega_f(0) = 0$. Esso descrive insieme tutte le proprietà di questa sezione.

::: proposition prop:mcont-modulus (Continuità uniforme tramite il modulo)
Sia $f \colon X \to Y$.

1. L'applicazione $f$ è uniformemente continua esattamente quando $\omega_f(\delta) \to 0$ per $\delta \to 0^+$.
2. L'applicazione $f$ è hölderiana con esponente $\alpha$ e costante $C$ esattamente quando $\omega_f(\delta) \le C \delta^\alpha$ per ogni $\delta \ge 0$. In particolare, $f$ è lipschitziana con costante $L$ esattamente quando $\omega_f(\delta) \le L \delta$.
:::

::: proof
1. Sia $f$ uniformamente continua e sia $\varepsilon > 0$. Scegliamo $\delta$ come nella @def:mcont-uniformly-continuous. Per $\eta < \delta$, ogni coppia con $d(x, y) \le \eta$ soddisfa $d(f(x), f(y)) < \varepsilon$, quindi $\omega_f(\eta) \le \varepsilon$. Viceversa, supponiamo $\omega_f(\delta) \to 0$ e sia $\varepsilon > 0$. Scegliamo $\delta$ con $\omega_f(\delta) < \varepsilon$. Allora $d(x, y) < \delta$ implica $d(f(x), f(y)) \le \omega_f(\delta) < \varepsilon$.
2. Se $\omega_f(\delta) \le C\delta^\alpha$, prendiamo $\delta = d(x, y)$. Viceversa, se $d(f(x), f(y)) \le C d(x, y)^\alpha$, allora ogni coppia con $d(x, y) \le \delta$ soddisfa $d(f(x), f(y)) \le C\delta^\alpha$.
:::

::: lean prop:mcont-modulus
:::

::: example ex:mcont-sqrt-modulus (Il modulo della radice quadrata)
Sia $f(x) = \sqrt{x}$ su $[0, 1]$ e sia $0 \le \delta \le 1$. La differenza $\sqrt{a + \delta} - \sqrt{a} = \delta / (\sqrt{a + \delta} + \sqrt{a})$ decresce al crescere di $a$. Quindi la variazione massima su un passo di lunghezza al più $\delta$ si ha in $a = 0$, e
$$ \omega_f(\delta) = \sqrt{\delta} . $$
Tende a $0$ ed è al più $\delta^{1/2}$, ma nessuna limitazione $L\delta$ vale per $\delta$ piccolo. La @fig:mcont-sqrt-modulus mostra i due passi.
:::

::: figure fig:mcont-sqrt-modulus {fig=n3-mcont-sqrt-modulus width=0.6}
Il grafico di $\sqrt{x}$ su $[0, 1]$, con due passi della stessa lunghezza $\delta = 0.16$. Sul passo che parte da $0$ il grafico sale di $\sqrt{\delta} = 0.4$, il massimo per un passo di questa lunghezza. Sul passo che parte da $0.6$ sale di circa $0.097$.
:::

Per $x^2$ su $[0, 1]$ la variazione massima su un passo $\delta$ si ha all'estremo destro, e $\omega(\delta) = 1 - (1 - \delta)^2 = 2\delta - \delta^2$. Per $x^\alpha$ su $[0, 1]$ la variazione massima si ha in $0$, e $\omega(\delta) = \delta^\alpha$.

## Il modulo dai campioni

Nella pratica una funzione è spesso nota solo attraverso i suoi valori in punti campionati $x_1 < x_2 < \dots < x_n$ di un intervallo. Il modulo dei campioni a un passo $\delta$ è il massimo di $|y_i - y_j|$ sulle coppie con $x_j - x_i \le \delta$, dove $y_i = f(x_i)$. Controllare tutte le coppie richiede un tempo proporzionale a $n^2$. Una finestra che scorre lungo i campioni fa meglio.

::: algorithm alg:mcont-modulus (Il modulo dei valori campionati)
1. dati i campioni $(x_1, y_1), \dots, (x_n, y_n)$ con $x_1 < \dots < x_n$, e un passo $\delta \ge 0$
2. Poni $\ell = 1$, $\omega = 0$, e siano $Q_{\max}$ e $Q_{\min}$ code di indici vuote
3. per $r = 1, 2, \dots, n$
4. | rimuovi dalla coda di $Q_{\max}$ gli indici $i$ con $y_i \le y_r$, poi aggiungi $r$ in fondo
5. | rimuovi dalla coda di $Q_{\min}$ gli indici $i$ con $y_i \ge y_r$, poi aggiungi $r$ in fondo
6. | finché $x_r - x_\ell > \delta$, aumenta $\ell$ di $1$
7. | rimuovi dall'inizio di entrambe le code gli indici minori di $\ell$
8. | poni $\omega = \max(\omega, y_{\text{testa di } Q_{\max}} - y_{\text{testa di } Q_{\min}})$
9. restituisci $\omega$
:::

Al passo $r$ la finestra contiene gli indici $\ell, \dots, r$, cioè i campioni entro $\delta$ a sinistra di $x_r$. La coda $Q_{\max}$ contiene gli indici della finestra con valori $y_i$ decrescenti. Un indice la lascia quando un indice successivo ha un valore almeno uguale, e tale indice non potrà mai più essere il massimo in una finestra che contiene quello successivo. Quindi la testa di $Q_{\max}$ è l'indice del valore massimo nella finestra, e la testa di $Q_{\min}$ quello del valore minimo. La differenza dei due valori è la massima variazione tra le coppie che terminano in $r$. Ogni coppia con $x_j - x_i \le \delta$ appartiene alla finestra di $r = j$, quindi il massimo su tutti gli $r$ è il modulo.

Ogni indice entra in ogni coda una sola volta ed esce al massimo una volta, e $\ell$ solo cresce. Quindi il lavoro totale è proporzionale a $n$. Il programma Go di questo capitolo esegue i passi da 4 a 8 nel modo seguente.

```go file=examples/N3/modulus/modulus.go region=window
for len(maxq) > 0 && ys[maxq[len(maxq)-1]] <= ys[r] {
    maxq = maxq[:len(maxq)-1] // r beats the last candidate for the maximum
}
maxq = append(maxq, r)
for len(minq) > 0 && ys[minq[len(minq)-1]] >= ys[r] {
    minq = minq[:len(minq)-1] // r beats the last candidate for the minimum
}
minq = append(minq, r)
for xs[r]-xs[lo] > delta {
    lo++ // the window keeps the samples within delta of xs[r]
}
for maxq[0] < lo {
    maxq = maxq[1:]
}
for minq[0] < lo {
    minq = minq[1:]
}
w = math.Max(w, ys[maxq[0]]-ys[minq[0]])
```

I test del pacchetto campionano $\sqrt{x}$ nei $1025$ punti $i/1024$ e ritrovano esattamente $\omega(\delta) = \sqrt{\delta}$ nei passi $\delta = k/1024$. Se $\omega(\delta) \approx C\delta^\alpha$, allora $\log \omega(\delta) \approx \log C + \alpha \log \delta$. Perciò la pendenza di una retta adattata ai punti $(\log \delta, \log \omega(\delta))$ stima un esponente di Hölder. Per $x^{1/4}$, $x^{1/2}$ e $x$ il programma trova le pendenze $0.25$, $0.5$ e $1$. L'@exr:mcont-modulus-compute lo applica a funzioni il cui modulo non è una potenza.

::: check chk:mcont-uniform
1. Dimostra che $f(x) = 1/x$ è uniformemente continua su $[1, \infty)$ e trova una costante di Lipschitz.
2. Trova il modulo di continuità di $f(x) = |x|$ su $\mathbb{R}$ e di $f(x) = \sin x$ su $\mathbb{R}$, al passo $\delta \le \pi$.
3. Dimostra che una funzione uniformemente continua $f \colon (0, 1) \to \mathbb{R}$ è limitata.
:::
