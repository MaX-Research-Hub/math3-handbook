---
title: Piani orizzontali e olonomia
source: content/G8-riemannian-geometry/02-levi-civita-connection/06-lcc-holonomy.md
source_hash: "5b87698a"
translator: agent
reviewed_by: ""
---

Una connessione è anche un campo di piani nello spazio totale $E$. Questa immagine spiega la curvatura (@fig:lcc-horizontal) e porta a una descrizione di tutti i fibrati piatti.

## I piani orizzontali

Sia $e \in E$ un punto sopra $p$. I vettori verticali in $e$ sono i vettori tangenti alla fibra $E_p$. Formano uno spazio $V_e$, e $V_e = E_p$ poiché la fibra è uno spazio vettoriale. Sia $H_e$ l'insieme di tutte le velocità in $e$ di sezioni parallele lungo curve per $p$ che vi assumono il valore $e$.

::: figure fig:lcc-horizontal {fig=g8-lcc-horizontal width=1.0}
Una connessione come campo di piani orizzontali, per il fibrato in rette $\mathbb{R}^2 \times \mathbb{R}$ con $\omega = \frac{1}{2}(x^1 dx^2 - x^2 dx^1)$ e $\Omega = dx^1 \wedge dx^2$. (a) I piani $H_e$ in alcuni punti $e$ sopra una circonferenza che racchiude l'area $1$. (b) La sezione parallela sopra la circonferenza. Parte dall'altezza $1$ e arriva all'altezza $e^{-1} = 0.37$, quindi non si chiude.
:::

::: proposition prop:lcc-horizontal (Piani orizzontali e curvatura)
Sia $\nabla$ una connessione su $\pi \colon E \to M$ con $n = \dim M$.

1. $H_e$ è uno spazio vettoriale di dimensione $n$, e $T_eE = V_e \oplus H_e$. Quindi ogni campo vettoriale $X$ su $M$ ha un unico sollevamento orizzontale $X^h$, il campo su $E$ a valori in $H$ tale che $d\pi(X^h) = X$.
2. Una sezione lungo una curva è parallela esattamente quando la sua velocità è orizzontale in ogni punto.
3. La parte verticale di $[X^h, Y^h]$ in $e$ è $-R(X, Y) e$. Quindi $H$ è involutivo esattamente quando $\nabla$ è piatta.
:::

::: proof
Lavoriamo in un riferimento, con le coordinate $y^i$ sulle fibre e $\eta = dy + \omega y$ come nell'@eq:lcc-eta. Per l'@eq:lcc-along-curve una sezione lungo una curva è parallela esattamente quando $\eta$ si annulla sulla sua velocità. Quindi $H_e \subseteq \ker \eta_e$. Su $V_e$ l'applicazione $\eta$ è $\dot{y} \mapsto \dot{y}$, l'identità di $E_p$. Quindi $\eta_e$ è suriettiva, il suo nucleo ha dimensione $n$, ed è un complementare di $V_e$. Viceversa, sia $w \in \ker \eta_e$. Prendi una curva con velocità $d\pi(w)$ in $p$ e la sezione parallela lungo essa per $e$, con velocità $w'$. Allora $w - w'$ è verticale e sta in $\ker \eta_e$, quindi $w = w' \in H_e$. Quindi $H_e = \ker \eta_e$, e questo dà 1 e 2. La parte verticale di un vettore è il suo valore con $\eta$. Per l'@eq:dfm-invariant-formula e l'@eq:lcc-d-eta, $\eta([X^h, Y^h]) = -d\eta(X^h, Y^h) = -\Omega(X, Y) \, y$, perché $\eta$ si annulla su $X^h$ e $Y^h$. I sollevamenti dei campi di un riferimento di $TM$ generano $H$ intorno a ogni punto. Quindi $H$ è involutivo esattamente quando tutti questi valori sono $0$. Questo è 3.
:::

## Olonomia

