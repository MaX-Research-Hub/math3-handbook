---
title: Il teorema di Gauss-Bonnet locale
source: content/G3-curves-and-surfaces/09-local-gauss-bonnet/03-lgb-theorem.md
source_hash: "b73ebf52"
translator: agent
reviewed_by: ""
---

Ora mettiamo insieme i pezzi. Lungo il bordo di una regione semplice la curvatura geodetica è la rotazione della tangente rispetto al riferimento più il termine $a u' + b v'$ (@eq:lgb-kappa-g). La rotazione totale dà $2\pi$ meno gli angoli esterni (@thm:lgb-turning-tangents-patch), e il teorema di Green trasforma l'integrale di $a\,du + b\,dv$ nell'integrale della curvatura gaussiana (@eq:lgb-frame-curvature).

## Il teorema

::: theorem thm:lgb-gauss-bonnet (Il teorema di Gauss-Bonnet locale)
Sia $R$ una regione semplice di una superficie orientata $S$, e sia $\boldsymbol{\alpha}$ il suo bordo orientato positivamente, con i lati $\boldsymbol{\alpha}_i$ su $[s_{i-1}, s_i]$, la curvatura geodetica $\kappa_g$ e gli angoli esterni $\theta_1, \dots, \theta_k$. Allora
$$ \sum_{i=1}^{k} \int_{s_{i-1}}^{s_i} \kappa_g(s)\,ds + \iint_R K\,dA + \sum_{i=1}^{k} \theta_i = 2\pi . $$ {#eq:lgb-gauss-bonnet}
:::

::: proof
Sia $\mathbf{x} \colon U \to S$ la carta positiva e $D \subseteq U$ la regione della @def:lgb-simple-region, con $R = \mathbf{x}(D)$ e $\boldsymbol{\alpha}(s) = \mathbf{x}(u(s), v(s))$. Sul lato $i$ sia $\varphi_i$ un angolo di $\boldsymbol{\alpha}_i'$ rispetto a $\mathbf{e}_1$. Per l'@eq:lgb-kappa-g,
$$ \int_{s_{i-1}}^{s_i} \kappa_g\,ds = \varphi_i(s_i) - \varphi_i(s_{i-1}) + \int_{s_{i-1}}^{s_i} \Big( a\frac{du}{ds} + b\frac{dv}{ds} \Big) ds . $$
La somma degli ultimi integrali su tutti i lati è l'integrale curvilineo del campo $(a, b)$ lungo la curva chiusa $\boldsymbol{\beta} = (u, v)$, che percorre $D$ in senso antiorario. Le funzioni $a$ e $b$ sono lisce su $U$, che contiene $D$, quindi il teorema di Green (@thm:green-general) e l'@eq:lgb-frame-curvature danno
$$ \oint_{\boldsymbol{\beta}} a\,du + b\,dv = \iint_D (b_u - a_v)\,du\,dv = -\iint_D K\sqrt{EG - F^2}\,du\,dv = -\iint_R K\,dA , $$
dove l'ultimo passaggio è la definizione di integrale su una regione di una superficie (@def:ffm-area). Quindi
$$ \sum_{i=1}^{k} \int_{s_{i-1}}^{s_i} \kappa_g\,ds = \sum_{i=1}^{k} \big( \varphi_i(s_i) - \varphi_i(s_{i-1}) \big) - \iint_R K\,dA , $$
e il @thm:lgb-turning-tangents-patch sostituisce la prima somma a secondo membro con $2\pi - \sum \theta_i$.
:::

L'@eq:lgb-gauss-bonnet è il **teorema di Gauss-Bonnet locale**. Ognuno dei suoi tre termini dipende solo dalla prima forma fondamentale: la curvatura geodetica (Capitolo 8), la curvatura gaussiana (il Theorema Egregium) e gli angoli. Quindi il teorema è intrinseco e vale senza modifiche per un pezzo di superficie piegato senza deformarlo. Per un bordo liscio senza vertici diventa
$$ \oint \kappa_g\,ds + \iint_R K\,dA = 2\pi . $$
Nel piano $K = 0$ e $\kappa_g$ è la curvatura orientata, e il teorema diventa il teorema della rotazione delle tangenti con angoli (@thm:gpc-hopf-piecewise) per curve di classe $C^2$. Su una superficie il bordo di una regione ruota meno che nel piano quando $K > 0$ nella regione, e di più quando $K < 0$. La curvatura gaussiana nella regione copre la differenza.

Due punti della dimostrazione meritano attenzione. Il riferimento $\mathbf{e}_1$, $\mathbf{e}_2$ e le funzioni $a$ e $b$ dipendono dalla carta, ma si cancellano: compaiono nella prima somma e nell'integrale curvilineo con segni opposti. E il numero di rotazione $2\pi$ viene dal piano, dove il teorema di Hopf (@thm:gpc-hopf) lo dà, portato sulla superficie dalla deformazione del @thm:lgb-turning-tangents-patch. La condizione che $R$ stia in una sola carta serve due volte: per il riferimento e per il teorema di Green. Il Capitolo 10 la elimina.

## L'emisfero

::: proposition prop:lgb-hemisphere (L'emisfero)
Sia $R$ l'emisfero superiore $z \ge 0$ della sfera unitaria $S^2$ con la normale esterna, e sia $\mathbf{x}(u, v) = (2u, \ 2v, \ 1 - u^2 - v^2)/(1 + u^2 + v^2)$, la carta dal polo sud della @prop:rsf-stereographic. Allora $R$ è la regione semplice $\mathbf{x}(D)$ per il disco unità $D$, e lungo il suo bordo, l'equatore percorso in senso antiorario visto dall'alto:

1. l'angolo della tangente rispetto a $\mathbf{e}_1$ ruota di $2\pi$, e $\oint a\,du + b\,dv = -2\pi$;
2. la curvatura geodetica è $0$, e $\iint_R K\,dA = 2\pi$.

Quindi i tre termini dell'@eq:lgb-gauss-bonnet sono $0$, $2\pi$ e $0$.
:::

::: proof
La normale della carta in $\mathbf{x}(0, 0) = (0, 0, 1)$ è $(0, 0, 1)$, la normale esterna, quindi la carta è positiva, perché $U$ è connesso. La terza coordinata è $\ge 0$ esattamente quando $u^2 + v^2 \le 1$, quindi $R = \mathbf{x}(D)$, e la circonferenza unitaria va sull'equatore. Per l'@eq:rsf-stereo-metric la carta è isoterma con $\lambda = 2/(1 + r^2)$, dove $r^2 = u^2 + v^2$. Quindi $\mathbf{e}_1 = \mathbf{x}_u/\lambda$ e $d\mathbf{x}$ è $\lambda$ volte una rotazione, che conserva gli angoli tra vettori del piano. L'angolo della tangente rispetto a $\mathbf{e}_1$ è l'angolo della tangente alla circonferenza unitaria rispetto a $(1, 0)$, e ruota di $2\pi$.

Per l'osservazione prima dell'@eq:lgb-isothermal, $a\,du + b\,dv = -(\log\lambda)_v\,du + (\log\lambda)_u\,dv$. Sulla circonferenza unitaria, con $u = \cos t$, $v = \sin t$, questa è la derivata di $\log\lambda$ lungo il raggio verso l'esterno, moltiplicata per $dt$. Poiché $\log\lambda = \log 2 - \log(1 + r^2)$, questa derivata è $-2r/(1 + r^2) = -1$ per $r = 1$. Quindi $\oint a\,du + b\,dv = -2\pi$.

Per l'@eq:lgb-kappa-g l'integrale di $\kappa_g$ è $2\pi - 2\pi = 0$. L'equatore è una circonferenza massima, quindi è una geodetica, e infatti $\kappa_g = 0$ in ogni punto per la simmetria rispetto al piano $z = 0$, che manda $R$ nell'emisfero inferiore e lascia fisso l'equatore. Sulla sfera unitaria $K = 1$, e $\iint_R K\,dA$ è l'area $2\pi$ dell'emisfero.
:::

::: lean prop:lgb-hemisphere
:::

Lo stesso calcolo funziona per ogni calotta $z \ge \sin v_0$. Il suo bordo ha la curvatura geodetica costante $\tan v_0$ dell'@ex:lgb-latitude e la lunghezza $2\pi\cos v_0$, quindi $\oint \kappa_g\,ds = 2\pi\sin v_0$, e la calotta ha area $2\pi(1 - \sin v_0)$. La somma è $2\pi$. L'@exr:lgb-latitude-region chiede i dettagli. La @fig:lgb-opening mostra una regione con tre vertici, e la prossima sezione tratta queste regioni.

::: check chk:lgb-theorem
1. Una regione semplice della sfera unitaria ha un bordo liscio con $\oint \kappa_g\,ds = \pi$. Qual è la sua area?
2. Un disco di raggio $r$ nel piano ha un bordo con curvatura costante $1/r$. Verifica l'@eq:lgb-gauss-bonnet.
3. Una regione semplice con bordo liscio sta su una superficie con $K \le 0$. Dimostra che $\oint \kappa_g\,ds \ge 2\pi$.
:::
