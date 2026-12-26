---
title: Radici positive e altezze
source: content/A9-lie-algebras/07-root-systems/07-rsys-heights.md
source_hash: "5e4bb852"
translator: agent
reviewed_by: ""
---

Fissiamo una base $\Delta$ di $\Phi$ con le radici positive $\Phi^+$. Ora procediamo nella direzione opposta e costruiamo tutte le radici a partire da $\Delta$.

## Una radice semplice alla volta

::: proposition prop:rsys-add-simple (Radici positive dalle radici semplici)
Sia $\beta \in \Phi^+$.

1. Se $\beta \notin \Delta$, allora esiste $\alpha \in \Delta$ con $(\beta, \alpha) > 0$. Per ognuna di queste $\alpha$, sia $\beta - \alpha$ sia $s_\alpha(\beta)$ sono radici positive.
2. Esistono radici semplici $\alpha_{i_1}, \dots, \alpha_{i_k}$, anche con ripetizioni, tali che $\beta = \alpha_{i_1} + \dots + \alpha_{i_k}$ e ogni somma parziale $\alpha_{i_1} + \dots + \alpha_{i_j}$ con $1 \leq j \leq k$ è una radice.
3. Esistono radici semplici $\alpha, \alpha'_1, \dots, \alpha'_p$ con $p \geq 0$ e $\beta = s_{\alpha'_1} \cdots s_{\alpha'_p}(\alpha)$.
:::

::: proof
Scriviamo $\beta = \sum_{\alpha \in \Delta} k_\alpha\alpha$ con interi $k_\alpha \geq 0$.

