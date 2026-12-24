---
title: Semplificare i radicali
source: content/S15-polynomials-and-quadratic-equations/02-square-roots/03-surd-simplest.md
source_hash: "817404bd"
translator: agent
reviewed_by: ""
---

$\sqrt{8} + \sqrt{18}$ è uguale a $\sqrt{50}$? Una calcolatrice dà $2.828 + 4.243 = 7.071$ e $\sqrt{50} = 7.071$. Quindi sembra di sì. Ma $\sqrt{8} + \sqrt{18}$ non è $\sqrt{8 + 18} = \sqrt{26} \approx 5.10$. Per capire che cosa succede, portiamo fuori il più grande fattore quadrato da ogni radice: $\sqrt{8} = \sqrt{4 \cdot 2} = 2\sqrt{2}$, $\sqrt{18} = \sqrt{9 \cdot 2} = 3\sqrt{2}$ e $\sqrt{50} = \sqrt{25 \cdot 2} = 5\sqrt{2}$. Ora la somma è $2\sqrt{2} + 3\sqrt{2} = 5\sqrt{2}$, come 2 mele più 3 mele fanno 5 mele.

La @fig:surd-multiples mostra questi numeri come lunghezze. La diagonale di un quadrato della griglia ha lunghezza $\sqrt{2}$. Una diagonale che attraversa 2 quadrati ha lunghezza $\sqrt{2^2 + 2^2} = \sqrt{8}$, ed è formata da 2 diagonali piccole. Quindi si può vedere che $\sqrt{8} = 2\sqrt{2}$.

::: figure fig:surd-multiples {fig=s15-surd-multiples width=0.85}
Diagonali su una griglia. La diagonale di un quadrato ha lunghezza $\sqrt{2}$. La diagonale di un quadrato 2 per 2 passa a metà per un punto della griglia ed è formata da 2 di questi pezzi, quindi $\sqrt{8} = 2\sqrt{2}$. Le diagonali dei quadrati 3 per 3 e 5 per 5 danno $\sqrt{18} = 3\sqrt{2}$ e $\sqrt{50} = 5\sqrt{2}$.
:::

## La forma semplificata

::: definition def:surd-simplest (Forma semplificata)
Un radicale $k\sqrt{n}$, con $k$ numero razionale e $n \ge 2$ numero intero, è in **forma semplificata** quando $n$ non ha fattori quadrati più grandi di 1. Cioè, nessun quadrato $4, 9, 16, 25, \ldots$ divide $n$. Inoltre nessuna frazione si trova sotto il segno di radice e nessuna radice compare al denominatore.
:::

Quindi $5\sqrt{2}$, $3\sqrt{10}$ e $\frac{1}{2}\sqrt{3}$ sono in forma semplificata. I radicali $\sqrt{50}$, $2\sqrt{12}$ e $\sqrt{\frac{1}{2}}$ non lo sono: 25 divide 50, 4 divide 12 e $\sqrt{\frac{1}{2}}$ ha una frazione sotto il segno di radice.

Per portare $\sqrt{n}$ alla forma semplificata, scomponi $n$ in fattori primi. Ogni coppia di primi uguali dà un quadrato, che esce dalla radice come fattore.

::: example ex:surd-simplify
(a) $\sqrt{72} = \sqrt{2^3 \cdot 3^2} = \sqrt{2^2 \cdot 3^2} \cdot \sqrt{2} = 2 \cdot 3 \cdot \sqrt{2} = 6\sqrt{2}$.

(b) $\sqrt{300} = \sqrt{100 \cdot 3} = 10\sqrt{3}$.

(c) $\sqrt{252} = \sqrt{2^2 \cdot 3^2 \cdot 7} = 6\sqrt{7}$.

(d) $5\sqrt{48} = 5\sqrt{16 \cdot 3} = 5 \cdot 4\sqrt{3} = 20\sqrt{3}$.

(e) $\sqrt{\dfrac{3}{4}} = \dfrac{\sqrt{3}}{\sqrt{4}} = \dfrac{\sqrt{3}}{2}$.
:::

::: example ex:surd-not-simplest
Il radicale $2\sqrt{18}$ non è in forma semplificata, perché 9 divide 18. Il primo passo $2\sqrt{18} = 2\sqrt{9}\sqrt{2}$ è corretto, ma alcuni studenti si fermano a $2 \cdot 9\sqrt{2}$. La forma corretta è $2 \cdot 3\sqrt{2} = 6\sqrt{2}$, perché $\sqrt{9} = 3$, non 9.
:::

Una buona abitudine è cercare prima il più grande fattore quadrato. Se ne prendi uno più piccolo, devi continuare: $\sqrt{72} = \sqrt{4 \cdot 18} = 2\sqrt{18} = 2 \cdot 3\sqrt{2} = 6\sqrt{2}$. Il risultato è lo stesso, ma con più passaggi.

## Radicali simili

::: definition def:surd-like (Radicali simili)
Due radicali in forma semplificata sono **radicali simili** quando hanno lo stesso numero sotto il segno di radice. Quindi $k\sqrt{n}$ e $m\sqrt{n}$ sono radicali simili.
:::

Quindi $2\sqrt{3}$ e $-7\sqrt{3}$ sono radicali simili, e $\sqrt{8}$ e $\sqrt{50}$ diventano radicali simili dopo la semplificazione. I radicali $\sqrt{2}$ e $\sqrt{3}$ non sono radicali simili.

