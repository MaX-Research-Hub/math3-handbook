---
title: Quanto in fretta si allontanano le geodetiche?
source: content/G8-riemannian-geometry/05-jacobi-fields/01-jac-opening.md
source_hash: "8d39bb45"
translator: agent
reviewed_by: ""
---

Due geodetiche di velocità unitaria partono da un punto $p$ e formano un angolo $\varepsilon$. A quale distanza si trovano dopo un arco di lunghezza $r$?

Sulla sfera unitaria sono $\cos r \, p + \sin r \, v$ e $\cos r \, p + \sin r \, v'$, dove $v, v'$ sono versori con angolo $\varepsilon$ (@prop:rgeo-model-geodesics). In $\mathbb{R}^3$ la distanza dei due punti è $\sin r \, |v - v'| = 2 \sin r \sin\frac{\varepsilon}{2}$. Una corda di questa lunghezza corrisponde a un arco di lunghezza $d$ con $\sin \frac{d}{2} = \sin r \sin \frac{\varepsilon}{2}$. Nel piano $\frac{d}{2} = r \sin\frac{\varepsilon}{2}$. In $\mathbb{H}^2$ lo stesso calcolo in $\mathbb{R}^{2,1}$ dà $\sinh\frac{d}{2} = \sinh r \sin\frac{\varepsilon}{2}$. Per $r$ fisso e $\varepsilon \to 0$ le tre distanze sono
$$ \varepsilon \sin r , \qquad \varepsilon \, r , \qquad \varepsilon \sinh r , $$ {#eq:jac-three}
a meno di un errore dell'ordine di $\varepsilon^3$. L'arco della circonferenza di raggio $r$ fra i due punti ha esattamente questa lunghezza, rispetto alla metrica $dr^2 + \mathrm{sn}_k(r)^2 d\theta^2$ dell'@eq:rmet-sn (@fig:jac-opening).

Le tre funzioni $f(r) = \sin r, r, \sinh r$ soddisfano una sola equazione:
$$ f'' + K f = 0 , \qquad f(0) = 0 , \quad f'(0) = 1 , $$ {#eq:jac-surface}
con curvatura $K = 1, 0, -1$. Per il @thm:geo-jacobi-polar questo vale su ogni superficie, con $K$ nel punto a distanza $r$. L'equazione dice che la curvatura positiva piega le geodetiche l'una verso l'altra, e quella negativa le allontana.

In dimensione $n \ge 3$ la distanza fra geodetiche vicine è un vettore, perché la seconda geodetica può trovarsi in direzioni diverse dalla prima. Serve quindi un'equazione per un campo vettoriale lungo una geodetica, e $K$ diventa un'applicazione lineare costruita da $R$.

Le funzioni dell'@eq:jac-three dicono anche quanto l'applicazione $\exp_p$ dilata un vettore ortogonale alla semiretta. Le soluzioni descrivono quindi la derivata di $\exp_p$ e con essa la metrica in coordinate normali.

::: check chk:jac-opening (Verifica)
1. Due geodetiche sulla sfera unitaria formano un angolo di $1^\circ$. A quale distanza arrivano al massimo, a meno di termini dell'ordine di $\varepsilon^3$, e dopo quale lunghezza?
2. In $\mathbb{H}^2$ il settore con $\varepsilon = \frac{1}{100}$ ha un arco di lunghezza $1$ a un certo $r$. Calcola $r$.
3. Quale $f$ soddisfa l'@eq:jac-surface su una sfera di raggio $a$?
:::
