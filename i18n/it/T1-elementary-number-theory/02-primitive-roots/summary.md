---
title: Riepilogo
source: content/T1-elementary-number-theory/02-primitive-roots/summary.md
source_hash: "612cc7a8"
translator: agent
reviewed_by: ""
---

- L'ordine $\operatorname{ord}_n(a)$ di un elemento invertibile è il più piccolo $k \geq 1$ tale che $a^k \equiv 1 \pmod n$. Allora $a^m \equiv 1$ esattamente quando $\operatorname{ord}_n(a) \mid m$, quindi l'ordine divide $\varphi(n)$ (@prop:ord-divides), e $a^j$ ha ordine $\operatorname{ord}_n(a)/\gcd(j, \operatorname{ord}_n(a))$ (@prop:ord-order-of-power).
- Modulo un primo $p$, ogni $d \mid p - 1$ è l'ordine di esattamente $\varphi(d)$ elementi invertibili (@prop:ord-count-of-order-d), perché $\sum_{d \mid n} \varphi(d) = n$ (@thm:ord-sum-phi) e $x^d \equiv 1$ ha al più $d$ radici.
- Una radice primitiva modulo $n$ è un elemento invertibile di ordine $\varphi(n)$. Ogni primo ne ha $\varphi(p - 1)$ (@thm:ord-primitive-p). Un elemento invertibile $g$ è una radice primitiva esattamente quando $g^{(p-1)/q} \not\equiv 1$ per ogni primo $q \mid p - 1$ (@prop:ord-test), e l'@alg:ord-primitive-root trova quella più piccola.
- Le radici primitive esistono modulo $n$ esattamente quando $n$ è 2, 4, $p^k$ oppure $2p^k$ con $p$ primo dispari (@thm:ord-which-n). Una radice modulo $p$ si solleva a $p^2$ tranne in casi rari, e poi a ogni $p^k$ (@prop:ord-lift-prime-power). Modulo $2^k$ con $k \geq 3$, ogni elemento invertibile è della forma $\pm 5^j$ (@prop:ord-two-power).
- L'indice $\operatorname{ind}_g(a)$ trasforma i prodotti in somme modulo $p - 1$ (@prop:ord-index-rules). Con esso, $x^k \equiv a$ è risolvibile esattamente quando $a^{(p-1)/d} \equiv 1$ con $d = \gcd(k, p - 1)$, e in tal caso ha $d$ soluzioni (@thm:ord-power-residue). Il metodo dei passi piccoli e passi grandi trova un indice in circa $\sqrt p$ passi (@alg:ord-bsgs), e lo scambio di chiavi di Diffie-Hellman si basa sul costo del calcolo degli indici.
- La funzione di Carmichael $\lambda_C(n)$ è il massimo ordine di un elemento invertibile, il minimo comune multiplo dei valori sulle potenze di primi di $n$ (@prop:ord-carmichael-formula). Divide $\varphi(n)$, e $a^{\lambda_C(n)} \equiv 1$ per ogni elemento invertibile.
- Se $\gcd(n, 10) = 1$, il periodo decimale di $1/n$ è $\operatorname{ord}_n(10)$ (@prop:ord-decimal-period). La congettura di Artin afferma che ogni $a$ diverso da $-1$ e dai quadrati è radice primitiva modulo infiniti primi; a dicembre 2026 non c'è una dimostrazione passata al vaglio dei revisori.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\operatorname{ord}_n(a)$ | l'ordine di un elemento invertibile modulo $n$, il più piccolo $k$ con $a^k = 1$ | @sec:ord-order |
| $\operatorname{ind}_g(a)$ | l'indice di un elemento invertibile rispetto a una radice primitiva, il suo logaritmo discreto | @sec:ord-indices |
| $\lambda_C(n)$ | la funzione di Carmichael, il massimo ordine di un elemento invertibile modulo $n$ | @sec:ord-carmichael |
