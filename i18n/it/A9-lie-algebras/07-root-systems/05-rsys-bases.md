---
title: Basi
source: content/A9-lie-algebras/07-root-systems/05-rsys-bases.md
source_hash: "42f237cc"
translator: agent
reviewed_by: ""
---

Un sistema di radici di rango $\ell$ ha molte più di $\ell$ radici. Cerchiamo $\ell$ di esse che producano le altre con coefficienti interi.

## Definizioni

::: definition def:rsys-base (Base e radici semplici)
Sia $\Phi$ un sistema di radici in $E$. Un sottoinsieme $\Delta \subseteq \Phi$ è una **base di un sistema di radici** $\Phi$ se ha le due proprietà seguenti.

- (B1) $\Delta$ è una base dello spazio vettoriale $E$.
- (B2) Ogni radice è una combinazione $\beta = \sum_{\alpha \in \Delta} k_\alpha\alpha$ con interi $k_\alpha$ tutti $\geq 0$ o tutti $\leq 0$.

Gli elementi di $\Delta$ sono le **radici semplici** della base.
:::

::: lean def:rsys-base
:::

Per (B1) i coefficienti $k_\alpha$ sono unici, e $\Delta$ ha $\ell$ elementi, dove $\ell$ è il rango. Una base non è la stessa cosa di una base vettoriale: (B2) richiede di più. In $A_2$ le radici $\alpha$ e $\alpha + \beta$ della @fig:rsys-a2 sono una base del piano. Ma $\beta = (\alpha + \beta) - \alpha$ ha coefficienti di segno diverso.

::: definition def:rsys-positive (Radici positive e negative)
Sia $\Delta$ una base di $\Phi$. Una radice è una **radice positiva** rispetto a $\Delta$ se i suoi coefficienti $k_\alpha$ sono tutti $\geq 0$. È una radice negativa se sono tutti $\leq 0$. Scriviamo $\Phi^+$ e $\Phi^-$ per i due insiemi.
:::

::: lean def:rsys-positive
:::

Poiché $0 \notin \Phi$, nessuna radice appartiene a entrambi gli insiemi. Quindi $\Phi$ è l'unione disgiunta di $\Phi^+$ e $\Phi^- = -\Phi^+$, ed entrambi contengono metà delle radici.

## Un vettore fuori dagli specchi

