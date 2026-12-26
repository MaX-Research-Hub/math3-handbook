---
title: Caratteri cuspidali e campi finiti
source: content/A8-representations-of-finite-groups/06-mackey-theory/07-mck-link-a5.md
source_hash: "f762a87c"
translator: agent
reviewed_by: ""
---

## Caratteri cuspidali e campi finiti {#sec:mck-a5-link link=A5}

Questa sezione collega il capitolo ad A5, e il resto del libro non ne dipende.

A5, Capitolo 5, dimostra che per ogni $q$ esiste un campo $E$ con $q^2$ elementi che contiene $F$. Dimostra inoltre che $E^{\times}$ è ciclico di ordine $q^2 - 1$ e che l'applicazione di Frobenius $x \mapsto x^q$ genera gli automorfismi di $E$ su $F$. La Sezione 6.6 ha incontrato questo campo all'interno di $G$: una matrice ellittica è un elemento di $E^{\times} \setminus F^{\times}$, che agisce su $E \cong F^2$. Due elementi di questo tipo sono coniugati in $G$ esattamente quando sono uguali o scambiati da $x \mapsto x^q$. Il **toro ellittico** $E^{\times} \subseteq G$ svolge per i caratteri cuspidali il ruolo che $T$ svolge per la serie principale.

I caratteri cuspidali sono indicizzati dai caratteri $\varphi$ del gruppo ciclico $E^{\times}$ con $\varphi^q \ne \varphi$, dove $\varphi^q(x) = \varphi(x^q)$, considerati a meno della relazione $\varphi \sim \varphi^q$. Esistono $q^2 - 1$ caratteri $\varphi$, e $q - 1$ di essi soddisfano $\varphi^q = \varphi$, precisamente quelli che si fattorizzano attraverso la norma $x \mapsto x^{q+1}$ su $F^{\times}$. Dunque ci sono $(q^2 - q)/2$ coppie, il numero di caratteri cuspidali trovato nel @thm:mck-gl2-degrees. Si costruisce il carattere di $\varphi$ a partire da $\mathrm{St}$, un carattere della serie principale e $\operatorname{Ind}_{E^{\times}}^G\varphi$, e il suo valore in un elemento ellittico $\zeta$ è $-(\varphi(\zeta) + \varphi(\zeta^q))$ [@fultonharris1991, Sezione 5.2]. Così le classi spezzate, con autovalori in $F$, portano la serie principale, e le classi ellittiche, con autovalori in $E$ ma non in $F$, portano i caratteri cuspidali.
