---
title: Il moto come curva
source: content/C8-classical-mechanics/01-newton-two-body/01-nwtn-opening.md
source_hash: "91b5af6b"
translator: agent
reviewed_by: ""
---

Un moto di $N$ punti è una curva in $(\mathbb{R}^3)^N$. Per dire quali curve compaiono in natura serve una descrizione dello spazio e del tempo condivisa da tutti gli osservatori, e di una legge che selezioni i moti. Questa sezione fornisce tutti e due [@arnold1989, §§1-2].

## Spazio, tempo e il gruppo galileiano

Un evento è un punto $(t, \mathbf{x})$ di $\mathbb{R} \times \mathbb{R}^3$: un istante e un luogo. Gli osservatori concordano sull'intervallo di tempo $t_2 - t_1$ fra due eventi e sulla distanza $\lvert \mathbf{x}_2 - \mathbf{x}_1 \rvert$ fra due eventi simultanei. Non concordano invece sulla distanza fra eventi a istanti diversi: un passeggero su un treno appoggia una tazza in uno stesso punto del treno, ma in due punti del suolo.

::: definition def:nwtn-galilean-group (Il gruppo galileiano)
Una trasformazione galileiana è una biiezione affine di $\mathbb{R} \times \mathbb{R}^3$ che conserva l'intervallo di tempo fra due eventi qualsiasi e la distanza fra due eventi simultanei qualsiasi. Queste applicazioni formano un gruppo rispetto alla composizione, il **gruppo galileiano**.
:::

::: lean def:nwtn-galilean-group
:::

Tre tipi sono facili da individuare. Siano $\mathbf{u}, \mathbf{b} \in \mathbb{R}^3$, $s \in \mathbb{R}$ e $R \in O(3)$. Il moto uniforme è $g_1(t, \mathbf{x}) = (t, \mathbf{x} + \mathbf{u} t)$, la traslazione è $g_2(t, \mathbf{x}) = (t + s, \mathbf{x} + \mathbf{b})$ e la rotazione è $g_3(t, \mathbf{x}) = (t, R\mathbf{x})$, che può anche contenere una riflessione.

