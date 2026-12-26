---
title: Soluzioni
source: content/A9-lie-algebras/07-root-systems/solutions.md
source_hash: "edc40ec9"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:rsys-opening
1. La riflessione di $\varepsilon_1$ cambia il segno della prima coordinata, quindi $\beta$ va in $-\varepsilon_1 + \varepsilon_2$. La riflessione di $\beta$ manda $\varepsilon_1$ in $\varepsilon_1 - (\varepsilon_1 + \varepsilon_2) = -\varepsilon_2$.
2. Nessuna per $A_2$: gli angoli tra radici sono multipli di $60^\circ$, quindi nessuna radice è ortogonale a un'altra radice. Tutte per $B_2$: ogni radice è ortogonale a un'altra radice della stessa lunghezza.
3. Per $2\cos45^\circ = \sqrt2$. Questo non è un numero intero.
:::

::: answer chk:rsys-axioms
1. Il primo insieme soddisfa tutti gli assiomi tranne (R2). Nel secondo insieme valgono (R1) e (R2). (R4) vale: con $\alpha = \tfrac12(\varepsilon_1 + \varepsilon_2)$ si ha $\langle\varepsilon_i, \alpha\rangle = 2$ e $\langle\alpha, \varepsilon_i\rangle = 1$. (R3) non vale, poiché $s_{\varepsilon_1}(\alpha) = \tfrac12(-\varepsilon_1 + \varepsilon_2)$ non appartiene all'insieme.
2. Sì. Tutte e sei le radici hanno la stessa lunghezza, e $f$ manda radici in radici. Quindi $(f(\beta), f(\alpha)) = \tfrac12\langle\beta, \alpha\rangle(\alpha, \alpha) = (\beta, \alpha)$ per tutte le radici $\alpha, \beta$. Le radici generano il piano, quindi $f$ conserva il prodotto scalare.
3. $\alpha^\vee = 2\alpha/2 = \alpha$, quindi $\Phi^\vee = \Phi$.
:::

::: answer chk:rsys-pairs
1. $s_\alpha(\beta) = \beta - 3\alpha$ è una radice, e la stringa di $\beta$ lungo $\alpha$ non ha buchi. Quindi $\beta - \alpha$, $\beta - 2\alpha$ e $\beta - 3\alpha$ sono radici. Una quarta è $\alpha - \beta$.
2. No. Se l'angolo non è $90^\circ$, il rapporto dei quadrati delle lunghezze è $1$, $2$ oppure $3$, non $5$. Per radici opposte è $1$.
3. La stringa di $\beta$ lungo $\alpha$ ha $r = 0$ e $q \geq 1$, poiché $\beta - \alpha \notin \Phi$. (Qui $\beta \neq \pm\alpha$, perché $2\alpha$ e $0$ non sono radici.) Quindi $\langle\beta, \alpha\rangle = -q < 0$, e il segno è negativo.
:::

::: answer chk:rsys-rank-two
1. $B_2$. Gli angoli negli altri sono multipli di $90^\circ$, $60^\circ$ o $30^\circ$.
2. In $A_1 \times A_1$, $B_2$ e $G_2$. In $A_2$ non ce ne sono.
3. La dimensione è $2 + \lvert\Phi\rvert$, quindi è $6$, $8$, $10$ o $14$.
:::

::: answer chk:rsys-bases
1. Una base ha due radici che formano un angolo ottuso o retto e non sono opposte, quindi l'angolo è $120^\circ$. Le radici che formano quest'angolo con $\alpha$ sono $\beta$ e $-(\alpha + \beta)$. Sia $\{\alpha, \beta\}$ che $\{\alpha, -\alpha - \beta\}$ sono basi. Per la seconda, $-\beta = \alpha + (-\alpha - \beta)$ è la terza radice positiva.
2. Non è regolare per $B_2$, poiché è ortogonale a $\varepsilon_1 - \varepsilon_2$. È regolare per $A_1 \times A_1$, poiché $(\gamma, \pm\varepsilon_i) = \pm1$.
3. $-\Delta$ è una base di $E$. Rispetto a $-\Delta$ i coefficienti di una radice cambiano segno, quindi restano tutti $\geq 0$ o tutti $\leq 0$. Le radici positive di $-\Delta$ sono gli elementi di $\Phi^-$.
:::

::: answer chk:rsys-chambers
1. $v_1 > v_2 > 0$. Questo è il settore di $45^\circ$ tra il semiasse positivo del primo asse e la diagonale.
2. $-\Delta$: per $\gamma \in C(\Delta)$ la camera opposta contiene $-\gamma$, e $(-\gamma, -\alpha) > 0$ per $\alpha \in \Delta$.
3. Due. La riflessione di $\pm\alpha$ è il punto $0$ della retta $E$, e lascia due semirette.
:::

::: answer chk:rsys-heights
1. $A_2$: $\alpha_1$ e $\alpha_2$ di altezza $1$, $\alpha_1 + \alpha_2$ di altezza $2$. $B_2$ con la radice corta $\alpha_2$: $\alpha_1$ e $\alpha_2$ di altezza $1$, $\alpha_1 + \alpha_2$ di altezza $2$ e $\alpha_1 + 2\alpha_2$ di altezza $3$.
2. $\varepsilon_i - \varepsilon_j = \alpha_i + \alpha_{i+1} + \dots + \alpha_{j-1}$ ha altezza $j - i$.
3. Appartiene a $Q$, poiché i suoi coefficienti sono interi. Non è una radice, per (R2), poiché $\alpha_1 + \alpha_2$ è una radice.
:::