1. Abbiamo $0 < (\beta, \beta) = \sum k_\alpha(\beta, \alpha)$. Quindi qualche $\alpha \in \Delta$ soddisfa $(\beta, \alpha) > 0$. Sia $\alpha$ una tale radice semplice. Poiché $\beta$ è positiva e non semplice, $\beta \neq \pm\alpha$. Per il @cor:rsys-difference, $\beta - \alpha$ è una radice, e $s_\alpha(\beta) = \beta - \langle\beta, \alpha\rangle\alpha$ è una radice per (R3). Per (R2), $\beta$ non è un multiplo di $\alpha$. Quindi esiste $\alpha' \in \Delta$ con $\alpha' \neq \alpha$ e $k_{\alpha'} > 0$. In entrambe le radici il coefficiente di $\alpha'$ è ancora $k_{\alpha'} > 0$. Per (B2) sono positive.

2. Procediamo per induzione sull'intero $n = \sum k_\alpha \geq 1$. Se $\beta \in \Delta$, la somma ha un solo termine. Questo include il caso $n = 1$. Altrimenti il punto 1 fornisce una radice positiva $\beta - \alpha$ con somma dei coefficienti $n - 1$. Per induzione è una somma di radici semplici con tutte le somme parziali in $\Phi$. Aggiungiamo $\alpha$ come ultimo termine.

3. Usiamo la stessa induzione. Se $\beta \in \Delta$, prendiamo $p = 0$. Altrimenti scegliamo $\alpha$ come nel punto 1. La radice positiva $s_\alpha(\beta)$ ha una somma dei coefficienti minore, poiché $\langle\beta, \alpha\rangle > 0$. Per induzione è $s_{\alpha'_1} \cdots s_{\alpha'_p}(\alpha'')$ con radici semplici. Applichiamo $s_\alpha$ a entrambi i membri.
:::

::: lean prop:rsys-add-simple
:::

Il punto 1 richiede (R2) due volte: per la differenza e per il secondo coefficiente positivo.

Per il punto 3 le radici semplici e le loro riflessioni determinano $\Phi$. Anche una radice negativa viene raggiunta, poiché $-\beta = s_{\alpha'_1} \cdots s_{\alpha'_p}s_\alpha(\alpha)$. Quindi possiamo calcolare $\Phi$ a partire da $\Delta$.

::: algorithm alg:rsys-closure (Un sistema di radici dalle sue radici semplici)
Ingressi: una base $\Delta$ di un sistema di radici $\Phi$. Uscita: $\Phi$.

1. Metti le radici semplici in un elenco.
2. Per ogni $\beta$ nell'elenco e ogni $\alpha \in \Delta$ calcola $s_\alpha(\beta)$. Aggiungila all'elenco se è nuova.
3. Fermati quando ogni elemento dell'elenco è stato elaborato, e restituisci l'elenco.
:::

Tutti i vettori nell'elenco sono radici, per (R3), quindi l'elenco è finito e l'algoritmo si ferma. L'elenco finale contiene $\Delta$ ed è conservato da ogni $s_\alpha$ con $\alpha \in \Delta$. Quindi per il punto 3 contiene tutte le radici positive, e anche quelle negative.

```go file=examples/A9/rootsys/rootsys.go region=closure
for i := 0; i < len(roots); i++ {
    for _, a := range simple {
        r := Reflect(roots[i], a) // s_a applied to the root
        if !found[r.key()] {
            found[r.key()] = true
            roots = append(roots, r)
        }
    }
}
```

## Altezze

::: definition def:rsys-height (Altezza)
Sia $\beta = \sum_{\alpha \in \Delta} k_\alpha\alpha$ una radice. L'**altezza di una radice** $\beta$ rispetto a $\Delta$ è $\operatorname{ht}(\beta) = \sum_{\alpha \in \Delta} k_\alpha$.
:::

::: lean def:rsys-height
:::

L'altezza è un intero non nullo. È positiva esattamente per le radici positive. Le radici semplici hanno altezza $1$, e nessun'altra radice ha questa altezza: una radice positiva con somma dei coefficienti $1$ è semplice. Per il punto 2 della @prop:rsys-add-simple, una radice di altezza $k$ si ottiene da una radice di altezza $k - 1$ aggiungendo una radice semplice. Quindi ogni altezza da $1$ alla massima si realizza.

::: definition def:rsys-root-lattice (Reticolo delle radici)
Il **reticolo delle radici** $Q$ di $\Phi$ è l'insieme di tutte le somme $\sum_{\beta \in \Phi} n_\beta\beta$ con interi $n_\beta$.
:::

::: lean def:rsys-root-lattice
:::

È un sottogruppo di $E$. Per (B2) ogni elemento di $Q$ è una combinazione di $\Delta$ con coefficienti interi, e per (B1) questi coefficienti sono unici. Quindi $Q$ è costituito dai punti interi nelle coordinate di una qualsiasi base. L'altezza si estende a un omomorfismo $Q \to \mathbb{Z}$. Per $\mu \in Q$ e $\alpha \in \Phi$ si ha $\langle\mu, \alpha\rangle \in \mathbb{Z}$, poiché questo numero è lineare in $\mu$. Quindi $s_\alpha(Q) = Q$. Per un'algebra di Lie, $Q$ contiene i pesi del modulo aggiunto.

## Le radici positive di $G_2$

Mostriamo prima che le radici $\alpha_1$ e $\alpha_2$ dell'@ex:rsys-g2-coordinates formano una base. Prendiamo $\gamma = \tfrac13(-1, -4, 5)$.

| $\beta$ | $\alpha_1$ | $\alpha_2$ | $-\varepsilon_1 + \varepsilon_3$ | $-\varepsilon_2 + \varepsilon_3$ | $\varepsilon_1 - 2\varepsilon_2 + \varepsilon_3$ | $-\varepsilon_1 - \varepsilon_2 + 2\varepsilon_3$ |
| --- | --- | --- | --- | --- | --- | --- |
| $(\beta, \gamma)$ | $1$ | $1$ | $2$ | $3$ | $4$ | $5$ |

Tutti i valori sono interi positivi, quindi una somma di due radici positive ha valore almeno $2$. Quindi né $\alpha_1$ né $\alpha_2$ è una somma di questo tipo, ed entrambe appartengono a $\Delta(\gamma)$. Questa base ha due elementi, quindi è $\{\alpha_1, \alpha_2\}$. Poiché $(\alpha_1, \gamma) = (\alpha_2, \gamma) = 1$, i valori sono le altezze.

::: example ex:rsys-g2-positive (Tutte le radici positive di $G_2$ da due interi)
Siano $\alpha_1$ e $\alpha_2$ semplici con $\langle\alpha_1, \alpha_2\rangle = -1$ e $\langle\alpha_2, \alpha_1\rangle = -3$, come nell'@ex:rsys-g2-coordinates. Per il punto 2 della @prop:rsys-add-simple troviamo le radici di altezza $k + 1$ aggiungendo $\alpha_1$ e $\alpha_2$ alle radici di altezza $k$. Per una radice $\beta \neq \alpha_i$ di altezza $k$, siano $r$ e $q$ i numeri della sua stringa lungo $\alpha_i$. Conosciamo $r$ dalle altezze minori, e $q = r - \langle\beta, \alpha_i\rangle$ per la @prop:rsys-strings. Quindi $\beta + \alpha_i$ è una radice esattamente quando $r > \langle\beta, \alpha_i\rangle$.

| $\beta$ | Altezza | $r$, $\langle\beta, \alpha_1\rangle$ | $\beta + \alpha_1$ | $r$, $\langle\beta, \alpha_2\rangle$ | $\beta + \alpha_2$ |
| --- | --- | --- | --- | --- | --- |
| $\alpha_1$ | $1$ | | no, per (R2) | $0$, $-1$ | radice |
| $\alpha_2$ | $1$ | $0$, $-3$ | radice | | no, per (R2) |
| $\alpha_1 + \alpha_2$ | $2$ | $1$, $-1$ | radice | $1$, $1$ | no |
| $2\alpha_1 + \alpha_2$ | $3$ | $2$, $1$ | radice | $0$, $0$ | no |
| $3\alpha_1 + \alpha_2$ | $4$ | $3$, $3$ | no | $0$, $-1$ | radice |
| $3\alpha_1 + 2\alpha_2$ | $5$ | $0$, $0$ | no | $1$, $1$ | no |

Non esiste una radice di altezza $6$, quindi non ci sono altezze maggiori. Le sei radici positive hanno le altezze $1, 1, 2, 3, 4, 5$, e con le radici opposte ne otteniamo dodici.
:::

Il calcolo ha usato solo i due interi. Gli stessi passaggi funzionano per ogni sistema di radici. Quindi gli interi $\langle\alpha_i, \alpha_j\rangle$ di una base determinano tutte le radici come combinazioni delle radici semplici. Il Capitolo 9 raccoglie questi interi in una matrice e classifica i sistemi di radici con essa.

## L'ordine delle radici positive

Per $\beta, \beta' \in \Phi^+$ scriviamo $\beta \preceq \beta'$ se possiamo raggiungere $\beta'$ da $\beta$ aggiungendo radici semplici, una alla volta, con una radice a ogni passaggio. Zero passaggi sono ammessi. Questo è un [[partial-order|ordine parziale]] su $\Phi^+$. È riflessivo e transitivo per definizione, ed è antisimmetrico perché ogni passaggio aumenta l'altezza di $1$. Per lo stesso motivo $\beta'$ copre $\beta$ esattamente quando $\beta' - \beta \in \Delta$. Quindi il diagramma di Hasse (@def:hasse-diagram) ha le altezze come livelli, e il punto 2 della @prop:rsys-add-simple afferma che ogni radice sta sopra una semplice. La @fig:rsys-heights-g2 lo mostra per $G_2$.

::: figure fig:rsys-heights-g2 {fig=a9-rsys-heights-g2 width=0.5}
Il diagramma di Hasse delle radici positive di $G_2$, con l'altezza a sinistra. Ogni linea è etichettata con la radice semplice che viene aggiunta.
:::

::: check chk:rsys-heights
1. Trova le radici positive di $A_2$ e $B_2$ con le loro altezze.
2. Il sistema di radici di $\mathfrak{sl}_{n+1}$ ha la base $\alpha_i = \varepsilon_i - \varepsilon_{i+1}$ (la Sezione 7.9 lo dimostra). Qual è l'altezza di $\varepsilon_i - \varepsilon_j$ per $i < j$?
3. Il vettore $2\alpha_1 + 2\alpha_2$ appartiene al reticolo delle radici di $G_2$? È una radice?
:::
