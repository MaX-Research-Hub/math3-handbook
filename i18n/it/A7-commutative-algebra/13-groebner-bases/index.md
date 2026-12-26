---
title: Basi di Gröbner e algoritmo di Buchberger
source: content/A7-commutative-algebra/13-groebner-bases/index.md
source_hash: "7e3f2904"
translator: agent
reviewed_by: ""
---

Sia $I$ un ideale di $k[x_1, \dots, x_n]$, dato per generatori. Un polinomio $f$ appartiene a $I$? In una variabile, la divisione con resto risponde alla domanda: per $g \ne 0$, $f$ appartiene a $(g)$ esattamente quando $g$ lascia resto $0$. In più variabili possiamo dividere per più polinomi, uno dopo l'altro. Allora però il resto dipende dall'ordine in cui li usiamo. Nella @fig:grob-opening dividiamo $x^2y + xy^2 + y^2$ per $xy - 1$ e $y^2 - 1$ nei due ordini, e i resti $x + y + 1$ e $2x + 1$ sono diversi.

::: figure fig:grob-opening {fig=a7-grob-opening width=0.95}
Due divisioni di $x^2y + xy^2 + y^2$. A sinistra, ogni passo usa $xy - 1$ se si può, altrimenti $y^2 - 1$. A destra, ogni passo usa prima $y^2 - 1$. Ogni freccia indica il multiplo che si sottrae. L'ultima riga è il resto.
:::

Una base di Gröbner di $I$ è un insieme finito di generatori per cui il resto dipende solo da $f$ e $I$. Allora $f$ appartiene a $I$ esattamente quando il resto è $0$. Ogni ideale ha un insieme di questo tipo, e l'algoritmo di Buchberger lo trova a partire da un elenco finito qualsiasi di generatori. Una volta trovato, possiamo decidere l'appartenenza, eliminare variabili, intersecare ideali e calcolare funzioni di Hilbert, tutto con calcoli esatti.

## Obiettivi

Dopo questo capitolo saprai:

- confrontare monomi negli ordini lessicografico, lessicografico graduato e lessicografico inverso graduato, e determinare i termini direttori;
- dividere un polinomio per un elenco di polinomi in più variabili;
- dimostrare che ogni ideale ha una base di Gröbner e usarla per decidere l'appartenenza;
- enunciare e dimostrare il criterio di Buchberger, ed eseguire il suo algoritmo a mano e con un programma;
- calcolare la base di Gröbner ridotta, che è unica, e decidere così se due ideali sono uguali;
- eliminare variabili e trovare equazioni di una curva data da polinomi in un parametro;
- calcolare funzioni di Hilbert e intersezioni di ideali, e decidere l'appartenenza a un radicale.

## Prerequisiti

Da A4, Capitolo 11, servono gli [[monomial-ideal|ideali monomiali]], il lemma di Dickson e il fatto che $k[x_1, \dots, x_n]$ è noetheriano. Da questo volume servono il trucco di Rabinowitsch e i certificati (Capitolo 6) e la [[hilbert-function|funzione di Hilbert]] (Capitolo 9).