::: answer chk:rsys-irreducible
1. Il rango è $2 + 2 = 4$ e ci sono $6 + 8 = 14$ radici. Un vettore $v = v_1 + v_2$ è regolare esattamente quando $v_1$ e $v_2$ sono regolari per le due parti, e i segni per le due parti sono indipendenti. Quindi ci sono $6 \cdot 8 = 48$ camere.
2. No in rango $2$, per il @thm:rsys-rank-two. In rango $3$ l'unione ortogonale di $A_1$ e $B_2$ ha $2 + 8 = 10$ radici.
3. Il rango di $\Phi$ è $1$, quindi $\Phi = \{\alpha, -\alpha\}$. Queste due radici non sono ortogonali, quindi $\Phi$ è irriducibile e $L$ è semplice per il @thm:rsys-simple-irreducible.
:::

::: answer chk:rsys-classical
1. Sono $\varepsilon_1, \varepsilon_2, \varepsilon_3$ e $\varepsilon_i \pm \varepsilon_j$ per $i < j$, nove in totale. Con $\varepsilon_1 = \alpha_1 + \alpha_2 + \alpha_3$ e $\varepsilon_2 = \alpha_2 + \alpha_3$ si ottiene $\varepsilon_1 + \varepsilon_2 = \alpha_1 + 2\alpha_2 + 2\alpha_3$, di altezza $5$.
2. $B_4$ e $C_4$ hanno $32$ radici, e $D_4$ ne ha $24$. Le radici lunghe di $C_4$ sono gli $8$ vettori $\pm2\varepsilon_i$.
3. $\varepsilon_1$ sta in $B_n$ e non in $B_n^\vee = C_n$. Per la seconda domanda conta le radici $\alpha$ per cui qualche radice $\beta \neq \pm\alpha$ soddisfa $\langle\beta, \alpha\rangle = \pm2$. Un isomorfismo conserva questo numero. Per la @prop:rsys-pairs una tale $\alpha$ è più corta di $\beta$, quindi è una radice corta, e ogni radice corta è di questo tipo. $B_3$ ha $6$ radici corte e $C_3$ ne ha $12$.
:::

## Esercizi

::: solution exr:rsys-b2-axioms
L'insieme ha $8$ elementi, contiene la base $\varepsilon_1, \varepsilon_2$ e non contiene $0$. Questa è (R1). I multipli $c\alpha$ di una radice devono avere di nuovo coordinate in $\{0, 1, -1\}$, quindi $c = \pm1$. Questa è (R2). Le riflessioni sono

| $\alpha$ | $s_\alpha(x, y)$ | $\langle(x, y), \alpha\rangle$ |
| --- | --- | --- |
| $\varepsilon_1$ | $(-x, y)$ | $2x$ |
| $\varepsilon_2$ | $(x, -y)$ | $2y$ |
| $\varepsilon_1 + \varepsilon_2$ | $(-y, -x)$ | $x + y$ |
| $\varepsilon_1 - \varepsilon_2$ | $(y, x)$ | $x - y$ |

$\Phi$ è formato dai vettori non nulli con coordinate in $\{0, 1, -1\}$. Ciascun $s_\alpha$ cambia segni o scambia le coordinate, quindi manda $\Phi$ in sé stesso. Questa è la (R3). L'ultima colonna assume valori interi su $\Phi$, quindi vale la (R4). I valori sono $0, \pm2$ per le $\alpha$ corte, e $0, \pm1, \pm2$ per le $\alpha$ lunghe.
:::

::: solution exr:rsys-g2-positive
1. Le radici positive sono nella tabella. Quelle corte hanno $(\beta, \beta) = 2$, mentre quelle lunghe hanno $(\beta, \beta) = 6$.

| Radice | Coordinate | Lunghezza | $(\beta, \gamma)$ |
| --- | --- | --- | --- |
| $\alpha_1$ | $(1, -1, 0)$ | corta | $1$ |
| $\alpha_2$ | $(-2, 1, 1)$ | lunga | $1$ |
| $\alpha_1 + \alpha_2$ | $(-1, 0, 1)$ | corta | $2$ |
| $2\alpha_1 + \alpha_2$ | $(0, -1, 1)$ | corta | $3$ |
| $3\alpha_1 + \alpha_2$ | $(1, -2, 1)$ | lunga | $4$ |
| $3\alpha_1 + 2\alpha_2$ | $(-1, -1, 2)$ | lunga | $5$ |

2. Sia $\gamma = (x, y, z)$. Da $x + y + z = 0$ la seconda condizione dà $-3x = 1$, quindi $x = -\tfrac13$. La prima dà $y = -\tfrac43$, e così $z = \tfrac53$. Poiché $(\gamma, \alpha_i) = 1$, il numero $(\beta, \gamma)$ è la somma dei coefficienti di $\beta$, la sua altezza.
:::

