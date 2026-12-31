---
title: I campi vettoriali e il teorema di Poincaré-Hopf
source: content/G3-curves-and-surfaces/10-global-gauss-bonnet/06-ggb-poincare-hopf.md
source_hash: "8ed9b695"
translator: agent
reviewed_by: ""
---

In ogni momento il vento sulla Terra ha una direzione e una velocità in ogni luogo. Esiste sempre un luogo senza vento? La risposta è sì, e il motivo è il numero $\chi(S^2) = 2$. Su un pianeta a forma di toro il vento potrebbe soffiare in tutti i luoghi insieme. Lo strumento è l'indice di uno zero di un campo vettoriale, un numero intero che conta quante volte il campo ruota attorno allo zero, e il teorema dice che la somma di questi numeri è $\chi(S)$.

## Gli zeri nel piano

Guardiamo prima quattro campi nel piano, disegnati nella @fig:ggb-indices. Gira una volta attorno all'origine in senso antiorario sulla circonferenza $(r\cos t, r\sin t)$, e osserva la direzione del campo.

1. Il campo $(x, y)$ punta lontano dall'origine. Sulla circonferenza è $r(\cos t, \sin t)$, e ruota una volta in senso antiorario.
2. Il campo $(-y, x)$ gira attorno all'origine. Sulla circonferenza è $r(-\sin t, \cos t) = r(\cos(t + \frac{\pi}{2}), \sin(t + \frac{\pi}{2}))$, e anche questo ruota una volta in senso antiorario.
3. Il campo $(x, -y)$ è un sella. Sulla circonferenza è $r(\cos t, -\sin t) = r(\cos(-t), \sin(-t))$, e ruota una volta in senso orario.
4. Il campo $(x^2 - y^2, \ 2xy)$ è il quadrato $z^2$ di $z = x + iy$. Sulla circonferenza è $r^2(\cos 2t, \sin 2t)$, e ruota due volte in senso antiorario.

Il numero di giri è il [[winding-number|numero di avvolgimento]] della curva chiusa percorsa dal campo attorno a $\mathbf{0}$ (@def:winding-number). Per la curva $(\cos nt, \sin nt)$ con $0 \le t \le 2\pi$, l'@eq:li-winding dà $\frac{1}{2\pi}\int_0^{2\pi} n\,dt = n$. Quindi i quattro zeri hanno indici $1$, $1$, $-1$ e $2$.

::: figure fig:ggb-indices {fig=g3-ggb-indices width=1.0}
Quattro campi vettoriali nel piano con uno zero nell'origine: $(x, y)$, $(-y, x)$, $(x, -y)$ e $(x^2 - y^2, 2xy)$. Sulla circonferenza tratteggiata alcune frecce del campo sono più scure. Quando il punto fa un giro completo sulla circonferenza in senso antiorario, il campo ruota $1$, $1$, $-1$ e $2$ volte. Questi sono gli indici degli zeri.
:::

## L'indice su una superficie

Un [[vector-field|campo vettoriale]] sulla superficie orientata $S$ è un'applicazione liscia $\mathbf{w}$ da $S$ a $\mathbb{R}^3$ con $\mathbf{w}(\mathbf{p}) \in T_{\mathbf{p}}S$ per ogni $\mathbf{p}$. Liscia significa che $\mathbf{w} \circ \mathbf{x}$ è liscia per ogni carta $\mathbf{x}$. Uno zero $\mathbf{p}$ di $\mathbf{w}$ è isolato se qualche intorno di $\mathbf{p}$ non contiene altri zeri.

