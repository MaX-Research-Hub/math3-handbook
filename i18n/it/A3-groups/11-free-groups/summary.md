---
title: Riepilogo
source: content/A3-groups/11-free-groups/summary.md
source_hash: "c5d1d6c7"
translator: agent
reviewed_by: ""
---

- Una parola è una sequenza di lettere $x$ e $x^{-1}$ con $x \in S$ (@def:pres-word). Cancellare una coppia $x x^{-1}$ o $x^{-1} x$ riduce una parola, e ogni parola ha esattamente una forma ridotta (@def:pres-reduced, @thm:pres-reduced-unique). Una pila la trova in una sola passata (@alg:pres-reduce).
- Il gruppo libero $F(S)$ è l'insieme delle parole ridotte con la concatenazione seguita dalla riduzione (@def:pres-free-group, @prop:pres-free-is-group). Il suo grafo di Cayley è un albero. Ogni applicazione da $S$ a un gruppo si estende a un unico omomorfismo su $F(S)$ (@thm:pres-universal). Quindi ogni gruppo è un quoziente di un gruppo libero (@prop:pres-every-group), e il rango di un gruppo libero è ben definito (@prop:pres-rank).
- Una presentazione $\langle S \mid R \rangle$ è $F(S)$ modulo la chiusura normale dei relatori $R$ (@def:pres-normal-closure, @def:pres-presentation, @def:pres-relator). Per il teorema di von Dyck, gli elementi di un gruppo che soddisfano le relazioni definiscono un omomorfismo dal gruppo presentato (@thm:pres-dyck). Esempi sono $D_n = \langle r, s \mid r^n, s^2, (sr)^2 \rangle$ (@prop:pres-dihedral), $\mathbb{Z}^2 = \langle a, b \mid a b a^{-1} b^{-1} \rangle$ (@prop:pres-z2) e $Q_8$, e una presentazione del gruppo banale può sembrare non banale.
- Il metodo di Todd-Coxeter riempie una tabella delle classi laterali a partire dai relatori (@def:pres-coset-table, @alg:pres-todd-coxeter). Quando la tabella si chiude, il suo numero di righe è l'indice del sottogruppo (@prop:pres-todd-coxeter). Con il teorema di von Dyck, trova gli ordini di $A_4 = \langle a, b \mid a^2, b^3, (ab)^3 \rangle$ e di $A_5$.
- Ogni sottogruppo di un gruppo libero è libero (@thm:pres-nielsen-schreier). Le frecce fuori da un albero ricoprente del grafo di Schreier forniscono una base, e un sottogruppo di indice $n$ in $F_k$ ha rango $n(k - 1) + 1$ (@prop:pres-schreier-index).
- Il problema della parola chiede se una parola sia uguale a $e$ (@def:pres-word-problem). È risolubile per i gruppi liberi, per $\mathbb{Z}^2$, per i gruppi finiti e per i gruppi di trecce, e alcune presentazioni finite non ammettono alcun algoritmo per esso (@thm:pres-novikov-boone). Il gruppo di trecce $B_3 = \langle \sigma_1, \sigma_2 \mid \sigma_1 \sigma_2 \sigma_1 = \sigma_2 \sigma_1 \sigma_2 \rangle$ si proietta su $S_3$ e su $\mathbb{Z}$.
