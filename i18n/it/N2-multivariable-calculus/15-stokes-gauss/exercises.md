---
title: Esercizi
source: content/N2-multivariable-calculus/15-stokes-gauss/exercises.md
source_hash: "1ceeffa1"
translator: agent
reviewed_by: ""
---

::: exercise exr:sg-compute {level=1}
Calcola il rotore e la divergenza di ciascun campo.

1. $\mathbf{F} = (xy, \ yz, \ zx)$.
2. $\mathbf{F} = (e^x \sin y, \ e^x \cos y, \ z)$.
3. $\mathbf{F} = \boldsymbol{\omega} \times \mathbf{x}$, dove $\boldsymbol{\omega} = (\omega_1, \omega_2, \omega_3)$ è un vettore costante.
4. $\mathbf{F} = f(\rho) \, \mathbf{x}$, dove $\rho = \lVert \mathbf{x} \rVert$ e $f$ è di classe $C^1$ su $(0, \infty)$. Per quali $f$ la divergenza è 0?
:::

::: exercise exr:sg-gauss-flux {level=1}
Usa il teorema di Gauss per calcolare il flusso uscente dal solido, con la normale esterna.

1. $\mathbf{F} = (x^3, \ y^3, \ z^3)$ dalla palla unitaria.
2. $\mathbf{F} = (x + y, \ y + z, \ z + x)$ dalla scatola $[0, 1] \times [0, 2] \times [0, 3]$.
3. $\mathbf{F} = (e^y, \ z \sin x, \ x^2)$ da un qualsiasi solido elementare.
4. $\mathbf{F} = (x, y, z)$ dal cilindro pieno $x^2 + y^2 \le 1$, $0 \le z \le 2$.
:::

::: exercise exr:sg-stokes-plane {level=1}
Sia $T$ il triangolo di vertici $\mathbf{e}_1$, $\mathbf{e}_2$ e $\mathbf{e}_3$, e sia il suo bordo percorso da $\mathbf{e}_1$ a $\mathbf{e}_2$, poi a $\mathbf{e}_3$ e infine di nuovo a $\mathbf{e}_1$. Sia $\mathbf{F} = (z, x, y)$.

1. Trova il versore normale di $T$ per cui questo verso è l'orientazione indotta.
2. Usa il teorema di Stokes per calcolare la circolazione di $\mathbf{F}$ lungo il bordo.
3. Calcola direttamente l'integrale di linea lungo il lato da $\mathbf{e}_1$ a $\mathbf{e}_2$, e usa la simmetria di $\mathbf{F}$ per verificare il risultato del punto 2.
:::

::: exercise exr:sg-orientation {level=1}
Trova l'orientazione indotta sul bordo di ciascuna superficie orientata. Descrivila come oraria o antioraria, vista dall'alto.

1. L'emisfero inferiore della sfera unitaria, con la normale esterna.
2. Il disco unitario nel piano $xy$, con la normale $-\mathbf{e}_3$.
3. La corona circolare $1 \le x^2 + y^2 \le 4$ nel piano $xy$, con la normale $\mathbf{e}_3$.
4. La parte del paraboloide $z = x^2 + y^2$ con $z \le 1$, con la normale $(-2x, -2y, 1)$ del grafico.
:::

::: exercise exr:sg-inverse-square {level=2}
Sia $\mathbf{E} = \mathbf{x}/\lVert \mathbf{x} \rVert^3$ il campo inversamente proporzionale al quadrato della distanza.

1. Calcola il flusso di $\mathbf{E}$ attraverso la sfera di raggio 1 centrata nel punto $(3, 0, 0)$.
2. Calcola il flusso di $\mathbf{E}$ attraverso il cubo $[-1, 1]^3$, e attraverso una faccia del cubo.
3. Scrivi il flusso attraverso la faccia $z = 1$ come integrale doppio su $[-1, 1]^2$. Qual è il valore di questo integrale?
4. Calcola il flusso di $\mathbf{E}$ attraverso l'ellissoide $x^2/4 + y^2 + z^2 = 1$.
:::

::: exercise exr:sg-hemisphere {level=2}
Sia $\mathbf{F} = (yz, \ xz + x, \ xy)$, come nell'@ex:sg-hemisphere-disc.

1. Calcola il flusso di $\operatorname{curl} \mathbf{F} = (0, 0, 1)$ attraverso l'emisfero superiore della sfera unitaria, con la normale esterna, usando la parametrizzazione in coordinate sferiche e l'@eq:surf-sphere-normal.
2. Calcola la circolazione di $\mathbf{F}$ lungo la circonferenza unitaria nel piano $xy$, in senso antiorario, a partire dalla definizione di integrale di linea.
3. Ripeti per l'emisfero inferiore della sfera con la normale esterna, e spiega perché i due flussi si sommano a 0.
:::

::: exercise exr:sg-product-rules {level=2}
Siano $f$ e $g$ funzioni e $\mathbf{F}$ un campo vettoriale, tutti di classe $C^2$ su un aperto di $\mathbb{R}^3$.

