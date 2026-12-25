---
title: Divisori comuni
source: content/S10-integers-and-rational-numbers/08-gcd-lcm/01-common-divisors.md
source_hash: "c32504e6"
translator: agent
reviewed_by: ""
---

Le piastrelle della pagina iniziale devono avere un lato che divide sia 12 sia 18. Elenca i divisori di ogni numero. I divisori di 12 sono 1, 2, 3, 4, 6 e 12. I divisori di 18 sono 1, 2, 3, 6, 9 e 18. I numeri presenti in entrambi gli elenchi sono 1, 2, 3 e 6. Questi sono i divisori comuni di 12 e 18, e il più grande è 6. La @fig:gcl-divisors mostra i due elenchi in due cerchi che si sovrappongono.

::: figure fig:gcl-divisors {fig=s10-gcl-divisors width=0.55}
I divisori di 12 e i divisori di 18. I divisori comuni sono nella zona di sovrapposizione, e il più grande è 6.
:::

::: definition def:gcl-gcd (Massimo comune divisore) {lean="none: the school definition as the largest common divisor; Mathlib defines Nat.gcd by Euclid's method and proves Nat.dvd_gcd"}
Un divisore comune di due numeri è un numero che divide entrambi. Il **massimo comune divisore**, in breve MCD, di due numeri $a$ e $b$ è il più grande tra i loro divisori comuni. Lo scriviamo $\gcd(a, b)$.
:::

Quindi $\gcd(12, 18) = 6$. Due numeri hanno sempre il divisore comune 1, quindi il massimo comune divisore è sempre almeno 1. Quando è esattamente 1, i numeri hanno un nome speciale.

::: definition def:gcl-coprime (Primi tra loro) {lean="none: the school definition; Mathlib has Nat.Coprime a b, which means Nat.gcd a b = 1"}
Due numeri $a$ e $b$ sono **primi tra loro** quando $\gcd(a, b) = 1$. In altre parole, il loro unico divisore comune è 1.
:::

::: example ex:gcl-gcd (Massimi comuni divisori)
1. $\gcd(8, 12) = 4$: i divisori comuni sono 1, 2 e 4.
2. $\gcd(15, 25) = 5$.
3. $\gcd(7, 21) = 7$, perché 7 divide 21. Quando $a$ divide $b$, $\gcd(a, b) = a$.
4. $\gcd(8, 9) = 1$, quindi 8 e 9 sono primi tra loro.
5. Due numeri primi diversi sono sempre primi tra loro. Per esempio, $\gcd(5, 7) = 1$.
:::

::: example ex:gcl-gcd-non (Un controesempio)
Leo dice che 8 e 9 non sono primi tra loro, perché nessuno dei due è un numero primo. Ma «primi tra loro» riguarda la coppia, non i singoli numeri. I divisori di 8 sono 1, 2, 4, 8, e i divisori di 9 sono 1, 3, 9. L'unico divisore comune è 1, quindi 8 e 9 sono primi tra loro. Invece 6 e 15 non sono primi tra loro, perché 3 divide entrambi.
:::

## Frazioni ai minimi termini

Una frazione è ridotta ai minimi termini quando il suo numeratore e il suo denominatore sono primi tra loro. Per ridurre una frazione ai minimi termini, dividi il numeratore e il denominatore per il loro massimo comune divisore. Per esempio, $\gcd(12, 18) = 6$, quindi $\tfrac{12}{18} = \tfrac{12 \div 6}{18 \div 6} = \tfrac{2}{3}$.

::: proposition prop:gcl-simplest (Dividere per il MCD porta ai minimi termini)
Sia $g = \gcd(a, b)$. Allora $a \div g$ e $b \div g$ sono primi tra loro.
:::

::: proof
Supponiamo che $a \div g$ e $b \div g$ abbiano un divisore comune $d$ maggiore di 1. Allora $a \div g = d \times m$ e $b \div g = d \times n$ per alcuni numeri $m$ e $n$. Quindi $a = (d \times g) \times m$ e $b = (d \times g) \times n$. Allora $d \times g$ è un divisore comune di $a$ e $b$, ed è maggiore di $g$. È impossibile, perché $g$ è il più grande. Quindi $a \div g$ e $b \div g$ sono primi tra loro.
:::

## Un metodo per ridurre ai minimi termini

::: example ex:gcl-method-simplest (Semplificare una frazione)
Riduci $\tfrac{84}{126}$ ai minimi termini.

Passo 1. Elenca i divisori di 84: 1, 2, 3, 4, 6, 7, 12, 14, 21, 28, 42 e 84.

Passo 2. Trova il più grande tra loro che divide anche 126. Prova dal più grande: 84 non divide 126, ma $126 = 3 \times 42$. Quindi $\gcd(84, 126) = 42$.

Passo 3. Dividi: $84 \div 42 = 2$ e $126 \div 42 = 3$.

Passo 4. Quindi $\tfrac{84}{126} = \tfrac{2}{3}$, e 2 e 3 sono primi tra loro.
:::

::: pitfall pit:gcl-greatest (Massimo, non solo comune)
3 è un divisore comune di 12 e 18, ma non è il più grande. Se dividi $\tfrac{12}{18}$ per 3, ottieni $\tfrac{4}{6}$, che non è ridotta ai minimi termini. Cerca il divisore comune più grande, oppure semplifica di nuovo finché il numeratore e il denominatore non sono primi tra loro.
:::

::: check chk:gcl-common-divisors
1. Elenca i divisori comuni di 24 e 36, e trova $\gcd(24, 36)$.
2. 14 e 25 sono primi tra loro? E 14 e 21?
3. Riduci $\tfrac{24}{36}$ e $\tfrac{45}{60}$ ai minimi termini.
4. Un rettangolo di 20 per 30 unità è coperto con piastrelle quadrate uguali. Qual è la piastrella più grande possibile?
:::
