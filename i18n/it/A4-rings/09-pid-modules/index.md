---
title: Moduli su un dominio a ideali principali e forma normale di Smith
source: content/A4-rings/09-pid-modules/index.md
source_hash: "4a2d590f"
translator: agent
reviewed_by: ""
---

Nei volumi precedenti si riducono le matrici a forma diagonale due volte. A2, Capitolo 7 riduce una matrice su $F[x]$, la matrice $xI - A$ di un operatore, e ricava da essa la forma canonica razionale. A3, Capitolo 8 riduce una matrice a coefficienti interi, le relazioni di un gruppo abeliano, e ricava da essa la struttura del gruppo. Le due dimostrazioni sono quasi identiche parola per parola. Entrambe usano la divisione con resto e terminano con una matrice diagonale i cui elementi dividono ciascuno il successivo. La @fig:snf-opening mostra una riduzione di questo tipo per una matrice a coefficienti interi.

::: figure fig:snf-opening {fig=a4-snf-opening width=0.95}
Una matrice a coefficienti interi che raggiunge la sua forma normale di Smith. Ogni passaggio si ottiene dal precedente con operazioni su righe e colonne a coefficienti interi. Il primo riquadro è la matrice $A$, il secondo ha la prima riga e la prima colonna azzerate, il terzo ha la seconda riga e la seconda colonna azzerate, e l'ultimo è $\operatorname{diag}(1, 2, 12)$, con $1 \mid 2 \mid 12$.
:::

Questo capitolo dimostra una sola volta il teorema comune, per ogni dominio a ideali principali $R$. Il Capitolo 8 ha fornito il linguaggio. Un modulo finitamente generato $M$ su $R$ è un quoziente $R^n / K$, e $K$ è generato dalle colonne di una matrice di presentazione. Le operazioni su righe e colonne cambiano la matrice ma non il modulo. Su un dominio a ideali principali queste operazioni portano la matrice alla forma $\operatorname{diag}(d_1, \dots, d_r, 0, \dots, 0)$ con $d_1 \mid d_2 \mid \dots \mid d_r$. Allora
$$ M \cong R/(d_1) \oplus \dots \oplus R/(d_r) \oplus R^{n - r} , $$
e gli elementi $d_i$ che non sono elementi invertibili, insieme al numero $n - r$, sono determinati da $M$. Questo è il teorema di struttura per i moduli finitamente generati su un dominio a ideali principali. Per $R = \mathbb{Z}$ è il teorema di struttura per i gruppi abeliani di A3. Per $R = F[x]$ e per il modulo $V_T$ di un operatore fornisce le forme razionale e di Jordan di A2, come mostra il Capitolo 10.

Il capitolo dimostra prima che un sottomodulo di $R^n$ è libero. Poi dimostra la forma normale di Smith con un nuovo passo, il passo di Bézout, che funziona dove non funziona la divisione con resto. Trova basi di $R^n$ e di un sottomodulo che si adattano l'una all'altra, e dimostra il teorema di struttura in due forme e la sua unicità. Termina con le conseguenze per la torsione, per i moduli ciclici e per i gruppi abeliani. Un pacchetto Go calcola la forma normale di Smith su $\mathbb{Z}$ e su $\mathbb{Q}[x]$, con le matrici $P$ e $Q$ del cambio di basi.

## Obiettivi

Dopo questo capitolo saprai:

- spiegare perché le forme di Smith di A2 e di A3 sono due casi di un unico teorema;
- dimostrare che un sottomodulo di $R^n$ su un dominio a ideali principali è libero di rango al più $n$;
- ridurre una matrice su un dominio a ideali principali alla forma normale di Smith, con passi di Bézout dove la divisione con resto non funziona;
- calcolare la forma normale di Smith dai massimi comuni divisori dei minori, e usarla per verificare una riduzione;
- trovare basi adattate per un sottomodulo di $R^n$;
- scrivere un modulo finitamente generato su un dominio a ideali principali nella forma dei fattori invarianti e in quella dei divisori elementari, e passare dall'una all'altra;
- dimostrare che il rango, i fattori invarianti e i divisori elementari sono determinati dal modulo;
- stabilire se un modulo finitamente generato è libero, di torsione o ciclico;
- elencare i gruppi abeliani di un dato ordine, e contare i sottogruppi di indice finito in $\mathbb{Z}^2$.

## Prerequisiti

Dal Capitolo 4 servono i [[principal-ideal-domain|domini a ideali principali]], i [[euclidean-domain|domini euclidei]], i massimi comuni divisori e l'identità di Bézout in un dominio a ideali principali (@prop:ufd-pid-bezout), e la fattorizzazione unica (@thm:ufd-pid-ufd). Dal Capitolo 7 serve il [[ring-chinese-remainder|teorema cinese dei resti]] per gli anelli (@thm:rcrt-crt). Dal Capitolo 8 servono i [[module|moduli]], i [[quotient-module|moduli quoziente]], le [[module-direct-sum|somme dirette]], i [[free-module|moduli liberi]] e il loro [[module-rank|rango]], gli [[torsion-element|elementi di torsione]] e il sottomodulo di torsione, e le [[module-presentation|matrici di presentazione]]. Da A2, Capitolo 7, serve la [[smith-form|forma di Smith]] su $F[x]$, e da A3, Capitolo 8, la [[integer-smith-form|forma di Smith sugli interi]] e i [[abelian-invariant-factors|fattori invarianti]] di un gruppo abeliano.
