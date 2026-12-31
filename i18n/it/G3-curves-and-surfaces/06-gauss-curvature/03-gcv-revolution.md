---
title: Superfici di rotazione
source: content/G3-curves-and-surfaces/06-gauss-curvature/03-gcv-revolution.md
source_hash: "1f1609ca"
translator: agent
reviewed_by: ""
---

Una superficie di rotazione ha curvature costanti lungo ogni parallelo, quindi sono funzioni di una sola variabile. Con un profilo parametrizzato per lunghezza d'arco la curvatura gaussiana ha una formula breve e il suo integrale sulla superficie si può calcolare in forma chiusa.

## La curvatura gaussiana di una superficie di rotazione

::: proposition prop:gcv-revolution (Curvature di una superficie di rotazione)
Sia $(\varphi(v), \psi(v))$ una curva meridiana con $\varphi > 0$ e $\varphi'^2 + \psi'^2 = 1$, e sia $\mathbf{x}(u, v) = (\varphi(v)\cos u, \ \varphi(v)\sin u, \ \psi(v))$ con la normale della carta. Allora
$$ K = -\frac{\varphi''}{\varphi} , \qquad H = \frac{1}{2}\Big( \varphi''\psi' - \varphi'\psi'' - \frac{\psi'}{\varphi} \Big) . $$ {#eq:gcv-revolution}
:::

::: proof
Per l'@ex:gmap-revolution, $E = \varphi^2$, $F = 0$, $G = 1$, $e = -\varphi\psi'$, $f = 0$ e $g = \varphi''\psi' - \varphi'\psi''$. Per l'@eq:gcv-formulas,
$$ K = \frac{eg}{EG} = -\frac{\varphi''\psi'^2 - \varphi'\psi'\psi''}{\varphi} . $$
Derivando $\varphi'^2 + \psi'^2 = 1$ si ottiene $\varphi'\varphi'' + \psi'\psi'' = 0$, quindi $-\varphi'\psi'\psi'' = \varphi'^2\varphi''$. Allora il numeratore è $\varphi''(\psi'^2 + \varphi'^2) = \varphi''$. La formula per $H$ è $(eG + gE)/(2EG)$.
:::

La curvatura gaussiana dipende solo da $\varphi$, e $\varphi$ è l'unica funzione nella prima forma fondamentale $E = \varphi^2$, $F = 0$, $G = 1$. Il Capitolo 7 mostra che non è un caso. Dove il profilo si piega verso l'asse, $\varphi'' < 0$ e $K > 0$; dove si piega allontanandosi dall'asse, $K < 0$.

::: example ex:gcv-revolution-examples (Sfere, cilindri e coni)
1. La sfera di raggio $r$ ha profilo $\varphi(v) = r\cos(v/r)$, $\psi(v) = r\sin(v/r)$, con velocità unitaria. Allora $\varphi'' = -\varphi/r^2$ e $K = 1/r^2$.
2. Il cilindro ha $\varphi = r$, e il cono con semiapertura $\alpha$ ha $\varphi(v) = v\sin\alpha$, $\psi(v) = v\cos\alpha$. In tutti e due i casi $\varphi'' = 0$, quindi $K = 0$.
:::

La @fig:gcv-revolution-profiles mostra un profilo con una strozzatura e un rigonfiamento, e la superficie che genera.

::: figure fig:gcv-revolution-profiles {fig=g3-gcv-revolution-profiles width=0.8}
A sinistra: il profilo $\varphi(s) = 1.2 + 0.5\sin s$, $-\pi \le s \le \pi$, parametrizzato per lunghezza d'arco, e l'asse. A destra: la superficie di rotazione, con $K = 0.5\sin s/(1.2 + 0.5\sin s)$. Nel rigonfiamento ($0 < s < \pi$) il profilo si piega verso l'asse e $K > 0$; nella strozzatura ($-\pi < s < 0$) si piega allontanandosi e $K < 0$.
:::

## Curvatura totale

::: definition def:gcv-total-curvature (Curvatura totale)
Sia $R = \mathbf{x}(Q)$ una regione in una carta, come nella @def:ffm-area. La sua **curvatura totale** è
$$ \iint_R K \, dA = \iint_Q K\,\sqrt{EG - F^2} \, du \, dv . $$
Una regione che non sta tutta in una sola carta, come una superficie compatta, si taglia lungo delle curve in pezzi che stanno ognuno in una carta, e si sommano gli integrali dei pezzi.
:::

::: lean def:gcv-total-curvature
:::

La funzione integranda è $K$ moltiplicato per l'elemento d'area dell'@eq:ffm-area, quindi la curvatura totale non dipende dalla carta né dal modo di tagliare, come per l'area. Per la superficie della @prop:gcv-revolution con $a \le v \le b$ l'elemento d'area è $\varphi\,du\,dv$, e
$$ \iint K \, dA = \int_0^{2\pi} \!\! \int_a^b -\frac{\varphi''}{\varphi}\,\varphi \, dv \, du = -2\pi \big( \varphi'(b) - \varphi'(a) \big) . $$ {#eq:gcv-revolution-total}
Per la sfera unitaria, $\varphi(v) = \cos v$ su $[-\pi/2, \pi/2]$, e la curvatura totale è $-2\pi(-1 - 1) = 4\pi$. La curvatura totale dipende solo dalla pendenza del profilo ai suoi due estremi.

::: proposition prop:gcv-torus-total (La curvatura totale del toro)
Sul toro dell'@eq:gmap-torus, la metà esterna $\cos v > 0$ ha curvatura totale $4\pi$, la metà interna $\cos v < 0$ ha $-4\pi$, e il toro intero ha $0$.
:::

::: proof
Per l'@eq:gmap-torus, $\sqrt{EG - F^2} = R(A + R\cos v)$, e con l'@eq:gcv-torus, $K\sqrt{EG - F^2} = \cos v$. La carta copre tutto il toro tranne due circonferenze, che hanno area $0$. La metà esterna dà $\int_0^{2\pi}\!\int_{-\pi/2}^{\pi/2} \cos v \, dv\,du = 2\pi \cdot 2 = 4\pi$, e la metà interna dà $2\pi\int_{\pi/2}^{3\pi/2} \cos v\,dv = -4\pi$.
:::

La @fig:gcv-torus mostra le due metà e la densità $\cos v$. La curvatura totale del toro non dipende da $A$ né da $R$, e quella della sfera non dipende dal raggio. Il Capitolo 10 dimostra che la curvatura totale di ogni superficie compatta è $2\pi$ moltiplicato per un intero che dipende solo dalla sua topologia: $2$ per la sfera e $0$ per il toro.

::: figure fig:gcv-torus {fig=g3-gcv-torus width=1.0}
A sinistra: il toro con $A = 2$ e $R = 0.8$, con la metà esterna ($K > 0$) e la metà interna ($K < 0$) in due colori. A destra: $K$ come funzione di $v$ (linea continua), e la densità $\cos v$ di $K\,dA$ (in colore). Le aree in colore sopra e sotto l'asse sono uguali, quindi la curvatura totale è $0$.
:::

::: check chk:gcv-revolution
1. Usa l'@eq:gcv-revolution-total per trovare la curvatura totale della calotta della sfera unitaria sopra la latitudine $v_0$, e confrontala con la sua area nell'@ex:ffm-cap.
2. Dove è massima $K$ sulla superficie della @fig:gcv-revolution-profiles, e quanto vale lì?
:::