::: solution exr:rsys-b2-dual
Le coradici sono $\pm2\varepsilon_1$, $\pm2\varepsilon_2$ e $\pm\varepsilon_1 \pm \varepsilon_2$. Sia $f(\varepsilon_1) = \tfrac12(\varepsilon_1 + \varepsilon_2)$ e $f(\varepsilon_2) = \tfrac12(\varepsilon_1 - \varepsilon_2)$. Allora $f$ manda gli elementi lunghi $2\varepsilon_1$, $2\varepsilon_2$ nelle radici lunghe $\varepsilon_1 + \varepsilon_2$, $\varepsilon_1 - \varepsilon_2$, e gli elementi corti $\varepsilon_1 + \varepsilon_2$, $\varepsilon_1 - \varepsilon_2$ nelle radici corte $\varepsilon_1$, $\varepsilon_2$. Con i vettori opposti, $f(\Phi^\vee) = \Phi$. I vettori $f(\varepsilon_1)$ e $f(\varepsilon_2)$ sono ortogonali e il quadrato della loro lunghezza è $\tfrac12$. Quindi $(f(v), f(w)) = \tfrac12(v, w)$, e $f$ conserva gli accoppiamenti.

Un elemento lungo di $\Phi^\vee$ è coradice di una radice corta. Quindi $\alpha \mapsto f(\alpha^\vee)$ manda $\Phi$ in sé e scambia radici lunghe e corte.
:::

::: solution exr:rsys-regular
1. I valori su $\varepsilon_1, \varepsilon_2, \varepsilon_3$ sono $1, 3, 2$. Le somme e le differenze di due di questi numeri non sono uguali a $0$, quindi $\gamma$ è regolare. Le radici positive con i loro valori sono

| Valore | Radici |
| --- | --- |
| $1$ | $\varepsilon_1$, $\varepsilon_3 - \varepsilon_1$, $\varepsilon_2 - \varepsilon_3$ |
| $2$ | $\varepsilon_3$, $\varepsilon_2 - \varepsilon_1$ |
| $3$ | $\varepsilon_2$, $\varepsilon_1 + \varepsilon_3$ |
| $4$ | $\varepsilon_1 + \varepsilon_2$ |
| $5$ | $\varepsilon_2 + \varepsilon_3$ |

Tutti i valori sono interi, quindi le radici di valore $1$ non sono somme di due radici positive. Una base di $B_3$ ha tre elementi. Dunque $\Delta(\gamma) = \{\varepsilon_2 - \varepsilon_3, \varepsilon_3 - \varepsilon_1, \varepsilon_1\}$.

2. La camera è $C(\Delta(\gamma))$, quindi è data da $v_2 > v_3$, $v_3 > v_1$ e $v_1 > 0$. Un vettore è regolare per $B_3$ esattamente quando le sue coordinate non sono $0$ e hanno valori assoluti distinti. I segni di $v_i$ e $v_i \pm v_j$ dipendono solo dai segni delle coordinate e dall'ordine di $\lvert v_1\rvert, \lvert v_2\rvert, \lvert v_3\rvert$, e li determinano entrambi. Quindi ci sono $2^3 \cdot 3! = 48$ camere.
:::

::: solution exr:rsys-a3-d3
Siano $\alpha_i = \varepsilon_i - \varepsilon_{i+1}$ per $i = 1, 2, 3$ la base di $A_3$. Definiamo $f$ ponendo
$$ f(\alpha_1) = \varepsilon_2 - \varepsilon_3, \qquad f(\alpha_2) = \varepsilon_1 - \varepsilon_2, \qquad f(\alpha_3) = \varepsilon_2 + \varepsilon_3 . $$
Da entrambe le parti i tre vettori hanno $(\alpha, \alpha) = 2$, il primo e il terzo sono ortogonali, e gli altri due prodotti scalari valgono $-1$. Quindi $f$ conserva i prodotti scalari di una base, ed è un isomorfismo lineare che conserva il prodotto scalare. Le altre radici positive di $A_3$ vengono mandate in
$$ f(\alpha_1 + \alpha_2) = \varepsilon_1 - \varepsilon_3, \qquad f(\alpha_2 + \alpha_3) = \varepsilon_1 + \varepsilon_3, \qquad f(\alpha_1 + \alpha_2 + \alpha_3) = \varepsilon_1 + \varepsilon_2 . $$
Le sei immagini sono i vettori $\varepsilon_i \pm \varepsilon_j$ con $i < j$. Insieme ai loro opposti sono tutte le radici di $D_3$. Quindi $f(A_3) = D_3$, e $f$ è un isomorfismo.
:::

::: solution exr:rsys-pairs
1. $s_\beta(\alpha) = \alpha - a\beta$ e $s_\alpha(\beta) = \beta - b\alpha$. Quindi $s_\alpha s_\beta(\alpha) = -\alpha - a(\beta - b\alpha) = (ab - 1)\alpha - a\beta$ e $s_\alpha s_\beta(\beta) = -s_\alpha(\beta) = b\alpha - \beta$. La matrice è
$$ \begin{bmatrix} ab - 1 & b \\ -a & -1 \end{bmatrix} , $$
con traccia $ab - 2$.
2. Entrambe le riflessioni mandano il piano in sé e hanno determinante $-1$ su di esso. Quindi il prodotto è ortogonale con determinante $1$ e per la @prop:orth-two-by-two è una rotazione di un angolo $\varphi$, con traccia $2\cos\varphi$. Non è l'identità: altrimenti $s_\alpha = s_\beta$ sul piano, quindi $s_\beta(\alpha) = -\alpha$ e $\alpha$ sarebbe un multiplo di $\beta$, contro (R2). Quindi $-2 \leq 2\cos\varphi < 2$ e $0 \leq ab < 4$. Per (R4), $ab$ è un numero intero.
3. $\cos\varphi = \tfrac12(ab - 2)$ vale $-1, -\tfrac12, 0, \tfrac12$ per $ab = 0, 1, 2, 3$. Quindi $\varphi$ è $180^\circ$, $120^\circ$, $90^\circ$ o $60^\circ$ a meno del segno, e gli ordini sono $2, 3, 4, 6$.
:::

