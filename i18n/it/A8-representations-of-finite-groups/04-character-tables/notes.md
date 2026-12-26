---
title: Note
source: content/A8-representations-of-finite-groups/04-character-tables/notes.md
source_hash: "9f2ac98e"
translator: agent
reviewed_by: ""
---

## Storia

Frobenius scrisse le prime tabelle dei caratteri nel suo articolo del 1896 [@frobenius1896b]. Trovò i caratteri dalle costanti di classe $a_{ijk}$, leggendo all'inverso il @thm:ctab-class-constants, e diede le tabelle dei gruppi di rotazione del tetraedro, dell'ottaedro e dell'icosaedro. In effetti risolse le equazioni $\omega(z_i)\omega(z_j) = \sum_k a_{ijk}\omega(z_k)$, che è il metodo della @sec:ctab-dixon. Burnside fece di questo metodo uno strumento standard nella seconda edizione del suo libro [@burnside1911], con le matrici di classe della @sec:ctab-dixon e molte tabelle di gruppi piccoli. Dixon ne fece un programma nel 1967 [@dixon1967]. Lavorò modulo un primo per evitare errori di arrotondamento e ricavò i valori complessi dai valori modulo $p$, come nell'@alg:ctab-dixon. Schneider rese poi il metodo più veloce con una scelta migliore delle matrici di classe, e i sistemi di calcolo algebrico usano ancora il metodo di Burnside e Dixon.

Le tabelle dei gruppi più grandi richiedono più teoria, gran parte della quale nei Capitoli 5-7. L'Atlante dei gruppi finiti, pubblicato da Conway, Curtis, Norton, Parker e Wilson nel 1985, dà le tabelle dei gruppi semplici sporadici e di molti altri gruppi semplici. Stampa le applicazioni delle potenze della @sec:ctab-limits accanto a ogni tabella, poiché le righe non le determinano.

## Dove porta questo capitolo

Il Capitolo 5 costruisce nuovi caratteri per induzione dai sottogruppi, e questo dà la maggior parte delle righe delle tabelle dei gruppi più grandi. Il Capitolo 7 dimostra che $\chi(1)$ divide $|G|$, il fatto che l'@alg:ctab-check verifica, e usa le costanti di classe della @sec:ctab-class-algebra per dimostrare il teorema di Burnside sui gruppi di ordine $p^aq^b$. Il Capitolo 8 trova la tabella di $S_n$, le cui colonne sono i tipi di ciclo. I nuclei della @sec:ctab-kernels tornano nella teoria dei gruppi finiti di A15, per esempio nel teorema di Frobenius sul nucleo. All'interno di questo libro, la tabella permette di leggere i fatti di A3: l'equazione delle classi (@thm:act-class-equation), la semplicità di $A_5$ (@thm:alt-a5-simple), il gruppo abeliano $G/G'$ (@thm:fab-structure) e la risolubilità (@prop:solv-composition).

In Mathlib [@mathlib2026], le classi di coniugio sono `ConjClasses G`, e la @prop:ctab-commuting-pairs è `card_comm_eq_card_conjClasses_mul_card`, usata nell'@exr:ctab-lean-commuting. L'equazione delle classi, le cui colonne danno i termini nella @sec:ctab-columns, è `Group.nat_card_center_add_sum_card_noncenter_eq_card`. Il gruppo $A_5$ è `alternatingGroup (Fin 5)`, e la sua semplicità è `alternatingGroup.isSimpleGroup_five`. La tabella del @thm:ctab-a5 non è in Mathlib, e nemmeno il @thm:ctab-column-orthogonality, il @thm:ctab-normal-subgroups e il @thm:ctab-class-constants.

## Altri libri

[@serre1977, Capitolo 5] dà le tabelle dei gruppi ciclici e diedrali, di $A_4$ e $S_4$, e del gruppo del cubo in forma breve. [@fultonharris1991, Lezioni 2 e 3] trova le tabelle di $S_4$, $A_4$, $S_5$ e $A_5$ con molte figure e con i quadrati simmetrico ed esterno. [@jamesliebeck2001, Capitoli 16-18 e 25-27] contiene le tabelle più sviluppate, tra cui quelle dei gruppi di ordine $pq$, di alcuni $p$-gruppi e del gruppo semplice di ordine $168$. Il suo Capitolo 17 legge dalla tabella i sottogruppi normali e i sollevamenti. [@isaacs1976, Capitoli 2 e 3] dimostra i risultati della @sec:ctab-kernels e della @sec:ctab-class-algebra per ogni gruppo finito, con le costanti di classe e l'integralità del Capitolo 7.