Come si trova una base? L'idea è scegliere una direzione. Chiamiamo $\gamma \in E$ **regolare** se $(\gamma, \alpha) \neq 0$ per ogni $\alpha \in \Phi$. Per un $\gamma$ regolare poniamo
$$ \Phi^+(\gamma) = \{\beta \in \Phi : (\beta, \gamma) > 0\} . $$ {#eq:rsys-half}
Allora $\Phi$ è l'unione disgiunta di $\Phi^+(\gamma)$ e $-\Phi^+(\gamma)$ (@fig:rsys-regular-vector). I vettori regolari esistono. Per una base ortonormale $u_1, \dots, u_\ell$ di $E$ e $t \in \mathbb{R}$ sia $\gamma(t) = u_1 + tu_2 + \dots + t^{\ell - 1}u_\ell$. Per ogni radice $\alpha$, $(\gamma(t), \alpha)$ è un polinomio in $t$ non identicamente nullo, poiché $\alpha$ ha una coordinata non nulla. Ha quindi un numero finito di zeri. Tutti i valori di $t$ esterni a un insieme finito danno un vettore regolare.

::: figure fig:rsys-regular-vector {fig=a9-rsys-regular-vector width=0.55}
Un vettore regolare $\gamma$ nella figura di $A_2$. Le linee tratteggiate sono gli specchi, e $\gamma$ non giace su nessuno di essi. Il semipiano ombreggiato contiene i vettori $v$ con $(v, \gamma) > 0$, e le tre radici in esso sono $\Phi^+(\gamma)$.
:::

Alcuni elementi di $\Phi^+(\gamma)$ sono somme di altri. Chiamiamo $\beta \in \Phi^+(\gamma)$ **decomponibile** se $\beta = \beta_1 + \beta_2$ con $\beta_1, \beta_2 \in \Phi^+(\gamma)$, e **indecomponibile** altrimenti. Sia $\Delta(\gamma)$ l'insieme degli elementi indecomponibili. Nella @fig:rsys-regular-vector sono le due radici esterne del semipiano.

## Angoli ottusi

::: lemma lem:rsys-obtuse (Le radici semplici formano angoli ottusi o retti)
Siano $\alpha \neq \beta$ due elementi di una base di $\Phi$, oppure due elementi di $\Delta(\gamma)$ per un vettore regolare $\gamma$. Allora $(\alpha, \beta) \leq 0$.
:::

::: proof
In entrambi i casi $\alpha \neq -\beta$. Supponiamo che $(\alpha, \beta) > 0$. Per il @cor:rsys-difference, $\alpha - \beta$ è una radice. In una base ciò contraddice (B2), poiché i coefficienti $1$ e $-1$ hanno segni diversi. Ora siano $\alpha, \beta \in \Delta(\gamma)$. Una delle radici $\alpha - \beta$ e $\beta - \alpha$ appartiene a $\Phi^+(\gamma)$. Se è $\alpha - \beta$, allora $\alpha = (\alpha - \beta) + \beta$ è decomponibile. Se è $\beta - \alpha$, allora $\beta = (\beta - \alpha) + \alpha$ è decomponibile. In entrambi i casi si arriva a una contraddizione.
:::

::: lean lem:rsys-obtuse
:::

I vettori in un semispazio aperto che non formano nessun angolo acuto sono linearmente indipendenti. Questo è un fatto di geometria euclidea e non richiede alcun assioma dei sistemi di radici.

::: lemma lem:rsys-independent (Vettori ottusi in un semispazio) {lean="none: a lemma on obtuse vectors in a Euclidean space; Mathlib does not state it"}
Sia $\gamma \in E$ e sia $S \subseteq E$ un insieme finito con $(\alpha, \gamma) > 0$ per ogni $\alpha \in S$ e $(\alpha, \beta) \leq 0$ per ogni $\alpha \neq \beta$ in $S$. Allora $S$ è linearmente indipendente.
:::

::: proof
Sia $\sum_{\alpha \in S} c_\alpha\alpha = 0$ con $c_\alpha$ reali. Sia $P$ l'insieme degli $\alpha$ con $c_\alpha > 0$ e $M$ l'insieme degli $\alpha$ con $c_\alpha < 0$. Poniamo
$$ v = \sum_{\alpha \in P} c_\alpha\alpha = \sum_{\beta \in M} (-c_\beta)\beta . $$
Allora $(v, v) = \sum_{\alpha \in P}\sum_{\beta \in M} c_\alpha(-c_\beta)(\alpha, \beta) \leq 0$, poiché $P$ e $M$ non hanno elementi in comune. Quindi $v = 0$. Allora $0 = (v, \gamma) = \sum_{\alpha \in P} c_\alpha(\alpha, \gamma)$, e ogni termine di questa somma è positivo. Quindi $P$ è vuoto. Allo stesso modo $M$ è vuoto, e tutti i $c_\alpha$ sono $0$.
:::

## Esistenza delle basi

::: theorem thm:rsys-base-exists (Basi da vettori regolari)
Sia $\Phi$ un sistema di radici in $E$.

1. Se $\gamma \in E$ è regolare, allora $\Delta(\gamma)$ è una base di $\Phi$, e il suo insieme di radici positive è $\Phi^+(\gamma)$.
2. Ogni base di $\Phi$ è $\Delta(\gamma)$ per un certo $\gamma$ regolare.

In particolare $\Phi$ ammette una base.
:::

::: proof
1. *Ogni $\beta \in \Phi^+(\gamma)$ è una somma di elementi di $\Delta(\gamma)$, anche con ripetizioni.* Supponiamo che ciò sia falso. Tra gli elementi di $\Phi^+(\gamma)$ privi di questa proprietà scegliamo $\beta$ con $(\beta, \gamma)$ minimo. Allora $\beta \notin \Delta(\gamma)$, quindi $\beta = \beta_1 + \beta_2$ con $\beta_1, \beta_2 \in \Phi^+(\gamma)$. I numeri $(\beta_1, \gamma)$ e $(\beta_2, \gamma)$ sono positivi con somma $(\beta, \gamma)$, quindi entrambi sono minori di $(\beta, \gamma)$. Per la scelta di $\beta$, sia $\beta_1$ che $\beta_2$ sono somme di elementi di $\Delta(\gamma)$, e lo è anche $\beta$. Questa è una contraddizione.

*$\Delta(\gamma)$ è una base.* Per il @lem:rsys-obtuse e il @lem:rsys-independent, $\Delta(\gamma)$ è linearmente indipendente. Ogni radice appartiene a $\Phi^+(\gamma)$ oppure a $-\Phi^+(\gamma)$. Quindi, per il primo passo, è una combinazione di $\Delta(\gamma)$ con coefficienti interi tutti $\geq 0$ o tutti $\leq 0$. Questo è (B2). Per (R1) le radici generano $E$, quindi $\Delta(\gamma)$ genera $E$ e (B1) è soddisfatta. Gli elementi di $\Phi^+(\gamma)$ sono positivi rispetto a $\Delta(\gamma)$, e quelli di $-\Phi^+(\gamma)$ sono negativi. Quindi $\Phi^+(\gamma)$ è l'insieme delle radici positive.

2. Sia $\Delta$ una base con le radici positive $\Phi^+$. Poiché $\Delta$ è una base di $E$, l'applicazione lineare $E \to \mathbb{R}^\ell$, $v \mapsto ((v, \alpha))_{\alpha \in \Delta}$, è iniettiva: un vettore ortogonale a una base è $0$. Le dimensioni sono uguali, quindi è biiettiva. Esiste dunque $\gamma \in E$ tale che $(\gamma, \alpha) = 1$ per ogni $\alpha \in \Delta$. Per una radice $\beta = \sum k_\alpha\alpha$ si ottiene $(\beta, \gamma) = \sum k_\alpha$. Questo è un numero intero positivo se $\beta \in \Phi^+$ e uno negativo se $\beta \in \Phi^-$. Quindi $\gamma$ è regolare e $\Phi^+(\gamma) = \Phi^+$.

Sia $\alpha \in \Delta$. Se $\alpha = \beta_1 + \beta_2$ con $\beta_1, \beta_2 \in \Phi^+(\gamma)$, allora $1 = (\alpha, \gamma) = (\beta_1, \gamma) + (\beta_2, \gamma) \geq 2$, una contraddizione. Quindi $\alpha \in \Delta(\gamma)$, e $\Delta \subseteq \Delta(\gamma)$. Per il punto 1 entrambi gli insiemi sono basi di $\Phi$, quindi entrambi hanno $\ell$ elementi. Dunque $\Delta = \Delta(\gamma)$.
:::

::: lean thm:rsys-base-exists
:::

La dimostrazione usa (R4) nel @lem:rsys-obtuse, dove la differenza di due radici deve essere una radice. (R2) interviene nello stesso punto, attraverso la @prop:rsys-pairs. (R3) interviene due volte: dà $-\alpha \in \Phi$ ed è usata nella dimostrazione del @cor:rsys-difference. La condizione di generazione in (R1) dà (B1).

Il punto 2 ha una conseguenza utile. Una base $\Delta$ consiste delle radici positive che non sono somma di due radici positive. Quindi $\Phi^+$ determina $\Delta$, e $\Delta$ determina $\Phi^+$ per definizione.

## Calcolo di una base

::: algorithm alg:rsys-positive (Le radici positive di un vettore regolare)
Ingressi: le radici e un vettore $\gamma$. Uscita: $\Phi^+(\gamma)$, oppure il messaggio che $\gamma$ non è regolare.

1. Per ogni radice $\beta$ calcola $(\beta, \gamma)$. Se il numero è $0$, fermati con il messaggio.
2. Restituisci le radici con $(\beta, \gamma) > 0$.
:::

::: algorithm alg:rsys-simple (Le radici semplici)
Ingressi: l'insieme $\Phi^+(\gamma)$. Uscita: la base $\Delta(\gamma)$.

1. Forma tutte le somme $\beta_1 + \beta_2$ di due elementi di $\Phi^+(\gamma)$.
2. Restituisci gli elementi di $\Phi^+(\gamma)$ che non sono tra le somme.
:::

Il secondo algoritmo è la definizione di $\Delta(\gamma)$, e il @thm:rsys-base-exists afferma che il risultato è una base. Nel codice, `pos` contiene le radici positive.

```go file=examples/A9/rootsys/rootsys.go region=simple
sum := map[string]bool{}
for _, a := range pos {
    for _, b := range pos {
        sum[a.plus(b, one).key()] = true
    }
}
for _, b := range pos {
    if !sum[b.key()] {
        simple = append(simple, b)
    }
}
```

::: example ex:rsys-b2-base (Una base di $B_2$)
Prendiamo $\gamma = (2, 1)$ e le radici $\pm\varepsilon_1$, $\pm\varepsilon_2$, $\pm\varepsilon_1 \pm \varepsilon_2$. Le radici positive sono $\varepsilon_1$, $\varepsilon_2$, $\varepsilon_1 + \varepsilon_2$ e $\varepsilon_1 - \varepsilon_2$, con i valori $2, 1, 3, 1$. Qui $\varepsilon_1 = (\varepsilon_1 - \varepsilon_2) + \varepsilon_2$ e $\varepsilon_1 + \varepsilon_2$ sono somme. Quindi la base è $\alpha_1 = \varepsilon_1 - \varepsilon_2$, $\alpha_2 = \varepsilon_2$, con l'angolo $135^\circ$. Le radici positive sono $\alpha_1$, $\alpha_2$, $\alpha_1 + \alpha_2$ e $\alpha_1 + 2\alpha_2$.
:::

::: example ex:rsys-g2-base (Una base di $G_2$)
Prendiamo le dodici radici dell'@ex:rsys-g2-coordinates e $\gamma = (4, -1, -3)$. Nessuna radice è ortogonale a $\gamma$, quindi $\gamma$ è regolare. La tabella elenca le radici positive secondo i loro valori.

| $(\beta, \gamma)$ | $\beta$ | Somma di due radici positive |
| --- | --- | --- |
| $2$ | $a = \varepsilon_2 - \varepsilon_3$ | no |
| $3$ | $b = \varepsilon_1 - 2\varepsilon_2 + \varepsilon_3$ | no |
| $5$ | $\varepsilon_1 - \varepsilon_2$ | $a + b$ |
| $7$ | $\varepsilon_1 - \varepsilon_3$ | $(a + b) + a$ |
| $9$ | $\varepsilon_1 + \varepsilon_2 - 2\varepsilon_3$ | $(2a + b) + a$ |
| $12$ | $2\varepsilon_1 - \varepsilon_2 - \varepsilon_3$ | $(3a + b) + b$ |

Il valore minimo è $2$, quindi una somma ha valore almeno $4$, e $a$ e $b$ non sono somme. Le altre quattro lo sono, quindi la base è $\{a, b\}$, con $a$ corta e $b$ lunga.
:::

::: check chk:rsys-bases
1. In $A_2$, con le radici della @fig:rsys-a2, elenca tutte le basi che contengono $\alpha$.
2. Il vettore $\gamma = (1, 1)$ è regolare per $B_2$? È regolare per $A_1 \times A_1$ con le radici $\pm\varepsilon_1$, $\pm\varepsilon_2$?
3. Sia $\Delta$ una base di $\Phi$. Dimostra che $-\Delta$ è una base e trova le sue radici positive.
:::
