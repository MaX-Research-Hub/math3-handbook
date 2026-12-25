---
title: Le funzioni monotone e continue sono integrabili
source: content/N1-calculus/10-riemann-integral/04-ri-integrable-classes.md
source_hash: "ad76db4f"
translator: agent
reviewed_by: ""
---

Il criterio di Riemann richiede una partizione con uno scarto piccolo. Per due grandi classi di funzioni una tale partizione è facile da trovare: le funzioni monotone e le funzioni continue. Entrambe le dimostrazioni usano pezzi uguali. Per un intero positivo $n$, sia $P_n$ la partizione di $[a, b]$ in $n$ pezzi di ampiezza $h = (b - a)/n$, con i punti $x_k = a + kh$.

## Funzioni monotone

::: theorem thm:monotone-integrable (Le funzioni monotone sono integrabili)
Ogni funzione monotona su $[a, b]$ è integrabile su $[a, b]$.
:::

::: proof
Sia $f$ crescente su $[a, b]$; per una $f$ decrescente la dimostrazione è la stessa con gli estremi scambiati. Allora $f(a) \le f(x) \le f(b)$ per ogni $x$, quindi $f$ è limitata. Sul pezzo $[x_{k-1}, x_k]$ il valore all'estremo sinistro è il minimo e quello all'estremo destro è il massimo, dunque $m_k = f(x_{k-1})$ e $M_k = f(x_k)$. Perciò
$$ U(f, P_n) - L(f, P_n) = \sum_{k=1}^{n} \big( f(x_k) - f(x_{k-1}) \big) h = h \big( f(b) - f(a) \big) = \frac{(b - a)(f(b) - f(a))}{n} , $$
poiché la somma è telescopica. Dato $\varepsilon > 0$, scegliamo $n > (b - a)(f(b) - f(a))/\varepsilon$ per la proprietà archimedea (@thm:reals-archimedean). Allora la differenza è minore di $\varepsilon$, e il @thm:riemann-criterion dà il risultato.
:::

::: lean thm:monotone-integrable
:::

La @fig:ri-monotone-telescoping mostra la somma telescopica con un disegno. Le strisce dello scarto si dispongono lungo il grafico, una sopra ogni pezzo. Traslate a destra, si impilano in un'unica colonna di ampiezza $h$ la cui altezza è l'incremento totale $f(b) - f(a)$.

::: figure fig:ri-monotone-telescoping {fig=n1-monotone-telescoping width=1}
La funzione crescente $f(x) = 0.3 + 0.3x + 0.15x^2$ su $[0, 3]$ con sei pezzi di ampiezza $h = 0.5$. La striscia sopra ogni pezzo, tra il rettangolo inferiore e quello superiore, ha altezza $f(x_k) - f(x_{k-1})$. Traslate a destra, le strisce si impilano in un'unica colonna di ampiezza $h$ e altezza $f(b) - f(a) = 2.25$, quindi $U - L = 2.25 \cdot 0.5 = 1.125$.
:::

La dimostrazione fornisce una stima che possiamo usare: con $n$ pezzi uguali, la somma inferiore e la somma superiore di una funzione monotona differiscono al massimo di $(b - a)|f(b) - f(a)|/n$, e quindi sono entrambe vicine all'integrale. Per $x^2$ su $[0, 1]$ la stima è $\tfrac1n$, come nell'@ex:ri-x-squared.

La dimostrazione non ha mai usato la continuità. Una funzione monotona può avere salti, e può averne infiniti.

::: example ex:ri-infinitely-many-jumps (Una scala con infiniti gradini)
Definisci $f$ su $[0, 1]$ ponendo $f(0) = 0$ e $f(x) = \frac1n$ quando $\frac{1}{n + 1} < x \le \frac1n$, per $n = 1, 2, 3, \dots$. Ogni $x \in (0, 1]$ appartiene esattamente a uno di questi intervalli, quindi $f$ è definita ovunque. È crescente e ha un salto in ogni punto $\tfrac1n$ con $n \ge 2$. Per il @thm:monotone-integrable è integrabile. Il Capitolo 5 ha mostrato che una funzione monotona ha al massimo un numero numerabile di punti di discontinuità (@prop:monotone-discontinuities-countable), e in questo esempio sono infiniti.
:::

## Funzioni continue

Una funzione continua non è necessariamente monotona; può crescere e decrescere infinite volte su $[a, b]$. La dimostrazione per le funzioni continue usa invece il fatto che i valori di $f$ variano poco su un pezzo corto, con lo stesso limite per tutti i pezzi. Questa è la continuità uniforme, e il teorema di Heine-Cantor del Capitolo 6 la garantisce su un intervallo chiuso.

::: theorem thm:continuous-integrable (Le funzioni continue sono integrabili)
Ogni funzione continua su $[a, b]$ è integrabile su $[a, b]$.
:::

