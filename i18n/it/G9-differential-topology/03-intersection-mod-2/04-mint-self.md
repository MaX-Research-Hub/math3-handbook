---
title: Curve che si incontrano
source: content/G9-differential-topology/03-intersection-mod-2/04-mint-self.md
source_hash: "6c126449"
translator: agent
reviewed_by: ""
---

Sposta leggermente una curva da un lato. Nel piano la curva spostata non incontra la prima. Nel nastro di Möbius non può non incontrarla. Il numero $S \cdot S$ misura questo, e nel piano proiettivo è $1$ per una retta.

## Sezioni e autointersezione

Una sezione continua $s$ di un fibrato vettoriale $E \to B$ è un'applicazione in $E$, e possiamo contare i suoi incontri con la sezione nulla $B_0 \subset E$. Uno zero $b$ di $s$ è *non degenere* se $s$ è liscia vicino a $b$ e, in un riferimento locale, le componenti di $s$ hanno derivata invertibile in $b$. Questo significa che $s$ è trasversale a $B_0$ in $b$.

::: lemma lem:mint-sections (Zeri delle sezioni) {lean="none: Mathlib has no transversality of maps to a submanifold"}
Sia $B$ una varietà compatta senza bordo ed $E \to B$ un fibrato vettoriale liscio di rango $\dim B$.

1. Il numero $I_2(s, B_0)$ è lo stesso per tutte le sezioni continue $s$ di $E$. Se tutti gli zeri di $s$ sono non degeneri, è la parità del loro numero. Se qualche sezione non ha zeri, è $0$.
2. Sia $S$ una sottovarietà compatta senza bordo di una varietà $N$ senza bordo, con $\dim N = 2 \dim S$. Allora $S \cdot S$ è il numero della parte 1 per il fibrato normale $\nu_S$.
:::

::: proof
1. La sezione nulla è un sottoinsieme chiuso di $E$ e una sottovarietà di dimensione $\dim B$, e $\dim E = 2 \dim B$. L'omotopia $(b, t) \mapsto (1 - t)s(b)$ collega $s$ alla sezione nulla, quindi tutte le sezioni sono omotope. Ora usa il @thm:mint-homotopy e conta con $s$ stessa.

2. Per il @lem:trnv-compact-tube esistono $c > 0$ e un diffeomorfismo $e$ dai vettori di $\nu_S$ di lunghezza minore di $c$ a un intorno di $S$, che è l'identità su $S$. Per il @thm:trnv-homotopy, per applicazioni nell'insieme di questi vettori, la sezione nulla $s_0$ è omotopa a un'applicazione $g$ trasversale alla sezione nulla. Allora $e \circ g$ è omotopa a $e \circ s_0$, l'inclusione di $S$. È trasversale a $S$, e i suoi punti sopra $S$ sono i punti di $g$ sopra la sezione nulla. Quindi tutti e due i numeri sono la parità del numero di questi punti.
:::

## Curve a un lato

::: definition def:mint-one-sided (Curve a un lato e a due lati) {lean="none: Mathlib has no normal bundle of a submanifold"}
Sia $C$ una sottovarietà compatta, connessa, di dimensione $1$, senza bordo, in una superficie $N$ senza bordo. Se il fibrato normale $\nu_C$ è banale, $C$ è una *curva a due lati*. Altrimenti $C$ è una **curva a un lato**.
:::

::: proposition prop:mint-one-sided (Un numero decide) {lean="none: Mathlib has no normal bundle of a submanifold"}
Sia $C \subset N$ come nella @def:mint-one-sided.

1. Se $C$ è a due lati, $C \cdot C = 0$, e un intorno di $C$ è diffeomorfo a $S^1 \times \mathbb{R}$, con $C$ come $S^1 \times \{0\}$.
2. Se $C$ è a un lato, $C \cdot C = 1$, e un intorno di $C$ è diffeomorfo al nastro di Möbius aperto $E_1$ dell'@ex:vbd-mobius-band, con $C$ come sua sezione nulla.
3. In una superficie orientabile tutte queste curve sono a due lati.
:::

