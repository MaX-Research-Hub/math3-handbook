---
title: Sottocategorie riflessive
source: content/F6-category-theory/06-adjunctions/04-adj-reflective.md
source_hash: "77f9ae84"
translator: agent
reviewed_by: ""
---

Nella @prop:adj-abelianization l'aggiunto destro è l'inclusione dei gruppi abeliani nei gruppi. I gruppi abeliani formano una [[full-subcategory|sottocategoria piena]] di $\mathsf{Grp}$, e l'aggiunto sinistro rende abeliano ogni gruppo nel modo migliore. Questa sezione studia aggiunzioni di questo tipo.

::: definition def:adj-reflective (Sottocategoria riflessiva)
Sia $\mathcal{A}$ una sottocategoria piena di una categoria $\mathcal{C}$, con il funtore inclusione $I \colon \mathcal{A} \to \mathcal{C}$. Allora $\mathcal{A}$ è una **sottocategoria riflessiva** di $\mathcal{C}$ quando $I$ ha un aggiunto sinistro $R \colon \mathcal{C} \to \mathcal{A}$. Chiamiamo $R(X)$ il riflesso di $X$ in $\mathcal{A}$.
:::

::: lean def:adj-reflective
:::

Per il @thm:adj-universal-arrows, $\mathcal{A}$ è riflessiva esattamente quando ogni oggetto $X$ di $\mathcal{C}$ ha un morfismo $\eta_X \colon X \to R(X)$ verso un oggetto di $\mathcal{A}$ con questa proprietà: ogni morfismo da $X$ a un oggetto di $\mathcal{A}$ si fattorizza attraverso $\eta_X$ in un unico modo. Il teorema seguente mostra che il riflesso non cambia gli oggetti di $\mathcal{A}$. Vale per ogni aggiunzione il cui aggiunto destro sia pienamente fedele.

::: theorem thm:adj-reflective (Aggiunti pienamente fedeli)
Sia $F \dashv G$ un'aggiunzione, con $F \colon \mathcal{C} \to \mathcal{D}$, unità $\eta$ e counità $\varepsilon$.

1. $G$ è pienamente fedele esattamente quando ogni $\varepsilon_Y$ è un isomorfismo.
2. $F$ è pienamente fedele esattamente quando ogni $\eta_X$ è un isomorfismo.
:::

