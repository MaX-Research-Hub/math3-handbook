---
title: Divisori e loro classi
source: content/G6-riemann-surfaces/05-divisors-line-bundles/02-divl-divisors.md
source_hash: "c023b26e"
translator: agent
reviewed_by: ""
---

In questo capitolo $X$ è una superficie di Riemann compatta, che è connessa per definizione, salvo diversa indicazione.

## Divisori e grado

::: definition def:divl-divisor (Divisore)
Un **divisore su una superficie di Riemann** compatta $X$ è una funzione $D \colon X \to \mathbb{Z}$ che è $0$ fuori da un insieme finito. Lo scriviamo come somma formale
$$ D = \sum_{p \in X} n_p \, p , \qquad n_p = D(p) . $$
I divisori si sommano punto per punto e formano un gruppo abeliano $\operatorname{Div}(X)$. Il divisore $D$ è un **divisore effettivo**, si scrive $D \geq 0$, se tutti gli $n_p \geq 0$. Scrivi $D \geq E$ se $D - E \geq 0$.
:::

::: lean def:divl-divisor
:::

Quindi un divisore è una combinazione finita di punti con coefficienti interi, e anche un punto $p$ è un divisore, con $n_p = 1$. Il gruppo $\operatorname{Div}(X)$ è il gruppo abeliano libero sull'insieme $X$. A differenza dei gruppi della @def:fab-free-abelian la sua base è infinita, ma ogni elemento usa solo un numero finito di elementi della base.

::: definition def:divl-degree (Grado di un divisore)
Il **grado di un divisore** $D = \sum_p n_p \, p$ è $\deg D = \sum_p n_p$.
:::

::: lean def:divl-degree
:::

Il grado è un omomorfismo $\operatorname{Div}(X) \to \mathbb{Z}$. Un divisore effettivo di grado $d$ è un elenco di $d$ punti, con ripetizioni ammesse e senza ordine.

