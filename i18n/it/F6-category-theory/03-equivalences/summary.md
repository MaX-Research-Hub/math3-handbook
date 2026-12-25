---
title: Riepilogo
source: content/F6-category-theory/03-equivalences/summary.md
source_hash: "b6a5191b"
translator: agent
reviewed_by: ""
---

- Un isomorfismo di categorie è un funtore $F$ per il quale esiste un funtore $G$ tale che $G \circ F = 1$ e $F \circ G = 1$ (@def:eqv-isomorphism). Equivale a un funtore che è una biiezione sugli oggetti ed è pienamente fedele (@prop:eqv-iso-bijective). Le categorie $\mathsf{Ab}$ e $\mathsf{Mod}_{\mathbb{Z}}$ sono isomorfe (@prop:eqv-ab-zmod), mentre $\mathrm{Mat}_K$ e $\mathsf{FinVect}_K$ non lo sono (@prop:eqv-mat-not-iso).
- Un'equivalenza di categorie richiede isomorfismi naturali $\eta \colon 1 \Rightarrow G \circ F$ e $\varepsilon \colon F \circ G \Rightarrow 1$ al posto delle uguaglianze (@def:eqv-equivalence). Il gruppoide degli insiemi con $n$ elementi è equivalente a $\mathsf{B}S_n$ (@ex:eqv-bijections), $\mathrm{Mat}_K \simeq \mathsf{FinVect}_K$ (@thm:eqv-mat-vect) e un preordine è equivalente all'insieme parzialmente ordinato delle sue classi (@ex:eqv-preorder). L'equivalenza di categorie è riflessiva, simmetrica e transitiva (@prop:eqv-inverse, @prop:eqv-compose).
- Un funtore fa parte di un'equivalenza esattamente quando è pienamente fedele e ogni oggetto della destinazione è isomorfo a un'immagine (@thm:eqv-criterion). L'inverso è costruito con una scelta, ed è unico a meno di isomorfismo naturale.
- Una categoria scheletrica non contiene due oggetti isomorfi distinti, e uno scheletro di una categoria è una sottocategoria piena scheletrica che incontra ogni classe di oggetti isomorfi (@def:eqv-skeleton). Ogni categoria è equivalente a uno scheletro, e due scheletri di una stessa categoria sono isomorfi (@thm:eqv-skeleton).
- Un'equivalenza duale è un'equivalenza $\mathcal{C}^{\mathrm{op}} \simeq \mathcal{D}$ (@def:eqv-dual). Lo spazio duale fornisce $\mathsf{FinVect}_K^{\mathrm{op}} \simeq \mathsf{FinVect}_K$ (@thm:eqv-dual-vect), l'insieme delle parti con la controimmagine fornisce $\mathsf{FinSet}^{\mathrm{op}} \simeq \mathsf{FinBool}$ (@thm:eqv-boolean) e il gruppo dei caratteri rende i gruppi abeliani finiti duali di sé stessi (@prop:eqv-finite-abelian).
- Un'equivalenza conserva e riflette isomorfismi, monomorfismi, epimorfismi e oggetti iniziali e terminali (@prop:eqv-preserves). Non conserva il numero degli oggetti. Una buona nozione di teoria delle categorie è una nozione che ogni equivalenza conserva.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\mathcal{C} \cong \mathcal{D}$ | due categorie $\mathcal{C}$ e $\mathcal{D}$ sono isomorfe | @sec:eqv-isomorphism |
| $\mathcal{C} \simeq \mathcal{D}$ | due categorie $\mathcal{C}$ e $\mathcal{D}$ sono equivalenti | @sec:eqv-equivalence |
| $\mathsf{FinVect}_K$ | la categoria degli spazi vettoriali di dimensione finita su un campo $K$ e delle applicazioni lineari | @sec:eqv-opening |
| $\mathsf{FinBool}$ | la categoria delle algebre di Boole finite e dei loro omomorfismi | @sec:eqv-duality |
