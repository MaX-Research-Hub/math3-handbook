---
title: Disegni dei moduli
source: content/A9-lie-algebras/11-highest-weight-modules/01-hwm-opening.md
source_hash: "22532c4b"
translator: agent
reviewed_by: ""
---

Sia $\mathfrak{g} = \mathfrak{sl}_3$. Un peso è una funzione lineare su $H$, e $\dim H = 2$. Possiamo quindi rappresentare i pesi di un modulo come punti di un piano. Le tre funzioni $\varepsilon_1, \varepsilon_2, \varepsilon_3$ hanno somma $0$ su $H$. Le disegniamo con lunghezze uguali e angoli di $120$ gradi, come nell'@ex:rtsp-hexagon.

## Due triangoli

Su $\mathbb{C}^3$ il vettore $e_i$ ha peso $\varepsilon_i$, poiché $he_i = h_ie_i$ per $h = \operatorname{diag}(h_1, h_2, h_3)$. I pesi sono i vertici di un triangolo, a sinistra nella @fig:hwm-opening.

Il modulo duale ha azione $(xf)(v) = -f(xv)$ (@prop:lalg-new-modules). Sia $e_1^*, e_2^*, e_3^*$ la base duale. Allora $he_i^* = -h_ie_i^*$, e i pesi sono $-\varepsilon_1, -\varepsilon_2, -\varepsilon_3$. Sono i vertici del triangolo opposto. Moduli isomorfi hanno gli stessi pesi, quindi i due moduli non sono isomorfi.

Un vettore radice sposta i punti. Se $v$ ha peso $\mu$, allora $E_{ij}v$ è $0$ oppure ha peso $\mu + \varepsilon_i - \varepsilon_j$. Quindi gli spostamenti tra i punti sono radici.

## Un esagono con un centro

Il modulo aggiunto ha le sei radici come pesi, con molteplicità $1$. Il settimo peso è $0$, e il suo spazio di peso è $H$, di dimensione $2$ (@fig:hwm-adjoint-sl3).

::: figure fig:hwm-adjoint-sl3 {fig=a9-hwm-adjoint-sl3 width=0.8}
I pesi del modulo aggiunto di $\mathfrak{sl}_3$. Ogni vertice dell'esagono ha molteplicità $1$, e il centro ha molteplicità $2$. Le frecce sottraggono le radici semplici $\alpha_1$ e $\alpha_2$, a partire dal peso massimo $\alpha_1 + \alpha_2$.
:::

## Sei punti su un triangolo

Il [[symmetric-power|quadrato simmetrico]] $S^2\mathbb{C}^3$ ha come base i sei prodotti $e_ie_j$ con $i \leq j$ (@thm:wedge-symmetric-basis). Un elemento $x$ agisce tramite $x(vw) = (xv)w + v(xw)$. Quindi $e_ie_j$ ha peso $\varepsilon_i + \varepsilon_j$. Si tratta dei tre punti $2\varepsilon_i$ e dei tre punti
$$ \varepsilon_1 + \varepsilon_2 = -\varepsilon_3, \qquad \varepsilon_1 + \varepsilon_3 = -\varepsilon_2, \qquad \varepsilon_2 + \varepsilon_3 = -\varepsilon_1 . $$
I primi tre sono i vertici di un triangolo doppio di quello di $\mathbb{C}^3$. Gli altri sono i punti medi dei suoi lati (@fig:hwm-sym2). Tutte e sei le molteplicità sono $1$.

::: figure fig:hwm-sym2 {fig=a9-hwm-sym2 width=0.7}
I sei pesi di $S^2\mathbb{C}^3$, ciascuno con il suo vettore di base. Sono i vertici e i punti medi dei lati di un triangolo. I tre punti medi sono anche i pesi del duale di $\mathbb{C}^3$.
:::

## Un vertice in ogni disegno

In ogni disegno cerchiamo un vettore di peso annullato da $E_{12}$, $E_{23}$ e $E_{13}$.

| modulo | dimensione | vettore | peso |
|---|---|---|---|
| $\mathbb{C}^3$ | $3$ | $e_1$ | $\varepsilon_1$ |
| $(\mathbb{C}^3)^*$ | $3$ | $e_3^*$ | $-\varepsilon_3$ |
| aggiunto | $8$ | $E_{13}$ | $\varepsilon_1 - \varepsilon_3$ |
| $S^2\mathbb{C}^3$ | $6$ | $e_1^2$ | $2\varepsilon_1$ |

Nella seconda riga, $(E_{ij}e_3^*)(v) = -e_3^*(E_{ij}v)$, e $E_{ij}v$ ha una terza coordinata non nulla solo per $i = 3$. In ogni modulo questo vettore è unico a meno di un fattore. Tutti gli altri pesi si ottengono da quello sottraendo un numero opportuno di volte $\alpha_1 = \varepsilon_1 - \varepsilon_2$ e $\alpha_2 = \varepsilon_2 - \varepsilon_3$. Per $\mathbb{C}^3$ si ottengono $\varepsilon_1$, $\varepsilon_1 - \alpha_1$ e $\varepsilon_1 - \alpha_1 - \alpha_2$.

Una somma diretta sovrappone due disegni, quindi ci interessano i moduli irriducibili. Per il teorema di Weyl (@thm:ssla-weyl) essi sono i mattoni di tutti i moduli di dimensione finita. La tabella suggerisce due domande.

- Che cosa determina un disegno? Il peso nell'ultima colonna determina il modulo irriducibile, con tutti i suoi pesi e molteplicità?
- Quali disegni si realizzano? Quale $\lambda \in H^*$ può comparire nell'ultima colonna?

Per $\mathfrak{sl}_2$ il Capitolo 2 ha fornito le risposte. Il peso nell'ultima colonna è un intero $m \geq 0$, ogni $m$ si realizza, e $m$ determina il modulo $V(m)$. Se si ammettono moduli di dimensione infinita, ogni $\lambda \in H^*$ si realizza.

::: check chk:hwm-opening
1. Trova i pesi del prodotto tensoriale $\mathbb{C}^3 \otimes (\mathbb{C}^3)^*$ con le loro molteplicità. Confrontali con il modulo aggiunto.
2. Trova i pesi di $S^3\mathbb{C}^3$ e disegnali. Quale vettore viene annullato da $E_{12}$, $E_{23}$ e $E_{13}$?
3. Dimostra che ogni vettore di $S^2\mathbb{C}^3$ annullato da $E_{12}$ ed $E_{23}$ è un multiplo di $e_1^2$.
:::