1. Dimostra le due regole del prodotto dell'@eq:sg-product-rules.
2. Usa la prima regola per ricalcolare $\operatorname{div}(\mathbf{x}/\rho^3)$, con $\rho = \lVert \mathbf{x} \rVert$.
3. Dimostra che $\operatorname{div}(f \nabla g) = \nabla f \cdot \nabla g + f \Delta g$.
:::

::: exercise exr:sg-volume-flux {level=2}
Usa la formula dell'@eq:sg-volume-flux.

1. Sia $E$ l'ellissoide pieno $x^2/a^2 + y^2/b^2 + z^2/c^2 \le 1$, con la parametrizzazione $\mathbf{r}(\varphi, \theta) = (a \sin\varphi \cos\theta, \ b \sin\varphi \sin\theta, \ c \cos\varphi)$ su $[0, \pi] \times [0, 2\pi]$. Dimostra che $\mathbf{r} \cdot (\mathbf{r}_\varphi \times \mathbf{r}_\theta) = abc \sin\varphi$, e deduci che $\operatorname{vol}(E) = \frac{4}{3} \pi abc$.
2. Calcola il volume del cono pieno $\sqrt{x^2 + y^2} \le z \le h$ nello stesso modo, con il @thm:gauss-general. Perché $\mathbf{x} \cdot \mathbf{n} = 0$ sulla superficie laterale?
:::

::: exercise exr:sg-box-compute {level=2 compute=true}
Usa le funzioni `FluxOut` e `DivIntegral` degli esempi, oppure scrivile tu stesso.

1. Per $\mathbf{F} = (x^3, \ y^3, \ z^2)$ sulla scatola $[0, 1] \times [0, 2] \times [0, 3]$, calcola entrambi i membri del @thm:gauss-box con $m = 5, 10, 20, 40$. Un membro è esatto per ogni $m$. Quale, e perché? Come dipende da $m$ l'errore dell'altro membro?
2. Ripeti con $\mathbf{F} = (\sin(xy) + z, \ e^x \cos(y + z), \ x y z^2)$ su $[-1, 1] \times [0, 1.5] \times [0.5, 2]$.
3. Calcola entrambi i membri per il campo inversamente proporzionale al quadrato della distanza su $[-1, 1]^3$, con $m$ pari. Spiega perché non coincidono.
:::

::: exercise exr:sg-stokes-graph {level=3}
Questo esercizio dimostra il @thm:stokes-patch per un grafico seguendo il metodo di Hankel. Sia $f$ di classe $C^2$ in un intorno del rettangolo $R$, sia $S$ il grafico di $f$ su $R$ con la normale verso l'alto, e sia $\mathbf{F} = (P, Q, R_3)$ di classe $C^1$ in un intorno di $S$.

1. Lungo il bordo di $S$ si ha $dz = f_x \, dx + f_y \, dy$. Dimostra che
$$ \oint_{\partial S} P \, dx + Q \, dy + R_3 \, dz = \int_{\partial R} (P + R_3 f_x) \, dx + (Q + R_3 f_y) \, dy , $$
dove $P$, $Q$ e $R_3$ sono valutate in $(x, y, f(x, y))$.
2. Applica il teorema di Green, e sviluppa il rotore scalare con la regola della catena. Dimostra che i termini con $f_{xy}$ si annullano a vicenda.
3. Confronta il risultato con il flusso di $\operatorname{curl} \mathbf{F}$ dato dall'@eq:surf-graph-flux.
:::

::: exercise exr:sg-gauss-graphs {level=3}
Sia $D$ una regione elementare, siano $\varphi \le \psi$ di classe $C^1$ in un intorno di $D$, e sia $E$ il solido compreso tra i loro grafici su $D$. Non supporre che $E$ ammetta descrizioni nelle direzioni $x$ e $y$.

1. Sia $\boldsymbol{\gamma}(s) = (\gamma_1(s), \gamma_2(s))$ per $\alpha \le s \le \beta$ un cammino lungo $\partial D$. Parametrizza la parete laterale con $(s, z) \mapsto (\gamma_1(s), \gamma_2(s), z)$, e mostra che la sua normale è orizzontale.
2. Dimostra l'@eq:sg-gauss-third per $E$.
3. Sia $E$ il solido compreso tra $z = x^2 + y^2$ e $z = 2 - x^2 - y^2$. Calcola entrambi i membri dell'@eq:sg-gauss-third per $R = z$.
:::

::: exercise exr:sg-green-identities {level=3}
Sia $E$ un solido come nel @thm:gauss-general, e siano $f$ e $g$ di classe $C^2$ su un aperto che contiene $E$. Scrivi $\partial g / \partial n = \nabla g \cdot \mathbf{n}$ per la derivata lungo la normale esterna.