::: proof
Per il teorema di Weierstrass (@thm:extreme-value) $f$ è limitata. Sia $\varepsilon > 0$. Per il teorema di Heine-Cantor (@thm:heine-cantor) $f$ è uniformemente continua su $[a, b]$, quindi esiste un $\delta > 0$ tale che
$$ |f(x) - f(y)| < \frac{\varepsilon}{b - a} \qquad\text{per ogni } x, y \in [a, b] \text{ con } |x - y| < \delta . $$
Scegliamo $n$ con $h = (b - a)/n < \delta$. Sul pezzo $[x_{k-1}, x_k]$ la funzione è continua, quindi per il @thm:extreme-value assume il suo estremo superiore e il suo estremo inferiore: $M_k = f(s_k)$ e $m_k = f(t_k)$ per opportuni punti $s_k, t_k$ del pezzo. Allora $|s_k - t_k| \le h < \delta$, quindi $M_k - m_k < \varepsilon/(b - a)$. Dunque
$$ U(f, P_n) - L(f, P_n) = \sum_{k=1}^{n} (M_k - m_k) \, h < \frac{\varepsilon}{b - a} \sum_{k=1}^{n} h = \varepsilon , $$
e il @thm:riemann-criterion dà il risultato.
:::

La @fig:ri-continuous-integrable mostra la dimostrazione. Ogni rettangolo sopra un pezzo contiene il grafico su quel pezzo, e la sua altezza $M_k - m_k$ è minore della soglia fissata. I rettangoli hanno larghezza totale $b - a$, quindi la loro area totale è minore della soglia moltiplicata per $b - a$.

::: figure fig:ri-continuous-integrable {fig=n1-continuous-integrable width=0.8}
La funzione $f(x) = 1 + 0.8x - 0.35x^2 + 0.04x^3$ su $[0, 4]$ con otto pezzi di ampiezza $\delta = 0.5$. Sopra ogni pezzo, il rettangolo $[x_{k-1}, x_k] \times [m_k, M_k]$ contiene il grafico. Poiché $|f(x) - f(y)| \le 0.8|x - y|$ su $[0, 4]$, ogni rettangolo ha altezza minore di $0.4$, sotto la barra $\varepsilon = 0.5$ a destra.
:::

::: example ex:ri-how-many-pieces (Quanti pezzi bastano)
Sia $f(x) = x^2$ su $[0, 3]$ e supponi di volere $U - L < 0.01$. Per $x, y \in [0, 3]$,
$$ |x^2 - y^2| = |x + y| \, |x - y| \le 6 |x - y| . $$
La dimostrazione richiede $|f(x) - f(y)| < 0.01/3$ quando $|x - y| < \delta$, quindi funziona $\delta = 0.01/18$. Allora bastano $n > 3/\delta = 5400$ pezzi. La funzione è crescente, quindi vale anche la dimostrazione del @thm:monotone-integrable, che dà lo scarto $3 \cdot 9/n$, minore di $0.01$ per $n > 2700$. La stima per le funzioni continue è più grossolana, poiché non usa l'ordine dei valori.
:::

I due teoremi coprono la maggior parte delle funzioni di un primo corso: i polinomi, $\sqrt x$, e le funzioni $\exp$, $\ln$, $\sin$ e $\cos$ del Capitolo 16 su intervalli chiusi del loro dominio. Si combinano anche con le regole della sezione successiva. Una funzione continua tranne che in un numero finito di punti di salto è integrabile (@exr:ri-finitely-many-discontinuities), e lo è anche una funzione a gradini (@exr:ri-step-functions).

::: pitfall pit:ri-continuity-needs-closed
La dimostrazione del @thm:continuous-integrable richiede che $f$ sia continua sull'intervallo chiuso $[a, b]$, estremi inclusi. La funzione $1/x$ è continua su $(0, 1]$, mentre su $[0, 1]$, con qualsiasi valore assegnato in 0, è non limitata e quindi non integrabile. Una funzione continua su $(a, b)$ e limitata è integrabile su $[a, b]$, ma ciò richiede un ulteriore argomento (@exr:ri-finitely-many-discontinuities).
:::

::: check chk:ri-integrable-classes
1. Per $f(x) = \sqrt x$ su $[0, 4]$ e $n$ pezzi uguali, stima $U(f, P_n) - L(f, P_n)$ con la dimostrazione del @thm:monotone-integrable. Quanto deve essere grande $n$ perché la differenza sia inferiore a $10^{-3}$?
2. Per $f(x) = x^3$ su $[-1, 1]$, trova un $\delta$ che funzioni nella dimostrazione del @thm:continuous-integrable per $\varepsilon = 0.1$.
3. La funzione dell'@ex:ri-infinitely-many-jumps è continua in 0? È integrabile su $[0, 1]$?
:::
