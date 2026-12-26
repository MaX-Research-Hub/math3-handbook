---
title: Risposte al test
source: content/N9-partial-differential-equations/99-back/01-n9-answers.md
source_hash: "5138125d"
translator: agent
reviewed_by: ""
---

## Sei pronto?

Queste sono le risposte alla @sec:n9-are-you-ready all'inizio del libro. Dopo ogni risposta, le parentesi indicano la sezione di un libro precedente in cui si insegna quell'abilità. Se hai sbagliato una domanda, leggi quella sezione e poi rifai la domanda.

1. $\operatorname{div} F = 3$, quindi il primo integrale è $3 \cdot \frac{4}{3}\pi = 4\pi$. Sulla sfera $\nu = x$, quindi $F \cdot \nu = |x|^2 = 1$, e il secondo integrale è l'area $4\pi$ della sfera. Il teorema della divergenza dice che sono uguali. (N2, Sezioni 15.4 e 15.5.)
2. Le derivate seconde del polinomio sono 2, 2 e $-4$, quindi il suo laplaciano è 0. Per $w(r) = r^{-1}$ vale $w' = -r^{-2}$ e $w'' = 2r^{-3}$, quindi $\Delta w = 2r^{-3} - 2r^{-3} = 0$. Entrambe le funzioni sono armoniche, la seconda lontano da 0. (N2, Sezione 6.6.)
3. La sfera di raggio $r$ ha area $4\pi r^2$, quindi l'integrale è $\int_0^1 r^2 \cdot 4\pi r^2 \, dr = 4\pi/5$. Il volume di $B$ è $4\pi/3$, quindi la media è $3/5$. (N2, Sezione 11.4.)
4. $x'/x^2 = 1$ dà $-1/x = t - 1/a$, quindi $x(t) = a/(1 - at)$. La soluzione esiste per $t < 1/a$ e tende a infinito per $t \to 1/a$. Quindi il flusso di questo campo non è definito per ogni $t$: un punto con $a > 0$ va all'infinito nel tempo finito $1/a$. (N4, Sezioni 3.3, 3.4 e 3.6.)
5. Per $\lambda = \mu^2$ con $\mu > 0$, una soluzione con $y(0) = 0$ è un multiplo di $\sin\mu x$, e $\sin\mu = 0$ dà $\mu = k\pi$. Quindi $\lambda = k^2\pi^2$ per $k = 1, 2, \ldots$, con le soluzioni $c\sin k\pi x$. Se $y$ è una soluzione, moltiplica l'equazione per $y$ e integra per parti: $\lambda\int_0^1 y^2 = \int_0^1 y'^2$. Quindi $\lambda > 0$, a meno che $y' = 0$ ovunque, e allora $y = 0$. (N4, Sezione 7.5.)
6. $y(x) = (1 - x)\int_0^x s \, ds + x\int_x^1 (1 - s) \, ds = \frac{1}{2}(1 - x)x^2 + \frac{1}{2}x(1 - x)^2 = \frac{1}{2}x(1 - x)$. Quindi $y'' = -1$, e $y(0) = y(1) = 0$. (N4, Sezione 7.3.)
7. $u$ è la parte reale di $e^z$, poiché $e^{x + iy} = e^x(\cos y + i\sin y)$. Per la proprietà del valor medio la media sulla circonferenza è $u(0, 0) = 1$, per questo raggio e per ogni altro. (N5, Sezione 8.2.)
8. La stima di Cauchy sulla circonferenza $|z| = r$ dà $|f^{(k)}(0)| \le k!/r^k$ per ogni $r < 2$. Fai tendere $r$ a 2. Allora $|f^{(k)}(0)| \le k!/2^k$. (N5, Sezione 4.3.)
9. Per il teorema di Fubini l'integrale è la $n$-ésima potenza di $\int_{\mathbb{R}} e^{-s^2/(4t)} \, ds$. La sostituzione $s = 2\sqrt{t}\,v$ trasforma l'integrale in $2\sqrt{t}\int_{\mathbb{R}} e^{-v^2} \, dv = \sqrt{4\pi t}$. Quindi l'integrale è $(4\pi t)^{n/2}$. (N6, Sezione 11.5.)
10. Sia $|g| \le C$. Per $t > t_0/2$ la derivata della funzione integranda rispetto a $t$ è in valore assoluto al più $Cx^2e^{-t_0x^2/2}$. Questa funzione maggiorante è integrabile e non dipende da $t$, quindi puoi derivare sotto il segno di integrale in $t_0$. (N6, Sezione 6.5.)
11. $(\eta_\varepsilon * g)(x)$ è l'integrale di $\eta_\varepsilon(x - y)$ su $-1 \le y \le 1$, e $\eta_\varepsilon(x - y)$ si annulla per $|x - y| \ge \varepsilon$. Quindi il valore è 1 per $|x| \le 1 - \varepsilon$ e 0 per $|x| \ge 1 + \varepsilon$. Tra questi insiemi la funzione è liscia e ha valori fra 0 e 1. Per qualche $\eta$ gli insiemi con valori 1 e 0 sono un po' più grandi. (N6, Sezione 8.6.)
12. $w(x) = x$. Per il teorema di Riesz $\|\ell\| = \|w\| = (\int_0^1 x^2 \, dx)^{1/2} = 1/\sqrt{3}$. (N7, Sezione 2.4.)
13. $T$ è il limite in norma degli operatori che conservano solo i primi $m$ termini, poiché il resto ha norma $(m + 1)^{-2}$. Questi operatori hanno rango finito, quindi $T$ è compatto. Per un vettore unitario $v = \sum_{k \ge 2} a_k e_k$ vale $\langle Tv, v \rangle = \sum_{k \ge 2} k^{-2}|a_k|^2 \le 1/4$, con uguaglianza per $v = e_2$. Il valore $1/4$ è il secondo autovalore. (N7, Sezioni 9.2, 10.2 e 10.3.)
14. $u(\theta, t) = e^{-t}\cos\theta + e^{-9t}\cos 3\theta$. Per $\theta = 0$ e $t = 1$ i termini sono $e^{-1}$ ed $e^{-9}$, quindi il primo è più grande di un fattore $e^8 \approx 2981$. (N8, Sezione 4.5.)
15. La trasformata di $u''$ è $(2\pi i\xi)^2\hat{u} = -4\pi^2\xi^2\hat{u}$, quindi $(1 + 4\pi^2\xi^2)\hat{u} = \hat{f}$ e $\hat{u} = \hat{f}/(1 + 4\pi^2\xi^2)$. Il denominatore è almeno 1. Per $u + u'' = f$ il fattore è $1 - 4\pi^2\xi^2$, che si annulla in $\xi = \pm 1/(2\pi)$. Quindi una soluzione di Schwartz può esistere solo se $\hat{f}$ si annulla in questi due punti. (N8, Sezioni 5.3 e 5.5.)
