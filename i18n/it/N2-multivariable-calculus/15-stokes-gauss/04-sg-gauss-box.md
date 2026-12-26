---
title: Il teorema di Gauss per una scatola e per solidi elementari
source: content/N2-multivariable-calculus/15-stokes-gauss/04-sg-gauss-box.md
source_hash: "79945134"
translator: agent
reviewed_by: ""
---

Il bordo di un solido è una superficie chiusa, e le diamo la normale esterna. Il flusso di un campo uscente dal solido è l'integrale di $\mathbf{F} \cdot \mathbf{n}$ sul bordo. Il teorema di Gauss afferma che questo flusso è uguale all'integrale triplo della divergenza. La dimostrazione è quella del teorema di Green per un rettangolo, con una dimensione in più.

## Una scatola

Sia $Q = [a_1, b_1] \times [a_2, b_2] \times [a_3, b_3]$ una scatola, e scriviamo il campo come $\mathbf{F} = (F_1, F_2, F_3)$. Il bordo $\partial Q$ ha sei facce, mostrate nella @fig:sg-gauss-box. Sulla faccia $x_1 = b_1$ la normale esterna è $\mathbf{e}_1$, e sulla faccia $x_1 = a_1$ è $-\mathbf{e}_1$. Le altre quattro facce hanno normali $\pm \mathbf{e}_2$ e $\pm \mathbf{e}_3$.

::: figure fig:sg-gauss-box {fig=n2-gauss-box width=0.6}
Una scatola e le sue sei facce, con la normale esterna unitaria al centro di ciascuna faccia. Le normali delle due facce $x_1 = a_1$ e $x_1 = b_1$ sono $-\mathbf{e}_1$ e $\mathbf{e}_1$, quindi queste facce vedono solo la prima coordinata $F_1$ del campo. Un segmento parallelo all'asse $x_1$ entra nella scatola da una delle due ed esce dall'altra.
:::

