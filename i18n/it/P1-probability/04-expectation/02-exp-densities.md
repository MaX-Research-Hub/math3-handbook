---
title: Il valore atteso di una variabile aleatoria con densità
source: content/P1-probability/04-expectation/02-exp-densities.md
source_hash: "472182fe"
translator: agent
reviewed_by: ""
---

Un autobus passa ogni 10 minuti e tu arrivi a un istante casuale. Il tuo tempo di attesa $W$ è uniforme su $[0, 10]$, con densità $f_W = \frac{1}{10}$ su $[0, 10]$ e 0 altrove. La risposta «5 minuti in media» è naturale, ma la procedura della @sec:exp-discrete non si applica: ogni singolo valore ha probabilità 0. Dividi $[0, 10]$ in $n$ pezzi di lunghezza $h = 10/n$ e arrotonda $W$ per difetto all'estremo sinistro del pezzo. Il tempo arrotondato $W_n$ è discreto, con valori $kh$ e probabilità $h/10$, quindi
$$ \mathbb{E}[W_n] = \sum_{k=0}^{n-1} k h \cdot \frac{h}{10} \approx \int_0^{10} x \cdot \frac{1}{10} \, dx = 5 . $$
La somma è una somma di Riemann (N1, Capitolo 10) e per $n \to \infty$ tende all'integrale. I pesi $p(x)$ diventano $f(x) \, dx$ e la somma diventa un integrale.

## La definizione

::: definition def:expectation-density (Valore atteso di una variabile aleatoria con densità)
Sia $X$ una variabile aleatoria con densità $f_X$ (@def:density). Se
$$ \int_{-\infty}^{\infty} |x| \, f_X(x) \, dx < \infty , $$
allora $X$ ha un valore atteso, ed è il numero
$$ \mathbb{E}[X] = \int_{-\infty}^{\infty} x \, f_X(x) \, dx . $$
Se l'integrale di $|x| \, f_X(x)$ è infinito, allora $X$ non ha valore atteso.
:::

::: lean def:expectation-density
:::

Gli integrali sono integrali impropri di Riemann (N1, Capitolo 12). La condizione su $|x| \, f_X(x)$ ha il ruolo della convergenza assoluta. Dice che gli integrali $\int_0^\infty x f_X(x) \, dx$ e $\int_{-\infty}^0 |x| f_X(x) \, dx$ sono finiti. Allora $\int_{-a}^{b} x f_X(x) \, dx$ ha un unico limite quando $a$ e $b$ tendono a $\infty$ in qualsiasi modo, e questo limite è $\mathbb{E}[X]$. Per $X \ge 0$ scriviamo di nuovo $\mathbb{E}[X] = \infty$ quando l'integrale diverge.

La @fig:exp-density mostra la media di una densità come punto di equilibrio, come per le barre della @fig:exp-balance. Pensa alla densità come a una lastra di metallo con altezza $f_X(x)$ in $x$. La lastra si equilibra su un appoggio in $\mathbb{E}[X]$.

::: figure fig:exp-density {fig=p1-expectation-density width=1}
La media di una densità come punto di equilibrio. (a) La densità $2x$ su $[0, 1]$ si equilibra in $\frac23$, non nel punto medio $\frac12$. (b) La densità esponenziale $e^{-x}$ si equilibra in 1, mentre la sua mediana è $\ln 2 \approx 0.69$.
:::

## Esempi

::: example ex:exp-density-examples (Valori attesi da densità)
1. Uniforme su $[a, b]$: $\mathbb{E}[X] = \int_a^b \frac{x}{b - a} \, dx = \frac{b^2 - a^2}{2(b - a)} = \frac{a + b}{2}$, il punto medio.
2. La densità $2x$ su $[0, 1]$: $\mathbb{E}[X] = \int_0^1 2x^2 \, dx = \frac23$. I valori grandi sono più probabili, quindi la media si trova a destra del punto medio.
3. Esponenziale con parametro $\lambda > 0$, con densità $\lambda e^{-\lambda x}$ per $x \ge 0$. L'integrazione per parti dà
$$ \int_0^b x \lambda e^{-\lambda x} \, dx = \Big[ -x e^{-\lambda x} \Big]_0^b + \int_0^b e^{-\lambda x} \, dx = -b e^{-\lambda b} + \frac{1 - e^{-\lambda b}}{\lambda} . $$
Per $b \to \infty$, $b e^{-\lambda b} \to 0$, quindi $\mathbb{E}[X] = \frac{1}{\lambda}$. Una lampada che si guasta con un tasso di 1 ogni 1000 ore dura in media 1000 ore.
:::

## La legge di Cauchy non ha media

La legge di Cauchy standard ha densità
$$ f(x) = \frac{1}{\pi (1 + x^2)} , \qquad x \in \mathbb{R} . $$
È una densità, poiché $\int_{-\infty}^{\infty} f = \frac{1}{\pi} \big[ \arctan x \big]_{-\infty}^{\infty} = 1$. È simmetrica rispetto a 0, quindi 0 sembra la sua media. Non lo è.

