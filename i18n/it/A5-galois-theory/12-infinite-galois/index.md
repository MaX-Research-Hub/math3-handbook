---
title: Teoria di Galois infinita
source: content/A5-galois-theory/12-infinite-galois/index.md
source_hash: "6d0284cf"
translator: agent
reviewed_by: ""
---

Il Capitolo 5 ha trovato un campo $\mathbb{F}_{p^n}$ per ogni $n$, con $\mathbb{F}_{p^m} \subseteq \mathbb{F}_{p^n}$ esattamente quando $m \mid n$. Mettendo insieme tutti questi campi si ottiene un campo $\overline{\mathbb{F}}_p$ di grado infinito su $\mathbb{F}_p$. Ogni suo automorfismo si restringe a una potenza $\operatorname{Fr}^{a_n}$ del Frobenius su ogni $\mathbb{F}_{p^n}$. Gli esponenti $a_n \in \mathbb{Z}/n$ devono coincidere ogni volta che un livello è contenuto in un altro.

Per $n \mid 24$ i campi formano il reticolo della @fig:igal-opening. Il gruppo degli automorfismi non è $\mathbb{Z}$, le potenze del Frobenius. È un gruppo più grande, il gruppo $\widehat{\mathbb{Z}}$ delle successioni compatibili, e non è numerabile. Uno dei suoi elementi è l'identità su $\mathbb{F}_{p^{2^j}}$ per ogni $j$, e il Frobenius su $\mathbb{F}_{p^m}$ per ogni $m$ dispari.

::: figure fig:igal-opening {fig=a5-igal-opening width=0.95}
I sottocampi $\mathbb{F}_{p^n}$ di $\overline{\mathbb{F}}_p$ per i divisori $n$ di 24, uniti quando un campo è contenuto nel successivo con grado primo. L'altezza di ogni campo cresce con $n$. Brevi tratti tratteggiati escono dal reticolo verso $\mathbb{F}_{p^9}$, $\mathbb{F}_{p^{16}}$, $\mathbb{F}_{p^{18}}$, $\mathbb{F}_{p^{36}}$, $\mathbb{F}_{p^{48}}$, $\mathbb{F}_{p^{72}}$ e il resto di $\overline{\mathbb{F}}_p$. I gradi sui segmenti sono 2 e 3.
:::

Il capitolo costruisce prima $\overline{\mathbb{F}}_p$ e ne determina gli automorfismi. Poi definisce i limiti inversi e i gruppi profiniti, di cui $\widehat{\mathbb{Z}}$ e gli interi $p$-adici $\mathbb{Z}_p$ sono i primi esempi. Ogni estensione di Galois, finita o no, ha un gruppo di Galois profinito. La topologia di Krull su questo gruppo stabilisce quali sottogruppi corrispondono a campi. Il teorema fondamentale di Krull mette in corrispondenza i sottogruppi chiusi con i campi intermedi.

Due famiglie su $\mathbb{Q}$ mostrano il teorema all'opera. Le radici dell'unità di ordine potenza di $p$ danno il gruppo $\mathbb{Z}_p^\times$, e tutte le radici dell'unità danno $\widehat{\mathbb{Z}}^\times$. Le radici quadrate di tutti i primi danno il prodotto di una quantità numerabile di copie di $\mathbb{Z}/2$. I suoi sottogruppi di indice 2 sono una quantità non numerabile, ma i campi quadratici sono solo una quantità numerabile. L'ultima sezione introduce il gruppo di Galois assoluto $G_K$, che i libri di teoria dei numeri studiano.

## Obiettivi

Dopo questo capitolo saprai:

- costruire $\overline{\mathbb{F}}_p$ come unione di campi finiti, e contare i polinomi irriducibili di ogni grado su $\mathbb{F}_p$;
- calcolare con successioni compatibili in $\widehat{\mathbb{Z}}$ e $\mathbb{Z}_p$, e trovare un elemento di $\widehat{\mathbb{Z}}$ che non è un intero;
- identificare $\operatorname{Gal}(\overline{\mathbb{F}}_p/\mathbb{F}_p)$ con $\widehat{\mathbb{Z}}$, con il Frobenius come generatore topologico;
- scrivere un gruppo di Galois infinito come limite inverso di gruppi finiti, e stabilire se un sottogruppo è aperto o chiuso nella topologia di Krull;
- enunciare il teorema fondamentale per le estensioni di Galois infinite, e trovare il campo fisso di un sottogruppo e la chiusura di un sottogruppo;
- descrivere $\operatorname{Gal}(\mathbb{Q}(\zeta_{p^\infty})/\mathbb{Q})$ come $\mathbb{Z}_p^\times$ e $\operatorname{Gal}(\mathbb{Q}^{\mathrm{ab}}/\mathbb{Q})$ come $\widehat{\mathbb{Z}}^\times$;
- spiegare perché $\operatorname{Gal}(\mathbb{Q}(\sqrt 2, \sqrt 3, \sqrt 5, \dots)/\mathbb{Q})$ ha sottogruppi di indice 2 che fissano solo $\mathbb{Q}$.

## Prerequisiti

Dal Capitolo 5 servono i campi finiti, i loro sottocampi (@thm:ffld-subfields) e l'[[frobenius-automorphism|automorfismo di Frobenius]] (@thm:ffld-galois-cyclic). Dal Capitolo 6 servono il [[galois-group|gruppo di Galois]], le [[galois-extension|estensioni di Galois]] (@thm:ftgt-galois-equiv) e il [[galois-correspondence|teorema fondamentale]] (@thm:ftgt-fundamental). Dal Capitolo 7 servono i [[cyclotomic-field|campi ciclotomici]] (@thm:cycl-galois-group) e il [[kronecker-weber-theorem|teorema di Kronecker-Weber]]. Dal Capitolo 2 servono l'estensione degli isomorfismi ai campi di spezzamento (@thm:splf-extension) e l'unicità dei campi di spezzamento (@thm:splf-uniqueness). Dal Capitolo 11 serve la [[algebraic-closure|chiusura algebrica]] (@thm:aclo-existence, @thm:aclo-uniqueness), anche se la @sec:igal-closure-fp costruisce $\overline{\mathbb{F}}_p$ esplicitamente. Da A3 serve la struttura di $(\mathbb{Z}/p^k)^\times$ (@prop:fab-units-structure), e da A4 serve il [[chinese-remainder-theorem|teorema cinese dei resti]] (@cor:rcrt-f1). Da F1 servono gli insiemi [[countable-set|numerabili]] e [[uncountable-set|non numerabili]] (@thm:cantor-diagonal). Da A2 servono il [[zorns-lemma|lemma di Zorn]] e l'esistenza di una base (@thm:fld-basis-exists), in un'osservazione della @sec:igal-krull e nella @sec:igal-square-roots.
