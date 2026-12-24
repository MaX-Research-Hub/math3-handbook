---
title: "Distribuire oggetti uguali"
source: content/S21-counting-and-probability/03-choosing-subsets/05-cmb-stars.md
source_hash: "cb0b712f"
translator: agent
reviewed_by: ""
---

Una madre distribuisce 7 mele uguali ai suoi 3 figli. Un figlio può non ricevere nessuna mela. In quanti modi può distribuire le mele?

Le mele sono uguali, quindi una ripartizione è determinata dai numeri di mele che i figli ricevono. Per esempio, 2 mele al primo figlio, 4 al secondo e 1 al terzo è una ripartizione. La scriviamo $(2, 4, 1)$. L'ordine dei numeri conta, perché i figli sono persone diverse. Ma non si tratta di un elenco di oggetti distinti, né di un sottoinsieme. Serve una nuova corrispondenza.

## Stelle e barre

Disegna le 7 mele come 7 stelle in fila. Metti 2 barre tra le stelle per dividere la fila in 3 parti. Le stelle prima della prima barra vanno al primo figlio, le stelle tra le barre vanno al secondo figlio, e le stelle dopo la seconda barra vanno al terzo figlio. Per esempio,
$$ \star\star \mid \star\star\star\star \mid \star \quad \text{dà} \quad (2, 4, 1), \qquad \star\star\star\star\star\star\star \mid \mid \quad \text{dà} \quad (7, 0, 0). $$
Due barre affiancate danno a un figlio nessuna mela. Ogni ripartizione corrisponde esattamente a una fila di 7 stelle e 2 barre, e ogni fila di questo tipo corrisponde esattamente a una ripartizione. Questo metodo di conteggio si chiama **stelle e barre**. La @fig:cmb-stars mostra tre di queste file.

::: figure fig:cmb-stars {fig=s21-cmb-stars width=0.75}
Tre ripartizioni di 7 mele uguali tra 3 figli, ciascuna come una fila di 7 stelle e 2 barre. I numeri a destra sono le parti dei tre figli.
:::

Una fila di 7 stelle e 2 barre ha 9 posizioni, ed è determinata quando conosciamo le 2 posizioni delle barre. Quindi ci sono $\binom{9}{2} = 36$ ripartizioni.

::: theorem thm:cmb-stars (Distribuire oggetti uguali)
Sia $n \ge 0$ e $k \ge 1$. Il numero di modi per distribuire $n$ oggetti uguali a $k$ persone diverse, dove una persona può non ricevere nessun oggetto, è
$$ \binom{n + k - 1}{k - 1}. $$
Questo è anche il numero di soluzioni di $x_1 + x_2 + \dots + x_k = n$ in numeri interi $x_1, \dots, x_k \ge 0$.
:::

::: proof
Una ripartizione è un elenco $(x_1, \dots, x_k)$ di numeri interi $x_j \ge 0$ con somma $n$, dove $x_j$ è il numero di oggetti della persona $j$. Quindi i due numeri del teorema sono lo stesso numero. Mettiamo in corrispondenza ogni ripartizione con la fila di $x_1$ stelle, una barra, $x_2$ stelle, una barra, e così via, con $x_k$ stelle alla fine. La fila ha $n$ stelle e $k - 1$ barre. Viceversa, ogni fila di $n$ stelle e $k - 1$ barre dà una ripartizione: basta contare le stelle prima della prima barra, tra le barre e dopo l'ultima barra. Quindi la corrispondenza è biunivoca. Una fila ha $n + k - 1$ posizioni, ed è determinata dalle $k - 1$ posizioni delle barre. Per il @thm:cmb-formula ci sono $\binom{n + k - 1}{k - 1}$ file.
:::

## Ogni persona riceve almeno un oggetto

::: corollary cor:cmb-stars-positive (Almeno un oggetto ciascuno)
Sia $1 \le k \le n$. Il numero di modi per distribuire $n$ oggetti uguali a $k$ persone diverse, in modo che ogni persona riceva almeno un oggetto, è $\binom{n - 1}{k - 1}$.
:::

::: proof
Prima diamo un oggetto a ogni persona. Poi distribuiamo liberamente gli altri $n - k$ oggetti. Ogni ripartizione del primo tipo viene da una sola ripartizione degli $n - k$ oggetti. Per il @thm:cmb-stars ci sono $\binom{(n - k) + k - 1}{k - 1} = \binom{n - 1}{k - 1}$ ripartizioni.
:::

Per le mele, ci sono $\binom{6}{2} = 15$ ripartizioni in cui ogni figlio riceve almeno una mela.

::: example ex:cmb-equation (Soluzioni di un'equazione)
Quante soluzioni ha $x + y + z = 10$ in numeri interi $x, y, z \ge 0$? Per il @thm:cmb-stars con $n = 10$ e $k = 3$, ce ne sono $\binom{12}{2} = 66$. Se $x, y, z \ge 1$, ce ne sono $\binom{9}{2} = 36$, per il @cor:cmb-stars-positive.
:::

::: example ex:cmb-ice-cream (Gelato con ripetizioni)
Una gelateria ha 4 gusti. Compri 6 coppe, e due coppe possono avere lo stesso gusto. In quanti modi puoi scegliere le coppe?

Le coppe dello stesso gusto sono uguali, e l'ordine delle coppe non conta. Quindi una scelta è determinata dai numeri di coppe di ogni gusto. Questi numeri sono numeri interi con somma 6. Distribuisci 6 coppe tra i 4 gusti: ci sono $\binom{6 + 3}{3} = \binom{9}{3} = 84$ modi.
:::

::: pitfall pit:cmb-stars-different (Le stelle sono oggetti uguali)
Una nonna dà 7 libri diversi ai suoi 3 nipoti. Il metodo di stelle e barre non conta questi regali, perché in una fila di stelle uguali non si vede quale libro va a chi. Qui per ogni libro si sceglie uno dei 3 nipoti, quindi ci sono $3^7 = 2187$ modi, per il @thm:mpr-strings. Usa stelle e barre solo quando gli oggetti da distribuire sono uguali.
:::

::: check chk:cmb-stars
1. In quanti modi 5 monete uguali possono finire in 3 scatole diverse?
2. In quanti modi, se ogni scatola riceve almeno una moneta?
3. Quante soluzioni ha $a + b + c + d = 8$ in numeri interi $a, b, c, d \ge 0$?
4. Un panificio ha 3 tipi di pane. In quanti modi puoi comprare 10 pagnotte?
:::
