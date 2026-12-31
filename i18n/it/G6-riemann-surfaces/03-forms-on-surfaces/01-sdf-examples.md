---
title: Quattro differenziali
source: content/G6-riemann-surfaces/03-forms-on-surfaces/01-sdf-examples.md
source_hash: "ece699d3"
translator: agent
reviewed_by: ""
---

L'integrale $\int f(z) \, dz$ lungo un cammino cambia con una sostituzione. Se $z = T(w)$, allora $f(z) \, dz = f(T(w)) \, T'(w) \, dw$. Quindi l'oggetto da integrare su una superficie non è una funzione, ma un'espressione $f(z) \, dz$ in ogni carta, con questa regola di sostituzione tra le carte. Questa sezione calcola quattro oggetti di questo tipo prima della definizione generale.

## La regola

In questa sezione, un differenziale su una superficie di Riemann $X$ è una regola che assegna in ogni carta $z$ di un atlante un'espressione $f(z) \, dz$ con $f$ meromorfa. Le espressioni devono coincidere sull'intersezione di due carte $z$ e $w$, dove
$$ f(z) \, dz = g(w) \, dw \quad \text{significa} \quad g(w) = f(z(w)) \, \frac{dz}{dw} . $$ {#eq:sdf-substitution}
La Sezione 3.3 lo rende preciso con le forme di G4. Il fattore $dz/dw$ è olomorfo e non ha zeri, poiché le applicazioni di transizione hanno derivata non nulla. Quindi $f$ e $g$ hanno lo stesso ordine in ogni punto, e ha senso parlare degli zeri e dei poli di un differenziale.

## Il toro e la sfera

Sia $\Lambda \subset \mathbb{C}$ un reticolo. Le carte di $\mathbb{C}/\Lambda$ sono inverse locali dell'applicazione quoziente, e due di esse differiscono per una costante $\lambda \in \Lambda$ su ogni parte connessa dell'intersezione (@ex:rsurf-torus). Poiché $d(z + \lambda) = dz$, l'espressione $dz$ è la stessa in tutte queste carte.

::: proposition prop:sdf-torus-dz (Il differenziale $dz$ su un toro) {lean="none: this library has only the lattice, not the torus as a complex manifold"}
Il differenziale $dz$ su $\mathbb{C}$ scende a un differenziale su $\mathbb{C}/\Lambda$ senza zeri e senza poli. Ogni differenziale su $\mathbb{C}/\Lambda$ senza poli è $c \, dz$ per una costante $c \in \mathbb{C}$.
:::

::: proof
Il primo enunciato è l'osservazione qui sopra. Sia $\omega$ un differenziale senza poli. Nelle carte del toro $\omega = f \, dz$, e l'@eq:sdf-substitution con $dz/dw = 1$ dice che le funzioni $f$ coincidono sulle intersezioni. Quindi $f$ è una funzione olomorfa su $\mathbb{C}/\Lambda$, ed è costante per il @thm:rsurf-compact-constant.
:::

Sulla sfera la stessa espressione si comporta in modo diverso.

::: proposition prop:sdf-sphere-dz (Il differenziale $dz$ sulla sfera)
Il differenziale $dz$ su $\mathbb{C}$ si estende a un differenziale su $\mathbb{P}^1$. Nella carta $w = 1/z$ in $\infty$ è
$$ dz = - \frac{dw}{w^2} , $$ {#eq:sdf-sphere-dz}
quindi non ha zeri, e il suo unico polo è un polo doppio in $\infty$ (@fig:sdf-sphere-pole). L'unico differenziale su $\mathbb{P}^1$ senza poli è $0$.
:::

::: proof
Da $z = 1/w$ ottieni $dz/dw = -1/w^2$, che è l'@eq:sdf-sphere-dz. Sia $f(z) \, dz$ un differenziale senza poli su $\mathbb{P}^1$. Allora $f$ è intera, e $-f(1/w)/w^2$ è olomorfa vicino a $w = 0$. Quindi $|f(1/w)| \le C |w|^2$ vicino a $0$, cioè $|f(z)| \le C/|z|^2$ per $|z|$ grande. Per il teorema di Liouville (@thm:cif-liouville) $f$ è costante, e la costante è $0$.
:::

::: lean prop:sdf-sphere-dz
:::

::: figure fig:sdf-sphere-pole {fig=g6-sdf-sphere-pole width=0.85}
Il differenziale $dz$ vicino a $\infty$. In ogni punto la freccia indica la direzione $v$ in cui $dz$ prende valori reali positivi. (a) Nella carta $z$ tutte le frecce sono parallele. (b) Nella carta $w = 1/z$ la freccia in $w = r e^{i\theta}$ ha angolo $2\theta + \pi$, quindi compie due giri lungo una circonferenza attorno a $w = 0$.
:::

## Due differenziali su y² = x⁵ − 1

Sia $X$ la superficie compatta $y^2 = x^5 - 1$ della Sezione 1.7, con un punto $\infty$ sopra $x = \infty$. Su $X$ le funzioni $x$ e $y$ sono meromorfe, e $2 y \, dy = 5 x^4 \, dx$.

::: example ex:sdf-genus-two ($dx/y$ e $x \, dx/y$)
In un punto con $y \neq 0$ la funzione $x$ è una carta, quindi $dx/y$ non ha poli né zeri lì. In una radice $a$ di $x^5 - 1$ la funzione $y$ è una carta vicino a $(a, 0)$ per l'@eq:rsurf-branch-chart, e $dx/y = 2 \, dy/(5 x^4)$. Qui $x$ è vicino a $a \neq 0$, quindi di nuovo non c'è né polo né zero. Il denominatore $y$ di $dx/y$ si annulla in $(a, 0)$, ma anche $dx$ si annulla lì.

In $\infty$ usa la carta $v$ dell'@eq:rsurf-second-chart, con $x = 1/u$, $y = v/u^3$ e $v^2 = u - u^6$. Allora $dx = -du/u^2$ e $2 v \, dv = (1 - 6 u^5) \, du$, quindi
$$ \frac{dx}{y} = - \frac{u \, du}{v} = - \frac{2 u \, dv}{1 - 6 u^5} , \qquad \frac{x \, dx}{y} = - \frac{du}{v} = - \frac{2 \, dv}{1 - 6 u^5} . $$ {#eq:sdf-genus-two-infinity}
Poiché $u = v^2 + \cdots$, il primo ha uno zero doppio in $\infty$, e il secondo non ha né zeri né poli lì. Quindi nessuno dei due differenziali ha un polo su $X$. L'unico zero di $dx/y$ è lo zero doppio in $\infty$. Gli zeri di $x \, dx/y$ sono in $x = 0$, i due punti $(0, i)$ e $(0, -i)$, tutti e due semplici (@fig:sdf-zeros-poles).
:::

::: figure fig:sdf-zeros-poles {fig=g6-sdf-zeros-poles width=0.9}
La superficie $y^2 = x^5 - 1$ sopra la sfera degli $x$, disegnata nel piano, con $\infty$ a destra. Le croci sono le cinque radici di $x^5 - 1$, dove i due fogli si incontrano. (a) $dx/y$ ha uno zero doppio, nell'unico punto sopra $\infty$. (b) $x \, dx/y$ ha due zeri semplici, i punti $(0, \pm i)$ sopra $x = 0$. Nessuno dei due ha poli.
:::

Se $c_0 \, dx/y + c_1 x \, dx/y = 0$, allora $c_0 + c_1 x = 0$ in infiniti punti, quindi $c_0 = c_1 = 0$. Abbiamo quindi trovato $0$, $1$ e $2$ differenziali indipendenti senza poli su superfici di genere $0$, $1$ e $2$.

::: check chk:sdf-examples
1. Scrivi $z \, dz$ e $dz/z$ su $\mathbb{P}^1$ nella carta $w = 1/z$, e trova i loro zeri e i loro poli.
2. Trova gli zeri e i poli di $x^2 \, dx/y$ su $y^2 = x^5 - 1$.
3. Sia $\Lambda' = 2 \Lambda$. L'applicazione $F \colon \mathbb{C}/\Lambda \to \mathbb{C}/\Lambda'$, $[z] \mapsto [2z]$, è biolomorfa. In quale differenziale su $\mathbb{C}/\Lambda$ la sostituzione $z' = 2z$ trasforma $dz'$?
:::