::: solution exr:rsys-difference
Sia $(\alpha, \beta) > 0$. Se $\alpha - \beta$ è una radice, lo è anche $\beta - \alpha$. Quindi possiamo scambiare le due radici e supporre $(\alpha, \alpha) \leq (\beta, \beta)$. Per (R2) le radici non sono proporzionali, quindi la disuguaglianza di Cauchy e Schwarz è stretta:
$$ (\alpha, \beta)^2 < (\alpha, \alpha)(\beta, \beta) \leq (\beta, \beta)^2 . $$
Quindi $0 < (\alpha, \beta) < (\beta, \beta)$ e $0 < \langle\alpha, \beta\rangle < 2$. Per (R4) questo numero è $1$. Quindi $s_\beta(\alpha) = \alpha - \beta$ è una radice per (R3).
:::

::: solution exr:rsys-obtuse
1. Siano $\alpha \neq \beta$ elementi della base. Per (R3), $s_\alpha(\beta) = \beta - \langle\beta, \alpha\rangle\alpha$ è una radice. I suoi coefficienti nella base sono $1$ in $\beta$, $-\langle\beta, \alpha\rangle$ in $\alpha$ e $0$ altrove. Per (B2) sono tutti $\geq 0$, poiché uno di essi è $1$. Quindi $\langle\beta, \alpha\rangle \leq 0$ e $(\alpha, \beta) \leq 0$.
2. Per la @prop:rsys-pairs gli angoli sono $90^\circ$, $120^\circ$, $135^\circ$ e $150^\circ$. Compaiono nelle basi di $A_1 \times A_1$, $A_2$, $B_2$ e $G_2$.
:::

::: solution exr:rsys-dual
Per il @thm:rsys-base-exists esiste un $\gamma$ regolare con $\Delta = \Delta(\gamma)$. I numeri $(\alpha^\vee, \gamma)$ e $(\alpha, \gamma)$ hanno lo stesso segno, poiché $\alpha^\vee$ è un multiplo positivo di $\alpha$. Quindi $\gamma$ è regolare per $\Phi^\vee$, e $(\Phi^\vee)^+(\gamma)$ è l'insieme dei $\beta^\vee$ con $\beta \in \Phi^+$. Sia $\Delta'$ la base di $\Phi^\vee$ che appartiene a $\gamma$.

