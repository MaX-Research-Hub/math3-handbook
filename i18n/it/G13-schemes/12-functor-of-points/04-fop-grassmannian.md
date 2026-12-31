---
title: Spazi proiettivi e Grassmanniane
source: content/G13-schemes/12-functor-of-points/04-fop-grassmannian.md
source_hash: "f092489f"
translator: agent
reviewed_by: ""
---

## Due modi di vedere una retta

Un morfismo $T \to \mathbb{P}^n$ è un fascio invertibile $\mathcal{L}$ su $T$ con $n + 1$ sezioni che lo generano, a meno che isomorfismo (@thm:lbd-maps). Le sezioni costituiscono un'applicazione suriettiva $q : \mathcal{O}_T^{n + 1} \to \mathcal{L}$. Quindi
$$ \mathbb{P}^n(T) = \{ \text{quotients } \mathcal{O}_T^{n + 1} \to \mathcal{L} \text{ con } \mathcal{L} \text{ invertible} \} , $$ {#eq:fop-projective-space}
dove due quozienti sono uguali se hanno lo stesso nucleo.

Su un campo $K$ il punto $(a_0 : \dots : a_n)$ dà il morfismo $q(v) = \sum_i a_iv_i$ in $K$. Ma noi pensiamo a questo punto come a una retta in $K^{n + 1}$, la retta per $(a_0, \dots, a_n)$. Le due prospettive sono duali. Il morfismo duale $\mathcal{L}^\vee \to \mathcal{O}_T^{n + 1}$ manda un generatore locale di $\mathcal{L}^\vee$ nel vettore delle sezioni $s_i$ nella base duale di $\mathcal{L}$. Quindi $\mathcal{L}^\vee$ è localmente la retta generata da un vettore unimodulare. Usiamo questa prospettiva, dato che così i punti sono sottospazi.

::: definition def:fop-grassmannian (Funzione di Grassmanniana)
Sia $0 \le r \le n$. Un sottomodulo $\mathcal{W} \subseteq \mathcal{O}_T^n$ è *localmente una somma diretta di rango* $r$ se $T$ ammette un ricoprimento aperto da insiemi $V$ tali che $\mathcal{W}|_V$ sia libero di rango $r$ e $\mathcal{O}_V^n = \mathcal{W}|_V \oplus \mathcal{W}'$ con un sottomodulo libero $\mathcal{W}'$. Sia $\operatorname{Gr}(r, n)(T)$ l'insieme di questi sottomoduli. Un morfismo $g : T' \to T$ manda $\mathcal{W}$ in $g^\ast\mathcal{W}$. Lo **schema di Grassmanniana** $\operatorname{Gr}(r, n)$ è lo schema che rappresenta questa funzione. Esiste per il @thm:fop-grassmannian.
:::

::: lean def:fop-grassmannian
:::

Il trasporto inverse è definito grazie alla somma diretta: $g^\ast\mathcal{O}_T^n = \mathcal{O}_{T'}^n$ è la somma diretta dei trasporti inverse, quindi $g^\ast\mathcal{W}$ è di nuovo un sottomodulo. Basta chiedere che $\mathcal{O}_T^n/\mathcal{W}$ sia localmente libero di rango $n - r$. Allora il morfismo quoziente si scinde localmente e $\mathcal{W}$ è localmente una somma diretta, quindi è anch'esso localmente libero (@prop:flt-projective). I punti a valori in un campo $K$ sono i sottospazi di dimensione $r$ in $K^n$, come in G7 (@def:grsm-variety).

::: pitfall pit:fop-submodule (Un sottomodulo libero non è necessariamente un punto)
Sia $W = 2\mathbb{Z} \subseteq \mathbb{Z}$. È libero di rango $1$, ma il morfismo $W/2W \to \mathbb{Z}/2$ è $0$. Quindi su $\mathbb{F}_2$ il sottomodulo scompare. Allo stesso modo $\mathbb{Z}(2, 4)$ non è un punto di $\operatorname{Gr}(1, 2)(\mathbb{Z})$, mentre $\mathbb{Z}(1, 2)$ lo è.
:::

Per la dualità di sopra, $\mathbb{P}^n = \operatorname{Gr}(1, n + 1)$ in questa convenzione. Molti testi, e Mathlib, prendono i quozienti localmente liberi di rango $r$ come punti della Grassmanniana. Il dizionario è $\mathcal{W} \mapsto \mathcal{O}_T^n/\mathcal{W}$, che cambia $r$ in $n - r$.

## Lo schema di tutti i piani

Per un insieme $I \subseteq \{ 1, \dots, n \}$ con $r$ elementi, sia $\pi_I : \mathcal{O}_T^n \to \mathcal{O}_T^I$ la proiezione sulle coordinate in $I$. Se $w_1, \dots, w_r$ è una base locale di $\mathcal{W}$, scritta come colonne di una matrice $n \times r$, allora $p_I(\mathcal{W})$ denota il determinante delle $r$ righe in $I$. Queste sono le *coordinate di Plücker*. Un'altra base le moltiplica tutte per la stessa unità.

::: theorem thm:fop-grassmannian (La Grassmanniana è uno schema) {lean="none: Mathlib has no Grassmannian as a scheme"}
Sia $0 \le r \le n$.

1. La funzione $\operatorname{Gr}(r, n)$ è rappresentata da uno schema su $\mathbb{Z}$. Ha un ricoprimento aperto da $\binom{n}{r}$ insiemi $U_I \cong \mathbb{A}^{r(n - r)}_{\mathbb{Z}}$, uno per ogni $I$.
2. Lo schema $\operatorname{Gr}(r, n)$ è liscio di dimensione relativa $r(n - r)$ e proprio su $\operatorname{Spec}\mathbb{Z}$.
3. La regola $\mathcal{W} \mapsto \Lambda^r\mathcal{W}$ è un'immersione chiusa $\operatorname{Gr}(r, n) \to \mathbb{P}^N_{\mathbb{Z}}$ con $N = \binom{n}{r} - 1$, il *morfismo di Plücker*.
:::

::: proof
1. *Fascio.* I sottomoduli $\mathcal{W}_i$ di $\mathcal{O}_{T_i}^n$ che coincidono sulle intersezioni sono le restrizioni di un unico sottomodulo di $\mathcal{O}_T^n$, ed essere localmente una somma diretta è una condizione locale.

   *Carte.* Sia $\operatorname{Gr}_I(T)$ l'insieme dei $\mathcal{W}$ tali che $\pi_I|_{\mathcal{W}} : \mathcal{W} \to \mathcal{O}_T^I$ sia un isomorfismo. In una base locale questo morfismo ha una matrice di determinante $p_I(\mathcal{W})$. Quindi è un isomorfismo esattamente sull'aperto $T_I$ su cui $p_I(\mathcal{W})$ è un'unità. Per $g : T' \to T$, la funzione $p_I(g^\ast\mathcal{W})$ è il trasporto inverse di $p_I(\mathcal{W})$, ed è un'unità esattamente quando $g(T') \subseteq T_I$. Quindi $\operatorname{Gr}_I$ è un sottofunzione aperto.

   Sia $\mathcal{W} \in \operatorname{Gr}_I(T)$ e sia $I'$ il complementare di $I$. L'inverso di $\pi_I|_{\mathcal{W}}$ manda $u \in \mathcal{O}_T^I$ in un vettore con coordinate $u$ in $I$ e $Xu$ in $I'$, per una matrice $X$ di dimensione $(n - r) \times r$ a valori in $\Gamma(T, \mathcal{O}_T)$. Quindi $\mathcal{W}$ è il grafico di $X$. Viceversa, il grafico di ciascuna di queste matrici è libero di rango $r$ e $\mathcal{O}_T^{I'}$ è un complementare. Perciò $\operatorname{Gr}_I(T) = \Gamma(T, \mathcal{O}_T)^{r(n - r)}$ e $\mathbb{A}^{r(n - r)}_{\mathbb{Z}}$ rappresenta $\operatorname{Gr}_I$.

   *Ricoprimento.* Un sottospazio di dimensione $r$ in $K^n$ ha una matrice di rango $r$, quindi qualche $p_I$ non è $0$. Per il @lem:fop-field-test i $\operatorname{Gr}_I$ ricoprono, e il @thm:fop-representable dà lo schema.
