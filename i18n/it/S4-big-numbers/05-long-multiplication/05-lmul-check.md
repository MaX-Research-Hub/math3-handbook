---
title: Controlla il risultato e gioca
source: content/S4-big-numbers/05-long-multiplication/05-lmul-check.md
source_hash: "cc883cf9"
translator: agent
reviewed_by: ""
---

Una moltiplicazione in colonna ha molti passaggi e un passaggio sbagliato dà una risposta sbagliata. Quindi controlla ogni prodotto. Ecco due controlli rapidi. Il Capitolo 11 dice di più sul primo.

## Il risultato è all'incirca giusto?

Lan ha capito subito che il 322 di Ben era troppo piccolo. Non ha calcolato $46 \times 25$. Ha guardato le decine prima e dopo ogni numero. 46 sta tra 40 e 50, e 25 sta tra 20 e 30. Quindi il pavimento è più grande di un pavimento di 40 per 20 piastrelle, e più piccolo di uno di 50 per 30. La @fig:s4-lmul-estimate mostra questi due prodotti su una linea dei numeri.

::: figure fig:s4-lmul-estimate {fig=s4-lmul-estimate width=1}
Il prodotto $46 \times 25 = 1150$ sta tra $40 \times 20 = 800$ e $50 \times 30 = 1500$. La risposta di Ben, 322, è molto lontana da questa fascia.
:::

::: example ex:lmul-band (Trova la fascia)
Ben trova $38 \times 52 = 1976$. È all'incirca giusto? 38 sta tra 30 e 40, e 52 sta tra 50 e 60. Quindi il prodotto è tra $30 \times 50 = 1500$ e $40 \times 60 = 2400$. La risposta 1976 è nella fascia, quindi può essere giusta. Kim verifica in colonna: $38 \times 2 = 76$, $38 \times 50 = 1900$, e $76 + 1900 = 1976$.
:::

## Scambia i fattori

Puoi scambiare i due fattori di un prodotto (S3, Capitolo 4). Quindi $25 \times 46$ è uguale a $46 \times 25$. Ma la moltiplicazione in colonna di $25 \times 46$ ha altre righe: $25 \times 6 = 150$ e $25 \times 40 = 1000$. Guarda la @fig:s4-lmul-turn. Se i due modi danno lo stesso risultato, quasi sicuramente è giusto.

::: figure fig:s4-lmul-turn {fig=s4-lmul-turn width=0.85}
Lo stesso prodotto in due modi. (a) $46 \times 25$ ha le righe 230 e 920. (b) $25 \times 46$ ha le righe 150 e 1000. Tutti e due danno 1150.
:::

::: pitfall pit:lmul-band-not-enough (La fascia non scopre tutti gli errori)
Una volta Kim ha trovato $46 \times 25 = 1140$. Questa risposta è nella fascia da 800 a 1500, ma è sbagliata. La fascia fa scoprire gli errori grandi, come uno 0 che manca, ma non un piccolo errore in una cifra. Per gli errori piccoli, rifai il prodotto con i fattori scambiati.
:::

## Gioco: Il prodotto più grande

Un gioco per due giocatori, con le carte delle cifre da 1 a 9.

1. Prendete 4 carte dal mazzo. Tutti e due usate le stesse 4 carte.
2. Con le 4 carte ognuno forma due numeri di due cifre e li moltiplica in colonna.
3. Chi ha il prodotto più grande prende 1 punto. Ognuno controlla il lavoro dell'altro.
4. Rimettete a posto le carte, mescolatele e giocate di nuovo. Vince chi arriva per primo a 5 punti.

La @fig:s4-lmul-game mostra due tentativi con le carte 7, 3, 5 e 2.

::: figure fig:s4-lmul-game {fig=s4-lmul-game width=1}
Due tentativi con le carte 7, 3, 5 e 2. (a) $73 \times 52 = 3796$. (b) $72 \times 53 = 3816$. Questo è il prodotto più grande che le quattro carte possono formare.
:::

Metti le due cifre più grandi nelle decine, perché le decine valgono di più. Ma quale delle due cifre piccole va con quella più grande? Provate tutti e due i modi. Poi giocate di nuovo, e questa volta cercate il prodotto più piccolo.

::: check chk:lmul-check
1. Tra quali due prodotti di decine sta $67 \times 34$? Ben trova $67 \times 34 = 469$. È all'incirca giusto?
2. Calcola $27 \times 34$. Poi controllalo con $34 \times 27$.
3. Nel gioco, le carte sono 1, 4, 6 e 8. Trova il prodotto più grande.
:::
