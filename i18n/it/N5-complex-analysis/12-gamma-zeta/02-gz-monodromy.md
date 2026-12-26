---
title: Il teorema di monodromia
source: content/N5-complex-analysis/12-gamma-zeta/02-gz-monodromy.md
source_hash: "0923f3c8"
translator: agent
reviewed_by: ""
---

L'@ex:gz-log-chain mostra che un prolungamento lungo un cammino chiuso può terminare con valori nuovi. Questa sezione mostra che i valori cambiano solo quando il cammino non può essere deformato, all'interno della regione di prolungamento, senza spostare i suoi estremi.

## Cammini con estremi fissi

Due cammini $\gamma_0, \gamma_1 \colon [0, 1] \to U$ da $a$ a $b$ sono *omotopi con estremi fissi* in $U$ se esiste un'applicazione continua $H \colon [0, 1] \times [0, 1] \to U$ tale che $H(s, 0) = \gamma_0(s)$, $H(s, 1) = \gamma_1(s)$, $H(0, t) = a$ e $H(1, t) = b$. Ciascun $\gamma_t = H(\cdot, t)$ è allora un cammino da $a$ a $b$ in $U$. Le curve chiuse della @def:cint-homotopy spostano il loro punto iniziale, mentre questi cammini no. In una regione semplicemente connessa (@def:cint-simply-connected) due cammini qualsiasi con gli stessi estremi sono omotopi con estremi fissi. Il cammino $\gamma_0$ seguito da $\gamma_1$ invertito è una curva chiusa, e da un'omotopia che la contrae a un punto si ricava un'applicazione $H$ di questo tipo.

::: theorem thm:gz-monodromy (Teorema di monodromia) {lean="none: rests on thm:gz-uniqueness"}
Sia $U$ una regione e sia $(f, D)$ un elemento di funzione con centro $a$ in $U$. Supponi che $(f, D)$ possa essere prolungato lungo ogni cammino in $U$ che parte da $a$.

1. Siano $\gamma_0$ e $\gamma_1$ cammini in $U$ da $a$ a $b$ omotopi con estremi fissi in $U$. Allora i prolungamenti di $(f, D)$ lungo $\gamma_0$ e lungo $\gamma_1$ terminano con elementi che coincidono in un intorno di $b$.
2. Se $U$ è semplicemente connessa, esiste una funzione olomorfa $F$ su $U$ tale che $F = f$ in un intorno di $a$.
:::

::: proof
Punto 1. Per il @thm:gz-uniqueness, il prolungamento lungo ciascun $\gamma_t$ termina con un elemento $(g_t, E_t)$ unico in un intorno di $b$. Fissa $t$ e una catena per $\gamma_t$. Sia $\varepsilon > 0$ minore della distanza da ogni pezzo $\gamma_t([s_j, s_{j+1}])$ al complementare del suo disco $D_j$. Se un cammino $\sigma$ da $a$ a $b$ soddisfa $|\sigma(s) - \gamma_t(s)| < \varepsilon$ per ogni $s$, allora gli stessi dischi, con gli stessi punti $s_j$, formano una catena per $\sigma$. Quindi il prolungamento lungo $\sigma$ termina con $g_t$ in un intorno di $b$. L'applicazione $H$ è uniformemente continua sul quadrato, quindi $\gamma_u$ è a distanza inferiore a $\varepsilon$ da $\gamma_t$ per ogni $u$ vicino a $t$. Così l'insieme dei $t$ per cui $g_t = g_0$ in un intorno di $b$ è aperto e chiuso in $[0, 1]$. Contiene $0$, quindi è $[0, 1]$. L'@exr:gz-monodromy-proof chiede i dettagli.

Punto 2. Per $b \in U$ scegli un cammino $\gamma$ da $a$ a $b$, e poni $F(b)$ uguale al valore in $b$ dell'elemento terminale del prolungamento lungo $\gamma$. Per il punto 1 e l'osservazione qui sopra, $F(b)$ non dipende dal cammino. In un intorno di $b$, i cammini che prima giungono in $b$ e poi proseguono lungo un breve segmento mostrano che $F$ coincide con l'elemento terminale su un disco centrato in $b$. Quindi $F$ è olomorfa.
:::

Il punto 2 è il **teorema di monodromia** nella forma usata più spesso. Dà la stessa conclusione del @cor:cint-log-simply-connected per un'altra via. Su una regione semplicemente connessa $U$ che non contiene $0$, ogni elemento di $\log z$ si prolunga lungo ogni cammino, poiché ogni disco in $U$ porta un ramo. Quindi $\log z$ ha un ramo a un solo valore su $U$.

