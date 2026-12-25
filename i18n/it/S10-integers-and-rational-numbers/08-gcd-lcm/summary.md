---
title: Riepilogo
source: content/S10-integers-and-rational-numbers/08-gcd-lcm/summary.md
source_hash: "668f5fc0"
translator: agent
reviewed_by: ""
---

- Un divisore comune di $a$ e $b$ divide entrambi. Il massimo comune divisore $\gcd(a, b)$ è il più grande tra loro: $\gcd(12, 18) = 6$.
- Due numeri sono primi tra loro quando il loro massimo comune divisore è 1, come 8 e 9. Due numeri primi diversi sono sempre primi tra loro.
- Dividi il numeratore e il denominatore per il loro massimo comune divisore per ridurre la frazione ai minimi termini: $\tfrac{12}{18} = \tfrac{2}{3}$.
- Un multiplo comune di $a$ e $b$ è un numero divisibile per entrambi. Il minimo comune multiplo $\operatorname{lcm}(a, b)$ è il più piccolo tra loro maggiore di 0: $\operatorname{lcm}(4, 6) = 12$. Ogni multiplo comune è un suo multiplo.
- Dalle scomposizioni in fattori primi: il MCD prende ogni primo comune con l'esponente minore, e il mcm prende ogni primo con l'esponente maggiore.
- Per tutti i numeri $a$ e $b$, $\gcd(a, b) \times \operatorname{lcm}(a, b) = a \times b$.
- Algoritmo di Euclide: $\gcd(a, b) = \gcd(a - b, b)$, e con i resti $\gcd(a, b) = \gcd(b, r)$. L'ultimo resto diverso da 0 è il MCD.

## Simboli

Questo capitolo non introduce nuovi simboli.