Sia $\mathcal{C}_p$ l'insieme delle curve lisce a tratti in $M$ che iniziano e terminano in $p$.

::: definition def:lcc-holonomy (Gruppo di olonomia)
Il **gruppo di olonomia** di $\nabla$ in $p$ è il gruppo $\operatorname{Hol}_p(\nabla) = \{ P_c : c \in \mathcal{C}_p \}$ di applicazioni lineari $E_p \to E_p$.
:::

è un gruppo, poiché $P_{c_1} P_c$ appartiene alla curva $c$ seguita da $c_1$, e $P_c^{-1}$ alla curva inversa. Una curva $c$ da $p$ a $q$ dà $\operatorname{Hol}_q(\nabla) = P_c \operatorname{Hol}_p(\nabla) P_c^{-1}$. Per una connessione metrica esso è formato da applicazioni ortogonali o unitarie. Sulla sfera @eq:lcc-latitude-angle assume tutti i valori tra $0$ e $2\pi$, quindi il gruppo di olonomia in ogni punto è il gruppo completo delle rotazioni $\mathrm{SO}(2)$.

Il teorema di Ambrose e Singer [@ambrosesinger1953] calcola il gruppo a partire dalla curvatura. Per $M$ semplicemente connesso esso è un gruppo di Lie la cui algebra di Lie è generata dalle applicazioni $P_c^{-1} R(u, v) P_c$, per tutte le curve $c$ da $p$ (@exr:lcc-ambrose-singer).

## Fibrati piatti e gruppo fondamentale

::: lemma lem:lcc-homotopy (Trasporto piatto e omotopia)
Sia $\nabla$ piatta. Se $c$ e $c_1$ sono omotopo a estremi fissi, allora $P_c = P_{c_1}$.
:::

::: proof
Su un aperto connesso $U$ con un riferimento parallelo, una sezione è parallela esattamente quando le sue componenti sono costanti. Quindi $E|_U$ è unione disgiunta delle immagini delle sezioni parallele su $U$. Dai a $E$ la topologia più fine in cui le immagini di tutte le sezioni parallele locali sono aperte. Allora $\pi \colon E \to M$ è un rivestimento, e i sollevamenti di una curva sono le sezioni parallele lungo essa. Per il @cor:covr-path-homotopy i sollevamenti di curve omotope che partono dallo stesso punto hanno lo stesso estremo.
:::