::: definition def:divl-principal (Divisore principale)
Per una funzione meromorfa non nulla $f$ su $X$ il divisore di $f$ è
$$ \operatorname{div} f = \sum_{p \in X} (\operatorname{ord}_p f) \, p . $$ {#eq:divl-div}
Un divisore di questa forma è un **divisore principale**.
:::

::: lean def:divl-principal
:::

La somma è finita, poiché gli zeri e i poli di $f$ non hanno punti di accumulazione per la @prop:rsurf-identity e $X$ è compatta. Da $\operatorname{ord}_p(fg) = \operatorname{ord}_p f + \operatorname{ord}_p g$ si ricava
$$ \operatorname{div}(fg) = \operatorname{div} f + \operatorname{div} g , \qquad \operatorname{div}(1/f) = - \operatorname{div} f . $$ {#eq:divl-div-product}
Quindi i divisori principali formano un sottogruppo di $\operatorname{Div}(X)$.

::: theorem thm:divl-principal-degree (I divisori principali hanno grado 0) {lean="none: the proof uses the degree of a holomorphic map between compact surfaces, which Mathlib does not have"}
Siano $f$ e $g$ funzioni meromorfe non nulle sulla superficie di Riemann compatta $X$.

1. $\deg(\operatorname{div} f) = 0$.
2. $\operatorname{div} f = 0$ se e solo se $f$ è costante.
3. $\operatorname{div} f = \operatorname{div} g$ se e solo se $f = c g$ con una costante $c \neq 0$.
:::

::: proof
1. Se $f$ è costante, allora $\operatorname{div} f = 0$. Altrimenti $f$ è un'applicazione olomorfa non costante in $\mathbb{P}^1$. La molteplicità di $f$ in uno zero è l'ordine dello zero, e in un polo è l'ordine del polo. Quindi $\deg(\operatorname{div} f)$ è il numero dei punti sopra $0$ meno il numero dei punti sopra $\infty$, tutti e due contati con molteplicità. Questi numeri sono uguali per il @thm:brc-degree.
2. Se $\operatorname{div} f = 0$, allora $f$ non ha poli, quindi è olomorfa su $X$ e costante per il @thm:rsurf-compact-constant.
3. Per l'@eq:divl-div-product, $\operatorname{div} f = \operatorname{div} g$ significa $\operatorname{div}(f/g) = 0$. Ora usa la parte 2.
:::

## Equivalenza lineare

::: definition def:divl-linear-equivalence (Equivalenza lineare)
I divisori $D$ ed $E$ su $X$ sono **divisori linearmente equivalenti**, si scrive $D \sim E$, se $D - E$ è principale. Il gruppo quoziente
$$ \operatorname{Cl}(X) = \operatorname{Div}(X) / \{ \operatorname{div} f \} $$ {#eq:divl-class-group}
delle classi è il **gruppo delle classi di divisori** di $X$.
:::

::: lean def:divl-linear-equivalence
:::

Per il @thm:divl-principal-degree divisori equivalenti hanno lo stesso grado. Quindi il grado è un omomorfismo suriettivo $\operatorname{Cl}(X) \to \mathbb{Z}$, poiché un punto ha grado $1$. Il suo nucleo è il gruppo $\operatorname{Cl}^0(X)$ delle classi di grado $0$. Sapere quali divisori sono principali significa conoscere $\operatorname{Cl}^0(X)$. Il gruppo $\operatorname{Cl}(X)$ è chiamato anche gruppo di Picard di $X$, per una ragione che la Sezione 5.4 chiarisce.

::: definition def:divl-canonical (Divisore canonico)
Il divisore di un differenziale meromorfo non nullo $\omega$ su $X$ è $\operatorname{div} \omega = \sum_p (\operatorname{ord}_p \omega) \, p$. Un divisore di questa forma è un **divisore canonico**. Scrivi $K$ per un divisore canonico.
:::

::: lean def:divl-canonical
:::

Per il @thm:hodg-functions-exist esiste una funzione meromorfa non costante $f$ su $X$, e allora $df$ è un differenziale meromorfo non nullo. Quindi i divisori canonici esistono. Se $\omega$ e $\eta$ sono differenziali meromorfi non nulli, allora $\omega = \varphi \eta$ con una funzione meromorfa $\varphi$, e $\operatorname{div} \omega = \operatorname{div} \varphi + \operatorname{div} \eta$ (@prop:sdf-quotient). Viceversa $\operatorname{div} \varphi + \operatorname{div} \eta$ è il divisore di $\varphi \eta$. Quindi i divisori canonici formano esattamente una classe in $\operatorname{Cl}(X)$. Il loro grado è $2g - 2$ per il @thm:sdf-degree, dove $g$ è il genere di $X$. Su $\mathbb{P}^1$ il differenziale $dz$ dà $K = - 2 \infty$ per l'@eq:sdf-sphere-dz. Su $\mathbb{C}/\Lambda$, $dz$ dà $K = 0$. Su $y^2 = x^5 - 1$ si può prendere $K = 2 \infty$ per l'@eq:divl-dx.

## Le classi sulla sfera

::: proposition prop:divl-sphere-classes (Classi di divisori sulla sfera) {lean="none: divisors on the Riemann sphere need the sphere as a complex manifold, which Mathlib does not have"}
Due divisori su $\mathbb{P}^1$ sono linearmente equivalenti se e solo se hanno lo stesso grado. Quindi il grado è un isomorfismo $\operatorname{Cl}(\mathbb{P}^1) \to \mathbb{Z}$.
:::

::: proof
Divisori equivalenti hanno lo stesso grado. Viceversa, sia $D - E = \sum_a n_a \, [a] + n_\infty \, \infty$ di grado $0$, dove $a$ varia su un numero finito di punti di $\mathbb{C}$. La funzione $f = \prod_a (z - a)^{n_a}$ ha ordine $n_a$ in ognuno di questi $a$, e ordine $- \sum_a n_a = n_\infty$ in $\infty$. Quindi $D - E = \operatorname{div} f$.
:::

Quindi ogni divisore di grado $d$ su $\mathbb{P}^1$ è equivalente a $d \, \infty$. Questo è caratteristico della sfera. Supponi che due punti distinti $p$ e $q$ di una superficie compatta $X$ siano linearmente equivalenti. Una funzione con divisore $q - p$ ha esattamente un polo, di ordine $1$, quindi $X$ è biolomorfa a $\mathbb{P}^1$ per il @cor:brc-simple-pole. Su ogni altra superficie compatta, due punti distinti non sono mai equivalenti.

## Le classi su un toro

Su $X = \mathbb{C}/\Lambda$ i punti si possono sommare. La somma di un divisore $D = \sum_a n_a \, [a]$ è il punto $S(D) = \sum_a n_a a$ di $\mathbb{C}/\Lambda$.

::: proposition prop:divl-torus-classes (Classi di divisori su un toro) {lean="none: the proof needs the sum of the zeros minus the poles of an elliptic function, which Mathlib does not have"}
Un divisore $D$ su $\mathbb{C}/\Lambda$ è principale se e solo se $\deg D = 0$ e $S(D) = 0$ in $\mathbb{C}/\Lambda$. L'applicazione
$$ \mathbb{C}/\Lambda \to \operatorname{Cl}^0(\mathbb{C}/\Lambda) , \qquad a \mapsto \text{classe di } [a] - [0] , $$ {#eq:divl-torus-classes}
è un isomorfismo di gruppi.
:::

::: proof
*Le condizioni sono necessarie.* Sia $D = \operatorname{div} f$. Se $f$ è costante, allora $D = 0$. Altrimenti $\deg D = 0$ per il @thm:divl-principal-degree. Solleva $f$ a una funzione ellittica e scegli il vertice del parallelogramma in modo che nessuno zero o polo stia sul bordo. Questo è possibile, poiché gli zeri e i poli incontrano un insieme limitato in un numero finito di punti. Allora il @thm:ell-abel dice che $S(D) = 0$.

*Tre punti con somma $0$.* Dimostriamo che
$$ [a] + [b] + [c] \sim 3 [0] \qquad \text{se } a + b + c = 0 . $$ {#eq:divl-three-points}
Supponi dapprima che $a \neq 0$ e $b \neq 0$. Le funzioni $f = \alpha + \beta \wp + \gamma \wp'$ con $\alpha, \beta, \gamma \in \mathbb{C}$ formano uno spazio di dimensione $3$, poiché $1$, $\wp$ e $\wp'$ hanno ordine $0$, $-2$ e $-3$ in $[0]$. Le condizioni $f(a) = 0$ e $f(b) = 0$, oppure $f(a) = f'(a) = 0$ se $a = b$, sono due equazioni lineari. Esiste quindi una soluzione $f \neq 0$. Il suo unico polo possibile è $[0]$, di ordine al più $3$, quindi $\operatorname{div} f + 3 [0] \geq 0$. Questo divisore ha grado $3$ ed è maggiore o uguale a $[a] + [b]$, quindi è della forma $[a] + [b] + [c']$ per un punto $c'$. Per il primo passo $a + b + c' = 0$, quindi $c' = c$.

Se uno dei tre punti è $0$, nomina i punti in modo che $a = 0$ e $c = - b$. Per $b = 0$ non c'è nulla da dimostrare. Per $b \neq 0$, l'@eq:divl-wp dà $[b] + [- b] \sim 2 [0]$, e aggiungiamo $[0]$ a tutti e due i membri.

*L'applicazione è un omomorfismo.* Siano $a, b \in \mathbb{C}/\Lambda$ e $c = - a - b$. Allora l'@eq:divl-three-points per $a, b, c$ e per $c, -c, 0$ dà
$$ [a] + [b] \sim 3 [0] - [c] \sim [a + b] + [0] . $$
Quindi $([a] - [0]) + ([b] - [0]) \sim [a + b] - [0]$.

*Le condizioni sono sufficienti.* Sia $D = \sum_a n_a \, [a]$ di grado $0$. Allora $D = \sum_a n_a ([a] - [0])$, e per il passo precedente $D \sim [S(D)] - [0]$. Se $S(D) = 0$, allora $D \sim 0$, quindi $D$ è principale. La stessa formula mostra che l'applicazione @eq:divl-torus-classes è suriettiva. È iniettiva, poiché $[a] - [0]$ è principale solo se $a = S([a] - [0]) = 0$.
:::

Quindi su un toro l'unica condizione oltre al grado è data da un punto del toro stesso. La @fig:divl-lattice-sum mostra tre punti con somma $0$, gli zeri di una funzione $\alpha + \beta \wp + \gamma \wp'$. Per $g \geq 2$ il gruppo $\operatorname{Cl}^0(X)$ è più grande di $X$. Il Capitolo 7 mostra che è un toro di dimensione complessa $g$.

::: figure fig:divl-lattice-sum {fig=g6-divl-lattice-sum width=0.62}
Un parallelogramma di $\Lambda$ con $0$ al centro, e tre punti $a$, $b$, $c$ con $a + b + c = 0$. Le frecce sommano $a$ e $b$, e $c$ è il punto opposto di $a + b$. Il divisore $[a] + [b] + [c] - 3 [0]$ è principale.
:::

::: check chk:divl-divisors
1. Sia $D = 2 [1] - 3 [0] + \infty$ su $\mathbb{P}^1$. Trova $\deg D$ e una funzione $f$ con $\operatorname{div} f = D$.
2. Su $\mathbb{C}/\Lambda$, per quali $a$ è $4 [a] - 4 [0]$ principale? Quanti sono questi punti $a$?
3. Su $y^2 = x^5 - 1$, dimostra che $2 Q_0 \sim 2 \infty$ ma $Q_0 \not\sim \infty$.
:::
