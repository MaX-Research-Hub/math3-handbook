---
title: Risposte al test
source: content/F4-formal-mathematics/99-back/01-f4-answers.md
source_hash: "3081fc04"
translator: agent
reviewed_by: ""
---

## Sei pronto?

Queste sono le risposte alla @sec:f4-are-you-ready all'inizio del libro. Dopo ogni risposta, le parentesi indicano la sezione di F1 o A1 che insegna quell'abilità. Se hai sbagliato una domanda, leggi quella sezione e poi rifai la domanda.

1. Sì. L'enunciato $\neg q \to \neg p$ è il contronominale di $p \to q$, e i due sono logicamente equivalenti. Quindi ogni volta che $p \to q$ è vero, anche $\neg q \to \neg p$ è vero, e l'implicazione tra i due è vera in tutte le quattro righe della tabella di verità. (F1, Sezioni 1.4 e 1.5.)
2. Esiste un $\varepsilon > 0$ tale che per ogni $N$ esiste un $n \ge N$ con $|a_n| \ge \varepsilon$. (F1, Sezione 2.3.)
3. Sia $n$ dispari, quindi $n = 2k + 1$ per un intero $k$. Allora $n^2 = 4k^2 + 4k + 1 = 2(2k^2 + 2k) + 1$, e $2k^2 + 2k$ è un intero, quindi $n^2$ è dispari. (F1, Sezione 3.2.)
4. Per $n = 1$ entrambi i membri valgono 1. Supponi che $1 + 3 + \dots + (2n - 1) = n^2$ per qualche $n \ge 1$. Aggiungi il successivo dispari $2(n + 1) - 1 = 2n + 1$ a entrambi i membri. Il membro destro diventa $n^2 + 2n + 1 = (n + 1)^2$, che è l'enunciato per $n + 1$. Per induzione, l'enunciato vale per ogni $n \ge 1$. (F1, Sezione 7.2.)
5. $1! = 1 \cdot 0! = 1$, $2! = 2 \cdot 1! = 2$, $3! = 3 \cdot 2! = 6$ e $4! = 4 \cdot 3! = 24$. Il teorema di ricorsione dice che un valore iniziale e una regola per il valore successivo determinano esattamente una funzione sui numeri naturali. (F1, Sezioni 7.5 e 11.1.)
6. Sia $x \in A \cap (B \cup C)$. Allora $x \in A$, e $x \in B$ oppure $x \in C$. Nel primo caso $x \in A \cap B$, e nel secondo caso $x \in A \cap C$, quindi $x$ appartiene all'unione dei due insiemi. Per l'altra inclusione, sia $x \in (A \cap B) \cup (A \cap C)$. In entrambi i casi $x \in A$, e $x$ sta in $B$ oppure in $C$, quindi $x \in A \cap (B \cup C)$. I due insiemi hanno gli stessi elementi, quindi sono uguali. (F1, Sezioni 4.2 e 4.4.)
7. L'immagine è $f([-1, 2]) = [0, 4]$, poiché $x^2$ assume tutti i valori da 0 (per $x = 0$) a 4 (per $x = 2$) sull'intervallo. La controimmagine è $f^{-1}([1, 4]) = [-2, -1] \cup [1, 2]$. La funzione non è iniettiva, poiché $f(-1) = f(1)$. (F1, Sezioni 5.2 e 5.4.)
8. Siano $f : A \to B$ e $g : B \to C$ iniettive, e supponi che $g(f(x)) = g(f(y))$. Poiché $g$ è iniettiva, $f(x) = f(y)$. Poiché $f$ è iniettiva, $x = y$. Quindi $g \circ f$ è iniettiva. (F1, Sezioni 5.3 e 5.4.)
9. Riflessiva: 3 divide $a - a = 0$. Simmetrica: se $a - b = 3k$, allora $b - a = 3(-k)$. Transitiva: se $a - b = 3k$ e $b - c = 3l$, allora $a - c = 3(k + l)$. Le tre classi sono i multipli di 3, gli interi della forma $3k + 1$ e gli interi della forma $3k + 2$. (F1, Sezioni 6.2 e 6.3, e Sezione 9.4.)
10. L'obiettivo iniziale è $p \land q$. La tattica `constructor` lo suddivide in due obiettivi, $p$ e $q$, perché una dimostrazione di $p \land q$ è una dimostrazione di $p$ insieme a una dimostrazione di $q$. La riga `· exact hp` chiude il primo obiettivo con l'ipotesi `hp : p`, e la riga `· exact hq` chiude il secondo obiettivo con `hq : q`. (F1, Sezione 12.4.)
11. Il file compila, con un avviso che la dichiarazione usa `sorry`. Il comando `#print axioms` elenca l'assioma `sorryAx`, che dimostra ogni enunciato, anche quelli falsi. Quindi il teorema non è dimostrato. (F1, Sezione 12.6.)
12. Il vettore $(0, 0, 0)$ appartiene all'insieme. Se $x + y + z = 0$ e $x' + y' + z' = 0$, allora la somma delle coordinate della somma è $0 + 0 = 0$, e per uno scalare $c$ la somma delle coordinate di $c(x, y, z)$ è $c \cdot 0 = 0$. Quindi l'insieme è un sottospazio. Le variabili $y$ e $z$ sono libere, e $x = -y - z$, quindi $(-1, 1, 0)$ e $(-1, 0, 1)$ formano una base, e la dimensione è 2. (A1, Sezioni 4.3, 5.3 e 5.4.)
13. Il nucleo di $T$ è l'insieme dei $v \in V$ con $T(v) = 0$, e l'immagine è l'insieme di tutti i $T(v)$ per $v \in V$. Poiché $T(0) = 0$, il nucleo contiene 0. Se $T(u) = 0$ e $T(v) = 0$, allora $T(u + v) = T(u) + T(v) = 0$ e $T(cu) = cT(u) = 0$. Quindi il nucleo è un sottospazio. (A1, Sezione 6.2.)
14. Per un'applicazione lineare $T : V \to W$ con $V$ di dimensione finita, $\dim V = \dim \ker T + \dim \operatorname{im} T$. Qui $T(1, 0, 0, 0) = (1, 0)$ e $T(0, 0, 1, 0) = (0, 1)$, quindi l'immagine è $\mathbb{R}^2$, di dimensione 2. Il nucleo ha quindi dimensione $4 - 2 = 2$, e i vettori $(1, -1, 0, 0)$ e $(0, 0, 1, -1)$ formano una base di esso. (A1, Sezione 6.3.)
15. Le colonne sono $T(1, 0) = (1, 3)$ e $T(0, 1) = (2, 0)$, quindi la matrice è $A = \begin{bmatrix} 1 & 2 \\ 3 & 0 \end{bmatrix}$. La matrice di $T \circ T$ è $A^2 = \begin{bmatrix} 7 & 2 \\ 3 & 6 \end{bmatrix}$. (A1, Sezione 6.4.)
