---
title: L'applicazione esponenziale
source: content/G12-lie-groups/02-exponential-map/index.md
source_hash: "95090103"
translator: agent
reviewed_by: ""
---

Fissa tre assi in una stanza. Ruota una scatola di $90^\circ$ attorno all'asse $y$, poi di $90^\circ$ attorno all'asse $x$. Una sola rotazione dà lo stesso risultato: una rotazione di $120^\circ$ attorno alla direzione $(1, 1, 1)$ (@fig:gexp-opening). Nell'algebra di Lie la somma dei due vettori di rotazione ha lunghezza $127.28^\circ$ e direzione $(1, 1, 0)$. Quindi l'applicazione esponenziale non trasforma somme in prodotti. Questo capitolo trova il vettore del prodotto. È la somma di una serie, e ogni termine della serie è fatto di parentesi.

::: figure fig:gexp-opening {fig=g12-gexp-opening width=1.0}
(a) I vettori di rotazione $\mathbf{a}$ e $\mathbf{b}$ di due rotazioni di $90^\circ$, la loro somma e il vettore del prodotto. (b) Il prodotto manda $\mathbf{e}_1$ in $\mathbf{e}_2$, $\mathbf{e}_2$ in $\mathbf{e}_3$ e $\mathbf{e}_3$ in $\mathbf{e}_1$, quindi è la rotazione di $120^\circ$ attorno a $(1, 1, 1)$.
:::

La Sezione 2.1 calcola le due rotazioni. La Sezione 2.2 tratta i gruppi abeliani, dove tutte le parentesi si annullano. La Sezione 2.3 trova la derivata di $\exp$ in ogni punto. La Sezione 2.4 la integra e dimostra la formula di Baker, Campbell e Hausdorff, come integrale e come serie di Dynkin.

La Sezione 2.5 usa la formula per dare a ogni gruppo di Lie coordinate analitiche. La Sezione 2.6 dimostra che un omomorfismo continuo di gruppi di Lie è liscio. La Sezione 2.7 mostra che un gruppo di Lie non ha sottogruppi piccoli, ed enuncia il teorema di Gleason e Yamabe sui gruppi localmente compatti. La Sezione 2.8 calcola la serie per grado e misura l'errore di due metodi di spezzamento.

## Obiettivi

Dopo questo capitolo saprai:

- trovare i sottogruppi discreti di $\mathbb{R}^n$ e i gruppi di Lie abeliani connessi;
- derivare $\exp X(t)$, e trovare i punti in cui $\exp$ non è un diffeomorfismo locale;
- scrivere i primi termini di $\log(\exp X \exp Y)$, con una condizione di convergenza, e la somma finita per un'algebra di Lie nilpotente;
- usare le coordinate di prima e di seconda specie;
- dimostrare che un omomorfismo è liscio quando è solo continuo o misurabile secondo Borel;
- spiegare che cosa chiede il quinto problema di Hilbert e che cosa dice la risposta;
- calcolare la serie e la derivata di $\exp$ con un programma, con una stima dell'errore.

## Prerequisiti

Capitolo 1: le applicazioni $\operatorname{Ad}$ e $\operatorname{ad}$ (@def:gliea-adjoint, @thm:gliea-ad), i prodotti semidiretti (@def:gliea-semidirect) e il gruppo di Heisenberg (@eq:gliea-heisenberg). G4, Capitolo 12: i sottogruppi a un parametro, l'applicazione esponenziale vicino a $0$, e i gruppi di rotazione. Da A1, l'[[matrix-exponential|esponenziale di una matrice]] e gli autovalori. Da A2, il teorema spettrale per matrici normali. Da N1, le serie di potenze. L'esercizio sugli omomorfismi misurabili secondo Borel usa la [[lebesgue-measure|misura di Lebesgue]] su $\mathbb{R}$ da N6.