2. Le carte sono spazi affini, quindi lo schema è liscio di dimensione relativa $r(n - r)$ (@def:smo-smooth). Per la proprietà usiamo il @thm:vlc-proper. Ci sono un numero finito di carte di tipo finito e $U_I \cap U_J$ è l'insieme $D(p_J)$ nello schema affine $U_I$, quindi è quasicompatto. Perciò $\operatorname{Gr}(r, n)$ è di tipo finito e quasiseparato. Sia $R$ un [[valuation-ring|anello di valutazione]] con campo delle frazioni $K$ e valutazione $v$, e sia $W_K \subseteq K^n$ un sottospazio di dimensione $r$. Dobbiamo trovare un unico $W \in \operatorname{Gr}(r, n)(R)$ che genera $W_K$ su $K$.

   *Esistenza.* Sia $M$ una matrice $n \times r$ le cui colonne sono una base di $W_K$, con minori $p_J$. Scegli $I$ tale che $v(p_I)$ sia il minimo tra tutti i $v(p_J)$. Allora $p_I \ne 0$. Cambiamo la base e supponi che le righe in $I$ formino la matrice identità. Ciò sostituisce $p_J$ con $p_J/p_I \in R$. L'elemento di $M$ nella riga $l \notin I$ e nella colonna $j$ è $\pm p_J/p_I$, dove $J$ è $I$ con il suo $j$-esimo elemento sostituito da $l$. Quindi $M$ ha elementi in $R$ e le sue colonne generano il grafico di una matrice su $R$. Questo è $W$.

