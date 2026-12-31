---
title: Esercizi
source: content/G13-schemes/06-separated-and-proper/exercises.md
source_hash: "a3f310f5"
translator: agent
reviewed_by: ""
---

::: exercise exr:vlc-limits {level=1}
Trova i limiti di $(t^2 : t : 1)$ e $(1/t : 1/t^2 : 1)$ in $\mathbb{P}^2$ per $t = 0$ e per $t = \infty$.
:::

::: exercise exr:vlc-reduction {level=1}
Riduci il punto $(6 : 10 : 15)$ di $\mathbb{P}^2(\mathbb{Q})$ modulo $2$, $3$ e $5$. Poi trova un punto con le riduzioni $(1 : 1 : 0)$ modulo $2$ e $(0 : 1 : 1)$ modulo $3$.
:::

::: exercise exr:vlc-diagonal-line {level=1}
1. Trova l'ideale della diagonale di $\mathbb{A}^1_k$ in $\mathbb{A}^1_k \times_k \mathbb{A}^1_k = \operatorname{Spec} k[x, y]$.
2. Sia $k = \mathbb{R}$ e sia $P$ il punto $(x^2 + 1)$ di $\mathbb{A}^1_{\mathbb{R}}$. Trova tutti i punti del prodotto che stanno sopra la coppia $(P, P)$. Quali di essi appartengono alla diagonale?
:::

::: exercise exr:vlc-closed-immersion {level=1}
Dimostra dalla @def:vlc-proper che un'immersione chiusa è propria. Quando un'immersione aperta è propria?
:::

::: exercise exr:vlc-composition {level=2}
Siano $f : X \to Y$ e $g : Y \to Z$ separati. Dimostra che $g \circ f$ è separato. Scrivi la diagonale di $X$ su $Z$ come composizione di due morfismi.
:::

::: exercise exr:vlc-two-planes {level=2}
Incolla due copie $U_1$ e $U_2$ di $\mathbb{A}^2_k$ lungo i complementari delle origini mediante l'identità. Sia $X$ il risultato.

1. Dimostra che $U_1 \cap U_2$ non è affine e che $X$ non è separato su $k$.
2. Trova un diagramma valutativo per $X \to \operatorname{Spec} k$ con due sollevamenti.
3. Il morfismo $X \to \operatorname{Spec} k$ è quasiseparato?
:::

::: exercise exr:vlc-open-point {level=2}
Sia $R$ un anello di valutazione discreta con campo delle frazioni $K$. Dimostra che $\operatorname{Spec} K \to \operatorname{Spec} R$ è di tipo finito e quasifinito, e che non è proprio. È di tipo finito per ogni anello di valutazione $R$?
:::

::: exercise exr:vlc-proper-affine {level=2}
Sia $A$ un anello tale che $\operatorname{Spec} A$ sia proprio su un campo $k$. Dimostra che $A$ ha dimensione finita su $k$. Considera l'immagine di $\operatorname{Spec} A$ in $\mathbb{P}^1_k$ mediante un elemento $a \in A$.
:::

::: exercise exr:vlc-image {level=2}
Sia $X$ proprio su $S$, sia $Y$ separato su $S$ e sia $u : X \to Y$ un $S$-morfismo.

1. Dimostra con il criterio valutativo che $u(X)$ è chiuso. Usa il @thm:vlc-closed-image e non la @prop:vlc-image.
2. Sia $S = \operatorname{Spec} k$ e sia $Y$ affine e di tipo finito su $k$. Dimostra che $u(X)$ è un insieme finito.
:::

::: exercise exr:vlc-cancel {level=3}
Siano $f : X \to Y$ e $g : Y \to Z$ morfismi tali che $g \circ f$ sia proprio e $g$ separato. Dimostra che $f$ è proprio. Poi dai un esempio con $g \circ f$ proprio, $g$ non separato e $f$ non proprio.
:::

::: exercise exr:vlc-g7 {level=3}
Sia $k$ algebricamente chiuso.

