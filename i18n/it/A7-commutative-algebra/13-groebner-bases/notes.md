---
title: Note
source: content/A7-commutative-algebra/13-groebner-bases/notes.md
source_hash: "651a1928"
translator: agent
reviewed_by: ""
---

## Storia

Nella primavera del 1964 Wolfgang Gröbner presentò una procedura per gli ideali di dimensione zero in un corso a Innsbruck. La procedura cerca una base di $k[x_1, \dots, x_n]/I$ esaminando via via i prodotti di monomi. Restava aperto quando ci si potesse fermare. La tesi del suo studente Bruno Buchberger studia questo problema [@buchberger1965]. Dimostra che bastano le coppie di generatori e dà regole per scartarne alcune. Il suo articolo del 1970 tratta ogni ideale e introduce l'S-polinomio. Dimostra che l'algoritmo termina e lo usa per decidere se un sistema di equazioni ha soluzioni [@buchberger1970]. Le basi portano il nome di Gröbner.

Due idee sono più antiche o indipendenti. A Macaulay si attribuisce il confronto tra la funzione di Hilbert di un ideale e quella dei suoi monomi direttori, nel lavoro sui sistemi modulari [@macaulay1927]. A Hironaka si attribuisce l'espressione «base standard» [@hironaka1964], che per lui indicava elementi le cui forme iniziali generano l'ideale di tutte le forme iniziali, come nel Capitolo 8. Lì si confrontano i gradi più bassi, non quelli più alti. La limitazione inferiore per il costo è attribuita a Mayr e Meyer [@mayrmeyer1982], e Hermann aveva la limitazione superiore nel 1926 [@hermann1926].

## Dove porta questo capitolo

Questo capitolo mantiene tre promesse. La dimostrazione della @prop:noeth-leading-terms in A4 è ora un algoritmo. I certificati e i radicali del Capitolo 6 non hanno più bisogno di una limitazione per la ricerca. Le intersezioni e i quozienti del Capitolo 4 si possono calcolare per ideali che non sono monomiali. Forme più rapide dell'algoritmo sono in [@coxlittleoshea2015, Capitolo 10]. G7 studia le immagini di applicazioni tra varietà, e l'eliminazione ne calcola le chiusure, come alla fine della @sec:grob-elimination.

In Mathlib [@mathlib2026] un ordine monomiale è un termine di `MonomialOrder`. È dato da un ordine lineare sugli esponenti, con elemento minimo $0$. `MonomialOrder.lex` e `MonomialOrder.degLex` sono l'ordine lessicografico e l'ordine lessicografico graduato. Il buon ordine della @prop:grob-well-ordered fa parte dei dati della struttura, nel campo `MonomialOrder.wellFoundedLT_syn`. L'esponente di $\mathrm{LM}(f)$ è `MonomialOrder.degree`, e `MonomialOrder.leadingCoeff` e `MonomialOrder.leadingTerm` danno $\mathrm{LC}(f)$ e $\mathrm{LT}(f)$. Per `MonomialOrder.degree_mul`, nel prodotto di due polinomi non nulli gli esponenti si sommano. Un passo della divisione è `MonomialOrder.reduce`, e il monomio direttore diminuisce per `MonomialOrder.degree_reduce_lt`. Il file `Mathlib/RingTheory/MvPolynomial/Groebner.lean` contiene l'algoritmo di divisione, nonostante il suo nome. Lì il @thm:grob-division è `MonomialOrder.div`, e `MonomialOrder.div_set` divide rispetto a un insieme. Il polinomio `MonomialOrder.sPolynomial` è $\mathrm{LC}(f)\,\mathrm{LC}(g)\,S(f, g)$ nella nostra notazione. Il punto 1 del @lem:grob-cancellation ha la forma `MonomialOrder.sPolynomial_decomposition`. Nella versione che abbiamo esaminato non abbiamo trovato né grevlex, né basi di Gröbner, né una forma del @thm:grob-criterion.

## Altri libri

[@coxlittleoshea2015] è l'introduzione standard, con il Capitolo 2 sulle basi di Gröbner, il Capitolo 3 sull'eliminazione e il Capitolo 10 sugli algoritmi più rapidi. [@eisenbud1995, Capitolo 15] è un capitolo sulle basi di Gröbner in un manuale di impostazione geometrica. [@dummitfoote2004, Sezione 9.6] tratta le basi di Gröbner in una sezione.