*Unicità.* Mostriamo che $W = W_K \cap R^n$. Il modulo $W$ è contenuto nel secondo membro. Se $x \in W_K \cap R^n$, allora $ax \in W$ per qualche $a \in R$ non nullo. Il modulo $R^n/W$ è isomorfo a un sottomodulo di $R^n$, quindi non ha torsione. Quindi $x \in W$.
3. Se $\mathcal{O}_V^n = \mathcal{W} \oplus \mathcal{W}'$, allora $\Lambda^r\mathcal{W}$ è una somma diretta di $\Lambda^r\mathcal{O}_V^n = \mathcal{O}_V^{N + 1}$. È libero di rango $1$, generato dal vettore delle $p_J(\mathcal{W})$. Questo è naturale in $T$, quindi otteniamo un morfismo in $\operatorname{Gr}(1, N + 1) = \mathbb{P}^N_{\mathbb{Z}}$. Essere un'immersione chiusa è una condizione locale su $\mathbb{P}^N_{\mathbb{Z}}$. La controimmagine dell'aperto standard $D_+(p_I)$ è $U_I$, che è affine. Quindi per il @thm:fpr-closed-affine basta che l'omomorfismo $\mathbb{Z}[p_J/p_I] \to \mathbb{Z}[x_{lj}]$ nell'anello della carta $U_I$ sia suriettivo. Ciascun elemento $x_{lj}$ è $\pm p_J/p_I$ per l'insieme $J$ della parte 2, quindi appartiene all'immagine.
:::

Quindi $\operatorname{Gr}(r, n)$ è proiettivo su $\mathbb{Z}$ (@def:prj-projective), e il @thm:prj-projective-proper è una seconda dimostrazione che è proprio. Un piano su $\mathbb{Q}$ ha una riduzione modulo ogni numero primo: scegli una base su $\mathbb{Z}_{(p)}$ come nella dimostrazione. Su un campo algebricamente chiuso i punti e il morfismo di immersione sono quelli di G7 (@thm:grsm-embedding), dove il primo indice è $0$.

