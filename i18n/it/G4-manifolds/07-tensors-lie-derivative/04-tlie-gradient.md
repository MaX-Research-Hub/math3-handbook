---
title: Il gradiente e gli isomorfismi musicali
source: content/G4-manifolds/07-tensors-lie-derivative/04-tlie-gradient.md
source_hash: "8ab36cab"
translator: agent
reviewed_by: ""
---

In N2 il [[gradient|gradiente]] di una funzione su $\mathbb{R}^n$ è il vettore delle sue derivate parziali, e il differenziale è l'applicazione lineare $\mathbf{v} \mapsto \nabla f \cdot \mathbf{v}$. Il prodotto scalare trasforma il covettore $df_{\mathbf{p}}$ nel vettore $\nabla f(\mathbf{p})$. Su una varietà non esiste un prodotto scalare, e $df$ non ha un vettore associato. Una metrica riemanniana ne fornisce uno.

## Abbassare e alzare

Sia $V$ uno spazio vettoriale con un prodotto scalare $\langle \cdot, \cdot \rangle$. Ogni vettore $v$ determina il covettore $v^\flat = \langle v, \cdot \rangle$. L'applicazione $v \mapsto v^\flat$ da $V$ a $V^*$ è lineare e iniettiva, poiché $v^\flat(v) = \lvert v \rvert^2 > 0$ per $v \ne 0$. I due spazi hanno la stessa dimensione, quindi si tratta di un isomorfismo. Indichiamo con $\omega \mapsto \omega^\sharp$ la sua inversa: $\omega^\sharp$ è il vettore tale che $\langle \omega^\sharp, w \rangle = \omega(w)$ per ogni $w$. In una base con matrice $G = (g_{ij})$ del prodotto scalare e matrice inversa $G^{-1} = (g^{ij})$,
$$ (v^\flat)_i = \sum_j g_{ij} \, v^j , \qquad (\omega^\sharp)^i = \sum_j g^{ij} \, \omega_j . $$ {#eq:tlie-musical}
Le componenti di un vettore portano l'indice in alto e quelle di un covettore lo portano in basso, quindi $\flat$ abbassa l'indice e $\sharp$ lo alza. In una base ortonormale $G = I$, e le due applicazioni lasciano invariate le componenti.

Sia $(M, g)$ una varietà riemanniana. Su ogni spazio tangente, $g_p$ fornisce le applicazioni $\flat \colon T_pM \to T_p^*M$ e $\sharp \colon T_p^*M \to T_pM$. In una carta sono date dall'@eq:tlie-musical, dove le $g_{ij}$ sono lisce e così pure le $g^{ij}$, per la formula della matrice inversa con i cofattori e il determinante. Quindi $\flat$ è un'applicazione liscia $TM \to T^*M$, lineare e biiettiva su ogni fibra, con inversa liscia $\sharp$. È un isomorfismo di fibrati vettoriali (@lem:vbd-fibrewise-iso). Queste due applicazioni sono gli **isomorfismi musicali**, così chiamati in riferimento ai simboli $\flat$ e $\sharp$ della musica. Un campo vettoriale liscio $X$ determina il campo di covettori liscio $X^\flat$, e un campo di covettori liscio $\omega$ determina il campo vettoriale liscio $\omega^\sharp$.

Per $\bar{g}$ su $\mathbb{R}^n$, $g_{ij} = \delta_{ij}$, quindi un campo vettoriale e il suo campo di covettori hanno le stesse componenti. È per questo che in N2 si può scrivere l'integrale di linea di un campo vettoriale $\mathbf{F}$ come integrale della forma $F_1 \, dx^1 + \dots + F_n \, dx^n$. Su una varietà riemanniana l'integrale di linea di $X^\flat$ lungo $\gamma$ è $\int_a^b \langle X, \gamma' \rangle_g \, dt$, il lavoro del campo $X$ lungo $\gamma$.

## Il gradiente

::: definition def:tlie-gradient (Gradiente)
Sia $(M, g)$ una varietà riemanniana e sia $f \in C^\infty(M)$. Il **gradiente riemanniano** di $f$ è il campo vettoriale liscio $\operatorname{grad} f = (df)^\sharp$. Così in ogni punto $p$,
$$ \langle \operatorname{grad} f(p), v \rangle_g = df_p(v) = v f \qquad \text{per ogni } v \in T_pM . $$ {#eq:tlie-gradient}
:::

::: lean def:tlie-gradient
:::

In una carta, @eq:tlie-musical e le componenti $\partial f/\partial x^j$ di $df$ danno
$$ \operatorname{grad} f = \sum_{i, j} g^{ij} \, \frac{\partial f}{\partial x^j} \, \frac{\partial}{\partial x^i} . $$ {#eq:tlie-gradient-coordinates}
Per $\bar{g}$ questo è il gradiente di N2. In coordinate polari, con $g = dr^2 + r^2 \, dt^2$ e $g^{-1} = \operatorname{diag}(1, r^{-2})$, si ha $\operatorname{grad} f = f_r \, \partial_r + r^{-2} f_t \, \partial_t$. Il termine $r^{-2}$ mostra che il gradiente non è il vettore delle derivate parziali, a meno che la carta non sia ortonormale.

Le proprietà del gradiente in N2 vengono dall'@eq:tlie-gradient e valgono su ogni varietà riemanniana.

1. $\operatorname{grad} f(p) = 0$ esattamente quando $df_p = 0$, cioè nei punti critici di $f$.
2. Se $v$ è tangente all'insieme di livello di $f$ per $p$, allora $vf = 0$, quindi $v$ è ortogonale a $\operatorname{grad} f(p)$.
3. Per un versore $v$, $vf = \langle \operatorname{grad} f, v \rangle_g \le \lvert \operatorname{grad} f \rvert_g$ per la disuguaglianza di Cauchy-Schwarz, con uguaglianza quando $v$ è il versore nella direzione del gradiente. Quindi il gradiente indica la direzione di massima crescita, e la sua lunghezza è la velocità di crescita.
4. Lungo una curva integrale $\gamma$ di $\operatorname{grad} f$, $(f \circ \gamma)' = df(\gamma') = \lvert \operatorname{grad} f \rvert_g^2 \ge 0$, quindi $f$ cresce.

Il gradiente dipende dalla metrica, mentre il differenziale no. Su una sottovarietà di $\mathbb{R}^N$ con la metrica indotta è una proiezione.

::: proposition prop:tlie-gradient-height (Il gradiente dell'altezza sulla sfera) {lean="none: this library has not stated it yet"}
Sia $M \subseteq \mathbb{R}^N$ una sottovarietà regolare con la metrica indotta, e sia $f = F|_M$ per una funzione liscia $F$ su un insieme aperto di $\mathbb{R}^N$ che contiene $M$. Allora $\operatorname{grad} f(p)$ è la proiezione ortogonale di $\nabla F(p)$ su $T_pM$. Per l'altezza $h(x, y, z) = z$ sulla sfera rotonda $S^2$,
$$ \operatorname{grad} h(p) = \mathbf{e}_3 - z \, p , \qquad p = (x, y, z) . $$ {#eq:tlie-gradient-height}
Questo campo è $0$ solo ai poli. In ogni altro punto è tangente al meridiano per $p$, punta al polo nord e ha lunghezza $\sqrt{1 - z^2}$.
:::

::: proof
Sia $P \nabla F(p)$ la proiezione. Per $v \in T_pM$, $\langle P\nabla F(p), v \rangle = \nabla F(p) \cdot v = dF_p(v) = df_p(v)$, poiché $\nabla F(p) - P\nabla F(p)$ è ortogonale a $T_pM$. Per l'@eq:tlie-gradient, $P\nabla F(p) = \operatorname{grad} f(p)$. Su $S^2$, $T_pS^2 = p^\perp$, e la proiezione di $\nabla h = \mathbf{e}_3$ è $\mathbf{e}_3 - (\mathbf{e}_3 \cdot p) \, p = \mathbf{e}_3 - zp$. Il quadrato della sua lunghezza è $1 - 2z^2 + z^2 = 1 - z^2$, che è $0$ solo per $z = \pm 1$. Negli altri punti, il vettore sta nel piano per $0$, $p$ e $\mathbf{e}_3$, che incontra $S^2$ lungo il meridiano per $p$. È tangente a $S^2$, quindi è tangente a questa circonferenza massima. Il suo prodotto con $\mathbf{e}_3$ è $1 - z^2 > 0$, quindi punta verso nord.
:::

Così le curve integrali di $\operatorname{grad} h$ sono i meridiani, percorsi dal polo sud al polo nord. Ogni curva tende al minimo di $h$ per $t \to -\infty$ e al massimo per $t \to +\infty$. Non raggiunge mai un polo, poiché lì il campo è $0$. Nella carta stereografica $\varphi_N$ dal polo nord, il gradiente è il campo radiale $u \, \partial_u + v \, \partial_v$ (@exr:tlie-sphere-gradient). Le sue curve integrali sono i raggi $t \mapsto e^t (u_0, v_0)$, che partono dall'origine e vanno all'infinito.

::: example ex:tlie-torus-gradient (Il gradiente dell'altezza sul toro)
Sia $T$ il toro in piedi @eq:sie-upright-torus, con l'altezza $h = (2 + \cos v) \sin u$ dell'@ex:sie-torus-height. È il toro @eq:smf-torus con $a = 2$ e $b = 1$, con gli assi $y$ e $z$ scambiati. Questo scambio conserva il prodotto scalare, quindi la metrica indotta è $(2 + \cos v)^2 \, du^2 + dv^2$ per l'@eq:tlie-torus-metric. Per l'@eq:tlie-gradient-coordinates,
$$ \operatorname{grad} h = \frac{\cos u}{2 + \cos v} \, \frac{\partial}{\partial u} - \sin u \sin v \, \frac{\partial}{\partial v} . $$ {#eq:tlie-torus-gradient}
Il gradiente è $0$ esattamente dove $\cos u = 0$ e $\sin v = 0$: nei quattro punti critici dell'@ex:sie-torus-height, con le altezze $3$, $1$, $-1$ e $-3$. La @fig:tlie-gradient disegna il campo e alcune delle sue curve integrali.
:::

::: figure fig:tlie-gradient {fig=g4-tlie-gradient width=1.0}
Il gradiente dell'altezza sul toro in piedi. (a) Il toro con le frecce di $\operatorname{grad} h$ e i suoi quattro zeri: il punto più alto, il punto più alto e quello più basso del foro, e il punto più basso. (b) Il campo @eq:tlie-torus-gradient nel quadrato degli angoli $(u, v)$, con le curve integrali. La maggior parte delle curve tende al minimo $(-\pi/2, 0)$ per $t \to -\infty$ e al massimo $(\pi/2, 0)$ per $t \to +\infty$. In ogni zero con altezza $\pm 1$, due curve vi tendono per $t \to -\infty$ e due per $t \to +\infty$.
:::

La maggior parte delle curve integrali del flusso del gradiente parte dal basso e tende verso l'alto. Poche altre tendono a uno dei due punti di altezza $\pm 1$, dove la curva di livello di $h$ incontra se stessa. Nessuna curva raggiunge uno zero in tempo finito. In questi due punti l'altezza cresce lungo alcune direzioni e decresce lungo altre, come su una sella. La teoria di Morse studia una varietà attraverso immagini come queste: il numero degli zeri di ogni tipo, qui un minimo, due selle e un massimo, è legato alla forma di $M$.

::: check chk:tlie-gradient
1. Su $\mathbb{R}^2$ con la metrica $g = 4 \, dx^2 + dy^2$, trova $(\partial_x)^\flat$, $(dx)^\sharp$ e $\operatorname{grad}(x + y)$.
2. Usa l'@eq:tlie-gradient-height per trovare il gradiente di $h$ in $p = (0.6, 0, 0.8)$ su $S^2$, e verifica che è tangente a $S^2$.
3. Sul toro @eq:tlie-torus-metric, trova $\operatorname{grad} f$ per la funzione $f = \cos v$.
:::
