---
title: Una tabella di trasformate
source: content/N8-fourier-analysis/05-fourier-transform/07-ftr-table.md
source_hash: "9096e914"
translator: agent
reviewed_by: ""
---

La Sezione 5.1 ha calcolato direttamente quattro trasformate. Il teorema di inversione ora le conferma, trasforma una riga nell'altra e aggiunge righe nuove, sulla retta e in $\mathbb{R}^n$.

## I quattro esempi invertiti

La gaussiana è la propria trasformata, quindi il @thm:ftr-inversion si limita a confermare che $(e^{-\pi \xi^2})^\vee = e^{-\pi x^2}$. La funzione $e^{-|x|}$ è continua e la sua trasformata $\frac{2}{1 + 4\pi^2 \xi^2}$ è integrabile. La parte 2 del @thm:ftr-inversion dà, per ogni $x$,
$$ e^{-|x|} = \int_{-\infty}^{\infty} \frac{2}{1 + 4\pi^2 \xi^2} \, e^{2\pi i x \xi} \, d\xi . $$ {#eq:ftr-exp-inverted}
Poni $\xi = \frac{t}{2\pi}$ e $x = -2\pi s$. Il risultato è $\int \frac{1}{\pi(1 + t^2)} e^{-2\pi i s t} \, dt = e^{-2\pi |s|}$, la riga di Cauchy dell'@ex:ftr-four. La Sezione 5.1 ricavava quella riga dal teorema dei residui (@ex:res-cauchy-fourier); qui segue dalla riga di $e^{-|x|}$, senza integrali nel piano complesso. In generale, se $f$ e $\hat f$ sono integrabili, la trasformata di $\hat f$ è $f(-x)$ quasi ovunque, quindi ogni riga della tabella dà una seconda riga.

Il rettangolo $\chi = \mathbf{1}_{[-1/2, 1/2]}$ è diverso. La sua trasformata $\frac{\sin \pi \xi}{\pi \xi}$ non è integrabile, e non può esserlo: per la parte 2 del @thm:ftr-inversion, $\chi$ coinciderebbe allora quasi ovunque con una funzione continua. L'integrale di inversione converge comunque come integrale improprio. Dai a $\chi$ il valore $\frac12$ in $\pm \frac12$.

::: proposition prop:ftr-dirichlet-integral (Inversione del rettangolo) {lean="none: an improper integral of the sinc function against a wave; Mathlib has no such limit"}
Per ogni $x$ reale,
$$ \lim_{R \to \infty} \int_{-R}^{R} \frac{\sin \pi \xi}{\pi \xi} \, e^{2\pi i x \xi} \, d\xi = \begin{cases} 1 , & |x| < \frac12 , \\ \frac12 , & |x| = \frac12 , \\ 0 , & |x| > \frac12 . \end{cases} $$
:::

::: proof
La parte immaginaria della funzione integranda è dispari in $\xi$, quindi il suo integrale su $[-R, R]$ è $0$. Nella parte reale, $\sin \pi \xi \cos 2\pi x \xi = \frac12 \big( \sin \pi(1 + 2x)\xi + \sin \pi(1 - 2x)\xi \big)$. Per $a \ne 0$ reale, la sostituzione $u = \pi |a| \xi$ dà
$$ \int_{-R}^{R} \frac{\sin \pi a \xi}{\pi \xi} \, d\xi = \frac{2}{\pi} \operatorname{sgn}(a) \int_0^{\pi |a| R} \frac{\sin u}{u} \, du \longrightarrow \operatorname{sgn}(a) $$
per la @prop:res-dirichlet-integral, e l'integrale vale $0$ per $a = 0$. Quindi il limite è $\frac12 \big( \operatorname{sgn}(1 + 2x) + \operatorname{sgn}(1 - 2x) \big)$, che assume i tre valori indicati.
:::

Così ritrovi il rettangolo in ogni punto, con la media dei due limiti laterali in ogni salto. Questa è la versione unidimensionale del criterio di Dirichlet e Jordan (@thm:fejr-jordan). L'integrale di Dirichlet converge solo condizionalmente. La sua dimostrazione in N5 usa il lemma di Jordan (@thm:res-jordan-lemma) per eliminare il fattore $R$ dalla stima sul grande semicerchio. Con $R = 100$ la formula dei trapezi dell'@alg:ftr-inverse restituisce $0.9980$, $0.4995$ e $0.00068$ in $x = 0$, $\frac12$ e $1$. Vicino ai salti gli integrali troncati superano il valore della funzione, come nel fenomeno di Gibbs del @thm:fejr-gibbs.

## Il triangolo

Sia $\Lambda(x) = \max(1 - |x|, 0)$. L'integrale $(\chi * \chi)(x)$ è la lunghezza di $[-\frac12, \frac12] \cap [x - \frac12, x + \frac12]$, cioè $\Lambda(x)$. Per il @thm:ftr-convolution,
$$ \hat \Lambda(\xi) = \Big( \frac{\sin \pi \xi}{\pi \xi} \Big)^2 . $$
Questa trasformata è integrabile, poiché è al più $\min(1, \frac{1}{\pi^2 \xi^2})$, e $\Lambda$ è continua. La parte 2 del @thm:ftr-inversion in $x = 0$ dà
$$ \int_{-\infty}^{\infty} \Big( \frac{\sin \pi \xi}{\pi \xi} \Big)^2 d\xi = \Lambda(0) = 1 . $$ {#eq:ftr-sinc-square}
L'@alg:ftr-inverse su $[-1000, 1000]$ restituisce $1 - 1.0 \cdot 10^{-4}$. Le code mancanti sono vicine a $\frac{1}{1000 \pi^2} = 1.0 \cdot 10^{-4}$, poiché $\sin^2$ ha media $\frac12$. Il Capitolo 6 legge l'@eq:ftr-sinc-square come $\lVert \hat \chi \rVert_2^2 = \lVert \chi \rVert_2^2$.

## La tabella

L'algoritmo qui sotto applica la formula dei trapezi dell'@alg:ftr-quadrature a ogni coppia e registra l'errore massimo.

::: algorithm alg:ftr-table (Controllo di una tabella di trasformate)
1. in ingresso coppie $(f, \hat f)$, ciascuna con una semiampiezza $A$ e un numero di passi $M$
2. per ogni coppia e ogni $\xi = 0, 0.25, \dots, 2.25$, calcola $T(\xi)$ con l'@alg:ftr-quadrature
3. restituisci, per ogni coppia, il valore massimo di $|T(\xi) - \hat f(\xi)|$
:::

```go file=examples/N8/ftrans/ftrans.go region=table
errs := make([]float64, len(Pairs))
for i, p := range Pairs {
    for k := 0; k < 10; k++ {
        xi := 0.25 * float64(k)
        e := cmplx.Abs(Transform(p.F, xi, p.A, p.M) - complex(p.Hat(xi), 0))
        errs[i] = math.Max(errs[i], e)
    }
}
return errs
```

| $f(x)$ | $\hat f(\xi)$ | $A$ | $M$ | errore massimo |
|:--|:--|--:|--:|--:|
| $\chi(x)$ | $\frac{\sin \pi \xi}{\pi \xi}$ | $1$ | $2000$ | $1.7 \cdot 10^{-6}$ |
| $e^{-\lvert x \rvert}$ | $\frac{2}{1 + 4\pi^2 \xi^2}$ | $40$ | $80000$ | $1.7 \cdot 10^{-7}$ |
| $e^{-\pi x^2}$ | $e^{-\pi \xi^2}$ | $40$ | $80000$ | inferiore a $10^{-14}$ |
| $\frac{1}{\pi(1 + x^2)}$ | $e^{-2\pi \lvert \xi \rvert}$ | $10^4$ | $2 \cdot 10^6$ | $6.4 \cdot 10^{-5}$ |
| $\Lambda(x)$ | $\big( \frac{\sin \pi \xi}{\pi \xi} \big)^2$ | $1$ | $2000$ | $3.3 \cdot 10^{-7}$ |

Il passo è $h = 0.001$ in quattro righe e $0.01$ per la riga di Cauchy. I punti angolosi e i salti di $\chi$, $e^{-|x|}$ e $\Lambda$ producono errori dell'ordine di $h^2$. L'errore di Cauchy è la coda troncata $\frac{2}{\pi A} = 6.4 \cdot 10^{-5}$ in $\xi = 0$. La gaussiana è liscia e decade rapidamente, e l'errore è al livello dell'arrotondamento; il Capitolo 7 spiega il perché. Gli integrali di Fourier di N5, cioè la gaussiana, la coppia di Cauchy e l'integrale di Dirichlet, sono ora righe di un'unica tabella.

## Due trasformate in $\mathbb{R}^n$

::: example ex:ftr-exp-rn (La funzione $e^{-|x|}$ su $\mathbb{R}^n$)
La riga di Cauchy con $2\pi \xi = \beta \ge 0$ dà $e^{-\beta} = \int \frac{e^{-i\beta t}}{\pi(1 + t^2)} \, dt$. Scrivi $\frac{1}{1 + t^2} = \int_0^\infty e^{-u(1 + t^2)} \, du$. Per il @thm:fub-fubini e la trasformata gaussiana $\int e^{-ut^2} e^{-i\beta t} \, dt = \sqrt{\pi / u} \, e^{-\beta^2/(4u)}$,
$$ e^{-\beta} = \frac{1}{\sqrt \pi} \int_0^\infty \frac{e^{-u}}{\sqrt u} \, e^{-\beta^2/(4u)} \, du . $$ {#eq:ftr-subordination}
Con $\beta = |x|$, questa formula scrive $e^{-|x|}$ su $\mathbb{R}^n$ come media pesata di gaussiane, con pesi positivi. Per la parte 2 del @thm:ftr-gaussian con $\delta = \frac{1}{4\pi u}$, la trasformata di $e^{-|x|^2/(4u)}$ è $(4\pi u)^{n/2} e^{-4\pi^2 u |\xi|^2}$. Il teorema di Tonelli (@thm:fub-tonelli) mostra che l'integrale doppio converge assolutamente. Quindi il teorema di Fubini (@thm:fub-fubini) porta la trasformata dentro l'integrale in $u$, e la definizione della funzione Gamma dà
$$ \widehat{e^{-|x|}}(\xi) = \frac{2^n \pi^{(n-1)/2} \, \Gamma\big(\frac{n+1}{2}\big)}{(1 + 4\pi^2 |\xi|^2)^{(n+1)/2}} . $$ {#eq:ftr-exp-rn}
Per $n = 1$ ottieni $\frac{2}{1 + 4\pi^2 \xi^2}$. In $\xi = 0$ vale $2$, $2\pi$ e $8\pi$ per $n = 1, 2, 3$, gli integrali di $e^{-|x|}$; per $n = 3$ l'integrale è $4\pi \int_0^\infty r^2 e^{-r} \, dr = 8\pi$.
:::

La seconda trasformata è quella della palla unitaria $B$. Richiede le funzioni di Bessel $J_\nu(z) = \sum_{k \ge 0} \frac{(-1)^k (z/2)^{2k + \nu}}{k! \, \Gamma(k + \nu + 1)}$ per $\nu > -1$ e $z > 0$. L'indicatrice di $B$ è radiale, quindi la sua trasformata è radiale (@prop:ftr-radial). Per $\xi \ne 0$,
$$ \widehat{\mathbf{1}_B}(\xi) = |\xi|^{-n/2} J_{n/2}(2\pi |\xi|) . $$ {#eq:ftr-ball}
Questo risultato è enunciato senza dimostrazione. Stein e Weiss lo ricavano dalla trasformata di una funzione radiale generale [@steinweiss1971, Capitolo IV], e i fatti su $J_\nu$ usati qui si trovano in [@watson1922] e [@olver2026, Capitolo 10].

Due controlli sono facili. Per $n = 1$, $J_{1/2}(z) = \sqrt{2/(\pi z)} \sin z$, e l'@eq:ftr-ball dà $\frac{\sin 2\pi \xi}{\pi \xi}$, la trasformata di $\mathbf{1}_{[-1, 1]}$ per la parte 3 della @prop:ftr-rules. Per $\xi \to 0$ il primo termine della serie dà $\frac{\pi^{n/2}}{\Gamma(n/2 + 1)}$, il volume di $B$.

Per il disco ($n = 2$) la trasformata in $(\rho, 0)$ è $\int_{-1}^{1} 2\sqrt{1 - x^2} \cos(2\pi \rho x) \, dx$, integrando prima lungo le corde $x_1 = x$. L'integrale di Poisson per $J_1$ [@olver2026, Sezione 10.9] la trasforma in $\frac{J_1(2\pi\rho)}{\rho}$, e il pacchetto Go controlla l'accordo in $25$ punti. La @fig:ftr-ball mostra questa trasformata. Il suo primo zero è in $\rho = \frac{j_{1,1}}{2\pi} = 0.6098$, con $j_{1,1} = 3.8317060$ primo zero positivo di $J_1$. Il suo valore minimo è $-0.4156$, vicino a $\rho = 0.817$.

La formula asintotica per $z$ grande $J_\nu(z) \approx \sqrt{2/(\pi z)} \cos(z - \frac{\nu\pi}{2} - \frac{\pi}{4})$ [@olver2026, Sezione 10.17] dà l'inviluppo $\frac{1}{\pi} |\xi|^{-(n+1)/2}$. La trasformata della palla non è integrabile in nessuna dimensione, come impone la parte 2 del @thm:ftr-inversion per una funzione discontinua.

::: figure fig:ftr-ball {fig=n8-ftr-ball width=0.95}
(a) La trasformata $\frac{J_1(2\pi\rho)}{\rho}$ del disco unitario (linea continua), con il valore $\pi$ in $0$, zeri in $0.6098$ e $1.1166$, e l'inviluppo $\pm \frac{1}{\pi} \rho^{-3/2}$ (linea tratteggiata). (b) Le trasformate (@eq:ftr-exp-rn) di $e^{-|x|}$ divise per il loro valore in $0$, $(1 + 4\pi^2 \rho^2)^{-(n+1)/2}$, per $n = 1$ (linea continua), $2$ (linea tratteggiata) e $3$ (linea punteggiata).
:::

::: check chk:ftr-table
1. Usa la riga di Cauchy e la parte 3 della @prop:ftr-rules per trovare la trasformata di $\frac{1}{a^2 + x^2}$ con $a > 0$.
2. Calcola $\int_{-\infty}^{\infty} \big( \frac{\sin \pi \xi}{\pi \xi} \big)^2 \cos \pi \xi \, d\xi$ a partire dal triangolo.
3. Trova il volume della palla unitaria di $\mathbb{R}^3$ dall'@eq:ftr-ball e dalla serie di $J_{3/2}$.
:::
