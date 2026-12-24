---
title: "Sviluppare il prodotto"
source: content/S21-counting-and-probability/05-binomial-expansion/01-bnt-expand.md
source_hash: "808a887c"
translator: agent
reviewed_by: ""
---

In S15 hai sviluppato $(a + b)^2$. Saliamo di una potenza e vediamo da dove viene ogni termine.

## Le prime potenze

Moltiplica $(a + b)^2 = a^2 + 2ab + b^2$ per $a + b$:
$$ (a + b)^3 = a^3 + 2a^2 b + ab^2 + a^2 b + 2ab^2 + b^3 = a^3 + 3a^2 b + 3ab^2 + b^3. $$
Moltiplica ancora per $a + b$:
$$ (a + b)^4 = a^4 + 4a^3 b + 6a^2 b^2 + 4ab^3 + b^4. $$
I numeri davanti ai termini sono 1, 2, 1, poi 1, 3, 3, 1, poi 1, 4, 6, 4, 1. Sono le righe 2, 3 e 4 del triangolo di Tartaglia. Questo metodo dà ogni potenza a partire da quella precedente, ma è lento per $(a + b)^{10}$. Vogliamo conoscere i numeri in anticipo.

## Una lettera da ogni parentesi

Scrivi $(a + b)^3$ come prodotto di tre parentesi, $(a + b)(a + b)(a + b)$. Per svilupparlo, prendiamo una lettera dalla prima parentesi, una dalla seconda e una dalla terza, e moltiplichiamo le tre lettere. Facciamo questo in tutti i modi possibili e sommiamo tutti i prodotti.

Ogni modo di prendere le lettere è una stringa di tre lettere a e b. Per esempio, la stringa $aba$ prende $a$ dalla prima parentesi, $b$ dalla seconda e $a$ dalla terza, e dà il prodotto $a \cdot b \cdot a = a^2 b$. La @fig:bnt-tree mostra tutte le stringhe come un albero. Per il principio di moltiplicazione ci sono $2 \cdot 2 \cdot 2 = 8$ stringhe, quindi prima di raggruppare i termini, $(a + b)^3$ è una somma di 8 prodotti.

::: figure fig:bnt-tree {fig=s21-bnt-tree width=0.8}
L'albero delle scelte per $(a + b)(a + b)(a + b)$. A ogni parentesi l'albero prende $a$ oppure $b$. Gli 8 estremi sono le 8 stringhe, e ogni stringa dà un prodotto. Una stringa dà $a^3$, tre danno $a^2 b$, tre danno $ab^2$ e una dà $b^3$.
:::

Ora raggruppiamo. Il prodotto di una stringa dipende solo da quante lettere $b$ ci sono nella stringa. Le stringhe $aab$, $aba$ e $baa$ hanno una lettera $b$, e tutte e tre danno $a^2 b$. Quindi il coefficiente di $a^2 b$ è 3, il numero di stringhe con esattamente una $b$. Allo stesso modo, il coefficiente di $ab^2$ è il numero di stringhe con esattamente due lettere $b$, cioè ancora 3.

::: proposition prop:bnt-strings (Prodotti in $(a + b)^n$)
Sia $n \ge 1$. Sviluppiamo $(a + b)^n$ come prodotto di $n$ parentesi, senza ancora raggruppare i termini. Allora c'è un prodotto per ogni stringa di $n$ lettere a e b, quindi ci sono $2^n$ prodotti. Il prodotto di una stringa con $k$ lettere b e $n - k$ lettere a è $a^{n-k} b^k$. Quindi il coefficiente di $a^{n-k} b^k$ in $(a + b)^n$ è il numero di stringhe di lunghezza $n$ con esattamente $k$ lettere b.
:::

::: proof
Sviluppare un prodotto di parentesi significa: prendere un termine da ogni parentesi in ogni modo possibile, moltiplicare i termini che abbiamo preso e sommare tutti i prodotti. Un modo di prendere una lettera da ciascuna delle $n$ parentesi è una stringa di lunghezza $n$, in cui la lettera numero $i$ è quella che prendiamo dalla parentesi numero $i$. Per il principio di moltiplicazione ci sono $2^n$ stringhe di questo tipo. L'ordine dei fattori in un prodotto non conta, quindi una stringa con $k$ lettere b e $n - k$ lettere a dà $a^{n-k} b^k$. Quando raggruppiamo i termini, $a^{n-k} b^k$ compare una volta per ogni stringa di questo tipo.
:::

::: example ex:bnt-four (Il termine $a^2 b^2$ di $(a + b)^4$)
Le stringhe di lunghezza 4 con esattamente due lettere b sono
$$ aabb, \quad abab, \quad abba, \quad baab, \quad baba, \quad bbaa. $$
Sono 6, quindi il coefficiente di $a^2 b^2$ in $(a + b)^4$ è 6, come abbiamo trovato moltiplicando.
:::

Quindi la domanda «qual è il coefficiente di $a^{n-k} b^k$?» è una domanda di conteggio. La risposta è nel @thm:cmb-formula: una stringa con $k$ lettere b è determinata dalle $k$ posizioni delle lettere b tra le $n$ posizioni disponibili, e ci sono $\binom{n}{k}$ modi per sceglierle. La sezione successiva enuncia questo come teorema.

::: pitfall pit:bnt-freshman (La potenza di una somma non è la somma delle potenze)
Molti studenti scrivono $(a + b)^2 = a^2 + b^2$, oppure $(a + b)^3 = a^3 + b^3$. Verifica con i numeri: $(1 + 1)^3 = 8$, ma $1^3 + 1^3 = 2$. Le stringhe mostrano che cosa si perde. I termini $a^n$ e $b^n$ vengono dalle due stringhe $aa \dots a$ e $bb \dots b$. Le altre $2^n - 2$ stringhe danno i termini misti, e sono la maggior parte dei prodotti.
:::

::: check chk:bnt-expand
1. Moltiplica $(a + b)^4$ per $a + b$ e trova $(a + b)^5$.
2. Elenca le stringhe di lunghezza 4 con esattamente una lettera b. Qual è il coefficiente di $a^3 b$ in $(a + b)^4$?
3. Quanti prodotti ha $(a + b)^6$ prima di raggruppare i termini? Quanti sono uguali ad $a^3 b^3$?
4. L'uguaglianza $(x + 2)^2 = x^2 + 4$ è vera per ogni $x$? Trova tutti gli $x$ per cui è vera.
:::