::: theorem thm:gauss-box (Teorema di Gauss per una scatola)
Sia $Q$ una scatola in $\mathbb{R}^3$, e sia $\mathbf{F}$ un campo vettoriale di classe $C^1$ su un aperto che contiene $Q$. Allora
$$ \iint_{\partial Q} \mathbf{F} \cdot d\mathbf{S} = \iiint_Q \operatorname{div} \mathbf{F} \, dV , $$ {#eq:sg-gauss-box}
dove $\partial Q$ ha la normale esterna.
:::

::: proof
Mostriamo che le due facce con normali $\pm \mathbf{e}_1$ danno $\iiint_Q \partial F_1 / \partial x_1 \, dV$. Lo stesso ragionamento per le altre due coppie dà gli integrali di $\partial F_2 / \partial x_2$ e $\partial F_3 / \partial x_3$, e la somma è l'@eq:sg-gauss-box.

Sulla faccia $x_1 = b_1$ si ha $\mathbf{F} \cdot \mathbf{n} = F_1$, e sulla faccia $x_1 = a_1$ si ha $\mathbf{F} \cdot \mathbf{n} = -F_1$. Ciascuna faccia è un rettangolo $A = [a_2, b_2] \times [a_3, b_3]$ trasportato nello spazio, con $dS = dx_2 \, dx_3$. Quindi le due facce danno
$$ \iint_A \big( F_1(b_1, x_2, x_3) - F_1(a_1, x_2, x_3) \big) \, dx_2 \, dx_3 = \iint_A \int_{a_1}^{b_1} \frac{\partial F_1}{\partial x_1}(x_1, x_2, x_3) \, dx_1 \, dx_2 \, dx_3 , $$
per il teorema fondamentale del calcolo in $x_1$ a $(x_2, x_3)$ fissati. La funzione $\partial F_1 / \partial x_1$ è continua su $Q$, quindi il teorema di Fubini (@thm:fubini-box) trasforma l'integrale iterato in $\iiint_Q \partial F_1 / \partial x_1 \, dV$.
:::

::: lean thm:gauss-box
:::

La stessa dimostrazione funziona per una scatola in $\mathbb{R}^n$, con $2n$ facce. Per $n = 2$ è la forma a flusso del teorema di Green su un rettangolo (@prop:green-flux-form).

::: example ex:sg-cube-again (Il cubo del Capitolo 14)
Nell'@ex:surf-cube-flux il campo $\mathbf{F}(\mathbf{x}) = \mathbf{x}$ aveva flusso 3 attraverso il cubo unitario. La sua divergenza è 3, e il cubo ha volume 1, quindi il @thm:gauss-box dà subito 3. Per il cubo $[0, 2]^3$ dà $3 \cdot 8 = 24$, e per il campo $(x^2, \ y^2, \ z^2)$ sul cubo unitario dà $\iiint (2x + 2y + 2z) \, dV = 3$.
:::

Ora dimostriamo l'@eq:sg-div-limit. Sia $Q_h$ il cubo di lato $h$ con centro $\mathbf{p}$. Per il @thm:gauss-box il flusso attraverso $Q_h$ è $\iiint_{Q_h} \operatorname{div} \mathbf{F} \, dV$. Sia $\varepsilon > 0$. La divergenza è continua, quindi differisce da $\operatorname{div} \mathbf{F}(\mathbf{p})$ di meno di $\varepsilon$ su $Q_h$ quando $h$ è piccolo. Allora il flusso differisce da $h^3 \operatorname{div} \mathbf{F}(\mathbf{p})$ al più di $h^3 \varepsilon$. Questo è l'@eq:sg-div-limit.

## Solidi elementari

Un solido compreso tra due grafici è l'analogo nello spazio della regione elementare della @def:elementary-region. Per il teorema di Gauss abbiamo bisogno di una descrizione del genere in ciascuna delle tre direzioni.

::: definition def:elementary-solid (Solido elementare)
Un insieme $E \subseteq \mathbb{R}^3$ è un **solido elementare** se ha la seguente forma per ciascuna delle tre coordinate. Per la coordinata $z$:
$$ E = \{ (x, y, z) : (x, y) \in D, \ \varphi(x, y) \le z \le \psi(x, y) \} , $$
dove $D$ è una regione elementare del piano $xy$, e $\varphi \le \psi$ sono funzioni continue su $D$ di classe $C^1$ nell'interno di $D$. Per le coordinate $x$ e $y$ vale lo stesso con i ruoli delle lettere scambiati. Inoltre, il bordo di $E$ è formato da un numero finito di pezzi di superficie regolari.
:::

::: lean def:elementary-solid
:::

Scatole, tetraedri, palle e cilindri pieni sono solidi elementari. Per la palla di raggio $a$, la regione $D$ è il disco di raggio $a$, e $\psi = -\varphi = \sqrt{a^2 - x^2 - y^2}$. Questa funzione non ha derivata sulla circonferenza $x^2 + y^2 = a^2$, ed è per questo che la definizione richiede le derivate solo all'interno di $D$. Un cono pieno non è un solido elementare, perché il suo vertice è un punto interno a $D$ dove $\varphi$ non ha derivata. Il bordo di un solido elementare ha tre parti, mostrate nella @fig:sg-gauss-elementary. Sono la superficie superiore, il grafico di $\psi$; quella inferiore, il grafico di $\varphi$; e la parete laterale, l'insieme dei punti $(x, y, z)$ con $(x, y)$ su $\partial D$ e $\varphi \le z \le \psi$. La parete laterale è verticale, e può essere vuota.

::: figure fig:sg-gauss-elementary {fig=n2-gauss-elementary width=0.75}
Un solido compreso tra il grafico di $\varphi$ in basso e il grafico di $\psi$ in alto, sopra un disco $D$ del piano $xy$. La normale esterna punta verso l'alto sulla superficie superiore, verso il basso su quella inferiore e lateralmente sulla parete verticale. Un segmento verticale entra nel solido dalla superficie inferiore ed esce da quella superiore.
:::

::: theorem thm:gauss-elementary (Teorema di Gauss per un solido elementare) {lean="none: the proof needs flux integrals over the curved faces of an elementary solid, and it is long"}
Sia $E$ un solido elementare, e sia $\mathbf{F}$ un campo vettoriale di classe $C^1$ su un aperto che contiene $E$. Allora
$$ \iint_{\partial E} \mathbf{F} \cdot d\mathbf{S} = \iiint_E \operatorname{div} \mathbf{F} \, dV , $$ {#eq:sg-gauss}
dove $\partial E$ ha la normale esterna.
:::

::: proof
Scriviamo $\mathbf{F} = (P, Q, R)$. Dimostriamo
$$ \iint_{\partial E} (0, 0, R) \cdot d\mathbf{S} = \iiint_E \frac{\partial R}{\partial z} \, dV $$ {#eq:sg-gauss-third}
con la descrizione di $E$ nella direzione $z$. Le descrizioni nelle direzioni $x$ e $y$ danno le stesse formule per $P$ e $Q$, e la somma è l'@eq:sg-gauss.

Sulla parete laterale la normale è orizzontale, quindi $(0, 0, R) \cdot \mathbf{n} = 0$, e la parete dà 0. La superficie superiore è il grafico di $\psi$ su $D$, e la sua normale esterna punta verso l'alto. Per l'@eq:surf-graph-flux con il campo $(0, 0, R)$, la superficie superiore dà $\iint_D R(x, y, \psi(x, y)) \, dA$. Se $\psi$ ha derivate solo all'interno di $D$, come per una palla, applichiamo l'@eq:surf-graph-flux a regioni più piccole contenute in $D$ e le facciamo crescere fino a $D$, come nell'@ex:surf-hemisphere-graph. L'integrando $R(x, y, \psi(x, y))$ è continua su $D$, quindi il limite è lo stesso integrale. Omettiamo i dettagli di questo limite. La superficie inferiore è il grafico di $\varphi$, e la sua normale esterna punta verso il basso, in direzione opposta alla normale del grafico. Quindi la superficie inferiore dà $-\iint_D R(x, y, \varphi(x, y)) \, dA$. Insieme,
$$ \iint_{\partial E} (0, 0, R) \cdot d\mathbf{S} = \iint_D \big( R(x, y, \psi) - R(x, y, \varphi) \big) \, dA = \iint_D \int_{\varphi(x, y)}^{\psi(x, y)} \frac{\partial R}{\partial z} \, dz \, dA , $$
per il teorema fondamentale del calcolo in $z$. Il secondo membro è $\iiint_E \partial R / \partial z \, dV$ per il teorema di Fubini per un solido compreso tra due grafici, @eq:mult-fubini-solid.
:::

## Esempi

::: example ex:sg-gauss-cylinder (Un cilindro)
Sia $E$ il cilindro pieno $x^2 + y^2 \le 4$, $0 \le z \le 3$, e sia $\mathbf{F} = (x^3, \ y^3, \ z^2)$. Il flusso attraverso la superficie laterale curva e i due dischi richiede tre integrali. Con il teorema di Gauss, $\operatorname{div} \mathbf{F} = 3x^2 + 3y^2 + 2z$, e in coordinate cilindriche
$$ \iiint_E \operatorname{div} \mathbf{F} \, dV = \int_0^3 \int_0^{2\pi} \int_0^2 (3s^2 + 2z) \, s \, ds \, d\theta \, dz = \int_0^3 2\pi (12 + 4z) \, dz = 72\pi + 36\pi = 108\pi . $$
:::

Con $\mathbf{F} = (x, 0, 0)$, $(0, y, 0)$ oppure $(0, 0, z)$ si ha $\operatorname{div} \mathbf{F} = 1$, e il teorema dà il volume di $E$ come flusso. La media dei tre campi è $\mathbf{x}/3$, quindi
$$ \operatorname{vol}(E) = \frac{1}{3} \iint_{\partial E} \mathbf{x} \cdot \mathbf{n} \, dS . $$ {#eq:sg-volume-flux}
Per la palla di raggio $a$, $\mathbf{x} \cdot \mathbf{n} = a$ sulla sfera, e la formula dà $\frac{1}{3} a \cdot 4\pi a^2 = \frac{4}{3}\pi a^3$.

## Verifica numerica del teorema

La funzione `FluxOut` degli esempi calcola il flusso attraverso le facce di una scatola una per una, con la regola del punto medio su ciascuna faccia. La funzione `DivIntegral` calcola l'integrale triplo della divergenza con la regola del punto medio su $m^3$ piccole scatole. Il ciclo sul flusso accoppia le due facce con normali $\pm \mathbf{e}_k$, come nella dimostrazione del @thm:gauss-box:

```go file=examples/N2/boxflux/boxflux.go region=flux
sum := 0.0
for k := 0; k < 3; k++ {
    i, j := (k+1)%3, (k+2)%3 // the coordinates along the two faces
    hi, hj := (b[i]-a[i])/float64(m), (b[j]-a[j])/float64(m)
    for s := 0; s < m; s++ {
        for t := 0; t < m; t++ {
            var p, q [3]float64 // the matching points on the two faces
            p[i] = a[i] + (float64(s)+0.5)*hi
            p[j] = a[j] + (float64(t)+0.5)*hj
            q = p
            p[k], q[k] = b[k], a[k]
            sum += (F(p)[k] - F(q)[k]) * hi * hj
        }
    }
}
return sum
```

Per il campo dell'@ex:sg-gauss-cylinder sulla scatola $[0, 1] \times [0, 2] \times [0, 3]$ entrambe le funzioni danno $48$ a meno dell'errore della regola del punto medio, che decresce come $1/m^2$ (@exr:sg-box-compute).

::: check chk:sg-gauss
1. Usa il @thm:gauss-box per calcolare il flusso di $\mathbf{F} = (xy, \ yz, \ zx)$ attraverso il cubo unitario $[0, 1]^3$.
2. Usa l'@eq:sg-volume-flux per calcolare il volume del tetraedro con vertici $\mathbf{0}$, $\mathbf{e}_1$, $\mathbf{e}_2$ e $\mathbf{e}_3$. Perché $\mathbf{x} \cdot \mathbf{n} = 0$ su tre delle sue facce?
:::
