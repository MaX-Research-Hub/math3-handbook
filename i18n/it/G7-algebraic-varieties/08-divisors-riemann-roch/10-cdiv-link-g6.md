---
title: "Collegamento: superfici di Riemann compatte"
source: content/G7-algebraic-varieties/08-divisors-riemann-roch/10-cdiv-link-g6.md
source_hash: "01dd399f"
translator: agent
reviewed_by: ""
---

Questa sezione è per chi ha studiato G6. I capitoli successivi non ne hanno bisogno.

## Curve sui numeri complessi {#sec:cdiv-g6-link link=G6}

Sia $k = \mathbb{C}$. G6 contiene lo stesso teorema con le stesse lettere (G6, @thm:rroc-riemann-roch). Lì $X$ è una superficie di Riemann compatta, le funzioni sono meromorfe e $g$ è il numero di manici. Qui $C$ è un insieme di zeri di polinomi, le funzioni sono razionali e $g$ è un difetto nel teorema di Riemann. Prima di tutto vediamo che gli oggetti coincidono.

Sia $C \subseteq \mathbb{P}^n$ una curva proiettiva liscia su $\mathbb{C}$. Intorno a ogni punto un uniformizzante è una coordinata complessa, per il teorema delle funzioni implicite. Quindi $C$ è una superficie di Riemann compatta, se è connessa. Per la connessione usiamo il campo. Per G6, @thm:acrv-equivalence esiste una superficie di Riemann compatta $X$ tale che il suo campo $\mathcal{M}(X)$ è isomorfo a $\mathbb{C}(C)$ su $\mathbb{C}$. Per G6, @thm:acrv-algebraic possiamo prendere $X$ come una curva algebrica liscia in qualche $\mathbb{P}^m$. È connessa e, per G6, @cor:acrv-rational-functions le sue funzioni meromorfe sono quelle razionali. È irriducibile, poiché queste funzioni formano un campo. Quindi $X$ è una curva proiettiva liscia nel nostro senso con il campo delle funzioni di $C$, e $C \cong X$ per il @cor:cdiv-fields. Un isomorfismo è anche un omeomorfismo nella topologia usuale. Quindi $C$ è connessa.

::: proposition prop:cdiv-link (Gli stessi divisori e lo stesso genere) {lean="none: Mathlib has no compact Riemann surface of a complex smooth projective curve and no comparison of the two theories"}
Sia $C$ una curva proiettiva liscia su $\mathbb{C}$, considerata come superficie di Riemann compatta. Le sue funzioni meromorfe sono le sue funzioni razionali. Gli ordini, i divisori, gli spazi $L(D)$ e la classe canonica sono gli stessi in tutte e due le teorie, e il genere è il numero di manici.
:::

::: proof
La prima frase è G6, @cor:acrv-rational-functions. Un uniformizzante è una coordinata locale, quindi i due ordini di una funzione coincidono. Quindi coincidono anche i divisori e gli $L(D)$. Per $n$ grande tutte e due le teorie danno $l(np) = n + 1 - g$, ognuna con il proprio $g$. Quindi i due numeri sono uguali. Un differenziale razionale $f \, dx$ è un differenziale meromorfo con gli stessi ordini e, per la @prop:cdiv-canonical, le classi canoniche coincidono.
:::

Così ogni superficie di Riemann compatta è una curva proiettiva liscia su $\mathbb{C}$, e viceversa. La curva $y^2 = x^5 - 1$ è una superficie con due manici. Il numero $2$ di ordini di poli mancanti in $O$ è il numero di manici.

## Due dimostrazioni di un teorema

Tutte e due le dimostrazioni hanno lo stesso scheletro. Le confrontiamo passo per passo.

| Passo | Questo capitolo | G6 |
| --- | --- | --- |
| Spazio delle ostruzioni | $\mathcal{R}/(\mathcal{R}(D) + k(C))$ | $H^1(D)$ (G6, @def:rroc-h1) |
| Perché è finito | campi: $k(C)$ è finito su $k(x)$ | analisi: forme armoniche |
| La sua dimensione per $D = 0$ | $g$, per la definizione di $g$ | $g$, il numero di differenziali olomorfi indipendenti |
| Il suo spazio duale | $L(K - D)$, con gli ordini di crescita | $\Omega(D)$, con l'accoppiamento dei residui |
| Somma dei residui | la traccia verso la retta | il teorema di Stokes |

