---
title: Risposte alla verifica
source: content/A4-rings/99-back/01-a4-answers.md
source_hash: "1dc83445"
translator: agent
reviewed_by: ""
---

## Sei pronto?

Queste sono le risposte al test (@sec:a4-are-you-ready) all'inizio del libro. Dopo ogni risposta, le parentesi indicano la sezione di A3, A2 o F1 che insegna la competenza. Se hai sbagliato una domanda, leggi quella sezione e poi riprova la domanda.

1. $\varphi(m + n)$ è la classe di $4m + 4n$, che è la somma delle classi di $4m$ e $4n$, quindi $\varphi$ è un omomorfismo. La classe di $4n$ è $0$ esattamente quando 12 divide $4n$, cioè quando 3 divide $n$. Quindi il nucleo è $3\mathbb{Z}$. L'immagine è $\{0, 4, 8\}$. (A3, Sezione 3.1.)
2. Le classi laterali sono $\{0, 4, 8\}$, $\{1, 5, 9\}$, $\{2, 6, 10\}$ e $\{3, 7, 11\}$. Il gruppo quoziente ha quattro elementi, e la classe laterale di $1$ lo genera, quindi è ciclico di ordine 4, isomorfo a $\mathbb{Z}/4$. (A3, Sezione 3.4.)
3. Il determinante $\det : \mathrm{GL}_2(\mathbb{R}) \to \mathbb{R}^\times$ è un omomorfismo, poiché $\det(AB) = \det A \det B$. È suriettivo: la matrice con elementi diagonali $t$ e $1$ ha determinante $t$. Il suo nucleo è $\mathrm{SL}_2(\mathbb{R})$. Il primo teorema di isomorfismo dà $\mathrm{GL}_2(\mathbb{R})/\mathrm{SL}_2(\mathbb{R}) \cong \mathbb{R}^\times$. (A3, Sezione 3.5.)
4. $U(15) = \{1, 2, 4, 7, 8, 11, 13, 14\}$. L'elemento 1 ha ordine 1. Gli elementi 4, 11 e 14 hanno ordine 2, poiché $4^2 = 16$, $11^2 = 121$ e $14^2 = 196$ sono congruenti a $1$ modulo 15. Gli elementi 2, 7, 8 e 13 hanno ordine 4: per esempio $2^2 = 4$ e $2^4 = 16 \equiv 1$. (A3, Sezioni 1.3 e 1.6.)
5. $72 = 2^3 \cdot 3^2$. Esistono tre gruppi abeliani di ordine 8 e due di ordine 9, quindi ci sono sei gruppi: $\mathbb{Z}/72$, $\mathbb{Z}/2 \times \mathbb{Z}/36$, $\mathbb{Z}/2 \times \mathbb{Z}/2 \times \mathbb{Z}/18$, $\mathbb{Z}/3 \times \mathbb{Z}/24$, $\mathbb{Z}/6 \times \mathbb{Z}/12$ e $\mathbb{Z}/2 \times \mathbb{Z}/6 \times \mathbb{Z}/6$. (A3, Sezioni 8.4 e 8.5.)
6. Il massimo comune divisore degli elementi è 2, e $\det A = 16 - 24 = -8$. Quindi la forma di Smith è la matrice diagonale con elementi 2 e 4, poiché $2 \cdot 4 = 8$. Il gruppo è $\mathbb{Z}/2 \times \mathbb{Z}/4$, di ordine 8. (A3, Sezioni 8.3 e 8.4.)
7. $3 \cdot 5 = 15 = 2 \cdot 7 + 1$, quindi l'inverso di 3 è 5. In $\mathbb{Z}/6$, $2 \cdot 3 = 0$. Se $2b = 1$ per un certo $b$, allora $3 = 3 \cdot 2b = 0 \cdot b = 0$, il che è falso. Quindi 2 non ha inverso, e $\mathbb{Z}/6$ non è un campo. (A2, Sezione 1.1.)
8. Le classi laterali sono le rette parallele a $W$, cioè le rette $y = x + c$. L'applicazione $(x, y) \mapsto y - x$ è lineare e suriettiva su $\mathbb{R}$, e il suo nucleo è $W$. Il primo teorema di isomorfismo dà $\mathbb{R}^2/W \cong \mathbb{R}$, quindi lo spazio quoziente ha dimensione 1. (A2, Sezioni 2.2 e 2.3.)
9. $x^4 + 1 = (x^2 - x)(x^2 + x + 1) + (x + 1)$, quindi il quoziente è $x^2 - x$ e il resto è $x + 1$. Inoltre, $x^3 - 1 = x(x^2 - 1) + (x - 1)$ e $x^2 - 1 = (x + 1)(x - 1)$, quindi $d = x - 1$. Il primo passo dà $x - 1 = (x^3 - 1) \cdot 1 + (x^2 - 1) \cdot (-x)$, quindi $u = 1$ e $v = -x$. (A2, Sezione 5.1.)
10. $A - xI$ è triangolare superiore con elementi diagonali $2 - x$, quindi il polinomio caratteristico è $(x - 2)^3$. La matrice $N = A - 2I$ non è nulla, e $N^2 = 0$. Quindi il polinomio minimo è $(x - 2)^2$. (A2, Sezioni 5.3 e 5.4.)
11. I fattori invarianti sono $x - 2$ e $(x - 2)^2 = x^2 - 4x + 4$. Il loro prodotto è il polinomio caratteristico, e l'ultimo è il polinomio minimo. La forma canonica razionale ha i blocchi $[2]$ e $\begin{bmatrix} 0 & -4 \\ 1 & 4 \end{bmatrix}$ sulla diagonale. La forma di Jordan ha un blocco di dimensione 2 e un blocco di dimensione 1, entrambi per l'autovalore 2. (A2, Sezioni 6.4, 7.4 e 7.5.)
12. $391 = 1 \cdot 299 + 92$, $299 = 3 \cdot 92 + 23$ e $92 = 4 \cdot 23$, quindi $d = 23$. Sostituendo all'indietro si ottiene $23 = 299 - 3 \cdot 92 = 299 - 3(391 - 299) = 4 \cdot 299 - 3 \cdot 391$. Quindi $u = -3$ e $v = 4$. (F1, Sezioni 8.4 e 8.5.)
13. $p$ divide $a \cdot a$, quindi per il lemma di Euclide $p$ divide $a$ oppure $p$ divide $a$. In entrambi i casi $p$ divide $a$. (F1, Sezione 9.1.)
14. Le prime due congruenze danno $x \equiv 5 \pmod{12}$. Poi $5 + 12k \equiv 3 \pmod 5$ dà $2k \equiv 3$, quindi $k \equiv 4 \pmod 5$ e $x = 53$. Per il teorema cinese dei resti, le soluzioni sono gli interi $x \equiv 53 \pmod{60}$. (F1, Sezione 9.6.)
15. $ab = ba$, quindi $\sim$ è riflessiva. Se $ad = bc$, allora $cb = da$, quindi $\sim$ è simmetrica. Siano $ad = bc$ e $cf = de$. Allora $adf = bcf = bde$, quindi $d(af - be) = 0$. Poiché $d \ne 0$, si ha $af = be$, e $\sim$ è transitiva. (F1, Sezione 6.3.)
