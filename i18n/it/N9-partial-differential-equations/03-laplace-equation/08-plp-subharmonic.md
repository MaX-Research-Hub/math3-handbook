---
title: Funzioni subarmoniche
source: content/N9-partial-differential-equations/03-laplace-equation/08-plp-subharmonic.md
source_hash: "c44e7a5f"
translator: agent
reviewed_by: ""
---

## Sotto la media

Il principio del massimo usa solo una metà della proprietà del valor medio, la disuguaglianza $u(x) \le M_u(x, r)$. Le funzioni che soddisfano questa disuguaglianza sono più flessibili delle armoniche. Possiamo prendere il massimo di due funzioni, o modificare una funzione all'interno di una palla.

::: definition def:plp-subharmonic (Funzione subarmonica)
Una funzione continua $v \colon U \to \mathbb{R}$ è una **funzione subarmonica** se per ogni $x \in U$ esiste un raggio $r_x > 0$ tale che $\bar B(x, r_x) \subseteq U$ e
$$ v(x) \le M_v(x, r) \qquad \text{per } 0 < r \le r_x . $$ {#eq:plp-subharmonic}
La funzione $v$ è superarmonica se $-v$ è subarmonica.
:::

::: lean def:plp-subharmonic
:::

Una funzione armonica è sia subarmonica che superarmonica. In una dimensione la disuguaglianza descrive le funzioni convesse, che stanno sotto le loro corde. In $\mathbb{R}^n$ una funzione subarmonica sta sotto le funzioni armoniche, come mostriamo ora.

::: proposition prop:plp-subharmonic-rules (Regole per le funzioni subarmoniche) {lean="none: needs the spherical mean of a subharmonic function in R^n and the maximum principle, which Mathlib does not have"}
Siano $v$ e $w$ subarmoniche su $U$.

1. Le funzioni $\max(v, w)$ e $av + bw$ con $a, b \ge 0$ sono subarmoniche su $U$.
2. Una funzione $v$ di classe $C^2$ è subarmonica su $U$ se e solo se $\Delta v \ge 0$ su $U$.
3. Se $U$ è connesso e $v$ ha un massimo in un punto di $U$, allora $v$ è costante.
4. (Confronto) Sia $U$ un insieme limitato e non vuoto. Siano $v$ e $h$ continue su $\bar U$, con $h$ armonica su $U$ e $v \le h$ su $\partial U$. Allora $v \le h$ su $U$.
:::

::: proof
*Parte 1.* Sia $r$ minore o uguale al minore dei due raggi in $x$. Allora $v(x) \le M_v(x, r) \le M_{\max(v, w)}(x, r)$, e lo stesso vale per $w$. Quindi il più grande tra $v(x)$ e $w(x)$ è al più questa media. Per $av + bw$, somma le due disuguaglianze.

*Parte 2.* Se $\Delta v \ge 0$, allora $M_v(x, r)$ non decresce al crescere di $r$, per il @lem:plp-mean-derivative. Il suo limite per $r \to 0$ è $v(x)$, quindi $v(x) \le M_v(x, r)$. Se $\Delta v(x) < 0$ in un punto $x$, allora $\Delta v < 0$ in una palla intorno a $x$. Quindi la media decresce strettamente per $r$ piccolo, e $M_v(x, r) < v(x)$. Allora $v$ non è subarmonica.

*Parte 3.* Sia $M$ il massimo, e sia $W = \{ v = M \}$, che è chiuso in $U$. Per $x \in W$ e $0 < r \le r_x$, la media di $M - v \ge 0$ su $\partial B(x, r)$ è al più $M - v(x) = 0$. Poiché $M - v$ è continua, $v = M$ su ciascuna di queste sfere, e quindi su $\bar B(x, r_x)$. Quindi $W$ è aperto, e $W = U$.

*Parte 4.* La funzione $v - h$ è subarmonica, per la parte 1, perché $-h$ è armonica. La dimostrazione della parte 2 del @thm:plp-strong-maximum usa solo l'enunciato della parte 3. Quindi il massimo di $v - h$ su $\bar U$ è raggiunto su $\partial U$, dove è al più $0$.
:::

La parte 4 dà il nome: una funzione subarmonica sta sotto la funzione armonica con gli stessi valori al bordo.

::: example ex:plp-subharmonic (Funzioni subarmoniche)
- $|x|^2$ è subarmonica, poiché il suo laplaciano è $2n$.
- Se $u$ è armonica, allora $|u| = \max(u, -u)$ è subarmonica. Lo è anche $u^2$, poiché $\Delta (u^2) = 2|\nabla u|^2 + 2u \Delta u = 2|\nabla u|^2$.
- La funzione $\max(-1, -1/|x|)$ su $\mathbb{R}^3 \setminus \{0\}$ è subarmonica. È $-1$ per $|x| \le 1$, quindi con il valore $-1$ in $0$ è subarmonica su $\mathbb{R}^3$. Per l'@eq:plp-newton è meno il potenziale di un guscio di raggio $1$.
- La minore di due funzioni armoniche può non essere subarmonica. Per $-|x_1| = \min(x_1, -x_1)$ la media su una sfera intorno a $0$ è negativa, mentre il valore in $0$ è $0$.
:::

## Il sollevamento su una palla

Sia $v$ subarmonica, e sostituisci $v$ all'interno di una palla con la funzione armonica che assume gli stessi valori sulla sfera. La nuova funzione è maggiore o uguale, è ancora subarmonica, ed è armonica nella palla.

::: proposition prop:plp-lift (Sollevamento armonico) {lean="none: needs the Poisson integral for a ball in R^n, which Mathlib does not have"}
Sia $v$ subarmonica su $U$ e sia $B$ una palla aperta con $\bar B \subset U$. Supponi che esista una funzione $h$, continua su $\bar B$ e armonica su $B$, con $h = v$ su $\partial B$. Sia
$$ V = h \ \text{ su } B , \qquad V = v \ \text{ su } U \setminus B . $$ {#eq:plp-lift}

1. La funzione $V$ è continua e subarmonica su $U$, è armonica su $B$, e $v \le V$.
2. Se $w$ è subarmonica su $U$ con $v \le w$, e $w$ ha il sollevamento $W$ su $B$, allora $V \le W$.
3. Per il centro $x$ e il raggio $r$ di $B$, $v(x) \le M_v(x, r)$.
:::

::: proof
*Parte 1.* Le due definizioni coincidono su $\partial B$, quindi $V$ è continua. Per la parte 4 della @prop:plp-subharmonic-rules su $B$, $v \le h$ su $B$. Quindi $v \le V$ su $U$. Se $x \in B$, allora $V$ è armonica in un intorno di $x$, e l'@eq:plp-subharmonic vale per $V$ con un raggio piccolo. Se $x \in U \setminus B$, allora per $r \le r_x$
$$ V(x) = v(x) \le M_v(x, r) \le M_V(x, r) . $$

*Parte 2.* Su $U \setminus B$ vale $V = v \le w = W$. Su $\partial B$ questo dà $V \le W$. Entrambe sono armoniche su $B$, e la parte 4 della @prop:plp-subharmonic-rules dà $V \le W$ su $B$.

*Parte 3.* Vale $v(x) \le h(x)$. Per l'ultima affermazione del @thm:plp-mean-value, $h(x) = M_h(x, r) = M_v(x, r)$.
:::

La funzione $V$ è il **sollevamento armonico** di $v$ su $B$. L'ipotesi richiede una soluzione del problema di Dirichlet in una palla per dati continui. Nel piano N5 dimostra che esiste (@thm:harm-dirichlet-disc). In $\mathbb{R}^n$ il Capitolo 4 lo dimostra con la formula di Poisson per la palla. Quella dimostrazione usa la proprietà del valor medio e il principio del massimo di questo capitolo. Non usa niente di questa sezione, quindi non c'è un circolo vizioso.

Una volta noto questo, la parte 3 vale per ogni palla chiusa in $U$. Quindi i raggi piccoli della @def:plp-subharmonic possono essere sostituiti da tutti i raggi con $\bar B(x, r) \subset U$. La definizione usa raggi piccoli perché così la dimostrazione della parte 1 è breve.

::: example ex:plp-lift (Un sollevamento nel piano)
Sia $v(x) = |x_1|$ su $\mathbb{R}^2$ e sia $B$ il disco unitario. I valori al bordo sono $|\cos \theta|$, con serie di Fourier $\frac{2}{\pi} + \frac{4}{\pi} \sum_{k \ge 1} \frac{(-1)^{k+1}}{4k^2 - 1} \cos 2k\theta$. Quindi il sollevamento in $B$ è
$$ h(r \cos\theta, r \sin\theta) = \frac{2}{\pi} + \frac{4}{\pi} \sum_{k=1}^\infty \frac{(-1)^{k+1}}{4k^2 - 1} \, r^{2k} \cos 2k\theta . $$ {#eq:plp-lift-example}
La serie converge uniformemente su $\bar B$, e ogni termine è armonico. Al centro il valore sale da $0$ a $\frac{2}{\pi} = 0.637$, la media di $|\cos \theta|$. La @fig:plp-lift mostra $v$ e $V$ su una retta.
:::

::: figure fig:plp-lift {fig=n9-plp-lift width=0.8}
La funzione subarmonica $v = |x_1|$ (linea tratteggiata) e il suo sollevamento armonico $V$ sul disco unitario (linea continua), sulla retta $x_2 = 0$. Fuori dal disco coincidono. Il sollevamento elimina il punto angoloso in $0$ e ne crea altri due, più piccoli, in $x_1 = \pm 1$.
:::

## A che cosa serve il sollevamento

Sia $g$ continua sul bordo di un insieme limitato $U$. Considera tutte le funzioni $v$ continue su $\bar U$ e subarmoniche su $U$, con $v \le g$ su $\partial U$. Per il confronto, ciascuna di loro sta sotto la soluzione del problema di Dirichlet, se esiste. L'idea di Perron fu di prendere in ogni punto l'estremo superiore di tutte queste $v$ [@perron1923]. Il massimo di due e il sollevamento restano nella famiglia, e il principio di Harnack mostra che l'estremo superiore è armonico. Il Capitolo 4 sviluppa questa idea.

::: check chk:plp-subharmonic
1. Per quali valori reali di $a$ la funzione $x_1^2 + a x_2^2$ è subarmonica su $\mathbb{R}^2$?
2. Sia $v$ subarmonica su un insieme connesso e sia $v = 0$ su una palla piccola. Deve essere $v = 0$ ovunque?
3. Trova il sollevamento armonico di $|x|^2$ sulla palla unitaria.
:::