Sommiamo i radicali simili usando la proprietà distributiva, come sommiamo i termini simili in algebra: $k\sqrt{n} + m\sqrt{n} = (k + m)\sqrt{n}$. I radicali non simili restano come sono. La somma $\sqrt{2} + \sqrt{3}$ non può essere scritta come un singolo radicale $k\sqrt{n}$ (@exr:surd-sum-not-one).

::: example ex:surd-add
(a) $3\sqrt{5} + 4\sqrt{5} - \sqrt{5} = (3 + 4 - 1)\sqrt{5} = 6\sqrt{5}$.

(b) $\sqrt{12} + \sqrt{27} = 2\sqrt{3} + 3\sqrt{3} = 5\sqrt{3}$.

(c) $\sqrt{50} - \sqrt{18} + \sqrt{3} = 5\sqrt{2} - 3\sqrt{2} + \sqrt{3} = 2\sqrt{2} + \sqrt{3}$.

(d) $\sqrt{20} + \sqrt{\dfrac{1}{5}}$. Prima, $\sqrt{20} = 2\sqrt{5}$. Poi, $\sqrt{\dfrac{1}{5}} = \dfrac{1}{\sqrt{5}} = \dfrac{\sqrt{5}}{5}$, con il metodo della sezione successiva. Quindi la somma è $2\sqrt{5} + \frac{1}{5}\sqrt{5} = \frac{11}{5}\sqrt{5}$.
:::

## Prodotti di somme

Con la proprietà distributiva sviluppiamo i prodotti di somme con radicali, come facciamo con le lettere. Poi la regola del prodotto trasforma $\sqrt{a}\sqrt{b}$ in $\sqrt{ab}$, e $\sqrt{a}\sqrt{a}$ in $a$.

::: example ex:surd-expand
(a) $\sqrt{2}\left(3 + \sqrt{2}\right) = 3\sqrt{2} + 2$.

(b) $\left(2 + \sqrt{3}\right)\left(1 + \sqrt{3}\right) = 2 + 2\sqrt{3} + \sqrt{3} + 3 = 5 + 3\sqrt{3}$.

(c) $\left(1 + \sqrt{2}\right)^2 = \left(1 + \sqrt{2}\right)\left(1 + \sqrt{2}\right) = 1 + \sqrt{2} + \sqrt{2} + 2 = 3 + 2\sqrt{2}$.

(d) $\left(\sqrt{5} - \sqrt{2}\right)\left(\sqrt{5} + \sqrt{2}\right) = 5 + \sqrt{10} - \sqrt{10} - 2 = 3$.
:::

In (d) i radicali si annullano e resta un numero intero. Questa è l'idea della sezione successiva.

## Una somma di radici non è la radice della somma

::: pitfall pit:surd-sum ($\sqrt{a} + \sqrt{b} = \sqrt{a + b}$?)
No. Con $a = 9$ e $b = 16$ si ottiene $\sqrt{9} + \sqrt{16} = 3 + 4 = 7$, ma $\sqrt{9 + 16} = \sqrt{25} = 5$. La regola del prodotto $\sqrt{a}\sqrt{b} = \sqrt{ab}$ è vera, ma non esiste una regola simile per le somme. Allo stesso modo, $\sqrt{x^2 + 9}$ non è $x + 3$.
:::

L'esempio $3 + 4 > 5$ corrisponde a un triangolo rettangolo con lati 3, 4 e 5. La @fig:surd-triangle mostra che la stessa figura funziona per tutti i valori positivi di $a$ e $b$.

::: figure fig:surd-triangle {fig=s15-surd-triangle width=0.6}
Un triangolo rettangolo con cateti $\sqrt{a}$ e $\sqrt{b}$ ha ipotenusa $\sqrt{a + b}$, per il teorema di Pitagora. Il percorso lungo i due cateti è più lungo dell'ipotenusa, quindi $\sqrt{a} + \sqrt{b} > \sqrt{a + b}$. Qui $a = 9$ e $b = 16$.
:::

La figura usa il fatto che il percorso in linea retta è il più breve. Ecco una dimostrazione solo con i numeri.

::: proposition prop:surd-sum (Una somma di radici)
Siano $a > 0$ e $b > 0$. Allora $\sqrt{a} + \sqrt{b} > \sqrt{a + b}$.
:::

::: proof
Sia $s = \sqrt{a} + \sqrt{b}$, un numero positivo. Sviluppando,
$$ s^2 = \left(\sqrt{a} + \sqrt{b}\right)^2 = a + 2\sqrt{a}\sqrt{b} + b = a + b + 2\sqrt{ab}. $$
Poiché $ab > 0$, il numero $2\sqrt{ab}$ è positivo, quindi $a + b < s^2$. Entrambi i numeri sono positivi, quindi per la @prop:surd-increasing si ha $\sqrt{a + b} < \sqrt{s^2}$. Infine $\sqrt{s^2} = s$ per la @prop:surd-sqrt-square, perché $s > 0$. Quindi $\sqrt{a + b} < \sqrt{a} + \sqrt{b}$.
:::

::: check chk:surd-simplest
1. Scrivi in forma semplificata: $\sqrt{45}$, $\sqrt{98}$, $3\sqrt{24}$, $\sqrt{\dfrac{7}{9}}$.
2. Calcola $\sqrt{27} + \sqrt{75} - \sqrt{48}$.
3. Sviluppa $\left(3 - \sqrt{2}\right)^2$.
4. È vero che $\sqrt{16 + 9} = 4 + 3$? Spiega perché.
:::
