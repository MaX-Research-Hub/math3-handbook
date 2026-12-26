---
title: Applicazioni aperte e chiuse
source: content/G1-topology/02-maps-and-homeomorphisms/04-tmap-open-closed.md
source_hash: "1182fe28"
translator: agent
reviewed_by: ""
---

In un'applicazione continua le controimmagini degli aperti sono aperte. Le applicazioni in cui sono aperte le immagini degli aperti formano una seconda classe, diversa dalla prima.

::: definition def:tmap-open-map (Applicazione aperta)
Un'applicazione $f \colon X \to Y$ è una **applicazione aperta** quando $f(U)$ è aperto in $Y$ per ogni insieme aperto $U$ di $X$.
:::

::: lean def:tmap-open-map
:::

::: definition def:tmap-closed-map (Applicazione chiusa)
Un'applicazione $f \colon X \to Y$ è una **applicazione chiusa** quando $f(F)$ è chiuso in $Y$ per ogni insieme chiuso $F$ di $X$.
:::

::: lean def:tmap-closed-map
:::

Le immagini conservano le unioni, $f(\bigcup_i U_i) = \bigcup_i f(U_i)$, quindi $f$ è aperta quando $f(B)$ è aperto per ogni $B$ in una base di $X$. Le immagini però non conservano né le intersezioni né i complementari, ed è per questo che le applicazioni aperte e le applicazioni chiuse sono nozioni diverse, mentre per le controimmagini le due nozioni coincidono.

::: proposition prop:tmap-open-bijection (Biiezioni aperte)
Per una biiezione continua $f \colon X \to Y$ le seguenti condizioni sono equivalenti: $f$ è un omeomorfismo; $f$ è aperta; $f$ è chiusa.
:::

::: proof
L'inversa $g = f^{-1}$ soddisfa $g^{-1}(U) = f(U)$ per ogni $U \subseteq X$. Quindi $g$ è continua esattamente quando $f(U)$ è aperto per ogni $U$ aperto, cioè quando $f$ è aperta. Per il punto (2) del @thm:tmap-equivalent-forms, $g$ è continua esattamente quando $f(F)$ è chiuso per ogni $F$ chiuso, cioè quando $f$ è chiusa.
:::

::: lean prop:tmap-open-bijection
:::

::: example ex:tmap-projection (La proiezione del piano)
Sia $p(x, y) = x$ da $\mathbb{R}^2$ a $\mathbb{R}$. I rettangoli aperti $(a, b) \times (c, d)$ formano una base di $\mathbb{R}^2$, e $p$ manda ognuno di questi nell'intervallo aperto $(a, b)$. Quindi $p$ è aperta. L'iperbole $H = \{ (x, y) : xy = 1 \}$ è chiusa, come controimmagine dell'insieme chiuso $\{ 1 \}$ tramite l'applicazione continua $xy$. La sua immagine $p(H) = \mathbb{R} \setminus \{ 0 \}$ non è chiusa, come nella @fig:tmap-projection. Quindi $p$ non è chiusa.
:::

::: figure fig:tmap-projection {fig=g1-tmap-projection width=0.45}
L'iperbole $xy = 1$ è chiusa nel piano, e la sua proiezione sull'asse $x$ è $\mathbb{R} \setminus \{ 0 \}$, che non è chiuso. Il punto $0$ è un punto di accumulazione dell'immagine ma non le appartiene.
:::

Le tre proprietà sono indipendenti. L'applicazione $x \mapsto x^2$ su $\mathbb{R}$ è continua e chiusa (@exr:tmap-open-closed-examples), ma non è aperta, poiché manda $\mathbb{R}$ sull'intervallo $[0, \infty)$. L'inclusione di $[0, 1]$ in $\mathbb{R}$ è continua e chiusa ma non aperta. L'applicazione identità da $\mathbb{R}$ con la sua topologia usuale a $\mathbb{R}$ con la topologia discreta è aperta e chiusa, poiché ogni insieme del codominio è aperto e chiuso. Non è continua, poiché $\{ 0 \}$ è aperto nel codominio ma non nel dominio.

::: check chk:tmap-open-closed
1. Dimostra che l'applicazione esponenziale $\mathbb{R} \to \mathbb{R}$ è aperta e non chiusa.
2. Sia $f \colon X \to Y$ un'applicazione qualsiasi e $Y$ abbia la topologia discreta. Dimostra che $f$ è aperta e chiusa.
3. Dimostra che la composizione di due applicazioni aperte è aperta.
:::
