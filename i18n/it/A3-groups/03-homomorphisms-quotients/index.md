---
title: Omomorfismi, sottogruppi normali e quozienti
source: content/A3-groups/03-homomorphisms-quotients/index.md
source_hash: "06f673b1"
translator: agent
reviewed_by: ""
---

Ordina le righe e le colonne della tabella di $D_4$ secondo le coppie $\{e, r^2\}$, $\{r, r^3\}$, $\{s, r^2 s\}$ e $\{rs, r^3 s\}$, e colora ogni casella con il colore della sua coppia. La tabella si divide in sedici blocchi di $2 \times 2$ e ogni blocco ha un solo colore (@fig:hom-opening). I blocchi si moltiplicano tra loro e le quattro coppie formano un gruppo di ordine 4 con la sua tabella. Questo è un gruppo quoziente: $D_4$ diviso per il suo centro.

::: figure fig:hom-opening {fig=a3-hom-opening width=0.95}
A sinistra: la tabella di $D_4$, con le righe e le colonne ordinate secondo le classi laterali del centro $Z = \{e, r^2\}$ e ogni casella colorata secondo la sua classe laterale. Ogni blocco $2 \times 2$ ha un solo colore. A destra: la tabella delle quattro classi laterali $Z$, $rZ$, $sZ$ e $rsZ$ negli stessi colori, la tabella del gruppo di Klein a quattro elementi.
:::

Non ogni sottogruppo si può dividere in questo modo. Per il sottogruppo $\langle (1\ 2) \rangle$ di $S_3$ i blocchi sono misti e il prodotto di due classi laterali non è una classe laterale. I sottogruppi che funzionano sono i sottogruppi normali, che sono esattamente i nuclei degli omomorfismi, cioè le applicazioni tra gruppi che rispettano i prodotti. Il primo teorema di isomorfismo afferma che un omomorfismo è la composizione di un'applicazione quoziente e di un isomorfismo. Esso identifica $\mathbb{R}/\mathbb{Z}$ con la circonferenza, $\mathrm{GL}_n(\mathbb{R})/\mathrm{SL}_n(\mathbb{R})$ con i reali non nulli e $S_n/A_n$ con $\{1, -1\}$.

Il capitolo definisce gli omomorfismi con i loro nuclei e le loro immagini, poi gli automorfismi, il coniugio e il centro. Definisce i sottogruppi normali e i gruppi quoziente, dimostra i tre teoremi di isomorfismo e il teorema di corrispondenza, e conclude con il sottogruppo dei commutatori, il più piccolo sottogruppo normale con quoziente abeliano. Due brevi programmi verificano la normalità e costruiscono la tabella di un quoziente.

## Obiettivi

Dopo questo capitolo saprai:

- stabilire se un'applicazione tra gruppi è un omomorfismo e determinarne il nucleo e l'immagine;
- calcolare i gruppi degli automorfismi di gruppi piccoli, i coniugati e il centro;
- verificare la normalità di un sottogruppo, a mano o a partire da generatori;
- costruire il quoziente $G/N$ e la sua tabella e identificarlo con un gruppo noto tramite il primo teorema di isomorfismo;
- usare il secondo e il terzo teorema di isomorfismo e il teorema di corrispondenza per trovare quozienti e relativi sottogruppi;
- calcolare i sottogruppi dei commutatori e le abelianizzazioni di gruppi piccoli.

## Prerequisiti

Da F1 servono [[equivalence-relation|relazioni di equivalenza]], [[quotient-set|insiemi quoziente]] e funzioni definite su di essi (Capitolo 6), e [[residue-class|classi di resto]] (Capitolo 9). Da A1 servono [[kernel|nuclei]] e [[image|immagini]] di applicazioni lineari (Capitolo 6), il [[determinant|determinante]] e il [[permutation-sign|segno di una permutazione]] (Capitolo 7). Dai Capitoli 1 e 2 servono [[group|gruppi]], [[group-isomorphism|isomorfismi]], [[subgroup|sottogruppi]], [[subgroup-coset|classi laterali sinistre]] e il teorema di Lagrange.
