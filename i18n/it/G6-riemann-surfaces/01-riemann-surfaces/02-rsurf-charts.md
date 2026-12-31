---
title: Carte e strutture complesse
source: content/G6-riemann-surfaces/01-riemann-surfaces/02-rsurf-charts.md
source_hash: "e0cf4318"
translator: agent
reviewed_by: ""
---

Una superficie di Riemann è uno spazio che assomiglia a un insieme aperto di $\mathbb{C}$ intorno a ogni punto, in modo che la parola «olomorfa» abbia senso nello spazio. G4 ha costruito varietà lisce a partire da carte le cui applicazioni di transizione sono lisce. Qui le applicazioni di transizione sono olomorfe, e funzionano gli stessi ragionamenti.

## Carte e atlanti

::: definition def:rsurf-complex-chart (Carta complessa)
Sia $X$ uno spazio topologico. Una **carta complessa** su $X$ è un omeomorfismo $\varphi \colon U \to V$ di un insieme aperto $U \subseteq X$ su un insieme aperto $V \subseteq \mathbb{C}$. Due carte complesse $\varphi_1 \colon U_1 \to V_1$ e $\varphi_2 \colon U_2 \to V_2$ sono compatibili se $U_1 \cap U_2$ è vuoto oppure se l'[[transition-map|applicazione di transizione]]
$$ \varphi_{2} \circ \varphi_1^{-1} \colon \varphi_1(U_1 \cap U_2) \to \varphi_2(U_1 \cap U_2) $$ {#eq:rsurf-transition}
è olomorfa.
:::

::: lean def:rsurf-complex-chart
:::

L'applicazione di transizione è una biiezione tra insiemi aperti di $\mathbb{C}$. Se è olomorfa, è univalente, quindi la sua inversa $\varphi_1 \circ \varphi_2^{-1}$ è olomorfa per il @thm:argp-inverse. Quindi la compatibilità è simmetrica, e le applicazioni di transizione di carte compatibili sono olomorfe con derivata non nulla. La @fig:rsurf-charts mostra due carte compatibili.

::: figure fig:rsurf-charts {fig=g6-rsurf-charts width=0.85}
Due carte $\varphi_1$ e $\varphi_2$ su una superficie $X$, con domini sovrapposti $U_1$ e $U_2$. L'intersezione viene mandata negli insiemi ombreggiati $\varphi_1(U_1 \cap U_2)$ e $\varphi_2(U_1 \cap U_2)$ in due copie di $\mathbb{C}$, e l'applicazione di transizione $\varphi_2 \circ \varphi_1^{-1}$ le mette in relazione.
:::

::: definition def:rsurf-holomorphic-atlas (Atlante olomorfo e struttura complessa)
Un **atlante olomorfo** su $X$ è una famiglia di carte complesse su $X$ i cui domini ricoprono $X$ e che sono a due a due compatibili. Un atlante olomorfo è massimale quando non è contenuto in un atlante olomorfo più grande. Una **struttura complessa** su $X$ è un atlante olomorfo massimale.
:::

::: lean def:rsurf-holomorphic-atlas
:::

Ogni atlante olomorfo $\mathcal{A}$ è contenuto in un unico atlante massimale. È formato da tutte le carte complesse compatibili con ogni carta di $\mathcal{A}$. Due atlanti danno la stessa struttura complessa esattamente quando la loro unione è un atlante olomorfo. Questi sono gli enunciati del @thm:smf-maximal-atlas, e la sua dimostrazione vale anche qui con «olomorfa» al posto di «liscia». L'unico punto da verificare è che le nuove carte siano compatibili tra loro. Siano $\psi_1$ e $\psi_2$ compatibili con tutte le carte di $\mathcal{A}$, e sia $x$ in tutti e due i domini. Prendi una carta $\varphi$ di $\mathcal{A}$ in $x$. Vicino a $\psi_1(x)$ si ha $\psi_2 \circ \psi_1^{-1} = (\psi_2 \circ \varphi^{-1}) \circ (\varphi \circ \psi_1^{-1})$, una composizione di applicazioni olomorfe. L'olomorfia è una proprietà locale, quindi $\psi_2 \circ \psi_1^{-1}$ è olomorfa.

Quindi una struttura complessa è data in pratica da un atlante, spesso con due o tre carte, e noi chiamiamo la struttura con il nome di quell'atlante. Una carta della struttura è una coordinata locale. Una carta $\varphi$ con $\varphi(p) = 0$ è centrata in $p$, e spesso scriviamo $z$ sia per $\varphi$ sia per i suoi valori.

## Superfici di Riemann

::: definition def:rsurf-riemann-surface (Superficie di Riemann)
Una **superficie di Riemann** è uno spazio [[hausdorff-space|di Hausdorff]] connesso $X$ con base numerabile, insieme a una struttura complessa su $X$.
:::

::: lean def:rsurf-riemann-surface
:::

Il piano $\mathbb{C}$ con l'atlante $\{ \mathrm{id} \}$ è una superficie di Riemann. Lo è anche ogni insieme aperto connesso di $\mathbb{C}$, con l'unica carta data dall'inclusione. L'atlante $\{ \bar{z} \}$ sull'insieme $\mathbb{C}$ dà una seconda struttura complessa, poiché $\bar{z}$ non è una funzione olomorfa di $z$. Ma la coniugazione $z \mapsto \bar z$ porta una struttura nell'altra, quindi le due superfici sono la stessa a meno di dare altri nomi ai punti. La Sezione 1.5 precisa questa frase.

La condizione di Hausdorff non è automatica. Prendi due copie di $\mathbb{C}$ e incollale con l'identità su $\mathbb{C} \setminus \{ 0 \}$. Il quoziente ha due origini senza intorni disgiunti, e le due copie di $\mathbb{C}$ danno un atlante olomorfo. La connessione è una questione di convenzione. Uno spazio con struttura complessa è unione di componenti connesse aperte, ognuna delle quali è una superficie di Riemann se è di Hausdorff con base numerabile.

::: proposition prop:rsurf-orientable (Le superfici di Riemann sono superfici orientabili) {lean="none: Mathlib has orientations of vector spaces only, not of manifolds"}
Sia $X$ una superficie di Riemann. Leggi ogni carta complessa come un'applicazione in $\mathbb{R}^2$. Allora le carte di $X$ formano un atlante liscio, quindi $X$ è una varietà liscia di dimensione $2$. Ogni applicazione di transizione ha determinante jacobiano positivo, quindi l'atlante è un [[oriented-atlas|atlante orientato]] e $X$ è orientabile.
:::

::: proof
Per definizione, $X$ è una varietà topologica di dimensione $2$. Una funzione olomorfa è liscia come applicazione di insiemi aperti di $\mathbb{R}^2$, quindi le carte sono compatibili in senso liscio e formano un atlante liscio (@def:smf-atlas). Sia $f = u + i v$ un'applicazione di transizione. Per le equazioni di Cauchy-Riemann $u_x = v_y$ e $u_y = -v_x$, il suo determinante jacobiano è
$$ \det \begin{pmatrix} u_x & u_y \\ v_x & v_y \end{pmatrix} = u_x v_y - u_y v_x = u_x^2 + v_x^2 = |f'|^2 . $$ {#eq:rsurf-jacobian}
Le applicazioni di transizione hanno $f' \neq 0$, quindi questa quantità è positiva. L'atlante è quindi orientato (@def:stk-oriented-atlas), e definisce un'orientazione nel senso della @def:stk-orientation.
:::

Diamo sempre a una superficie di Riemann l'orientazione della @prop:rsurf-orientable, in cui ogni carta complessa è positiva. Una superficie liscia non orientabile, come il nastro di Möbius o $\mathbb{R}P^2$, non ha struttura complessa.

## La base numerabile

La base numerabile nella @def:rsurf-riemann-surface serve per le partizioni dell'unità nella Parte II. Per le superfici di Riemann non è una condizione aggiuntiva. Radó dimostrò nel 1925 che ogni spazio di Hausdorff connesso con struttura complessa ha una base numerabile [@rado1925]. Qui non lo dimostriamo, e l'@exr:rsurf-rado abbozza una dimostrazione. La struttura complessa conta. La superficie di Prüfer è una superficie liscia connessa e di Hausdorff senza base numerabile, quindi per il teorema di Radó non ha struttura complessa.

::: check chk:rsurf-charts
1. Dimostra che le carte $z$ e $2z + 1$ su $\mathbb{C}$ sono compatibili, e che $z$ e $z|z|$ non lo sono.
2. Sia $f = u + iv$ con $f(z) = z^2$. Calcola il determinante jacobiano di $(u, v)$ in $z = 1 + i$ e confrontalo con $|f'(z)|^2$.
3. Perché una carta compatibile con ogni carta di $\mathcal{A}$ è compatibile con ogni carta dell'atlante massimale di $\mathcal{A}$?
:::