Sia $\alpha \in \Delta$. Allora $\alpha^\vee = \sum_{\delta \in \Delta'} m_\delta\delta$ con interi $m_\delta \geq 0$. Ciascun $\delta$ è $\beta^\vee$ per una radice positiva $\beta$ di $\Phi$. Quindi $\delta$ è una combinazione di $\Delta$ con coefficienti $\geq 0$. Per $\alpha' \in \Delta$ con $\alpha' \neq \alpha$ il coefficiente di $\alpha'$ in $\alpha^\vee$ è $0$. Quindi è $0$ in ciascun $\delta$ con $m_\delta > 0$, e questi $\delta$ sono multipli di $\alpha$. Esiste almeno un tale $\delta$. È una radice positiva di $\Phi^\vee$ e un multiplo di $\alpha^\vee$, quindi $\delta = \alpha^\vee$ per (R2). Dunque $\alpha^\vee \in \Delta'$.

Questo dà $\Delta^\vee \subseteq \Delta'$. Entrambi gli insiemi hanno tanti elementi quanto il rango, quindi $\Delta^\vee = \Delta'$ è una base.
:::

::: solution exr:rsys-rank-two-chambers
1. Una base è $\Delta(\gamma)$ per un $\gamma$ regolare. Le radici hanno direzioni $j \cdot 180^\circ/m$ e nessuna è ortogonale a $\gamma$. Quindi il semipiano aperto $(v, \gamma) > 0$ contiene $m$ radici vicine $\beta_k, \dots, \beta_{k + m - 1}$. La base ha due elementi e le altre radici positive sono combinazioni di essi con coefficienti $\geq 0$. Quindi giacciono nel settore tra le due radici semplici. Dunque le radici semplici sono quelle esterne, $\beta_k$ e $\beta_{k + m - 1}$. Viceversa, sia $\gamma$ il vettore a metà tra le direzioni di $\beta_k$ e $\beta_{k + m - 1}$. I suoi angoli con queste radici sono $\tfrac12(m - 1) \cdot 180^\circ/m < 90^\circ$, e i suoi angoli con le $m$ radici rimanenti, che sono le opposte, sono maggiori di $90^\circ$. Quindi $\gamma$ è regolare e la sua base è $\{\beta_k, \beta_{k + m - 1}\}$. L'angolo è $(m - 1) \cdot 180^\circ/m = 180^\circ - 180^\circ/m$.

2. I $2m$ insiemi sono distinti: il semipiano di $\{\beta_k, \beta_{k+m-1}\}$ contiene le radici $\beta_k, \dots, \beta_{k+m-1}$, e questi insiemi sono distinti al variare di $k$. Quindi ci sono $2m$ basi e per la @prop:rsys-chambers-bases ci sono $2m$ camere: $6$, $8$ e $12$ per $m = 3, 4, 6$. La radice $\beta_j$ appartiene alle basi relative a $k = j$ e $k = j - m + 1$. Queste sono distinte, poiché $1 \leq m - 1 < 2m$. Quindi ogni radice appartiene a due basi.
:::

::: solution exr:rsys-compute
La funzione `Closure` applicata a `SimpleA(3)`, `SimpleB(3)`, `SimpleC(3)` e `SimpleD(4)` dà le radici. `Positive` con il vettore di `HeightVector` dà le radici positive, e i prodotti scalari con questo vettore sono le altezze. Il test `TestPrint` stampa i numeri. Esegui con `go test ./A9/rootsys -run TestPrint -v` nella cartella `examples`.

| Tipo | Radici | Radici positive di altezza $1, 2, 3, \dots$ |
| --- | --- | --- |
| $A_3$ | $12$ | $3, 2, 1$ |
| $B_3$ | $18$ | $3, 2, 2, 1, 1$ |
| $C_3$ | $18$ | $3, 2, 2, 1, 1$ |
| $D_4$ | $24$ | $4, 3, 3, 1, 1$ |

Il numero delle radici è coerente con la @prop:rsys-classical.
:::

::: solution exr:rsys-lean
```lean
import Mathlib

example (ι R M N : Type*) [CommRing R] [AddCommGroup M] [Module R M]
    [AddCommGroup N] [Module R N] (P : RootPairing ι R M N) (i : ι) :
    P.reflection i ^ 2 = 1 :=
  P.reflection_sq i
```

Un `RootPairing` ha radici in un modulo $M$ e coradici in un modulo $N$ su un anello commutativo, con un accoppiamento perfetto tra i moduli. Le sue riflessioni sono automorfismi lineari di $M$, e $1$ è l'identità.
:::

::: solution exr:rsys-rank-two
1. Per il @lem:rsys-obtuse, $(\alpha, \beta) \leq 0$. Le righe della @prop:rsys-pairs con elementi $\leq 0$ sono le quattro coppie.

2. Sia $f \colon E \to E'$ l'applicazione lineare tale che $f(\alpha) = \alpha'$ e $f(\beta) = \beta'$. Le formule per $s_\alpha$ e $s_\beta$ su $\alpha$ e $\beta$ contengono solo i due interi. Quindi $f \circ s_\alpha = s_{\alpha'} \circ f$ e $f \circ s_\beta = s_{\beta'} \circ f$. Per il punto 3 della @prop:rsys-add-simple, $\Phi$ è costituito da tutte le immagini di $\alpha$ e $\beta$ mediante prodotti di $s_\alpha$ e $s_\beta$, e lo stesso vale per $\Phi'$. Quindi $f(\Phi) = \Phi'$.

Restano da confrontare gli accoppiamenti. Supponiamo che gli interi non siano $0$. Allora $(\beta, \beta)/(\alpha, \alpha) = \langle\beta, \alpha\rangle/\langle\alpha, \beta\rangle$ e $(\alpha, \beta) = \tfrac12\langle\beta, \alpha\rangle(\alpha, \alpha)$. Così con $c = (\alpha', \alpha')/(\alpha, \alpha)$ si ottiene $(f(v), f(w)) = c(v, w)$ per $v, w \in \{\alpha, \beta\}$, e poi per tutti $v, w \in E$. Quindi $f$ conserva tutti gli accoppiamenti. Se entrambi gli interi sono $0$, allora $\Phi = \{\pm\alpha, \pm\beta\}$ e $\Phi' = \{\pm\alpha', \pm\beta'\}$, e tutti i accoppiamenti sono $0$ o $\pm2$ da entrambe le parti.

3. Ogni sistema di radici ha una base, quindi per i punti 1 e 2 ce ne sono al più quattro a meno di isomorfismo. I quattro sistemi di radici dell'@ex:rsys-four hanno rispettivamente $4$, $6$, $8$ e $12$ radici, quindi nessuno di essi è isomorfo a un altro, e ce ne sono esattamente quattro.
:::

::: solution exr:rsys-base-exists
1. Per una somma $v + w$ di vettori positivi considera la prima posizione in cui $v$ o $w$ non è $0$. In quella posizione entrambi i numeri sono $\geq 0$ e uno è $> 0$, quindi $v + w > 0$. L'affermazione sui multipli è chiara dalla definizione. Per $v \neq w$ esattamente uno tra $v - w$ e $w - v$ ha un numero positivo nella sua prima coordinata non nulla.

2. Poiché $0 \notin \Phi$, il punto 1 con $w = 0$ mostra che $\Phi$ è unione disgiunta di $\Phi^+$ e $-\Phi^+$.

*Somme.* Mostriamo che ogni $\beta \in \Phi^+$ è una somma di elementi di $\Delta$, ammettendo ripetizioni. Altrimenti sia $\beta$ l'elemento più piccolo dell'insieme finito $\Phi^+$ per cui ciò non vale. Allora $\beta \notin \Delta$, quindi $\beta = \beta_1 + \beta_2$ con $\beta_i \in \Phi^+$. Poiché $\beta - \beta_1 = \beta_2 > 0$ e $\beta - \beta_2 = \beta_1 > 0$, entrambi sono più piccoli di $\beta$. Dunque sono somme di elementi di $\Delta$, e lo è anche $\beta$, una contraddizione.

*Angoli.* Siano $\alpha \neq \beta$ in $\Delta$ con $(\alpha, \beta) > 0$. Allora $\alpha \neq -\beta$ e $\alpha - \beta$ è una radice per il @cor:rsys-difference. Uno tra $\alpha - \beta$ e $\beta - \alpha$ appartiene a $\Phi^+$. Quindi $\alpha = (\alpha - \beta) + \beta$ oppure $\beta = (\beta - \alpha) + \alpha$ è una somma di due elementi di $\Phi^+$, una contraddizione. Perciò $(\alpha, \beta) \leq 0$.

*Indipendenza.* Sia $\sum_{\alpha \in \Delta} c_\alpha\alpha = 0$. Sia $v$ la somma dei $c_\alpha\alpha$ con $c_\alpha > 0$. Allora $v$ è anche la somma dei $-c_\beta\beta$ con $c_\beta < 0$. Quindi $(v, v)$ è una somma di numeri $c_\alpha(-c_\beta)(\alpha, \beta) \leq 0$, e $v = 0$. Se qualche $c_\alpha$ fosse positivo, allora $v$ sarebbe positivo per il punto 1. Quindi non ce ne sono, e allo stesso modo nessun $c_\beta$ è negativo.

Quindi $\Delta$ è indipendente. Genera $E$, poiché le radici semplici lo generano ed esse sono combinazioni di $\Delta$. Questo dà (B1), e il primo passo dà (B2) con le radici positive $\Phi^+$.

3. Le radici positive sono $\varepsilon_i$ e $\varepsilon_i \pm \varepsilon_j$ per $i < j$. Per la @prop:rsys-classical queste sono le radici positive della base $\varepsilon_1 - \varepsilon_2, \dots, \varepsilon_{n-1} - \varepsilon_n, \varepsilon_n$. L'insieme delle radici positive determina la base (Sezione 7.5), quindi questa è $\Delta$.
:::

::: solution exr:rsys-add-simple
1. Per il @thm:rsys-base-exists esiste $\gamma$ con $(\gamma, \beta') > 0$ per ogni $\beta' \in \Phi^+$. Sia $\beta \in \Phi^+$ con $(\beta, \alpha) \leq 0$ per ogni $\alpha \in \Delta$. Allora $\beta \notin \Delta$, poiché $(\beta, \beta) > 0$. Per il @lem:rsys-obtuse l'insieme $S = \Delta \cup \{\beta\}$ soddisfa le condizioni del @lem:rsys-independent. Quindi $S$ è linearmente indipendente. Ma $\Delta$ è una base di $E$, una contraddizione. Dunque esiste $\alpha \in \Delta$ con $(\beta, \alpha) > 0$.

2. Sia $\beta \in \Phi^+$ con $\beta \neq \alpha$. Per (R2), $\beta$ non è un multiplo di $\alpha$, quindi ha un coefficiente positivo in qualche $\alpha' \in \Delta$ con $\alpha' \neq \alpha$. La radice $s_\alpha(\beta) = \beta - \langle\beta, \alpha\rangle\alpha$ ha lo stesso coefficiente in $\alpha'$, quindi è positiva. Non è $\alpha$, poiché $s_\alpha(-\alpha) = \alpha$ e $\beta \neq -\alpha$. Dunque $s_\alpha$ manda l'insieme in sé. Poiché $s_\alpha^2 = 1$, esso manda l'insieme su sé stesso.

3. Per il punto 2, $s_\alpha$ permuta i termini di $\sigma - \alpha$, quindi $s_\alpha(\sigma - \alpha) = \sigma - \alpha$. Dunque $s_\alpha(\sigma) = \sigma - \alpha + s_\alpha(\alpha) = \sigma - 2\alpha$. Per l'@eq:rsys-reflection, $\langle\sigma, \alpha\rangle = 2$. Per $G_2$ la somma è $\sigma = 10\alpha_1 + 6\alpha_2$. Quindi $\langle\sigma, \alpha_1\rangle = 20 - 18 = 2$ e $\langle\sigma, \alpha_2\rangle = -10 + 12 = 2$.
:::

::: solution exr:rsys-simple-irreducible
1. Se $m = 1$, allora $I_1 = L$, poiché i $t_\alpha$ generano $H$. Sia $m \geq 2$. Allora $\Phi$ è unione ortogonale dei $\Phi_i$ e delle altre parti, e $I_i$ è l'ideale dell'@eq:rsys-ideal. Sia $H_i$ il sottospazio generato dai $t_\alpha$ con $\alpha \in \Phi_i$. Gli $H_i$ generano insieme $H$. L'insieme $\Phi_i$ è contenuto in uno spazio reale di dimensione $\ell_i$, il rango di $\Phi_i$, quindi $\dim_{\mathbb{C}} H_i \leq \ell_i$. La somma degli $\ell_i$ è il rango di $\Phi$, che è $\dim_{\mathbb{C}} H$. Dunque $H = H_1 \oplus \dots \oplus H_m$. Ogni spazio delle radici appartiene a un solo $I_i$. Quindi $L = I_1 \oplus \dots \oplus I_m$.

2. Sia $I$ un ideale semplice di $L$. Se $I = L$, allora $\Phi$ è irriducibile per il @thm:rsys-simple-irreducible, e $I = I_1$. Sia $I \neq L$. Per la seconda metà della dimostrazione di questo teorema, $\Phi$ è unione ortogonale di due insiemi non vuoti $\Phi_I$ e $\Phi_J$. Qui $\Phi_I$ è l'insieme delle radici con $L_\alpha \subseteq I$. Ciascun $\Phi_i$ è irriducibile, ed è l'unione degli insiemi ortogonali $\Phi_i \cap \Phi_I$ e $\Phi_i \cap \Phi_J$. Quindi esso appartiene a uno tra $\Phi_I$ e $\Phi_J$. Scegliamo $i$ tale che $\Phi_i \subseteq \Phi_I$. Per $\alpha \in \Phi_i$ l'elemento $t_\alpha$ è un multiplo di $h_\alpha \in [L_\alpha, L_{-\alpha}] \subseteq I$. Quindi $I_i \subseteq I$. Poiché $I$ è semplice e $I_i$ è un ideale non nullo, $I_i = I$.

Così ogni ideale semplice di $L$ è uno degli $I_i$. Per il @thm:kill-simple-ideals, $L$ è la somma diretta dei suoi ideali semplici. Se qualche $I_i$ non fosse semplice, gli ideali semplici sarebbero fra gli altri e la loro somma non sarebbe $L$ per il punto 1. Quindi tutti gli $I_i$ sono semplici.

3. Ci sono $11 - 3 = 8$ radici e il rango è $3$. La parte $A_2$ ha $6$ radici e rango $2$, quindi restano due radici e rango $1$. Questa è una parte $A_1$. Gli ideali hanno dimensioni $2 + 6 = 8$ e $1 + 2 = 3$. I loro sistemi di radici sono $A_2$ e $A_1$. L'algebra $\mathfrak{sl}_3 \oplus \mathfrak{sl}_2$ è un esempio. L'ideale di dimensione $3$ è il sottospazio generato da $h_\alpha$, $e_\alpha$, $f_\alpha$, quindi è isomorfo a $\mathfrak{sl}_2$. Il fatto che l'altro sia isomorfo a $\mathfrak{sl}_3$ segue dal teorema che citiamo nel Capitolo 9, Sezione 7.4.
:::

::: solution exr:rsys-killing-g2
1. Nella base $\alpha_1, \alpha_2$ ogni $S_i$ è triangolare con elementi diagonali $1, -1$. Quindi $\det S_i = -1$ e $\det T = 1$. Come nell'@exr:rsys-pairs, $T(\alpha_1) = S_1(\alpha_1 - a_{12}\alpha_2) = (a_{12}a_{21} - 1)\alpha_1 - a_{12}\alpha_2$ e $T(\alpha_2) = -S_1(\alpha_2) = a_{21}\alpha_1 - \alpha_2$. Quindi la traccia è $a_{12}a_{21} - 2$.

2. $T$ trasforma l'insieme finito $\Psi$ in sé stesso ed è iniettiva, quindi permuta $\Psi$. Così qualche potenza $T^k$ con $k \geq 1$ lascia fissi tutti gli elementi di $\Psi$. Poiché $\Psi$ genera $V$, $T^k = 1$. Quindi $T$ è diagonalizzabile su $\mathbb{C}$ e i suoi autovalori $\lambda, \lambda^{-1}$ hanno valore assoluto $1$. Quindi $\lvert\operatorname{tr} T\rvert \leq 2$ e $a_{12}a_{21} \leq 4$. Se il prodotto è $4$, allora $\lambda + \lambda^{-1} = 2$, quindi $\lambda = 1$ e $T = 1$. Ma allora $S_1 = S_2$, poiché $S_2^2 = 1$. Questo è falso, perché $S_1(\alpha_1) = -\alpha_1$ e $S_2(\alpha_1) = \alpha_1 - a_{12}\alpha_2$. Quindi il prodotto è al più $3$.

3. Sia $p = a_{12}a_{21}$. Per il teorema di Cayley-Hamilton (@thm:minp-cayley-hamilton), $T^2 - (p - 2)T + 1 = 0$.

- $p = 0$: entrambi gli interi sono $0$ e $T = -1$ ha ordine $2$.
- $p = 1$: $T^2 + T + 1 = 0$. Quindi $T^3 - 1 = (T - 1)(T^2 + T + 1) = 0$. Inoltre $T \neq 1$, poiché $3 \neq 0$. L'ordine è $3$.
- $p = 2$: $T^2 = -1$ e l'ordine è $4$.
- $p = 3$: $T^2 - T + 1 = 0$. Quindi $T^3 + 1 = (T + 1)(T^2 - T + 1) = 0$ e $T^3 = -1$. L'ordine divide $6$ ma non divide $3$. Non è $2$, poiché $T^2 = 1$ darebbe $T^3 = T = -1$ e $T^2 - T + 1 = 3$. Quindi l'ordine è $6$.

Poiché $S_i^2 = 1$, ogni prodotto delle applicazioni $S_1$ e $S_2$ può essere scritto con fattori alternati. Abbiamo $S_1S_2 = T$ e $S_2S_1 = T^{-1}$. Inoltre $S_2 = T^{-1}S_1$. Quindi ogni prodotto è della forma $T^k$ oppure $T^kS_1$. Se $T$ ha ordine finito, ci sono solo un numero finito di prodotti e $\Psi$ è finito.

4. $S_1(\alpha_2) = \alpha_2 + 3\alpha_1$ e $S_2(\alpha_1) = \alpha_1 + \alpha_2$. Seguiamo i due vettori:
$$ \begin{gathered} \alpha_1 \xrightarrow{S_2} \alpha_1 + \alpha_2 \xrightarrow{S_1} 2\alpha_1 + \alpha_2, \\ \alpha_2 \xrightarrow{S_1} 3\alpha_1 + \alpha_2 \xrightarrow{S_2} 3\alpha_1 + 2\alpha_2 . \end{gathered} $$
Qui $S_2$ fissa $2\alpha_1 + \alpha_2$ e $S_1$ fissa $3\alpha_1 + 2\alpha_2$. Inoltre $S_i(\alpha_i) = -\alpha_i$. Quindi questi sei vettori e i loro opposti formano un insieme conservato da entrambe le applicazioni, ed è $\Psi$. Queste sono le radici di $G_2$ dell'@ex:rsys-g2-positive.
:::

::: solution exr:rsys-coxeter
1. Per la @prop:orth-two-by-two ogni elemento di $G$ è una rotazione o una riflessione. Il prodotto di due riflessioni rispetto a rette diverse è una rotazione diversa da $1$, quindi $G$ ne contiene una. Sia $C$ il gruppo delle rotazioni in $G$. Sia $\theta$ il più piccolo angolo con $0^\circ < \theta < 360^\circ$ fra gli angoli di un elemento di $C$. Se $C$ contiene la rotazione di angolo $\varphi$, scriviamo $\varphi = q\theta + \theta'$ con $q$ intero e $0 \leq \theta' < \theta$. La rotazione di angolo $\theta'$ appartiene a $C$, quindi $\theta' = 0$. Per $\varphi = 360^\circ$ si ottiene $\theta = 360^\circ/m$ con $m \geq 2$. Allora $C$ è formato dalle $m$ rotazioni di angoli multipli di $360^\circ/m$. Sia $s \in G$ una riflessione. Per una seconda riflessione $s' \in G$ il prodotto $s's$ appartiene a $C$, quindi $s' \in Cs$. Gli elementi di $Cs$ hanno determinante $-1$, quindi sono riflessioni. Così $G = C \cup Cs$ ha $m$ riflessioni e $2m$ elementi.

Sia $m \geq 3$ e sia $p$ un punto sulla retta di $s$ con $p \neq 0$. Le immagini di $p$ tramite $C$ sono i vertici di un $m$-gono regolare di centro $0$. Le rotazioni in $C$ mandano questo poligono in sé, e allo stesso modo $s$, poiché $s$ manda la rotazione di $p$ di $\varphi$ in quella di $-\varphi$. Quindi $G$ è contenuto nel gruppo delle simmetrie del poligono, che è $D_m$. Questo ha $2m$ elementi (@thm:grp-dihedral-elements), dunque $G$ gli è uguale.

2. Sia $r$ la rotazione di $360^\circ/m$. Poiché $r$ manda $\mathbb{Z}u + \mathbb{Z}v$ in sé stessa, la sua matrice nella base $u, v$ ha elementi interi. Dunque la sua traccia $2\cos(360^\circ/m)$ è un intero. Appartiene a $\{-2, -1, 0, 1\}$, poiché l'angolo non è $0$. Così $360^\circ/m$ vale $180^\circ$, $120^\circ$, $90^\circ$ oppure $60^\circ$, e $m \in \{2, 3, 4, 6\}$. L'ordine di $G$ è $2m$.

3. Sia $G$ il gruppo generato dalle riflessioni di $R_m$. I suoi elementi permutano l'insieme finito $R_m$, che genera il piano. Quindi $G$ è finito. Gli specchi di $\beta_j$ e $\beta_k$ formano l'angolo $(j - k) \cdot 180^\circ/m$, quindi $s_{\beta_j}s_{\beta_k}$ è la rotazione di doppio di questo angolo, un multiplo di $360^\circ/m$. Una rotazione in $G$ è un prodotto di un numero pari dle riflessionioni, quindi il suo angolo è pure un multiplo di $360^\circ/m$. Per $j = 1$ e $k = 0$ si realizza la rotazione di $360^\circ/m$. Quindi il punto 1 vale con questo $m$, e l'ordine è $2m$: $4$, $6$, $8$, $12$. Ognle riflessionione manda $\mu \in Q$ in $\mu - \langle\mu, \alpha\rangle\alpha \in Q$ (Sezione 7.7), quindi $G$ manda il reticolo delle radici in sé stesso. Quindi i quattro sistemi di radici danno tutti e quattro gli ordini del punto 2.
:::
