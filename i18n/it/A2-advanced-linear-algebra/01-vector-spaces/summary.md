---
title: Riepilogo
source: content/A2-advanced-linear-algebra/01-vector-spaces/summary.md
source_hash: "4900b0f7"
translator: agent
reviewed_by: ""
---

- I resti modulo $n$ formano un campo esattamente quando $n$ è primo (@thm:fld-fp-field). L'inverso in $\mathbb{F}_p$ deriva dall'identità di Bézout e si calcola con l'algoritmo euclideo esteso (@alg:fld-inverse-mod-p).
- La caratteristica di un campo è il minimo $m > 0$ tale che $m \cdot 1 = 0$, oppure 0 quando non esiste un tale $m$. È 0 oppure un numero primo, e il campo primo, il più piccolo sottocampo, è una copia di $\mathbb{Q}$ oppure di $\mathbb{F}_p$.
- Gli spazi vettoriali, l'eliminazione e il rango funzionano su qualsiasi campo. Il rango di una matrice a coefficienti interi può calare modulo un primo che divide tutti i suoi minori di ordine massimo.
- Una famiglia $(v_i)_{i \in I}$ può avere un insieme di indici qualsiasi. Le sue combinazioni hanno supporto finito. È indipendente quando nessuna combinazione lineare finita non banale è nulla, e una base è una famiglia indipendente che genera lo spazio. I monomi formano una base di $F[x]$; le successioni $F^{\mathbb{N}}$ non hanno una base numerabile.
- Lemma di Zorn: un insieme parzialmente ordinato non vuoto in cui ogni catena ha un maggiorante possiede un elemento massimale. Esso garantisce a ogni spazio una base, estende ogni insieme indipendente a una base e garantisce a ogni sottospazio un complemento (@thm:fld-basis-exists).
- Due basi di uno spazio hanno la stessa cardinalità, la dimensione (@thm:fld-dimension-invariant). La dimensione dipende dal campo: $\dim_{\mathbb{R}} \mathbb{C} = 2$, e $\mathbb{R}$ ha dimensione non numerabile su $\mathbb{Q}$.
- Il numero dei sottospazi di dimensione $k$ in $\mathbb{F}_q^n$ è il coefficiente binomiale gaussiano @eq:fld-gaussian-binomial.
- Le applicazioni lineari da $V$ a $W$ formano uno spazio $\operatorname{Hom}(V, W)$. Un'applicazione lineare è determinata dai suoi valori su una base, e tali valori possono essere scelti a piacimento (@thm:fld-free-on-basis). In dimensione finita $\dim \operatorname{Hom}(V, W) = \dim V \cdot \dim W$.
- Uno spazio su $K$ è uno spazio su ogni sottocampo $F$ di $K$. La legge della torre: $\dim_F V = [K : F] \cdot \dim_K V$ (@thm:fld-tower). Un campo finito ha $p^n$ elementi, dove $p$ è la sua caratteristica.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\mathbb{F}_p$ | il campo degli interi modulo un primo $p$ | @sec:fld-fields |
| $\operatorname{char} F$ | la caratteristica di un campo | @sec:fld-fields |
| $F[x]$ | i polinomi in $x$ a coefficienti in un campo | @sec:fld-spaces |
| $\dim_F V$ | la dimensione di uno spazio su un campo dato | @sec:fld-dimension |
| $\operatorname{Hom}(V, W)$ | lo spazio delle applicazioni lineari da uno spazio a un altro | @sec:fld-hom |
| $\operatorname{End}(V)$ | lo spazio delle applicazioni lineari da uno spazio a sé stesso | @sec:fld-hom |
| $[K : F]$ | il grado di un'estensione di campi | @sec:fld-change-of-field |