Su una superficie non esiste una direzione fissa rispetto a cui contare le rotazioni, quindi usiamo il riferimento $\mathbf{e}_1$, $\mathbf{e}_2$ di una carta positiva (@eq:lgb-frame). Sia $\mathbf{x} \colon U \to S$ una carta positiva. Il campo dà l'applicazione liscia
$$ \mathbf{c}(u, v) = \big( \mathbf{w} \cdot \mathbf{e}_1, \ \mathbf{w} \cdot \mathbf{e}_2 \big) \quad \text{in } \mathbf{x}(u, v) , $$ {#eq:ggb-components}
da $U$ a $\mathbb{R}^2$, che è $\mathbf{0}$ esattamente negli zeri di $\mathbf{w}$.

::: definition def:ggb-index (Indice di uno zero)
Sia $\mathbf{p}$ uno zero isolato di un campo vettoriale $\mathbf{w}$ su una superficie orientata, e sia $\mathbf{x} \colon U \to S$ una carta positiva con $\mathbf{x}(\mathbf{q}) = \mathbf{p}$. Sia $r > 0$ così piccolo che il disco chiuso di raggio $r$ attorno a $\mathbf{q}$ sia contenuto in $U$ e non contenga altri zeri. Sia $\boldsymbol{\beta}_r(t) = \mathbf{q} + r(\cos t, \sin t)$ per $0 \le t \le 2\pi$. L'**indice** di $\mathbf{w}$ in $\mathbf{p}$ è il numero di avvolgimento
$$ I_{\mathbf{p}}(\mathbf{w}) = w(\mathbf{c} \circ \boldsymbol{\beta}_r, \mathbf{0}) . $$ {#eq:ggb-index}
:::

È un intero per il @thm:winding-integer. Conta le rotazioni di $\mathbf{w}$ rispetto al riferimento quando facciamo un giro attorno a $\mathbf{p}$ in senso antiorario. In un punto $\mathbf{p}$ con $\mathbf{w}(\mathbf{p}) \ne \mathbf{0}$ lo stesso numero è $0$, poiché per $r$ piccolo la curva $\mathbf{c} \circ \boldsymbol{\beta}_r$ resta vicina a $\mathbf{c}(\mathbf{q}) \ne \mathbf{0}$, in un semipiano aperto senza $\mathbf{0}$ (@prop:li-winding-rules).

Scriviamo $\mathbf{c} = (c_1, c_2)$. Dove $\mathbf{c} \ne \mathbf{0}$ poniamo
$$ P = \frac{c_1 \, \partial_u c_2 - c_2 \, \partial_u c_1}{c_1^2 + c_2^2} , \qquad Q = \frac{c_1 \, \partial_v c_2 - c_2 \, \partial_v c_1}{c_1^2 + c_2^2} . $$
Per la regola della catena, l'integrale curvilineo di $P\,du + Q\,dv$ lungo una curva chiusa $\boldsymbol{\beta}$ in $U$ è l'integrale curvilineo della forma nell'@eq:li-winding lungo $\mathbf{c} \circ \boldsymbol{\beta}$, quindi vale $2\pi\,w(\mathbf{c} \circ \boldsymbol{\beta}, \mathbf{0})$. Vicino a ogni punto con $\mathbf{c} \ne \mathbf{0}$ l'applicazione $\mathbf{c}/\lVert \mathbf{c} \rVert$ ha una funzione angolo liscia $\psi$, e $P = \psi_u$, $Q = \psi_v$. Quindi $Q_u - P_v = \psi_{vu} - \psi_{uv} = 0$.

::: lemma lem:ggb-index-region (Zeri dentro una regione semplice)
Sia $\mathbf{x} \colon U \to S$ una carta positiva, e sia $R = \mathbf{x}(D)$ una regione semplice in questa carta, con bordo orientato positivamente $\boldsymbol{\alpha} = \mathbf{x} \circ \boldsymbol{\beta}$. Sia $\mathbf{w}$ un campo vettoriale senza zeri su $\boldsymbol{\alpha}$ e con un numero finito di zeri $\mathbf{p}_1, \dots, \mathbf{p}_k$ in $R$, con $\mathbf{p}_j = \mathbf{x}(\mathbf{q}_j)$. Sia $\mathbf{u} = \mathbf{w}/\lVert \mathbf{w} \rVert$ lungo $\boldsymbol{\alpha}$, con la lunghezza d'arco $s$. Allora:

1. $w(\mathbf{c} \circ \boldsymbol{\beta}, \mathbf{0}) = \sum_{j=1}^{k} w(\mathbf{c} \circ \boldsymbol{\beta}_j, \mathbf{0})$, dove $\boldsymbol{\beta}_j$ è una circonferenza attorno a $\mathbf{q}_j$, percorsa in senso antiorario, il cui disco chiuso sta dentro $\boldsymbol{\beta}$ e non contiene altri zeri;
2. $2\pi\,w(\mathbf{c} \circ \boldsymbol{\beta}, \mathbf{0}) = \displaystyle\oint_{\boldsymbol{\alpha}} \Big[ \frac{D\mathbf{u}}{ds} \Big] ds + \iint_R K\,dA$.
:::

::: proof
1. Rimpiccioliamo le circonferenze finché i loro dischi chiusi sono disgiunti. Sia $D'$ l'insieme $D$ senza l'interno delle circonferenze. Le funzioni $P$ e $Q$ sono di classe $C^1$ su un insieme aperto che contiene $D'$, cioè $U$ senza gli zeri. Il teorema di Green (@thm:green-general) dà
$$ \oint_{\boldsymbol{\beta}} P\,du + Q\,dv - \sum_{j=1}^{k} \oint_{\boldsymbol{\beta}_j} P\,du + Q\,dv = \iint_{D'} (Q_u - P_v)\,du\,dv = 0 , $$
poiché le circonferenze sono percorse in senso orario in $\partial D'$. Dividiamo per $2\pi$. Per le circonferenze scelte per prime, che possono essere più grandi, applichiamo lo stesso ragionamento alla regione tra la circonferenza più grande e quella più piccola. Ogni circonferenza dà lo stesso numero di avvolgimento.
2. Sia $\psi$ un angolo di $\mathbf{u}$ rispetto a $\mathbf{e}_1$ lungo tutta la curva chiusa $\boldsymbol{\alpha}$. È continuo anche nei vertici, poiché $\mathbf{u}$ è un campo su $S$, non la tangente della curva. La sua variazione totale è $2\pi\,w(\mathbf{c} \circ \boldsymbol{\beta}, \mathbf{0})$. Per l'@eq:lgb-frame-derivative, su ogni lato $[D\mathbf{u}/ds] = \psi' + a\,u' + b\,v'$. Sommiamo gli integrali sui lati. I termini $\psi'$ danno $2\pi\,w(\mathbf{c} \circ \boldsymbol{\beta}, \mathbf{0})$. Le funzioni $a$ e $b$ sono lisce su $U$, che contiene $D$, quindi il teorema di Green e l'@eq:lgb-frame-curvature danno
$$ \oint_{\boldsymbol{\beta}} a\,du + b\,dv = \iint_D (b_u - a_v)\,du\,dv = -\iint_R K\,dA , $$
come nella dimostrazione del @thm:lgb-gauss-bonnet. Quindi $\oint [D\mathbf{u}/ds]\,ds = 2\pi\,w(\mathbf{c} \circ \boldsymbol{\beta}, \mathbf{0}) - \iint_R K\,dA$.
:::

::: proposition prop:ggb-index-independent (L'indice è ben definito)
L'indice $I_{\mathbf{p}}(\mathbf{w})$ non dipende dal raggio $r$ né dalla carta positiva $\mathbf{x}$.
:::

::: proof
Il raggio: la parte 1 del @lem:ggb-index-region, con $D$ il disco di raggio maggiore e $k = 1$, dice che le due circonferenze danno lo stesso numero di avvolgimento.

La carta: siano $\mathbf{x}$ e $\mathbf{y}$ carte positive con $\mathbf{x}(\mathbf{q}) = \mathbf{y}(\mathbf{q}') = \mathbf{p}$. Scegliamo $r$ così piccolo che $R = \mathbf{y}(\bar{B})$, dove $\bar{B}$ è il disco chiuso di raggio $r$ attorno a $\mathbf{q}'$, sia contenuta nell'immagine di $\mathbf{x}$ e non contenga zeri diversi da $\mathbf{p}$. L'applicazione $\mathbf{x}^{-1} \circ \mathbf{y}$ è un diffeomorfismo. Manda la circonferenza su una curva chiusa semplice $\boldsymbol{\beta}$, e manda il disco aperto su un insieme aperto connesso il cui bordo è $\boldsymbol{\beta}$, che è l'interno di $\boldsymbol{\beta}$ (@thm:jordan-curve). Quindi $R$ è una regione semplice in tutte e due le carte. Il suo bordo orientato positivamente $\boldsymbol{\alpha}$ è lo stesso per tutte e due le carte, poiché è la curva con $\mathbf{N} \times \boldsymbol{\alpha}'$ orientato verso l'interno di $R$ (@sec:ggb-triangulations). Per la carta $\mathbf{x}$, la parte 1 del @lem:ggb-index-region dice che il numero di avvolgimento lungo $\boldsymbol{\beta}$ è l'indice calcolato in $\mathbf{x}$, e la parte 2 dice che $2\pi$ volte è
$$ \oint_{\boldsymbol{\alpha}} \Big[ \frac{D\mathbf{u}}{ds} \Big] ds + \iint_R K\,dA . $$
Per la carta $\mathbf{y}$ e la circonferenza, la parte 2 dà $2\pi$ volte l'indice calcolato in $\mathbf{y}$ come la stessa espressione. In questa espressione la carta non compare. Quindi i due indici coincidono.
:::

## Il teorema

La somma degli indici di un campo non dipende dal campo. Questo è il **teorema di Poincaré-Hopf**.

::: theorem thm:ggb-poincare-hopf (Teorema di Poincaré-Hopf)
Sia $S$ una superficie compatta orientata, e sia $\mathbf{w}$ un campo vettoriale su $S$ con gli zeri isolati. Allora $\mathbf{w}$ ha un numero finito di zeri $\mathbf{p}_1, \dots, \mathbf{p}_k$, e
$$ \sum_{j=1}^{k} I_{\mathbf{p}_j}(\mathbf{w}) = \chi(S) . $$ {#eq:ggb-poincare-hopf}
:::

::: proof
Se ci fossero infiniti zeri, avrebbero un punto di accumulazione nell'insieme compatto $S$. Questo punto è uno zero, poiché $\mathbf{w}$ è continuo, e non è isolato. Quindi gli zeri sono in numero finito.

Per il @thm:ggb-triangulations-exist esiste una triangolazione $T_1, \dots, T_F$ di $S$ in cui ogni zero è contenuto nell'interno di un triangolo, non su uno spigolo. Ogni triangolo è una regione semplice in una carta positiva, e $\mathbf{w}$ non ha zeri sul suo bordo. Per il @lem:ggb-index-region e la @prop:ggb-index-independent,
$$ 2\pi \sum_{\mathbf{p}_j \in T_i} I_{\mathbf{p}_j}(\mathbf{w}) = \oint_{\partial T_i} \Big[ \frac{D\mathbf{u}}{ds} \Big] ds + \iint_{T_i} K\,dA $$
per ogni $i$, con $\mathbf{u} = \mathbf{w}/\lVert \mathbf{w} \rVert$. Sommiamo queste $F$ uguaglianze. Ogni zero appartiene a esattamente un triangolo, quindi la somma dei primi membri è $2\pi$ volte la somma di tutti gli indici. Ogni spigolo appartiene a due triangoli, che lo percorrono in versi opposti. Se $\tilde{\boldsymbol{\alpha}}(s) = \boldsymbol{\alpha}(\ell - s)$ e $\tilde{\mathbf{u}}(s) = \mathbf{u}(\ell - s)$, allora $\tilde{\mathbf{u}}' = -\mathbf{u}'$ e l'@eq:lgb-algebraic dà $[D\tilde{\mathbf{u}}/ds] = -[D\mathbf{u}/ds]$. Quindi gli integrali curvilinei si cancellano a coppie. La somma degli integrali di $K$ è $\iint_S K\,dA$, che vale $2\pi\chi(S)$ per il @thm:ggb-gauss-bonnet.
:::

Per il piano il riferimento è costante, $K = 0$, e la parte 1 del @lem:ggb-index-region è la regola nota: il numero di avvolgimento lungo una curva grande è la somma degli indici all'interno.

Il prossimo teorema si chiama **teorema della palla pelosa**: non puoi pettinare i capelli di una palla in modo liscio senza un ciuffo, cioè un punto in cui i capelli stanno dritti.

::: theorem thm:ggb-hairy-ball (Teorema della palla pelosa)
Sia $S$ una superficie compatta orientata con $\chi(S) \ne 0$, per esempio una superficie diffeomorfa alla sfera. Allora ogni campo vettoriale su $S$ ha uno zero.
:::

::: proof
Se $\mathbf{w}$ non avesse zeri, i suoi zeri sarebbero isolati, poiché non ce ne sono, e l'@eq:ggb-poincare-hopf direbbe $0 = \chi(S)$: contraddizione.
:::

Su una superficie compatta di genere $g \ge 2$ vale $\chi(S) < 0$. Anche qui ogni campo ha zeri, e se sono isolati almeno uno ha indice negativo.

## Esempi

::: example ex:ggb-sphere-field (Un campo sulla sfera con uno zero)
Sia $\mathbf{x}(u, v) = (2u, \ 2v, \ 1 - u^2 - v^2)/(1 + u^2 + v^2)$ la carta stereografica della sfera unitaria dal polo sud, con $\mathbf{x}(0, 0) = \mathbf{n} = (0, 0, 1)$, e sia $\mathbf{y}(s, t) = (2s, \ 2t, \ s^2 + t^2 - 1)/(1 + s^2 + t^2)$ la carta dal polo nord $\mathbf{n}$. Allora $\mathbf{y}(s, t) = \mathbf{x}(u, v)$ quando $(u, v) = (s, t)/(s^2 + t^2)$. Sia $\mathbf{w} = \mathbf{y}_s$ su $S^2 \setminus \{\mathbf{n}\}$ e $\mathbf{w}(\mathbf{n}) = \mathbf{0}$. Questo campo non ha zeri diversi da $\mathbf{n}$, e la @fig:ggb-sphere-field lo mostra.

Per la regola della catena $\mathbf{y}_s = \mathbf{x}_u \, \partial_s u + \mathbf{x}_v \, \partial_s v$, e con $\rho^2 = s^2 + t^2$ otteniamo $\partial_s u = (t^2 - s^2)/\rho^4$ e $\partial_s v = -2st/\rho^4$. Nelle variabili $u$, $v$, con $s = u/(u^2 + v^2)$ e $t = v/(u^2 + v^2)$, queste sono $v^2 - u^2$ e $-2uv$. Quindi nella carta $\mathbf{x}$,
$$ \mathbf{w} = (v^2 - u^2)\,\mathbf{x}_u - 2uv\,\mathbf{x}_v , $$
che è liscia vicino a $(0, 0)$, anche in $\mathbf{n}$. La carta $\mathbf{x}$ è positiva rispetto alla normale esterna ed è isoterma, con $\lVert \mathbf{x}_u \rVert = \lVert \mathbf{x}_v \rVert = \lambda = 2/(1 + u^2 + v^2)$ e $\mathbf{x}_u \cdot \mathbf{x}_v = 0$ (@prop:lgb-hemisphere). Quindi $\mathbf{e}_1 = \mathbf{x}_u/\lambda$, $\mathbf{e}_2 = \mathbf{x}_v/\lambda$, e
$$ \mathbf{c} = -\lambda\,(u^2 - v^2, \ 2uv) . $$
Sulla circonferenza $(r\cos\tau, r\sin\tau)$ questa è $-\lambda r^2(\cos 2\tau, \sin 2\tau) = \lambda r^2(\cos(2\tau + \pi), \sin(2\tau + \pi))$, che ruota due volte. Quindi $I_{\mathbf{n}}(\mathbf{w}) = 2 = \chi(S^2)$, come dice il @thm:ggb-poincare-hopf.
:::

::: figure fig:ggb-sphere-field {fig=g3-ggb-sphere-field width=0.9}
Il campo $\mathbf{w}$ dell'@ex:ggb-sphere-field sulla sfera unitaria. Le sue linee di flusso sono circonferenze per il polo nord $\mathbf{n}$, tutte tangenti alla stessa direzione in quel punto. L'unico zero è in $\mathbf{n}$, con indice $2$. A sinistra: la sfera vista di lato. A destra: il campo vicino a $\mathbf{n}$ nella carta $\mathbf{x}$, dove è $-(u^2 - v^2, 2uv)$ per un fattore positivo.
:::

::: example ex:ggb-torus-field (Campi senza zeri sul toro)
sul toro di rotazione $\mathbf{x}(u, v) = ((a + r\cos v)\cos u, \ (a + r\cos v)\sin u, \ r\sin v)$ il campo $\mathbf{w} = \mathbf{x}_u$ è tangente ai paralleli, e $\lVert \mathbf{x}_u \rVert = a + r\cos v > 0$. Quindi non ha zeri, come mostra la @fig:ggb-torus-field. Il campo $\mathbf{x}_v$ lungo i meridiani, con $\lVert \mathbf{x}_v \rVert = r$, non ne ha nemmeno. Questo concorda con $\chi = 0$: la somma su nessun zero è $0$.
:::

::: figure fig:ggb-torus-field {fig=g3-ggb-torus-field width=0.9}
Due campi sul toro di rotazione senza zeri: il campo $\mathbf{x}_u$ lungo i paralleli (a sinistra) e il campo $\mathbf{x}_v$ lungo i meridiani (a destra).
:::

::: example ex:ggb-height-gradient (Il gradiente dell'altezza sulla sfera)
Sulla sfera unitaria sia $\mathbf{w}$ la parte di $\mathbf{e}_3 = (0, 0, 1)$ tangente a $S^2$, cioè $\mathbf{w}(\mathbf{p}) = \mathbf{e}_3 - p_3\,\mathbf{p}$. Punta verso l'alto lungo la sfera, verso il polo nord, e i suoi zeri sono i due poli. Nella carta $\mathbf{x}$ dell'@ex:ggb-sphere-field, l'altezza è $z = (1 - u^2 - v^2)/(1 + u^2 + v^2)$, e $\mathbf{w} \cdot \mathbf{x}_u = \mathbf{e}_3 \cdot \mathbf{x}_u = z_u = -4u/(1 + u^2 + v^2)^2$, e lo stesso per $v$. Quindi $\mathbf{c}$ è un multiplo negativo di $(u, v)$, che ruota una volta su una circonferenza: l'indice al polo nord è $1$. Al polo sud il campo si allontana dal polo in ogni direzione, e lo stesso calcolo nella carta $\mathbf{y}$ con $s$ e $t$ scambiati, che lo rende positivo, dà di nuovo $1$. La somma è $2 = \chi(S^2)$.
:::

::: pitfall pit:ggb-index-sink
L'indice dice come ruota il campo, non se punta verso lo zero o lontano dallo zero. La sorgente $(x, y)$ e il pozzo $(-x, -y)$ hanno tutti e due indice $1$: sulla circonferenza il pozzo è $r(\cos(t + \pi), \sin(t + \pi))$, e anche questo ruota una volta in senso antiorario. L'indice $-1$ appartiene alla sella. Nell'@ex:ggb-height-gradient il campo punta verso il polo nord e si allontana dal polo sud, e tutti e due gli indici sono $1$.
:::

::: check chk:ggb-poincare-hopf
1. Calcola l'indice in $\mathbf{0}$ dei campi del piano $(y, x)$ e $(-y, -x)$.
2. Un campo su una superficie di genere $2$ ha solo zeri di indice $-1$. Quanti sono?
3. Perché il @thm:ggb-hairy-ball non si applica al toro?
:::
