---
title: Gli assiomi
source: content/A9-lie-algebras/07-root-systems/02-rsys-axioms.md
source_hash: "41839135"
translator: agent
reviewed_by: ""
---

Sia $E$ uno spazio euclideo. Descriviamo prima gli specchi con una formula, e poi gli insiemi che essi conservano.

## Riflessioni

Sia $\alpha \in E$ con $\alpha \neq 0$. La riflessione nell'iperpiano ortogonale ad $\alpha$ è l'applicazione
$$ s_\alpha(v) = v - \langle v, \alpha \rangle\alpha = v - \frac{2(v, \alpha)}{(\alpha, \alpha)}\alpha . $$ {#eq:rsys-reflection}
In una base ortonormale di $E$ la sua matrice è la riflessione di Householder con normale $\alpha$ (@def:householder-reflection). Quindi per la @prop:orth-householder $s_\alpha$ è lineare, $s_\alpha^2 = 1$, $s_\alpha(\alpha) = -\alpha$, e $s_\alpha(v) = v$ per $v$ ortogonale ad $\alpha$. Conserva il prodotto scalare: $(s_\alpha v, s_\alpha w) = (v, w)$. Inoltre $s_{c\alpha} = s_\alpha$ per ogni reale $c \neq 0$.

## Sistemi di radici

::: definition def:rsys-root-system (Sistema di radici)
Un **sistema di radici** in uno spazio euclideo $E$ è un sottoinsieme $\Phi$ di $E$ con le seguenti proprietà. I suoi elementi si chiamano radici.

- (R1) $\Phi$ è finito e non vuoto, genera $E$ e non contiene $0$.
- (R2) Se $\alpha \in \Phi$ e $c\alpha \in \Phi$ con $c \in \mathbb{R}$, allora $c = \pm1$.
- (R3) Se $\alpha \in \Phi$, allora $s_\alpha(\Phi) = \Phi$.
- (R4) Se $\alpha, \beta \in \Phi$, allora $\langle\beta, \alpha\rangle \in \mathbb{Z}$.
:::

::: lean def:rsys-root-system
:::

Per (R3), $-\alpha = s_\alpha(\alpha)$ è una radice quando $\alpha$ lo è. Quindi i multipli di $\alpha$ in $\Phi$ sono esattamente $\alpha$ e $-\alpha$. Per (R3) basta verificare che $s_\alpha(\Phi) \subseteq \Phi$, poiché $s_\alpha$ è iniettiva e $\Phi$ è finito.

::: definition def:rsys-rank (Rango)
Il **rango di un sistema di radici** $\Phi$ in $E$ è la dimensione di $E$.
:::

::: lean def:rsys-rank
:::

In rango $1$ un sistema di radici è $\{\alpha, -\alpha\}$ per un certo $\alpha \neq 0$, per (R2), e ogni insieme di questo tipo è un sistema di radici. Ha il nome $A_1$.

Tre degli assiomi escludono qualcosa che un geometra potrebbe voler conservare.

- Se $\Phi$ non genera $E$, possiamo sostituire $E$ con il sottospazio generato da $\Phi$. Quindi il primo assioma rende significativo il rango e non costa nulla.
- (R2) è la condizione *ridotta*. Senza di essa compare un'altra famiglia di sistemi irriducibili (non dimostriamo che non ce ne siano altre): i vettori $\pm\varepsilon_i$, $\pm2\varepsilon_i$ e $\pm\varepsilon_i \pm \varepsilon_j$ in $\mathbb{R}^n$, che i libri chiamano $BC_n$. Soddisfa gli altri assiomi. Per $n = 1$ è $\pm\varepsilon_1, \pm2\varepsilon_1$.
- (R4) è la condizione *cristallografica*. Senza di essa sarebbero ammessi i vettori verso i vertici di ogni $2m$-agono regolare con $m \geq 2$, e il decagono della Sezione 7.1 con essi.

Indichiamo nelle dimostrazioni dove entrano (R2) e (R4).

::: example ex:rsys-four (Le quattro figure soddisfano gli assiomi)
Per $m \in \{2, 3, 4, 6\}$ sia $R_m \subseteq \mathbb{R}^2$ l'insieme dei $2m$ vettori $\beta_k$, $k = 0, \dots, 2m - 1$, dove $\beta_k$ ha la direzione $k \cdot 180^\circ/m$. Per $m = 2$ e $m = 3$ tutte le lunghezze sono $1$. Per $m = 4$ e $m = 6$ la lunghezza di $\beta_k$ è $1$ per $k$ pari, e per $k$ dispari è $\sqrt2$ quando $m = 4$ e $\sqrt3$ quando $m = 6$. Queste sono le figure (a), (b), (c), (d).

(R1) e (R2) sono evidenti dalle direzioni. Per (R3), la riflessione $s_\alpha$ con $\alpha$ di direzione $\psi$ manda la direzione $\varphi$ in $2\psi - \varphi + 180^\circ$. Quindi $s_{\beta_k}$ manda la direzione di $\beta_j$ in quella di $\beta_i$ con $i = 2k - j + m$, a meno di un multiplo di $2m$. Se $m$ è pari, allora $i$ e $j$ sono entrambi pari o entrambi dispari, quindi le lunghezze coincidono. Se $m = 3$, tutte le lunghezze sono uguali. Quindi $s_{\beta_k}(\beta_j) = \beta_i$.

Per (R4), $\langle\beta, \alpha\rangle$ è $2\cos\theta$ per la lunghezza di $\beta$ diviso per la lunghezza di $\alpha$. Vettori di uguale lunghezza hanno angoli che sono multipli di $90^\circ$ per $m = 2, 4$ e di $60^\circ$ per $m = 3, 6$, e $2\cos\theta$ è un intero. Per $m = 4$ e lunghezze diverse, $2\cos\theta = \pm\sqrt2$, e gli interi sono $\pm\sqrt2 \cdot \sqrt2 = \pm2$ e $\pm\sqrt2/\sqrt2 = \pm1$. Per $m = 6$ e lunghezze diverse, $2\cos\theta$ è $0$ o $\pm\sqrt3$, e gli interi sono $0$, $\pm3$ e $\pm1$.
:::

In $\mathbb{R}^2$ l'insieme $R_4$ è anche $\{\pm\varepsilon_1, \pm\varepsilon_2, \pm\varepsilon_1 \pm \varepsilon_2\}$. La @fig:rsys-b2 lo mostra con i suoi quattro specchi.

::: figure fig:rsys-b2 {fig=a9-rsys-b2 width=0.5}
Il sistema di radici $B_2$. Le quattro radici corte puntano verso i punti medi dei lati di un quadrato, e le quattro radici lunghe verso i suoi vertici. Ognuna delle quattro rette specchio, tratteggiate, contiene due radici.
:::

## Isomorfismi

::: definition def:rsys-isomorphism (Isomorfismo di sistemi di radici)
Siano $\Phi$ e $\Phi'$ sistemi di radici in $E$ ed $E'$. Un isomorfismo da $\Phi$ a $\Phi'$ è un isomorfismo lineare $f \colon E \to E'$ tale che $f(\Phi) = \Phi'$ e $\langle f(\beta), f(\alpha) \rangle = \langle\beta, \alpha\rangle$ per ogni $\alpha, \beta \in \Phi$.
:::

::: lean def:rsys-isomorphism
:::

L'applicazione $f$ conserva gli interi, e non è necessario che conservi le lunghezze. Per esempio, $v \mapsto 2v$ è un isomorfismo da $\Phi$ a $2\Phi$. In $A_1 \times A_1$ possiamo addirittura scalare le due rette per numeri diversi. Un isomorfismo rispetta le riflessioni: $f(s_\alpha(\beta)) = f(\beta) - \langle\beta, \alpha\rangle f(\alpha) = s_{f(\alpha)}(f(\beta))$ per radici $\beta$, e quindi $f \circ s_\alpha = s_{f(\alpha)} \circ f$ su $E$, poiché le radici generano $E$.

## Le radici di un'algebra di Lie

::: theorem thm:rsys-from-lie (Sistemi di radici da algebre di Lie)
Sia $L$ un'algebra di Lie semisemplice su $\mathbb{C}$ con una sottoalgebra torale massimale $H$, e sia $\Phi$ il suo insieme di radici. Sia $E \subseteq H^*$ il sottospazio reale generato da $\Phi$ con il prodotto scalare del @thm:rtsp-euclidean. Allora $\Phi$ è un sistema di radici in $E$, di rango $\dim_{\mathbb{C}} H$.
:::

::: proof
L'insieme $\Phi$ è finito, poiché $L$ ha dimensione finita. Non è vuoto, altrimenti $L = H$ sarebbe abeliana, e un'algebra semisemplice non è abeliana. Non contiene $0$ per la definizione di radice (@def:rtsp-root), e genera $E$ per la definizione di $E$. Questo è (R1). Per (R2), il @thm:rtsp-dim-one dice che $c\alpha \in \Phi$ con $c \in \mathbb{C}$ è possibile solo per $c = \pm1$. Il punto 3 del @thm:rtsp-euclidean dice che $\langle\beta, \alpha\rangle \in \mathbb{Z}$ e $s_\alpha(\beta) \in \Phi$ per ogni $\alpha, \beta \in \Phi$. Questo è (R4) e (R3). Per il punto 1 dello stesso teorema, $\dim_{\mathbb{R}} E = \dim_{\mathbb{C}} H$.
:::

::: lean thm:rsys-from-lie
:::

Per l'@eq:rtsp-cartan-integer l'intero $\langle\beta, \alpha\rangle$ è $\beta(h_\alpha)$. La sottoalgebra $H$ non è unica. Per il @thm:rtsp-conjugacy, che enunciamo senza dimostrazione, un automorfismo di $L$ trasforma una scelta di $H$ in un'altra qualsiasi. Un automorfismo conserva la forma di Killing, quindi i sistemi di radici di due scelte sono isomorfi. Non usiamo questo fatto.

## Il sistema di radici duale

::: definition def:rsys-dual (Sistema di radici duale)
Sia $\Phi$ un sistema di radici. La coradice di $\alpha \in \Phi$ è il vettore $\alpha^\vee = 2\alpha/(\alpha, \alpha)$. L'insieme $\Phi^\vee = \{\alpha^\vee : \alpha \in \Phi\}$ è il **sistema di radici duale** di $\Phi$.
:::

::: lean def:rsys-dual
:::

Quindi $\langle v, \alpha\rangle = (v, \alpha^\vee)$. Nel caso di un'algebra di Lie, la coradice nel Capitolo 6 era l'elemento $h_\alpha = 2t_\alpha/(\alpha, \alpha)$ di $H$. L'isomorfismo $\lambda \mapsto t_\lambda$ da $H^*$ a $H$ manda $\alpha^\vee$ in $h_\alpha$, quindi i due significati coincidono.

::: proposition prop:rsys-dual (Il duale è un sistema di radici)
Sia $\Phi$ un sistema di radici in $E$. Allora $\Phi^\vee$ è un sistema di radici in $E$ dello stesso rango, con $s_{\alpha^\vee} = s_\alpha$ e
$$ \langle\beta^\vee, \alpha^\vee\rangle = \langle\alpha, \beta\rangle \qquad \text{per } \alpha, \beta \in \Phi . $$ {#eq:rsys-dual-pairing}
Inoltre, $(\alpha^\vee)^\vee = \alpha$, quindi $(\Phi^\vee)^\vee = \Phi$.
:::

::: proof
La coradice $\alpha^\vee$ è un multiplo non nullo di $\alpha$, quindi $s_{\alpha^\vee} = s_\alpha$, e $\Phi^\vee$ è finito, genera $E$ e non contiene $0$. Se $\beta^\vee = c\alpha^\vee$, allora $\beta$ è un multiplo di $\alpha$, quindi $\beta = \pm\alpha$ e $c = \pm1$. Questo dà (R1) e (R2). La riflessione $s_\alpha$ conserva le lunghezze, quindi
$$ s_\alpha(\beta^\vee) = \frac{2s_\alpha(\beta)}{(\beta, \beta)} = \frac{2s_\alpha(\beta)}{(s_\alpha\beta, s_\alpha\beta)} = (s_\alpha\beta)^\vee \in \Phi^\vee, $$
e (R3) vale. Da $(\alpha^\vee, \alpha^\vee) = 4/(\alpha, \alpha)$ ricaviamo
$$ \langle\beta^\vee, \alpha^\vee\rangle = \frac{2(\beta^\vee, \alpha^\vee)}{(\alpha^\vee, \alpha^\vee)} = 2 \cdot \frac{4(\beta, \alpha)}{(\beta, \beta)(\alpha, \alpha)} \cdot \frac{(\alpha, \alpha)}{4} = \frac{2(\alpha, \beta)}{(\beta, \beta)} = \langle\alpha, \beta\rangle, $$
che è un intero. Infine $(\alpha^\vee)^\vee = \tfrac{(\alpha, \alpha)}{4} \cdot 2\alpha^\vee = \alpha$.
:::

::: lean prop:rsys-dual
:::

Una radice lunga ha una coradice corta. Per $B_2$ le coradici sono $\pm2\varepsilon_i$ e $\pm\varepsilon_1 \pm \varepsilon_2$, quindi le quattro radici sugli assi sono ora quelle lunghe. Queste sono le radici di $\mathfrak{sp}_4$ (@ex:rtsp-sp4). L'applicazione $\alpha \mapsto \alpha^\vee$ non è lineare: $\varepsilon_1 + \varepsilon_2$ è la somma di $\varepsilon_1$ e $\varepsilon_2$, e la sua coradice non è la somma delle loro.

::: check chk:rsys-axioms
1. Quali assiomi soddisfa l'insieme $\{\pm\varepsilon_1, \pm2\varepsilon_1\}$ in $\mathbb{R}^1$? Rispondi alla stessa domanda per $\{\pm\varepsilon_1, \pm\varepsilon_2, \pm\tfrac12(\varepsilon_1 + \varepsilon_2)\}$ in $\mathbb{R}^2$.
2. Ogni isomorfismo di $A_2$ con sé stesso è un'applicazione che conserva le lunghezze?
3. Sia $\Phi$ un sistema di radici in cui tutte le radici hanno lunghezza $\sqrt2$. Che cos'è $\Phi^\vee$?
:::
