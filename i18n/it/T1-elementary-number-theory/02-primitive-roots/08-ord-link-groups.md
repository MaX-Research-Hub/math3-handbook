---
title: "Collegamento: gruppi ciclici"
source: content/T1-elementary-number-theory/02-primitive-roots/08-ord-link-groups.md
source_hash: "9964a111"
translator: agent
reviewed_by: ""
---

Questa sezione riformula il capitolo nel linguaggio dei gruppi, per i lettori di A3. I capitoli successivi non ne dipendono.

## Radici primitive e gruppi ciclici {#sec:ord-cyclic link=A3}

Nel [[group-of-units|gruppo degli elementi invertibili]] $(\mathbb{Z}/n\mathbb{Z})^{\times}$, l'ordine $\operatorname{ord}_n(a)$ della @def:ord-order è l'[[order-of-element|ordine dell'elemento]] $a$, e la @prop:ord-divides è un fatto valido in ogni [[group|gruppo]]: $a^m = e$ esattamente quando l'ordine di $a$ divide $m$. Un gruppo è ciclico quando un elemento, un generatore, ha come potenze tutti gli elementi del gruppo. Quindi una radice primitiva modulo $n$ è un generatore di $(\mathbb{Z}/n\mathbb{Z})^{\times}$, e il @thm:ord-which-n afferma:

> Il gruppo $(\mathbb{Z}/n\mathbb{Z})^{\times}$ è ciclico esattamente quando $n$ è 2, 4, $p^k$ oppure $2p^k$ con $p$ primo dispari.

Diversi risultati del capitolo sono casi particolari di fatti sui gruppi.

- La @prop:ord-order-of-power vale in ogni gruppo: se $a$ ha ordine $d$, allora $a^k$ ha ordine $d/\gcd(k, d)$. Quindi un gruppo ciclico di [[group-order|ordine]] $m$ ha esattamente $\varphi(d)$ elementi di ordine $d$ per ogni divisore $d$ di $m$, e il @thm:ord-sum-phi conta i suoi elementi secondo il loro ordine.
- La dimostrazione della @prop:ord-count-of-order-d usa solo due fatti: il gruppo è finito e abeliano, e l'equazione $x^d = 1$ vi ha al massimo $d$ soluzioni. La stessa dimostrazione mostra che ogni sottogruppo finito degli elementi non nulli di un campo è ciclico. È così che i libri di algebra dimostrano il @thm:ord-primitive-p.
- Quando $g$ è una radice primitiva, l'indice $\operatorname{ind}_g$ è un [[group-isomorphism|isomorfismo di gruppi]] da $(\mathbb{Z}/n\mathbb{Z})^{\times}$ con la moltiplicazione a $\mathbb{Z}/\varphi(n)\mathbb{Z}$ con l'addizione. Questo è il contenuto della @prop:ord-index-rules. Ogni gruppo ciclico di ordine $m$ è isomorfo a $\mathbb{Z}/m\mathbb{Z}$ in questo modo.
- Per la @prop:ord-two-power, ogni elemento invertibile modulo $2^k$ è $\pm 5^j$ in un solo modo, per $k \geq 3$. Quindi $(\mathbb{Z}/2^k\mathbb{Z})^{\times}$ è isomorfo al prodotto di un gruppo ciclico di ordine 2 e un gruppo ciclico di ordine $2^{k-2}$. Con il teorema cinese dei resti, $(\mathbb{Z}/n\mathbb{Z})^{\times}$ è un prodotto di gruppi ciclici per ogni $n$.
- La funzione di Carmichael $\lambda_C(n)$ è l'esponente del gruppo: il più piccolo $e$ tale che $a^e = 1$ per tutti gli elementi. Per un gruppo abeliano finito, la parte 3 della @prop:ord-carmichael-formula vale in generale, e qualche elemento ha ordine uguale all'esponente. Il gruppo è ciclico esattamente quando il suo esponente coincide con il suo ordine.

Gli elementi invertibili modulo un primo $p$ si comportano anche come le radici complesse dell'unità. I $p - 1$ elementi invertibili sono le radici di $x^{p-1} - 1$ modulo $p$, così come gli $m$ numeri complessi $e^{2\pi i k/m}$ sono le radici di $x^m - 1$. Una radice primitiva modulo $p$ svolge il ruolo di una radice $(p - 1)$-esima primitiva dell'unità, le cui potenze danno tutte le altre.
