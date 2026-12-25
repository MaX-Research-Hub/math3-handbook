---
title: Dalle parole ai simboli
source: content/S11-expressions-and-equations/02-writing-expressions/01-from-words-to-symbols.md
source_hash: "154ac05d"
translator: agent
reviewed_by: ""
---

Il fratello di Lena ha $n$ anni e Lena ha 5 anni in meno. L'età di Lena è quindi «5 in meno di $n$». Nelle parole il 5 viene prima, ma nell'espressione viene dopo: Lena ha $n - 5$ anni. Si parte dall'età del fratello e si toglie 5. La @fig:wri-less-than mostra i due ordini su una retta dei numeri per $n = 8$.

::: figure fig:wri-less-than {fig=s11-wri-less-than width=0.75}
(a) «5 in meno di $n$» parte da $n$ e fa 5 passi a sinistra. Per $n = 8$ arriva a $3$. (b) L'espressione $5 - n$ parte da 5 e fa $n$ passi a sinistra. Per $n = 8$ arriva a $-3$.
:::

Se il fratello ha 8 anni, Lena ne ha 3. L'espressione $5 - n$ dà $-3$, che non è un'età. Una prova con un numero mostra che qui $5 - n$ è sbagliata.

## Parole per le quattro operazioni

Molte frasi indicano la stessa operazione. La tabella elenca le più comuni. In ogni riga, $a$ e $b$ rappresentano numeri.

| Parole | Espressione |
| --- | --- |
| la somma di $a$ e $b$; $a$ più $b$; $b$ in più di $a$; $a$ aumentato di $b$ | $a + b$ |
| la differenza tra $a$ e $b$; $a$ meno $b$; $b$ in meno di $a$; $a$ diminuito di $b$; togli $b$ da $a$ | $a - b$ |
| il prodotto di $a$ e $b$; $a$ per $b$ | $ab$ |
| il doppio di $a$; il triplo di $a$ | $2a$; $3a$ |
| il quoziente di $a$ per $b$; $a$ diviso $b$; $a$ diviso fra $b$ | $\frac{a}{b}$ |
| la metà di $a$; un terzo di $a$; $\frac{3}{4}$ di $a$ | $\frac{a}{2}$; $\frac{a}{3}$; $\frac{3}{4}a$ |

In una somma e in un prodotto, l'ordine non cambia il valore: $a + b$ e $b + a$ sono uguali. In una differenza e in un quoziente, l'ordine cambia il valore. Per queste due operazioni, trova il numero da cui si parte e scrivilo per primo. La parola «di» dopo una frazione significa «per»: $\frac{3}{4}$ di 20 è $\frac{3}{4} \cdot 20 = 15$.

Una tabella dei valori rende facile vedere la differenza tra $n - 5$ e $5 - n$. La @fig:wri-less-table elenca i valori di entrambe da $n = 0$ a $8$.

::: figure fig:wri-less-table {fig=s11-wri-less-table width=0.8}
I valori di $n - 5$ e $5 - n$ da $n = 0$ a $8$. Le due righe coincidono solo per $n = 5$, dove entrambi i valori sono $0$. In ogni altra colonna, un valore è l'opposto dell'altro.
:::

## Esempi svolti

::: example ex:wri-less-than-triple (Tre volte un numero in meno)
Scrivi «7 in meno di tre volte $n$» come espressione.

Passo 1. Trova il numero di partenza. L'espressione «7 in meno di» toglie 7 da qualcosa. Quel qualcosa è «tre volte $n$», cioè $3n$.

Passo 2. Scrivi l'operazione dopo il numero di partenza: $3n - 7$.

Passo 3. Prova con un numero. Per $n = 4$, tre volte 4 è 12, e 7 in meno di 12 è 5. L'espressione dà $3 \cdot 4 - 7 = 12 - 7 = 5$. Le due risposte coincidono.
:::

::: example ex:wri-doubled-sum (La somma, raddoppiata)
Scrivi «la somma di $a$ e $b$, raddoppiata» come espressione.

Passo 1. Trova che cosa si fa per primo. Le parole chiedono prima la somma $a + b$.

Passo 2. Applica il passo successivo a tutta la somma. Raddoppi tutto $a + b$, quindi scrivi $2(a + b)$. Le parentesi dicono che la somma viene prima.

Passo 3. Prova con dei numeri. Per $a = 3$ e $b = 4$, la somma è 7, e il doppio di 7 è 14. L'espressione dà $2(3 + 4) = 2 \cdot 7 = 14$. La riga $2a + b$ dà $6 + 4 = 10$, quindi $2a + b$ è un'espressione diversa: raddoppia solo $a$.
:::

La @sec:brackets-and-order mostra altre frasi che richiedono le parentesi.

## Una frase che non è un'espressione

La frase «5 in meno di $n$» indica un numero. La frase «5 è minore di $n$» invece confronta due numeri. La scriviamo $5 < n$. È vera per $n = 8$ e falsa per $n = 2$. Una frase è vera o falsa, ma un'espressione ha un valore. Quindi «5 è minore di $n$» non è un'espressione. Attenzione alla parolina «è».

::: pitfall pit:wri-less-than (L'ordine in «in meno di»)
Chi impara spesso scrive «5 in meno di $n$» come $5 - n$, perché il 5 viene prima nelle parole. Questo è sbagliato: l'espressione corretta è $n - 5$. La stessa trappola si trova in «togli 4 da $x$», che è $x - 4$, e in «dividi 12 per $n$», che è $\frac{12}{n}$. Prova la tua espressione con un numero come 8 o 10. Se le parole e l'espressione danno valori diversi, cambia l'ordine.
:::

::: check chk:wri-words
1. Scrivi come espressioni: 9 in più di $x$; 9 in meno di $x$; $x$ in meno di 9; la metà di $x$, poi aggiungi 1.
2. Scrivi «4 in meno del doppio di $n$» come espressione, e trova il suo valore per $n = 10$.
3. «6 è minore di $y$» è un'espressione? Spiega perché sì o perché no.
4. Scrivi «la somma di $a$ e $b$, triplicata» come espressione.
:::
