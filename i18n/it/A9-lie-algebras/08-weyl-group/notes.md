---
title: Note
source: content/A9-lie-algebras/08-weyl-group/notes.md
source_hash: "b903c8ac"
translator: agent
reviewed_by: ""
---

## Storia

I prodotti delle riflessioni semplici sono venuti prima del gruppo. Killing e Cartan li usarono intorno al 1890, ma non come elementi di un gruppo [@armstrong2009, Sezione 2.6]. Weyl fece del gruppo stesso uno strumento nei suoi articoli del 1925 e 1926 sulle rappresentazioni dei gruppi semisemplici [@weyl1925], e il gruppo porta il suo nome. Hawkins segue questa storia in dettaglio [@hawkins2000].

Coxeter trovò tutti i gruppi finiti generati da riflessioni [@coxeter1934]. Non tutti derivano da sistemi di radici: l'@exr:wgrp-reflection-groups dà la condizione. Coxeter calcolò poi gli ordini e gli autovalori dei prodotti $s_1s_2\cdots s_\ell$, e il numero $h_W$ porta il suo nome grazie a questo lavoro. Bourbaki fece della proprietà di scambio il punto di partenza della teoria [@bourbaki1968]. Il libro di Humphreys [@humphreys1990] è l'introduzione standard, con i gruppi di riflessioni finiti per primi e la teoria generale in seguito.

## Dove porta questo capitolo

Il Capitolo 9 classifica i sistemi di radici irriducibili. Usa il fatto che due basi di $\Phi$ differiscono per un elemento di $W$, cosicché gli interi $\langle\alpha_i, \alpha_j\rangle$ non dipendono dalla base. Nel Capitolo 11 il gruppo agisce sui pesi di un modulo, e la camera fondamentale chiusa contiene un peso di ciascuna orbita. Nel Capitolo 12 il carattere di un modulo irriducibile è un quoziente di due somme su $W$ con i segni $(-1)^{\ell(w)}$.

In Mathlib [@mathlib2026] il gruppo di Weyl di un accoppiamento di radici è `RootPairing.weylGroup`, un sottogruppo degli automorfismi dell'accoppiamento. La sua azione sulle radici è `RootPairing.weylGroup_apply_root`. Le presentazioni della forma del @thm:wgrp-presentation sono `CoxeterSystem`, con la lunghezza e le inversioni di un elemento. I numeri $m_{ij}$ di $E_8$ sono la matrice `CoxeterMatrix.E₈`. Non sono ancora in Mathlib il fatto che $W$ ha questa presentazione, il fatto che agisce liberamente e transitivamente sulle basi, e i numeri di Coxeter.

## Altri libri

[@humphreys1972, Capitolo III] dimostra i risultati delle Sezioni 8.3-8.5 per i sistemi di radici in poche pagine. [@humphreys1990, Capitolo 1] li dimostra per tutti i gruppi di riflessione finiti, con l'esposizione, e il suo Capitolo 3 tratta i gradi e i prodotti delle riflessioni semplici. [@armstrong2009, Capitolo 2] è una panoramica con molte immagini, ed è liberamente consultabile.
