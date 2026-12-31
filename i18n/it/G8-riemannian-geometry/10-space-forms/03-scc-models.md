---
title: I modelli
source: content/G8-riemannian-geometry/10-space-forms/03-scc-models.md
source_hash: "01c29434"
translator: agent
reviewed_by: ""
---

## Isometrie e sottospazi

Per la @prop:rmet-models-symmetric i gruppi $O(n+1)$, le isometrie $x \mapsto Ax + b$ con $A \in O(n)$, e $O^+(n, 1)$ agiscono rispettivamente su $S^n$, $\mathbb{R}^n$ e $\mathbb{H}^n$, e portano ogni base ortonormale in un punto in qualsiasi altra, in qualsiasi punto. Per il @thm:rgeo-isometry-rigidity queste sono tutte le isometrie. Qui $O^+(n, 1)$ è il gruppo delle applicazioni lineari di $\mathbb{R}^{n,1}$ che conservano il prodotto di Lorentz e la falda $\mathbb{H}^n$. Indichiamo con $M$ lo spazio modello di curvatura $1$, $0$ o $-1$, dentro $\mathbb{R}^{n+1}$, $\mathbb{R}^n$ o $\mathbb{R}^{n,1}$.

::: proposition prop:scc-subspaces (Sottospazi totalmente geodetici)
Sia $1 \le m \le n$. Le sottovarietà totalmente geodetiche complete e connesse di dimensione $m$ di $M$ sono

- le sfere $S^n \cap U$, con $U \subseteq \mathbb{R}^{n+1}$ lineare di dimensione $m + 1$;
- i sottospazi affini di $\mathbb{R}^n$ di dimensione $m$;
- gli insiemi $\mathbb{H}^n \cap U$ non vuoti, con $U \subseteq \mathbb{R}^{n,1}$ lineare di dimensione $m + 1$.

Ognuna è isometrica al modello di dimensione $m$. Per $p \in M$ e un sottospazio $T \subseteq T_pM$ di dimensione $m$ esiste esattamente uno di questi sottospazi per $p$ con spazio tangente $T$.
:::

