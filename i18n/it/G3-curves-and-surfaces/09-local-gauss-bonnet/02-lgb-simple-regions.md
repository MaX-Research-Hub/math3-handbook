---
title: Regioni semplici
source: content/G3-curves-and-surfaces/09-local-gauss-bonnet/02-lgb-simple-regions.md
source_hash: "234a485f"
translator: agent
reviewed_by: ""
---

Il teorema di Gauss-Bonnet locale riguarda una regione di una superficie con per bordo una curva chiusa con punti angolosi. Questa sezione fissa il tipo di regione e gli angoli nei vertici, e porta il teorema della rotazione delle tangenti con angoli (@thm:gpc-hopf-piecewise) dal piano a una carta.

## Poligoni curvilinei

::: definition def:lgb-curvilinear-polygon (Poligono curvilineo)
Sia $S$ una superficie orientata. Un **poligono curvilineo** su $S$ è una curva chiusa continua $\boldsymbol{\alpha} \colon [0, \ell] \to S$ con $\boldsymbol{\alpha}(s) \ne \boldsymbol{\alpha}(s')$ per $0 \le s < s' < \ell$, insieme a una partizione $0 = s_0 < s_1 < \dots < s_k = \ell$. La restrizione $\boldsymbol{\alpha}_i$ di $\boldsymbol{\alpha}$ a $[s_{i-1}, s_i]$ è di classe $C^2$ con $\lVert \boldsymbol{\alpha}_i' \rVert = 1$, per ogni $i$. I punti $\boldsymbol{\alpha}(s_i)$ sono i suoi [vertici]{.idx} e le curve $\boldsymbol{\alpha}_i$ sono i suoi [lati]{.idx}.
:::

::: lean def:lgb-curvilinear-polygon
:::

Quindi il parametro è la lunghezza d'arco su ogni lato. Nel vertice $\boldsymbol{\alpha}(s_i)$ la curva arriva con il versore tangente $\mathbf{T}_i^- = \boldsymbol{\alpha}_i'(s_i)$ e parte con $\mathbf{T}_i^+ = \boldsymbol{\alpha}_{i+1}'(s_i)$, dove il lato dopo l'ultimo è il primo e $s_k$ sta per $s_0$. Il vertice è una cuspide quando $\mathbf{T}_i^+ = -\mathbf{T}_i^-$.

::: definition def:lgb-exterior-angle (Angolo esterno)
Sia $\boldsymbol{\alpha}(s_i)$ un vertice di un poligono curvilineo che non è una cuspide. L'**angolo esterno di un poligono curvilineo** in questo vertice è il numero $\theta_i \in (-\pi, \pi)$ tale che
$$ \mathbf{T}_i^+ = \cos\theta_i \, \mathbf{T}_i^- + \sin\theta_i \, (\mathbf{N} \times \mathbf{T}_i^-) . $$ {#eq:lgb-exterior-angle}
:::

::: lean def:lgb-exterior-angle
:::

Il numero $\lvert \theta_i \rvert$ è l'angolo tra $\mathbf{T}_i^-$ e $\mathbf{T}_i^+$, e $\theta_i > 0$ quando la curva gira a sinistra nel vertice, verso $\mathbf{N} \times \mathbf{T}_i^-$. Nel piano, con $\mathbf{N} = (0, 0, 1)$, il vettore $\mathbf{N} \times \mathbf{T}$ è $\mathbf{T}$ ruotato di $\pi/2$ in senso antiorario, e $\theta_i$ è l'angolo esterno $\varepsilon_i$ della @sec:gpc-turning-tangents. Un vertice dove la curva non gira ha $\theta_i = 0$, quindi possiamo aggiungere vertici a un poligono senza cambiare le somme qui sotto. Il numero $\pi - \theta_i \in (0, 2\pi)$ è l'[angolo interno]{.idx} nel vertice.

## Regioni semplici in una carta

::: definition def:lgb-simple-region (Regione semplice)
Sia $\mathbf{x} \colon U \to S$ una carta positiva. Sia $\boldsymbol{\beta}$ una curva chiusa in $U$ tale che $\boldsymbol{\alpha} = \mathbf{x} \circ \boldsymbol{\beta}$ sia un poligono curvilineo senza cuspidi. Sia $D$ l'unione di $\boldsymbol{\beta}$ e del suo interno (@thm:jordan-curve), e supponiamo che $D \subseteq U$. Allora $R = \mathbf{x}(D)$ è una **regione semplice** di $S$. Se $\boldsymbol{\beta}$ è percorsa in senso antiorario, cioè con $D$ alla sua sinistra, allora $\boldsymbol{\alpha}$ è il [bordo orientato positivamente]{.idx} di $R$.
:::

La condizione $D \subseteq U$ è importante. Un parallelo della sfera è una curva chiusa nella carta dell'@ex:lgb-latitude, ma la calotta a nord contiene il polo nord, che questa carta omette. La calotta è comunque una regione semplice, in un'altra carta. La carta stereografica della @prop:rsf-stereographic dal polo sud contiene tutta la calotta, e l'interno del parallelo in questa carta è un disco.

Poiché $\mathbf{x}$ è positiva, il suo differenziale manda una base positiva di $\mathbb{R}^2$ in una base $\mathbf{w}_1, \mathbf{w}_2$ del piano tangente con $(\mathbf{w}_1 \times \mathbf{w}_2) \cdot \mathbf{N} > 0$. Quindi se $\boldsymbol{\alpha}$ è il bordo orientato positivamente di $R$, il vettore $\mathbf{N} \times \boldsymbol{\alpha}'$ punta verso l'interno di $R$: vista dal lato verso cui punta $\mathbf{N}$, la regione sta alla sinistra del suo bordo. La @fig:lgb-polygon mostra una regione semplice con quattro vertici.

::: figure fig:lgb-polygon {fig=g3-lgb-polygon width=1.0}
(a) Una curva chiusa $\boldsymbol{\beta}$ con quattro punti angolosi nel dominio $U$ di una carta, percorsa in senso antiorario. (b) La sua immagine $\boldsymbol{\alpha} = \mathbf{x} \circ \boldsymbol{\beta}$ sulla superficie $z = \frac14(u^2 - v^2)$, un poligono curvilineo che delimita una regione semplice. In ogni vertice le frecce danno $\mathbf{T}_i^-$ e $\mathbf{T}_i^+$, e l'arco segna l'angolo esterno $\theta_i$.
:::

## La rotazione delle tangenti in una carta

Sia $\boldsymbol{\alpha}$ il bordo orientato positivamente di una regione semplice, con il riferimento $\mathbf{e}_1$, $\mathbf{e}_2$ della carta. Su ogni lato $\boldsymbol{\alpha}_i$ sia $\varphi_i$ un angolo di $\boldsymbol{\alpha}_i'$ rispetto a $\mathbf{e}_1$, come nella @sec:lgb-angles. Allora $\varphi_i(s_i) - \varphi_i(s_{i-1})$ è l'angolo di cui la tangente ruota rispetto al riferimento lungo il lato.

::: theorem thm:lgb-turning-tangents-patch (La rotazione delle tangenti in una carta)
Sia $\boldsymbol{\alpha}$ il bordo orientato positivamente di una regione semplice in una carta positiva, con gli angoli esterni $\theta_1, \dots, \theta_k$ e gli angoli $\varphi_i$ dei suoi lati rispetto a $\mathbf{e}_1$. Allora
$$ \sum_{i=1}^{k} \big( \varphi_i(s_i) - \varphi_i(s_{i-1}) \big) + \sum_{i=1}^{k} \theta_i = 2\pi . $$ {#eq:lgb-turning}
:::

::: proof
L'idea è deformare la prima forma fondamentale della carta nel prodotto scalare del piano, dove vale il @thm:gpc-hopf-piecewise, e seguire il primo membro dell'@eq:lgb-turning durante la deformazione.

Per $0 \le \tau \le 1$ e $(u, v) \in U$ sia $g_\tau$ il prodotto scalare su $\mathbb{R}^2$ con matrice
$$ (1 - \tau) \begin{pmatrix} 1 & 0 \\ 0 & 1 \end{pmatrix} + \tau \begin{pmatrix} E & F \\ F & G \end{pmatrix} . $$
È definito positivo, poiché tutte e due le matrici lo sono. Sia $\mathbf{f}_1$ il multiplo di $(1, 0)$ di lunghezza $1$ rispetto a $g_\tau$. Sia $\mathbf{f}_2$ il vettore di lunghezza $1$ rispetto a $g_\tau$ ortogonale a $\mathbf{f}_1$ rispetto a $g_\tau$ tale che $\mathbf{f}_1$, $\mathbf{f}_2$ formino una base positiva di $\mathbb{R}^2$. Questi vettori dipendono in modo continuo da $\tau$ e da $(u, v)$. Misuriamo la velocità di $\boldsymbol{\beta}$ in questo riferimento: sul lato $i$ sia
$$ \mathbf{c}_i(\tau, s) = \frac{\big( g_\tau(\boldsymbol{\beta}', \mathbf{f}_1), \ g_\tau(\boldsymbol{\beta}', \mathbf{f}_2) \big)}{\sqrt{g_\tau(\boldsymbol{\beta}', \boldsymbol{\beta}')}} \in S^1 , $$
con $\mathbf{f}_1$, $\mathbf{f}_2$ e $g_\tau$ valutati in $\boldsymbol{\beta}(s)$ e $\boldsymbol{\beta}' = \boldsymbol{\beta}_i'(s)$. Questa funzione è continua sul rettangolo $[0, 1] \times [s_{i-1}, s_i]$, che è compatto e convesso. Per il @thm:gpc-lifting ha una funzione angolo continua $\varphi_i(\tau, s)$. In un vertice sia $\theta_i(\tau) \in (-\pi, \pi)$ l'angolo da $\mathbf{c}_i(\tau, s_i)$ a $\mathbf{c}_{i+1}(\tau, s_i)$. L'angolo è ben definito, poiché i due vettori non sono mai opposti. Infatti sono opposti esattamente quando $\boldsymbol{\beta}_{i+1}'(s_i)$ è un multiplo negativo di $\boldsymbol{\beta}_i'(s_i)$. In questa condizione $\tau$ non compare, e con $\tau = 1$ il vertice sarebbe una cuspide. L'angolo tra due versori non opposti dipende in modo continuo dai due versori, quindi $\theta_i$ è continua. Sia
$$ I(\tau) = \sum_{i=1}^{k} \big( \varphi_i(\tau, s_i) - \varphi_i(\tau, s_{i-1}) \big) + \sum_{i=1}^{k} \theta_i(\tau) . $$
Questa è una funzione continua di $\tau$. Per ogni $\tau$ è un multiplo di $2\pi$. Infatti il numero $\varphi_i(\tau, s_i) + \theta_i(\tau)$ è un angolo di $\mathbf{c}_{i+1}(\tau, s_i)$, quindi differisce da $\varphi_{i+1}(\tau, s_i)$ di un multiplo di $2\pi$. La somma è telescopica e va da un angolo di $\mathbf{c}_1(\tau, 0)$ a un altro angolo dello stesso vettore. Una funzione continua a valori in $2\pi\mathbb{Z}$ su un intervallo è costante, quindi $I(0) = I(1)$.

Per $\tau = 0$ il riferimento è la base canonica, $\mathbf{c}_i$ è il versore tangente di $\boldsymbol{\beta}$ nel piano, e $\theta_i(0)$ è il suo angolo esterno. Quindi $I(0)$ è il primo membro dell'@eq:gpc-hopf-piecewise per $\boldsymbol{\beta}$. Vale $2\pi$, poiché $\boldsymbol{\beta}$ è percorsa in senso antiorario.

Per $\tau = 1$ il prodotto scalare $g_1$ è la prima forma fondamentale, quindi $d\mathbf{x}$ manda $(\mathbb{R}^2, g_1)$ sul piano tangente con il suo prodotto scalare, conservando lunghezze e angoli. Manda $(1, 0)$ in $\mathbf{x}_u$, quindi manda $\mathbf{f}_1$ in $\mathbf{e}_1$. Manda $\mathbf{f}_2$ in un versore ortogonale a $\mathbf{e}_1$, e, poiché la carta è positiva, in quello con $\mathbf{e}_1 \times d\mathbf{x}(\mathbf{f}_2) = \mathbf{N}$, cioè $\mathbf{e}_2$. Quindi $\mathbf{c}_i(1, s) = (\boldsymbol{\alpha}' \cdot \mathbf{e}_1, \ \boldsymbol{\alpha}' \cdot \mathbf{e}_2)$, e le sue funzioni angolo sono gli angoli $\varphi_i$ del teorema. Nel riferimento $\mathbf{e}_1$, $\mathbf{e}_2$ l'applicazione $\mathbf{T} \mapsto \mathbf{N} \times \mathbf{T}$ è la rotazione di $\pi/2$, quindi $\theta_i(1)$ è l'angolo esterno della @def:lgb-exterior-angle. Quindi $I(1)$ è il primo membro dell'@eq:lgb-turning, e coincide con $I(0) = 2\pi$.
:::

La dimostrazione usa solo la prima forma fondamentale, con i prodotti scalari $g_\tau$. Quindi il teorema è un enunciato sugli angoli della superficie: la rotazione della tangente rispetto a un riferimento e gli angoli esterni hanno somma $2\pi$, comunque sia curva la superficie.

::: check chk:lgb-simple-regions
1. Un quadrato del piano viene percorso in senso orario. Quali sono i suoi angoli esterni e quanto vale il primo membro dell'@eq:lgb-turning?
2. Perché l'equatore della sfera, con la carta dell'@ex:lgb-latitude, non è il bordo di una regione semplice in quella carta?
3. Un poligono curvilineo ha tre vertici con angoli interni $\frac{\pi}{2}$, $\frac{\pi}{2}$ e $\frac{\pi}{3}$. Trova i suoi angoli esterni.
:::
