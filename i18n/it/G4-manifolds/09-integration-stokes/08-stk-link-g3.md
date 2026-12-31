---
title: Gauss-Bonnet attraverso Stokes
source: content/G4-manifolds/09-integration-stokes/08-stk-link-g3.md
source_hash: "d1688a3d"
translator: agent
reviewed_by: ""
---

G3 ha dimostrato il teorema di Gauss-Bonnet locale con il teorema di Green nel dominio di una carta, e il teorema globale dividendo una superficie in triangoli. Questa sezione legge il passaggio con il teorema di Green come teorema di Stokes per una $1$-forma sulla superficie, e mostra che cosa dice il teorema globale sulle forme.

## La forma di connessione {#sec:stk-link-g3-connection link=G3}

Sia $S$ una superficie orientata in $\mathbb{R}^3$ con normale unitaria $\mathbf{N}$, e siano $\mathbf{e}_1, \mathbf{e}_2$ un riferimento ortonormale positivo su un insieme aperto $U \subseteq S$, con $\mathbf{e}_2 = \mathbf{N} \times \mathbf{e}_1$. Il riferimento dà una $1$-forma $\theta$ su $U$: per un vettore tangente $v$, $\theta(v) = d\mathbf{e}_1(v) \cdot \mathbf{e}_2$, la velocità con cui $\mathbf{e}_1$ ruota verso $\mathbf{e}_2$ quando ci si muove lungo $v$. Per il riferimento $\mathbf{e}_1 = \mathbf{x}_u / \sqrt{E}$ di una carta positiva $\mathbf{x}$ (@eq:lgb-frame), il pullback $\mathbf{x}^*\theta$ è $a \, du + b \, dv$ con le funzioni dell'@eq:lgb-connection. Il @lem:lgb-frame dice che $b_u - a_v = -K\sqrt{EG - F^2}$. Poiché $\sqrt{EG - F^2} \, du \wedge dv$ è la forma d'area $dA$ nella carta (@lem:stk-dictionary), si ha
$$ d\theta = -K \, dA . $$ {#eq:stk-connection-curvature}
Lo stesso vale per ogni riferimento ortonormale positivo. Vicino a un punto, un secondo riferimento è $\mathbf{e}_1' = \cos\psi \, \mathbf{e}_1 + \sin\psi \, \mathbf{e}_2$ per un angolo liscio $\psi$, e un breve calcolo con $d\mathbf{e}_1 \cdot \mathbf{e}_1 = 0$ dà $\theta' = \theta + d\psi$. Quindi $d\theta' = d\theta$.

Nella dimostrazione del @thm:lgb-gauss-bonnet, il teorema di Green ha trasformato $\oint a \, du + b \, dv$ in $-\iint_R K \, dA$. Nel linguaggio di questo capitolo, si tratta del @thm:stk-stokes per $\theta$ sulla regione $R$, con l'@eq:stk-connection-curvature:
$$ \int_{\partial R} \theta = \int_R d\theta = -\int_R K \, dA . $$
Il bordo di una regione semplice ha angoli, quindi questa è la versione per varietà con angoli della @sec:stk-stokes. Per l'emisfero superiore, la @prop:lgb-hemisphere ha trovato $\oint a \, du + b \, dv = -2\pi$ e $\iint_R K \, dA = 2\pi$, come richiede la formula. La @fig:stk-gauss-bonnet mostra lo stesso passaggio per un triangolo.

::: figure fig:stk-gauss-bonnet {fig=g4-stk-gauss-bonnet width=1.0}
Il passaggio di Stokes del teorema di Gauss-Bonnet locale. (a) Il triangolo geodetico del primo ottante di $S^2$, con tre angoli retti e area $\pi/2$, e il riferimento $\mathbf{e}_1$ della carta disegnato lungo i suoi lati. (b) Lungo il bordo, percorrendolo una volta, la variazione $\varphi$ dell'angolo della tangente rispetto a $\mathbf{e}_1$ sui lati e l'integrale di $\theta$, come funzioni della lunghezza d'arco. La loro somma è $\int \kappa_g \, ds = 0$. L'angolo varia di $\pi/2$, e l'integrale di $\theta$ termina in $-\pi/2$, che è $-\int_R K \, dA$.
:::

## La forma di curvatura {#sec:stk-link-g3-global link=G3}

La forma $\theta$ dipende dal riferimento, ma $d\theta = -K \, dA$ no, quindi $K \, dA$ è una $2$-forma su tutta $S$. È chiusa, come ogni $2$-forma su una superficie. Su una superficie compatta orientata il @thm:ggb-gauss-bonnet dà
$$ \int_S K \, dA = 2\pi \chi(S) . $$
Se $S$ ammette un campo vettoriale $X$ privo di zeri, il riferimento $\mathbf{e}_1 = X / |X|$ è definito su tutta $S$, e così pure $\theta$. Allora $K \, dA = -d\theta$ è esatta, e la @prop:stk-exact-zero dà $\chi(S) = 0$. Per la sfera, $\chi(S^2) = 2$, quindi ogni campo vettoriale su $S^2$ ha uno zero, e $K \, dA$ è la forma d'area, che non è esatta. Per il toro, $\chi = 0$, e il campo $\partial_u$ della carta angolare è privo di zeri.

Due embedding di $S$ in $\mathbb{R}^3$, o due metriche su $S$, danno due forme $K \, dA$ con lo stesso integrale, $2\pi\chi(S)$. Il Capitolo 10 mostra che su una superficie compatta, connessa e orientata, due $2$-forme chiuse con lo stesso integrale differiscono per una forma esatta. Quindi la classe di $K \, dA$ modulo le forme esatte dipende solo dalla topologia di $S$, un primo caso della coomologia di de Rham del Capitolo 10. G8 dimostra il teorema globale per ogni metrica su una superficie compatta, senza embedding in $\mathbb{R}^3$. Il teorema di Gauss, Bonnet e Chern, in G11, lo estende alle dimensioni pari.