1. Dimostra la @prop:vlc-g7. Prima dimostra che $(Y \times_k Y)_0$ è il prodotto della prevarietà $Y_0$ con se stessa, con gli stessi chiusi.
2. Sia $Y$ ridotto e proprio su $k$. Dimostra che $Y_0$ è una varietà completa.
:::

::: exercise exr:vlc-dvr-not-enough {level=3}
Sia $V$ l'unione degli anelli $k[x^{1/n}]_{(x^{1/n})}$ per $n \ge 1$, dentro l'unione $K$ dei campi $k(x^{1/n})$.

1. Dimostra che $V$ è un anello di valutazione con gruppo dei valori $\mathbb{Q}$, e che $j : \operatorname{Spec} K \to \operatorname{Spec} V$ è un'immersione aperta di tipo finito.
2. Dimostra che ogni diagramma valutativo per $j$ con un anello di valutazione discreta ha esattamente un sollevamento.
3. Dimostra che $j$ non è proprio. Nella @sec:vlc-valuative-proper abbiamo detto che gli anelli di valutazione discreta sono sufficienti su una base buona. Quale ipotesi di questo enunciato non vale?
:::

::: exercise exr:vlc-plane {level=3}
Dimostra che il morfismo $(x : y) : \mathbb{A}^2_k \setminus \{0\} \to \mathbb{P}^1_k$ non si estende a $\mathbb{A}^2_k$. In quale passo della dimostrazione del @thm:vlc-extend si blocca?
:::

::: exercise exr:vlc-valuations {level=3}
Dimostra che l'applicazione $x \mapsto \mathcal{O}_{\mathbb{P}^1_k, x}$ è una biiezione dai punti di $\mathbb{P}^1_k$ agli anelli di valutazione di $k(t)$ che contengono $k$. Qui $k(t)$ stesso conta come anello di valutazione. Quale punto dà $k(t)$?
:::

::: exercise exr:vlc-curves-isomorphic {level=3}
Siano $C$ e $C'$ curve normali proprie su $k$, con campi delle funzioni isomorfi su $k$. Dimostra che $C$ e $C'$ sono isomorfe su $k$.
:::

::: exercise exr:vlc-quasi-finite {level=4 source=grothendieck1966}
Sia $Y$ uno schema noetheriano e $f : X \to Y$ un morfismo proprio e quasifinito. Dimostra con il @thm:mph-zariski che $f$ è finito. Dai un esempio di morfismo quasifinito, suriettivo e separato ma non finito.
:::

::: exercise exr:vlc-random {level=2 compute=true}
Scrivi un programma che trova un vettore di interi senza fattore comune per un punto di $\mathbb{P}^n(\mathbb{Q})$. Per $100$ punti casuali di $\mathbb{P}^3(\mathbb{Q})$ e per tutti i primi minori di $30$, riduci questo vettore e confrontalo con il risultato dell'@alg:vlc-reduce. Perché devi confrontare punti e non vettori?
:::

::: exercise exr:vlc-lean {level=2 lean=true}
Enuncia e dimostra in Lean che un'immersione chiusa di schemi è propria. Non usare un'istanza per i morfismi propri: dai le tre parti della definizione.
:::

::: lean exr:vlc-lean
:::

## Approfondimenti

1. Spiega a un amico perché «ogni successione ha al più un limite» e «la diagonale è chiusa» dicono la stessa cosa per uno spazio metrico. Che cosa prende il posto della successione per gli schemi?
2. Un numero razionale ha un denominatore, ma un punto razionale di $\mathbb{P}^1$ è un punto intero. Come possono essere vere entrambe le cose?
3. Quali proprietà di una varietà compatta ha uno schema proprio su un campo? Quale immagine intuitiva di un insieme compatto qui non funziona?

Progetto: scegli un punto razionale di $\mathbb{P}^2(\mathbb{Q})$ e una cubica piana su $\mathbb{Z}$ passante per esso. Riduci il punto e la curva modulo i primi minori di $30$, e segna i primi per cui il punto ridotto è singolare sulla curva ridotta.
