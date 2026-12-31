---
title: Semirette, rette e geodetiche chiuse
source: content/G8-riemannian-geometry/06-hopf-rinow-theorem/07-hori-closed.md
source_hash: "9b2b4518"
translator: agent
reviewed_by: ""
---

## Semirette

::: definition def:hori-ray (Semiretta e retta)
Sia $M$ una varietà riemanniana connessa. Una **semiretta geodetica** è una geodetica $\gamma \colon [0, \infty) \to M$ di velocità unitaria che è minima tra due qualsiasi dei suoi punti: $d(\gamma(s), \gamma(t)) = |s - t|$ per ogni $s, t \ge 0$. Una **retta geodetica** è una geodetica $\gamma \colon \mathbb{R} \to M$ con la stessa proprietà per ogni $s, t \in \mathbb{R}$.
:::

In $\mathbb{R}^n$ e $\mathbb{H}^n$ ogni geodetica di velocità unitaria è una retta. Sul cilindro $S^1 \times \mathbb{R}$ una geodetica che compie un giro completo non è una semiretta, poiché dopo mezzo giro l'altro lato è più breve. Le generatrici $\{\theta\} \times \mathbb{R}$ sono rette. Una varietà compatta non ha semirette, poiché la sua distanza è limitata.

::: proposition prop:hori-ray (Esistenza delle semirette)
Sia $M$ completa, connessa e non compatta. Allora da ogni punto $p \in M$ parte una semiretta.
:::

::: proof
Per il @thm:hori-hopf-rinow (b), $M$ non è limitata. Esistono quindi punti $q_k$ con $r_k = d(p, q_k) \to \infty$. Sia $t \mapsto \exp_p(tv_k)$, $0 \le t \le r_k$, con $|v_k| = 1$ una geodetica minima da $p$ a $q_k$. La sfera unitaria di $T_pM$ è compatta. Si può quindi estrarre una sottosuccessione con $v_k \to v$. Siano $s, t \ge 0$. Per $k$ sufficientemente grande si ha $r_k \ge s, t$, quindi $d(\exp_p(sv_k), \exp_p(tv_k)) = |s - t|$. L'applicazione $\exp_p$ e la distanza sono continue. Quindi $d(\exp_p(sv), \exp_p(tv)) = |s - t|$ e $t \mapsto \exp_p(tv)$ è una semiretta.
:::

Una retta può non esistere. La varietà ne ha una se un insieme compatto la divide in parti di cui due non sono limitate (@exr:hori-line).

## Geodetiche chiuse

::: definition def:hori-closed-geodesic (Geodetica chiusa)
Una **geodetica chiusa** è una geodetica $\gamma \colon \mathbb{R} \to M$ non costante dotata di un periodo $T > 0$: $\gamma(t + T) = \gamma(t)$ per ogni $t$. La sua lunghezza è quella di un periodo minimo.
:::

Non ha un angolo in $\gamma(0) = \gamma(T)$. Una geodetica che ritorna semplicemente al punto di partenza può invece averne uno.

Un laccio è un'applicazione continua $c \colon [0, 1] \to M$ con $c(0) = c(1)$. Due lacci sono liberamente omotopi se tra i due esiste un'omotopia formata solo da lacci. Il punto base può muoversi. Le classi sono le classi di omotopia libera. Una classe è banale se contiene un laccio costante.

::: lemma lem:hori-near-loops (Lacci vicini)
Sia $M$ una varietà riemanniana compatta e connessa. Esiste un $\delta > 0$ con le proprietà seguenti.

1. Se $d(x, y) < \delta$ esiste un'unica geodetica minima $[0, 1] \to M$ da $x$ a $y$, e la sua velocità $V(x, y) \in T_xM$ in $x$ è una funzione liscia di $(x, y)$.
2. Se i lacci $c_0, c_1$ soddisfano $d(c_0(t), c_1(t)) < \delta$ per ogni $t$, sono liberamente omotopi. Un laccio di lunghezza minore di $\delta$ appartiene alla classe banale.
:::

