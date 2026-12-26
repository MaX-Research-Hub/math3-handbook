---
title: "Collegamento: le serie di seni in N4"
source: content/N8-fourier-analysis/02-convergence-summability/09-fejr-sine-series.md
source_hash: "7859e060"
translator: agent
reviewed_by: ""
---

Questa sezione applica i criteri di questo capitolo alle serie di seni di N4. I capitoli successivi non ne dipendono.

## Serie di seni e problemi al contorno {#sec:fejr-link-n4 link=N4}

Il Capitolo 7 di N4 ha trovato le autofunzioni $\sin n\pi t$ di $-y'' = \lambda y$ su $[0, 1]$ con le condizioni di Dirichlet $y(0) = y(1) = 0$ (@prop:bvp-dirichlet-eigen). In queste ha sviluppato altre funzioni, con coefficienti
$$ b_n = 2 \int_0^1 f(t) \sin n\pi t \, dt , $$
e ha dato per buona la convergenza della serie, come per la parabola $t(1 - t)$ dell'@ex:bvp-sine-series. Il Capitolo 8 di N4 ha poi dimostrato la convergenza per le autofunzioni di un problema regolare di Sturm-Liouville (@thm:strm-expansion). Per una funzione $f$ continua la serie converge in media quadratica, e converge uniformemente quando $f$ è di classe $C^2$ e soddisfa le condizioni al contorno.

La serie di seni è una serie di Fourier. Sia $f$ integrabile su $[0, 1]$ e sia $g$ la funzione dispari di periodo $2\pi$ che coincide con $f(\theta / \pi)$ per $0 < \theta < \pi$. Poiché $g$ è dispari, $\hat g(n) = -\frac{i}{\pi} \int_0^\pi f(\theta / \pi) \sin n\theta \, d\theta = -\frac{i}{2} b_n$, e $\hat g(-n) = -\hat g(n)$. Quindi
$$ S_N g(\pi t) = \sum_{n=1}^{N} b_n \sin n\pi t , $$ {#eq:fejr-sine-series}
e ogni risultato di questo capitolo si applica alla serie di seni passando per $g$. Ne derivano tre conseguenze.

Prima conseguenza: supponi che $f$ abbia variazione limitata su $[0, 1]$, come accade per esempio a una funzione monotona a tratti. Allora $g$ ha variazione limitata sulla circonferenza e, per il @thm:fejr-jordan, la serie di seni converge in ogni $t \in (0, 1)$ a $\frac12 \big( f(t+) + f(t-) \big)$. In $t = 0$ e $t = 1$ converge a $0$, poiché $g(0+) + g(0-) = f(0+) - f(0+) = 0$ e $g(\pi+) + g(\pi-) = -f(1-) + f(1-) = 0$, qualunque siano i valori $f(0)$ e $f(1)$. La serie soddisfa sempre le condizioni di Dirichlet, anche quando $f$ non le soddisfa.

Seconda conseguenza: sia $f$ continua su $[0, 1]$ con $f(0) = f(1) = 0$. Allora $g$ è continua sulla circonferenza e, per il @thm:fejr-fejer, le medie di Fejér della serie di seni convergono a $f$ uniformemente. Non serve alcuna derivata di $f$. Se inoltre $f$ è liscia a tratti, allora $\sum |b_n| < \infty$, per il ragionamento della Sezione 2.7, e la serie stessa converge uniformemente. La parte 3 del @thm:strm-expansion richiedeva che $f$ fosse di classe $C^2$.

Terza conseguenza: se $f(0+) \ne 0$, la funzione $g$ salta in $0$ di $2 f(0+)$ e il fenomeno di Gibbs della Sezione 2.7 compare all'estremo dell'intervallo. Il caso più semplice è $f = 1$. Allora $b_n = \frac{4}{n\pi}$ per $n$ dispari e $0$ per $n$ pari, e $g$ è l'onda quadra: la serie di seni è quella dell'@eq:fejr-square-sum con $\theta = \pi t$. Converge a $1$ in ogni $t \in (0, 1)$ e a $0$ agli estremi, e le sue somme parziali $S_N$ raggiungono $1.17898$ vicino a $t = 0$ al crescere di $N$. La costante $1$ non soddisfa le condizioni di Dirichlet e la parte 3 del @thm:strm-expansion non si applica. La parte 2 si applica e dà solo la convergenza in media quadratica.

Per la parabola dell'@ex:bvp-sine-series, $f(0) = f(1) = 0$ e $f$ è liscia, quindi il criterio di Dini, il criterio di Dirichlet-Jordan e il teorema di Fejér si applicano tutti, e i coefficienti $b_n$, dell'ordine di $n^{-3}$, danno direttamente la convergenza uniforme.
