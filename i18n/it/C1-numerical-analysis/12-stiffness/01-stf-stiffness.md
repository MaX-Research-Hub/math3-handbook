---
title: Che cos'è la rigidità
source: content/C1-numerical-analysis/12-stiffness/01-stf-stiffness.md
source_hash: "830d820e"
translator: agent
reviewed_by: ""
---

Il Capitolo 10 si è concluso con un avvertimento. Nell'equazione @eq:osm-stiff-example, $y' = -50 (y - \cos t)$, il metodo di Eulero esplicito con un passo un po' superiore a $2/50$ produce oscillazioni che crescono senza limite, mentre il metodo di Eulero implicito con un passo molto più grande segue la soluzione (@fig:osm-implicit). Questa sezione spiega l'avvertimento e mostra che si tratta della situazione normale per una vasta classe di problemi.

## Una spinta verso una soluzione lenta

Siano $y$ e $\tilde{y}$ due soluzioni dell'@eq:osm-stiff-example. La loro differenza $e = \tilde{y} - y$ soddisfa $e' = -50 e$, quindi $e(t) = e(0) e^{-50 t}$: ogni soluzione viene attirata verso un'unica soluzione lenta, vicina a $\cos t$, nel giro di un tempo di circa $0.1$. I valori del metodo di Eulero esplicito soddisfano una ricorrenza analoga. Ponendo $e_n = \tilde{y}_n - y_n$ per due esecuzioni del metodo,
$$ e_{n + 1} = e_n + h \, (-50 e_n) = (1 - 50 h) \, e_n . $$ {#eq:stf-euler-factor}
Il fattore $1 - 50 h$ ha modulo al più 1 solo quando $h \le 2/50 = 0.04$. Con un passo più grande ogni errore, quello iniziale, quello di arrotondamento o quello locale di un passo, viene moltiplicato a ogni passo per un numero minore di $-1$ e cresce. Il metodo di Eulero implicito ha il fattore $1/(1 + 50 h)$, che sta in $(0, 1)$ per ogni $h > 0$. Entrambi i metodi hanno ordine 1 e per $h < 0.04$ i loro errori sono di grandezza simile. La differenza sta nella stabilità, non nell'accuratezza.

Lo stesso accade per un sistema $y' = f(t, y)$. Due soluzioni vicine differiscono di $e$ con
$$ e' = f(t, y + e) - f(t, y) \approx J(t) \, e , \qquad J(t) = \frac{\partial f}{\partial y} (t, y(t)) , $$ {#eq:stf-linearized}
dove $J$ è la [[jacobian-matrix|matrice jacobiana]] di $f$. Se $J$ ha autovalori con parte reale negativa grande, le soluzioni vicine a $y$ vi si avvicinano rapidamente e un metodo esplicito deve seguire questo avvicinamento rapido con passi piccoli, anche molto dopo che è terminato.

## Il problema di Robertson

H. H. Robertson propose un modello di tre specie chimiche $A$, $B$ e $C$ con le reazioni $A \to B$ alla velocità $0.04$, $B + B \to C + B$ alla velocità $3 \cdot 10^{7}$ e $B + C \to A + C$ alla velocità $10^{4}$ [@robertson1966]. Le concentrazioni soddisfano
$$ \begin{aligned} y_1' &= -0.04 \, y_1 + 10^{4} y_2 y_3 , \\ y_2' &= 0.04 \, y_1 - 10^{4} y_2 y_3 - 3 \cdot 10^{7} y_2^{2} , \\ y_3' &= 3 \cdot 10^{7} y_2^{2} , \end{aligned} \qquad y(0) = (1, 0, 0) . $$ {#eq:stf-robertson}
La somma dei tre secondi membri è 0, quindi $y_1 + y_2 + y_3 = 1$ per ogni $t$. Il programma scrive il secondo membro così com'è.

```go file=examples/C1/stiff/stiff.go region=robertson
return []float64{
    -0.04*y[0] + 1e4*y[1]*y[2],
    0.04*y[0] - 1e4*y[1]*y[2] - 3e7*y[1]*y[1],
    3e7 * y[1] * y[1],
}
```

Le costanti di velocità coprono nove ordini di grandezza. La specie $B$ viene prodotta lentamente e distrutta rapidamente, quindi $y_2$ sale fino a un valore piccolo, $3.65 \cdot 10^{-5}$, che raggiunge entro $t = 10^{-2}$ e mantiene fino a $t = 0.1$. Poi la reazione lenta trasforma $A$ in $C$ e $y_1$ decade in un tempo dell'ordine di $10^{5}$. La @fig:stf-robertson (a) mostra le tre curve su un asse dei tempi logaritmico. A $t = 40$ gli autovalori della jacobiana sono $-3393$, $-0.0214$ e $0$; lo zero deriva dalla somma conservata. La soluzione varia sulla scala temporale $1/0.0214 \approx 47$, ma l'autovalore $-3393$ limita un metodo esplicito a passi di circa $3.3/3393 \approx 10^{-3}$, come mostra la @sec:stf-regions. Il riquadro (b) mostra l'effetto: su $[0, 40]$ la coppia di Dormand-Prince con tolleranza $10^{-6}$ richiede circa $36{,}100$ passi, tutti vicini a questo limite, mentre il metodo di Radau IIA della @sec:stf-implicit-rk ne richiede 23.

::: figure fig:stf-robertson {fig=c1-stf-robertson width=0.95}
Il problema di Robertson @eq:stf-robertson. (a) Le concentrazioni $y_1$, $10^{4} y_2$ e $y_3$ per $10^{-5} \le t \le 10^{5}$, asse dei tempi logaritmico. (b) I passi accettati su $[0, 40]$ con tolleranza relativa $10^{-6}$: 23 passi di Radau IIA (punti) e circa $36{,}100$ passi di Dormand-Prince, il cui passo resta tra $10^{-3}$ e $2 \cdot 10^{-3}$.
:::

## Il passo è determinato dalla stabilità

Sulla parte liscia di un problema rigido il controllo del passo della @sec:osm-step-control si comporta in modo tipico. La stima dell'errore locale è piccola, quindi il controllo aumenta $h$. Poi $h \lambda$ esce dall'insieme di stabilità per l'autovalore $\lambda$ più rapido, gli errori nella componente rapida cominciano a crescere, la stima diventa grande e il controllo riduce di nuovo $h$. Il passo oscilla vicino al limite di stabilità, come nella @fig:stf-robertson (b), e molti passi vengono rifiutati. Il codice produce comunque una risposta corretta, poiché il controllo mantiene l'errore piccolo. Solo il costo è sbagliato: nella @fig:stf-opening cresce linearmente in $\lambda$, mentre l'accuratezza richiesta dall'utente richiede un numero fisso di passi.

## Definizioni operative

Non esiste un'unica definizione esatta di rigidità. Il nome deriva da C. F. Curtiss e J. O. Hirschfelder [@curtiss1952], che scoprirono che i metodi impliciti risolvevano certi problemi di cinetica chimica a un costo molto inferiore rispetto a quelli espliciti. Si usano queste definizioni operative.

1. Un problema è **rigido** su un intervallo se i metodi espliciti richiedono passi molto più piccoli di quelli che servono per l'accuratezza della soluzione, perché passi più grandi sono instabili [@hairer1996, Sezione IV.1].
2. Un sistema lineare $y' = J y + g(t)$ con autovalori $\lambda_i$ di parte reale negativa è rigido quando il rapporto di rigidità $\max_i \lvert \operatorname{Re} \lambda_i \rvert / \min_i \lvert \operatorname{Re} \lambda_i \rvert$ è grande.
3. Un problema è rigido quando $(t_1 - t_0) \max_i \lvert \operatorname{Re} \lambda_i \rvert$ è grande, con gli autovalori della jacobiana lungo la soluzione.

La prima definizione è quella utile, ma descrive un sintomo. La seconda non funziona per un'equazione scalare come l'@eq:stf-opening, che ha un solo autovalore $-\lambda$ e rapporto 1, eppure è rigida su $[0, 10]$ per $\lambda = 10^{4}$. La terza è più vicina, ma gli autovalori di $J(t)$ non decidono da soli la stabilità quando $J$ varia con $t$ o è lontano dalla normalità. La rigidità dipende anche dall'intervallo e dall'accuratezza che richiediamo. Su $[0, 10^{-3}]$, il problema @eq:stf-opening con $\lambda = 10^{4}$ non è rigido, poiché la sua soluzione varia rapidamente lì se $y(0) \ne 1$, e i passi piccoli servono per l'accuratezza. In pratica chiamiamo rigido un problema che un metodo implicito risolve con molto meno lavoro.

::: check chk:stf-stiffness
1. Per quali passi $h$ il metodo di Eulero esplicito è stabile su $y' = -1000 \, (y - \sin t)$? E quello implicito?
2. Verifica che i tre secondi membri dell'@eq:stf-robertson abbiano somma 0.
3. La matrice jacobiana di un problema ha autovalori $-1$ e $-10^{6}$ su $[0, 100]$. Quale passo richiede un metodo esplicito con intervallo di stabilità $[-2.8, 0]$ e quanti sono i passi?
:::