Sia $M$ connesso, sia $q \colon \tilde{M} \to M$ il suo rivestimento universale (@thm:covr-universal), e scegli $\tilde{p}$ sopra $p$. Per il @thm:covr-deck-group ogni $\gamma = [c] \in \pi_1(M, p)$ dà una trasformazione di rivestimento, che scriviamo $x \mapsto \gamma x$. Porta $\tilde{p}$ all'estremo del sollevamento di $c$ da $\tilde{p}$. Sia $\rho \colon \pi_1(M, p) \to \mathrm{GL}(r)$ un omomorfismo. Il gruppo agisce su $\tilde{M} \times \mathbb{R}^r$ con
$$ \gamma \cdot (x, v) = (\gamma x, \rho(\gamma) v) , \qquad E_\rho = (\tilde{M} \times \mathbb{R}^r) / \pi_1(M, p) . $$ {#eq:lcc-flat-bundle}

Il trasporto richiede una curva liscia a tratti. Ogni cammino è omotopo a estremi fissi a una curva di questo tipo: dividi in un numero finito di pezzi che stanno in palle di carte, e sostituisci ogni pezzo con un segmento nella sua carta. Quindi prendiamo curve lisce a tratti in tutte le classi di omotopia che seguono.

::: theorem thm:lcc-flat-bundles (Fibrati piatti)
Sia $M$ connesso e $p \in M$.

1. $E_\rho$ è un fibrato vettoriale su $M$, e la connessione banale di $\tilde{M} \times \mathbb{R}^r$ induce su di esso una connessione piatta.
2. Sia $\nabla$ una connessione piatta su $E$. Allora $\rho([c]) = P_c^{-1}$ definisce un omomorfismo $\pi_1(M, p) \to \mathrm{GL}(E_p)$. Una base di $E_p$ lo trasforma in un omomorfismo in $\mathrm{GL}(r)$, ed esiste un isomorfismo $E_\rho \to E$ che manda la connessione di $E_\rho$ in $\nabla$.
3. $E_\rho$ ed $E_\sigma$ sono isomorfi come fibrati con connessione esattamente quando $\sigma = h \rho h^{-1}$ per qualche $h \in \mathrm{GL}(r)$.
:::

L'inverso nella parte 2 esiste perché $c \mapsto P_c$ inverte i prodotti. Lo stesso teorema vale con $\mathbb{C}^r$.

::: proof
*Parte 1.* Sia $U \subseteq M$ connesso e banalizzato, con un foglio $\tilde{U}$. Ogni orbita sopra $U$ ha esattamente un punto in $\tilde{U} \times \mathbb{R}^r$. Questo dà una biiezione $E_\rho|_U \to U \times \mathbb{R}^r$. Un altro foglio $\gamma \tilde{U}$ la cambia con la matrice costante $\rho(\gamma)$. Quindi le biiezioni sono le banalizzazioni locali di un fibrato vettoriale, e tutte le matrici di transizione sono localmente costanti. Per l'@eq:lcc-change-of-frame con $da = 0$, le connessioni banali coincidono. La loro curvatura è $0$.

*Parte 2.* Per il @lem:lcc-homotopy, $\rho$ è ben definita, ed è un omomorfismo. Per $x \in \tilde{M}$ prendi un cammino da $\tilde{p}$ a $x$, e sia $c_x$ la sua immagine in $M$. Tutti questi cammini sono omotopi, quindi $\Phi(x, v) = P_{c_x} v$ è un'applicazione ben definita $\tilde{M} \times E_p \to E$. A $v$ fissato essa è, intorno a ogni punto, una sezione parallela composta con $q$. Quindi $\Phi$ è liscia, e manda la connessione banale in $\nabla$. Un cammino da $\tilde{p}$ a $\gamma x$, con $\gamma = [c]$, è il sollevamento di $c$ seguito da $\gamma$ applicato al cammino verso $x$. Quindi $\Phi(\gamma x, \rho(\gamma) v) = P_{c_x} P_c \, \rho(\gamma) v = P_{c_x} v = \Phi(x, v)$, e $\Phi$ è costante sulle orbite. Le fibre di $q$ sono orbite e ogni $P_{c_x}$ è un isomorfismo. Quindi $\Phi$ dà una biiezione $E_\rho \to E$ che è lineare sulle fibre e manda riferimenti paralleli in riferimenti paralleli.

*Parte 3.* In $E_\rho$ la sezione parallela lungo $c$ a partire dalla classe di $(\tilde{p}, v)$ arriva alla classe di $(\gamma \tilde{p}, v)$, che è la classe di $(\tilde{p}, \rho(\gamma)^{-1} v)$. Quindi il trasporto è $\rho(\gamma)^{-1}$. Un isomorfismo che conserva le connessioni commuta con il trasporto. Il suo valore $h$ in $p$ soddisfa $h \rho(\gamma)^{-1} = \sigma(\gamma)^{-1} h$. Viceversa $(x, v) \mapsto (x, hv)$ passa ai quozienti.
:::

::: example ex:lcc-circle (Fibrati piatti sulla circonferenza)
Qui $\pi_1 = \mathbb{Z}$, e $\rho$ è data da una singola matrice $\rho(1)$. Per i fibrati in rette reali con connessione metrica, $\rho(1) = \pm 1$, come nella @fig:lcc-flat-bundle. Il fibrato in rette complesso del @pit:lcc-local-only con $\nabla = d + ia \, d\theta$ ha le sezioni parallele $y_0 e^{-ia\theta}$. Quindi la sua olonomia è $e^{-2\pi ia}$, e $\rho(1) = e^{2\pi ia}$. Due di queste connessioni sono isomorfe esattamente quando i numeri $a$ differiscono di un intero.
:::

::: figure fig:lcc-flat-bundle {fig=g8-lcc-flat-bundle width=1.0}
I due fibrati in rette piatti con metrica sulla circonferenza. (a) Il cilindro, con $\rho(1) = 1$. La sezione parallela si chiude. (b) Il nastro di Möbius, con $\rho(1) = -1$. La sezione parallela parte dall'altezza $0.6$ e torna all'altezza $-0.6$.
:::

Su una varietà semplicemente connessa ogni fibrato piatto è banale, per la parte 2. Quindi il fibrato tangente di $S^2$ non ha connessione piatta, poiché ogni campo su $S^2$ ha uno zero (@thm:ggb-poincare-hopf).

## L'identità di Bianchi

::: proposition prop:lcc-bianchi (L'identità di Bianchi)
Sia $\nabla$ una connessione su un fibrato vettoriale reale o complesso $E$.

1. In ogni riferimento $d\Omega = \Omega \wedge \omega - \omega \wedge \Omega$.
2. La $2$-forma $\operatorname{tr} \Omega$ non dipende dal riferimento, ed è chiusa.
3. Se $\nabla' = \nabla + A$, allora $\operatorname{tr} \Omega' - \operatorname{tr} \Omega = d(\operatorname{tr} A)$.
:::

::: proof
Per 1, prendi $d$ dell'@eq:lcc-structure. Allora $d\Omega = d\omega \wedge \omega - \omega \wedge d\omega$. Ponendo $d\omega = \Omega - \omega \wedge \omega$, i termini con tre fattori $\omega$ si cancellano.

Per 2, $\operatorname{tr}(a^{-1} \Omega a) = \operatorname{tr} \Omega$. Una $2$-forma commuta con una $1$-forma, quindi $\operatorname{tr}(\Omega \wedge \omega) = \Omega^i_j \wedge \omega^j_i = \omega^j_i \wedge \Omega^i_j = \operatorname{tr}(\omega \wedge \Omega)$, e $d \operatorname{tr} \Omega = 0$ per 1. Per 3, due $1$-forme anticommutano, quindi $\operatorname{tr}(\omega \wedge \omega) = -\operatorname{tr}(\omega \wedge \omega) = 0$. Quindi $\operatorname{tr} \Omega = d \operatorname{tr} \omega$ in ogni riferimento. La matrice di $\nabla'$ è $\omega + A$. La forma $\operatorname{tr} A$ è definita su tutto $M$, poiché $A$ ha valori in $\operatorname{End} E$.
:::

Per la parte 3 la classe di $\operatorname{tr} \Omega$ nella coomologia di de Rham appartiene al fibrato, non alla connessione. Per un fibrato reale questa classe è $0$: una connessione metrica ha matrice $\Omega$ antisimmetrica nei riferimenti ortonormali, quindi $\operatorname{tr} \Omega = 0$. Per un fibrato complesso non deve essere $0$. Sul fibrato tautologico l'integrale di $\Omega$ è $2\pi i$ per ogni connessione, per l'@eq:lcc-tautological-integral, parte 3 e il @thm:stk-stokes. Quindi questo fibrato non ha connessione piatta.

::: check chk:lcc-holonomy
1. Qual è il gruppo di olonomia della connessione banale? E per il nastro di Möbius nella @fig:lcc-flat-bundle?
2. Per quali valori reali di $a$ il gruppo di olonomia di $d + ia \, d\theta$ sulla circonferenza è finito?
3. Il gruppo fondamentale di $\mathbb{R}P^2$ ha due elementi. Quanti fibrati piatti reali di rango $r$ su $\mathbb{R}P^2$ esistono, a meno di isomorfismi che conservano le connessioni?
:::
