---
title: Il punto medio di un segmento
source: content/S12-geometry-and-transformations/10-distance-in-the-plane/02-dist-midpoint.md
source_hash: "af2da970"
translator: agent
reviewed_by: ""
---

Nel Capitolo 3 hai trovato il [[midpoint|punto medio]] di un segmento con riga e compasso (@sec:ruc-bisectors). Nel piano cartesiano puoi trovarlo con i calcoli.

## Su una retta dei numeri

Partiamo da una retta dei numeri. Il punto medio dei numeri 3 e 11 è 7, perché $7 - 3 = 4$ e $11 - 7 = 4$. Il numero 7 è la media di 3 e 11: $\frac{3 + 11}{2} = 7$. Allo stesso modo, il punto medio di $-5$ e $1$ è $\frac{-5 + 1}{2} = -2$. Per due numeri qualsiasi $p$ e $q$, la media $m = \frac{p + q}{2}$ dista $\frac{|q - p|}{2}$ da ciascuno di essi.

## Nel piano

Nel piano, prendi la media delle prime coordinate e la media delle seconde coordinate. La @fig:dist-midpoint mostra perché questo dà il punto medio.

::: figure fig:dist-midpoint {fig=s12-dist-midpoint width=0.55}
I punti $A(1, 1)$, $B(7, 5)$ e $M(4, 3)$. I triangoli rettangoli $AKM$ e $MLB$ hanno gli stessi cateti 3 e 2, quindi $AM = MB$.
:::

::: theorem thm:dist-midpoint (Formula del punto medio)
Il punto medio del segmento da $A(x_1, y_1)$ a $B(x_2, y_2)$ è il punto
$$
M\left(\frac{x_1 + x_2}{2}, \frac{y_1 + y_2}{2}\right) .
$$
:::

::: proof
Scriviamo $d = AB$. Da $A$ a $M$, la prima coordinata varia di
$$
\frac{x_1 + x_2}{2} - x_1 = \frac{x_2 - x_1}{2} ,
$$
e la seconda coordinata varia di $\frac{y_2 - y_1}{2}$. Entrambe le differenze sono la metà delle differenze da $A$ a $B$. Quindi per il @thm:dist-formula,
$$
AM = \sqrt{\frac{(x_2 - x_1)^2}{4} + \frac{(y_2 - y_1)^2}{4}} = \frac{1}{2}\sqrt{(x_2 - x_1)^2 + (y_2 - y_1)^2} = \frac{d}{2} .
$$
Allo stesso modo, $MB = \frac{d}{2}$. Quindi $AM = MB$ e $AM + MB = d = AB$.

Resta da dimostrare che $M$ sta sul segmento $AB$. Supponiamo che $M$ non stia sulla retta $AB$. Allora $AMB$ è un triangolo, e la disuguaglianza triangolare (@thm:ruc-triangle-inequality) dà $AB < AM + MB$. Questo è falso, perché $AM + MB = AB$. Supponiamo che $M$ stia sulla retta $AB$ ma fuori dal segmento. Allora uno dei punti $A$ e $B$ è fra $M$ e l'altro punto, quindi $AM$ o $MB$ è più lungo di $AB$. Anche questo è falso, perché entrambi valgono $\frac{d}{2}$. Quindi $M$ sta sul segmento $AB$, e $AM = MB$: è il punto medio.
:::

L'enunciato del @thm:dist-midpoint è la **formula del punto medio**. A parole: il punto medio ha la media delle due prime coordinate e la media delle due seconde coordinate.

::: example ex:dist-mid-first (Punto medio e lunghezza)
Trova il punto medio e la lunghezza del segmento da $A(1, -2)$ a $B(4, 2)$.

Soluzione. Il punto medio è
$$
M\left(\frac{1 + 4}{2}, \frac{-2 + 2}{2}\right) = M(2.5, 0) .
$$
Il punto medio sta sull'asse $x$, come mostra la @fig:dist-mid-example. La lunghezza è $AB = \sqrt{(4 - 1)^2 + (2 - (-2))^2} = \sqrt{3^2 + 4^2} = \sqrt{25} = 5$.
:::

::: figure fig:dist-mid-example {fig=s12-dist-mid-example width=0.4}
Il segmento da $A(1, -2)$ a $B(4, 2)$ ha lunghezza 5 e punto medio $M(2.5, 0)$ sull'asse $x$.
:::

La formula del punto medio funziona anche al contrario. Se conosci un estremo e il punto medio, puoi trovare l'altro estremo.

::: example ex:dist-other-end (L'altro estremo)
Il segmento $AB$ ha l'estremo $A(-3, 5)$ e il punto medio $M(1, 2)$. Trova l'estremo $B$.

Soluzione. Scrivi $B(x, y)$. La formula del punto medio dà $\frac{-3 + x}{2} = 1$ e $\frac{5 + y}{2} = 2$. Quindi $-3 + x = 2$ e $5 + y = 4$, e $B = (5, -1)$. C'è un ragionamento più breve. Da $A$ a $M$ ti sposti di 4 a destra e di 3 in basso. Da $M$ a $B$ ti sposti nello stesso modo: $B = (1 + 4, 2 - 3) = (5, -1)$.
:::

In generale, $B = (2m_1 - x_1, 2m_2 - y_1)$ quando $A(x_1, y_1)$ è un estremo e $M(m_1, m_2)$ è il punto medio.

::: pitfall pit:dist-mid-subtract (Somma, non sottrarre)
Uno studente trova il punto medio di $(2, 8)$ e $(6, 2)$ come $\left(\frac{6 - 2}{2}, \frac{8 - 2}{2}\right) = (2, 3)$. Queste sono le metà delle differenze: dicono di quanto ci si sposta, non dove sta il punto. Il punto medio usa le somme: $\left(\frac{2 + 6}{2}, \frac{8 + 2}{2}\right) = (4, 5)$. Controlla che la risposta sia tra gli estremi in entrambe le coordinate.
:::

::: check chk:dist-midpoint
1. Trova il punto medio del segmento da $(-4, 7)$ a $(10, -1)$.
2. Trova il punto medio del segmento da $(0.5, 3)$ a $(2, -3)$.
3. Il punto medio di $PQ$ è $(0, 0)$, e $P = (3, -7)$. Trova $Q$.
:::
