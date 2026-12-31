---
title: Risposte alla verifica
source: content/T1-elementary-number-theory/99-back/01-t1-answers.md
source_hash: "297e23d0"
translator: agent
reviewed_by: ""
---

## Sei pronto?

Queste sono le risposte alla @sec:t1-are-you-ready all'inizio del libro. Dopo ogni risposta, le parentesi indicano la sezione che insegna quell'abilità. Se hai sbagliato una domanda, leggi quella sezione e poi riprova la domanda.

1. Supponi che $\sqrt{3} = a/b$ con $a$ e $b$ interi, $b > 0$ e $\gcd(a, b) = 1$. Allora $a^2 = 3b^2$, quindi 3 divide $a^2$ e per il lemma di Euclide 3 divide $a$. Scrivi $a = 3c$. Allora $9c^2 = 3b^2$, quindi $b^2 = 3c^2$, e con lo stesso ragionamento 3 divide $b$. Quindi 3 divide sia $a$ sia $b$, il che contraddice $\gcd(a, b) = 1$. (F1, Sezioni 3.4 e 9.1.)
2. $a - a = 0 = 5 \cdot 0$, quindi $\sim$ è riflessiva. Se $a - b = 5k$, allora $b - a = 5(-k)$, quindi $\sim$ è simmetrica. Se $a - b = 5k$ e $b - c = 5l$, allora $a - c = 5(k + l)$, quindi $\sim$ è transitiva. Le classi sono i cinque insiemi $[r] = \{5k + r : k \in \mathbb{Z}\}$ per $r = 0, 1, 2, 3, 4$. (F1, Sezioni 6.2 e 6.3.)
3. $391 = 1 \cdot 299 + 92$, $299 = 3 \cdot 92 + 23$ e $92 = 4 \cdot 23$, quindi $d = 23$. Risalendo all'indietro ottieni $23 = 299 - 3 \cdot 92 = 299 - 3 \cdot (391 - 299) = 4 \cdot 299 - 3 \cdot 391$, quindi $u = -3$ e $v = 4$. (F1, Sezioni 8.4 e 8.5.)
4. Per l'identità di Bézout esistono interi $u$ e $v$ tali che $au + bv = 1$. Allora $c = acu + bcv$. Il numero $a$ divide $acu$ e divide $bcv$ poiché $a \mid bc$. Quindi $a$ divide la somma $c$. (F1, Sezione 8.5.)
5. $1260 = 2^2 \cdot 3^2 \cdot 5 \cdot 7$. Un divisore è $2^i 3^j 5^k 7^l$ con $0 \le i, j \le 2$ e $0 \le k, l \le 1$, quindi ci sono $3 \cdot 3 \cdot 2 \cdot 2 = 36$ divisori. (F1, Sezione 9.3.)
6. $7 \cdot 13 = 91 = 3 \cdot 30 + 1$, quindi l'inverso di 7 modulo 30 è 13. Moltiplica tutti e due i membri per 13: $x \equiv 13 \cdot 4 = 52 \equiv 22 \pmod{30}$. Verifica: $7 \cdot 22 = 154 = 5 \cdot 30 + 4$. (F1, Sezione 9.5.)
7. $2^{12} \equiv 1 \pmod{13}$ per il piccolo teorema di Fermat, e $1000 = 83 \cdot 12 + 4$, quindi $2^{1000} \equiv 2^4 = 16 \equiv 3 \pmod{13}$. (F1, Sezione 9.5.)
8. $100 = 2^2 \cdot 5^2$, quindi $\varphi(100) = 100 \cdot \tfrac{1}{2} \cdot \tfrac{4}{5} = 40$. Poiché $\gcd(3, 100) = 1$, per il teorema di Eulero si ha $3^{40} \equiv 1 \pmod{100}$. Inoltre $2002 = 50 \cdot 40 + 2$, quindi $3^{2002} \equiv 3^2 = 9 \pmod{100}$, e le ultime due cifre sono 09. (F1, Sezione 9.5.)
9. I numeri $x \equiv 2 \pmod 5$ sono $2, 7, 12, 17, \dots$, e il primo di essi che è 1 modulo 4 è 17, quindi le prime due congruenze danno $x \equiv 17 \pmod{20}$. Inoltre $17 = 2 \cdot 7 + 3$, quindi 17 soddisfa anche la terza congruenza. Per il teorema cinese dei resti le soluzioni sono gli interi $x \equiv 17 \pmod{140}$. (F1, Sezione 9.6.)
10. $\varphi(55) = 4 \cdot 10 = 40$, e $3 \cdot 27 = 81 = 2 \cdot 40 + 1$, quindi $d = 27$. Il testo cifrato è $c = 8^3 = 512 = 9 \cdot 55 + 17$, quindi $c = 17$. Per decifrare, calcola $17^{27}$ modulo 5 e modulo 11. Modulo 5, $17 \equiv 2$ e $2^{27} = (2^4)^6 \cdot 2^3 \equiv 8 \equiv 3$. Modulo 11, $17 \equiv 6$ e $6^{27} = (6^{10})^2 \cdot 6^7 \equiv 6^7$; da $6^2 \equiv 3$ ottieni $6^6 \equiv 27 \equiv 5$ e $6^7 \equiv 30 \equiv 8$. Il numero modulo 55 che è 3 modulo 5 e 8 modulo 11 è 8, il messaggio. (F1, Sezioni 9.6 e 9.7.)
11. Per $n = 1$ tutti e due i membri valgono 1. Supponi che $1 + 3 + \dots + (2n - 1) = n^2$. Aggiungi $2n + 1$ a tutti e due i membri: il primo membro è la somma fino a $2(n + 1) - 1$, e il secondo membro è $n^2 + 2n + 1 = (n + 1)^2$. (F1, Sezione 7.2.)
12. $k! \, (p - k)! \binom{p}{k} = p!$, e $p$ divide $p!$. Ogni fattore di $k!$ e di $(p - k)!$ è minore di $p$, quindi $p$ non divide nessuno di essi, e per il lemma di Euclide $p$ non divide $k! \, (p - k)!$. Il lemma di Euclide dà di nuovo che $p$ divide $\binom{p}{k}$. (F1, Sezioni 7.6 e 9.1.)
13. Ci sono 10 resti possibili nella divisione per 10, e 11 interi. Per il principio dei cassetti due degli interi hanno lo stesso resto, e la loro differenza è divisibile per 10. (F1, Sezione 10.2.)
14. Per la formula del binomio con $x = y = 1$, i $2n + 1$ numeri $\binom{2n}{k}$ per $k = 0, \dots, 2n$ hanno somma $2^{2n} = 4^n$. Il più grande di essi è almeno la loro media $4^n/(2n + 1)$, e il più grande è $\binom{2n}{n}$. (F1, Sezione 7.6.)
15. Per le formule di Viète $r + s = 5$ e $rs = 3$, quindi $r^2 + s^2 = (r + s)^2 - 2rs = 25 - 6 = 19$. Inoltre, $x^2 + 6x + 2 = (x + 3)^2 - 9 + 2 = (x + 3)^2 - 7$. Per la formula di de Moivre $\omega^3 = \cos 2\pi + i \sin 2\pi = 1$. Allora $(\omega - 1)(1 + \omega + \omega^2) = \omega^3 - 1 = 0$, e poiché $\omega \ne 1$, si ha $1 + \omega + \omega^2 = 0$. (S15, Sezioni 7.2 e 11.1; S23, Sezioni 9.1 e 10.3.)