::: proposition prop:nwtn-galilean-structure (La forma di una trasformazione galileiana)
Un'applicazione $g$ di $\mathbb{R} \times \mathbb{R}^3$ è una trasformazione galileiana esattamente quando esistono $s \in \mathbb{R}$, $\mathbf{u}, \mathbf{b} \in \mathbb{R}^3$ e $R \in O(3)$ unici tali che
$$ g(t, \mathbf{x}) = (t + s, \ R\mathbf{x} + \mathbf{u} t + \mathbf{b}) . $$ {#eq:nwtn-galilean}
Quindi ogni trasformazione galileiana è, in modo unico, un prodotto $g_1 \circ g_2 \circ g_3$ di un moto uniforme, una traslazione e una rotazione.
:::

::: proof
Un'applicazione della forma @eq:nwtn-galilean è affine e conserva gli intervalli di tempo. Per due eventi all'istante $t$, le immagini differiscono di $R(\mathbf{x}_2 - \mathbf{x}_1)$, che ha lunghezza $\lvert \mathbf{x}_2 - \mathbf{x}_1 \rvert$. La sua inversa è $(t, \mathbf{x}) \mapsto (t - s, R^{\mathsf T}(\mathbf{x} - \mathbf{u}(t - s) - \mathbf{b}))$.

Viceversa, un'applicazione affine ha la forma $g(t, \mathbf{x}) = (\alpha t + \mathbf{a} \cdot \mathbf{x} + s, \ B\mathbf{x} + \mathbf{u} t + \mathbf{b})$ con una matrice $3 \times 3$ $B$. Se $g$ è galileiana, allora $\alpha(t_2 - t_1) + \mathbf{a} \cdot (\mathbf{x}_2 - \mathbf{x}_1) = t_2 - t_1$ per tutti gli eventi, quindi $\alpha = 1$ e $\mathbf{a} = \mathbf{0}$. Per eventi simultanei le immagini sono simultanee alla distanza $\lvert B(\mathbf{x}_2 - \mathbf{x}_1) \rvert$. Quindi $\lvert B\mathbf{w} \rvert = \lvert \mathbf{w} \rvert$ per ogni $\mathbf{w}$, e $B$ è ortogonale.

I parametri sono unici: $g(0, \mathbf{0}) = (s, \mathbf{b})$, $g(t, \mathbf{0})$ ha come luogo $\mathbf{u} t + \mathbf{b}$, e $g(0, \mathbf{x})$ il luogo $R\mathbf{x} + \mathbf{b}$. Infine, $g_1 \circ g_2 \circ g_3 (t, \mathbf{x}) = (t + s, R\mathbf{x} + \mathbf{b} + \mathbf{u}(t + s))$. Questa coincide con $g$ esattamente quando la traslazione usa $\mathbf{b} - \mathbf{u} s$ al posto di $\mathbf{b}$.
:::

::: lean prop:nwtn-galilean-structure
:::

Quindi il gruppo ha $1 + 3 + 3 + 3 = 10$ parametri, e l'@exr:nwtn-galilean-dimension mostra che è una varietà di dimensione 10.

## Sistemi di riferimento inerziali

Un sistema di riferimento è una scelta delle coordinate $(t, \mathbf{x})$. Galileo descrisse la cabina di una nave in acqua calma: al suo interno, nessun esperimento rivela se la nave si muove.

::: definition def:nwtn-inertial-frame (Sistema di riferimento inerziale) {lean="none: it is a principle about nature and not a definition inside mathematics"}
Il principio di relatività di Galileo afferma che esistono sistemi di riferimento, i **sistemi di riferimento inerziali**, tali che ogni trasformazione galileiana di un sistema inerziale è ancora un sistema inerziale. Le leggi del moto di un sistema chiuso hanno la stessa forma in ogni sistema di riferimento inerziale. Un sistema chiuso è un sistema di punti su cui niente agisce dall'esterno.
:::

Il principio è un dato di esperienza, non un teorema. Non vale su una giostra in rotazione, dove gli oggetti sembrano muoversi lateralmente senza una causa. La @fig:nwtn-galilean mostra un moto in due sistemi di riferimento inerziali. Le traiettorie sono diverse, ma le accelerazioni coincidono.

::: figure fig:nwtn-galilean {fig=c8-nwtn-galilean width=1.0}
Un sasso si trova in $(t, 2t - t^2/2)$ nel sistema $K$, agli istanti $0, 0.5, \dots, 4$. Nel sistema $K'$, che si muove con velocità $(1.5, 0)$, il sasso si trova in $(-0.5 t, 2t - t^2/2)$. Gli archi sono diversi, ma l'accelerazione $(0, -1)$ (frecce) è la stessa.
:::

## Le equazioni di Newton

Il principio di determinismo di Newton afferma che le posizioni e le velocità di tutti i punti a un dato istante fissano l'intero moto. Fissa quindi le accelerazioni. Per $N$ punti con masse $m_i > 0$ e $\mathbf{x} = (\mathbf{x}_1, \dots, \mathbf{x}_N)$, le equazioni
$$ m_i \, \mathbf{x}_i'' = \mathbf{F}_i(\mathbf{x}, \mathbf{x}', t), \qquad i = 1, \dots, N , $$ {#eq:nwtn-newton}
sono le **equazioni di Newton**, e $\mathbf{F}_i$ è la forza sul punto $i$. La fisica determina le forze sperimentalmente, come la legge di gravitazione. La matematica le prende come date.

Con $\mathbf{v} = \mathbf{x}'$, @eq:nwtn-newton diventa il sistema $\mathbf{x}' = \mathbf{v}$, $\mathbf{v}_i' = \mathbf{F}_i/m_i$ del primo ordine in $\mathbb{R}^{6N}$. D'ora in poi le forze sono di classe $C^1$, quindi sono localmente lipschitziane. Allora il teorema di Picard-Lindelöf (@thm:exu-picard-lindelof) garantisce esattamente una soluzione per ogni istante, posizione e velocità iniziali. La matematica è in accordo con il principio di determinismo.

## Che cosa dice la relatività sulle forze

Siano le forze di un sistema chiuso definite su un insieme di $(\mathbf{x}, \mathbf{v}, t)$ che ogni trasformazione galileiana manda in se stesso, dove $\mathbf{x}$ e $\mathbf{v}$ riguardano tutti i punti insieme. La gravitazione è definita dove nessun paio di punti coincide. Una trasformazione galileiana $g$ porta ogni evento $(t, \mathbf{x}_i(t))$ di un moto in $g(t, \mathbf{x}_i(t))$. Per la @def:nwtn-inertial-frame l'immagine di ogni moto è di nuovo un moto.

::: proposition prop:nwtn-galilean-invariance (Invarianza galileiana delle forze)
Supponi che ogni trasformazione galileiana mandi le soluzioni dell'@eq:nwtn-newton in soluzioni. Allora:

1. le forze non dipendono da $t$;
2. dipendono dalle posizioni e dalle velocità solo attraverso le differenze $\mathbf{x}_i - \mathbf{x}_j$ e $\mathbf{x}_i' - \mathbf{x}_j'$;
3. $\mathbf{F}_i(R\mathbf{x}, R\mathbf{v}) = R \, \mathbf{F}_i(\mathbf{x}, \mathbf{v})$ per ogni $R \in O(3)$, dove $R$ agisce su ogni punto.
:::

::: proof
Sia $g$ la trasformazione con i parametri dell'@eq:nwtn-galilean. L'immagine di una soluzione è $\mathbf{y}_i(t + s) = R\mathbf{x}_i(t) + \mathbf{u} t + \mathbf{b}$. Allora $\mathbf{y}_i' = R\mathbf{x}_i' + \mathbf{u}$ e $\mathbf{y}_i'' = R\mathbf{x}_i''$. Poiché $\mathbf{y}$ è una soluzione,
$$ R \, \mathbf{F}_i(\mathbf{x}, \mathbf{x}', t) = \mathbf{F}_i(R\mathbf{x} + \mathbf{u} t + \mathbf{b}, \ R\mathbf{x}' + \mathbf{u}, \ t + s) . $$
Per il @thm:exu-picard-lindelof una soluzione passa per ogni $(\mathbf{x}, \mathbf{v})$ a ogni istante $t$, quindi questa uguaglianza vale su tutto l'insieme. Con $R = I$ e $\mathbf{u} = \mathbf{b} = \mathbf{0}$ si ottiene la parte 1. Con $R = I$, $s = 0$, $\mathbf{u} = \mathbf{0}$ e $\mathbf{b} = -\mathbf{x}_1$, le forze coincidono con i loro valori nei punti $\mathbf{x}_j - \mathbf{x}_1$. Con $t = 0$, $\mathbf{b} = \mathbf{0}$ e $\mathbf{u} = -\mathbf{v}_1$ lo stesso vale per le velocità. Questa è la parte 2. La parte 3 è il caso $s = 0$, $\mathbf{u} = \mathbf{b} = \mathbf{0}$.
:::

::: lean prop:nwtn-galilean-invariance
:::

::: example ex:nwtn-inertia (Un punto nello spazio vuoto)
Per un singolo punto non ci sono differenze, quindi la forza $\mathbf{F}$ è un vettore costante. Per la parte 3 con $R = -I$, $-\mathbf{F} = \mathbf{F}$, quindi $\mathbf{F} = \mathbf{0}$. Il punto si muove di moto rettilineo uniforme. Questa è la legge d'inerzia di Galileo, la prima legge di Newton.
:::

::: pitfall pit:nwtn-frame-earth (La Terra non è un sistema di riferimento inerziale esatto)
Il suolo ruota una volta al giorno, quindi un sistema di riferimento legato ad esso non è inerziale. Per moti brevi e lenti l'errore è piccolo. Questo capitolo usa solo sistemi di riferimento inerziali.
:::

::: check chk:nwtn-opening
1. L'applicazione $(t, \mathbf{x}) \mapsto (2t, \mathbf{x})$ è una trasformazione galileiana? E $(t, \mathbf{x}) \mapsto (t, \mathbf{x} + (t^2, 0, 0))$?
2. Le applicazioni $(t, \mathbf{x}) \mapsto (t + 1, \mathbf{x})$ e $(t, \mathbf{x}) \mapsto (t, \mathbf{x} + \mathbf{u} t)$ commutano?
3. Su un singolo punto può agire la forza $-\mathbf{x}$ in ogni sistema di riferimento inerziale?
:::
