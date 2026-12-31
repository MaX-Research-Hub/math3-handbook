---
title: Numeri che non cambiano
source: content/G13-schemes/11-flat-morphisms/07-flm-hilbert.md
source_hash: "e1488afd"
translator: agent
reviewed_by: ""
---

## Il polinomio di Hilbert di una fibra

Sia $K$ un campo e $Z \subseteq \mathbb{P}^n_K$ un sottoschema chiuso, definito da un ideale omogeneo $I$. Per $m$ sufficientemente grande il numero $\dim_K(K[x_0, \dots, x_n]/I)_m$ è il valore di un polinomio $P_Z(m)$ (@thm:hsam-hilbert). Non dipende dalla scelta di $I$ (@thm:prj-saturation). Questo è il [[hilbert-polynomial|polinomio di Hilbert]] di $Z$. Il suo grado è la dimensione di $Z$, e il suo coefficiente iniziale dà il grado di $Z$ (@sec:bzt-degree).

Per una famiglia $Z \subseteq \mathbb{P}^n_S$ la fibra sopra $s$ è un sottoschema chiuso di $\mathbb{P}^n_{\kappa(s)}$, e le dimensioni si contano su $K = \kappa(s)$.

::: proposition prop:flm-limit-hilbert (Il limite ha lo stesso polinomio di Hilbert) {lean="none: the proof is long and is left to a later pass"}
Sia $A$ un anello di valutazione discreta con campo delle frazioni $K$, e siano $J$ e $J_o$ come nel @cor:flm-limit-ideal. Allora per ogni $m \ge 0$
$$ \dim_K\bigl(K[x_0, \dots, x_n]/JK[x_0, \dots, x_n]\bigr)_m = \dim_{\kappa(o)}\bigl(\kappa(o)[x_0, \dots, x_n]/J_o\bigr)_m . $$ {#eq:flm-limit-hilbert}
Quindi $Z^\ast$ e il suo limite piatto hanno lo stesso polinomio di Hilbert.
:::

::: proof
Se $\pi F \in J$, allora $F \in J$, per l'@eq:flm-saturation. Quindi $A[x_0, \dots, x_n]/J$ è privo di torsione, ed è piatto su $A$ (@prop:flt-pid). Ora applica la @prop:flt-hilbert.
:::

Per una curva qualsiasi $C$ usa questo con $A = \mathcal{O}_{C,o}$: una localizzazione non cambia né la fibra generica né il limite.

Per la cubica sghemba dell'@ex:flm-cubic i due membri valgono $3m + 1$. La cubica nodale piana ha polinomio di Hilbert $3m$ (@fig:flm-hilbert). Quindi il punto incorporato è necessario: aggiunge l'$1$ mancante.

::: figure fig:flm-hilbert {fig=g13-flm-hilbert width=0.95}
Il numero di monomi standard di grado $m$, calcolato da un programma. A sinistra: la cubica sghemba e il suo limite piatto hanno gli stessi valori $3m + 1$, e la cubica piana ne ha meno. A destra: due rette sghembe e il loro limite piatto hanno gli stessi valori per $m \ge 1$, e due rette incidenti in un piano ne hanno meno.
:::

L'enunciato generale non richiede una curva.

::: theorem thm:flm-hilbert (Polinomi di Hilbert in famiglie piatte) {lean="none: stated here, not proved"}
Sia $S$ uno schema connesso localmente noetheriano e $Z$ un sottoschema chiuso di $\mathbb{P}^n_S$ piatto su $S$. Allora i polinomi di Hilbert di tutte le fibre $Z_s \subseteq \mathbb{P}^n_{\kappa(s)}$ sono uguali.
:::

Per $S = \operatorname{Spec} A$ con $A$ dominio noetheriano questo è una metà del @thm:flt-hilbert-polynomial, che A7 enuncia senza dimostrazione [@hartshorne1977, Teorema III.9.9]. Lì vale anche il viceversa: se i polinomi di Hilbert sono uguali, allora la famiglia è piatta. Il caso generale si deduce dal caso di un dominio. Se $s'$ appartiene alla chiusura di $s$, allora restringi la famiglia a questa chiusura con la struttura ridotta, intorno a $s'$. Quindi il polinomio è costante su ogni componente irriducibile di $S$. Un aperto noetheriano ha un numero finito di componenti, quindi il polinomio è localmente costante su $S$.

Quindi la dimensione e il grado delle fibre sono costanti in una famiglia piatta proiettiva su una base connessa. Per le curve anche il termine costante di $P_Z$ è costante, e questo numero è legato al genere.

## Due rette sghembe che si incontrano

::: example ex:flm-lines (Due rette e un punto incorporato)
Nello spazio sia $L$ la retta $x = z = 0$, l'asse $y$. Sia $L_t$ la retta $y = z - t = 0$, parallela all'asse $x$ all'altezza $t$. Per $t \neq 0$ non si incontrano. Per $t = 0$ si incrociano nell'origine. Lavora in $\mathbb{P}^3$ su un campo $k$ con coordinate $w, x, y, z$, dove $L$ è $x = z = 0$ e $L_t$ è $y = z - tw = 0$. I prodotti delle equazioni sono
$$ xy, \quad x(z - tw), \quad yz, \quad z(z - tw) . $$ {#eq:flm-lines}
Sia $J$ l'ideale di queste forme in $k[t][w, x, y, z]$. Come nell'@ex:flm-cubic le regole per $xy$, $xz$, $yz$ e $z^2$ mostrano che il quoziente $T$ è generato su $k[t]$ in grado $m \ge 1$ da
$$ w^{m - j}x^j \ (0 \le j \le m), \quad w^{m - j}y^j \ (1 \le j \le m), \quad w^{m - 1}z . $$
Questi sono $2m + 2$ monomi. Supponi che $F = \sum a_jw^{m - j}x^j + \sum b_jw^{m - j}y^j + cw^{m - 1}z$ con $a_j, b_j, c \in k[t]$ sia $0$ su tutte e due le rette. Su $L$ ottieni $a_0w^m + \sum b_jw^{m - j}y^j = 0$, quindi $a_0 = 0$ e tutti i $b_j = 0$. Su $L_t$ ottieni $a_0 + ct = 0$ e $a_j = 0$ per $j \ge 1$. Quindi $F = 0$. Quindi $T$ è libero su $k[t]$, e $J$ è l'ideale di tutte le forme che si annullano su tutte e due le rette. Il limite piatto è definito da
$$ J_0 = (xy,\ xz,\ yz,\ z^2) . $$ {#eq:flm-lines-limit}
I due polinomi di Hilbert sono $2m + 2$, il doppio del polinomio $m + 1$ di una retta.
:::

Il limite è formato dalle due rette incidenti nel piano $z = 0$ e da un punto incorporato nell'origine (@fig:flm-lines). La curva piana $xy = 0$ ha polinomio $2m + 1$. Un vettore tangente del limite nell'origine è un morfismo da $\operatorname{Spec} k[\varepsilon]$, dato da $x = \alpha\varepsilon$, $y = \beta\varepsilon$, $z = \gamma\varepsilon$ con $\alpha, \beta, \gamma \in k$ (@def:aff-thickening). Le equazioni non hanno parte lineare, quindi tutti e tre i numeri sono liberi. Anche la direzione di $z$ è tangente, lungo la quale le rette si sono avvicinate.

::: figure fig:flm-lines {fig=g13-flm-lines width=0.95}
A sinistra: la retta $L$ e la retta $L_t$ all'altezza $t$. A destra: il limite piatto per $t \to 0$. Le rette si incrociano, e la freccia nel punto d'intersezione è una direzione tangente che punta fuori dal loro piano.
:::

## Lo scoppiamento di nuovo

Lo scoppiamento di $\mathbb{A}^2_k$ nell'origine è il sottoschema chiuso $xv = yu$ di $\mathbb{A}^2_k \times \mathbb{P}^1_k$, dove $u, v$ sono le coordinate su $\mathbb{P}^1$. Quindi è una famiglia proiettiva sullo schema connesso $\mathbb{A}^2_k$. Sopra un punto $(a, b) \neq (0, 0)$ la fibra è data da una forma lineare $av - bu \ne 0$, e il suo polinomio di Hilbert è $1$. Sopra l'origine la fibra è $\mathbb{P}^1$ con polinomio $m + 1$. Quindi la famiglia non è piatta.

::: check chk:flm-hilbert
1. Una famiglia piatta su $\mathbb{A}^1_k$ ha come membro generico una conica liscia in $\mathbb{P}^3$. La fibra sopra $0$ può essere l'unione di due rette sghembe? Può essere la retta doppia $z = x^2 = 0$?
2. Qual è il polinomio di Hilbert di $r$ punti distinti di $\mathbb{P}^n(k)$? Che cosa dice il @thm:flm-hilbert per una famiglia piatta di punti?
3. Sia $Z^\ast$ formato dai tre punti $(1 : 0 : 0)$, $(0 : 1 : 0)$ e $(1 : 1 : t)$ di $\mathbb{P}^2$ con $t \neq 0$. Quante forme lineari indipendenti si annullano sui tre punti per $t \neq 0$, e quante sul limite piatto? Questo contraddice l'@eq:flm-limit-hilbert?
4. $\{(x : y), t : tx = 0\} \subseteq \mathbb{P}^1_k \times \mathbb{A}^1_k$ è piatto sulla retta dei parametri $t$? Trova i polinomi di Hilbert delle fibre.
:::
