---
title: Riepilogo
source: content/T1-elementary-number-theory/09-diophantine/summary.md
source_hash: "da705ba4"
translator: agent
reviewed_by: ""
---

- Un'equazione diofantea richiede soluzioni intere o razionali (@def:dio-diophantine). I primi strumenti sono la fattorizzazione, le congruenze e le stime.
- Le terne pitagoriche primitive con $b$ pari sono $(m^2 - n^2, 2mn, m^2 + n^2)$ con $m > n > 0$ coprimi e di parità opposta (@thm:dio-pythagorean). Le rette per $(-1, 0)$ danno tutti i punti razionali della circonferenza goniometrica (@prop:dio-rational-circle), e le tre applicazioni di Berggren dispongono le terne primitive in un albero (@alg:dio-triples).
- Il metodo della discesa infinita mostra che un insieme di soluzioni è vuoto quando ogni soluzione ne produce una più piccola (@prop:dio-descent). Dimostra che $x^4 + y^4 = z^2$ non ha soluzione positiva (@thm:dio-fermat-four), quindi l'ultimo teorema di Fermat vale per $n = 4$ (@prop:dio-flt4), e che nessun quadrato è un numero congruente (@thm:dio-right-triangle).
- Una conica con un punto razionale ne ha infiniti, ottenuti dalle rette per quel punto (@prop:dio-conic-line). Il teorema di Legendre stabilisce se $ax^2 + by^2 + cz^2 = 0$ ha una soluzione non nulla in base ai segni e ai residui quadratici (@thm:dio-legendre).
- La fattorizzazione unica in $\mathbb{Z}[\sqrt{-2}]$ mostra che $y^2 = x^3 - 2$ ha solo i punti $(3, \pm 5)$ (@prop:dio-mordell-minus-two), e un ragionamento con i residui quadratici mostra che $y^2 = x^3 + 7$ non ne ha nessuno (@prop:dio-lebesgue).
- L'ultimo teorema di Fermat (@def:dio-flt) è stato dimostrato per singoli esponenti da Eulero, Dirichlet, Legendre e Lamé, per primi regolari da Kummer, e in generale da Wiles e Taylor nel 1995.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $C(\mathbb{Q})$ | l'insieme dei punti razionali della curva $C$ | @sec:dio-conics |
| $\mathbb{Z}[\sqrt{-2}]$ | l'anello dei numeri $a + b \sqrt{-2}$ con $a$ e $b$ interi | @sec:dio-cubic |
