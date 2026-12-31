---
title: Isomorfismi e la forma reale compatta
source: content/G12-lie-groups/10-compact-classification/04-ccls-compact-form.md
source_hash: "a9a0f106"
translator: agent
reviewed_by: ""
---

La complessa algebra di Lie $\mathfrak{sl}(2, \mathbb{C})$ è la complessificazione di $\mathfrak{su}(2)$ e anche di $\mathfrak{sl}(2, \mathbb{R})$. La prima algebra reale appartiene a un gruppo compatto, la seconda no. Ogni algebra di Lie complessa semisemplice deriva da un gruppo compatto? Sì, per il @cor:ccls-compact-group nella Sezione 10.6. Qui costruiamo la forma compatta a partire dalle radici, con un'applicazione che manda un vettore radice di ogni radice in meno un vettore radice della radice opposta. Per definire questa applicazione serve un teorema che trasforma un isomorfismo di sistemi di radici in un isomorfismo di algebre.

In questa sezione $L$ è un'algebra di Lie complessa semisemplice con una subalgebra torale massimale $H$, il sistema di radici $\Phi$ e una base $\{\alpha_1, \dots, \alpha_\ell\}$. Scegli $e_i \in L_{\alpha_i}$ e $f_i \in L_{-\alpha_i}$ con $[e_i, f_i] = h_i$, dove $h_i$ è la [[coroot|coroot]] di $\alpha_i$ (@thm:rtsp-sl2-of-root).

## Il teorema di isomorfismo

A9 enuncia il teorema seguente e lo deriva dal teorema di Serre, senza dimostrarlo (@thm:dynk-isomorphism). Diamo una dimostrazione che non usa il teorema di Serre.

::: theorem thm:ccls-isomorphism (Teorema di isomorfismo) {lean="none: Mathlib has semisimple Lie algebras and root systems, but not the isomorphism theorem"}
Sia $L'$ una seconda algebra di Lie complessa semisemplice, con $H'$, $\Phi'$, e sia $\varphi \colon \Phi \to \Phi'$ un isomorfismo di sistemi di radici. Allora $\alpha'_i = \varphi(\alpha_i)$ è una base di $\Phi'$. Scegli $e'_i$, $f'_i$ e $h'_i$ per essa nello stesso modo. Esiste esattamente un isomorfismo $g \colon L \to L'$ con $g(e_i) = e'_i$ e $g(f_i) = f'_i$ per ogni $i$. Soddisfa $g(h_i) = h'_i$, $g(H) = H'$ e $g(L_\beta) = L'_{\varphi(\beta)}$ per ogni $\beta \in \Phi$.
:::

::: proof
Il piano è il seguente. Le coppie $(e_i, e'_i)$ e $(f_i, f'_i)$ generano una subalgebra $D$ di $L \oplus L'$. Mostriamo che $D$ è il grafo di un'applicazione da $L$ a $L'$. Tale applicazione è $g$.

*Unicità e ultimo enunciato.* Gli $e_i$ e i $f_i$ generano $L$ (@prop:dynk-serre-hold), quindi esiste al più un $g$. Manda $h_i = [e_i, f_i]$ in $h'_i$. Gli $h_i$ sono una base di $H$, quindi $g(H) = H'$. Per $x \in L_\beta$ si ha $[h'_i, g(x)] = \beta(h_i)g(x)$, e $\beta(h_i) = \varphi(\beta)(h'_i)$ perché $\varphi$ conserva questi interi. Quindi $g(x) \in L'_{\varphi(\beta)}$, e gli spazi radice hanno dimensione $1$.