::: proof
Copri $M$ con gli insiemi $W$ del @lem:rgeo-uniformly-normal. Lo spazio compatto $M$ ha un numero di Lebesgue $\delta$ per questo ricoprimento: due punti con $d(x, y) < \delta$ appartengono a uno stesso $W$. Per il @thm:rgeo-locally-shortest esiste un'unica geodetica minima da $x$ a $y$, ed è $\exp_x(tv)$ con il vettore $v$ del lemma. Questo dimostra la parte 1. Per la parte 2 l'omotopia è $H(s, t) = \exp_{c_0(t)}(s \, V(c_0(t), c_1(t)))$. È continua e ogni $H(s, \cdot)$ è un laccio. Un laccio $c$ di lunghezza minore di $\delta$ soddisfa $d(c(t), c(0)) < \delta$ per ogni $t$, quindi è omotopo a un laccio costante.
:::

::: theorem thm:hori-closed-geodesic (Lacci minimi di una classe)
Sia $M$ una varietà riemanniana compatta e connessa e sia $\mathcal{C}$ una classe di omotopia libera di lacci non banale. Allora $\mathcal{C}$ contiene un laccio di lunghezza minima. Ognuno di questi lacci è una geodetica chiusa, se ha velocità costante.
:::

::: proof
*Idea: per il teorema di Ascoli esiste un limite di lacci le cui lunghezze tendono all'estremo inferiore. Un angolo nel limite permetterebbe un laccio più breve.*

Sia $\delta$ quello del @lem:hori-near-loops e sia $\ell$ l'estremo inferiore delle lunghezze dei lacci di $\mathcal{C}$.

*Geodetiche spezzate.* Sia $c \in \mathcal{C}$. Scegli una partizione tale che l'immagine di ogni parte $[t_{i-1}, t_i]$ abbia diametro minore di $\frac{\delta}{2}$. Sostituisci ogni parte con la geodetica minima tra i suoi estremi. Il nuovo laccio dista meno di $\delta$ da $c$, quindi appartiene a $\mathcal{C}$. Non è più lungo di $c$. Quindi $\ell$ è finita ed esistono geodetiche spezzate $c_k \in \mathcal{C}$ di velocità costante con $\ell_k \to \ell$. Per il @lem:hori-near-loops, $\ell \ge \delta > 0$. Si può assumere $\ell_k \le \ell + 1$.

*Un limite.* Per la @prop:pou-compact-embedding esiste un embedding $\iota \colon M \to \mathbb{R}^N$. La funzione continua $|d\iota(v)|$ raggiunge un massimo $\Lambda$ sui versori della compatta $M$. Quindi $|\iota(x) - \iota(y)| \le \Lambda \, d(x, y)$, come mostrano le lunghezze delle curve. Così
$$ |\iota(c_k(s)) - \iota(c_k(t))| \le \Lambda \, d(c_k(s), c_k(t)) \le \Lambda(\ell + 1) |s - t| . $$ {#eq:hori-equicontinuous}
Le applicazioni $\iota \circ c_k \colon [0, 1] \to \mathbb{R}^N$ sono equicontinue e limitate. Per il @thm:fsp-ascoli e la @prop:fsp-comparison una sottosuccessione converge uniformemente. Il limite ha valori nell'insieme compatto $\iota(M)$. L'applicazione inversa $\iota(M) \to M$ è uniformemente continua rispetto alla distanza $d$, poiché $\iota(M)$ è compatta. Esiste quindi un laccio $c$ in $M$ tale che $d(c_k(t), c(t)) \to 0$ uniformemente in $t$.

Per il @lem:hori-near-loops $c$ è liberamente omotopo a $c_k$ per $k$ sufficientemente grande, quindi $c \in \mathcal{C}$. Per il @lem:hori-semicontinuous $L(c) \le \ell$, quindi $L(c) = \ell$. Il limite di $d(c_k(s), c_k(t)) \le \ell_k |s - t|$ è $d(c(s), c(t)) \le \ell |s - t|$.

*Niente angoli.* Estendi $c$ a $\mathbb{R}$ con periodo $1$. L'ultima disuguaglianza resta valida. Siano $s < t$ con $\ell(t - s) < \frac{\delta}{2}$. Affermiamo che $d(c(s), c(t)) = \ell(t - s)$. In caso contrario, sostituisci $c$ su $[s, t]$ con la geodetica minima da $c(s)$ a $c(t)$, e sia $c'$ il nuovo laccio, da $s$ a $s + 1$. Su $[s, t]$ tutti e due i lacci restano a distanza minore di $\frac{\delta}{2}$ da $c(s)$, quindi $c'$ è liberamente omotopo a $c$. La parte di $c$ su $[t, s + 1]$ ha lunghezza al massimo $\ell(1 - (t - s))$. Quindi $L(c') < \ell(t - s) + \ell(1 - (t - s)) = \ell$, e questo contraddice la scelta di $\ell$. Questo dimostra l'affermazione, e per il @lem:hori-metric-geodesic $c$ è una geodetica su $\mathbb{R}$. Ha periodo $1$ e velocità $\ell > 0$. Questo passaggio usa solo che $c$ ha velocità costante e lunghezza $\ell$, quindi vale per ogni laccio minimo di $\mathcal{C}$.
:::

