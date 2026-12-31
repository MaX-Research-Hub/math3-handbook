---
title: Quozienti e curve modulari
source: content/G6-riemann-surfaces/10-fuchsian-groups/06-fuch-quotients.md
source_hash: "0c2ed965"
translator: agent
reviewed_by: ""
---

Ora diamo a $H/\Gamma$ la struttura di superficie di Riemann, anche nei punti ellittici. Per i sottogruppi del gruppo modulare aggiungiamo le cuspidi e otteniamo una superficie compatta. Allora possiamo calcolarne il genere.

## Carte

Sia $\Gamma \subset \operatorname{PSL}(2, \mathbb{Z})$ un sottogruppo di indice finito. Gli elementi parabolici di $\operatorname{PSL}(2, \mathbb{Z})$ fissano punti di $\mathbb{P}^1(\mathbb{Q}) = \mathbb{Q} \cup \{ \infty \}$, per l'equazione quadratica nella dimostrazione della @prop:fuch-trace-types. Ognuno di questi punti è $\sigma \infty$ con $\sigma \in \operatorname{PSL}(2, \mathbb{Z})$, poiché $\frac{a}{c}$ ridotta ai minimi termini è l'immagine di $\infty$ con una matrice con prima colonna $(a, c)$. Una certa potenza di $\sigma T \sigma^{-1}$ appartiene a $\Gamma$. Quindi $\mathbb{P}^1(\mathbb{Q})$ è l'insieme delle cuspidi di $\Gamma$. Il più piccolo $h \geq 1$ tale che $\sigma T^h \sigma^{-1} \in \Gamma$ è la *larghezza* della cuspide $\sigma \infty$. Sia $X(\Gamma) = (H \cup \mathbb{P}^1(\mathbb{Q}))/\Gamma$. Con $U_A = \{ \operatorname{Im} z > A \}$, gli insiemi $\sigma(U_A) \cup \{ \sigma \infty \}$, $A \geq 1$, sono la base di intorni di $\sigma \infty$ in $H \cup \mathbb{P}^1(\mathbb{Q})$, e $X(\Gamma)$ ha la topologia quoziente.

::: theorem thm:fuch-quotient (Quozienti del semipiano) {lean="none: Mathlib has no complex structure on a quotient of the upper half-plane at the elliptic points and at the cusps"}
1. Sia $\Gamma$ un gruppo fuchsiano. Allora $H/\Gamma$ è una superficie di Riemann e $q \colon H \to H/\Gamma$ è olomorfa. Se $|\Gamma_p| = m$ e $w$ è una coordinata di disco con $w(p) = 0$, allora $w^m$ è una carta in $q(p)$, e $q$ ha indice di ramificazione $m$ in $p$.
2. Sia $\Gamma$ di indice finito in $\operatorname{PSL}(2, \mathbb{Z})$. Allora $X(\Gamma)$ è una superficie di Riemann compatta che contiene $H/\Gamma$. In una cuspide $\sigma \infty$ di larghezza $h$, la funzione $e^{2 \pi i \sigma^{-1}(z)/h}$ è una carta.
:::

::: proof
1. L'applicazione $q$ è aperta (@prop:spq-orbit-open), quindi $H/\Gamma$ è connessa con una base numerabile. È di Hausdorff, come abbiamo visto nella dimostrazione del @thm:fuch-poincare-polygon per ogni gruppo fuchsiano. Prendi $U$ vicino a $p$ dal @thm:fuch-discrete. Due punti di $U$ stanno nella stessa orbita esattamente quando una rotazione $w \mapsto \zeta w$ con $\zeta^m = 1$ ne manda uno nell'altro, cioè quando $w^m$ è lo stesso. Quindi $w^m$ è un omeomorfismo da $q(U)$ su un disco. Lontano dai centri, un cambio di carte è localmente una composizione di applicazioni olomorfe: un ramo di una radice $m$-esima, un elemento di $\Gamma$ e una potenza. In un centro è continua, quindi è olomorfa per il @thm:laur-riemann-removable.