*Esistenza per $L$ semplice.* Allora $\Phi$ è irriducibile (@thm:rsys-simple-irreducible), quindi anche $\Phi'$ lo è, e $L'$ è semplice. Sia $\theta$ la radice più alta di $\Phi$ (@prop:dynk-highest). Allora $\theta' = \varphi(\theta)$ è la radice più alta di $\Phi'$. Sia $M = L \oplus L'$ e scegli $x \in L_\theta$ e $x' \in L'_{\theta'}$ non nulli. In $M$ poni
$$ \bar x = (x, x') , \quad \bar e_i = (e_i, e'_i) , \quad \bar f_i = (f_i, f'_i) , \quad \bar h_i = [\bar e_i, \bar f_i] = (h_i, h'_i) , $$
e sia $D$ la subalgebra generata dagli $\bar e_i$ e dagli $\bar f_i$. Mostriamo prima che $D \ne M$. Sia $V$ lo spazio generato da tutti gli elementi
$$ y = \operatorname{ad}\bar f_{i_1} \cdots \operatorname{ad}\bar f_{i_k}\,\bar x , \qquad k \ge 0 . $$
L'algebra $D$ manda $V$ in se stesso. Per gli $\bar f_i$ questo vale per definizione. L'elemento $\bar h_j$ moltiplica $y$ per $(\theta - \alpha_{i_1} - \dots - \alpha_{i_k})(h_j)$, e il fattore è lo stesso in tutte e due le componenti. Per gli $\bar e_j$ usiamo induzione su $k$. Si ha $[\bar e_j, \bar x] = 0$, perché $\theta + \alpha_j$ non è una radice. Inoltre $[\bar e_j, \bar f_i] = \delta_{ij}\bar h_i$, perché $\alpha_j - \alpha_i$ non è una radice per $i \ne j$. Quindi $[\bar e_j, [\bar f_i, y]] = \delta_{ij}[\bar h_i, y] + [\bar f_i, [\bar e_j, y]]$ appartiene a $V$ se $[\bar e_j, y]$ vi appartiene.

Per $k \ge 1$ sia $\beta = \theta - \alpha_{i_1} - \dots - \alpha_{i_k} \ne \theta$. Se $\beta$ è una radice, allora $y$ appartiene a $L_\beta \oplus L'_{\varphi(\beta)}$. Se $\beta = 0$, allora $y$ appartiene a $H \oplus H'$. In tutti gli altri casi $y = 0$. Quindi $V$ incontra il piano $L_\theta \oplus L'_{\theta'}$ solo nella retta di $\bar x$, e $V \ne M$. Se $D$ fosse $M$, allora $V$ sarebbe un ideale di $M$. Gli ideali di $M$ sono $0$, $L$, $L'$ e $M$ (@cor:kill-ideals). Ma $V \ne M$ contiene $\bar x$, che non appartiene né a $L$ né a $L'$. Quindi $D \ne M$.

