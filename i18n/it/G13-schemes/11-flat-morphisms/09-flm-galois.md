---
title: Discesa di Galois
source: content/G13-schemes/11-flat-morphisms/09-flm-galois.md
source_hash: "b2b80115"
translator: agent
reviewed_by: ""
---

## Azioni semilineari

Sia $L/K$ un'estensione di Galois finita di campi con [[galois-group|gruppo di Galois]] $G$. L'applicazione $K \to L$ è fedelmente piatta, quindi si applica il @thm:flm-descent. In questo caso un dato di discesa è un'azione del gruppo $G$.

Un'azione *semilineare* di $G$ su uno spazio vettoriale $L$-lineare $V$ è un'azione di $G$ sul gruppo additivo di $V$ tale che
$$ s(cv) = s(c)s(v) \qquad (s \in G,\ c \in L,\ v \in V) . $$ {#eq:flm-semilinear}
Per esempio $G$ agisce su $L \otimes_K W$ per uno spazio vettoriale $K$-lineare $W$, ponendo $s(c \otimes w) = s(c) \otimes w$. L'insieme $V^G$ dei vettori fissi rispetto a tutti gli $s \in G$ è un sottospazio $K$-lineare di $V$.

Il dizionario è questo. L'applicazione $L \otimes_K L \to \prod_{s \in G} L$, $a \otimes b \mapsto (s(a)b)_s$, è un isomorfismo per il @thm:ftgt-dedekind. Quindi un'applicazione $L \otimes_K L$-lineare $\varphi : V \otimes_K L \to L \otimes_K V$ è una famiglia di applicazioni additive $\varphi_s : V \to V$ con $\varphi_s(cv) = s(c)\varphi_s(v)$, e la condizione di cociclo diventa $\varphi_{st} = \varphi_s\varphi_t$. Questa è un'azione semilineare. Diamo una dimostrazione diretta.

::: theorem thm:flm-galois (Discesa di Galois per spazi vettoriali) {lean="none: Mathlib has no Galois descent for vector spaces"}
Sia $V$ uno spazio vettoriale $L$-lineare di dimensione qualsiasi con un'azione semilineare di $G$. Allora
$$ \lambda : L \otimes_K V^G \to V, \qquad c \otimes v \mapsto cv $$ {#eq:flm-galois}
è un isomorfismo di spazi vettoriali $L$-lineari, ed è compatibile con le azioni di $G$. In particolare $\dim_K V^G = \dim_L V$.
:::

::: proof
*Iniettiva.* Dimostriamo che i vettori di $V^G$ linearmente indipendenti su $K$ restano linearmente indipendenti su $L$. Supponi il contrario. Prendi una relazione $c_1v_1 + \dots + c_rv_r = 0$ con $v_i \in V^G$ linearmente indipendenti su $K$, $c_i \in L$ non tutti nulli, e $r$ il più piccolo possibile. Allora tutti i $c_i \neq 0$, e possiamo assumere $c_1 = 1$. Per $s \in G$ applichiamo $s$ e sottraiamo. Si ottiene $\sum_{i \ge 2} (s(c_i) - c_i)v_i = 0$. Questa relazione è più corta, quindi $s(c_i) = c_i$ per ogni $i$ e ogni $s$. Quindi $c_i \in K$, contro l'indipendenza lineare su $K$.

*Suriettiva.* Sia $G = \{s_1, \dots, s_n\}$ e siano $c_1, \dots, c_n$ una base di $L$ su $K$. Per $v \in V$ i vettori
$$ w_i = \sum_{j = 1}^{n} s_j(c_iv) = \sum_{j = 1}^{n} s_j(c_i)s_j(v) $$
stanno in $V^G$. La matrice $(s_j(c_i))_{i,j}$ è invertibile: una relazione $\sum_j a_js_j(c_i) = 0$ per ogni $i$ darebbe $\sum_j a_js_j = 0$ su $L$, e per l'[[independence-of-characters|indipendenza dei caratteri]] tutti gli $a_j$ sono nulli (@thm:ftgt-dedekind). Quindi ogni $s_j(v)$ è una combinazione lineare dei $w_i$ a coefficienti in $L$. Uno degli $s_j$ è l'identità, quindi $v$ sta nell'immagine di $\lambda$.

La compatibilità è data dall'@eq:flm-semilinear per $v \in V^G$.
:::

Quindi $W \mapsto L \otimes_K W$ e $V \mapsto V^G$ sono inversi a meno che a isomorfismo. Questa è la **discesa di Galois**.

::: example ex:flm-real-structure (Due applicazioni semilineari sul piano complesso)
Sia $K = \mathbb{R}$, $L = \mathbb{C}$ e $V = \mathbb{C}^2$. Un'azione di $G$ è data da un'applicazione $\sigma$ con $\sigma(cv) = \bar{c}\sigma(v)$ e $\sigma^2 = \operatorname{id}$.

Per $\sigma(z, w) = (\bar{w}, \bar{z})$ i vettori fissi sono $(z, \bar{z})$ con $z \in \mathbb{C}$. Formano un piano reale con base $(1, 1)$, $(i, -i)$, e questa è anche una base complessa di $\mathbb{C}^2$. Si tratta di una struttura reale su $\mathbb{C}^2$ che non è quella standard $\mathbb{R}^2$.

L'applicazione $j(z, w) = (-\bar{w}, \bar{z})$ è anch'essa semilineare, ma $j^2 = -\operatorname{id}$. Quindi non è un'azione di $G$, e il suo unico vettore fisso è $0$. Ma sulle *rette* di $\mathbb{C}^2$ il quadrato di $j$ è l'identità. Questo darà luogo a una curva priva di punti reali.
:::

## Forme

Una **forma di uno schema** $X$ su $K$, rispetto all'estensione $L/K$, è uno schema $Y$ su $K$ tale che $Y_L$ e $X_L$ siano isomorfi su $L$. Due schemi diversi su $K$ possono diventare uguali su $L$, e il gruppo $G$ vede la differenza. Agisce su $Y_L = Y \times_{\operatorname{Spec} K} \operatorname{Spec} L$ attraverso il secondo fattore. Per $s \in G$ sia $\rho_s$ l'automorfismo di $Y_L$ che deriva da $s^{-1} : L \to L$. Allora $\rho_{st} = \rho_s\rho_t$.

::: proposition prop:flm-galois-morphisms (I morfismi discendono) {lean="none: the proof needs Galois descent for vector spaces, which Mathlib does not have"}
Siano $X$ e $Y$ schemi su $K$. Il cambio di base $f \mapsto f_L$ è una biiezione dai morfismi $X \to Y$ su $K$ ai morfismi $g : X_L \to Y_L$ su $L$ con $g\rho_s = \rho_sg$ per ogni $s \in G$.
:::

::: proof
Sia $q : X_L \to X$ la proiezione. Per l'@eq:fpr-base-change un morfismo $g : X_L \to Y_L$ su $L$ è la stessa cosa di un morfismo $g' : X_L \to Y$ su $K$. La condizione su $g$ significa che $g'\rho_s = g'$ per ogni $s$. Dobbiamo dimostrare che un $g'$ di questo tipo è $f \circ q$ per un unico $f : X \to Y$.

Sia $\operatorname{Spec} R \subseteq X$ aperto e sia $R' = R \otimes_K L$. Allora $R = (R')^G$, perché possiamo scrivere gli elementi di $R'$ in una base di $R$ su $K$. Il morfismo $q$ è finito e suriettivo, quindi è chiuso (@prop:mph-finite-closed). Le sue fibre sono le orbite di $G$. Infatti siano $\mathfrak{P}, \mathfrak{P}'$ primi di $R'$ sopra lo stesso primo di $R$. Per $a \in \mathfrak{P}'$ il prodotto $\prod_s s(a)$ appartiene a $\mathfrak{P}' \cap R \subseteq \mathfrak{P}$, quindi $a$ appartiene a uno dei primi $s(\mathfrak{P})$. Per il lemma di elusione dei primi (@prop:kpit-avoidance) $\mathfrak{P}' \subseteq s(\mathfrak{P})$ per un certo $s$, e questi primi sono uguali per la @prop:intx-incomparability.

Quindi $g'$ è costante sulle fibre di $q$. Esiste un'unica applicazione insiemistica $f$ con $g' = fq$, ed è continua perché $q$ è chiusa e suriettiva. Se $h$ è una funzione su un aperto $W \subseteq Y$, allora il suo pullback a $q^{-1}(f^{-1}(W))$ è fisso rispetto a $G$, quindi è una funzione su $f^{-1}(W)$. Le applicazioni sulle spighe sono locali, perché le loro composizioni con gli omomorfismi locali di $q$ sono quelle di $g'$. Questo rende $f$ un morfismo di schemi, l'unico con $g' = fq$.
:::

Se $g$ è un isomorfismo, allora anche $g^{-1}$ commute con i $\rho_s$, quindi $f$ è un isomorfismo. Quindi una forma di $X$ è determinata, a meno che a isomorfismo, dall'azione di $G$ su $X_L$ che essa induce.

## Una conica priva di punti reali

::: example ex:flm-conic (Due forme della retta proiettiva)
Sia $Q \subseteq \mathbb{P}^2_{\mathbb{R}}$ la conica $x^2 + y^2 + z^2 = 0$. Non ha punti reali, quindi non è isomorfa a $\mathbb{P}^1_{\mathbb{R}}$. Su $\mathbb{C}$ abbiamo il morfismo
$$ \mathbb{P}^1_{\mathbb{C}} \to Q_{\mathbb{C}}, \qquad (u : v) \mapsto \bigl(u^2 - v^2 : 2uv : i(u^2 + v^2)\bigr) , $$ {#eq:flm-conic}
perché $(u^2 - v^2)^2 + (2uv)^2 = (u^2 + v^2)^2$. Le tre forme sono una base delle forme di grado $2$. Quindi questa è un'immersione chiusa nel piano, come nell'@ex:lbd-twisted-cubic, e la sua immagine è la curva integra $Q_{\mathbb{C}}$. Quindi $Q$ è una forma di $\mathbb{P}^1_{\mathbb{R}}$.

Cos'è la coniugazione complessa su $Q_{\mathbb{C}}$ nelle coordinate $u, v$? Se sostituiamo $(-\bar{v}, \bar{u})$ a $(u, v)$ nell'@eq:flm-conic, otteniamo
$$ (\bar{v}^2 - \bar{u}^2 : -2\bar{u}\bar{v} : i(\bar{u}^2 + \bar{v}^2)) = (\bar{u}^2 - \bar{v}^2 : 2\bar{u}\bar{v} : -i(\bar{u}^2 + \bar{v}^2)) , $$
il punto coniugato. Quindi la coniugazione è $(u : v) \mapsto (-\bar{v} : \bar{u})$. Questa è l'applicazione $j$ dell'@ex:flm-real-structure sulle rette. Nella coordinata $c = u/v$ essa è $c \mapsto -1/\bar{c}$.
:::

Sulla sfera dei numeri complessi, $c \mapsto -1/\bar{c}$ è l'applicazione antipodale (@fig:flm-conic). Non ha punti fissi, e questo è di nuovo il fatto che $Q$ non ha punti reali. Per $\mathbb{P}^1_{\mathbb{R}}$ la coniugazione è $c \mapsto \bar{c}$, un riflesso della sfera con un cerchio di punti fissi. In entrambi i casi un punto chiuso della curva è un'orbita della coniugazione: un punto fisso, oppure una coppia di punti con campo residuo $\mathbb{C}$. Non esiste una terza forma di $\mathbb{P}^1_{\mathbb{R}}$ su $\mathbb{C}$ (@exr:flm-real-forms).

::: figure fig:flm-conic {fig=g13-flm-conic width=0.9}
Coniugazione complessa sulla sfera dei punti complessi. A sinistra: per la conica $x^2 + y^2 + z^2 = 0$ è l'applicazione antipodale, e ogni punto viene spostato. A destra: per $\mathbb{P}^1_{\mathbb{R}}$ è un riflesso, e i punti di un cerchio sono fissi. I punti aperti stanno sul retro della sfera.
:::

::: check chk:flm-galois
1. Dimostra che $\sigma(z) = i\bar{z}$ è un'azione semilineare del gruppo di Galois su $\mathbb{C}$. Trova i vettori fissi.
2. Sia $X$ dato da due copie di $\operatorname{Spec} \mathbb{R}$. Trova una forma di $X$ su $\mathbb{C}$ non isomorfa a $X$. Qual è l'azione sui due punti?
3. La conica $x^2 + y^2 = z^2$ su $\mathbb{R}$ è isomorfa a $Q$ o a $\mathbb{P}^1_{\mathbb{R}}$?
4. Nell'@eq:flm-galois sia $G$ che agisce su $V = L^n$ con $s(c_1, \dots, c_n) = (c_1, \dots, c_n)$. Perché il teorema non si applica quando $L \neq K$?
:::
