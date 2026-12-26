---
title: I sistemi di radici dei diagrammi
source: content/A9-lie-algebras/09-dynkin-classification/06-dynk-construction.md
source_hash: "97349c3f"
translator: agent
reviewed_by: ""
---

Alla prima domanda della Sezione 9.1 abbiamo risposto. Ora mostriamo che ciascuno dei nove tipi si realizza. Le serie classiche e $G_2$ sono già fatte. Restano quattro sistemi di radici, e tutti e quattro provengono da vettori con coordinate intere o semi-intere.

## Un criterio per una base

Per trovare le radici semplici tra molti vettori usiamo una funzione lineare.

::: lemma lem:dynk-base-test (Un criterio per una base) {lean="none: needs Weyl chambers and the generation by simple reflections, which Mathlib does not have"}
Sia $\Phi$ un sistema di radici di rango $n$ in $E$, e sia $\gamma \in E$ un vettore tale che $(\gamma, \beta)$ sia un intero e non $0$ per ogni $\beta \in \Phi$. Se $\alpha_1, \dots, \alpha_n$ sono $n$ radici diverse con $(\gamma, \alpha_i) = 1$, allora formano una base di $\Phi$. L'altezza di una radice $\beta$ rispetto a questa base è $(\gamma, \beta)$.
:::

::: proof
Il vettore $\gamma$ è regolare. Una radice positiva $\beta \in \Phi^+(\gamma)$ ha $(\gamma, \beta) \geq 1$, quindi una somma di due radici positive ha valore almeno $2$. Dunque $\alpha_i$ non è una somma di questo tipo, e $\alpha_i \in \Delta(\gamma)$. Per il @thm:rsys-base-exists, $\Delta(\gamma)$ è una base, quindi ha $n$ elementi ed è $\{\alpha_1, \dots, \alpha_n\}$. Se $\beta = \sum k_i\alpha_i$, allora $(\gamma, \beta) = \sum k_i$.
:::

## $F_4$ ed $E_8$

::: proposition prop:dynk-exceptional-roots (I sistemi di radici $F_4$, $E_8$, $E_7$ ed $E_6$) {lean="none: Mathlib does not construct the root systems F4, E6, E7 and E8 from lattices"}
Negli elenchi seguenti sono ammesse tutte le scelte dei segni, salvo dove è data una condizione.