Le proiezioni di $D$ su $L$ e su $L'$ sono suriettive, perché le immagini contengono dei generatori. Sia $y \in D \cap L$ e $z \in L$. Esiste una coppia $(z, z') \in D$, e $[(z, z'), y] = [z, y]$. Quindi $D \cap L$ è un ideale di $L$. Se fosse $L$, allora $D$ conterrebbe $L$ e, proiettando su $L'$, conterrebbe tutto $M$. Quindi $D \cap L = 0$, e nello stesso modo $D \cap L' = 0$. Quindi $D$ è il grafo di un'applicazione lineare biiettiva $g \colon L \to L'$. Poiché $D$ è una subalgebra, $g$ è un isomorfismo di algebre di Lie.

*Esistenza nel caso generale.* Siano $\Phi_1, \dots, \Phi_m$ le parti irriducibili di $\Phi$ (@prop:rsys-decomposition), e sia $L_j$ lo spazio generato da tutti gli $h_\beta$ e dagli $L_\beta$ con $\beta \in \Phi_j$. Siano $\beta$ e $\gamma$ in parti diverse. Allora $\gamma(h_\beta) = 0$. Inoltre $\beta + \gamma$ non è $0$ e non è una radice, perché è ortogonale sia a $\beta$ sia a $\gamma$, e una radice appartiene a una sola parte. Quindi $[L_j, L_k] = 0$ per $j \ne k$. Se $\beta$ e $\gamma$ appartengono a $\Phi_j$ e $\beta + \gamma$ è una radice, tale radice appartiene allo spazio generato da $\Phi_j$, e quindi a $\Phi_j$. Ognuna $L_j$ è quindi una subalgebra, e $L$ è la somma diretta degli ideali $L_j$. Ogni $L_j$ è semisemplice con sistema di radici irriducibile $\Phi_j$, quindi è semplice. L'applicazione $\varphi$ manda le parti di $\Phi$ nelle parti di $\Phi'$. Ricaviamo $g$ dagli isomorfismi delle parti semplici.
:::

## La forma compatta

::: definition def:ccls-compact-form (Forma reale compatta)
Sia $L$ un'algebra di Lie complessa di dimensione finita. Una **forma reale compatta** di $L$ è una [[real-form|forma reale]] di $L$ che è un'algebra di Lie compatta (@def:lhaa-compact-algebra).
:::

::: lean def:ccls-compact-form
:::

Quindi $\mathfrak{su}(n)$ è una forma reale compatta di $\mathfrak{sl}(n, \mathbb{C})$. In essa l'applicazione $\sigma X = -X^*$ è l'identità. Su $\mathfrak{sl}(n, \mathbb{C})$ questa applicazione è semilineare, è un automorfismo dell'algebra di Lie reale, e manda il vettore radice $E_{jk}$ in $-E_{kj}$. Cerchiamo un'applicazione di questo tipo in generale.

::: theorem thm:ccls-compact-form (La forma reale compatta) {lean="none: Mathlib has no compact real form of a semisimple complex Lie algebra"}
Sia $L$ un'algebra di Lie complessa semisemplice con $H$, $\Phi$ e $e_i, f_i, h_i$ come sopra, e con la forma di Killing $\kappa$.

1. Esiste esattamente un'applicazione semilineare $\sigma \colon L \to L$ con $\sigma[x, y] = [\sigma x, \sigma y]$ per ogni $x, y$ e
$$ \sigma(e_i) = -f_i , \qquad \sigma(f_i) = -e_i \qquad \text{per } i = 1, \dots, \ell . $$ {#eq:ccls-sigma}
   Essa soddisfa $\sigma^2 = 1$, $\sigma(h_i) = -h_i$ e $\sigma(L_\beta) = L_{-\beta}$ per $\beta \in \Phi$.
2. $(x, y) \mapsto -\kappa(x, \sigma y)$ è una forma hermitiana definita positiva su $L$.
3. $\mathfrak{u} = \{x \in L : \sigma x = x\}$ è una forma reale compatta di $L$ e la sua forma di Killing è definita negativa. Il sottospazio reale $\mathfrak{t}$ generato da $ih_1, \dots, ih_\ell$ è una sottoalgebra abeliana massimale di $\mathfrak{u}$, e $\mathfrak{t} \oplus i\mathfrak{t} = H$.
:::

::: proof
Il piano è il seguente. La parte 1 è il teorema di isomorfismo applicato a $L$ e al suo complesso coniugato. Nella parte 2 verifichiamo il segno su $H$ e sugli $e_i$, e lo estendiamo a tutti gli spazi radice con automorfismi che commutano con $\sigma$. La parte 3 ne consegue.

*Parte 1.* Sia $\overline L$ l'algebra di Lie reale $L$ con la nuova moltiplicazione per scalari $c \cdot x = \bar cx$. È un'algebra di Lie complessa semisemplice con la sott'algebra torale massimale $H$. Per $x \in L_\beta$ e $h \in H$ si ha $[h, x] = \beta(h)x = \overline{\beta(h)} \cdot x$. Quindi le radici di $\overline L$ sono le funzioni $\bar\beta$ con i valori $\overline{\beta(h)}$, con gli stessi spazi delle radici e gli stessi coradici. Qui $\bar\beta(h_\gamma) = \beta(h_\gamma)$, perché questo è un numero intero. Quindi $\beta \mapsto -\bar\beta$ è un isomorfismo da $\Phi$ al sistema di radici di $\overline L$. Per la radice $-\bar\alpha_i$ possiamo scegliere i vettori radicali $e'_i = -f_i$ e $f'_i = -e_i$, perché $[e'_i, f'_i] = [f_i, e_i] = -h_i$ è il suo coradico. Per il @thm:ccls-isomorphism esiste esattamente un isomorfismo $L \to \overline L$ con $e_i \mapsto -f_i$ e $f_i \mapsto -e_i$. Questo è $\sigma$. Manda $h_i$ in $-h_i$ e $L_\beta$ in $L_{-\beta}$. L'applicazione $\sigma^2$ è un automorfismo lineare complesso che fissa tutti gli $e_i$ e tutti gli $f_i$, e questi generano $L$. Quindi $\sigma^2 = 1$.

*Parte 2.* Poiché $\operatorname{ad}(\sigma x) = \sigma\operatorname{ad}(x)\sigma^{-1}$ e $\sigma$ è semilineare, $\kappa(\sigma x, \sigma y) = \overline{\kappa(x, y)}$. Quindi $(x, y) = -\kappa(x, \sigma y)$ è ermittiana. Gli spazi $H$ e $L_\beta$ con $\beta \in \Phi$ sono ortogonali tra loro rispetto a questa forma, per $\sigma(L_\beta) = L_{-\beta}$ e la @prop:rtsp-orthogonality. Quindi possiamo verificare la definitezza su ognuno di essi.

Per $x \in H$ e $\beta \in \Phi$ si ha $\beta(\sigma x) = -\overline{\beta(x)}$, perché $\beta(h_i)$ è reale. Per la @prop:rtsp-form-sum si ha $-\kappa(x, \sigma x) = \sum_{\beta \in \Phi}|\beta(x)|^2$, che è positivo per $x \ne 0$, perché le radici generano $H^*$. Per il vettore radice $e_i$ ottieni $-\kappa(e_i, \sigma e_i) = \kappa(e_i, f_i) = \tfrac{1}{2}\kappa([h_i, e_i], f_i) = \tfrac{1}{2}\kappa(h_i, [e_i, f_i]) = \tfrac{1}{2}\kappa(h_i, h_i) > 0$.

Ora sia $\tau_i = \exp(\operatorname{ad}e_i)\exp(-\operatorname{ad}f_i)\exp(\operatorname{ad}e_i)$. Questo è un automorfismo di $L$. Sullo spazio generato da $e_i, h_i, f_i$, che è una copia di $\mathfrak{sl}(2, \mathbb{C})$, è la coniugio con la matrice
$$ \begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}\begin{pmatrix} 1 & 0 \\ -1 & 1 \end{pmatrix}\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix} = \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix} . $$
Quindi $\tau_ie_i = -f_i$, $\tau_if_i = -e_i$ e $\tau_ih_i = -h_i$. Se $h \in H$ soddisfa $\alpha_i(h) = 0$, allora $h$ commuta con $e_i$ e $f_i$, e $\tau_ih = h$. Quindi $\tau_i$ agisce su $H$ come la riflessione di $\alpha_i$, e $\tau_i(L_\beta) = L_{s_i\beta}$. Da $\tau_i = \tau_i\tau_i\tau_i^{-1}$ ricaviamo la prima uguaglianza in
$$ \tau_i = \exp(-\operatorname{ad}f_i)\exp(\operatorname{ad}e_i)\exp(-\operatorname{ad}f_i) = \sigma\tau_i\sigma^{-1} , $$
e la seconda è l'@eq:ccls-sigma. Quindi $\tau_i$ commuta con $\sigma$. Conserva $\kappa$, quindi conserva la forma $(x, y)$. Ogni radice è $w\alpha_i$ con un prodotto $w$ di riflessioni $s_j$ (@thm:wgrp-generated). Quindi un prodotto di applicazioni $\tau_j$ manda $L_{\alpha_i}$ su $L_\beta$, e la forma è positiva anche su $L_\beta$.