*Lo spazio.* In G6 l'elemento $r_p$ è un germe in $p$ di una funzione meromorfa. Lì $H^1(D)$ è il quoziente dello spazio di queste famiglie rispetto a quelle con $\operatorname{ord}_p r_p \ge -n_p(D)$ per ogni $p$ e rispetto alle funzioni meromorfe. Questo spazio di famiglie è più grande del nostro $\mathcal{R}$, ma il quoziente è lo stesso. Infatti sia $t \in k(C)$ un uniformizzante in $p$. Un germe in $p$ è la somma di un numero finito di termini $ct^j$ con $j < -n_p(D)$ e un germe di ordine almeno $-n_p(D)$. Quasi tutti gli $r_p$ non hanno bisogno di questi termini. Quindi ogni famiglia di germi differisce da una ripartizione per una famiglia del secondo tipo. Se due ripartizioni hanno la stessa classe in G6, allora hanno la stessa classe anche qui, perché ogni funzione meromorfa sta in $k(C)$ (@prop:cdiv-link). Quindi i due quozienti coincidono. La formula di dimensione @eq:cdiv-index è la prima forma del teorema lì (G6, @thm:rroc-first-form).

*La finitezza.* In G6 la finitezza viene dalla decomposizione di Hodge: una funzione con parti polari date si ottiene come soluzione di un'equazione di Laplace (G6, @prop:rroc-h1-zero). Qui viene da una base di $k(C)$ su $k(x)$. La dimostrazione algebrica funziona su ogni campo algebricamente chiuso. La dimostrazione analitica dà di più su $\mathbb{C}$: funziona per una superficie che non si sa ancora se sta in uno spazio proiettivo, e costruisce le funzioni che ce la mettono.

*Il residuo.* In G6 il residuo è un intero su un piccolo cerchio, e la somma dei residui è $0$ per il teorema di Stokes (G6, @thm:sdf-residue-theorem). Qui è un coefficiente, e la somma è $0$ per un calcolo con le tracce. In tutte e due le dimostrazioni la dualità richiede un ragionamento sulle dimensioni: due forme lineari sullo spazio delle ostruzioni differiscono per un fattore che è una funzione (G6, @lem:rroc-functionals, e @prop:cdiv-dual). Quindi le due dimostrazioni si incontrano nell'accoppiamento $(r, \omega) \mapsto \sum_p\operatorname{Res}_p(r_p\omega)$, che è l'accoppiamento dei residui di G6, @def:rroc-residue-pairing.

*Che cosa si perde e che cosa si guadagna.* Su un campo di caratteristica $p$ non ci sono manici, né cerchi, né forme armoniche. I divisori, il genere e il teorema di Riemann-Roch restano. Ma su $\mathbb{C}$ la topologia mostra fatti che questo capitolo non può vedere, per esempio che il gruppo $\operatorname{Cl}^0(C)$ è un toro complesso di dimensione $g$. G6 lo dimostra (G6, @thm:ajac-abel e @thm:ajac-inversion).

Nel linguaggio dei fasci, tutti e due gli spazi delle ostruzioni sono il primo gruppo di coomologia del fascio $\mathcal{O}(D)$ di un divisore. Il nostro quoziente lo calcola con la topologia di questo volume, e il quoziente in G6 con la topologia usuale di $\mathbb{C}$. Su una curva i due risultati sono uguali, come mostra la @prop:cdiv-link per un confronto di dimensioni.

::: check chk:cdiv-link-g6
1. Quanti manici ha la superficie della quartica di Fermat, e quanti differenziali olomorfi indipendenti?
2. In quale passo della dimostrazione di questo capitolo si usa che $k$ è algebricamente chiuso? In quale passo di G6 si usa che il campo è $\mathbb{C}$?
:::