1. I $24$ vettori $\pm\varepsilon_i \pm \varepsilon_j$ con $i < j$ e i $24$ vettori $\pm\varepsilon_i$ e $\tfrac12(\pm\varepsilon_1 \pm \varepsilon_2 \pm \varepsilon_3 \pm \varepsilon_4)$ formano un sistema di radici in $\mathbb{R}^4$. Ha la base
$$ \varepsilon_2 - \varepsilon_3, \quad \varepsilon_3 - \varepsilon_4, \quad \varepsilon_4, \quad \tfrac12(\varepsilon_1 - \varepsilon_2 - \varepsilon_3 - \varepsilon_4) $$
con il diagramma $F_4$.
2. I $112$ vettori $\pm\varepsilon_i \pm \varepsilon_j$ con $i < j$ e i $128$ vettori $\tfrac12\sum_{i=1}^8 \pm\varepsilon_i$ con un numero pari di segni meno formano un sistema di radici in $\mathbb{R}^8$. Ha la base
$$ \alpha_1 = \tfrac12(\varepsilon_1 + \varepsilon_8) - \tfrac12(\varepsilon_2 + \dots + \varepsilon_7), \quad \alpha_2 = \varepsilon_1 + \varepsilon_2, \quad \alpha_i = \varepsilon_{i-1} - \varepsilon_{i-2} \ (3 \leq i \leq 8) $$ {#eq:dynk-e8-base}
con il diagramma $E_8$.
3. Le radici di $E_8$ ortogonali alla radice $\delta = \varepsilon_7 + \varepsilon_8$ formano un sistema di radici di rango $7$ con $126$ radici e la base $\alpha_1, \dots, \alpha_7$. Il suo diagramma è $E_7$.
4. Le radici di $E_8$ ortogonali a $\delta$ e a $\delta' = \varepsilon_6 - \varepsilon_7$ formano un sistema di radici di rango $6$ con $72$ radici e la base $\alpha_1, \dots, \alpha_6$. Il suo diagramma è $E_6$. Le radici $\delta$ e $\delta'$ generano un sistema di radici $A_2$.
:::

::: proof
*Gli assiomi per $E_8$.* Sia $M$ l'insieme dei vettori in $\mathbb{R}^8$ le cui coordinate sono tutte intere o tutte in $\tfrac12 + \mathbb{Z}$, e che hanno somma pari. Le somme e le differenze di questi vettori appartengono di nuovo a $M$. Affermiamo che $(x, y) \in \mathbb{Z}$ per ogni $x, y \in M$. Ciò è evidente se entrambi hanno coordinate intere. Scriviamo un vettore con coordinate semi-interi come $h + a$, con $h = \tfrac12(1, \dots, 1)$ e interi $a_i$. La sua somma è $4 + \sum a_i$, quindi $\sum a_i$ è pari. Per un vettore intero $y \in M$ si ottiene $(h + a, y) = \tfrac12\sum y_i + (a, y) \in \mathbb{Z}$. Per due vettori semi-interi $(h + a, h + b) = 2 + \tfrac12\sum a_i + \tfrac12\sum b_i + (a, b) \in \mathbb{Z}$.

Sia $\Phi = \{v \in M : (v, v) = 2\}$. Un vettore di $\Phi$ con coordinate intere ha due coordinate $\pm1$, e ce ne sono $\binom82 \cdot 4 = 112$. In un vettore con coordinate semi-intere ogni quadrato è almeno $\tfrac14$, e $8 \cdot \tfrac14 = 2$. Quindi tutte le coordinate sono $\pm\tfrac12$. Con $m$ segni meno la somma è $4 - m$, quindi $m$ è pari, e ci sono $2^7 = 128$ vettori di questo tipo. Dunque $\Phi$ è l'insieme del punto 2. È finito, genera $\mathbb{R}^8$ e non contiene $0$. Se $v$ e $cv$ sono in $\Phi$, allora $c^2 = 1$, e (R2) vale. Per $\alpha, \beta \in \Phi$ abbiamo $\langle\beta, \alpha\rangle = (\beta, \alpha) \in \mathbb{Z}$. Quindi $s_\alpha(\beta) = \beta - \langle\beta, \alpha\rangle\alpha$ sta in $M$, e ha la stessa lunghezza di $\beta$. Dunque sta in $\Phi$.

*La base di $E_8$.* Sia $\gamma = (0, 1, 2, 3, 4, 5, 6, 23)$. Per $i < j$ i numeri $(\gamma, \pm\varepsilon_i \pm \varepsilon_j)$ sono interi e non $0$, poiché le coordinate di $\gamma$ sono diverse e $\geq 0$. Le coordinate di $\gamma$ hanno somma $44$. Quindi una loro somma con segni è pari, e non è $0$ perché $23 > 0 + 1 + \dots + 6 = 21$. Dunque $(\gamma, \beta)$ è un intero non nullo per tutte le radici. Abbiamo $(\gamma, \alpha_1) = \tfrac12(0 + 23 - 21) = 1$ e $(\gamma, \alpha_2) = 0 + 1 = 1$, e gli altri $\alpha_i$ sono differenze di vicini in $0, 1, \dots, 6$. Per il @lem:dynk-base-test abbiamo una base.

Tutte le radici hanno lunghezza $\sqrt2$, quindi $c_{ij} = (\alpha_i, \alpha_j)$. Le radici $\alpha_3, \dots, \alpha_8$ formano una catena. La radice $\alpha_2$ ha prodotto $1 - 1 = 0$ con $\alpha_3 = \varepsilon_2 - \varepsilon_1$, prodotto $-1$ con $\alpha_4 = \varepsilon_3 - \varepsilon_2$ e $0$ con le successive. La radice $\alpha_1$ ha prodotto $\tfrac12 - \tfrac12 = 0$ con $\alpha_2$, prodotto $-\tfrac12 - \tfrac12 = -1$ con $\alpha_3$ e $0$ con le successive. Quindi il diagramma è la catena $1, 3, 4, 5, 6, 7, 8$ con il vertice $2$ unito a $4$. Questo è $E_8$.

*$F_4$.* Sia $M'$ l'insieme dei vettori in $\mathbb{R}^4$ le cui coordinate sono tutte intere o tutte in $\tfrac12 + \mathbb{Z}$. È chiuso rispetto a somme e differenze. Sia $\Phi$ l'insieme dei $v \in M'$ con $(v, v) \in \{1, 2\}$. I vettori interi in $\Phi$ sono $\pm\varepsilon_i$ e $\pm\varepsilon_i \pm \varepsilon_j$. Per coordinate semi-intere $(v, v)$ è $\tfrac14$ volte una somma di quattro quadrati dispari. Ogni quadrato dispari è $1$, oppure $9$ o più. Quindi la somma è $4$, o almeno $12$, e $(v, v) \in \{1, 2\}$ lascia i $16$ vettori con coordinate $\pm\tfrac12$. Dunque $\Phi$ è l'insieme del punto 1.

Esso soddisfa (R1). Se $v$ e $cv$ sono in $\Phi$, allora $c^2 \in \{\tfrac12, 1, 2\}$, e $c$ è razionale perché le coordinate sono razionali. Quindi $c = \pm1$. Per (R4) siano $\alpha, \beta \in \Phi$. Se $(\alpha, \alpha) = 1$, allora $\langle\beta, \alpha\rangle = 2(\beta, \alpha)$. Questo è un intero, poiché $2(x, y) \in \mathbb{Z}$ per tutti $x, y \in M'$: per due vettori semi-interi $(x, y)$ è una somma di quattro numeri in $\tfrac14 + \tfrac12\mathbb{Z}$. Se $(\alpha, \alpha) = 2$, allora $\alpha = \pm\varepsilon_i \pm \varepsilon_j$ e $\langle\beta, \alpha\rangle = (\beta, \alpha) = \pm\beta_i \pm \beta_j \in \mathbb{Z}$. Quindi $s_\alpha(\beta) \in M'$ con la lunghezza di $\beta$, e (R3) vale.

Per la base prendiamo $\gamma = (8, 3, 2, 1)$. I suoi prodotti con i vettori interi di $\Phi$ sono $\pm8, \pm3, \pm2, \pm1$ e somme e differenze di due di questi, quindi non sono $0$. La somma delle coordinate è $14$. Quindi $\tfrac12(\pm8 \pm 3 \pm 2 \pm 1)$ è un intero, e non è $0$ perché $8 > 6$. I quattro vettori hanno valori $3 - 2$, $2 - 1$, $1$ e $\tfrac12(8 - 6)$, tutti uguali a $1$. Per il @lem:dynk-base-test formano una base. I prodotti scalari dei vicini sono $-1$, $-1$ e $-\tfrac12$, gli altri prodotti sono $0$, e i quadrati delle lunghezze sono $2, 2, 1, 1$. Quindi $c_{12} = c_{21} = -1$, $c_{23} = -2$, $c_{32} = -1$ e $c_{34} = c_{43} = -1$. Questa è la matrice dell'@ex:dynk-read-f4.

*$E_7$ ed $E_6$.* Sia $W$ un sottospazio di $\mathbb{R}^8$. Le radici di $E_8$ in $W$ formano un sistema di radici nel sottospazio che generano: (R2) e (R4) sono ereditate, e $s_\alpha(\beta) \in W$ per $\alpha, \beta \in W$. Nel punto 3, $W$ è il complemento ortogonale di $\delta$. Verifichiamo che $(\delta, \alpha_1) = -\tfrac12 + \tfrac12 = 0$, che $\delta$ è ortogonale ad $\alpha_2, \dots, \alpha_7$, e che $(\delta, \alpha_8) = 1$. Quindi per una radice $\beta = \sum k_i\alpha_i$ abbiamo $(\delta, \beta) = k_8$. Dunque $\beta \in W$ esattamente quando $k_8 = 0$, e $\alpha_1, \dots, \alpha_7$ soddisfano (B1) e (B2) in $W$. Il loro diagramma è $E_8$ senza il vertice $8$, cioè $E_7$. Nel punto 4 abbiamo inoltre $(\delta', \alpha_i) = 0$ per $i \leq 6$ e $(\delta', \alpha_7) = 1$. Quindi le radici ortogonali a entrambe hanno $k_7 = k_8 = 0$, e $\alpha_1, \dots, \alpha_6$ è una base con diagramma $E_6$. Poiché $(\delta, \delta') = -1$, le radici $\pm\delta$, $\pm\delta'$, $\pm(\delta + \delta')$ formano un sistema di radici $A_2$.

*I numeri.* Una radice è ortogonale a $\delta$ se le sue ultime coordinate soddisfano $x_7 = -x_8$. Sono $4 \cdot \binom62 = 60$ radici $\pm\varepsilon_i \pm \varepsilon_j$ con $i < j \leq 6$, le due radici $\pm(\varepsilon_7 - \varepsilon_8)$, e $2 \cdot 2^5 = 64$ radici con coordinate semi-intere. La somma è $126$. Se la radice è inoltre ortogonale a $\delta'$, allora $x_6 = x_7 = -x_8$. I vettori interi con questa proprietà hanno $x_6 = x_7 = x_8 = 0$, e ce ne sono $4 \cdot \binom52 = 40$. Per gli altri ci sono $2$ scelte per $x_6$ e $2^4$ scelte per i primi cinque segni, quindi $32$ radici. La somma è $72$.
:::

La dimostrazione per $E_8$ segue quella per $D_n$ nel Capitolo 7. Prendiamo tutti i vettori di lunghezza $\sqrt2$ in un insieme chiuso rispetto alle somme. In $\mathbb{R}^8$ l'insieme può contenere anche vettori semi-interi, e tutti i prodotti restano interi. La @fig:dynk-f4 e la @fig:dynk-e8-petrie mostrano $F_4$ ed $E_8$ in un piano.

::: figure fig:dynk-f4 {fig=a9-dynk-f4 width=0.62}
Le $48$ radici di $F_4$ in un piano che un prodotto delle quattro riflessioni semplici ruota di $30^\circ$. Le $24$ radici lunghe sono disegnate in nero e le $24$ radici corte in colore. Ciascun tipo forma due anelli di $12$ punti.
:::

::: figure fig:dynk-e8-petrie {fig=a9-dynk-e8-petrie width=0.8}
Le $240$ radici di $E_8$ nel piano che un prodotto delle otto riflessioni semplici ruota di $12^\circ$. Giacciono su otto circonferenze con $30$ radici ciascuna. Una retta unisce due radici della circonferenza esterna, oppure una radice della circonferenza esterna e una della circonferenza successiva, se il loro angolo è $60^\circ$.
:::

Il numero $30$ nella @fig:dynk-e8-petrie è l'ordine di un prodotto delle otto riflessioni semplici di $E_8$. Il Capitolo 8 lo chiama numero di Coxeter e lo elenca per ogni tipo (@prop:wgrp-coxeter-table). Per la figura il programma calcola le potenze del prodotto, e la prima che è l'identità è la trentesima.

## Tutti e nove i tipi

::: theorem thm:dynk-root-systems (Sistemi di radici irriducibili e diagrammi) {lean="none: needs the classification of Dynkin diagrams, which Mathlib does not have"}
1. Per ciascuno dei nove tipi del @thm:dynk-diagrams esiste un sistema di radici irriducibile con una base che ha questo diagramma.
2. Sistemi di radici di tipi diversi non sono isomorfi. Tutte le basi di un sistema di radici irriducibile hanno lo stesso diagramma di Dynkin.

Quindi il diagramma di Dynkin stabilisce una biiezione tra i sistemi di radici irriducibili a meno di isomorfismo e i nove tipi.
:::

::: proof
1. Per $A_n$, $B_n$, $C_n$ e $D_n$ si veda la @prop:rsys-classical e l'@ex:dynk-classical-matrices. Per $G_2$ si veda l'@ex:rsys-g2-coordinates; le sue due radici formano una base, come mostra la Sezione 7.7. Gli altri quattro sono nella @prop:dynk-exceptional-roots. I diagrammi sono connessi, quindi i sistemi di radici sono irriducibili per la @prop:dynk-connected.

2. Sistemi di radici isomorfi hanno lo stesso rango e lo stesso numero di radici. Confrontiamo quindi i numeri nella tabella della Sezione 9.1 a pari rango $n$. Abbiamo $n(n + 1) = 2n^2$ solo per $n = 1$, e $n(n + 1) = 2n(n - 1)$ solo per $n = 3$, dove $D_n$ non è nell'elenco. I tipi eccezionali hanno rango $2$, $4$, $6$, $7$ e $8$. Lì i numeri classici sono $6, 8$ in rango $2$ e $20, 32, 24$ in rango $4$. Nei ranghi $6$, $7$ e $8$ sono $42, 72, 60$, poi $56, 98, 84$, e poi $72, 128, 112$. Quindi solo $B_n$ e $C_n$ hanno lo stesso numero in ogni rango $n \geq 3$, e in rango $6$ anche $E_6$ con $72$.

Un isomorfismo conserva gli accoppiamenti. Quindi conserva anche il numero $s$ delle radici $\alpha$ per cui esiste una radice $\beta \neq \pm\alpha$ con $|\langle\beta, \alpha\rangle| \geq 2$. Per la @prop:rsys-pairs una radice $\alpha$ di questo tipo è più corta di $\beta$. In $B_n$ sono le radici $\pm\varepsilon_i$, quindi $s = 2n$. In $C_n$ sono le radici $\pm\varepsilon_i \pm \varepsilon_j$, quindi $s = 2n(n - 1)$. In $E_6$ tutte le radici hanno la stessa lunghezza, quindi $s = 0$. Per $n \geq 3$ questi numeri sono diversi.

Ora sia $\Phi$ irriducibile con due basi. Per il @thm:dynk-diagrams entrambi i diagrammi sono nell'elenco. Per il @thm:dynk-cartan-determines, $\Phi$ è isomorfo al sistema di radici di ciascuno dei due tipi del punto 1. Quindi i due tipi sono uguali. Per l'ultima frase, il @thm:dynk-cartan-determines mostra che sistemi di radici con lo stesso diagramma sono isomorfi, e il punto 1 mostra che ogni tipo si realizza.
:::

Quindi il tipo di un sistema di radici irriducibile è ben definito. Per uno riducibile il tipo è l'elenco dei tipi delle sue parti, come in $A_1 \times A_1$.

## La radice massima

Nel diagramma di Hasse di $G_2$ nel Capitolo 7 c'è una radice in cima. Questo vale per ogni sistema di radici irriducibile.

::: definition def:dynk-highest-root (Radice massima)
Sia $\Phi$ irriducibile con una base $\Delta$. La **radice massima** di $\Phi$ rispetto a $\Delta$ è la radice positiva $\theta$ di altezza massima.
:::

::: lean def:dynk-highest-root
:::

::: proposition prop:dynk-highest (La radice massima è unica) {lean="none: the uniqueness of the highest root needs a long argument on irreducible root systems; Mathlib does not have it"}
Sia $\Phi$ irriducibile con una base $\alpha_1, \dots, \alpha_n$. Esiste esattamente una radice positiva $\theta$ tale che nessun $\theta + \alpha_i$ sia una radice. Tutti i coefficienti di $\theta$ sono positivi. Per ogni radice $\beta$ la differenza $\theta - \beta$ è una combinazione delle radici semplici con coefficienti interi $\geq 0$.
:::

::: proof
Sia $\theta = \sum k_i\alpha_i$ una radice positiva tale che nessun $\theta + \alpha_i$ sia una radice. Una radice di altezza massima ha questa proprietà. Per il @cor:rsys-difference, $(\theta, \alpha_i) \geq 0$ per tutti $i$, quindi $(\theta, \beta) \geq 0$ per ogni radice positiva $\beta$.

*I coefficienti sono positivi.* Sia $I$ l'insieme degli $i$ con $k_i > 0$, e sia $j \notin I$. Allora $(\theta, \alpha_j) = \sum_{i \in I} k_i(\alpha_i, \alpha_j)$ è una somma di numeri $\leq 0$, ed è $\geq 0$. Quindi ogni termine è $0$, e $\alpha_j$ è ortogonale a tutte le $\alpha_i$ con $i \in I$. Per la @prop:rsys-irreducible-base non esiste nessun $j$ di questo tipo.

*Nessun $\theta + \delta$ con $\delta$ radice positiva è una radice.* Supponiamo che esista un $\delta$ di questo tipo, e prendiamone uno di altezza minima. Non è semplice. Per la @prop:rsys-add-simple, $\delta = \delta_1 + \alpha_i$ con $\delta_1$ radice positiva. Sia $\sigma = \theta + \delta$. Allora $(\sigma, \delta) = (\theta, \delta) + (\delta, \delta) > 0$, quindi $(\sigma, \delta_1) > 0$ oppure $(\sigma, \alpha_i) > 0$. Nel primo caso $\sigma - \delta_1 = \theta + \alpha_i$ è una radice per il @cor:rsys-difference, il che è falso. Nel secondo caso $\sigma - \alpha_i = \theta + \delta_1$ è una radice, ma $\delta_1$ ha altezza minore di $\delta$. Entrambi i casi sono impossibili.

*Ce n'è solo una.* Sia $\theta' = \sum k'_i\alpha_i$ un'altra radice con questa proprietà. Allora $(\theta, \theta') = \sum k'_i(\theta, \alpha_i)$, dove tutti i $k'_i > 0$ e tutti i termini sono $\geq 0$. Non sono tutti $0$, poiché $\theta \neq 0$. Quindi $(\theta, \theta') > 0$, e $\theta - \theta'$ è una radice. Se è positiva, allora $\theta' + (\theta - \theta')$ è una radice, in contraddizione con il passo precedente per $\theta'$. Se è negativa, scambiamo $\theta$ e $\theta'$.

*La differenza.* Sia $\beta$ una radice positiva. Aggiungiamo radici semplici a $\beta$ finché il risultato resta una radice. Questo processo termina, perché le radici sono in numero finito, e termina in $\theta$. Quindi $\theta - \beta$ è una somma di radici semplici. Per una radice negativa $\beta$ aggiungiamo $-\beta$ a $\theta$.
:::

L'ultimo passo è anche un algoritmo. Qualunque scelta si faccia, non si sbaglia.

::: algorithm alg:dynk-highest-root (Radice massima)
Ingressi: la matrice di Cartan di un sistema di radici irriducibile. Uscita: i coefficienti della radice massima.

1. Trova tutte le radici positive come nella dimostrazione del @thm:dynk-cartan-determines.
2. Parti da $\beta = \alpha_1$. Finché qualche $\beta + \alpha_i$ è una radice, sostituisci $\beta$ con $\beta + \alpha_i$.
3. Restituisci $\beta$.
:::

```go file=examples/A9/dynkin/dynkin.go region=highest
for grown := true; grown; {
    grown = false
    for i := range beta {
        if up := add(beta, i, 1); roots.Has(up) {
            beta, grown = up, true
        }
    }
}
```

La tabella dà i coefficienti $k_1, \dots, k_n$ nella numerazione della @fig:dynk-opening. Le coordinate appartengono alle basi di questo capitolo e del Capitolo 7.

| Tipo | Radice massima | Coefficienti | Altezza |
| --- | --- | --- | --- |
| $A_n$ | $\varepsilon_1 - \varepsilon_{n+1}$ | $1, 1, \dots, 1$ | $n$ |
| $B_n$ | $\varepsilon_1 + \varepsilon_2$ | $1, 2, \dots, 2$ | $2n - 1$ |
| $C_n$ | $2\varepsilon_1$ | $2, \dots, 2, 1$ | $2n - 1$ |
| $D_n$ | $\varepsilon_1 + \varepsilon_2$ | $1, 2, \dots, 2, 1, 1$ | $2n - 3$ |
| $E_6$ | $\tfrac12(1, 1, 1, 1, 1, -1, -1, 1)$ | $1, 2, 2, 3, 2, 1$ | $11$ |
| $E_7$ | $\varepsilon_8 - \varepsilon_7$ | $2, 2, 3, 4, 3, 2, 1$ | $17$ |
| $E_8$ | $\varepsilon_7 + \varepsilon_8$ | $2, 3, 4, 6, 5, 4, 3, 2$ | $29$ |
| $F_4$ | $\varepsilon_1 + \varepsilon_2$ | $2, 3, 4, 2$ | $11$ |
| $G_2$ | $-\varepsilon_1 - \varepsilon_2 + 2\varepsilon_3$ | $3, 2$ | $5$ |

Per verificare una riga basta osservare tre cose. Il vettore è una radice di lunghezza massima, è la somma con questi coefficienti, e i suoi prodotti con tutte le radici semplici sono $\geq 0$. Allora $\theta + \alpha_i$ è più lunga di $\theta$, quindi non è una radice, e la @prop:dynk-highest si applica. La lunghezza conta: in $B_n$ la radice corta $\varepsilon_1$ ha anch'essa prodotti $\geq 0$ con tutte le radici semplici. In $E_8$ la radice massima è $\delta$ stessa. È ortogonale a tutte le radici semplici tranne $\alpha_8$, e questo spiega perché le radici ortogonali a essa formano $E_7$.

Le radici lunghe danno un secondo modo di costruire $G_2$ (@fig:dynk-g2-in-a2). Prendiamo l'esagono $A_2$ e aggiungiamo un esagono più piccolo. I suoi vertici sono i centri dei sei triangoli che $0$ forma con due radici vicine. Allo stesso modo $F_4$ contiene $D_4$ come radici lunghe, e l'@exr:dynk-f4 parte da lì.

::: figure fig:dynk-g2-in-a2 {fig=a9-dynk-g2-in-a2 width=0.58}
$G_2$ come due esagoni. Le radici lunghe, in nero, formano un sistema di radici $A_2$ con le radici semplici $\alpha_2$ e $3\alpha_1 + \alpha_2$. Le radici corte, in colore, sono un terzo delle somme di due vicine nell'esagono esterno. Quindi $2\alpha_1 + \alpha_2$ è il centro del triangolo colorato. La radice massima è $3\alpha_1 + 2\alpha_2$.
:::

::: check chk:dynk-construction
1. Quante radici positive ha $F_4$, e qual è la dimensione di un'algebra di Lie semisemplice con questo sistema di radici?
2. Quali radici di $B_3$ sono ortogonali alla sua radice massima? Qual è il tipo di questo sistema di radici?
3. La radice massima di $F_4$ è lunga. Trova la radice positiva corta di altezza massima con l'aiuto di $\gamma = (8, 3, 2, 1)$.
:::
