---
title: Misura di Haar a sinistra
source: content/G12-lie-groups/05-haar-measure/02-lhaa-existence.md
source_hash: "0dac4e95"
translator: agent
reviewed_by: ""
---

In questo capitolo $G$ è un gruppo di Lie di dimensione $n$ con algebra di Lie $\mathfrak{g}$. Ha una base numerabile, come ogni varietà in G4, ma può avere infinite componenti. Ogni insieme aperto di $G$ è un'unione numerabile di compatti. Quindi una misura di Borel su $G$ finita sugli insiemi compatti è una [[radon-measure|misura di Radon]] per il @thm:rmk-regular, ed è σ-finita, come richiede il teorema di Fubini.

Per $g \in G$ e $A \subseteq G$ poni $gA = \{ ga : a \in A \}$ e $Ag = \{ ag : a \in A \}$.

::: definition def:lhaa-left-haar (Misura di Haar a sinistra e a destra)
Una **misura di Haar a sinistra** su $G$ è una misura di Radon $\mu \ne 0$ su $G$ tale che $\mu(gA) = \mu(A)$ per ogni $g \in G$ e per ogni insieme di Borel $A$. Una misura di Haar a destra soddisfa invece $\mu(Ag) = \mu(A)$.
:::

::: lean def:lhaa-left-haar
:::

Questa è la [[haar-measure|misura di Haar]] di N6 per un gruppo di Lie. Per una funzione questo significa $\int_G f(gx) \, d\mu(x) = \int_G f(x) \, d\mu(x)$ per ogni funzione di Borel $f \ge 0$ e ogni $g \in G$. In $\mathbb{R}^n$ il gruppo è commutativo, e la misura di Lebesgue ne è un esempio.

::: example ex:lhaa-axb (Le applicazioni $ax + b$)
Sia $G$ il gruppo delle applicazioni $x \mapsto ax + b$ con $a > 0$, scritto $(a, b)$, con $(c, d)(a, b) = (ca, cb + d)$. La moltiplicazione a sinistra per $(c, d)$ è un'applicazione affine del semipiano con determinante $c^2$, e moltiplica $a^2$ per $c^2$. Quindi per il @thm:cvar-change-of-variables la misura $\frac{da \, db}{a^2}$ è una misura di Haar a sinistra. La moltiplicazione a destra per $(c, d)$ è $(a, b) \mapsto (ac, ad + b)$, con determinante $c$, e moltiplica $a$ per $c$. Quindi $\frac{da \, db}{a}$ è una misura di Haar a destra. Nessun multiplo di una è l'altra.

Sia $Q$ la scatola $1 \le a \le 2$, $0 \le b \le 1$. La sua misura a sinistra è $\int_1^2 a^{-2} \, da = \frac12$. Le traslazioni a sinistra $(2^k, 2^k m) \, Q$ con $k, m \in \mathbb{Z}$ sono le scatole $2^k \le a \le 2^{k+1}$, $2^km \le b \le 2^k(m + 1)$. Coprono il semipiano e tutte hanno misura a sinistra $\frac12$ (@fig:lhaa-axb).
:::

::: figure fig:lhaa-axb {fig=g12-lhaa-axb width=0.9}
Traslazioni a sinistra del rettangolo $Q$ nel semipiano delle applicazioni $ax + b$. Ogni rettangolo ha misura di Haar a sinistra $\frac12$. Vicino alla retta $a = 0$ i rettangoli appaiono piccoli nel disegno, perché la densità $a^{-2}$ vi è grande.
:::

## La misura di una forma

Una forma di grado $n$ senza zeri definisce una misura positiva, su una varietà orientabile e anche su una non orientabile.

::: lemma lem:lhaa-density (La misura di una forma) {lean="none: Mathlib has no measure of a differential form on a manifold"}
Sia $M$ una varietà di dimensione $n$, e sia $\omega$ una $n$-forma su $M$ che non si annulla da nessuna parte.

