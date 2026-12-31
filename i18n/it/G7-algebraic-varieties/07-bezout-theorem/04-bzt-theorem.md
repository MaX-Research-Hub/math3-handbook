---
title: Il teorema
source: content/G7-algebraic-varieties/07-bezout-theorem/04-bzt-theorem.md
source_hash: "f23320d0"
translator: agent
reviewed_by: ""
---

## Un anello graduato

I numeri $i_p(F, G)$ vengono da anelli locali. La loro somma viene da un solo anello per tutto il piano, l'anello graduato $S/(F, G)$ con $S = k[x, y, z]$. Indichiamo con $S_m$ le forme di grado $m$ insieme a $0$, e poniamo $S_m = 0$ per $m < 0$.

::: lemma lem:bzt-graded (L'anello graduato di due curve) {lean="none: the dimensions of the graded pieces of S/(F, G) need the Koszul exact sequence of two forms without a common factor, which Mathlib does not give for graded pieces"}
Siano $F, G \in S$ forme di gradi $d, e \ge 1$ senza un fattore comune, e sia $A = S/(F, G)$.

1. $\dim_k A_m = de$ per ogni $m \ge d + e - 2$.
2. Sia $L$ una forma lineare tale che $F$, $G$ e $L$ non abbiano uno zero comune in $\mathbb{P}^2$. Se $H \in S$ e $LH \in (F, G)$, allora $H \in (F, G)$.
:::

::: proof
*Parte 1.* Per $C \in S_{m - d - e}$ e $(P, Q) \in S_{m - d} \times S_{m - e}$, considera le applicazioni
$$ 0 \longrightarrow S_{m - d - e} \xrightarrow{\ C \,\mapsto\, (CG, -CF)\ } S_{m - d} \times S_{m - e} \xrightarrow{\ (P, Q) \,\mapsto\, PF + QG\ } S_m \longrightarrow A_m \longrightarrow 0 . $$ {#eq:bzt-koszul}
Questa successione è esatta. Se $PF + QG = 0$, allora $G$ divide $PF$ e quindi $G$ divide $P$. Ponendo $P = CG$ ottieni $Q = -CF$. Le altre proprietà seguono dalle definizioni.

Poni $D(j) = \frac{1}{2}(j + 1)(j + 2)$. Allora $\dim S_j = D(j)$ per ogni $j \ge -2$, poiché $D(-1) = D(-2) = 0$. Per $m \ge d + e - 2$ tutti e quattro i gradi sono almeno $-2$, quindi
$$ \dim A_m = D(m) - D(m - d) - D(m - e) + D(m - d - e) . $$
In questa espressione la parte costante e quella lineare di $D$ si cancellano. La parte $\frac{1}{2}j^2$ dà $\frac{1}{2}\bigl(m^2 - (m - d)^2 - (m - e)^2 + (m - d - e)^2\bigr) = de$.

*Parte 2.* Scegli coordinate con $L = z$ e poni $P_0 = P(x, y, 0)$ per $P \in S$. Sia $zH = PF + QG$. Allora $P_0F_0 + Q_0G_0 = 0$ in $k[x, y]$. Le forme $F_0$ e $G_0$ non hanno uno zero comune in $\mathbb{P}^1$. Quindi sono tutte e due non nulle, dato che una ha uno zero, e non hanno un fattore comune. Quindi $P_0 = CG_0$ e $Q_0 = -CF_0$ per un certo $C \in k[x, y]$. Poni $P' = P - CG$ e $Q' = Q + CF$. Allora $P'F + Q'G = zH$, e $P'_0 = Q'_0 = 0$. Quindi $z$ divide $P'$ e $Q'$, e $H = (P'/z)F + (Q'/z)G$.
:::

Per due cubiche $\dim A_m$ vale $1, 3, 6, 8, 9, 9, 9, \dots$ per $m = 0, 1, 2, \dots$ Il numero $9$ compare per $m = 4 = d + e - 2$ e poi rimane costante.

## Il conteggio

Il risultato principale di questo capitolo è il **teorema di Bézout per le curve del piano proiettivo**.

::: theorem thm:bzt-bezout (Bézout) {lean="none: Mathlib has no intersection numbers of plane curves with their sum over the points of P^2, so Bezout's theorem has no statement there"}
Siano $F, G \in k[x, y, z]$ forme di gradi $d, e \ge 1$ senza un fattore comune. I fattori ripetuti sono ammessi e la caratteristica è qualsiasi. Allora $F$ e $G$ hanno solo un numero finito di punti comuni in $\mathbb{P}^2$, e
$$ \sum_{p \in \mathbb{P}^2} i_p(F, G) = de . $$
:::

Per la dimostrazione scegli una retta all'infinito che non contenga nessun punto comune. A questo punto l'anello affine $k[x, y]/(f, g)$ li contiene tutti. Confrontiamo questo anello con le componenti $A_m$ e scomponiamolo in anelli locali.

::: proof
*I punti comuni sono in numero finito.* Le deomogeneizzazioni $f$ e $g$ non hanno un fattore comune (@lem:pvar-homogenization), quindi $V(f, g)$ è finito (@prop:avar-plane-closed). Lo stesso vale negli altri due pezzi affini.

*Una retta che non li contiene.* Le forme lineari che si annullano in un dato punto formano un piano nello spazio $k^3$ delle forme lineari. Il campo $k$ è infinito, quindi un numero finito di piani non ricopre $k^3$. Quindi c'è una forma lineare $L$ che non si annulla in nessun punto comune. I due membri della formula non dipendono dalle coordinate, quindi possiamo supporre $L = z$.

*L'anello affine.* Poni $B = k[x, y]/(f, g)$. Per $m \ge d + e - 2$ considera l'applicazione lineare
$$ \varphi_m : A_m \to B , \qquad H \mapsto H(x, y, 1) . $$
È iniettiva. Infatti, se $H(x, y, 1) = af + bg$, moltiplicando per una potenza abbastanza alta di $z$ ottieni $z^rH = PF + QG$ con $P, Q \in S$. Per la parte 2 del @lem:bzt-graded, usata $r$ volte, si ha $H \in (F, G)$. Quindi l'immagine $B_m$ di $\varphi_m$ ha dimensione $de$. Poiché $H$ e $zH$ hanno la stessa immagine, $B_m \subseteq B_{m + 1}$, e quindi tutti i $B_m$ sono uguali. Ogni polinomio è della forma $H(x, y, 1)$ per una forma $H$ di grado sufficientemente alto. Perciò $B = B_m$ e $\dim_k B = de$.

*Gli anelli locali.* Poiché $\dim_k B$ è finita, $B$ è un anello artiniano (@prop:nart-finite-algebra) ed è il prodotto delle sue localizzazioni negli ideali massimali (@thm:nart-structure). Gli ideali massimali di $B$ corrispondono ai punti $p \in V(f, g)$ (@thm:avar-dictionary). La localizzazione commuta con i quozienti, quindi
$$ k[x, y]/(f, g) \;\cong\; \prod_{p \in V(f, g)} \mathcal{O}_p/(f, g)\mathcal{O}_p . $$ {#eq:bzt-product}
La dimensione a sinistra è $de$. A destra è la somma dei numeri $i_p(F, G)$. In tutti gli altri punti il numero è $0$.
:::

Quindi due curve si incontrano sempre, in al più $de$ punti. Due curve di gradi $d$ ed $e$ con più di $de$ punti comuni hanno una componente comune.

L'@eq:bzt-product vale per ogni coppia $f, g$ per la quale nessun punto comune sta sulla retta all'infinito. Dice qualcosa di più di un semplice conteggio: possiamo scegliere un valore modulo $(f, g)$ in ogni punto comune, e un unico polinomio assume tutti questi valori. Useremo questo fatto nella @sec:bzt-noether.

::: pitfall pit:bzt-points (Meno punti del prodotto)
Il teorema conta con le molteplicità e i punti possono stare all'infinito. Le curve $yz^3 = x^4$ e $yz^3 = x^4 + y^4$ hanno grado $4$. In un punto comune si ha $y = 0$ e quindi $x = 0$. Esiste quindi un solo punto comune, con numero $16$.
:::

## La dimostrazione con i risultanti

Le dimostrazioni più antiche eliminano una variabile e mostrano come trovare i punti. Supponi che il punto $[0 : 1 : 0]$ non appartenga né a $F$ né a $G$. Possiamo sempre ottenere questa condizione con un cambio di coordinate, poiché un numero finito di curve non ricopre $\mathbb{P}^2$. Allora
$$ F = \alpha y^d + a_1y^{d - 1} + \dots + a_d , \qquad G = \beta y^e + b_1y^{e - 1} + \dots + b_e , $$
con $\alpha, \beta \in k$ diversi da $0$ e forme $a_i, b_i \in k[x, z]$ di grado $i$ oppure $0$. Sia $R(x, z) = \operatorname{Res}_y(F, G)$ il risultante rispetto a $y$ (A5, @def:splf-resultant). È il determinante della matrice di Sylvester (A5, @exr:splf-sylvester) e quindi un polinomio nei coefficienti $a_i$ e $b_i$. Le rette per $[0 : 1 : 0]$ sono le rette $cx = az$ con $[a : c] \in \mathbb{P}^1$.

::: proposition prop:bzt-resultant (Le radici del risultante) {lean="none: Mathlib has the resultant of two polynomials, but not its homogeneous form in two variables with the orders of its zeros as sums of intersection numbers"}
Siano $F, G \in k[x, y, z]$ forme di gradi $d, e \ge 1$ senza un fattore comune, e supponi che $[0 : 1 : 0]$ non appartenga a nessuna delle due. Allora $R = \operatorname{Res}_y(F, G)$ è una forma non nulla di grado $de$ in $x$ e $z$. L'ordine del suo zero in $[a : c]$ è $\sum_p i_p(F, G)$, dove $p$ varia tra i punti della retta $cx = az$.
:::

::: proof
*Il grado.* Un fattore comune su $k(x, z)$ di grado positivo in $y$ può essere scelto primitivo in $k[x, z][y]$. Dividerebbe allora $F$ e $G$ in $k[x, y, z]$ (A4, @lem:pring-divides-primitive), e questo è escluso. Quindi $F$ e $G$ non hanno una radice comune in $y$, e $R \ne 0$. Siano $\xi_1, \dots, \xi_d$ le radici di $F$ e $\eta_1, \dots, \eta_e$ quelle di $G$, in un'estensione del campo $k(x, z)$. Per una nuova variabile $t$ si ha $F(tx, y, tz) = t^dF(x, y/t, z)$. Le radici di $F(tx, y, tz)$ sono quindi le $t\xi_i$, e in modo analogo si ottengono le $t\eta_j$. Quindi
$$ R(tx, tz) = \alpha^e\beta^d\prod_{i, j}(t\xi_i - t\eta_j) = t^{de}R(x, z) . $$

*L'ordine.* Sia $c \ne 0$; il caso $a \ne 0$ è identico con $x$ e $z$ scambiati. Possiamo assumere $c = 1$. Il cambiamento di $x$ in $x + az$ fissa $[0 : 1 : 0]$ e porta la retta in $x = 0$. Poni quindi $a = 0$, $z = 1$, e siano $f, g \in k[x][y]$ le deomogeneizzazioni. Sia $\Lambda = k[x]_{(x)}$, un dominio a ideali principali con primo $x$. Poiché $\alpha$ è un'unità, $M = \Lambda[y]/(f)$ è un $\Lambda$-modulo libero con base $1, y, \dots, y^{d - 1}$. Sia $\mu : M \to M$ la moltiplicazione per $g$. La moltiplicazione per $y$ ha polinomio caratteristico $f/\alpha$, con radici $\xi_i$ per $z = 1$. Quindi $\det \mu = \prod_i g(\xi_i)$ e
$$ R(x, 1) = \alpha^e \det \mu . $$

Per la forma normale di Smith (A4, @thm:snf-smith) esistono basi di $M$ nelle quali $\mu$ è diagonale, con elementi $u_ix^{n_i}$ e unità $u_i$. Nessun elemento è $0$, poiché $\det \mu \ne 0$. Quindi l'ordine di $R(x, 1)$ in $0$ è $\sum n_i$. Questa è anche la dimensione di $M/gM$, somma degli spazi $\Lambda/(x^{n_i})$.

L'anello $M/gM = \Lambda[y]/(f, g)$ ha dimensione finita e una potenza di $x$ lì è uguale a $0$. Perciò i suoi ideali massimali corrispondono ai punti comuni $p$ di $f$ e $g$ sulla retta $x = 0$, e la sua localizzazione in questi ideali è $\mathcal{O}_p/(f, g)$. Per il @thm:nart-structure la sua dimensione è la somma dei numeri $i_p(f, g)$ su questa retta.
:::

Gli ordini degli zeri di una forma di grado $de$ sommano a $de$. Questo dimostra il @thm:bzt-bezout per la seconda volta.

::: example ex:bzt-ellipses (Due ellissi)
Sia $k = \mathbb{C}$ e prendi le coniche $F = x^2 + 4y^2 - 4z^2$ e $G = 4x^2 + y^2 - 4z^2$ dell'@ex:pvar-two-ellipses. Rispetto a $y$ sono $4y^2 + a$ e $y^2 + b$ con $a = x^2 - 4z^2$ e $b = 4x^2 - 4z^2$. Le radici della prima sono $\pm\eta$ con $\eta^2 = -a/4$. Quindi il risultante è
$$ R = 4^2\,(\eta^2 + b)^2 = (4b - a)^2 = 9(5x^2 - 4z^2)^2 . $$
I suoi zeri in $x = \pm 2/\sqrt{5}$ hanno ordine $2$. Su ognuno di essi stanno due punti comuni, ognuno con numero $1$ (@fig:bzt-resultant). In caratteristica $5$ il risultante è $9 \cdot 16z^4$ e tutti i punti comuni stanno sulla retta $z = 0$.
:::

::: figure fig:bzt-resultant {fig=g7-bzt-resultant width=0.66}
Due ellissi e, sotto, su un asse proprio, il grafico del loro risultante $9(5x^2 - 4)^2$. Ognuna delle sue due radici doppie si trova sotto due punti comuni.
:::

::: check chk:bzt-theorem
1. Due quartiche senza un fattore comune hanno un nodo nello stesso punto $p$, con quattro tangenti distinte. In quanti altri punti, al massimo, possono incontrarsi?
2. In quali punti della dimostrazione del @thm:bzt-bezout si usa che $F$ e $G$ non hanno un fattore comune?
3. Calcola $\operatorname{Res}_y$ di $y - x^2$ e $y^2 - x^3$. Perché il suo grado non dà $2 \cdot 3$? Quale punto manca?
:::