## Il logaritmo e la radice quadrata lungo cammini

Sia $\gamma$ un cammino in $\mathbb{C} \setminus \{0\}$ da $a$ a $b$, e sia $L$ un valore di $\log a$. Ciascun elemento del prolungamento di $\log$ lungo $\gamma$ soddisfa $e^{g} = z$, quindi $g' = \frac{1}{z}$. Dunque il valore terminale è
$$ \log b = L + \int_\gamma \frac{dz}{z} . $$ {#eq:gz-log-path}
Per un cammino chiuso l'integrale è $2\pi i \, n(\gamma, 0)$, per l'indice della @def:cint-index. La @fig:gz-log-paths mostra due cammini da $1$ a $-1$. I due estremi differiscono di $2\pi i$, poiché il primo cammino seguito dal secondo invertito compie un giro attorno a $0$.

::: figure fig:gz-log-paths {fig=n5-gz-log-paths width=0.38}
Due cammini da $1$ a $-1$ in $\mathbb{C} \setminus \{0\}$: la semicirconferenza superiore della circonferenza unitaria e quella inferiore (tratteggiata). Il prolungamento del logaritmo principale lungo il cammino superiore termina con il valore $i\pi$, e lungo quello inferiore con $-i\pi$. I due cammini non sono omotopi con estremi fissi in $\mathbb{C} \setminus \{0\}$.
:::

I due cammini sono omotopi in $\mathbb{C}$, ma l'elemento di $\log$ non può essere prolungato lungo cammini che passano per $0$. Quindi l'ipotesi del @thm:gz-monodromy non è soddisfatta in $\mathbb{C}$, e il teorema si applica solo in $\mathbb{C} \setminus \{0\}$, che non è semplicemente connessa.

Per una potenza $z^\alpha = e^{\alpha \log z}$ (@def:cps-power), il prolungamento attorno a un cammino chiuso moltiplica il valore iniziale per $e^{2\pi i \alpha \, n(\gamma, 0)}$. Per $\alpha = \frac12$ un giro cambia il segno di $\sqrt z$, e due giri lo riportano al valore iniziale. Per $\alpha = \frac13$ servono tre giri. Per $\alpha$ irrazionale i valori non tornano mai al punto di partenza.

::: example ex:gz-sqrt-two-points (Una radice con due punti di diramazione)
Sia $f(z) = \sqrt{1 - z^2}$ con $f(0) = 1$. Un giro attorno a $1$ soltanto, e non attorno a $-1$, cambia il segno di $\sqrt{1 - z}$ ma non di $\sqrt{1 + z}$, quindi cambia il segno di $f$. Una circonferenza grande racchiude sia $1$ sia $-1$, e i due segni si cancellano. Quindi il prolungamento di $f$ lungo $C(0, 2)$ torna a $f$. Dunque $f$ ha un ramo a un solo valore su $\mathbb{C} \setminus [-1, 1]$, benché questa regione non sia semplicemente connessa.
:::

## Un'idea delle superfici di Riemann

Raccogli tutti gli elementi che si ottengono da $(f, D)$ per prolungamento lungo cammini. Due elementi con lo stesso centro possono differire, come accade per $\log$. Poni ogni elemento sopra il suo disco, e incolla due elementi dove sono prolungamenti diretti l'uno dell'altro. Il risultato è una superficie che sta sopra il piano. Sopra ogni punto ci sono tanti strati quanti sono i valori distinti dei prolungamenti. Per $\sqrt z$ ci sono due strati sopra $\mathbb{C} \setminus \{0\}$, che si incrociano lungo un taglio. Per $\log z$ ci sono infiniti strati, che formano una scala a chiocciola sopra $\mathbb{C} \setminus \{0\}$. Su questa superficie la funzione prolungata ha un solo valore in ogni punto. Superfici di questo tipo sono le superfici di Riemann, trattate in un volume di geometria. Questo capitolo le usa solo come idea.

::: check chk:gz-monodromy
1. Prolunga $\log z$ da $\log 1 = 0$ lungo la circonferenza $C(0, 1)$ percorsa due volte in senso antiorario. Quale valore raggiunge in $1$?
2. Prolunga $\sqrt z$ da $\sqrt 4 = 2$ lungo la circonferenza $C(0, 4)$, una volta in senso antiorario. Quale valore raggiunge?
3. La funzione $\sqrt{z(z - 1)}$ può essere prolungata lungo una circonferenza che contiene $0$ e $1$ e tornare con il valore iniziale?
:::
