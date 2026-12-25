---
title: Nucleo e immagine
source: content/A1-linear-algebra/06-linear-maps/02-kernel-and-image.md
source_hash: "204e4713"
translator: agent
reviewed_by: ""
---

Il Capitolo 4 ha associato a ogni matrice due sottospazi: lo spazio nullo $N(A)$, le soluzioni di $A\mathbf{x} = \mathbf{0}$, e lo spazio delle colonne $C(A)$, i vettori $A\mathbf{x}$. Questi due sottospazi esistono per ogni applicazione lineare. Dicono quali informazioni l'applicazione perde e quali vettori può raggiungere.

::: definition def:kernel (Nucleo)
Sia $T \colon V \to W$ un'applicazione lineare. Il **nucleo** di $T$ è l'insieme dei vettori che $T$ manda in zero,
$$ \ker T = \{\, \mathbf{v} \in V \mid T\mathbf{v} = \mathbf{0} \,\} . $$
:::

::: definition def:image (Immagine)
Sia $T \colon V \to W$ un'applicazione lineare. L'**immagine** di $T$ è l'insieme dei valori di $T$,
$$ \operatorname{im} T = \{\, T\mathbf{v} \mid \mathbf{v} \in V \,\} . $$
:::

Il nucleo sta nel dominio $V$, mentre l'immagine sta nel codominio $W$. Per l'applicazione di una matrice $A$, il nucleo è lo spazio nullo e l'immagine è lo spazio delle colonne: $\ker A = N(A)$ e $\operatorname{im} A = C(A)$. Alcuni testi inglesi chiamano l'immagine «range» di $T$, e altri chiamano il nucleo spazio nullo di $T$.

::: proposition prop:kernel-image-subspaces (Nucleo e immagine sono sottospazi)
Sia $T \colon V \to W$ lineare. Allora $\ker T$ è un sottospazio di $V$ e $\operatorname{im} T$ è un sottospazio di $W$.
:::

::: proof
Usiamo il @thm:subspace-test. Per la @prop:linear-map-rules, $T\mathbf{0} = \mathbf{0}$, quindi $\mathbf{0}$ appartiene a entrambi gli insiemi. Se $T\mathbf{u} = \mathbf{0}$ e $T\mathbf{v} = \mathbf{0}$, allora $T(\mathbf{u} + \mathbf{v}) = \mathbf{0} + \mathbf{0} = \mathbf{0}$ e $T(c\mathbf{u}) = c\mathbf{0} = \mathbf{0}$, quindi il nucleo è chiuso rispetto a somme e multipli. Per l'immagine, la somma di $T\mathbf{u}$ e $T\mathbf{v}$ è $T(\mathbf{u} + \mathbf{v})$, e $c\,T\mathbf{u} = T(c\mathbf{u})$, quindi somme e multipli di valori sono valori.
:::

La @fig:kernel-image mostra entrambi i sottospazi per un'applicazione di $\mathbb{R}^3$ in sé. L'applicazione appiattisce lo spazio su un piano, e un'intera retta di vettori va nell'origine.

::: figure fig:kernel-image {fig=a1-kernel-image width=0.95}
Il nucleo e l'immagine dell'applicazione di $A = \begin{bmatrix} 1 & 0 & 1 \\ 0 & 1 & 1 \\ 1 & 1 & 2 \end{bmatrix}$. (a) Nel dominio, il nucleo è la retta per $(1, 1, -1)$; $A$ manda ciascuno dei suoi punti in $\mathbf{0}$. (b) Nel codominio, l'immagine è il piano $z = x + y$, generato dalle immagini $A\mathbf{e}_1$, $A\mathbf{e}_2$, $A\mathbf{e}_3$, cioè dalle colonne di $A$.
:::

