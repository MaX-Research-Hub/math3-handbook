---
title: Sei pronto?
source: content/G7-algebraic-varieties/00-front/02-g7-are-you-ready.md
source_hash: "ee629a6e"
translator: agent
reviewed_by: ""
---

Questo test controlla ciò che questo libro usa di A7 Algebra commutativa e di G1 Topologia, e di A2, A4 e A5, che ne fanno da base. Ha 15 domande. Rispondile con una matita e senza computer. La maggior parte delle persone impiega circa 45 minuti. Le risposte si trovano nella parte finale del libro, nella @sec:g7-answers, e ogni risposta indica la sezione che la insegna.

Se ne hai giuste 12 o più, inizia dal Capitolo 1. Se sbagli una domanda, leggi la sezione indicata nella relativa risposta prima di arrivare al capitolo di questo libro che la richiede. Le domande 1, 2, 3, 4, 6, 8, 10 e 13 sono necessarie dal Capitolo 1 in poi, e la domanda 14 dal Capitolo 2 in poi. La domanda 5 è necessaria per il Capitolo 3, e le domande 7, 9 e 11 per il Capitolo 4. La domanda 12 è necessaria per il Capitolo 5, e la domanda 15 per il Capitolo 10.

In tutte le domande $k$ è un campo.

## Anelli e ideali

1. Quali tra gli ideali $(x, y)$, $(x)$, $(x^2)$ e $(xy)$ di $k[x, y]$ sono primi, quali sono massimali e quali coincidono con il loro radicale?
2. Supponi che la caratteristica di $k$ sia diversa da 2. Dimostra che $x^2 + y^2 - 1$ è irriducibile in $k[x, y]$. Che cosa succede in caratteristica 2?
3. Descrivi l'insieme dei punti comuni a $xz$ e $yz$ in $k^3$ come unione di due insiemi. Sia $T$ un insieme infinito di polinomi in $k[x, y, z]$. Perché un numero finito di polinomi di $T$ ha gli stessi punti comuni di tutto $T$?
4. Sia $k$ infinito e sia $C$ l'insieme dei punti $(t, t^2, t^3)$ con $t$ in $k$. Dimostra che un polinomio $f$ in $k[x, y, z]$ si annulla su $C$ esattamente quando appartiene all'ideale $(y - x^2, z - x^3)$.

## Campi

5. Sia $K$ il campo delle frazioni di $k[x, y]/(y^2 - x^3 + x)$. Trova il grado di trascendenza di $K$ su $k$, e i gradi $[K : k(x)]$ e $[K : k(y)]$.
6. Trova il risultante rispetto a $t$ di $t^2 - x$ e $t^3 - y$, a meno del segno. Quale curva definisce?
7. Sia $k$ di caratteristica 0. Trova il grado di $k(x, y)$ su $k(x^2, y^2)$, e trova un elemento che genera questa estensione.

## Algebra commutativa

8. Sia $A = k[x, y]/(xy)$. Descrivi la localizzazione di $A$ nell'elemento $x$ e la localizzazione di $A$ nell'ideale primo $(x)$.
9. Dimostra che $t$ è intero su $k[t^2, t^3]$ e non appartiene a questo anello. Trova la chiusura integrale di $k[t^2, t^3]$ nel suo campo delle frazioni.
10. Trova tutti gli ideali massimali di $\mathbb{C}[x, y]/(y^2 - x^3)$. Poi trova un ideale massimale di $\mathbb{R}[x, y]$ che non corrisponde a un punto di $\mathbb{R}^2$.
11. Trova la dimensione di Krull di $k[x, y]/(xy)$ e $k[x, y, z]/(xz, yz)$ e, in ogni anello, scrivi una catena di ideali primi della massima lunghezza.
12. Sia $A$ la localizzazione di $k[x, y]/(y^2 - x^3)$ nell'ideale $(x, y)$, con ideale massimale $\mathfrak{m}$. Trova $\dim_k \mathfrak{m}/\mathfrak{m}^2$. $\mathfrak{m}$ può essere generato da un solo elemento?

## Topologia e algebra lineare

13. Sia $k$ infinito e chiamiamo chiuso un sottoinsieme di $k$ quando è finito o coincide con $k$. È una topologia? Allora $k$ è uno spazio di Hausdorff? È connesso? Qual è la chiusura di un sottoinsieme infinito?
14. Supponi che la caratteristica di $k$ sia diversa da 2. Trova il rango delle forme quadratiche $xz - y^2$ e $xy$ nelle tre variabili $x$, $y$, $z$. Usa il rango per dimostrare che $xz - y^2$ non è prodotto di due forme lineari.
15. Un piano in $k^4$ è generato da $(1, 0, 2, 3)$ e $(0, 1, 4, 5)$. Scrivi i due vettori come righe di una matrice $2 \times 4$, numera le sue colonne da 0 a 3 e sia $p_{ij}$ il determinante delle colonne $i$ e $j$. Calcola i sei numeri $p_{ij}$ con $i < j$ e verifica che $p_{01}p_{23} - p_{02}p_{13} + p_{03}p_{12} = 0$. Come cambiano i $p_{ij}$ se scegli un'altra base del piano?
