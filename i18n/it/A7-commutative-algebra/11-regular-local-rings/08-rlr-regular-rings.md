---
title: Gli anelli regolari
label: sec:rlr-regular-rings
source: content/A7-commutative-algebra/11-regular-local-rings/08-rlr-regular-rings.md
source_hash: "b55b7f55"
translator: agent
reviewed_by: ""
---

## Tutti i punti insieme

::: definition def:rlr-regular-ring (Anello regolare)
Un anello noetheriano $A$ è un **anello regolare** se $A_{\mathfrak{p}}$ è un anello locale regolare per ogni ideale primo $\mathfrak{p}$ di $A$.
:::

::: lean def:rlr-regular-ring
:::

La definizione riguarda tutti i primi, non solo quelli massimali. Per un anello di dimensione $1$ la differenza è piccola. Sia $A$ un dominio noetheriano di dimensione $1$. La sua localizzazione in $0$ è un campo, che è regolare. Per la @prop:rlr-dimension-one le localizzazioni negli ideali massimali sono regolari esattamente quando sono DVR. Quindi $A$ è regolare esattamente quando tutte queste localizzazioni sono DVR. La Sezione 10.4 chiama un anello di questo tipo dominio di Dedekind (@prop:dede-local), ma nessuna dimostrazione di questo capitolo usa quella nozione. L'anello $\mathbb{Z}[\sqrt{-5}]$ è regolare, anche se non ha fattorizzazione unica. L'anello $\mathbb{Z}[\sqrt{-3}]$ non è regolare.

::: proposition prop:rlr-polynomial (Anelli di polinomi su anelli regolari)
Se $A$ è un anello regolare, allora anche $A[x]$ lo è. In particolare $k[x_1, \dots, x_n]$ e $\mathbb{Z}[x_1, \dots, x_n]$ sono anelli regolari, per ogni campo $k$.
:::

::: proof
L'anello $A[x]$ è noetheriano. Sia $\mathfrak{q}$ un primo di $A[x]$ e $\mathfrak{p} = \mathfrak{q} \cap A$. Gli elementi di $A \setminus \mathfrak{p}$ non appartengono a $\mathfrak{q}$, quindi $A[x]_{\mathfrak{q}}$ è una localizzazione di $A_{\mathfrak{p}}[x]$ nel primo generato da $\mathfrak{q}$. L'anello $A_{\mathfrak{p}}$ è regolare per ipotesi. Possiamo quindi supporre che $A$ sia un anello locale regolare con ideale massimale $\mathfrak{p}$, campo residuo $\kappa$ e dimensione $d$. Confrontiamo i generatori di $\mathfrak{q}$ con una catena di primi al di sotto di esso.

L'anello $A[x]/\mathfrak{p}A[x] = \kappa[x]$ è un dominio a ideali principali, e l'immagine di $\mathfrak{q}$ in esso è un ideale primo.

*L'immagine è $0$.* Allora $\mathfrak{q} = \mathfrak{p}A[x]$ ha $d$ generatori. Sia $\mathfrak{p}_0 \subset \dots \subset \mathfrak{p}_d = \mathfrak{p}$ una catena di primi di $A$. Gli ideali $\mathfrak{p}_iA[x]$ sono primi, poiché $A[x]/\mathfrak{p}_iA[x] = (A/\mathfrak{p}_i)[x]$ è un dominio. Sono distinti, poiché $\mathfrak{p}_iA[x] \cap A = \mathfrak{p}_i$. Quindi $\dim A[x]_{\mathfrak{q}} \ge d$.

*L'immagine è $(\bar h)$ con $\bar h \ne 0$.* Allora $\mathfrak{q} = \mathfrak{p}A[x] + (h)$ per un sollevamento $h$ di $\bar h$ in $\mathfrak{q}$, e $\mathfrak{q}$ ha $d + 1$ generatori. La catena precedente e l'inclusione $\mathfrak{p}A[x] \subset \mathfrak{q}$ danno $\dim A[x]_{\mathfrak{q}} \ge d + 1$.

In entrambi i casi per l'ideale massimale di $A[x]_{\mathfrak{q}}$ bastano tanti generatori quanti la dimensione. Quindi questo anello locale è regolare. I campi e $\mathbb{Z}$ sono anelli regolari, e l'induzione su $n$ dà l'ultima affermazione.
:::

::: lean prop:rlr-polynomial
:::

Per $k[x_1, \dots, x_n]$ questo dimostra di nuovo che gli anelli locali nella @prop:rlr-polynomial-local sono regolari, e comprende anche i primi non massimali. La dimostrazione usa che $A_{\mathfrak{p}}$ è regolare per ogni primo $\mathfrak{p}$, ed è questa la definizione.

## Due teoremi di algebra omologica

Un anello locale regolare è un anello regolare? Bisogna capire se le sue localizzazioni nei primi più piccoli sono regolari. Per un primo $\mathfrak{p}$ di $A$ possono servire molti più generatori della sua altezza, e non è chiaro che per $\mathfrak{p}A_{\mathfrak{p}}$ ne servano meno.

- Teorema di Serre: se $A$ è un anello locale regolare e $\mathfrak{p}$ è un primo di $A$, allora $A_{\mathfrak{p}}$ è un anello locale regolare.
- Teorema di Auslander e Buchsbaum: ogni anello locale regolare è un dominio a fattorizzazione unica [@auslanderbuchsbaum1959].

Enunciamo entrambi senza dimostrazione. Li dimostra A16. Il criterio di Serre caratterizza gli anelli locali regolari con l'esistenza di risoluzioni libere finite per tutti i moduli finitamente generati, e questa proprietà passa alle localizzazioni. Per il teorema di Serre un anello noetheriano è regolare appena le sue localizzazioni negli ideali massimali sono regolari. Quindi una varietà che è regolare in tutti i suoi punti ha un anello delle coordinate regolare. Per la cubica gobba lo vediamo direttamente, poiché $k[X] \cong k[t]$. Nessuna dimostrazione di questo capitolo usa questi teoremi.

In dimensione $1$ il secondo teorema dice che un DVR è un dominio a fattorizzazione unica, e questo segue dal @lem:dede-powers. Per la dimensione $2$, l'@exr:rlr-ufd dà una dimostrazione con i metodi di questo volume. Per la @prop:kpit-ufd il teorema dice che ogni primo di altezza $1$ in un anello locale regolare è principale. Su una varietà regolare ogni ipersuperficie è data da una sola equazione vicino a ogni punto.

La @fig:rlr-map raccoglie i risultati del capitolo.

::: figure fig:rlr-map {fig=a7-rlr-map width=0.95}
I risultati del capitolo. Un anello locale è regolare quando $\dim A = \operatorname{edim} A$. Una freccia nelle due direzioni porta a una condizione equivalente, e una freccia in una sola direzione porta a una conseguenza. La condizione sul rango riguarda un punto di una varietà, come nel @thm:rlr-jacobian. I due teoremi nelle caselle tratteggiate sono enunciati senza dimostrazione.
:::

::: check chk:rlr-regular-rings
1. $\mathbb{Z}/6$ è un anello regolare? E $\mathbb{Z}/4$?
2. Nella dimostrazione della @prop:rlr-polynomial, quale caso si presenta per $A = \mathbb{Z}_{(p)}$ e $\mathfrak{q} = (p, x^2 + 1)$, quando $x^2 + 1$ è irriducibile modulo $p$?
3. In quale punto dell'@exr:rlr-ufd serve la dimensione $2$?
:::