::: proof
La curva è diffeomorfa a $S^1$. Sia quindi $\gamma \colon \mathbb{R} \to C$ una parametrizzazione di periodo $2\pi$. Scegli una metrica e un versore $\mathbf{n}(0)$ di $\nu_C$ in $\gamma(0)$. Ogni fibra di $\nu_C$ ha due versori. Esiste quindi un prolungamento liscio $\mathbf{n}(t)$ lungo $\gamma$, e $\mathbf{n}(t + 2\pi) = \pm\mathbf{n}(t)$, con lo stesso segno per ogni $t$.

Se il segno è $+$, allora $\mathbf{n}$ è una sezione di $\nu_C$ senza zeri. Quindi $\nu_C$ è banale, e $C \cdot C = 0$ per il @lem:mint-sections.

Se il segno è $-$, allora $[t, v] \mapsto v\,\mathbf{n}(t)$ è un isomorfismo $E_1 \to \nu_C$. La formula
$$ s(\gamma(t)) = \cos (t / 2)\,\mathbf{n}(t) $$ {#eq:mint-half-angle}
definisce una sezione, poiché tutti e due i fattori cambiano segno quando $t$ cresce di $2\pi$. Su $C$ essa ha uno zero, in $t = \pi$, e lì la derivata di $\cos (t/2)$ è $-\frac12$. Quindi $C \cdot C = 1$, e $\nu_C$ non è banale, perché un fibrato banale ammette una sezione senza zeri.

L'intorno nelle parti 1 e 2 è quello del @lem:trnv-compact-tube, dopo una dilatazione $v \mapsto v / \sqrt{1 - |v|^2/c^2}$ dei vettori corti a tutti i vettori. Per la parte 3, $E_1$ non è orientabile per la @prop:stk-mobius, e un sottoinsieme aperto di una varietà orientabile è orientabile.
:::

La @fig:mint-mobius (a) e (b) mostrano i due segni.

::: figure fig:mint-mobius {fig=g9-mint-mobius width=0.9}
I lati con marche uguali sono incollati in modo che le frecce coincidano. (a) Un nastro di Möbius, il suo asse $C$ e lo spostamento di $C$ dato dall'@eq:mint-half-angle. Si incontrano una volta. (b) Un anello: qui lo spostamento non incontra l'asse. (c) La bottiglia di Klein $K$, aperta. Le curve a un lato $A$ e $A'$ sono disgiunte, e $B$ è a due lati.
:::

::: example ex:mint-klein (La bottiglia di Klein)
Sia $K = \mathbb{R}^2/G$ la bottiglia di Klein dell'@ex:covr-klein, dove $G$ è generato da $a(x, y) = (x + 1, y)$ e $b(x, y) = (-x, y + 1)$. Sia $A$ l'immagine della retta $x = 0$. Si chiude dopo un passo di $b$, e $b$ trasforma la direzione normale $(1, 0)$ in $(-1, 0)$. Quindi $A$ è a un lato e $A \cdot A = 1$. La retta $x = \frac12$ è portata in sé da $ab$, che pure trasforma la direzione normale. Quindi la sua immagine $A'$ è anch'essa a un lato e non incontra $A$. L'immagine $B$ della retta $y = 0$ si chiude dopo un passo di $a$, che lascia invariata la direzione $(0, 1)$. Quindi $B$ è a due lati e $B \cdot B = 0$. Le curve $A$ e $B$ si incontrano in un punto, quindi $A \cdot B = 1$. Vedi la @fig:mint-mobius (c).
:::

## Spazi proiettivi

::: proposition prop:mint-projective (Sottospazi lineari) {lean="none: Mathlib has no smooth structure on real projective space"}
Siano $V$ e $W$ sottospazi lineari di $\mathbb{R}^{n+1}$ con $\dim V + \dim W = n + 2$. Allora $P(V) \cdot P(W) = 1$ in $\mathbb{R}P^n$.
:::

::: proof
*Una retta come intersezione.* Sia $V \cap W = \mathbb{R}\mathbf{u}$. Allora $V + W = \mathbb{R}^{n+1}$, e $P(V)$ e $P(W)$ si incontrano solo nel punto $\ell = \mathbb{R}\mathbf{u}$. Lo spazio tangente di $\mathbb{R}P^n$ in $\ell$ è isomorfo a $\mathbb{R}^{n+1}/\ell$, con $V/\ell$ e $W/\ell$ per le due sottovarietà. Questi due lo generano, quindi il numero è $1$.

*Il caso generale.* Sia $\mathbf{u}, \mathbf{v}_1, \dots, \mathbf{v}_j$ una base di $V \cap W$, e completala con $\mathbf{v}_{j+1}, \dots, \mathbf{v}_k$ a una base di $V$. Allora $\dim (V + W) = n + 1 - j$. Sia $\mathbf{w}_1, \dots, \mathbf{w}_j$ un complemento di $V + W$. Per $0 \leq t \leq 1$ sia $A_t \colon V \to \mathbb{R}^{n+1}$ lineare con
$$ A_t\mathbf{v}_i = (1 - t)\mathbf{v}_i + t\mathbf{w}_i \quad (i \leq j) , \qquad A_t\mathbf{u} = \mathbf{u} , \quad A_t\mathbf{v}_i = \mathbf{v}_i \quad (i > j) . $$
Sia $t > 0$. Se $A_t$ manda un vettore di $V$ in $V + W$, allora i suoi coefficienti rispetto a $\mathbf{v}_1, \dots, \mathbf{v}_j$ sono $0$, e $A_t$ lo fissa. Quindi $A_t$ è iniettiva, e $A_1(V) \cap W = \mathbb{R}\mathbf{u}$. Quindi $A_t$ dà un'omotopia di applicazioni $P(V) \to \mathbb{R}P^n$ dall'inclusione a un diffeomorfismo su $P(A_1 V)$, e si applica il primo caso.
:::

Quindi una retta $L$ in $\mathbb{R}P^2$ ha $L \cdot L = 1$. È a un lato, e ogni curva chiusa omotopa ad essa la incontra. Ma $\mathbb{R}P^2 \setminus L$ è il piano affine, che è connesso. In generale una curva a un lato non separa mai una superficie connessa (@exr:mint-core-complement).

::: proposition prop:mint-bezout (Teorema di Bézout modulo 2) {lean="none: Mathlib has no intersection numbers of projective hypersurfaces"}
Siano $p_1, \dots, p_n$ polinomi reali omogenei nelle variabili $x_0, \dots, x_n$, di gradi $d_1, \dots, d_n \geq 1$. Supponi che in ogni zero comune in $\mathbb{R}P^n$ i gradienti di $p_1, \dots, p_n$ siano linearmente indipendenti. Allora il numero degli zeri comuni in $\mathbb{R}P^n$ è finito, ed è congruente a $d_1 d_2 \cdots d_n$ modulo $2$.
:::

::: proof
Sia $L_d$ il fibrato rettilineo su $\mathbb{R}P^n$ che si ottiene da $S^n \times \mathbb{R}$ identificando $(\mathbf{x}, v)$ con $(-\mathbf{x}, (-1)^d v)$. Un polinomio omogeneo $p$ di grado $d$ soddisfa $p(-\mathbf{x}) = (-1)^d p(\mathbf{x})$, quindi $[\mathbf{x}] \mapsto [\mathbf{x}, p(\mathbf{x})]$ è una sezione di $L_d$. Quindi $p_1, \dots, p_n$ definiscono una sezione $s$ di $E = L_{d_1} \oplus \dots \oplus L_{d_n}$, di rango $n$. I suoi zeri sono gli zeri comuni. In uno zero $\mathbf{x} \in S^n$ la formula di Eulero dà $\mathbf{x} \cdot \nabla p_i(\mathbf{x}) = d_i p_i(\mathbf{x}) = 0$. Quindi i gradienti indipendenti stanno nello spazio tangente di $S^n$, e lo zero è non degenere. Questi zeri sono isolati, e $\mathbb{R}P^n$ è compatta, quindi il loro numero è finito.

Per il @lem:mint-sections possiamo contare con un'altra sezione. Prendi $x_i$ al posto di $p_i$ se $d_i$ è dispari, e la costante $1$ se $d_i$ è pari. Se un certo $d_i$ è pari, non c'è alcuno zero. Se tutti sono dispari, l'unico zero è $x_1 = \dots = x_n = 0$, un punto, ed è non degenere.
:::

::: example ex:mint-cubic-conic (Una cubica e una conica)
Le curve $y = x^3$ e $x^2 + y^2 = 1$ hanno equazioni omogenee $yz^2 = x^3$ e $x^2 + y^2 = z^2$. All'infinito, per $z = 0$, non hanno punto comune, poiché $x = 0$ e allora $y = 0$. Nel piano $u = x^2$ soddisfa $u + u^3 = 1$. Il primo membro cresce, quindi esiste una soluzione, $u \approx 0.6823$, e due punti $\pm(0.8260, 0.5636)$. Lì $2x + 6x^2y = 2x(1 + 3x^4) \neq 0$ è il determinante dei gradienti. Quindi il numero è $2 \equiv 3 \cdot 2$. Le altre $4$ delle $6$ soluzioni sono complesse. La @fig:mint-projective (c) mostra i due punti.
:::

::: figure fig:mint-projective {fig=g9-mint-projective width=1.0}
Il piano proiettivo come disco con i punti opposti del bordo incollati. (a) Due rette si incontrano una volta. (b) Una retta e uno spostamento piegato di essa si incontrano tre volte. (c) La cubica $y = x^3$ e la circonferenza di raggio $1$ si incontrano due volte.
:::

::: example ex:mint-diagonal (Punti fissi)
Sia $M$ compatta senza bordo, $\Delta \subset M \times M$ la diagonale, e $f \colon M \to M$ omotopa all'identità. L'applicazione $x \mapsto (x, f(x))$ è omotopa all'inclusione di $\Delta$. È trasversale a $\Delta$ esattamente quando $\operatorname{id} - df_x$ è invertibile in ogni punto fisso $x$. Allora il numero dei punti fissi è congruente a $\Delta \cdot \Delta$ modulo $2$.

Per $S^2$ una rotazione diversa dall'identità ha $2$ punti fissi, quindi $\Delta \cdot \Delta = 0$. Per $\mathbb{R}P^2$ prendi l'applicazione della matrice $\operatorname{diag}(1, 2, 3)$. È omotopa all'identità con $\operatorname{diag}(1, 1 + t, 1 + 2t)$. I suoi punti fissi sono i tre assi coordinati. Nelle coordinate $y/x$ e $z/x$ vicino al primo essa è $\operatorname{diag}(2, 3)$, e negli altri $\operatorname{diag}(\frac12, \frac32)$ e $\operatorname{diag}(\frac13, \frac23)$. Nessun autovalore è $1$, quindi $\Delta \cdot \Delta = 1$. Quindi ogni applicazione $\mathbb{R}P^2 \to \mathbb{R}P^2$ omotopa all'identità ha un punto fisso.
:::

::: check chk:mint-self
1. Una circonferenza in $\mathbb{R}P^2$ limita un disco. È a un lato?
2. Due curve cubiche reali in $\mathbb{R}P^2$ si incontrano trasversalmente. Possono non avere punti comuni?
3. Nel nastro di Möbius $E_1$ trova una curva a due lati che non incontra l'asse in nessun punto e non limita un disco.
:::
