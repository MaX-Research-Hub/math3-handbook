---
title: Tableaux di Young e moduli di Specht
source: content/A8-representations-of-finite-groups/09-young-tableaux/index.md
source_hash: "0fa73a59"
translator: agent
reviewed_by: ""
---

Il Capitolo 8 ha trovato un carattere irriducibile $\chi^\lambda$ di $S_n$ per ogni partizione $\lambda$ di $n$, come componente comune di $\xi^\lambda$ e $\varepsilon\xi^{\lambda'}$. Non ha però dato una rappresentazione con questo carattere. Possiamo scrivere un modulo per $\chi^\lambda$, con una base e matrici esplicite? Il Capitolo 8 ha anche mostrato che il grado $\chi^\lambda(1)$ sembra essere il numero $f^\lambda$ di modi per riempire il diagramma di $\lambda$ con $1, \dots, n$ in modo che le righe e le colonne siano crescenti. La @fig:ytab-opening mostra i cinque riempimenti di questo tipo per $(3, 2)$, e $\chi^{(3, 2)}(1) = 5$.

::: figure fig:ytab-opening {fig=a8-ytab-opening width=0.95}
I cinque tableaux standard di forma $(3, 2)$. In ciascuno di essi i numeri crescono lungo le righe e verso il basso nelle colonne. Il capitolo costruisce un modulo per $\chi^{(3, 2)}$ con un vettore di base per ciascuno di questi cinque tableaux.
:::

La risposta è il modulo di Specht $S^\lambda$. Sta dentro il modulo di permutazione $M^\lambda$ del Capitolo 8 ed è generato da somme segnate di tabloidi, una per ogni riempimento del diagramma. Il teorema del sottomodulo di James mostra che $S^\lambda$ è irriducibile con carattere $\chi^\lambda$. I riempimenti con righe e colonne crescenti forniscono una base di $S^\lambda$, quindi $\chi^\lambda(1) = f^\lambda$. Seguono tre regole: la regola di ramificazione per la restrizione a $S_{n-1}$, la regola di Young per le componenti di $\xi^\mu$ e la regola di Murnaghan-Nakayama per i valori di $\chi^\lambda$. La formula degli uncini calcola $f^\lambda$ come quoziente di prodotti. Un pacchetto Go elenca i tableaux, calcola i caratteri e scrive le matrici di $S^\lambda$.

## Obiettivi

Dopo questo capitolo saprai:

- lavorare con i tableaux di Young, i tableaux standard e i loro gruppi di riga e di colonna;
- costruire il modulo di Specht $S^\lambda$ a partire dai politabloidi e dimostrare che è irriducibile con carattere $\chi^\lambda$;
- riscrivere un politabloide con le relazioni di Garnir fino a esprimerlo nella base dei politabloidi standard;
- restringere $\chi^\lambda$ a $S_{n-1}$ con la regola di ramificazione, e scomporre $\xi^\mu$ con la regola di Young con i numeri di Kostka;
- calcolare $f^\lambda$ con la formula degli uncini, e i valori dei caratteri con la regola di Murnaghan-Nakayama.

## Prerequisiti

Dal Capitolo 8 servono i tabloidi e i moduli $M^\lambda$ (@def:symr-tabloid, @def:symr-permutation-module) e l'ordine di dominanza (@def:symr-dominance). Servono inoltre il lemma su righe e colonne (@lem:symr-row-column), i caratteri $\chi^\lambda$ (@thm:symr-irreducibles), la forma triangolare di $\xi^\lambda$ (@prop:symr-triangular) e il reticolo di Young (@sec:symr-lattice). Dal Capitolo 2 servono il teorema di Maschke (@thm:msk-maschke) e i complementi ortogonali (@cor:msk-unitary-complement), e dal Capitolo 5 serve la reciprocità di Frobenius (@thm:indr-frobenius-reciprocity).
