---
title: Riepilogo
source: content/F1-proofs/05-functions/summary.md
source_hash: "270fd42f"
translator: agent
reviewed_by: ""
---

- Una funzione $f \colon A \to B$ assegna a ogni elemento $a$ del dominio $A$ esattamente un valore $f(a)$ nel codominio $B$ (@def:function). Il suo grafico $\Gamma_f$ è l'insieme delle coppie $(a, f(a))$, un sottoinsieme di $A \times B$ con una coppia per ogni $a$ (@def:graph-of-function). Due funzioni con lo stesso dominio e lo stesso codominio sono uguali quando i loro valori coincidono (@prop:fun-equal-functions). L'immagine $f(A)$ è l'insieme dei valori.
- L'immagine $f(S)$ di un insieme è l'insieme dei valori su $S$. L'controimmagine $f^{-1}(T)$ è l'insieme degli elementi che $f$ manda in $T$, ed esiste per ogni funzione. Le controimmagini preservano unioni, intersezioni e complementari (@prop:preimage-laws). Le immagini preservano le unioni ma non le intersezioni.
- La composizione $g \circ f$ applica prima $f$ e poi $g$ (@def:composition). La composizione è associativa ma non commutativa, e le funzioni identità $\operatorname{id}_A$ non cambiano nulla.
- Una funzione è iniettiva se $f(a) = f(a')$ implica $a = a'$, suriettiva se ogni elemento del codominio è un valore, e biiettiva se valgono entrambe. Le composizioni preservano ciascuna di queste proprietà (@prop:comp-injective, @prop:comp-surjective). Le risposte dipendono dal dominio e dal codominio.
- Una funzione ha un'inversa $f^{-1}$, con $f^{-1} \circ f = \operatorname{id}_A$ e $f \circ f^{-1} = \operatorname{id}_B$, se e solo se è biiettiva (@thm:bijective-iff-inverse). L'inversa è unica, il suo grafico è l'immagine simmetrica rispetto a $y = x$, e $(g \circ f)^{-1} = f^{-1} \circ g^{-1}$.
- Un'inversa sinistra rende una funzione iniettiva, e un'inversa destra la rende suriettiva (@prop:left-inverse-injective). Ogni iniezione su un insieme non vuoto ha un'inversa sinistra, e ogni suriezione ha un'inversa destra per l'assioma della scelta.
- Una successione $(a_n)$ è una funzione su $\mathbb{N}$, una lista di lunghezza $n$ è una funzione su $\{1, \dots, n\}$, e una famiglia indicizzata è una funzione sul suo insieme degli indici. Esistono $n^m$ funzioni da un insieme di $m$ elementi a un insieme di $n$ elementi.
- In Lean le funzioni da `α` a `β` formano il tipo `α → β`, e `Function.Injective` e `Function.Surjective` di Mathlib sono le definizioni di questo capitolo.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $f \colon A \to B$ | una funzione $f$ dal dominio $A$ al codominio $B$ | @sec:rules-and-graphs |
| $f(a)$ | il valore di $f$ in $a$, o l'immagine di un insieme | @sec:rules-and-graphs |
| $x \mapsto x^2$ | la funzione che manda $x$ in $x^2$ | @sec:rules-and-graphs |
| $\Gamma_f$ | il grafico della funzione $f$ | @sec:rules-and-graphs |
| $f^{-1}(T)$ | l'controimmagine di un insieme $T$ tramite $f$ | @sec:image-preimage |
| $g \circ f$ | la composizione di $g$ e $f$, prima $f$ e poi $g$ | @sec:composition |
| $\operatorname{id}_A$ | la funzione identità di un insieme $A$ | @sec:composition |
| $f^{-1}$ | la funzione inversa di una biiezione $f$ | @sec:inverse-functions |
| $(a_n)$ | una successione con termini $a_n$ | @sec:sequences-families |