::: example ex:kernel-image (Nuclei e immagini)
1. Per la derivata $D \colon \mathcal{P}_n \to \mathcal{P}_n$, il nucleo è l'insieme dei polinomi costanti, poiché $p' = 0$ esattamente quando $p$ è costante. L'immagine è $\mathcal{P}_{n-1}$: ogni polinomio di grado al massimo $n - 1$ è la derivata di uno di grado al massimo $n$, e nessuna derivata ha grado $n$.
2. Per la valutazione in $a$, il nucleo è l'insieme dei polinomi con $p(a) = 0$. Sono i multipli $(x - a)q$ di $x - a$. L'immagine è tutto $\mathbb{R}$, poiché il polinomio costante $c$ ha valore $c$.
3. Per la traccia su $\mathbb{R}^{2 \times 2}$, il nucleo è l'insieme delle matrici $\begin{bmatrix} a & b \\ c & -a \end{bmatrix}$, e l'immagine è $\mathbb{R}$.
4. Per l'applicazione nulla $V \to W$, il nucleo è $V$ e l'immagine è $\{\mathbf{0}\}$. Per l'applicazione identità, il nucleo è $\{\mathbf{0}\}$ e l'immagine è $V$.
:::

## Applicazioni iniettive e suriettive

Un'applicazione $T \colon V \to W$ è [iniettiva]{.idx} se vettori diversi hanno immagini diverse: $T\mathbf{u} = T\mathbf{v}$ solo quando $\mathbf{u} = \mathbf{v}$. È [suriettiva]{.idx} se ogni vettore di $W$ è un'immagine, cioè se $\operatorname{im} T = W$. Un'applicazione che è entrambe è [biettiva]{.idx}. Queste parole hanno senso per qualsiasi [[function>|funzione]]. Per le applicazioni lineari il nucleo decide la prima.

::: proposition prop:kernel-injective (Applicazioni iniettive)
Un'applicazione lineare $T$ è iniettiva esattamente quando $\ker T = \{\mathbf{0}\}$.
:::

::: proof
Supponiamo che $T$ sia iniettiva e sia $T\mathbf{v} = \mathbf{0}$. Poiché anche $T\mathbf{0} = \mathbf{0}$, l'iniettività dà $\mathbf{v} = \mathbf{0}$. Quindi il nucleo è $\{\mathbf{0}\}$. Viceversa, supponiamo che $\ker T = \{\mathbf{0}\}$ e che $T\mathbf{u} = T\mathbf{v}$. Allora $T(\mathbf{u} - \mathbf{v}) = T\mathbf{u} - T\mathbf{v} = \mathbf{0}$, quindi $\mathbf{u} - \mathbf{v}$ sta nel nucleo, e $\mathbf{u} = \mathbf{v}$.
:::

Per una funzione generale, l'iniettività riguarda ogni coppia di punti. Per un'applicazione lineare basta considerare i punti che vanno in $\mathbf{0}$. La derivata su $\mathcal{P}_n$ non è iniettiva, poiché $D1 = D0 = 0$. L'integrale $J \colon \mathcal{P}_n \to \mathcal{P}_{n+1}$ è iniettivo: se $Jp = 0$, allora $p = DJp = 0$. Non è suriettivo, poiché ogni valore $Jp$ soddisfa $(Jp)(0) = 0$, e il polinomio costante $1$ non è un valore.

## Le soluzioni di $T\mathbf{v} = \mathbf{w}$

Nel Capitolo 2 abbiamo trovato che le soluzioni di $A\mathbf{x} = \mathbf{b}$ sono una soluzione particolare più le soluzioni di $A\mathbf{x} = \mathbf{0}$ (@thm:solution-structure). La dimostrazione usava solo la linearità, quindi vale per ogni applicazione lineare.

