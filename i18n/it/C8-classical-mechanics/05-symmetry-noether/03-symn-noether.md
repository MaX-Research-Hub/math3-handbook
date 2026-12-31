---
title: Il teorema di Noether
source: content/C8-classical-mechanics/05-symmetry-noether/03-symn-noether.md
source_hash: "a9e2be71"
translator: agent
reviewed_by: ""
---

Un gruppo a un parametro di simmetrie dà un integrale, e c'è una formula per calcolarlo [@noether1918; @arnold1989, §20]. Non serve una carta particolare.

## L'integrale di un campo vettoriale

Per un punto $(p, v)$ di $TQ$ e un vettore $w \in T_pQ$ scriviamo
$$ \Bigl\langle\frac{\partial L}{\partial v}(p, v), w\Bigr\rangle = \frac{d}{ds}\Big|_{s=0} L(p, v + sw) = \sum_i \frac{\partial L}{\partial v^i}(q, v)\,w^i . $$ {#eq:symn-fiber}
Il termine centrale non usa alcuna carta, quindi il secondo membro è lo stesso numero in ogni carta naturale. Il covettore $\partial L/\partial v$ ha come componenti i momenti coniugati $p_i$.

::: definition def:symn-noether-integral (Integrale di Noether)
Sia $X$ un campo vettoriale liscio su $Q$. Esso dà la funzione
$$ I_X(p, v) = \Bigl\langle\frac{\partial L}{\partial v}(p, v), X(p)\Bigr\rangle $$ {#eq:symn-noether-integral}
su $TQ$. Se il flusso $h_s$ di $X$ lascia invariata $L$, allora $I_X$ è l'integrale di Noether di $h_s$.
:::

::: lean def:symn-noether-integral
:::

::: theorem thm:symn-noether (Teorema di Noether)
Sia $(Q, L)$ un sistema lagrangiano e sia $h_s$ un gruppo a un parametro di simmetrie con generatore $X$. Allora
$$ I_X = \Bigl\langle\frac{\partial L}{\partial v}, \frac{d}{ds}\Big|_{s=0} h_s\Bigr\rangle $$
è costante lungo ogni moto. Lo stesso vale se $h_s$ è soltanto il flusso locale di un campo $X$ che lascia invariata $L$. Se $L$ non dipende da $t$ e la matrice $W$ è invertibile su $TQ$, allora $I_X$ è un primo integrale del campo $Z$ dei moti su $TQ$.
:::

::: lean thm:symn-noether
:::

Questo è il **teorema di Noether** per la meccanica. Diamo due dimostrazioni. La prima è un calcolo breve. La seconda mostra da dove nasce la costante.

::: proof
Piano: calcolare la derivata di $I_X$ lungo una curva qualsiasi e poi usare le equazioni.

Sia $q(t)$ una curva liscia in una carta e sia $\mathcal{E}_i = \frac{d}{dt}\frac{\partial L}{\partial v^i} - \frac{\partial L}{\partial q^i}$ lungo la curva. La regola del prodotto dà
$$ \frac{d}{dt}I_X(q, q') = \sum_i \mathcal{E}_iX^i + \Bigl( \sum_i X^i\frac{\partial L}{\partial q^i} + \sum_{i,j} \frac{\partial X^i}{\partial q^j}(q^j)'\frac{\partial L}{\partial v^i} \Bigr) . $$ {#eq:symn-identity}
Questo vale per ogni curva. Se $X$ lascia invariata $L$, la parentesi è $0$ per l'@eq:symn-infinitesimal. Se la curva è un moto, tutti i $\mathcal{E}_i$ sono $0$. Quindi $I_X$ ha derivata $0$ in ogni carta ed è costante lungo tutto il moto. L'ultima affermazione segue dalla @prop:lagm-second-order-field, poiché ogni punto di $TQ$ è l'inizio di un moto.
:::

La dimostrazione usa la condizione solo nei punti della curva sollevata. Non richiede che $h_s$ esista per ogni $s$. L'identità @eq:symn-identity dice qualcosa anche sulle curve che non sono moti, e Noether enunciò il suo teorema in questa forma.

## La dimostrazione con il principio di Hamilton

L'azione di una curva $\gamma \colon [a, b] \to Q$ è l'integrale di $L$ lungo il suo sollevamento. Il Capitolo 3 dimostra il principio di Hamilton: un moto è una curva la cui azione è stazionaria quando gli estremi sono fissati. Le applicazioni $h_s$ lasciano invariata l'azione, ma spostano gli estremi. Quindi non si può inserire $h_s \circ \gamma$ nel principio così com'è. La seconda dimostrazione accende e spegne la simmetria all'interno dell'intervallo.

::: proof
Sia $\gamma$ un moto su un intervallo, $t_0$ un istante interno e $[a, b]$ un intervallo piccolo attorno a $t_0$ la cui immagine sta in una carta. Sia $\eta$ una funzione liscia su $[a, b]$ che vale $0$ vicino a $a$ e vicino a $b$. Per $s$ piccolo definisci le curve
$$ \gamma_s(t) = h_{s\eta(t)}(\gamma(t)) . $$ {#eq:symn-cutoff}
Coincidono con $\gamma$ vicino agli estremi, quindi questa è una variazione ammessa. Poni $\delta q = \partial\gamma_s/\partial s$ in $s = 0$. Allora $\delta q = \eta X$ e
$$ \frac{d}{ds}\Big|_{s=0}\int_a^b L(\gamma_s, \gamma_s', t)\,dt = \int_a^b \sum_i\Bigl( \frac{\partial L}{\partial q^i}\delta q^i + \frac{\partial L}{\partial v^i}(\delta q^i)' \Bigr)dt = -\int_a^b \sum_i \mathcal{E}_i\,\delta q^i\,dt = 0 . $$ {#eq:symn-stationary}
L'integrazione per parti non ha termini di bordo, perché $\delta q$ vale $0$ vicino a $a$ e a $b$. Questa è la parte del principio di Hamilton che ci serve.

Ora calcola la stessa derivata usando la simmetria. Per la regola della catena in $t$, con $\sigma = s\eta(t)$,
$$ \gamma_s'(t) = d(h_\sigma)(\gamma'(t)) + s\eta'(t)\,X(\gamma_s(t)) . $$
Senza l'ultimo termine, $L$ sarebbe $L(Th_\sigma(\gamma, \gamma')) = L(\gamma, \gamma')$, che non dipende da $s$. L'ultimo termine modifica $L$ al primo ordine in $s$ di $s\eta'(t)\,I_X(\gamma, \gamma')$, per l'@eq:symn-fiber. Quindi l'@eq:symn-stationary dice
$$ \int_a^b \eta'(t)\,I_X(\gamma(t), \gamma'(t))\,dt = 0 , \qquad \text{quindi} \qquad \int_a^b \eta\,\frac{d}{dt}I_X(\gamma, \gamma')\,dt = 0 $$ {#eq:symn-eta}
per ogni $\eta$ di questo tipo. Se la derivata di $I_X$ non fosse $0$ in $t_0$, avrebbe un segno definito in un intorno di $t_0$. Una funzione $\eta \ge 0$ con $\eta(t_0) > 0$ che è $0$ fuori da questo intorno darebbe allora un integrale non nullo. Quindi la derivata è $0$ in $t_0$, e $t_0$ era un istante qualsiasi dell'interno dell'intervallo.
:::

La seconda dimostrazione spiega l'integrale. La simmetria sposta tutta la curva a costo zero. Il costo di una variazione di $s$ nel tempo è $\eta' I_X$, e su un moto questo costo deve annullarsi per ogni $\eta$. Quindi $I_X$ non può variare.

## Un campo elicoidale

Un filo è avvolto attorno all'asse $z$ come un'elica che sale di $2\pi\beta$ a ogni giro. Il suo campo di forza non cambia sotto le applicazioni elicoidali
$$ h_s(\mathbf{x}) = R_s\mathbf{x} + \beta s\,\mathbf{e}_3 , \qquad X(\mathbf{x}) = \mathbf{e}_3 \times \mathbf{x} + \beta\mathbf{e}_3 , $$ {#eq:symn-screw}
dove $R_s$ è la rotazione attorno all'asse $z$ dell'angolo $s$. Cambia sotto le rotazioni, e sotto le traslazioni.

::: example ex:symn-screw (L'integrale di un campo elicoidale)
Sia $L = \frac12m\lvert\mathbf{v}\rvert^2 - U(\mathbf{x})$ con $U \circ h_s = U$. Le applicazioni $h_s$ sono isometrie, quindi sono simmetrie per la @prop:symn-natural. L'integrale di Noether è
$$ I = m\mathbf{x}' \cdot (\mathbf{e}_3 \times \mathbf{x}) + \beta mz' = M_z + \beta p_z , $$ {#eq:symn-screw-integral}
poiché $\mathbf{x}' \cdot (\mathbf{e}_3 \times \mathbf{x}) = \mathbf{e}_3 \cdot (\mathbf{x} \times \mathbf{x}')$. In generale sia $M_z$ sia $p_z$ cambiano. Ciò che il punto perde in $M_z$ lo guadagna in $\beta p_z$.
:::

La @fig:symn-noether mostra un punto vincolato a un cilindro di raggio $1$ in un campo di questo tipo. Le coordinate sono l'angolo $\varphi$ e l'altezza $z$. Con $m = 1$, $\beta = \frac12$ e $U = \cos(\varphi - 2z)$ si ha $L = \frac12(\varphi'^2 + z'^2) - U$. Le orbite del gruppo sono le rette di pendenza $\frac12$, che sul cilindro sono eliche, e $I = \varphi' + \frac12z'$.

::: figure fig:symn-noether {fig=c8-symn-noether width=0.95}
(a) Il cilindro, aperto. Le linee grigie sono orbite delle applicazioni elicoidali, e $U$ è costante su ognuna. La curva è il moto da $\varphi = 0$, $z = 0.2$ con $\varphi' = 1$, $z' = 0.8$. (b) Lungo questo moto $\varphi'$ e $\frac12z'$ cambiano, e la loro somma mantiene il valore $1.4$.
:::

## Punti e gruppi di applicazioni

::: example ex:symn-shift-rotation (Traslazioni e rotazioni di $N$ punti)
Sia $L = \frac12\sum_i m_i\lvert\mathbf{v}_i\rvert^2 - U(\mathbf{x}_1, \dots, \mathbf{x}_N)$. Se $U$ non cambia quando tutti i punti si traslano di $s\mathbf{b}$, il generatore è $X = (\mathbf{b}, \dots, \mathbf{b})$ e
$$ I_X = \sum_i m_i\mathbf{v}_i \cdot \mathbf{b} = \mathbf{P} \cdot \mathbf{b} . $$
Se $U$ non cambia quando tutti i punti ruotano attorno al versore $\mathbf{n}$, allora $X = (\mathbf{n} \times \mathbf{x}_i)_i$ e
$$ I_X = \sum_i m_i\mathbf{v}_i \cdot (\mathbf{n} \times \mathbf{x}_i) = \mathbf{n} \cdot \sum_i \mathbf{x}_i \times m_i\mathbf{v}_i = \mathbf{M} \cdot \mathbf{n} . $$
Qui $\mathbf{P}$ è la [[linear-momentum|quantità di moto]] totale (@def:nwtn-linear-momentum) e $\mathbf{M}$ il [[angular-momentum|momento angolare]] totale.
:::

La prima riga è di nuovo la parte 2 della @prop:nwtn-momentum. La simmetria può valere anche in una sola direzione. Nel campo di gravità, $U = \sum_i m_igz_i$, gli integrali sono $P_x$, $P_y$ e $M_z$.

Per il moto libero su una varietà riemanniana, $L = \frac12\lvert v\rvert_g^2$, ogni campo di Killing $X$ dà l'integrale $\langle X, v\rangle_g$. Su una superficie di rotazione con distanza $r$ dall'asse, questo è $r^2\varphi'$. È il prodotto di $r$ per la componente della velocità trasversale ai meridiani.

::: pitfall pit:symn-family (Una simmetria sola non dà un integrale)
Il potenziale $U = x^4 + y^4$ è simmetrico rispetto a un quarto di giro. Il momento angolare non è costante, poiché la forza non è centrale. Il teorema richiede applicazioni $h_s$ per ogni $s$ piccolo, e un gruppo finito di simmetrie non ha generatore.
:::

::: check chk:symn-noether
1. Sia $L = \frac12(x'^2 + y'^2) - U(x - y)$. Trova un gruppo a un parametro di simmetrie e il suo integrale.
2. Un punto si muove nel campo di gravità su un cono liscio con asse verticale. Quale integrale deriva dalla simmetria?
3. Nella seconda dimostrazione, prendi $\eta = 1$ su tutto $[a, b]$ e una curva con estremi mobili. Che cosa dice allora il calcolo?
:::
