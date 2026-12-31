---
title: Raggio di iniettività e curvatura
source: content/G8-riemannian-geometry/09-comparison-theorems/06-rtop-klingenberg.md
source_hash: "7f62e7da"
translator: agent
reviewed_by: ""
---

Una maggiorazione $K \le 1$ esclude punti coniugati prima della distanza $\pi$. Non impedisce l'esistenza di geodetiche chiuse corte: un toro piatto sottile ha $K = 0$ e un piccolo raggio di iniettività. In dimensione pari la curvatura positiva le esclude.

## Il raggio di iniettività è raggiunto

::: lemma lem:rtop-attained (Il punto di taglio più vicino)
Sia $M$ compatta e connessa. Esistono punti $p$ e $q \in \operatorname{Cut}(p)$ tali che $d(p, q) = \operatorname{inj}(p) = \operatorname{inj}(M)$.
:::

::: proof
Sia $i_0 = \operatorname{inj}(M)$, che è positivo e finito (@prop:rgeo-injectivity-compact). Scegli $p_j$ con $\operatorname{inj}(p_j) \to i_0$, e versori $\xi_j$ in $p_j$ la cui distanza di taglio è $t_j = \operatorname{inj}(p_j)$ (@thm:svar-cut-domain, @lem:svar-cut-continuous). Passiamo a una sottosuccessione con $p_j \to p$ e $\xi_j \to \xi$. Mostriamo che $c(\xi) \le i_0$. Allora $i_0 \le \operatorname{inj}(p) \le c(\xi) \le i_0$, e $q = \exp_p(i_0 \xi)$ è il punto cercato.

Per il @thm:svar-cut-characterization possiamo passare a una sottosuccessione con una delle due proprietà seguenti. O $d\exp_{p_j}$ non è invertibile in $t_j \xi_j$ per ogni $j$. Allora $d\exp_p$ non è invertibile in $i_0 \xi$, e $c(\xi) \le i_0$. Oppure ci sono versori $\zeta_j \ne \xi_j$ in $p_j$ tali che $\exp_{p_j}(t_j \zeta_j) = \exp_{p_j}(t_j \xi_j)$. Possiamo supporre che $\zeta_j \to \zeta$. Se $\zeta \ne \xi$, allora due geodetiche di lunghezza $i_0$ portano da $p$ a $\exp_p(i_0\xi)$, e $c(\xi) \le i_0$. Se $\zeta = \xi$, allora l'applicazione $F(x, v) = (x, \exp_x v)$ da $TM$ a $M \times M$ non è iniettiva in un intorno di $(p, i_0 \xi)$. Quindi la sua derivata in quel punto non è invertibile (@thm:bder-inverse-function). In coordinate locali la matrice di questa derivata ha sulla diagonale i blocchi $1$ e $d(\exp_p)_{i_0 \xi}$ e $0$ sopra la diagonale. Quindi $d(\exp_p)_{i_0 \xi}$ non è invertibile, e di nuovo $c(\xi) \le i_0$.
:::

## Dimensione pari

::: theorem thm:rtop-klingenberg (Klingenberg)
Sia $M$ una varietà riemanniana compatta, connessa e orientabile di dimensione pari con $0 < K \le 1$. Allora $\operatorname{inj}(M) \ge \pi$.
:::

Se $0 < K \le b$, moltiplichiamo la metrica per $b$. Il risultato è $\operatorname{inj}(M) \ge \pi/\sqrt{b}$.

::: proof
*Idea: se l'enunciato fosse falso, una geodetica chiusa avrebbe solo due geodetiche minime tra due suoi punti opposti. Lacci più corti lì vicino ne danno una terza.*

*Una geodetica chiusa.* Supponi che $i_0 = \operatorname{inj}(M) < \pi$, e siano $p$ e $q$ come nel @lem:rtop-attained. Per il @cor:rtop-conjugate-distance nessun punto è coniugato a un altro lungo una geodetica di lunghezza $i_0$. Quindi per il @lem:svar-klingenberg ci sono esattamente due geodetiche minime da $p$ a $q$, e le loro velocità in $q$ sono opposte. Poiché $p \in \operatorname{Cut}(q)$ e $d(p, q) = i_0 \le \operatorname{inj}(q)$, il lemma vale anche con $p$ e $q$ scambiati. Quindi le due geodetiche formano una geodetica chiusa $c \colon [0, 2i_0] \to M$ di velocità unitaria con $c(0) = p$ e $c(i_0) = q$.

*Lacci più corti.* Sia $P$ il trasporto parallelo lungo $c$, e $Q$ la sua restrizione a $c'(0)^\perp$. Poiché $M$ è orientabile, $\det Q = \det P = 1$. La dimensione $n - 1$ è dispari, quindi $1$ è un autovalore di $Q$, come nella dimostrazione del @thm:svar-synge. Esiste quindi un campo unitario parallelo chiuso $E \perp c'$ lungo $c$. Sia $c_s(t) = \exp(sE(t))$. Per il @lem:svar-synge si ha $L(c_s) < 2i_0$ per $s > 0$ sufficientemente piccolo (@fig:rtop-klingenberg).