::: proof
Sia $N = M \cap U$ un insieme dell'elenco e $p \in N$. Per $\mathbb{H}^n$ il sottospazio $U$ contiene il vettore di tipo tempo $p$, quindi il prodotto è definito positivo su $U^\perp$, e $\mathbb{R}^{n,1} = U \oplus U^\perp$. Esiste quindi un'applicazione lineare $s$ (un'applicazione affine per $\mathbb{R}^n$) che vale $1$ su $U$ e $-1$ sulle direzioni ortogonali. È un'isometria di $M$, perché conserva il prodotto e fissa $p$. I suoi punti fissi sono i punti di $N$. Una base ortonormale di $U$ dà un'isometria da $N$ al modello di dimensione $m \ge 1$, quindi $N$ è connesso. Per la @prop:rgeo-fixed-set $N$ è totalmente geodetico e chiuso, e per la @prop:hori-submanifold è completo.

Ora sia $N$ una qualsiasi sottovarietà totalmente geodetica completa e connessa di dimensione $m$, sia $p \in N$ e $T = T_pN$. Le sue geodetiche sono geodetiche di $M$, quindi $\exp_p$ di $N$ è la restrizione di $\exp_p$ a $T$. Per il @thm:hori-hopf-rinow $N = \exp_p(T)$. Quindi $N$ è determinato da $p$ e $T$. L'insieme dell'elenco con $U = \mathbb{R}p \oplus T$, oppure $U = p + T$ per $\mathbb{R}^n$, ha lo stesso $p$ e lo stesso $T$. Quindi è $N$.
:::

La dimensione $0$ dà i punti. Per $m = 1$ ottieni le circonferenze massime, le rette e le rette iperboliche, come nella @prop:rgeo-model-geodesics. Per $m = n - 1$ chiamiamo questi sottospazi *iperpiani*.

## Triangoli

Sia $\mathrm{cs}_k$ la derivata di $\mathrm{sn}_k$ (@eq:rmet-sn), cioè $\cos \sqrt{k}\,r$, $1$ e $\cosh \sqrt{-k}\,r$. Allora $\mathrm{cs}_k^2 + k\,\mathrm{sn}_k^2 = 1$ e $\mathrm{cs}_k(r) = 1 - 2k\,\mathrm{sn}_k(\frac{r}{2})^2$. Un triangolo in $M_k^2$ ha tre vertici che non stanno su un'unica retta geodetica, e i suoi lati sono geodetiche minime. Quindi per $k > 0$ ogni lato è minore di $\pi/\sqrt{k}$. Il lato $a$ è opposto all'angolo $\alpha$, e così via.

::: proposition prop:scc-cosine (Due teoremi del coseno)
Per ogni triangolo in $M_k^2$ e ogni $k \in \mathbb{R}$
$$ \mathrm{sn}_k\big(\tfrac{c}{2}\big)^2 = \mathrm{sn}_k\big(\tfrac{a - b}{2}\big)^2 + \mathrm{sn}_k(a)\,\mathrm{sn}_k(b) \sin^2 \tfrac{\gamma}{2} , $$ {#eq:scc-side-law}
$$ \cos \gamma = -\cos\alpha \cos\beta + \sin\alpha \sin\beta \ \mathrm{cs}_k(c) . $$ {#eq:scc-angle-law}
Per $k \ne 0$ la prima legge è equivalente a $\mathrm{cs}_k(c) = \mathrm{cs}_k(a)\,\mathrm{cs}_k(b) + k\,\mathrm{sn}_k(a)\,\mathrm{sn}_k(b)\cos\gamma$.
:::

::: proof
L'equivalenza viene da $\mathrm{cs}_k(a - b) = \mathrm{cs}_k(a)\,\mathrm{cs}_k(b) + k\,\mathrm{sn}_k(a)\,\mathrm{sn}_k(b)$, $\mathrm{cs}_k(r) = 1 - 2k\,\mathrm{sn}_k(\frac{r}{2})^2$ e $\cos\gamma = 1 - 2\sin^2\frac{\gamma}{2}$.

*Prima legge.* Per $k = 0$ si ha $c^2 = (a - b)^2 + 4ab\sin^2\frac{\gamma}{2} = a^2 + b^2 - 2ab\cos\gamma$, diviso per $4$. Per $k = 1$ sia $p$ il vertice con l'angolo $\gamma$ e siano $u$, $v$ le direzioni dei lati in $p$. Per l'@eq:rgeo-models gli altri vertici sono $\cos a\,p + \sin a\,u$ e $\cos b\,p + \sin b\,v$. Il loro prodotto è $\cos c = \cos a\cos b + \sin a\sin b\cos\gamma$. Per $k = -1$ l'iperboloide dà la legge nello stesso modo (@exr:scc-hyperboloid). Per gli altri valori di $k$ moltiplica la metrica per $1/|k|$. Le lunghezze si dividono per $\sqrt{|k|}$, gli angoli restano uguali e ogni termine dell'@eq:scc-side-law si divide per $|k|$.

*Seconda legge.* Per $k = 0$ dice $\cos\gamma = -\cos(\alpha + \beta)$, che è vero poiché $\alpha + \beta + \gamma = \pi$. Sia $k \ne 0$, e scriviamo $A$, $B$, $C$ per $\mathrm{cs}_k$ di $a$, $b$, $c$ e $s_a$, $s_b$, $s_c$ per $\mathrm{sn}_k$. Per la prima legge
$$ \cos\alpha = \frac{A - BC}{k\,s_b s_c} , \qquad \cos\beta = \frac{B - AC}{k\,s_a s_c} , \qquad \cos\gamma = \frac{C - AB}{k\,s_a s_b} . $$
Poiché $k\,s_a^2 = 1 - A^2$, ottieni $k^2 s_a^2 s_b^2 \sin^2\gamma = (1 - A^2)(1 - B^2) - (C - AB)^2 = \Delta$ con $\Delta = 1 - A^2 - B^2 - C^2 + 2ABC$, che è simmetrico nelle tre lettere. I seni degli angoli di un triangolo sono positivi, quindi $\sin\alpha\sin\beta = \Delta / (k^2 s_a s_b s_c^2)$. Sviluppa tutti e due i membri: vale $\Delta C - (A - BC)(B - AC) = (1 - C^2)(C - AB)$. Quindi
$$ \sin\alpha\sin\beta\,C - \cos\alpha\cos\beta = \frac{(1 - C^2)(C - AB)}{k^2 s_a s_b s_c^2} = \frac{C - AB}{k\,s_a s_b} = \cos\gamma . $$
:::

In un programma la prima legge con $a - b$ conserva le cifre esatte anche per triangoli piccoli, come nell'@eq:chad-half. Nel piano la seconda legge dice solo che gli angoli hanno somma $\pi$. La prima legge è anche l'@eq:rtop-half. La dimostrazione qui sopra rende questo capitolo indipendente dal Capitolo 9. Per $k \ne 0$ i tre angoli determinano i lati, quindi non esistono triangoli simili.

Per il @thm:lgb-angle-sum gli angoli di un triangolo hanno somma $\pi + k \cdot \text{area}$ (@fig:scc-models).

::: figure fig:scc-models {fig=g8-scc-models width=1.0}
Tre triangoli equilateri di area $1$, in $S^2$, $\mathbb{R}^2$ e $\mathbb{H}^2$. Ognuno è disegnato nella proiezione dal proprio centro in cui gli angoli al centro sono esatti e le distanze dal centro sono esatte. Gli angoli sono $79.1°$, $60°$ e $40.9°$. La somma degli angoli meno $\pi$ è $1$, $0$ e $-1$: è $k$ volte l'area.
:::

::: example ex:scc-regular (Poligoni regolari)
Sia un poligono regolare con $N$ lati in $M_k^2$, $k \ne 0$, con angolo $\theta$, raggio circoscritto $R$, raggio inscritto $r$ e lato $s$. Il centro, un vertice e il punto medio di un lato formano un triangolo con angoli $\frac{\pi}{N}$, $\frac{\theta}{2}$ e $\frac{\pi}{2}$. Tre volte l'@eq:scc-angle-law:
$$ \mathrm{cs}_k(R) = \cot\frac{\pi}{N}\cot\frac{\theta}{2} , \qquad \mathrm{cs}_k(r) = \frac{\cos\frac{\theta}{2}}{\sin\frac{\pi}{N}} , \qquad \mathrm{cs}_k\big(\tfrac{s}{2}\big) = \frac{\cos\frac{\pi}{N}}{\sin\frac{\theta}{2}} . $$ {#eq:scc-regular}
Sia $k = -1$ e $0 < \theta < \pi - \frac{2\pi}{N}$. Allora $\cot\frac{\pi}{N}\cot\frac{\theta}{2} > 1$, quindi esiste un $R$ con questo valore di $\cosh R$. Prendi $N$ punti alla distanza $R$ da un punto, in direzioni a distanze angolari uguali. Formano un poligono regolare, e dalla stessa formula il suo angolo è $\theta$. Per $N = 8$ e $\theta = \frac{\pi}{4}$ ottieni $\cosh R = (1 + \sqrt{2})^2$, quindi $R = 2.44845$. Inoltre $\cosh r = \cosh\frac{s}{2} = 1 + \sqrt{2}$, quindi $s = 2r = 3.05714$. Per il @thm:lgb-angle-sum l'area è $6\pi - 8 \cdot \frac{\pi}{4} = 4\pi$.
:::

::: check chk:scc-models
1. Quanti iperpiani di $\mathbb{H}^3$ contengono una data retta iperbolica?
2. Poni $\gamma = \frac{\pi}{2}$ nella prima legge per $k = 1$. Quale formula ottieni?
3. Un triangolo equilatero in $\mathbb{H}^2$ ha angoli $\frac{\pi}{4}$. Trova $\cosh$ del suo lato.
:::