::: proposition prop:fibers (Soluzioni di un'equazione lineare)
Sia $T \colon V \to W$ lineare e sia $T\mathbf{v}_0 = \mathbf{w}$. Allora $T\mathbf{v} = \mathbf{w}$ esattamente quando $\mathbf{v} - \mathbf{v}_0$ sta in $\ker T$. Quindi le soluzioni di $T\mathbf{v} = \mathbf{w}$ sono i vettori $\mathbf{v}_0 + \mathbf{k}$ con $\mathbf{k}$ in $\ker T$.
:::

::: proof
Per linearità, $T(\mathbf{v} - \mathbf{v}_0) = T\mathbf{v} - \mathbf{w}$. Questo è $\mathbf{0}$ esattamente quando $T\mathbf{v} = \mathbf{w}$.
:::

Quindi l'insieme delle soluzioni di $T\mathbf{v} = \mathbf{w}$ è vuoto quando $\mathbf{w}$ non sta nell'immagine, e altrimenti è una copia del nucleo, traslata di $\mathbf{v}_0$. La @fig:fibers mostra queste copie per un'applicazione del piano alla retta. Ogni insieme di soluzioni è una retta parallela al nucleo, e le rette riempiono il piano senza incontrarsi.

::: figure fig:fibers {fig=a1-fibers width=0.6}
Gli insiemi di soluzioni di $T(x, y) = x + 2y = w$ per $w = -2, -1, \dots, 3$. Il nucleo, la retta $x + 2y = 0$, è disegnato più spesso. Ciascun altro insieme di soluzioni è il nucleo traslato di una soluzione $\mathbf{v}_0$, qui $\mathbf{v}_0 = (w, 0)$.
:::

::: example ex:differential-equation (Un'equazione differenziale)
Troviamo tutti i polinomi $p$ in $\mathcal{P}_3$ con $p' = 3x^2 + 1$. Una soluzione è $p_0 = x^3 + x$. Il nucleo di $D$ è l'insieme delle costanti, quindi per la @prop:fibers le soluzioni sono $x^3 + x + c$ per ogni numero $c$. Questa è la costante di integrazione dell'analisi. Qui compare come nucleo della derivata.
:::

Lo stesso schema vale per le equazioni differenziali lineari dell'analisi e della fisica. Tutte le soluzioni di un'equazione di questo tipo sono una soluzione più le soluzioni dell'equazione omogenea, perché il membro di sinistra è un'applicazione lineare delle funzioni.

::: pitfall pit:kernel-in-domain
Il nucleo e l'immagine stanno in spazi diversi. Per $T \colon \mathbb{R}^3 \to \mathbb{R}^2$ il nucleo è un sottospazio di $\mathbb{R}^3$ e l'immagine è un sottospazio di $\mathbb{R}^2$. Chiedere un vettore che stia in entrambi non ha senso, a meno che non sia $V = W$. Anche per un operatore i due sottospazi possono incontrarsi: per $T(x, y) = (y, 0)$ entrambi sono l'asse $x$.
:::

::: pitfall pit:kernel-zero
Il nucleo $\{\mathbf{0}\}$ non è vuoto: contiene il vettore nullo. Ogni nucleo e ogni immagine è un sottospazio e quindi contiene $\mathbf{0}$. Un nucleo non è mai l'insieme vuoto.
:::

La libreria Lean di questo libro definisce il nucleo e l'immagine come insiemi, dimostra che coincidono con `LinearMap.ker` e `LinearMap.range` di Mathlib, e dimostra la @prop:kernel-image-subspaces e la @prop:kernel-injective.

::: lean def:kernel
:::

::: check chk:kernel-and-image
1. Trova il nucleo e l'immagine dell'applicazione $(x, y, z) \mapsto (x - y, y - z)$ di $\mathbb{R}^3$ in $\mathbb{R}^2$.
2. L'applicazione $p \mapsto (p(0), p(1))$ di $\mathcal{P}_2$ in $\mathbb{R}^2$ è iniettiva? È suriettiva?
3. Trova tutti i $p$ in $\mathcal{P}_2$ con $p(0) = 2$, usando una soluzione e il nucleo della valutazione in $0$.
:::
