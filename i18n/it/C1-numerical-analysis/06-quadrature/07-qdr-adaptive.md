---
title: Quadratura adattiva
source: content/C1-numerical-analysis/06-quadrature/07-qdr-adaptive.md
source_hash: "7484bd92"
translator: agent
reviewed_by: ""
---

La funzione $f(x) = 1/((x - 0.3)^{2} + 10^{-4})$ su $[0, 1]$ ha un picco di altezza $10^{4}$ e larghezza circa $0.01$ in $x = 0.3$, e altrove è piccola e regolare. Il suo integrale è $I \approx 309.4$. La formula composta di Simpson con $n = 256$ intervalli ha l'errore relativo $1.8 \cdot 10^{-4}$, e necessita di $n = 512$ per raggiungere $2.2 \cdot 10^{-8}$. La maggior parte di quei valori serve dove $f$ è quasi costante. Un buon programma individua il picco dai valori di $f$ e colloca intervalli piccoli solo lì.

## Due regole forniscono una stima dell'errore

Sia $S_1$ la regola di Simpson su un intervallo $[a, b]$ di ampiezza $H$, e sia $S_2$ la somma della regola di Simpson sulle due metà. Per la @prop:qdr-interpolatory e il nucleo di Peano della regola di Simpson nella @sec:qdr-peano,
$$ I - S_1 = -\frac{H^{5}}{2880} f''''(\xi_1) , \qquad I - S_2 = -\frac{H^{5}}{2 \cdot 16 \cdot 2880} \bigl( f''''(\xi_2) + f''''(\xi_3) \bigr) . $$
Se $f''''$ è quasi costante su $[a, b]$, il secondo errore è circa $\frac{1}{16}$ del primo. Allora $S_2 - S_1 = (I - S_1) - (I - S_2) \approx 15 (I - S_2)$, quindi
$$ I - S_2 \approx \frac{S_2 - S_1}{15} . $$ {#eq:qdr-adaptive-estimate}
La differenza di due numeri calcolati stima l'errore del più accurato. Aggiungere la stima a $S_2$ è un passo di estrapolazione di Richardson, e il risultato $S_2 + (S_2 - S_1)/15$ è la regola di Boole sui cinque punti, con grado di esattezza 5.

::: definition def:qdr-adaptive (Quadratura adattiva)
La **quadratura adattiva** è un metodo che calcola $\int_a^b f$ con una data tolleranza applicando una regola di base e una stima dell'errore su sottointervalli, e dividendo solo i sottointervalli la cui stima è troppo grande. I sottointervalli vengono scelti dai valori di $f$ durante il calcolo.
:::

::: lean def:qdr-adaptive
:::

La forma più semplice divide in modo ricorsivo. A ogni metà spetta metà della tolleranza.

::: algorithm alg:qdr-adaptive-simpson (metodo di Simpson adattivo)
1. procedura $\mathrm{AS}(a, b, \mathit{tol})$
2. | $m \leftarrow (a + b)/2$, $S_1 \leftarrow$ Simpson su $[a, b]$, $S_2 \leftarrow$ Simpson su $[a, m]$ più Simpson su $[m, b]$
3. | $\delta \leftarrow S_2 - S_1$
4. | se $\lvert \delta \rvert \le 15 \, \mathit{tol}$
5. | | restituisci $S_2 + \delta/15$
6. | altrimenti
7. | | restituisci $\mathrm{AS}(a, m, \mathit{tol}/2) + \mathrm{AS}(m, b, \mathit{tol}/2)$
:::

La versione Go passa i valori di $f$ agli estremi e al punto medio, quindi ogni chiamata calcola solo i due nuovi valori nei punti a un quarto e a tre quarti. Un limite di profondità di 50 ferma la ricorsione per le funzioni non integrabili.

```go file=examples/C1/quad/quad.go region=adaptive-simpson
m := (a + b) / 2
lm, rm := f((a+m)/2), f((m+b)/2)
*calls += 2
left := (m - a) / 6 * (fa + 4*lm + fm)
right := (b - m) / 6 * (fm + 4*rm + fb)
diff := left + right - whole // about 15 times the error of left + right
if depth <= 0 || math.Abs(diff) <= 15*tol {
    return left + right + diff/15
}
return simpson(f, a, m, fa, lm, fm, left, tol/2, depth-1, calls) +
    simpson(f, m, b, fm, rm, fb, right, tol/2, depth-1, calls)
```

Alla profondità $k$ l'intervallo ha ampiezza $(b - a)/2^{k}$ e tolleranza $\mathit{tol}/2^{k}$, quindi ogni intervallo accettato $J$ ha la tolleranza $\mathit{tol} \, \lvert J \rvert / (b - a)$. Se ogni stima dell'@eq:qdr-adaptive-estimate è corretta, gli errori degli intervalli accettati sommano al più $\mathit{tol}$. Il test Go verifica questo su cinque integrali.

Esempio: per il picco visto prima, con $\mathit{tol} = 10^{-6} I$, il programma usa 337 valori di $f$ su 84 intervalli e restituisce l'errore relativo $6.5 \cdot 10^{-8}$. La @fig:qdr-adaptive mostra gli intervalli. Il più largo è 512 volte il più stretto.

::: figure fig:qdr-adaptive {fig=c1-qdr-adaptive width=0.9}
Metodo di Simpson adattivo su $f(x) = 1/((x - 0.3)^{2} + 10^{-4})$ su $[0, 1]$ con la tolleranza $10^{-6} I$. La curva è $f$ su scala logaritmica, e le tacche sotto di essa sono gli estremi degli 84 intervalli accettati. Sono fitte vicino al picco in $0.3$ e rade vicino agli estremi.
:::

Esempio: per $f(x) = \sqrt{x}$ su $[0, 1]$, la formula composta di Simpson converge solo come $n^{-3/2}$, con l'errore $3.9 \cdot 10^{-8}$ per $n = 16384$. Il metodo di Simpson adattivo con $\mathit{tol} = 10^{-6}$ ha l'errore $2.0 \cdot 10^{-8}$ con 105 valori, e con $\mathit{tol} = 10^{-10}$ l'errore $2.8 \cdot 10^{-14}$ con 985 valori. Su $[0, h]$ la stima dell'@eq:qdr-adaptive-estimate è troppo piccola di un fattore fisso (@exr:qdr-adaptive-hand), ma gli intervalli lì diventano così corti che la tolleranza è comunque soddisfatta.

## Dove fallisce

La stima dell'@eq:qdr-adaptive-estimate suppone che $f''''$ sia quasi costante sull'intervallo. Su un intervallo grande questo può essere sbagliato, e allora il programma si ferma troppo presto.

Un caso contrario: prendi $f(x) = e^{-10^{4}(x - 0.3)^{2}}$ su $[0, 1]$. Il suo integrale è $\sqrt{\pi}/100 \approx 0.0177$. La prima chiamata osserva i cinque punti $0, \frac{1}{4}, \frac{1}{2}, \frac{3}{4}, 1$, come nella @fig:qdr-spike-miss. Il valore più grande lì è $f(\frac{1}{4}) = e^{-25} \approx 1.4 \cdot 10^{-11}$, quindi $S_1$ e $S_2$ sono entrambi piccolissimi e concordano. Il test passa subito, e il programma restituisce $4.9 \cdot 10^{-12}$ dopo 5 valori, per qualsiasi tolleranza fino a $10^{-10}$. La risposta è sbagliata in ogni cifra.

::: figure fig:qdr-spike-miss {fig=c1-qdr-spike-miss width=0.8}
La funzione $e^{-10^{4}(x - 0.3)^{2}}$ su $[0, 1]$ e i cinque punti che il metodo di Simpson adattivo guarda per primi. Nessuno di essi è vicino al picco, quindi il programma vede una funzione nulla.
:::

Nessun programma che usa solo un numero finito di valori di $f$ può evitare questo. Dati i punti che una regola usa su una data $f$, aggiungi a $f$ un picco stretto tra due di essi; la regola vede gli stessi valori e restituisce lo stesso numero. Il programma deve decidere di fermarsi in base a indizi che possono ingannare. I buoni programmi riducono il rischio con più punti iniziali e un test globale [@gander2000].

::: pitfall pit:qdr-adaptive-trust
La stima dell'errore di un programma adattivo è una stima, non un limite. Un errore restituito inferiore alla tolleranza significa solo che le regole hanno concordato sui punti che hanno osservato. Prova il programma sulla classe di integrandi che ti serve, e dividi l'intervallo nei picchi, nei punti angolosi e nelle singolarità note.
:::

## Regole di Gauss-Kronrod

I programmi di libreria usano le regole di Gauss al posto di quella di Simpson, ma due regole di Gauss non condividono nodi, quindi la stima dell'errore costerebbe il doppio dei valori. L'idea di Kronrod è di aggiungere $n + 1$ nodi agli $n$ nodi di Gauss e di sceglierli, con tutti i $2n + 1$ pesi, per il grado più alto. La nuova regola ha grado almeno $3n + 1$, e la differenza delle due regole stima l'errore della regola di Gauss. La libreria QUADPACK usa la coppia con 7 e 15 nodi e tiene un elenco di intervalli. Divide ogni volta l'intervallo con la stima più grande e si ferma quando la somma delle stime è inferiore alla tolleranza [@piessens1983].

## Integrandi singolari

Una singolarità integrabile a un estremo rallenta ogni regola di questo capitolo. I programmi adattivi suddividono vicino alla singolarità, come si è visto per $\sqrt{x}$, ma un cambiamento di variabile è più economico quando il tipo di singolarità è noto, come ha mostrato la @fig:qdr-singular. Con $x = t^{2}$ l'integrale di $\sqrt{x}$ diventa $\int_0^1 2t^{2} \, dt$, per cui la regola di Simpson è esatta.

## In più dimensioni

Un integrale doppio su un quadrato può essere calcolato con una regola prodotto: se $\sum_i w_i g(x_i)$ è una regola con $m$ nodi su $[0, 1]$, allora
$$ \int_0^1 \!\! \int_0^1 f(x, y) \, dx \, dy \approx \sum_{i = 1}^{m} \sum_{j = 1}^{m} w_i w_j f(x_i, y_j) $$
usa $m^{2}$ valori. In dimensione $d$ la regola prodotto usa $m^{d}$ valori. Per $e^{x_1 + \dots + x_d}$ sul cubo di lato 1, la regola prodotto di Gauss con $m = 5$ ha l'errore relativo inferiore a $10^{-11}$ per $d \le 10$, con circa $10^{7}$ valori in dimensione 10 (@fig:qdr-dimension).

::: figure fig:qdr-dimension {fig=c1-qdr-dimension width=0.85}
Il numero $m^{d}$ di nodi di una regola prodotto con $m = 3, 5, 10$ nodi in ogni direzione rispetto alla dimensione $d$, su scala logaritmica. La linea tratteggiata a $10^{9}$ è circa il numero di valori che un computer fornisce in pochi secondi.
:::

Questa è la maledizione della dimensionalità. Con $N$ valori in totale, una regola con l'errore $O(m^{-p})$ in una dimensione ha $m = N^{1/d}$, e il suo errore è $O(N^{-p/d})$. I metodi Monte Carlo fanno la media di $f$ su $N$ punti casuali, e il loro errore decresce come $N^{-1/2}$ in ogni dimensione. Sono l'oggetto del volume C13, Metodi Monte Carlo.

::: check chk:qdr-adaptive
1. Simpson su $[0, 1]$ dà $S_1 = 0.75$ e le due metà danno $S_2 = 0.74$. Stima l'errore di $S_2$ e fornisci il valore migliorato.
2. Perché l'@alg:qdr-adaptive-simpson passa $\mathit{tol}/2$ a ogni metà?
3. Dai una funzione su $[0, 1]$, non nulla, per cui la prima chiamata del metodo di Simpson adattivo vede solo zeri.
4. Una regola prodotto di Gauss con 5 nodi per direzione è usata in dimensione 12. Quanti valori di $f$ servono?
:::
