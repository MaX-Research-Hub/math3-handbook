---
title: Spazi a classi laterali
source: content/G12-lie-groups/03-closed-subgroups/04-gsub-quotients.md
source_hash: "9081ac02"
translator: agent
reviewed_by: ""
---

Sia $H$ un sottogruppo di un gruppo di Lie $G$ e sia $\pi \colon G \to G/H$, $\pi(g) = gH$, l'applicazione nell'insieme delle [[coset|classi laterali]]. Dotiamo $G/H$ della topologia quoziente: un insieme $V \subseteq G/H$ è aperto esattamente quando $\pi^{-1}(V)$ è aperto. Allora $\pi$ è un'applicazione aperta. Infatti se $U \subseteq G$ è aperto, allora $\pi^{-1}(\pi(U)) = UH$ è unione degli insiemi aperti $Uh$.

::: example ex:gsub-rq (Un quoziente che non è uno spazio di Hausdorff)
Sia $G = \mathbb{R}$ e $H = \mathbb{Q}$. Un aperto non vuoto $V$ di $\mathbb{R}/\mathbb{Q}$ ha un controimmagine che contiene un intervallo. Questa controimmagine è un'unione di classi laterali $x + \mathbb{Q}$, e ogni classe laterale incontra l'intervallo. Quindi $V$ è tutto lo spazio. Due punti distinti non hanno intorni disgiunti, e $\mathbb{R}/\mathbb{Q}$ non è uno spazio di Hausdorff. Ha tanti punti quanti $\mathbb{R}$.
:::

## Il teorema

::: theorem thm:gsub-quotient (La varietà quoziente) {lean="none: Mathlib has no smooth structure on the quotient G/H"}
Sia $H$ un sottogruppo chiuso di un gruppo di Lie $G$.

1. $G/H$ è uno spazio di Hausdorff e ammette esattamente una struttura liscia per cui $\pi \colon G \to G/H$ è una [[submersion|submersione]]. La sua dimensione è $\dim G - \dim H$.
2. L'azione $G \times G/H \to G/H$, $(g, xH) \mapsto gxH$, è liscia e transitiva.
3. $d\pi_e$ è suriettiva con nucleo $\mathfrak{h}$. Quindi $T_{eH}(G/H) = \mathfrak{g}/\mathfrak{h}$.
:::

::: proof
*La topologia.* Le immagini di una base numerabile di $G$ formano una base numerabile di $G/H$, poiché $\pi$ è aperta. Sia $xH \ne yH$. L'insieme $\{ (a, b) \in G \times G : a^{-1}b \in H \}$ è chiuso perché $H$ è chiuso, e $(x, y)$ non vi appartiene. Quindi esistono aperti $A \ni x$ e $B \ni y$ tali che $a^{-1}b \notin H$ per $a \in A$, $b \in B$. Allora $\pi(A)$ e $\pi(B)$ sono aperti e disgiunti.

