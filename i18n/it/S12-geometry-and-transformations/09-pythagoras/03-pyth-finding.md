---
title: Trovare un lato
source: content/S12-geometry-and-transformations/09-pythagoras/03-pyth-finding.md
source_hash: "601fd443"
translator: agent
reviewed_by: ""
---

Il teorema di Pitagora mette in relazione tre lunghezze. Se conosci due lati di un triangolo rettangolo, puoi trovare il terzo. Prima stabilisci quale lato è l'ipotenusa: è quello opposto all'angolo retto.

## L'ipotenusa dai cateti

Se i cateti sono $a$ e $b$, allora $c^2 = a^2 + b^2$. L'ipotenusa $c$ è positiva, quindi per il @thm:sqr-one-root,
$$
c = \sqrt{a^2 + b^2} .
$$

::: example ex:pyth-hypotenuse (Un triangolo ruotato)
Trova l'ipotenusa del triangolo nella @fig:pyth-which (a).

Soluzione. L'angolo retto è in alto a destra. I due lati che lo formano, 15 e 8, sono i cateti. Il lato opposto all'angolo retto è l'ipotenusa $c$. Quindi $c^2 = 15^2 + 8^2 = 225 + 64 = 289$, e $c = \sqrt{289} = 17$.
:::

::: figure fig:pyth-which {fig=s12-pyth-which width=0.85}
Due triangoli rettangoli in posizioni ruotate. (a) I cateti sono 15 e 8, e l'ipotenusa è incognita. (b) L'ipotenusa è 10 e un cateto è 6, e l'altro cateto è incognito.
:::

La risposta spesso non è un numero intero. Un triangolo rettangolo con cateti 2 e 3 ha ipotenusa $\sqrt{4 + 9} = \sqrt{13}$. Il Capitolo 8 ha mostrato che $\sqrt{13}$ non è una frazione (@thm:irr-whole-root). Quindi la risposta esatta è $\sqrt{13}$, e $3.61$ è solo un valore approssimato. Dai la risposta esatta con una radice, e aggiungi un valore decimale quando il problema chiede una misura.

## Un cateto dall'ipotenusa

Se l'ipotenusa $c$ e il cateto $a$ sono noti, allora $b^2 = c^2 - a^2$, e
$$
b = \sqrt{c^2 - a^2} .
$$
Sottrai il quadrato del cateto dal quadrato dell'ipotenusa, non il contrario.

::: example ex:pyth-leg (Il cateto mancante)
Trova il cateto incognito nella @fig:pyth-which (b).

Soluzione. L'angolo retto è a destra, e il lato opposto, 10, è l'ipotenusa. I cateti sono 6 e l'incognita $b$. Quindi $6^2 + b^2 = 10^2$, e $b^2 = 100 - 36 = 64$. Allora $b = \sqrt{64} = 8$.
:::

::: example ex:pyth-ladder (Una scala appoggiata a un muro)
Una scala di 5 m è appoggiata a un muro, e la sua base è a 1.4 m dal muro, come nella @fig:pyth-ladder. Il muro è perpendicolare al suolo. A che altezza sul muro arriva la scala?

Soluzione. La scala è l'ipotenusa, 5 m. I cateti sono la distanza 1.4 m sul suolo e l'altezza $h$ sul muro. Quindi $1.4^2 + h^2 = 5^2$, da cui $h^2 = 25 - 1.96 = 23.04$. Allora $h = \sqrt{23.04} = 4.8$, perché $4.8^2 = 23.04$. La scala arriva a 4.8 m sul muro.
:::

::: figure fig:pyth-ladder {fig=s12-pyth-ladder width=0.32}
Una scala di 5 m con la base a 1.4 m da un muro. Arriva all'altezza $h$ sul muro.
:::

## La diagonale di un rettangolo

Una diagonale divide un rettangolo in due triangoli rettangoli. Quindi un rettangolo con lati $a$ e $b$ ha una diagonale di lunghezza $\sqrt{a^2 + b^2}$. Per un quadrato di lato $s$, questo dà $\sqrt{s^2 + s^2} = \sqrt{2s^2} = \sqrt{2} \cdot s$, come nel Capitolo 8.

::: example ex:pyth-screen (Uno schermo)
La dimensione di uno schermo televisivo è la lunghezza della sua diagonale. Uno schermo è largo 89 cm e alto 50 cm. Qual è la sua dimensione?

Soluzione. La diagonale è $\sqrt{89^2 + 50^2} = \sqrt{7921 + 2500} = \sqrt{10\,421}$ cm. Ora $102^2 = 10\,404$ e $103^2 = 10\,609$, quindi la diagonale è un po' più di 102 cm. Con una cifra decimale è $102.1$ cm.
:::

## Due errori

::: pitfall pit:pyth-sum (L'ipotenusa non è la somma dei cateti)
Uno studente scrive $\sqrt{3^2 + 4^2} = 3 + 4 = 7$. Questo è sbagliato: $\sqrt{9 + 16} = \sqrt{25} = 5$. La radice di una somma non è la somma delle radici (@pit:sqr-sum). Anche la figura lo mostra: il percorso lungo i due cateti è più lungo del percorso lungo l'ipotenusa.
:::

L'ultima frase è la disuguaglianza triangolare del Capitolo 3 (@thm:ruc-triangle-inequality): $c < a + b$. Il teorema dice di più. Da $c^2 = a^2 + b^2$ e $b^2 > 0$, si ottiene $c^2 > a^2$, quindi $c > a$ per la @prop:sqr-root-order. Allo stesso modo, $c > b$.

::: proposition prop:pyth-longest (L'ipotenusa è il lato più lungo)
In un triangolo rettangolo, l'ipotenusa è più lunga di ogni cateto, e più corta dei due cateti insieme.
:::

::: pitfall pit:pyth-no-right-angle (Nessun angolo retto, nessun teorema)
La regola $a^2 + b^2 = c^2$ vale solo per un triangolo rettangolo, e $c$ deve essere il lato opposto all'angolo retto. I triangoli della @fig:pyth-not-right non hanno un angolo retto, e la regola è falsa per loro. Prima di usare la regola, trova l'angolo retto. Se un triangolo non ha un angolo retto, la regola non dà il suo terzo lato.
:::

::: check chk:pyth-finding
1. Un triangolo rettangolo ha cateti 7 e 24. Trova l'ipotenusa.
2. Un triangolo rettangolo ha ipotenusa 13 e un cateto 12. Trova l'altro cateto.
3. Un triangolo rettangolo ha cateti 1 e 3. Dai l'ipotenusa esatta, e un valore con due cifre decimali.
4. Uno studente dice: «I lati sono 5, 12 e 13, quindi $5^2 + 13^2 = 12^2$.» Che cosa c'è di sbagliato?
:::
