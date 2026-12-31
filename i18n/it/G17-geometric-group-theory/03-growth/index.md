---
title: "Crescita e teorema di Gromov sulla crescita polinomiale"
source: content/G17-geometric-group-theory/03-growth/index.md
source_hash: "eedd0d4e"
translator: agent
reviewed_by: ""
---

Conta gli elementi di un gruppo che puoi raggiungere con al più $n$ passi. Per $\mathbb{Z}^2$ questo numero cresce come $n^2$, per un gruppo libero come $3^n$. Questi numeri sembrano dire poco sul gruppo. Ma Gromov dimostrò nel 1981 che possono determinarne la struttura. Se il numero è al più $Cn^d$, allora il gruppo ha un sottogruppo nilpotente di indice finito. Questo teorema è il traguardo di questo libro, e le Sezioni 3.2-3.8 lo dimostrano.

::: figure fig:grow-opening {fig=g17-grow-opening width=1.0}
La grandezza $b(n)$ della palla di raggio $n$ in cinque gruppi, con scale logaritmiche su tutti e due gli assi. Ogni punto è un valore calcolato. Una potenza $n^d$ è una retta di pendenza $d$ in un grafico così, e le due rette tratteggiate hanno pendenze $2$ e $4$. La Sezione 3.9 riguarda il gruppo $\mathfrak{G}$.
:::

La dimostrazione è un percorso attraverso diverse parti della matematica. Usa l'analisi sul gruppo, matrici vicine a $1$ e matrici intere. Ogni parte è uno strumento a sé, e le useremo ancora nei capitoli successivi.

## Obiettivi

Dopo questo capitolo potrai:

- calcolare i primi valori di una funzione di crescita e determinarne il tipo per molti gruppi;
- dimostrare che i gruppi nilpotenti hanno crescita polinomiale, e che i gruppi risolubili non virtualmente nilpotenti hanno crescita esponenziale;
- costruire una funzione armonica su un gruppo e maggiorare la dimensione di uno spazio di funzioni armoniche;
- dimostrare il teorema di Gromov e indicare dove viene usata ogni ipotesi;
- calcolare nel gruppo di Grigorchuk, la cui crescita sta tra le potenze e le funzioni esponenziali.

## Prerequisiti

Dal Capitolo 1 servono le metriche delle parole (@def:wmet-word-metric), i sottogruppi di indice finito (@thm:wmet-finite-index) e il gruppo di Heisenberg (@def:wmet-heisenberg), e dal Capitolo 2 servono le quasi-isometrie (@prop:qiso-first). Da A3 servono i gruppi risolubili e nilpotenti (@thm:solv-closure, @def:solv-lower-central) e i gruppi abeliani finitamente generati (@thm:fab-structure). La Sezione 3.5 usa operatori autoaggiunti da N7 (@prop:sptr-kernel-range, @prop:gelf-square-root).

In questo capitolo $G$ è un gruppo con un insieme finito di generatori $S$, e $S$ è simmetrico: se $s \in S$, allora $s^{-1} \in S$. La palla $B(n)$ ha $b(n)$ elementi. I lati del grafo di Cayley vanno da $x$ a $xs$, e $G$ agisce a sinistra. Un insieme di generatori $T$ non simmetrico dà le stesse lunghezze di $T \cup T^{-1}$, quindi non c'è perdita di generalità.