::: example ex:exp-cauchy (Nessun valore atteso per la legge di Cauchy)
Per $b > 0$,
$$ \int_0^b \frac{x}{\pi (1 + x^2)} \, dx = \frac{1}{2\pi} \ln(1 + b^2) \to \infty \quad (b \to \infty) . $$
Quindi $\int |x| f(x) \, dx = \infty$ e una variabile aleatoria con legge di Cauchy non ha valore atteso. La densità decade come $\frac{1}{\pi x^2}$, quindi $x f(x)$ decade come $\frac{1}{\pi x}$ e l'integrale di $\frac1x$ diverge.
:::

Gli integrali simmetrici $\int_{-b}^{b} x f(x) \, dx$ valgono 0 per ogni $b$, ma gli integrali $\int_{-b}^{2b} x f(x) \, dx$ tendono a $\frac{\ln 2}{\pi}$ (@exr:exp-cauchy-no-mean). La risposta dipende dal modo in cui i due estremi tendono all'infinito, quindi nessun numero merita il nome di media. La @fig:exp-cauchy mostra che cosa significa questo per i dati. La densità di Cauchy ha code pesanti: i valori lontani da 0 sono rari, ma non abbastanza rari. La media mobile di campioni normali si stabilisce vicino alla media 0. La media mobile di campioni di Cauchy continua a saltare, perché un singolo campione enorme la sposta più e più volte.

::: figure fig:exp-cauchy {fig=p1-cauchy-no-mean width=1}
(a) La densità di Cauchy standard (colore) e la densità normale standard (in grigio). Lontano dall'origine, la densità di Cauchy è molto più grande. (b) Medie mobili $\frac1n (X_1 + \cdots + X_n)$ di 10000 campioni per ogni legge, con scala logaritmica per $n$. La media mobile normale si stabilizza in 0. La media mobile di Cauchy salta a ogni campione enorme.
:::

La funzione Go seguente calcola le medie mobili. Un campione di Cauchy è $\tan(\pi(U - \frac12))$ con $U$ uniforme in $[0, 1)$; l'@exr:exp-running-means ti chiede di verificarlo.

```go file=examples/P1/runningmean/runningmean.go region=means
s := 0.0
for k := 1; k <= n; k++ {
    s += draw(rng)          // the sum of the first k samples
    m[k-1] = s / float64(k) // their mean
}
```

Con un seme fisso, un'esecuzione per ogni legge dà queste medie mobili.

| campioni $n$ | Cauchy | normale |
| --- | --- | --- |
| 10 | $-8.1954$ | $-0.3826$ |
| 100 | $-0.4181$ | $0.0645$ |
| 1000 | $0.3583$ | $-0.0264$ |
| 10000 | $-0.2762$ | $0.0232$ |
| 100000 | $0.4378$ | $0.0043$ |
| 1000000 | $2.6564$ | $0.0001$ |

La colonna normale tende a 0. Quella di Cauchy no: dopo un milione di campioni la media è più lontana da 0 che dopo mille. Infatti la media di $n$ variabili di Cauchy standard indipendenti ha di nuovo la legge di Cauchy standard, come mostra un capitolo successivo, quindi cade fuori da $[-1, 1]$ con probabilità $\frac12$ per ogni $n$. In 400 esecuzioni con 1000 campioni, il programma ha trovato 197 casi del genere per la legge di Cauchy e nessuno per la legge normale.

::: example ex:exp-density-worked (Un esempio svolto: una media da una funzione di ripartizione)
Una variabile aleatoria $X$ ha funzione di ripartizione $F_X(x) = 1 - x^{-3}$ per $x \ge 1$, e 0 per $x < 1$. Trova $\mathbb{E}[X]$.

La funzione di ripartizione ha derivata $3x^{-4}$ su $(1, \infty)$, quindi $f_X(x) = 3 x^{-4}$ per $x > 1$ è una densità di $X$ (Capitolo 3). Allora
$$ \mathbb{E}[X] = \int_1^\infty x \cdot 3 x^{-4} \, dx = \int_1^\infty 3 x^{-3} \, dx = \Big[ -\tfrac32 x^{-2} \Big]_1^\infty = \frac32 . $$
Con $F_X(x) = 1 - x^{-1}$ invece, la densità è $x^{-2}$ e $\int_1^\infty x \cdot x^{-2} \, dx = \infty$: questa $X$ non ha media.
:::

::: pitfall pit:exp-symmetric-mean (Simmetrica non vuol dire centrata)
Se una densità è simmetrica rispetto a $c$ e $X$ ha un valore atteso, allora $\mathbb{E}[X] = c$. La condizione «ha un valore atteso» è essenziale. La densità di Cauchy è simmetrica rispetto a 0 e non ha media, e la media dei suoi campioni non si avvicina a 0. Controlla sempre prima che $\int |x| f_X(x) \, dx < \infty$.
:::

::: check chk:exp-densities
1. Trova $\mathbb{E}[X]$ per la densità $f(x) = \frac32 x^2$ su $[-1, 1]$.
2. Per quali $a > 1$ la densità $(a - 1) x^{-a}$ su $[1, \infty)$ ha media? Trova la media.
3. Spiega in una frase perché la legge di Cauchy non ha media, anche se la sua densità sia simmetrica rispetto a 0.
:::