1. Dimostra la prima identità di Green, $\iint_{\partial E} f \, \partial g / \partial n \, dS = \iiint_E (\nabla f \cdot \nabla g + f \Delta g) \, dV$.
2. Dimostra la seconda identità di Green, $\iint_{\partial E} (f \, \partial g / \partial n - g \, \partial f / \partial n) \, dS = \iiint_E (f \Delta g - g \Delta f) \, dV$.
3. Sia $E$ connesso, e sia $f$ armonica con $f = 0$ su $\partial E$. Dimostra che $f = 0$ su $E$. Deduci che due funzioni armoniche con gli stessi valori su $\partial E$ sono uguali.
:::

::: exercise exr:sg-wire {level=3}
Un filo rettilineo lungo l'asse $z$ trasporta una corrente elettrica. A meno di un fattore costante, il suo campo magnetico è $\mathbf{B} = (-y, \ x, \ 0)/(x^2 + y^2)$ sullo spazio privato dell'asse $z$.

1. Dimostra che $\operatorname{curl} \mathbf{B} = \mathbf{0}$, e che la circolazione di $\mathbf{B}$ lungo la circonferenza unitaria nel piano $xy$, in senso antiorario, è $2\pi$.
2. Sia $C$ la curva chiusa $t \mapsto \big( (2 + \cos 3t) \cos t, \ (2 + \cos 3t) \sin t, \ \sin 3t \big)$, $0 \le t \le 2\pi$. Trova un'applicazione $\mathbf{r}(s, t)$ su $[0, 1] \times [0, 2\pi]$ la cui immagine evita l'asse $z$, con $\mathbf{r}(0, t)$ sulla circonferenza unitaria e $\mathbf{r}(1, t) = C(t)$.
3. Usa il @thm:stokes-patch per dimostrare che la circolazione di $\mathbf{B}$ lungo $C$ è $2\pi$. Questa è la legge di Ampère per un filo rettilineo.
:::

::: exercise exr:sg-gauss-lean {level=3 lean=true}
Mathlib dimostra il teorema della divergenza su una scatola in $\mathbb{R}^{n+1}$ come `MeasureTheory.integral_divergence_of_hasFDerivAt_off_countable` [@mathlib2026]. In questo enunciato lo spazio è `Fin (n + 1) → ℝ`, la scatola è `Set.Icc a b`, e il campo è una funzione `f` a valori in `Fin (n + 1) → E`, insieme alla sua derivata `f'`. Il termine al bordo è una somma sulle coordinate `i` delle differenze degli integrali sulle due facce ortogonali a `i`, scritto con `Fin.insertNth` e `Fin.succAbove`. La variante con un apice prende una famiglia di funzioni, una per ogni coordinata. Le ipotesi ammettono un insieme numerabile di punti in cui il campo non è derivabile. Usa il teorema con $n = 2$ e l'insieme vuoto dei punti cattivi per enunciare e dimostrare il @thm:gauss-box in Lean, per un campo di classe $C^1$ su tutto $\mathbb{R}^3$.
:::

::: lean exr:sg-gauss-lean
:::

::: exercise exr:sg-gauss-charge {level=4 source=gauss1813}
Nel 1813 Gauss calcolò l'attrazione di un ellissoide pieno mediante integrali sulla sua superficie di bordo, e a questo scopo dimostrò casi particolari del teorema della divergenza [@gauss1813]. Questo esercizio dimostra la legge di Gauss per una carica continua, e con essa il teorema di Newton secondo cui una palla attrae i punti esterni come se la sua massa fosse concentrata nel centro.

Sia $\rho$ continua su $\mathbb{R}^3$ e nulla all'esterno di una palla $B$, e sia
$$ \mathbf{E}(\mathbf{x}) = \iiint_B \rho(\mathbf{y}) \, \frac{\mathbf{x} - \mathbf{y}}{\lVert \mathbf{x} - \mathbf{y} \rVert^3} \, dV(\mathbf{y}) \quad \text{per } \mathbf{x} \notin B . $$

1. Sia $W$ un solido come nel @thm:gauss-general che contiene $B$ al suo interno, con $\partial W$ all'esterno di $B$. Scambia l'ordine degli integrali, e usa la @prop:sg-gauss-law per dimostrare che $\iint_{\partial W} \mathbf{E} \cdot \mathbf{n} \, dS = 4\pi \iiint_B \rho \, dV$.
2. Sia $B$ la palla di raggio $a$ centrata nell'origine, e sia $\rho$ dipendente solo da $\lVert \mathbf{y} \rVert$. Dimostra che una rotazione $T$ attorno all'origine manda $\mathbf{E}(\mathbf{x})$ in $\mathbf{E}(T\mathbf{x})$. Deduci che $\mathbf{E}(\mathbf{x}) = g(\lVert \mathbf{x} \rVert) \, \mathbf{x} / \lVert \mathbf{x} \rVert$ per una funzione $g$.
3. Usa i punti 1 e 2 con $W$ una palla di raggio $r > a$ per dimostrare che $\mathbf{E}(\mathbf{x}) = q \, \mathbf{x}/\lVert \mathbf{x} \rVert^3$ per $\lVert \mathbf{x} \rVert > a$, dove $q = \iiint_B \rho \, dV$ è la carica totale.
:::
