---
title: Il teorema
source: content/G6-riemann-surfaces/09-uniformization/05-unfm-theorem.md
source_hash: "fb66fedc"
translator: agent
reviewed_by: ""
---

::: theorem thm:unfm-uniformization (Teorema di uniformizzazione) {lean="none: Mathlib has no uniformization theorem and does not make the Riemann sphere a complex manifold"}
Ogni superficie di Riemann semplicemente connessa $X$ è biolomorfa a esattamente una tra $\mathbb{P}^1$, $\mathbb{C}$ e $\mathbb{D}$. È biolomorfa a $\mathbb{P}^1$ se e solo se è compatta, e a $\mathbb{D}$ se e solo se ammette una funzione di Green.
:::

Il @thm:unfm-uniformization è il **teorema di uniformizzazione**. La dimostrazione occupa il resto di questa sezione. Per il @thm:unfm-green ci sono due casi: $X$ ammette funzioni di Green, oppure $X$ ammette funzioni di taglio piccole.

## Superfici con una funzione di Green

Sia $X$ semplicemente connessa con funzioni di Green $G_p$, per ogni $p \in X$. La dimostrazione di questo caso sono i Passi 1-3.

*Passo 1: Un'applicazione dal potenziale.* Cerchiamo una funzione olomorfa $f_p \colon X \to \mathbb{D}$ tale che
$$ |f_p| = e^{- G_p} \ \text{ su } X \setminus \{ p \} , \qquad f_p(p) = 0 . $$ {#eq:unfm-green-map}
La formula naturale è $e^{- (G_p + i G_p^*)}$ con una funzione armonica coniugata $G_p^*$. Ma $X \setminus \{ p \}$ non è semplicemente connessa e $G_p^*$ esiste solo a meno di multipli di $2 \pi$. Risolviamo quindi il problema in dischi piccoli e poi incolliamo le soluzioni.

Sia $U \subset X$ un disco di carta. Se $p \notin U$, allora $G_p$ ammette una coniugata $G_p^*$ su $U$ (@thm:harm-conjugate-exists) e $F = e^{- (G_p + i G_p^*)}$ è olomorfa su $U$ con $|F| = e^{- G_p}$. Se $p$ è il centro di $U$ nella carta $z$, allora $k = G_p + \log |z|$ è armonica su $U$ con una coniugata $k^*$, e $F = z \, e^{- (k + i k^*)}$ ha modulo $|z| e^{-k} = e^{- G_p}$ e uno zero semplice in $p$. Due soluzioni $F_1$ e $F_2$ su un aperto connesso hanno un quoziente di modulo $1$, che è costante per il teorema dell'applicazione aperta. Quindi tutte le soluzioni su $U$ sono le funzioni $c F$ con $|c| = 1$.

Sia $E$ l'insieme di tutte le coppie $(x, [F])$, dove $x \in X$ e $[F]$ è il germe in $x$ di una soluzione $F$ vicino a $x$. Per una soluzione $F$ su un aperto $V$, dichiariamo aperto in $E$ l'insieme delle coppie $(x, [F])$ con $x \in V$. Su un disco di carta $U$ come sopra, $E$ è unione disgiunta dei fogli dati dalle funzioni $c F$ con $|c| = 1$. Quindi $E \to X$ è un rivestimento (@def:covr-covering). Poiché $X$ è semplicemente connessa, l'identità $X \to X$ ammette un sollevamento $X \to E$ (@cor:covr-simply-connected-lift). Il sollevamento sceglie in ogni $x$ un germe, e vicino a ogni punto questi germi appartengono a un'unica soluzione. Sia $f_p(x)$ il valore del germe in $x$. Allora $f_p$ è olomorfa e soddisfa l'@eq:unfm-green-map. Poiché $G_p > 0$, i suoi valori sono in $\mathbb{D}$. Il suo unico zero è $p$, ed è semplice.

La @fig:unfm-green-map mostra l'applicazione per una regione del piano.

::: figure fig:unfm-green-map {fig=g6-unfm-green-map width=0.95}
L'applicazione $f_p = e^{- (G_p + i G_p^*)}$. (a) Una regione semplicemente connessa con il polo $p = 0$. Le curve chiuse continue sono curve di livello di $G_p$, le curve tratteggiate sono curve di livello di $G_p^*$. (b) Le loro immagini in $\mathbb{D}$ sono circonferenze centrate in $0$ e raggi.
:::

*Passo 2: L'applicazione è iniettiva.* Sia $q \neq p$ e $a = f_p(q)$. Allora $a \neq 0$. Poni
$$ \varphi(w) = \frac{w - a}{1 - \bar{a} w} , \qquad F = \varphi \circ f_p \colon X \to \mathbb{D} , \qquad h = - \log |F| . $$
Sia $Z$ l'insieme degli zeri di $F$. Contiene $q$, i suoi punti sono isolati, e $h$ è positiva e armonica su $X \setminus Z$. Dobbiamo mostrare che $Z = \{ q \}$. Non lo sappiamo ancora, né che lo zero in $q$ sia semplice.

Mostriamo prima che $G_q \leq h$. Sia $v \in \mathcal{F}_q$, nella notazione del @thm:unfm-green, e $\varepsilon > 0$. Se $F$ ha uno zero di ordine $m \geq 1$ in $q$ e $z$ è una carta con $z(q) = 0$, allora $h = - m \log |z| + O(1)$ e $v \leq - \log |z| + O(1)$ vicino a $q$. Quindi $v - (1 + \varepsilon) h \to - \infty$ in $q$. Negli altri punti di $Z$ la funzione $v$ è continua e $h \to \infty$. Fuori da un compatto $v = 0$ e $h > 0$. Quindi per il principio di confronto su $\Omega \setminus Z$, per un aperto abbastanza grande $\Omega$ di un'esaustione, si ha $v \leq (1 + \varepsilon) h$. Passando al limite per $\varepsilon \to 0$ e prendendo l'estremo superiore su $v$, ottieni $G_q \leq h$ su $X \setminus Z$.

In $p$ si ha $F(p) = \varphi(0) = - a$. Quindi $p \notin Z$, e
$$ G_q(p) \leq h(p) = - \log |a| = - \log |f_p(q)| = G_p(q) . $$ {#eq:unfm-green-symmetry}
Qui $p$ e $q$ sono due punti qualsiasi. Scambiamoli: $G_p(q) \leq G_q(p)$. Quindi vale l'uguaglianza nell'@eq:unfm-green-symmetry. La funzione $h - G_q \geq 0$ è armonica sull'insieme connesso $X \setminus Z$ e vale $0$ in $p$. Per la @prop:unfm-maximum è identicamente $0$, quindi $h = G_q$ su $X \setminus Z$. Ma $h$ tende a $\infty$ in ogni punto di $Z$, mentre $G_q$ è finita e continua su $X \setminus \{ q \}$. Quindi $Z = \{ q \}$.

Questo significa che $f_p(x) = f_p(q)$ solo per $x = q$. Questo vale per ogni $q \neq p$, e $f_p(x) = 0$ solo per $x = p$. Quindi $f_p$ è iniettiva.

*Passo 3: L'immagine.* L'applicazione $f_p$ è aperta (@thm:rsurf-open-mapping) e iniettiva. Per il @thm:rsurf-local-normal-form la sua inversa è olomorfa, quindi $X$ è biolomorfa alla regione $f_p(X) \subseteq \mathbb{D}$. Questa regione è semplicemente connessa e non è $\mathbb{C}$. Per il @thm:rmt-riemann-mapping è biolomorfa a $\mathbb{D}$.

## Superfici senza una funzione di Green

Ora il dipolo prende il posto della carica puntiforme.

::: proposition prop:unfm-dipole (La funzione dipolo) {lean="none: the proof uses the method of Perron and differentials with given singularities, which Mathlib does not have"}
Sia $X$ una superficie di Riemann semplicemente connessa, $p \in X$, e $z$ una carta con $z(p) = 0$.
1. Esiste una funzione meromorfa $f_p$ su $X$ il cui unico polo è $p$, tale che $f_p - \frac{1}{z}$ è olomorfa vicino a $p$ e $df_p$ ha norma finita fuori da ogni intorno di $p$.
2. Se $X$ ammette funzioni di taglio piccole, allora $f_p$ è limitata fuori da ogni intorno di $p$.
:::

::: proof
1. Per il @thm:hodg-singularities con $n = 1$ esiste un differenziale olomorfo $\sigma$ su $X \setminus \{ p \}$ tale che $\sigma - d(\frac{1}{z})$ è olomorfa vicino a $p$. È $\sigma = \frac{1}{2} (\tau + i \star \tau)$, dove $\tau$ ha norma finita fuori da ogni intorno di $p$, e $\star$ conserva la norma. Quindi anche $\sigma$ ha norma finita lì. Sia $\chi$ una funzione liscia con supporto compatto nella carta e con $\chi = 1$ vicino a $p$. Allora $\sigma - d(\frac{\chi}{z})$ si estende a una forma chiusa liscia su $X$. Poiché $X$ è semplicemente connessa, questa forma è $dS$ per una funzione liscia $S$ (@thm:sdf-period-map). Poni $f_p = S + \frac{\chi}{z}$. Allora $df_p = \sigma$, quindi $f_p$ è olomorfa fuori da $p$. Vicino a $p$ la funzione $f_p - \frac{1}{z} = S$ ha differenziale olomorfo $dS$, quindi è olomorfa.
2. Sia $D = \{ |z| \leq r \}$ un disco di carta chiuso e sia $u$ una delle $\pm \operatorname{Re} f_p$, $\pm \operatorname{Im} f_p$. Sia $M$ il massimo di $u$ su $\partial D$ e $\delta > 0$. Mostriamo che $u \leq M + \delta$ su $X \setminus D$. Prendi una funzione liscia limitata $\gamma \colon \mathbb{R} \to \mathbb{R}$ con $\gamma(t) = 0$ per $t \leq M + \delta$ e $\gamma'(t) > 0$ per $t > M + \delta$. Sia $K$ un compatto, $\varepsilon > 0$ e $\chi$ una funzione di taglio piccola: ha supporto compatto e valori in $[0, 1]$, vale $1$ su $K \cup D$ e $\| d\chi \| < \varepsilon$. Vicino a $\partial D$ si ha $\gamma(u) = 0$. Quindi la forma $\chi \, \gamma(u) \star du$ su $X \setminus D$, prolungata con $0$, è liscia su $X$ e ha supporto compatto. Per il teorema di Stokes e $d \star du = 0$,
$$ \int_{X \setminus D} \chi \, \gamma'(u) \, du \wedge \star du = - \int_{X \setminus D} \gamma(u) \, d\chi \wedge \star du \leq \varepsilon \, \sup \gamma \cdot \| du \|_{X \setminus D} . $$ {#eq:unfm-dipole-bound}
Per la parte 1 l'ultima norma è finita. Passando al limite per $\varepsilon \to 0$, l'integrale di $\gamma'(u) \, du \wedge \star du$ su $K \setminus D$ è $0$ per ogni compatto $K$. Quindi $du = 0$ sull'aperto $\{ u > M + \delta \} \setminus D$. Se questo insieme non fosse vuoto, $f_p$ sarebbe costante vicino a uno dei suoi punti, e costante per la @prop:rsurf-identity. Ma $f_p$ ha un polo. Quindi $u \leq M + \delta$ su $X \setminus D$ per ogni $\delta > 0$. Le quattro scelte di $u$ danno l'affermazione.
:::

Un'energia limitata e funzioni di taglio piccole sostituiscono il bordo su cui $f_p$ potrebbe essere grande. Supponi ora che $X$ sia semplicemente connessa e ammetta funzioni di taglio piccole. I Passi 4 e 5 trattano questo caso, e il Passo 6 conclude la dimostrazione del teorema.

*Passo 4: La funzione dipolo è iniettiva.* Siano $p \neq q$ punti di $X$ e prendi le funzioni $f_p$ e $f_q$ come nella @prop:unfm-dipole. Poni $a = f_p(q)$ e $b = f_q(p)$, e
$$ P = (f_p - a)(f_q - b) . $$ {#eq:unfm-dipole-product}
In $p$ il primo fattore ha un polo semplice e il secondo uno zero. In $q$ vale il contrario. Quindi $P$ è olomorfa su $X$. Fuori da un intorno di $\{ p, q \}$ tutti e due i fattori sono limitati, e su un intorno compatto di $\{ p, q \}$ la funzione continua $P$ è limitata. Quindi $P$ è una funzione olomorfa limitata e, per il @lem:unfm-liouville, è una costante $C$. Nessuno dei due fattori è identicamente nullo, quindi $C \neq 0$. Per $x \neq p, q$ il numero $f_q(x) - b$ è finito, quindi $f_p(x) - a$ non è $0$. Inoltre $f_p(p) = \infty$. Quindi $f_p$ assume il valore $f_p(q)$ solo in $q$. Questo vale per ogni $q \neq p$, quindi $f_p \colon X \to \mathbb{P}^1$ è iniettiva.

*Passo 5: L'immagine.* Come nel Passo 3, $X$ è biolomorfa all'aperto connesso $U = f_p(X) \subseteq \mathbb{P}^1$, che è semplicemente connesso. Supponi che $\mathbb{P}^1 \setminus U$ contenga almeno due punti. Un automorfismo di $\mathbb{P}^1$ porta uno di essi in $\infty$, e allora $U$ è una regione semplicemente connessa in $\mathbb{C}$ che non è $\mathbb{C}$. Per il @thm:rmt-riemann-mapping esiste un'applicazione biolomorfa $U \to \mathbb{D}$. Questo darebbe una funzione olomorfa limitata non costante su $X$, contro il @lem:unfm-liouville. Quindi $\mathbb{P}^1 \setminus U$ ha al più un punto. Se è vuoto, $X \cong \mathbb{P}^1$. Se contiene un punto, lo portiamo in $\infty$ e $X \cong \mathbb{C}$.

*Passo 6: Esattamente un modello.* Per la @prop:unfm-models due modelli diversi non sono biolomorfi, e solo $\mathbb{P}^1$ è compatta. Il disco ammette una funzione di Green per la @prop:unfm-green-disc, mentre $\mathbb{P}^1$ e $\mathbb{C}$ non ne hanno per la @prop:unfm-compact-no-green. Questo dimostra il @thm:unfm-uniformization.

::: example ex:unfm-dipole-plane (I dipoli del piano)
Su $\mathbb{C}$ sia $f_p(x) = \frac{1}{x - p}$. Allora $a = \frac{1}{q - p}$ e $b = \frac{1}{p - q}$, e
$$ f_p(x) - a = \frac{q - x}{(x - p)(q - p)} , \qquad f_q(x) - b = \frac{p - x}{(x - q)(p - q)} , \qquad P = - \frac{1}{(p - q)^2} . $$
Quindi l'@eq:unfm-dipole-product è costante, come dice il Passo 4.
:::

La dimostrazione usa che $X$ è semplicemente connessa nel Passo 1 e nella @prop:unfm-dipole, per incollare soluzioni locali. Un toro ammette funzioni di taglio piccole, ma nessuna funzione con un polo semplice. Lì $\sigma$ ha periodi non nulli. Per un $X$ compatto il teorema afferma che una superficie omeomorfa alla sfera è biolomorfa a $\mathbb{P}^1$. Il teorema di Riemann-Roch dà una seconda dimostrazione di questo caso (@thm:rroc-genus-zero).

::: check chk:unfm-theorem
1. Perché la dimostrazione del Passo 2 non suppone che $F$ abbia uno zero semplice in $q$?
2. Sia $X \subset \mathbb{C}$ semplicemente connessa e sia $f \colon X \to \mathbb{D}$ un'applicazione di Riemann con $f(p) = 0$. Quanto vale $G_p$?
3. Sul toro $\mathbb{C}/\Lambda$, quale passo della dimostrazione per le superfici con funzioni di taglio piccole non funziona per primo?
:::