*Parte 3.* Poiché $\sigma$ è semilineare con $\sigma^2 = 1$, ogni $x$ è la somma di $\tfrac{1}{2}(x + \sigma x) \in \mathfrak{u}$ e $\tfrac{1}{2}(x - \sigma x) \in i\mathfrak{u}$. Quindi $\mathfrak{u}$ è una forma reale, e la sua forma di Killing è la restrizione di $\kappa$. Per $x \ne 0$ in $\mathfrak{u}$ si ha $\kappa(x, x) = \kappa(x, \sigma x) < 0$. Quindi $-\kappa$ è un prodotto scalare invariante, e $\mathfrak{u}$ è un'algebra di Lie compatta. Inoltre $\sigma(ih_i) = -i\sigma(h_i) = ih_i$, quindi $\mathfrak{t} \subseteq \mathfrak{u}$ e $\mathfrak{t} \oplus i\mathfrak{t} = H$. Un elemento di $\mathfrak{u}$ che commuta con $\mathfrak{t}$ appartiene a $C_L(H) = H$ (@thm:rtsp-centralizer), e $H \cap \mathfrak{u} = \mathfrak{t}$.
:::

Il caso $\mathfrak{sl}(3, \mathbb{C})$ è nella @fig:ccls-compact-form.

::: figure fig:ccls-compact-form {fig=g12-ccls-compact-form width=0.9}
L'applicazione $\sigma$ sulle radici di $\mathfrak{sl}(3, \mathbb{C})$. Scambia gli spazi radice di $\beta$ e $-\beta$. Per ogni coppia la forma compatta contiene un piano reale, generato da $x_\beta + \sigma x_\beta$ e $i(x_\beta - \sigma x_\beta)$. I tre piani e il piano $\mathfrak{t}$ danno $\dim\mathfrak{su}(3) = 8$.
:::