Nell'ultimo passaggio $s$ può essere qualsiasi istante, quindi il limite non ha angoli nemmeno nel punto base.

::: example ex:hori-torus-classes (Tori piatti)
Un laccio in $\mathbb{R}^2/\mathbb{Z}^2$ si solleva a una curva in $\mathbb{R}^2$ da $x$ a $x + (a, b)$ con $(a, b) \in \mathbb{Z}^2$. Anche un'omotopia di lacci si solleva, quindi $(a, b)$ non cambia e determina la classe. La curva ha lunghezza almeno $\sqrt{a^2 + b^2}$, con uguaglianza per il segmento. Quindi i lacci minimi della classe $(1, 2)$ sono i segmenti con direzione $(1, 2)$ e la loro lunghezza è $\sqrt5$. La @fig:hori-classes mostra sei classi. Per ogni punto passa un laccio di questo tipo, quindi il laccio minimo non è unico.
:::

::: figure fig:hori-classes {fig=g8-hori-classes width=1.0}
Un laccio minimo di sei classi $(a, b)$ sul toro quadrato, disegnato nel quadrato unitario con i lati opposti identificati.
:::

::: example ex:hori-cylinder-geodesic (Il cilindro iperbolico)
Un laccio che avvolge una volta il cilindro $C_\lambda$ dell'@ex:hori-hyperbolic-cylinder si solleva a una curva da $(s, \varphi)$ a $(s + \log\lambda, \varphi)$. Per l'@eq:hori-cylinder la sua lunghezza è almeno $\int |ds|/\sin\varphi \ge \log\lambda$. L'uguaglianza vale solo per $\varphi = \frac{\pi}{2}$. Questa classe ha quindi lunghezza minima $\log\lambda$ e il laccio minimo è l'immagine della semiretta $x = 0$.

Non esiste altra geodetica chiusa, a meno del parametro. Sia $\tilde{\gamma}$ un sollevamento di una geodetica chiusa a $\mathbb{H}^2$. Allora $\tilde{\gamma}(t + T) = \lambda^k \tilde{\gamma}(t)$ per un certo $k$, con $k \ne 0$, poiché $\mathbb{H}^2$ non ha geodetiche chiuse. L'immagine di $\tilde{\gamma}$ è quindi invariante per $z \mapsto \lambda^k z$. Una semicirconferenza e una semiretta $x = x_0 \ne 0$ non lo sono, quindi è la semiretta $x = 0$.
:::

La superficie $C_\lambda$ non è compatta, ma il laccio minimo esiste. In generale non è così.

::: example ex:hori-horn (Una classe senza laccio minimo)
Sia $M = \mathbb{R} \times S^1$ con la metrica $dr^2 + e^{-2r} d\theta^2$. È completa per l'@exr:rgeo-cylinder. La circonferenza all'altezza $r$ ha lunghezza $2\pi e^{-r}$, che tende a $0$ per $r \to \infty$. Tutte queste circonferenze appartengono a un'unica classe, non banale. L'estremo inferiore delle lunghezze è quindi $0$ e nessun laccio della classe ha lunghezza $0$ (@fig:hori-horn).
:::

::: figure fig:hori-horn {fig=g8-hori-horn width=0.85}
La parte $r \ge 0$ del corno è la superficie di rotazione in $\mathbb{R}^3$ di raggio $e^{-r}$. Le circonferenze a $r = 0$, $0.5$, $1$, $1.5$ e $2$ appartengono a un'unica classe. Le loro lunghezze sono $6.28$, $3.81$, $2.31$, $1.40$ e $0.85$.
:::

::: check chk:hori-closed
1. Dal punto più basso del paraboloide $z = x^2 + y^2$ parte una semiretta geodetica?
2. In quale passaggio della dimostrazione del @thm:hori-closed-geodesic fallisce il corno?
3. La classe dei lacci costanti su $S^2$ è l'unica classe. Che cosa afferma il teorema sulle geodetiche chiuse di $S^2$?
:::
