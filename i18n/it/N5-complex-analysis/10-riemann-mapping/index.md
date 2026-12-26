---
title: Famiglie normali e teorema di rappresentazione conforme di Riemann
source: content/N5-complex-analysis/10-riemann-mapping/index.md
source_hash: "6668b252"
translator: agent
reviewed_by: ""
---

Taglia il disco unitario lungo il raggio da $-1$ a $0$. Il disco tagliato che si ottiene non ha l'aspetto del disco: ha un segmento di bordo che tocca da entrambi i lati. Eppure esiste un'applicazione olomorfa biiettiva del disco tagliato sul disco, costruita con una radice quadrata e alcune trasformazioni di Möbius. La @fig:rmt-opening mostra come questa applicazione trasforma una griglia polare. Il teorema di rappresentazione conforme di Riemann afferma che lo stesso vale per ogni regione semplicemente connessa diversa da $\mathbb{C}$. La regione può avere un bordo irregolare come un frattale, e tuttavia un'applicazione conforme la porta sul disco.

::: figure fig:rmt-opening {fig=n5-rmt-opening width=1}
(a) Il disco tagliato $U = \mathbb{D} \setminus (-1, 0]$ e le controimmagini delle circonferenze $|w| = 0.25, 0.5, 0.75, 0.9$ e di sedici raggi mediante l'applicazione di Riemann $f$ di $U$ con $f(1/2) = 0$ e $f'(1/2) > 0$. (b) Il disco con le circonferenze e i raggi.
:::

In generale nessuna formula dà l'applicazione, quindi la dimostrazione deve trovarla in altro modo. Cerca quella con la derivata massima in un punto tra le applicazioni iniettive nel disco. Un valore massimo esiste grazie a un teorema di compattezza per le funzioni olomorfe, il teorema di Montel sulle famiglie normali, che deriva dal teorema di Arzelà-Ascoli di N3. Il capitolo costruisce dapprima lo spazio delle funzioni olomorfe con la convergenza localmente uniforme, poi dimostra il teorema di Montel e il teorema di rappresentazione conforme. Si conclude con ciò che accade sul bordo, la funzione di Koebe e un'iterazione di Koebe che calcola l'applicazione.

## Obiettivi

Dopo questo capitolo potrai:

- usare la metrica della convergenza localmente uniforme sulle funzioni olomorfe di un insieme aperto, e la sua completezza;
- stabilire se una famiglia di funzioni olomorfe è localmente limitata o normale, e applicare il teorema di Montel;
- enunciare e dimostrare il teorema di rappresentazione conforme di Riemann e l'unicità dell'applicazione normalizzata;
- dimostrare che le condizioni abituali perché una regione sia semplicemente connessa sono equivalenti;
- trovare applicazioni di Riemann di semipiani, strisce, settori e regioni tagliate, e usare la funzione di Koebe;
- calcolare un'applicazione di Riemann mediante l'iterazione di Koebe, con stime per la derivata nel punto base.

## Prerequisiti

Dal Capitolo 9 servono le applicazioni conformi, le applicazioni $\varphi_a$, il lemma di Schwarz e gli automorfismi del disco (@def:conf-equivalent, @prop:conf-phi, @thm:conf-schwarz-lemma, @thm:conf-disc-automorphisms). Dal Capitolo 7 servono il teorema di Hurwitz e le sue conseguenze per le funzioni iniettive (@thm:argp-hurwitz, @cor:argp-univalent-limits, @prop:argp-univalent-derivative). Dal Capitolo 4 servono la convergenza localmente uniforme, il teorema di Weierstrass sui limiti, le stime di Cauchy, la forma generale del teorema di Cauchy e il principio del modulo massimo (@def:cif-locally-uniform, @thm:cif-weierstrass, @thm:cif-estimates, @thm:cif-general-formula, @thm:cif-maximum-modulus). Dal Capitolo 3 servono le regioni semplicemente connesse, le radici su di esse e le primitive (@def:cint-simply-connected, @cor:cint-log-simply-connected, @thm:cint-primitive-exists). Da N3 servono gli spazi metrici completi e il teorema di Arzelà-Ascoli (@def:cmpl-complete, @thm:asc-arzela-ascoli, @prop:asc-diagonal).