*Una fetta.* Prendi $\mathfrak{m}$, $\Phi$ e $W$ dalla dimostrazione del @thm:gsub-closed-subgroup. Quindi $\Phi(Y, X) = \exp Y\exp X$ è un diffeomorfismo di $U_{\mathfrak{m}} \times U_{\mathfrak{h}}$ su $W$, e $H \cap W = \exp U_{\mathfrak{h}}$. Sia $V \subseteq U_{\mathfrak{m}}$ una palla attorno a $0$ abbastanza piccola che $\exp(-Y')\exp Y \in W$ per $Y, Y' \in V$. Affermazione:
$$ \Psi \colon V \times H \to G , \qquad \Psi(Y, h) = (\exp Y)h $$ {#eq:gsub-tube}
è un diffeomorfismo su un aperto di $G$.

È iniettiva. Sia $(\exp Y)h = (\exp Y')h'$. Allora $\exp(-Y')\exp Y = h'h^{-1}$ sta in $H \cap W$, quindi è $\exp X$ con $X \in U_{\mathfrak{h}}$. Quindi $\Phi(Y, 0) = \exp Y = \exp Y'\exp X = \Phi(Y', X)$. Poiché $\Phi$ è iniettiva, $Y = Y'$ e $X = 0$, e allora $h = h'$. Il differenziale di $\Psi$ è invertibile nei punti $(Y, e)$, perché lì $\Psi$ coincide con $\Phi$ nelle coordinate $h = \exp X$. Poiché $\Psi(Y, hh') = \Psi(Y, h)h'$, è invertibile in tutti i punti. Un'applicazione iniettiva con differenziali invertibili è un diffeomorfismo su un aperto.

*Carte.* Per $g \in G$ sia $\varphi_g \colon V \to G/H$, $\varphi_g(Y) = g(\exp Y)H$. È continua. È iniettiva, poiché $\Psi$ lo è. Se $V' \subseteq V$ è aperto, allora $\varphi_g(V') = \pi(g\Psi(V' \times H))$ è aperto. Quindi $\varphi_g$ è un omeomorfismo su un aperto $N_g$ che contiene $gH$. Per $x \in \pi^{-1}(N_g) = g\Psi(V \times H)$ sia $\sigma_g(x) \in V$ la prima componente di $\Psi^{-1}(g^{-1}x)$. Questa è un'applicazione liscia, e
$$ \varphi_g^{-1}(xH) = \sigma_g(x) . $$ {#eq:gsub-chart}
Quindi il cambio di carte è $\varphi_{g'}^{-1}\varphi_g(Y) = \sigma_{g'}(g\exp Y)$, che è liscia. Le carte $\varphi_g^{-1}$ formano un atlante liscio di dimensione $\dim \mathfrak{m} = \dim G - \dim H$. In queste carte $\pi$ è $\sigma_g$, un diffeomorfismo seguito da una proiezione. Quindi $\pi$ è una submersione.

*Unicità.* Supponi che $\pi$ sia una submersione per due strutture lisce. L'identità dalla prima alla seconda, composta con $\pi$, è $\pi$, che è liscia. Quindi l'identità è liscia per il @cor:sie-characteristic. Lo stesso vale per la sua inversa.

*Parti 2 e 3.* L'applicazione $\mathrm{id} \times \pi \colon G \times G \to G \times G/H$ è una submersione suriettiva. L'azione composta con essa è $(g, x) \mapsto \pi(gx)$, che è liscia. Quindi l'azione è liscia per il @cor:sie-characteristic. È transitiva, poiché $g(eH) = gH$. Infine, $d\pi_e$ è suriettiva e è $0$ su $\mathfrak{h}$ perché $\pi$ è costante su $H$. Le dimensioni mostrano che il nucleo è $\mathfrak{h}$.
:::

La varietà $G/H$ è chiamata **spazio a classi laterali di un gruppo di Lie**. L'insieme $\exp V$ è una fetta trasversale alle classi laterali (@fig:gsub-slice). Deve essere piccola. Nella figura un segmento trasversale a $H$ più lungo di $1/\sqrt{13}$ incontra qualche classe laterale due volte. Un'applicazione $f$ da $G/H$ a una varietà è liscia esattamente quando $f \circ \pi$ è liscia su $G$, per il @cor:sie-characteristic.

::: figure fig:gsub-slice {fig=g12-gsub-slice width=1.0}
Una fetta per $G = T^2$ e $H = L_{2/3}$. (a) La fetta $\exp V$ è il segmento spesso. Attraversa ogni classe laterale una volta vicino a $H$, quindi $V \times H$ è una striscia sul toro. (b) In $G/H$, una circonferenza, ogni classe laterale è un punto, e la fetta è un arco. È una carta attorno al punto $eH$.
:::

## Gruppi quoziente

::: corollary cor:gsub-quotient-group (Gruppi quoziente e omomorfismi) {lean="none: the proof needs the smooth structure on the quotient G/H, which Mathlib does not have"}
Sia $G$ un gruppo di Lie e $N$ un sottogruppo normale chiuso.

1. $G/N$ è un gruppo di Lie. L'algebra di Lie $\mathfrak{n}$ di $N$ è un ideale di $\mathfrak{g}$, e l'algebra di Lie di $G/N$ è $\mathfrak{g}/\mathfrak{n}$.
2. Sia $F \colon G \to G'$ un omomorfismo di gruppi di Lie. Allora $G/\ker F$ è isomorfo all'immagine $F(G)$, un sottogruppo di Lie di $G'$. Se $F$ è suriettiva e $G$ ha una base numerabile, allora $G/\ker F \cong G'$.
3. Sia $H$ un sottogruppo chiuso con base numerabile, tale che $HN$ sia chiuso. Allora $H/(H \cap N) \cong HN/N$.
4. Sia $M \supseteq N$ un sottogruppo normale chiuso di $G$, dove $G$ ha una base numerabile. Allora $(G/N)/(M/N) \cong G/M$.
:::

::: proof
1\. Il prodotto di $G/N$ composto con la submersione suriettiva $\pi \times \pi$ è $(x, y) \mapsto \pi(xy)$, che è liscia. Quindi il prodotto è liscio per il @cor:sie-characteristic, e allo stesso modo l'inverso. Ora $\pi$ è un omomorfismo di gruppi di Lie, e $d\pi_e$ è un omomorfismo di algebre di Lie. È suriettivo con nucleo $\mathfrak{n}$, quindi $\mathfrak{n}$ è un ideale e $\mathfrak{g}/\mathfrak{n}$ è l'algebra di Lie di $G/N$.

2\. Sia $N = \ker F$, che è chiuso. L'applicazione $\bar F \colon G/N \to G'$, $gN \mapsto F(g)$, è ben definita e iniettiva, e $\bar F \circ \pi = F$ è liscio. Quindi $\bar F$ è un omomorfismo iniettivo di gruppi di Lie, e la sua immagine è un sottogruppo di Lie. Se $F$ è suriettiva, allora $\bar F$ è biiettiva, e si applica il @cor:gliea-bijective.

3\. Il gruppo $HN$ è chiuso, quindi è un gruppo di Lie con il sottogruppo normale chiuso $N$. Ogni classe laterale in $HN/N$ ha la forma $hN$. Quindi l'omomorfismo $H \to HN/N$, $h \mapsto hN$, è suriettivo. Il suo nucleo è $H \cap N$. Usa la parte 2.

4\. L'omomorfismo $G/N \to G/M$, $gN \mapsto gM$, è liscio e suriettivo, con nucleo $M/N$. Usa la parte 2.
:::

::: example ex:gsub-quotients (Tre quozienti)
L'omomorfismo $t \mapsto e^{2\pi it}$ dà $\mathbb{R}/\mathbb{Z} \cong U(1)$. Il determinante $U(n) \to U(1)$ dà $U(n)/SU(n) \cong U(1)$. L'omomorfismo del @thm:lgp-su2-so3 da $SU(2)$ su $SO(3)$ dà $SU(2)/\{\pm I\} \cong SO(3)$.
:::

::: pitfall pit:gsub-hn
Attenzione: nella parte 3 l'insieme $HN$ non è necessariamente chiuso. In $\mathbb{R}$ sia $H = \mathbb{Z}$ e $N = \sqrt 2 \, \mathbb{Z}$. Tutti e due sono chiusi, ma $H + N$ è denso e numerabile. Se uno tra $H$ e $N$ è compatto, allora $HN$ è chiuso.
:::

::: check chk:gsub-quotients
1. Quali sono i punti e la dimensione di $GL(n, \mathbb{R})/SL(n, \mathbb{R})$? Nome il gruppo.
2. Sia $H$ aperto in $G$. Descrivi la varietà $G/H$.
3. Quale omomorfismo mostra che $\mathbb{C}^*/\{ z : |z| = 1 \}$ è isomorfo a $\mathbb{R}_{>0}$?
:::