::: example ex:ccls-sl3 (La forma su $\mathfrak{sl}(3, \mathbb{C})$)
Prendi $e_1 = E_{12}$, $e_2 = E_{23}$, $f_1 = E_{21}$ e $f_2 = E_{32}$. L'applicazione $x \mapsto -x^*$ soddisfa l'@eq:ccls-sigma, quindi è $\sigma$, e $\mathfrak{u} = \mathfrak{su}(3)$. Per la terza radice positiva, $E_{13} = [e_1, e_2]$ e $\sigma E_{13} = [f_1, f_2] = E_{21}E_{32} - E_{32}E_{21} = -E_{31}$. La forma di Killing è $\kappa(x, y) = 6\operatorname{tr}(xy)$ (@prop:kill-sl-n). Quindi $-\kappa(E_{13}, \sigma E_{13}) = 6\operatorname{tr}(E_{13}E_{31}) = 6 > 0$.
:::

::: pitfall pit:ccls-signs (I segni contano)
Esiste anche un automorfismo semilineare con $e_i \mapsto f_i$ e $f_i \mapsto e_i$. Per $\mathfrak{sl}(2, \mathbb{C})$ la sua algebra dei punti fissi ha base $e + f$, $i(e - f)$ e $ih$. Qui $\operatorname{tr}\big((e + f)^2\big) = 2 > 0$, quindi la forma di Killing non è definita negativa. Questa forma reale è isomorfa a $\mathfrak{sl}(2, \mathbb{R})$ e non a $\mathfrak{su}(2)$.
:::

La forma $\mathfrak{u}$ dipende dalla scelta di $H$ e degli $e_i$. Il Capitolo 11 dimostra che due forme reali compatte di $L$ differiscono sempre per un automorfismo interno di $L$. Non ce ne serve qui.

::: check chk:ccls-compact-form
1. Nella dimostrazione del @thm:ccls-isomorphism, dove usiamo che $L$ è semplice?
2. Dai una base della forma reale compatta di $\mathfrak{sl}(2, \mathbb{C})$ in termini di $e, f, h$.
3. Quanto vale $\dim_{\mathbb{R}}\mathfrak{u}$ se $L$ ha tipo $G_2$?
:::
