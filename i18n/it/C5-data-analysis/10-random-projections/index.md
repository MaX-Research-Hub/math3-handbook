---
title: Proiezioni casuali e lemma di Johnson-Lindenstrauss
source: content/C5-data-analysis/10-random-projections/index.md
source_hash: "abee984d"
translator: agent
reviewed_by: ""
---

La @fig:jll-opening prende le 1797 cifre scritte a mano del Capitolo 1 come bitmap di 32 per 32 pixel, cioè punti di $\mathbb{R}^{1024}$ [@alpaydin1998]. Una matrice di numeri normali casuali li manda in $\mathbb{R}^k$, con $k$ molto minore di 1024.

::: figure fig:jll-opening {fig=c5-jll-opening width=0.95}
Le 1797 bitmap come punti di $\mathbb{R}^{1024}$, mandate in $\mathbb{R}^k$ da $x \mapsto Gx/\sqrt{k}$ con una matrice $G$ di numeri normali standard indipendenti (seme 10). Ogni riquadro è un istogramma del rapporto tra la distanza al quadrato dopo l'applicazione e la distanza al quadrato prima di essa, per 2000 coppie casuali di bitmap (seme 12). Nell'ordine $k = 10$, $40$ e $160$. Le deviazioni standard dei rapporti sono 0.399, 0.218 e 0.119, vicine a $\sqrt{2/k} = 0.447$, $0.224$ e $0.112$.
:::

L'applicazione non guarda i dati, eppure i rapporti si raggruppano intorno a 1, sempre più vicini al crescere di $k$. Con $k = 160$ tutti i 2000 rapporti sono compresi tra 0.673 e 1.515.

Questo capitolo spiega perché, con il lemma di Johnson e Lindenstrauss. Un'applicazione casuale in $O(\varepsilon^{-2} \log n)$ dimensioni conserva tutte le distanze al quadrato di $n$ punti entro i fattori $1 \pm \varepsilon$, qualunque sia la dimensione $d$. Lo stesso ragionamento porta ai minimi quadrati su uno sketch e spiega la SVD randomizzata di C3.

I programmi sono in `examples/C5/sketch/`.

## Obiettivi

Dopo questo capitolo potrai:

- proiettare dati con matrici gaussiane e di segni, e misurare la distorsione di tutte le distanze a coppie;
- definire variabili aleatorie sub-gaussiane, e dimostrare la loro stima della coda e la stima per le loro somme pesate;
- dimostrare la stima della coda della media chi-quadrato e il lemma di Johnson-Lindenstrauss, e calcolare il suo numero di righe;
- costruire una rete della sfera, e dimostrare che $O(d/\varepsilon^2)$ righe casuali immergono un sottospazio di dimensione $d$;
- risolvere i minimi quadrati su uno sketch, e stimarne il residuo;
- leggere la SVD randomizzata di C3 come una proiezione casuale, e confrontare le proiezioni casuali con le componenti principali per i primi vicini.

## Prerequisiti

Da P1 servono la [[moment-generating-function|funzione generatrice dei momenti]] (@def:mgf, @prop:mgf-normal, @thm:mgf-sum-independent), la disuguaglianza di Markov e la maggiorazione di Chernoff (@thm:markov-inequality, @thm:chernoff-bound), la disuguaglianza di Boole (@thm:union-bound), e il lemma e la disuguaglianza di Hoeffding (@lem:lln-hoeffding-lemma, @thm:hoeffding). Servono anche la [[standard-normal-distribution|distribuzione normale standard]] e le sue applicazioni affini (@thm:normal-affine). Da P2 servono la [[chi-squared-distribution|distribuzione chi-quadrato]] e la sua funzione generatrice dei momenti (@prop:sdist-chi-squared-mgf). Da N3 servono le [[epsilon-net|reti]] (@def:cpt-epsilon-net). Da A1 servono i [[least-squares-solution|minimi quadrati]] (@thm:normal-equations, @thm:least-squares-qr), i [[singular-value|valori singolari]], il teorema di Rayleigh (@thm:rayleigh) e il [[condition-number|numero di condizionamento]] (@def:condition-number). Da C1 serve il [[preconditioner|precondizionatore]] (@def:itm-preconditioner), e da C3 la [[randomized-svd|SVD randomizzata]] (@alg:svdc-randomized, @prop:svdc-randomized). Dal Capitolo 1 di questo volume servono le distanze al quadrato e la matrice di Gram (@def:dmx-gram, @thm:dmx-gram-distance), e dal Capitolo 3 i [[principal-score|punteggi principali]] e la migliore approssimazione di basso rango (@def:eym-scores, @thm:eym-mirsky-approximation).