*Il punto più lontano.* Sia $x_s = c_s(0)$, e sia $y_s = c_s(t_s)$ un punto di $c_s$ con la massima distanza $r_s$ da $x_s$. Il laccio ha due parti da $x_s$ a $y_s$, quindi $0 < r_s \le \frac12 L(c_s) < i_0 \le \operatorname{inj}(x_s)$. Quindi esiste una sola geodetica minima $\sigma_s$ di velocità unitaria da $x_s$ a $y_s$, e $d(x_s, \cdot)$ è liscia in un intorno di $y_s$ con gradiente $\sigma_s'(r_s)$. La sua restrizione a $c_s$ ha un massimo in $t_s$, e $0 < t_s < 2i_0$. Quindi $\sigma_s'(r_s) \perp c_s'(t_s)$.

*Il limite.* Sia $s \to 0$ lungo una successione per cui $t_s \to t_*$ e i vettori $\sigma_s'(0)$ convergono a un versore $\xi \in T_pM$. Le funzioni $t \mapsto d(x_s, c_s(t))$ convergono uniformemente a $d(p, c(t)) = \min(t, 2i_0 - t)$. Quindi $t_*$ è il massimo di questa funzione, cioè $t_* = i_0$, e $r_s \to i_0$. Quindi $\sigma(t) = \exp_p(t\xi)$, $0 \le t \le i_0$, è una geodetica da $p$ a $q$ di lunghezza $i_0 = d(p, q)$, e $\sigma'(i_0) \perp c'(i_0)$. Ma le due geodetiche minime da $p$ a $q$ hanno velocità $\pm c'(i_0)$ in $q$. Quindi $\sigma$ è una terza, e questa è una contraddizione.
:::

::: figure fig:rtop-klingenberg {fig=g8-rtop-klingenberg width=1.0}
I punti più lontani sull'ellissoide con semiassi $1$, $1$, $0.6$. (a) L'equatore $c$ e i lacci $c_s$ per $s = 0.2$, $0.4$ e $0.6$. La geodetica minima da $x_s$ al punto più lontano $y_s$ del laccio incontra il laccio ad angolo retto. (b) La distanza sulla superficie da $x_s$ a $c_s(t)$. La curva più alta è per $s = 0$, la più bassa per $s = 0.6$. Ognuna ha il suo massimo in $t = \pi$. Per $s \to 0$ le geodetiche tendono a un semimeridiano di lunghezza $2.5527$. Quindi le metà dell'equatore, di lunghezza $\pi$, non sono minime.
:::

::: example ex:rtop-injectivity (Le ipotesi)
*Il limite è ottimale.* Su $S^n$ si ha $\operatorname{inj} = \pi$. La metrica di $\mathbb{C}P^n$ con $1 \le K \le 4$ ha $\operatorname{inj} = \frac{\pi}{2}$ (@ex:rgeo-cpn). Moltiplicata per $4$ ha $\frac14 \le K \le 1$ e $\operatorname{inj} = \pi$.

*Orientabile.* Il piano $\mathbb{R}P^2$ con $K = 1$ ha $\operatorname{inj} = \frac{\pi}{2}$. La sua geodetica chiusa di lunghezza $\pi$ inverte l'orientamento, quindi $Q = -1$, e nessun campo normale parallelo si chiude.

*Dimensione pari.* Il gruppo di ordine $m$ generato da $(z, w) \mapsto (e^{2\pi i/m} z, e^{2\pi i/m} w)$ agisce su $S^3$. Il quoziente ha $K = 1$, è orientabile, e ha geodetiche chiuse di lunghezza $\frac{2\pi}{m}$. Quindi il suo raggio di iniettività è al più $\frac{\pi}{m}$.
:::

## Dimensione dispari

In dimensione dispari bisogna supporre che $M$ sia semplicemente connessa, e nemmeno questo basta. Berger trovò metriche su $S^3$ con $\varepsilon^2 \le K \le 4 - 3\varepsilon^2$ e geodetiche chiuse di lunghezza $2\pi\varepsilon$, per ogni $\varepsilon \in (0, 1]$ [@abreschmeyer1997, Sezione 1]. Per $\varepsilon \to 0$ il raggio di iniettività tende a $0$, mentre $0 < K \le 4$. Una minorazione per $K$ aiuta. Klingenberg dimostrò quanto segue con altri metodi [@klingenberg1961]. *Sia $M$ una varietà riemanniana compatta e semplicemente connessa con $\frac14 < K \le 1$. Allora $\operatorname{inj}(M) \ge \pi$.* Usiamo questo enunciato senza dimostrazione, e solo per $n$ dispari. La rassegna [@abreschmeyer1997, Teorema 1.6] lo enuncia e descrive la dimostrazione.

::: check chk:rtop-klingenberg
1. Sia $M$ una superficie compatta, connessa e orientabile con $0 < K \le 4$. Trova una minorazione per il suo raggio di iniettività e per il suo diametro.
2. Dove nella dimostrazione del @thm:rtop-klingenberg si usa $K > 0$, e dove $K \le 1$?
3. Perché la terza geodetica non può essere di nuovo una metà di $c$?
:::
