---
title: Calcolo dei gruppi di Galois
source: content/A5-galois-theory/10-computing-galois-groups/index.md
source_hash: "255da3a1"
translator: agent
reviewed_by: ""
---

Il teorema fondamentale trasforma domande sui campi in domande su un gruppo. Per usarlo, dobbiamo conoscere il gruppo. Per $x^3 - 2$ e $x^4 - 2$ il Capitolo 6 lo ha trovato a mano, dalle radici esplicite. Per la maggior parte dei polinomi le radici non hanno una formula di questo tipo, e servono altri strumenti. Questo capitolo ne dà tre.

Il primo strumento è il discriminante. È il quadrato del prodotto delle differenze delle radici, e appartiene al campo base. È un quadrato in quel campo esattamente quando il gruppo contiene solo permutazioni pari. Per un polinomio di terzo grado questo decide tutto. Per il quarto grado serve anche un secondo polinomio, la risolvente cubica, le cui radici sono i tre valori $\alpha_1\alpha_2 + \alpha_3\alpha_4$.

Il secondo strumento è la riduzione modulo primi. Scomponiamo $x^5 - 4x + 2$ modulo i primi 200 numeri primi e contiamo quante volte compare ciascuno schema di gradi (@fig:cgal-opening). Le proporzioni si avvicinano a quelle dei tipi di ciclo in $S_5$. Il teorema di Dedekind spiega perché ogni schema è il tipo di ciclo di un elemento del gruppo, e il teorema di Chebotarev spiega le proporzioni.

::: figure fig:cgal-opening {fig=a5-cgal-opening width=0.95}
I gradi dei fattori di $x^5 - 4x + 2$ modulo i primi 200 numeri primi, escluso $p = 2$, che divide il discriminante. Barre piene: la quota dei 199 primi con ciascuno schema, da $1^5$ (cinque fattori lineari) a $5$ (irriducibile). Barre tratteggiate: la quota delle permutazioni in $S_5$ con quel tipo di ciclo.
:::

Il terzo strumento è la risolvente generale. Un polinomio nelle radici fissato da un sottogruppo $H$ di $S_n$ dà una risolvente, e una sua radice razionale semplice indica che il gruppo è contenuto in un coniugato di $H$. Per i polinomi di quinto grado la risolvente di grado 6 separa i gruppi risolubili da $A_5$ e $S_5$.

Il capitolo si chiude con la domanda opposta. Dato un gruppo finito $G$, esiste un polinomio su $\mathbb{Q}$ con gruppo $G$? È il problema inverso di Galois. Dimostriamo che la risposta è sì per ogni gruppo abeliano, con i campi ciclotomici del Capitolo 7, e facciamo il punto su ciò che si conosce oltre.

In tutto il capitolo il campo base ha caratteristica 0, e per lo più è $\mathbb{Q}$. Un polinomio $f$ di grado $n$ ha radici $\alpha_1, \dots, \alpha_n$ in un campo di spezzamento $L$, e $G = \operatorname{Gal}(f)$ vi agisce come sottogruppo di $S_n$ (@def:ftgt-poly-group). Scriviamo $C_n$ per il gruppo ciclico di ordine $n$.

## Obiettivi

Dopo questo capitolo saprai:

- calcolare il discriminante di un polinomio dalle sue radici, dal risultante di $f$ e $f'$, oppure con la formula per un polinomio di terzo grado;
- stabilire se il gruppo di un polinomio irriducibile di terzo grado è $A_3$ o $S_3$;
- determinare il gruppo di un polinomio irriducibile di quarto grado tra $S_4$, $A_4$, $D_4$, $C_4$ e $V_4$ con la risolvente cubica e il discriminante;
- leggere gli elementi del gruppo dai fattori di $f$ modulo primi, e dimostrare così che $G = S_n$;
- indovinare il gruppo dalle statistiche dei schema di scomposizione, e spiegare perché una congettura non è una dimostrazione;
- costruire una risolvente per un sottogruppo di $S_n$ e usare la risolvente di sesto grado di un polinomio di quinto grado;
- realizzare ogni gruppo abeliano finito come gruppo di Galois su $\mathbb{Q}$.

## Prerequisiti

Dal Capitolo 6 servono il [[galois-group-of-polynomial|gruppo di Galois di un polinomio]], il fatto che un polinomio irriducibile ha gruppo transitivo (@prop:ftgt-transitive) e il teorema fondamentale (@thm:ftgt-fundamental). Dal Capitolo 2 servono i [[symmetric-polynomial|polinomi simmetrici]] (@cor:splf-symmetric-roots) e il [[resultant|risultante]] (@def:splf-resultant). Dal Capitolo 5 servono l'[[frobenius-automorphism|automorfismo di Frobenius]] e le sue orbite sulle radici di un polinomio (@prop:ffld-conjugates), e dal Capitolo 7 i campi ciclotomici (@thm:cycl-galois-group). Da A3 servono il [[cycle-type|tipo di ciclo]] di una permutazione (@def:alt-cycle-type), il [[alternating-group|gruppo alternato]] (@def:alt-alternating-group), il [[dihedral-group|gruppo diedrale]] e il [[klein-four-group|gruppo di Klein]]. Dal Capitolo 8 servono la soluzione dell'equazione di terzo grado (@thm:kumm-cubic), il criterio di Galois (@thm:kumm-criterion) e il gruppo di $x^5 - 2$ (@prop:kumm-x5-minus-2). Da A3 servono anche il terzo teorema di Sylow (@thm:syl-third), la struttura dei gruppi abeliani finiti (@thm:fab-structure) e le classi di coniugio di $S_n$ (@thm:alt-conjugacy). Da A4 servono la [[reduction-mod-p|riduzione modulo un primo]] (@def:irrt-reduction), il lemma di Gauss (@thm:pring-gauss-lemma) e il @cor:rcrt-f1.
