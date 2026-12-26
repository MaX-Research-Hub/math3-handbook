---
title: Il teorema di struttura in azione
source: content/A6-modules/04-pid-modules-at-work/index.md
source_hash: "2dd5da2e"
translator: agent
reviewed_by: ""
---

A4 ha dimostrato che ogni modulo finitamente generato su un dominio a ideali principali è una somma diretta di moduli ciclici, e che la forma normale di Smith trova gli addendi. Questo capitolo usa il teorema. Lavora a mano con matrici a coefficienti interi e polinomi, con gruppi abeliani dati da relazioni, e con sottogruppi di $\mathbb{Z}^n$ e sistemi a coefficienti interi. Lavora anche sul gruppo critico di un grafo, sulle forme razionale e di Jordan e sulle ricorrenze lineari. L'ultima sezione mostra dove il teorema si ferma. La @fig:pidm-opening mostra il primo calcolo: sei mosse elementari portano $\operatorname{diag}(2, 4, 6)$ alla sua forma normale di Smith.

::: figure fig:pidm-opening {fig=a6-pidm-opening width=0.95}
Le sei mosse che portano $\operatorname{diag}(2, 4, 6)$ alla sua forma normale di Smith $\operatorname{diag}(2, 2, 12)$. Ogni freccia è etichettata con la mossa corrispondente: una mossa sulle righe moltiplica a sinistra, una mossa sulle colonne moltiplica a destra. Il massimo comune divisore dei minori $2 \times 2$ è $4$ sia prima sia dopo, e il determinante cambia solo di segno.
:::

## Obiettivi

Dopo questo capitolo saprai:

- ridurre a mano una matrice a coefficienti interi o polinomici alla forma normale di Smith, registrare $P$ e $Q$ e verificare il risultato con i minori;
- trovare il gruppo abeliano dato da generatori e relazioni e contare i gruppi abeliani di un dato ordine e i loro elementi di ciascun ordine;
- calcolare la forma normale di Hermite di una matrice a coefficienti interi, decidere se due matrici generano lo stesso sottogruppo di $\mathbb{Z}^n$ e trovare tutte le soluzioni intere di $Ax = b$;
- calcolare il gruppo critico di un grafo, giocare con i gettoni e verificare se una configurazione è ricorrente;
- leggere la forma razionale e quella di Jordan di una matrice dalla forma normale di Smith di $xI - A$ e decidere se due matrici sono simili;
- risolvere ricorrenze lineari ed equazioni differenziali lineari con radici multiple;
- dare esempi di moduli che non sono somme dirette di moduli ciclici.

## Prerequisiti

Da A4, Capitolo 9 ti servono la [[smith-normal-form|forma normale di Smith]] (@thm:snf-smith, @alg:snf-smith), la sua verifica tramite i minori (@prop:snf-minors), il teorema di struttura (@thm:snf-structure) e i sottogruppi di $\mathbb{Z}^2$ (@prop:snf-sublattice-count). Da A4, Capitolo 10 ti servono il [[module-of-operator|modulo di un operatore]], i [[invariant-factors|fattori invarianti]] e le forme razionale e di Jordan (@thm:canf-rational, @thm:canf-jordan, @thm:canf-similarity). Da A3, Capitolo 8 ti servono i gruppi abeliani finitamente generati e l'indice di un sottogruppo come determinante (@prop:fab-index-det). Da A1 ti servono il [[graph-laplacian|laplaciano di un grafo]] (@def:graph-laplacian), le ricorrenze lineari (@prop:eig-recurrence) e l'[[matrix-exponential|esponenziale di una matrice]] (@thm:linear-ode), e da A2 la scomposizione primaria (@thm:minp-primary-decomposition) e le funzioni di un blocco di Jordan (@prop:jor-power). Dal Capitolo 3 ti servono i moduli proiettivi e l'ideale $(2, 1 + \sqrt{-5})$ (@thm:proj-ideal-not-free).
