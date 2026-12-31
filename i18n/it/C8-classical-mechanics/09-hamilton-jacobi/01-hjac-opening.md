---
title: Funzioni generatrici
source: content/C8-classical-mechanics/09-hamilton-jacobi/01-hjac-opening.md
source_hash: "b738b174"
translator: agent
reviewed_by: ""
---

Un'applicazione canonica di $\mathbb{R}^{2n}$ ha $2n$ funzioni componente che devono rispettare molte condizioni. Questa sezione costruisce queste applicazioni a partire da una sola funzione [@arnold1989, §48].

## Una funzione genera un'applicazione

In questo capitolo $q = (q^1, \dots, q^n)$ e $p = (p_1, \dots, p_n)$ sono le coordinate canoniche vecchie, e $Q = (Q^1, \dots, Q^n)$ e $P = (P_1, \dots, P_n)$ sono quelle nuove. Quindi $Q$ qui non è la varietà delle configurazioni. Scrivi $p\,dq = \sum_i p_i\,dq^i$ e $Q\,dP = \sum_i Q^i\,dP_i$. Tutte le funzioni sono lisce.

Prendi le posizioni vecchie $q$ e i momenti nuovi $P$ come variabili indipendenti.

::: definition def:hjac-generating-function (Funzione generatrice)
Sia $D \subseteq \mathbb{R}^n \times \mathbb{R}^n$ aperto e sia $S(q, P)$ una funzione liscia su $D$ con
$$ \det\Bigl( \frac{\partial^2S}{\partial q^i\,\partial P_j} \Bigr) \ne 0 \quad \text{su } D . $$ {#eq:hjac-mixed}
Allora $S$ è una **funzione generatrice di una trasformazione canonica**. La relazione che genera tra $(q, p)$ e $(Q, P)$ è
$$ p_i = \frac{\partial S}{\partial q^i}(q, P) , \qquad Q^i = \frac{\partial S}{\partial P_i}(q, P) . $$ {#eq:hjac-generating}
:::

La prima formula dà $p$ a partire da $q$ e $P$. Per trovare l'applicazione, risolvila rispetto a $P$ e sostituisci il risultato nella seconda formula. In generale questo è possibile solo vicino a un punto.

::: proposition prop:hjac-generating (Funzioni generatrici e applicazioni canoniche)
1. Sia $S$ come nella @def:hjac-generating-function, sia $(q_0, P_0) \in D$ e siano $p_0$ e $Q_0$ dati dall'@eq:hjac-generating. Allora l'@eq:hjac-generating definisce un diffeomorfismo canonico $\Phi(q, p) = (Q, P)$ da un intorno di $(q_0, p_0)$ a un intorno di $(Q_0, P_0)$. Nelle variabili $(q, P)$,
$$ p\,dq + Q\,dP = dS . $$ {#eq:hjac-ds}
2. Se $q$ e i valori $p = \partial S/\partial q$ determinano $P$ in tutti i punti di $D$, allora $\Phi$ è un'applicazione canonica sull'intero insieme aperto $\{(q, \partial S/\partial q)\}$.
3. Viceversa, sia $\Phi(q, p) = (Q, P)$ canonica vicino a $(q_0, p_0)$ e sia la matrice $\partial P/\partial p$ invertibile in quel punto. Allora $\Phi$ ha una funzione generatrice $S(q, P)$ vicino a $(q_0, P_0)$. È unica a meno di una costante additiva su una palla.
:::

Lo dimostri nell'@exr:hjac-generating. Il passo principale è breve. L'@eq:hjac-ds ripete soltanto l'@eq:hjac-generating, e $d$ del suo primo membro è $0$, poiché $d(dS) = 0$. Quindi $\sum_i dp_i \wedge dq^i + \sum_i dQ^i \wedge dP_i = 0$, cioè $\sum_i dq^i \wedge dp_i = \sum_i dQ^i \wedge dP_i$.

::: example ex:hjac-first-maps (Tre funzioni)
- $S = \sum_i q^iP_i$ dà $p = P$ e $Q = q$, l'identità.
- $S = \sum_i h^i(q)P_i$, con un diffeomorfismo $h$, dà $Q = h(q)$ e $p_i = \sum_j P_j\,\partial h^j/\partial q^i$. Questa è l'estensione cotangente di $h$ (@def:cano-cotangent-lift). Quindi ogni cambiamento di posizioni ha una funzione generatrice.
- Per $n = 1$, $S = qP + \frac13P^3$ dà $p = P$ e $Q = q + P^2$. L'applicazione è $(q, p) \mapsto (q + p^2, p)$, un'applicazione di taglio come nell'@ex:cano-shears. È definita su tutto il piano. La @fig:hjac-generating mostra che cosa fa.
:::

::: figure fig:hjac-generating {fig=c8-hjac-generating width=0.95}
L'applicazione canonica generata da $S = qP + \frac13P^3$. (a) Una griglia di quadrati nel piano di $q$ e $p$. (b) La sua immagine. Ogni punto si sposta a destra di $p^2$. La cella colorata e la sua immagine hanno la stessa area $\frac14$.
:::

## Entra il tempo

Ora $S(q, P, t)$ dipenda anche dal tempo, con l'@eq:hjac-mixed per ogni $t$. Allora l'@eq:hjac-generating dà un'applicazione canonica $\Phi_t$ per ogni $t$.

::: proposition prop:hjac-time (La nuova funzione hamiltoniana)
La $S(q, P, t)$ generi $\Phi_t$ e sia $H(q, p, t)$ una funzione hamiltoniana. Allora $\Phi_t$ trasforma le soluzioni delle equazioni di Hamilton per $H$ nelle soluzioni di
$$ K = H + \frac{\partial S}{\partial t} , $$ {#eq:hjac-k}
dove il secondo membro è valutato in $(q, P, t)$ e poi espresso in $(Q, P, t)$.
:::

Lo dimostri nell'@exr:hjac-time.

Se $S$ non dipende da $t$, allora $K$ coincide con $H$ nelle nuove coordinate, come nella @prop:cano-fields.

## Quattro tipi

Le variabili $(q, P)$ sono una scelta. Possiamo anche prendere una tra $q$ e $p$ e una tra $Q$ e $P$ negli altri tre modi.

::: proposition prop:hjac-types (I quattro tipi)
Sia $\Phi(q, p) = (Q, P)$ canonica vicino a $(q_0, p_0)$. Se la matrice nella seconda colonna è invertibile in questo punto, allora lì vicino esiste una funzione nelle variabili indicate con le formule nell'ultima colonna.

| Funzione | Condizione | Formule |
| --- | --- | --- |
| $S_1(q, Q)$ | $\partial Q/\partial p$ | $p = \partial S_1/\partial q$, $\;P = -\partial S_1/\partial Q$ |
| $S_2(q, P)$ | $\partial P/\partial p$ | $p = \partial S_2/\partial q$, $\;Q = \partial S_2/\partial P$ |
| $S_3(p, Q)$ | $\partial Q/\partial q$ | $q = -\partial S_3/\partial p$, $\;P = -\partial S_3/\partial Q$ |
| $S_4(p, P)$ | $\partial P/\partial q$ | $q = -\partial S_4/\partial p$, $\;Q = \partial S_4/\partial P$ |
:::

::: proof
Prendi la prima riga. Il determinante della derivata dell'applicazione $(q, p) \mapsto (q, Q)$ è $\det(\partial Q/\partial p) \ne 0$. Quindi $(q, Q)$ sono coordinate vicino al punto (@thm:inverse-function). Poiché $\Phi$ è canonica, la forma $p\,dq - P\,dQ$ ha derivata $-\sum dq^i \wedge dp_i + \sum dQ^i \wedge dP_i = 0$. Su una palla nelle coordinate $(q, Q)$ questa forma è $dS_1$ per una funzione $S_1$, per il @thm:drc-poincare-lemma. Le altre righe si ottengono nello stesso modo dalle forme chiuse $p\,dq + Q\,dP$, $-q\,dp - P\,dQ$ e $-q\,dp + Q\,dP$. Differiscono da $p\,dq - P\,dQ$ per $d(QP)$, $-d(qp)$ e $d(QP - qp)$.
:::

- L'identità ha i tipi $S_2 = qP$ e $S_3 = -pQ$. Non esiste una funzione $S_1(q, Q)$, poiché $Q = q$ e la coppia $(q, Q)$ non dà coordinate.
- Se la derivata di $\Phi$ è vicina alla matrice identità, allora $\partial P/\partial p$ è vicina a $I$ ed è invertibile. Quindi vicino a ogni punto un'applicazione di questo tipo ha la funzione $S(q, P)$. Per questo motivo $S(q, P)$ è la nostra scelta standard.
- La rotazione $(q, p) \mapsto (p, -q)$ ha i tipi $S_1$ e $S_4$, ma non $S_2$ né $S_3$ (@exr:hjac-swap).

::: pitfall pit:hjac-types (Alcune applicazioni non hanno nessuno dei quattro tipi)
Su $\mathbb{R}^4$ lascia ferma la prima coppia $(q^1, p_1)$ e ruota la seconda: $Q^2 = p_2$, $P_2 = -q^2$. Ognuna delle quattro matrici ha una riga di zeri, quindi nessuna è invertibile. Una funzione mista esiste comunque, qui $q^1P_1 + q^2Q^2$ nelle variabili $(q^1, q^2, P_1, Q^2)$.
:::

Cerchiamo $S(q, P)$ tale che $H$ dipenda solo da $P$ dopo l'applicazione. Allora $P$ è costante e $Q$ cresce con rapidità costante.

::: check chk:hjac-opening
1. Quale applicazione genera $S = 2qP$ per $n = 1$?
2. Per $n = 1$, sia $S = \frac12P\,q^2$ con $q > 0$. Trova l'applicazione e verifica che è canonica.
3. Sia $S = \sum_i q^iP_i + \varepsilon G(q, P)$ con $\varepsilon$ piccolo. Trova $Q - q$ e $P - p$ al primo ordine in $\varepsilon$. Dove hai già visto queste formule?
:::
