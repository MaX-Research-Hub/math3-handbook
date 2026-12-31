---
title: Riepilogo
source: content/T1-elementary-number-theory/11-primality-factoring/summary.md
source_hash: "e14aff44"
translator: agent
reviewed_by: ""
---

- Un prodotto modulo un intero di $k$ cifre richiede circa $k^2$ operazioni sulle cifre, e una potenza circa $k^3$ (@prop:prt-power-cost). La divisione per tentativi richiede circa $10^{k/2}$ divisioni, e per questo i test usano invece le potenze.
- Un composto $n$ tale che $a^{n-1} \equiv 1 \pmod n$ è uno pseudoprimo nella base $a$ (@def:prt-pseudoprime). Un numero di Carmichael supera il test per ogni elemento invertibile (@def:prt-carmichael), e il criterio di Korselt afferma che questi sono gli $n$ privi di quadrati con $p - 1 \mid n - 1$ per ogni primo $p \mid n$ (@thm:prt-korselt). Il più piccolo è 561.
- Il test di Solovay-Strassen verifica $a^{(n-1)/2} \equiv \left(\frac{a}{n}\right)$, e al più la metà degli elementi invertibili lo soddisfa per un composto $n$ (@prop:prt-solovay).
- Il test di Miller-Rabin scrive $n - 1 = 2^s d$ e controlla la catena $a^d, a^{2d}, \dots$ alla ricerca di una radice quadrata di 1 diversa da $\pm 1$ (@def:prt-strong-pseudoprime, @alg:prt-miller-rabin). Un composto dispari $n$ ha al più $(n - 1)/4$ bugiardi forti (@thm:prt-miller-rabin, dimostrato qui con la costante un mezzo nel @lem:prt-half). Dodici basi fissate decidono la primalità per $n < 3.18 \times 10^{23}$.
- Il test di Lucas dimostra che $n$ è primo a partire da un elemento invertibile di ordine $n - 1$ (@thm:prt-lucas), e il test di Pocklington richiede solo una parte fattorizzata $F \geq \sqrt n$ di $n - 1$ (@thm:prt-pocklington). Il test di Pépin decide i numeri di Fermat (@prop:prt-pepin), e il test di Lucas-Lehmer i numeri di Mersenne (@thm:prt-lucas-lehmer).
- Il metodo di Fermat scrive $n = x^2 - y^2$ ed è veloce quando i fattori sono vicini (@prop:prt-fermat-factor). Il metodo $p - 1$ di Pollard trova $p$ quando $p - 1$ è liscio (@prop:prt-pollard-p-1), e il metodo rho trova $p$ in circa $\sqrt p$ passi (@prop:prt-rho-birthday). I crivelli combinano quadrati lisci in $x^2 \equiv y^2 \pmod n$.
- Le chiavi RSA si costruiscono con primi casuali e dal test di Miller-Rabin. La decifrazione con il teorema cinese dei resti è circa quattro volte più veloce (@prop:prt-rsa-crt). Primi vicini, $p - 1$ liscio, primi condivisi e messaggi piccoli compromettono RSA, così come un grande computer quantistico.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $F_n$ | il numero di Fermat $2^{2^n} + 1$ | @sec:prt-proofs |
| $M_p$ | il numero di Mersenne $2^p - 1$ | @sec:prt-proofs |