1. Esiste esattamente una misura di Borel $|\omega|$ su $M$ tale che per ogni carta $x \colon U \to \mathbb{R}^n$ con $\omega = h \, dx^1 \wedge \dots \wedge dx^n$ e ogni insieme di Borel $A \subseteq U$
$$ |\omega|(A) = \int_{x(A)} |h \circ x^{-1}| \, dm . $$ {#eq:lhaa-density}
È una misura di Radon, e ogni insieme aperto non vuoto ha misura positiva.
2. Sia $F \colon M \to M$ un diffeomorfismo con $F^*\omega = u\,\omega$ per una funzione $u$. Allora $|\omega|(F(A)) = \int_A |u| \, d|\omega|$ per ogni insieme di Borel $A$.
:::

::: proof
1\. Se $y$ è un'altra carta su $U$, allora $h$ cambia per il fattore $\det D(x \circ y^{-1})$. Per il @thm:cvar-change-of-variables con il valore assoluto di questo determinante, l'integrale è lo stesso. Quindi l'@eq:lhaa-density definisce una misura su ogni dominio di carta, e due di esse coincidono sull'intersezione. Copri $M$ con domini di carta $U_1, U_2, \dots$ con chiusure compatte in carte più grandi. Gli insiemi $V_i = U_i \setminus (U_1 \cup \dots \cup U_{i-1})$ sono disgiunti e coprono $M$. Quindi $|\omega|(A) = \sum_i |\omega|(A \cap V_i)$ è l'unica definizione possibile, ed è una misura con l'@eq:lhaa-density. Ogni $U_i$ ha misura finita, e un compatto è coperto da un numero finito di $U_i$. Un insieme aperto non vuoto contiene un aperto di una carta, dove l'integrale di $|h \circ x^{-1}| > 0$ è positivo.

2\. Tutti e due i membri sono misure in $A$. Quindi basta prendere $A$ in una carta $(U, x)$ tale che $F(U)$ stia in una carta $(V, y)$, con $\omega = h \, dx^1 \wedge \cdots$ e $\omega = k \, dy^1 \wedge \cdots$. Sia $\varphi = y \circ F \circ x^{-1}$. Allora $F^*\omega = u\omega$ dice che $(k \circ F \circ x^{-1})\det D\varphi = (uh) \circ x^{-1}$. Il cambio di variabili $\varphi$ dà la tesi.
:::

## Esistenza e unicità

::: theorem thm:lhaa-haar (Misura di Haar di un gruppo di Lie)
Sia $G$ un gruppo di Lie di dimensione $n$.

1. Sia $\omega$ una $n$-forma invarianti a sinistra su $G$ con $\omega \ne 0$. Allora $|\omega|$ è una misura di Haar a sinistra.
2. Se $\mu$ e $\nu$ sono misure di Haar a sinistra su $G$, allora $\nu = c\mu$ con un numero $c > 0$.
3. Una misura di Haar a sinistra è positiva sugli insiemi aperti non vuoti. Ha massa totale finita esattamente quando $G$ è compatta.
:::

::: proof
1\. Una tale forma esiste. Ha un valore qualsiasi $\omega_e \ne 0$ in $e$, e $\omega_g = (L_{g^{-1}})^*\omega_e$. È liscia e non si annulla da nessuna parte. Per il @lem:lhaa-density con $F = L_g$ e $u = 1$ la misura è invarianti a sinistra.

3\. Sia $\mu$ una misura di Haar a sinistra e $U$ un insieme aperto non vuoto con $\mu(U) = 0$. Un numero finito di traslazioni $gU$ copre un compatto dato, quindi ogni compatto ha misura $0$. Poiché $G$ è un'unione numerabile di compatti, $\mu = 0$, e questa è e questa è una contraddizione. Se $G$ è compatta, allora $\mu(G) < \infty$. Altrimenti prendi un intorno compatto $U$ di $e$ e scegli $g_1, g_2, \dots$ tali che $g_{k+1}$ non stia nel compatto $\bigcup_{i \le k} g_iUU^{-1}$. Allora gli insiemi $g_iU$ sono disgiunti, e hanno tutti la stessa misura positiva. Quindi $\mu(G) = \infty$.

2\. *Piano.* Scrivi l'integrale di $f$ rispetto a $\mu$ come prodotto di un integrale di una funzione fissata rispetto a $\mu$ e di un numero che contiene solo $\nu$. Siano $f$ e $\varphi$ funzioni continue su $G$ con supporto compatto e valori in $[0, \infty)$, con $\varphi \ne 0$. Sia $D(x) = \int_G \varphi(yx) \, d\nu(y)$. La funzione $y \mapsto \varphi(yx)$ è continua con supporto compatto ed è positiva su un insieme aperto non vuoto. Quindi $0 < D(x) < \infty$ per la parte 3. Gli insiemi di Borel di $G \times G$ formano la σ-algebra prodotto, perché $G$ ha una base numerabile. Per il @thm:fub-tonelli $D$ è una funzione di Borel. La funzione $h(x, y) = f(x)\varphi(yx)/D(x)$ è una funzione di Borel su $G \times G$ con valori in $[0, \infty)$, e $\int_G\int_G h(x, y) \, d\nu(y) \, d\mu(x) = \int_G f(x) \, d\mu(x)$. Ora trasformiamo il primo membro in quattro passaggi. Scambiamo gli integrali per il @thm:fub-tonelli. Sostituisci $x$ con $y^{-1}x$ nell'integrale rispetto a $\mu$. Scambia di nuovo. Sostituisci $y$ con $xy$ nell'integrale rispetto a $\nu$. Il primo membro diventa
$$ \int_G\!\int_G h\big( (xy)^{-1}x, \, xy \big) \, d\nu(y) \, d\mu(x) = \int_G\!\int_G h(y^{-1}, xy) \, d\nu(y) \, d\mu(x) . $$
Qui $h(y^{-1}, xy) = f(y^{-1})\varphi(x)/D(y^{-1})$. Otteniamo
$$ \int_G f \, d\mu = \int_G \varphi \, d\mu \cdot \int_G \frac{f(y^{-1})}{D(y^{-1})} \, d\nu(y) . $$ {#eq:lhaa-ratio}
L'ultimo fattore non contiene $\mu$. La stessa formula vale con $\nu$ al posto di $\mu$. Poiché $\int\varphi \, d\mu > 0$ e $\int\varphi \, d\nu > 0$, si ha $\int f \, d\nu = c\int f \, d\mu$ con $c = \int\varphi \, d\nu/\int\varphi \, d\mu$ per ogni $f$. Quindi $\nu = c\mu$ per l'unicità nel @thm:rmk-riesz.
:::

::: lean thm:lhaa-haar
:::

N6 enuncia lo stesso teorema per tutti i gruppi localmente compatti (@thm:rmk-haar). Per essi l'esistenza richiede un'altra costruzione, perché non ci sono forme.

Perché non è comparso alcun segno? Le applicazioni $L_g$ conservano $\omega$ e l'orientazione che essa definisce. Una traslazione a destra può invertire questa orientazione, per esempio quella data da una riflessione in $O(2)$. Ma $|\omega|$ contiene solo valori assoluti, quindi un'applicazione di questo tipo cambia la misura per un fattore positivo. La Sezione 5.3 trova tale fattore.

D'ora in poi $\mu_G$ è una misura di Haar a sinistra su $G$. Se $G$ è compatta, scegli quella con $\mu_G(G) = 1$. Se $G$ è discreta e infinita, prendiamo la misura di conteggio. In un integrale su $G$ scriviamo anche $dg$ per $d\mu_G(g)$.

::: check chk:lhaa-existence
1. Dove nella dimostrazione della parte 2 si usa che le misure sono σ-finite?
2. Quale forma invarianti a sinistra dà la misura $da \, db/a^2$ dell'@ex:lhaa-axb? Esprimila con le forme $a^{-1}da$ e $a^{-1}db$.
3. Sia $H$ un sottogruppo aperto di $G$. Dimostra che $\mu_G$, ristretta a $H$, è una misura di Haar a sinistra su $H$.
:::
