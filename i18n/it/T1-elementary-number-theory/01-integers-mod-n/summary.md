---
title: Riepilogo
source: content/T1-elementary-number-theory/01-integers-mod-n/summary.md
source_hash: "a372abad"
translator: agent
reviewed_by: ""
---

- Un sistema completo di residui modulo $n$ contiene un intero per ogni classe, e $x \mapsto ax + b$ lo trasforma in un altro quando $\gcd(a, n) = 1$ (@prop:zn-shift-scale). Le classi con la loro somma e il loro prodotto formano $\mathbb{Z}/n\mathbb{Z}$, che F1 scrive $\mathbb{Z}_n$.
- Ogni classe non nulla $a$ è invertibile quando $\gcd(a, n) = 1$ e un divisore dello zero altrimenti (@prop:zn-unit-iff-coprime). I $\varphi(n)$ elementi invertibili formano $(\mathbb{Z}/n\mathbb{Z})^{\times}$, chiuso rispetto a prodotti e inversi, e moltiplicare un sistema ridotto di residui per un elemento invertibile lo permuta.
- La congruenza $ax \equiv b \pmod n$ ha una soluzione esattamente quando $d = \gcd(a, n)$ divide $b$, e in tal caso ha $d$ soluzioni distanziate di $n/d$ (@thm:zn-linear-congruence).
- Per $m$ e $n$ coprimi, l'applicazione $x \mapsto (x \bmod m, x \bmod n)$ è una biiezione che conserva somme, prodotti ed elementi invertibili (@thm:zn-crt-map). Quindi il numero di radici si moltiplica sulle potenze di primi di $n$ (@prop:zn-root-count). Per moduli qualsiasi, il sistema $x \equiv a \pmod m$, $x \equiv b \pmod n$ è risolvibile esattamente quando $a \equiv b \pmod{\gcd(m, n)}$ (@prop:zn-crt-general).
- Modulo un primo, un polinomio di grado $d$ ha al più $d$ radici (@thm:zn-lagrange); modulo 8, $x^2 \equiv 1$ ne ha quattro. Ne segue che $x^{p-1} - 1 \equiv (x - 1) \cdots (x - p + 1)$, e il teorema di Wilson: $n \geq 2$ è primo esattamente quando $(n - 1)! \equiv -1 \pmod n$ (@thm:zn-wilson).
- Una radice $a$ modulo $p$ con $p \nmid f'(a)$ si solleva in esattamente una radice modulo ogni $p^k$, una cifra alla volta in base $p$ (@thm:zn-hensel, @alg:zn-hensel). Quando $p \mid f'(a)$, una radice si solleva in $p$ radici oppure in nessuna.
- L'elevamento al quadrato ripetuto calcola $a^e \bmod n$ con al più $2 \log_2 e$ prodotti (@prop:zn-power-cost). L'algoritmo di Euclide esteso dà gli inversi (@alg:zn-inverse), e il metodo di Garner risolve i sistemi un modulo alla volta (@alg:zn-crt). Il pacchetto Go `modarith` implementa tutte e tre queste procedure e il sollevamento di Hensel.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\mathbb{Z}/n\mathbb{Z}$ | gli interi modulo $n$, le classi di resto modulo $n$ con la loro somma e il loro prodotto | @sec:zn-residues |
| $(\mathbb{Z}/n\mathbb{Z})^{\times}$ | gli elementi invertibili modulo $n$, le classi che hanno un inverso | @sec:zn-units |