::: proof
1. Siano $Y$ e $Y'$ oggetti di $\mathcal{D}$, e sia $b \colon Y \to Y'$. La counità è $\varepsilon_Y = \varphi^{-1}(1_{G(Y)})$. Poniamo $u = 1$, $h = \varepsilon_Y$ e $k = b$ nell'@eq:adj-natural:
$$ \varphi(b \circ \varepsilon_Y) = G(b) \circ \varphi(\varepsilon_Y) = G(b) . $$
Quindi l'applicazione $b \mapsto G(b)$ da $\mathcal{D}(Y, Y')$ a $\mathcal{C}(G(Y), G(Y'))$ è l'applicazione $\varepsilon_Y^\ast \colon b \mapsto b \circ \varepsilon_Y$, seguita dalla biiezione $\varphi$. Quindi $G$ è pienamente fedele esattamente quando $\varepsilon_Y^\ast \colon \mathcal{D}(Y, Y') \to \mathcal{D}(F(G(Y)), Y')$ è una biiezione per ogni $Y$ e $Y'$. Se $\varepsilon_Y$ è un isomorfismo, allora la composizione con $\varepsilon_Y^{-1}$ è l'inversa di $\varepsilon_Y^\ast$. Viceversa, supponiamo che ogni $\varepsilon_Y^\ast$ sia una biiezione. Con $Y' = F(G(Y))$ esiste un $s \colon Y \to F(G(Y))$ tale che $s \circ \varepsilon_Y = 1_{F(G(Y))}$. Allora $(\varepsilon_Y \circ s) \circ \varepsilon_Y = \varepsilon_Y = 1_Y \circ \varepsilon_Y$, e poiché $\varepsilon_Y^\ast$ è iniettiva per $Y' = Y$, si ha $\varepsilon_Y \circ s = 1_Y$. Quindi $\varepsilon_Y$ è un isomorfismo con inverso $s$.
2. Sia $a \colon X \to X'$ in $\mathcal{C}$. L'unità è $\eta_{X'} = \varphi(1_{F(X')})$. Poniamo $k = 1$, $f = \eta_{X'}$ e $u = a$ nell'@eq:adj-natural-inverse: $\varphi^{-1}(\eta_{X'} \circ a) = F(a)$. Quindi $a \mapsto F(a)$ è l'applicazione $a \mapsto \eta_{X'} \circ a$, seguita dalla biiezione $\varphi^{-1}$. Come nel punto 1, queste applicazioni sono biiezioni per ogni $X$ e $X'$ esattamente quando ogni $\eta_{X'}$ è un isomorfismo.
:::

::: lean thm:adj-reflective
:::

Per una sottocategoria riflessiva, il @thm:adj-reflective afferma che la counità $\varepsilon_A \colon R(I(A)) \to A$ è un isomorfismo per ogni oggetto $A$ di $\mathcal{A}$. Per la seconda identità triangolare, $I(\varepsilon_A) \circ \eta_{A} = 1_A$, quindi anche $\eta_A$ è un isomorfismo. Un oggetto già in $\mathcal{A}$ è il proprio riflesso.

## Quattro riflessi in algebra e topologia

I gruppi abeliani formano una sottocategoria riflessiva di $\mathsf{Grp}$, con il riflesso $G \mapsto G^{\mathrm{ab}}$ e l'unità $\pi_G$. Nella @prop:adj-abelianization la counità è un isomorfismo, come prevede il @thm:adj-reflective.

I gruppi abeliani privi di torsione formano una sottocategoria riflessiva di $\mathsf{Ab}$. Sia $T(A)$ il [[torsion-subgroup|sottogruppo di torsione]] di un gruppo abeliano $A$, l'insieme degli elementi di ordine finito. Il quoziente $A/T(A)$ è privo di torsione: se $n(a + T(A)) = 0$ con $n \ge 1$, allora $na$ ha ordine finito $m$, quindi $mn a = 0$ e $a \in T(A)$. Un omomorfismo $f \colon A \to B$ verso un gruppo privo di torsione manda un elemento di ordine finito in un elemento di ordine finito, che è $0$. Quindi $f$ è nullo su $T(A)$, e si fattorizza attraverso l'applicazione quoziente $A \to A/T(A)$ in un unico modo. Per esempio, il riflesso di $\mathbb{Z} \oplus \mathbb{Z}/6$ è $\mathbb{Z}$.

Gli spazi di Hausdorff formano una sottocategoria riflessiva $\mathsf{Haus}$ di $\mathsf{Top}$. Il riflesso identifica i punti che nessuna applicazione continua verso uno [[hausdorff-space|spazio di Hausdorff]] può separare.

::: proposition prop:adj-hausdorff (Il riflesso di Hausdorff)
Sia $X$ uno spazio topologico, e sia $E$ l'insieme delle relazioni di equivalenza ${\sim}$ su $X$ tali che lo spazio quoziente $X/{\sim}$ sia uno spazio di Hausdorff. Sia $R$ l'intersezione di tutte le relazioni in $E$, e sia $q \colon X \to X/R$ l'applicazione quoziente. Allora $X/R$ è uno spazio di Hausdorff, e ogni applicazione continua $f \colon X \to H$ verso uno spazio di Hausdorff $H$ è $\bar f \circ q$ per un'unica applicazione continua $\bar f \colon X/R \to H$.
:::

::: proof
Per ${\sim}$ in $E$, l'applicazione quoziente $X \to X/{\sim}$ è costante su ogni classe di $R$, quindi si fattorizza attraverso $q$ mediante un'applicazione continua $X/R \to X/{\sim}$ (@thm:spq-quotient-universal). Insieme queste applicazioni danno un'applicazione continua $j \colon X/R \to \prod_{\sim \in E} X/{\sim}$ (@thm:spq-product-universal). L'applicazione $j$ è iniettiva: se due classi di $R$ hanno la stessa immagine, allora i loro punti sono in relazione per ogni ${\sim}$ in $E$, quindi sono in relazione per $R$. Un prodotto di spazi di Hausdorff è uno spazio di Hausdorff, e uno spazio con un'iniezione continua in uno spazio di Hausdorff è uno spazio di Hausdorff, poiché le controimmagini di aperti disgiunti sono aperti disgiunti. Quindi $X/R$ è uno spazio di Hausdorff.

Sia $f \colon X \to H$ continua, e poniamo $x \sim_f x'$ quando $f(x) = f(x')$. Per il @thm:spq-quotient-universal, $f$ induce un'iniezione continua $X/{\sim_f} \to H$, quindi $X/{\sim_f}$ è uno spazio di Hausdorff, e ${\sim_f}$ è in $E$. Quindi $R \subseteq {\sim_f}$, e $f$ è costante su ogni classe di $R$. Ancora per il @thm:spq-quotient-universal, $f = \bar f \circ q$ per un'unica $\bar f$ continua.
:::

::: lean prop:adj-hausdorff
:::

Il quarto riflesso è la compattificazione di Stone-Čech di G1. Sia $\mathsf{CHaus}$ la sottocategoria piena di $\mathsf{Top}$ degli spazi compatti di Hausdorff. G1 costruisce $\beta X$ per uno spazio completamente regolare, ma la costruzione funziona per ogni spazio.

::: proposition prop:adj-stone-cech (Gli spazi compatti di Hausdorff sono riflessivi)
Sia $X$ uno spazio topologico, sia $J$ l'insieme delle applicazioni continue $X \to [0, 1]$, e sia $e \colon X \to [0, 1]^J$ l'applicazione $e(x) = (u(x))_{u \in J}$. Sia $\beta X$ la chiusura di $e(X)$. Allora $\beta X$ è uno spazio compatto di Hausdorff, e ogni applicazione continua $f \colon X \to K$ verso uno spazio compatto di Hausdorff $K$ è $\bar f \circ e$ per un'unica applicazione continua $\bar f \colon \beta X \to K$. Quindi $\mathsf{CHaus}$ è una sottocategoria riflessiva di $\mathsf{Top}$.
:::

::: proof
Leggi la parte di esistenza della dimostrazione del @thm:tych-stone-cech per questo $X$. Quella dimostrazione usa il fatto che $X$ è completamente regolare solo per mostrare che $e$ è un'immersione. Il resto, la compattezza di $\beta X$, la costruzione di $\bar f = e_K^{-1} \circ \varphi$ e la sua unicità dalla densità di $e(X)$, vale per ogni spazio $X$. Quindi $(\beta X, e)$ è una freccia universale da $X$ all'inclusione $\mathsf{CHaus} \to \mathsf{Top}$, e il @thm:adj-universal-arrows dà l'aggiunto sinistro $\beta$.
:::

::: lean prop:adj-stone-cech
:::

Quando $X$ è completamente regolare, $e$ è un'immersione e $\beta X$ è la [[stone-cech-compactification|compattificazione di Stone-Čech]] di G1. Quando $X$ non lo è, l'unità $e$ può identificare punti. La @fig:adj-stone-cech mostra il caso estremo di uno spazio finito. Uno spazio di Hausdorff finito è discreto, e un'applicazione continua verso uno spazio discreto è costante su ogni [[top-component|componente]] (@thm:tcon-image). Uno spazio finito ha un numero finito di componenti, ciascuna chiusa, quindi ciascuna è anche aperta. Quindi un'applicazione da $X$ a uno spazio compatto di Hausdorff è continua esattamente quando è costante sulle componenti, e il riflesso di uno spazio finito è il suo insieme discreto di componenti.

::: figure fig:adj-stone-cech {fig=f6-adj-stone-cech width=0.85}
L'applicazione universale $X \to \beta X$ e l'estensione di un'applicazione a uno spazio compatto di Hausdorff. A sinistra: l'unità $\eta \colon X \to \beta X$, un'applicazione continua $f$ da $X$ a uno spazio compatto di Hausdorff $K$, e l'unica applicazione continua $\bar f \colon \beta X \to K$, tratteggiata, con $\bar f \circ \eta = f$. A destra: il riflesso di uno spazio finito. Uno spazio di Hausdorff finito è discreto, quindi $\beta X$ è l'insieme delle componenti connesse di $X$, e $\eta$ manda un punto nella sua componente. Qui $X$ ha i punti $1$, $2$, $3$, $4$ e gli aperti generati da $\{1\}$, $\{1, 2\}$, $\{3\}$ e $\{3, 4\}$. Il programma elenca le topologie su al massimo $3$ punti e verifica che quelle di Hausdorff sono discrete. Poi prende ciascuna delle $29$ topologie su $3$ punti e lo spazio $X$ della figura. Per ciascuna, verifica che le applicazioni continue verso uno spazio discreto $K$ con al massimo $3$ punti sono le applicazioni $k \circ \eta$, ciascuna per un'unica applicazione $k$ dalle componenti a $K$.
:::

In questi casi il riflesso è un quoziente di $X$, oppure la chiusura di un'immagine di $X$. Questo è tipico: l'unità di un riflesso impone una proprietà identificando elementi o aggiungendo limiti.

## Una sottocategoria che non è riflessiva

I campi formano una sottocategoria piena $\mathsf{Field}$ di $\mathsf{CRing}$, poiché un omomorfismo di anelli tra campi è un omomorfismo di campi. Questa sottocategoria non è riflessiva. Un riflesso di $\mathbb{Z}$ sarebbe un campo $K$ con un omomorfismo $\mathbb{Z} \to K$ attraverso il quale si fattorizza ogni omomorfismo $\mathbb{Z} \to L$ verso un campo. Poiché $\mathbb{Z}$ è iniziale in $\mathsf{CRing}$, un tale $K$ avrebbe esattamente un omomorfismo verso ogni campo. Come nella @sec:adj-free, $K$ avrebbe allora un omomorfismo sia in $\mathbb{F}_2$ sia in $\mathbb{Q}$, il che non è possibile. Per un dominio d'integrità $D$ il campo delle frazioni è un riflesso di tipo diverso, con gli omomorfismi iniettivi come morfismi (@exr:adj-fractions).

::: check chk:adj-reflective
1. Calcola il riflesso di $\mathbb{Z}/4 \oplus \mathbb{Z}^2 \oplus \mathbb{Q}/\mathbb{Z}$ nei gruppi abeliani privi di torsione.
2. Sia $X = \{1, 2\}$ con gli aperti $\varnothing$, $\{1\}$ e $X$. Calcola il riflesso di Hausdorff di $X$, e il numero di applicazioni continue da $X$ a uno spazio discreto con $3$ punti.
3. Nell'aggiunzione $D \dashv U$ della @prop:adj-discrete-indiscrete, $D$ è pienamente fedele? $U$ lo è? Usa il @thm:adj-reflective.
:::
