---
title: Induzione e reciprocità di Frobenius
source: content/A8-representations-of-finite-groups/05-induction-reciprocity/index.md
source_hash: "71bbf236"
translator: agent
reviewed_by: ""
---

Il gruppo $S_3$ permuta i tre vertici $1, 2, 3$ di un triangolo. Il sottogruppo $H = \{1, (1\ 2)\}$, una copia di $C_2$, fissa il vertice $3$. Due elementi $g$ e $g'$ mandano $3$ sullo stesso vertice esattamente quando $gH = g'H$. Quindi i vertici corrispondono alle tre classi laterali sinistre $H$, $(1\ 3)H$ e $(2\ 3)H$, e $S_3$ permuta le classi laterali come permuta i vertici (@fig:indr-opening). La rappresentazione di permutazione su $\mathbb{C}^3$ è costruita dalla rappresentazione banale di $H$, una copia per ogni classe laterale. Una rappresentazione di grado $1$ di un gruppo di ordine $2$ dà una rappresentazione di grado $3$ di un gruppo di ordine $6$. Ogni rappresentazione di un sottogruppo può crescere in questo modo? E qual è il carattere del risultato?

::: figure fig:indr-opening {fig=a8-indr-opening width=0.95}
A sinistra: il triangolo con i vertici $1, 2, 3$, e la classe laterale di $H = \{1, (1\ 2)\}$ che manda $3$ su ciascun vertice. A destra: l'azione di $(1\ 3)$ e di $(1\ 2\ 3)$ sulle tre classi laterali, che coincide con la loro azione sui vertici. Sotto ogni elemento è indicato il numero di classi laterali che esso fissa.
:::

In questo capitolo costruiamo la rappresentazione indotta di A6 in coordinate e calcoliamo il suo carattere senza matrici. La reciprocità di Frobenius afferma allora che induzione e restrizione sono aggiunte rispetto al prodotto scalare dei caratteri. Grazie a essa, un carattere indotto da un sottogruppo piccolo si scompone con pochi prodotti scalari. I caratteri di permutazione sono indotti dal carattere banale, e la norma di uno di essi conta le orbite sulle coppie di punti. L'induzione fornisce le tabelle di $A_4$, $S_4$, dei gruppi diedrali e del gruppo $F_{20}$ di ordine $20$. I teoremi di Artin e Brauer mostrano che ogni carattere deriva da caratteri di sottogruppi piccoli. Un pacchetto Go calcola caratteri indotti, caratteri di permutazione e ranghi.

## Obiettivi

Dopo questo capitolo saprai:

- restringere una rappresentazione e il suo carattere a un sottogruppo;
- scrivere le matrici a blocchi di una rappresentazione indotta e calcolare un carattere indotto mediante la formula di Frobenius;
- usare la reciprocità di Frobenius per scomporre un carattere indotto e limitare i gradi dei caratteri irriducibili;
- calcolare un carattere di permutazione e il rango di un'azione, e riconoscere con i caratteri un'azione doppiamente transitiva;
- costruire tabelle di caratteri inducendo da sottogruppi abeliani;
- enunciare i teoremi di induzione di Artin e Brauer, e dimostrare il teorema di Artin.

## Prerequisiti

Dal Capitolo 1 servono le rappresentazioni (@def:rgal-representation), le rappresentazioni di permutazione e regolare (@def:rgal-permutation, @def:rgal-regular) e i caratteri lineari (@def:rgal-linear-character). Dal Capitolo 3 servono i caratteri (@def:chor-character), il prodotto scalare delle funzioni di classe (@def:chor-inner-product), le relazioni di ortogonalità (@thm:chor-orthogonality), il criterio $\langle \chi, \chi \rangle = 1$ (@thm:chor-irreducibility), l'identità $\dim \operatorname{Hom}_G(V, W) = \langle \chi_V, \chi_W \rangle$ (@prop:chor-hom-dim) e i caratteri virtuali (@def:chor-virtual). Da A6 servono il [[induced-module|modulo indotto]] e la reciprocità di Frobenius per i moduli (Capitolo 6). Da A3 servono le [[coset|classi laterali]] (Capitolo 2), le [[group-action|azioni di gruppo]], il teorema orbita-stabilizzatore e il [[burnside-lemma|lemma di Burnside]] (Capitolo 4), e i teoremi di Sylow (Capitolo 5).