2. *Cuspidi.* Sia $M \in \operatorname{PSL}(2, \mathbb{Z})$ con $c \neq 0$. Per l'@eq:fuch-imaginary-part
$$ \operatorname{Im}(Mz) \leq \frac{\operatorname{Im} z}{c^2 (\operatorname{Im} z)^2} \leq \frac{1}{\operatorname{Im} z} . $$ {#eq:fuch-horoball}
Quindi $M U_1 \cap U_1 = \varnothing$ a meno che $M \infty = \infty$, e in tal caso $M$ è una potenza di $T$. Se $\sigma \infty$ e $\tau \infty$ non stanno nella stessa orbita, applica questo a $M = \tau^{-1} \gamma \sigma$. Si vede che per nessun $\gamma \in \Gamma$ l'insieme $\gamma \sigma U_1$ incontra $\tau U_1$. Se $K \subset H$ è compatto, allora per l'@eq:fuch-horoball la parte immaginaria è limitata sull'unione di tutti i $MK$. Quindi $\gamma K$ non incontra $\sigma U_A$ per $A$ abbastanza grande. Quindi $X(\Gamma)$ è di Hausdorff. Due punti di $\sigma U_1$ stanno nella stessa orbita di $\Gamma$ esattamente quando $\sigma T^{hk} \sigma^{-1}$ ne manda uno nell'altro, per qualche $k \in \mathbb{Z}$. Questo significa che $e^{2 \pi i \sigma^{-1}(z)/h}$ è lo stesso. Quindi questa funzione, con valore $0$ in $\sigma \infty$, è un omeomorfismo da un intorno su un disco. Su $H$ è localmente biolomorfa in $z$, quindi i cambi di carte sono olomorfi.

*Compattezza.* Sia $\sigma_1, \dots, \sigma_\mu$ un sistema di rappresentanti delle classi laterali $\Gamma \sigma$. Per la @prop:fuch-modular-domain, gli insiemi $\gamma \sigma_i F$ ricoprono $H$. Quindi $X(\Gamma)$ è l'unione delle immagini degli insiemi compatti $\sigma_i(F \cap \{ \operatorname{Im} z \leq 2 \})$ e degli insiemi $\sigma_i(\{ \operatorname{Im} z \geq 2 \} \cup \{ \infty \})$. Questi ultimi sono dischi chiusi nelle carte delle cuspidi. In tutto sono un numero finito di insiemi compatti.
:::

Quindi i gruppi fuchsiani senza elementi ellittici danno tutte le superfici iperboliche, come promesso nella Sezione 10.2.

::: definition def:fuch-modular-curve (Curva modulare) {lean="none: the definition uses the complex structure on a quotient of the upper half-plane at the elliptic points and at the cusps, which Mathlib does not have"}
Sia $\Gamma \subset \operatorname{PSL}(2, \mathbb{Z})$ un sottogruppo che contiene l'immagine di $\Gamma(N)$ per qualche $N$. La superficie di Riemann compatta $X(\Gamma)$ è la **curva modulare** di $\Gamma$. Per $\Gamma(1)$, $\Gamma_0(N)$ e $\Gamma(N)$ scriviamo $X(1)$, $X_0(N)$ e $X(N)$.
:::

::: proposition prop:fuch-j-invariant (La curva $X(1)$) {lean="none: the statement uses the modular curve and the Riemann sphere as complex manifolds, which Mathlib does not have"}
La funzione $j$ della @def:ell-j-invariant dà un'applicazione biolomorfa $X(1) \to \mathbb{P}^1$ con $j(i) = 1728$, $j(\rho) = 0$ e $j(\infty) = \infty$.
:::

::: proof
N5 dimostra che $j$ è olomorfa e invariante, e calcola i valori in $i$ e $\rho$. *$j$ è iniettiva su $H/\operatorname{PSL}(2, \mathbb{Z})$.* Sia $j(\Lambda) = j(\Lambda')$. L'invariante $g_2$ si annulla esattamente per $j = 0$, e $g_3$ esattamente per $j = 1728$. Quindi per l'@eq:ell-scaling possiamo riscalare $\Lambda'$ in modo che tutti e due i reticoli abbiano lo stesso $g_2$ e $g_3$. Se $g_2 \neq 0$, prima rendiamo uguali i $g_2$. Allora $g_3^2$ coincide, poiché $j$ coincide, e il fattore $c = i$ cambia il segno di $g_3$ e lascia invariante $g_2$. Se $g_2 = 0$, è $0$ per tutti e due i reticoli, e rendiamo uguali i $g_3$. Per la @prop:ell-wp-laurent la serie è $\wp(z) = z^{-2} + \sum_{n \geq 1} a_n z^{2n}$, con $a_1 = \frac{g_2}{20}$ e $a_2 = \frac{g_3}{28}$. Il coefficiente di $z^{2n - 2}$ in $\wp'' = 6 \wp^2 - \frac{1}{2} g_2$ (@eq:ell-wp-second) dà per $n \geq 3$
$$ \big( 2n (2n - 1) - 12 \big) a_n = 6 \sum_{k = 1}^{n - 2} a_k a_{n - 1 - k} . $$
Quindi $g_2$ e $g_3$ determinano tutti gli $a_n$. Le due funzioni $\wp$ coincidono vicino a $0$, quindi ovunque, e hanno gli stessi poli. Quindi $\Lambda = \Lambda'$ dopo il riscalamento. Per la @prop:ell-similar-lattices, i punti stanno nella stessa orbita.

*La cuspide.* Nella carta in $\infty$, la funzione $j$ è iniettiva su un disco privato del centro $D^*$. Lì non assume i valori che assume su un insieme aperto di $H/\operatorname{PSL}(2, \mathbb{Z})$ lontano da $D^*$. Per il @thm:laur-casorati-weierstrass la singolarità non è essenziale. Quindi $j$ è un'applicazione olomorfa $X(1) \to \mathbb{P}^1$. Ogni valore tranne $j(\infty)$ è assunto al più una volta, e un valore di questo tipo che non è un punto di diramazione ha tante controimmagini quante dice il grado. Quindi il grado è $1$ (@thm:brc-degree), e $j$ è biolomorfa. È finita su $H$ e assume il valore $\infty$, quindi $j(\infty) = \infty$.
:::

Questo dimostra anche quello che il @thm:ell-uniformization enuncia senza dimostrazione, cioè che $j$ manda $H$ su $\mathbb{C}$ e separa le orbite.

## Il genere

::: theorem thm:fuch-genus-formula (Genere di una curva modulare) {lean="none: the proof uses the Riemann-Hurwitz formula and the modular curve as a surface, which Mathlib does not have"}
Sia $\Gamma$ di indice finito $\mu$ in $\operatorname{PSL}(2, \mathbb{Z})$. Siano $\nu_2$ e $\nu_3$ i numeri di punti di $H/\Gamma$ che vengono da punti ellittici di ordine $2$ e $3$, e $\nu_\infty$ il numero di punti di $X(\Gamma)$ che vengono da cuspidi. Il genere di $X(\Gamma)$ è
$$ g = 1 + \frac{\mu}{12} - \frac{\nu_2}{4} - \frac{\nu_3}{3} - \frac{\nu_\infty}{2} . $$ {#eq:fuch-genus}
:::

::: proof
Sia $\pi \colon X(\Gamma) \to X(1)$ l'applicazione indotta dall'identità di $H$. Per le carte, è olomorfa. Se $z \in H$ ha stabilizzatore banale in $\operatorname{PSL}(2, \mathbb{Z})$, la sua orbita è formata da $\mu$ orbite di $\Gamma$. Quindi $\pi$ ha grado $\mu$. In un'immagine di $z$, l'indice di ramificazione è l'ordine dello stabilizzatore di $z$ in $\operatorname{PSL}(2, \mathbb{Z})$ diviso per $|\Gamma_z|$, e in una cuspide è la larghezza $h$.

Sopra $j = 1728$, l'indice è $1$ in $\nu_2$ punti e $2$ in tutti gli altri. Quindi lì $\sum (e - 1) = \frac{1}{2} (\mu - \nu_2)$. Sopra $j = 0$ è $1$ in $\nu_3$ punti e $3$ negli altri, e $\sum (e - 1) = \frac{2}{3} (\mu - \nu_3)$. Sopra $\infty$ la somma è $\mu - \nu_\infty$. Il genere di $X(1)$ è $0$, quindi il @thm:brc-riemann-hurwitz dà
$$ 2g - 2 = - 2 \mu + \frac{\mu - \nu_2}{2} + \frac{2 (\mu - \nu_3)}{3} + \mu - \nu_\infty = \frac{\mu}{6} - \frac{\nu_2}{2} - \frac{2 \nu_3}{3} - \nu_\infty . $$
:::

Per $\Gamma(7)$ abbiamo $\mu = 168$ e nessun punto ellittico. Il gruppo è normale, e $T^h \in \Gamma(7)$ esattamente per $7 \mid h$. Quindi ogni cuspide ha larghezza $7$, e $\nu_\infty = \frac{168}{7} = 24$. Quindi $X(7)$ ha genere $1 + 14 - 12 = 3$. È noto che $X(7)$ è la quartica di Klein $x^3 y + y^3 z + z^3 x = 0$ [@klein1879; @elkies1999]. Qui lo enunciamo senza dimostrazione, e l'@exr:fuch-klein-modular porta a una dimostrazione.

Per $\Gamma_0(N)$ i numeri si possono contare in un insieme finito. Sia $\mathbb{P}^1(\mathbb{Z}/N)$ l'insieme delle classi $(c : d)$ delle coppie $c, d \in \mathbb{Z}/N$ con $\gcd(c, d, N) = 1$, dove $(uc : ud) = (c : d)$ per le unità $u$ di $\mathbb{Z}/N$.

::: proposition prop:fuch-x011 (Le curve $X_0(N)$) {lean="none: the statement uses the modular curves X0(N) as compact surfaces, which Mathlib does not have"}
1. L'applicazione che manda $M$ nella sua seconda riga $(c : d)$ dà una biiezione dalle classi laterali $\Gamma_0(N) M$ su $\mathbb{P}^1(\mathbb{Z}/N)$. Il numero $\nu_2$ è il numero di punti con $(d : -c) = (c : d)$, e $\nu_3$ è il numero di punti con $(d : d - c) = (c : d)$. Il numero $\nu_\infty$ è il numero di cicli di $(c : d) \mapsto (c : c + d)$, le cui lunghezze sono le larghezze.
2. Sia $N = p$ primo. Allora $\mu = p + 1$ e $\nu_\infty = 2$, con le cuspidi $\infty$ di larghezza $1$ e $0$ di larghezza $p$. I numeri $\nu_2$ e $\nu_3$ sono il numero di soluzioni di $x^2 + 1 = 0$ e $x^2 - x + 1 = 0$ in $\mathbb{F}_p$.
3. $X_0(11)$ ha $\mu = 12$, $\nu_2 = \nu_3 = 0$, $\nu_\infty = 2$ e genere $1$.
:::

::: proof
1. L'elemento in basso a sinistra di $M' M^{-1}$ è $c'd - d'c$. È $0$ modulo $N$ esattamente quando $(c : d) = (c' : d')$. Infatti supponi che sia $0$ e sia $xc + yd = 1$, e poni $u = xc' + yd'$. Allora $uc = c'$ e $ud = d'$ modulo $N$, e $u$ è un'unità, poiché $\gcd(c', d') = 1$. Il viceversa è chiaro. Ogni classe compare. Per $c \in \{ 1, \dots, N \}$ e $d$ con $\gcd(c, d, N) = 1$, scegli $k$ tale che nessun divisore primo di $c$ divida $d + kN$. Questo è possibile per il teorema cinese dei resti, poiché i primi che dividono $c$ e $N$ non dividono $d$. Allora $c$ e $d + kN$ sono la seconda riga di una matrice.

I punti di $X(\Gamma)$ sopra $j = 1728$ sono le orbite dei punti $Mi$. Corrispondono alle orbite dello stabilizzatore $\{ 1, S \}$ di $i$ sulle classi laterali $\Gamma M$, con $\Gamma M \mapsto \Gamma M S$. Il punto $Mi$ è ellittico per $\Gamma$ esattamente quando $M S M^{-1} \in \Gamma$, cioè $\Gamma M S = \Gamma M$. La moltiplicazione per $S$ manda la riga $(c, d)$ in $(d, - c)$. Allo stesso modo usiamo $ST$, che fissa $\rho$ e manda $(c, d)$ in $(d, d - c)$. Per la cuspide $M \infty$ usiamo $T$, che manda $(c, d)$ in $(c, c + d)$, e la larghezza è il più piccolo $h$ con $\Gamma M T^h = \Gamma M$.
2. I $p + 1$ punti sono $(0 : 1)$ e $(1 : x)$ con $x \in \mathbb{F}_p$. L'applicazione di $T$ fissa $(0 : 1)$, il punto di $M = 1$, e manda $x$ in $x + 1$, un ciclo di lunghezza $p$ che contiene il punto $(1 : 0)$ di $M = S$. L'applicazione di $S$ è $x \mapsto - \frac{1}{x}$ e quella di $ST$ è $x \mapsto \frac{x - 1}{x}$. Mandano $(0 : 1)$ in $(1 : 0)$ e in $(1 : 1)$.
3. I quadrati in $\mathbb{F}_{11}$ sono $0, 1, 3, 4, 5, 9$. Quindi $-1 = 10$ non è un quadrato, e nemmeno il discriminante $-3 = 8$ di $x^2 - x + 1$. Il genere è $1 + 1 - 0 - 0 - 1 = 1$.
:::

La @fig:fuch-x011 mostra le $12$ copie di $F$.

::: figure fig:fuch-x011 {fig=g6-fuch-x011 width=0.95}
Un dominio fondamentale di $\Gamma_0(11)$ formato da $12$ immagini del dominio modulare $F$: l'insieme $F$ stesso (scuro) e gli insiemi $S T^k(F)$ con $-5 \leq k \leq 5$, che raggiungono l'asse reale nella cuspide $0$.
:::

Secondo [@cremona1997] la curva $X_0(11)$ ha equazione $y^2 + y = x^3 - x^2 - 10x - 20$. Non lo dimostriamo.

::: algorithm alg:fuch-genus (Il genere di $X_0(N)$)
In ingresso: un numero intero $N \geq 1$.

In uscita: $\mu$, $\nu_2$, $\nu_3$, $\nu_\infty$ e il genere $g$ di $X_0(N)$.
1. Elenca i punti $(c : d)$ di $\mathbb{P}^1(\mathbb{Z}/N)$. Sia $\mu$ il loro numero.
2. Siano $\nu_2$ e $\nu_3$ i numeri di punti con $(d : -c) = (c : d)$ e con $(d : d - c) = (c : d)$.
3. Sia $\nu_\infty$ il numero di cicli di $(c : d) \mapsto (c : c + d)$.
4. Restituisci questi numeri e $g$ dall'@eq:fuch-genus.
:::

::: lean alg:fuch-genus
:::

trova il genere $0$ per $N = 1$ fino a $10$, $12$, $13$, $16$, $18$ e $25$, e il genere $1$ per $N = 11$, $14$, $15$, $17$, $19$, $20$, $21$, $24$, $27$, $32$, $36$ e $49$. Per tutti gli altri $N \leq 100$ il genere è almeno $2$, per esempio $2$ per $N = 37$. Questi numeri hanno formule chiuse [@diamond2005, Capitolo 3], come $\mu = N \prod_{p \mid N} (1 + \frac{1}{p})$. I test li confrontano con il programma per $N \leq 100$.

::: check chk:fuch-quotients
1. Trova il genere di $X_0(13)$ a mano.
2. Perché $\Gamma(1)$ ha una sola cuspide in $X(1)$, e qual è la sua larghezza?
3. Sia $\Gamma \subset \operatorname{PSL}(2, \mathbb{Z})$ di indice $\mu$ e senza elementi ellittici. Dimostra che $\mu$ è divisibile per $6$.
:::