::: example ex:fop-gr24 (Piani in uno spazio di dimensione 4)
Lo schema $\operatorname{Gr}(2, 4)$ ha sei carte di dimensione $4$ (@fig:fop-grassmannian). Nella carta $U_{12}$ un piano è generato dalle colonne di
$$ \begin{pmatrix} 1 & 0 \\ 0 & 1 \\ a & b \\ c & d \end{pmatrix} , \qquad p_{12} = 1, \quad p_{13} = b, \quad p_{14} = d, \quad p_{23} = -a, \quad p_{24} = -c, \quad p_{34} = ad - bc . $$ {#eq:fop-chart}
Quindi $U_{12} \cap U_{13}$ è l'insieme dove l'elemento $b$ è un'unità, e $U_{12} \cap U_{34}$ è l'insieme dove la matrice di $a, b, c, d$ è invertibile. Le coordinate soddisfano $p_{12}p_{34} - p_{13}p_{24} + p_{14}p_{23} = 0$.

Su $\mathbb{F}_2$ ogni carta ha $16$ punti. Un piano in $\mathbb{F}_2^4$ ha $6$ basi e ci sono $15 \cdot 14$ coppie di vettori indipendenti. Quindi ci sono $15 \cdot 14/6 = 35$ piani. Su $\mathbb{F}_3$ ce ne sono $80 \cdot 78/48 = 130$.
:::

::: figure fig:fop-grassmannian {fig=g13-fop-grassmannian width=0.95}
Le sei carte di $\operatorname{Gr}(2, 4)$. Su $\mathbb{F}_2$ ciascuna ha $16$ punti. Due carte i cui insiemi di indici condividono un numero hanno $8$ punti in comune. Due carte con insiemi di indici disgiunti hanno $6$ punti in comune, le matrici invertibili di dimensione $2$.
:::

## Fibrati proiettivi

Una famiglia di spazi vettoriali su $S$ è un fascio localmente libero $\mathcal{E}$. Possiamo formare lo spazio proiettivo di ogni fibra, tutte insieme.

::: definition def:fop-projective-bundle (Fibrato proiettivo) {lean="none: Mathlib has no projective bundles"}
Sia $\mathcal{E}$ un fascio localmente libero di rango finito su $S$. Il **fibrato proiettivo** $\mathbb{P}(\mathcal{E})$ è lo schema su $S$ che rappresenta la funzione
$$ (t : T \to S) \mapsto \{ \text{quozienti } t^\ast\mathcal{E} \to \mathcal{L} \text{ con } \mathcal{L} \text{ invertibile} \} . $$ {#eq:fop-projective-bundle}
:::

esiste. La funzione è un fascio di Zariski, dato che un quoziente è determinato dal suo nucleo. Se $\mathcal{E}$ è libero di rango $n + 1$ su un aperto $S_i$, allora su $S_i$ la funzione è @eq:fop-projective-space e $\mathbb{P}^n_{S_i}$ la rappresenta. Ora si applica il @cor:fop-local-base. L'identità di $\mathbb{P}(\mathcal{E})$ è un quoziente universale e il suo fibrato in rette è detto $\mathcal{O}(1)$. Gli Éléments costruiscono lo stesso schema come $\operatorname{Proj}$ relativo dell'algebra simmetrica di $\mathcal{E}$.

::: pitfall pit:fop-bundle (Rette o iperpiani)
Sia $s \in S$ un punto con $\kappa(s) = k$ e sia $E$ la fibra di $\mathcal{E}$ in $s$. I punti $k$ di $\mathbb{P}(\mathcal{E})$ su $s$ sono i quozienti $E \to k$ a meno di fattori. Questi sono gli iperpiani in $E$ e le rette nello spazio duale di $E$. Altri testi scrivono $\mathbb{P}(\mathcal{E})$ per la fibra delle rette in $\mathcal{E}$, che è il nostro $\mathbb{P}(\mathcal{E}^\vee)$. Per $\mathcal{E} = \mathcal{O}_S^{n + 1}$ la base standard nasconde la differenza.
:::

::: check chk:fop-grassmannian
1. Quante carte ha $\operatorname{Gr}(2, 5)$ e qual è la sua dimensione relativa? Quale altra Grassmanniana di sottospazi di $K^5$ ha gli stessi numeri?
2. $\mathbb{Z}(2, 3)$ è un punto di $\operatorname{Gr}(1, 2)(\mathbb{Z})$? $\mathbb{Z}(4, 6)$ lo è?
3. Sia $W_K \subseteq \mathbb{Q}^2$ generato da $(4, 6)$. Trova la retta in $\mathbb{F}_2^2$ a cui esso si riduce.
4. Dove la dimostrazione che $\operatorname{Gr}_I$ è aperto fallisce se $\mathcal{W}$ è solo un sottomodulo e non una somma diretta?
:::
