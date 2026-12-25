---
title: Decine per centinaia
source: content/S4-big-numbers/04-multiply-by-ten/04-tens4-tens-and-hundreds.md
source_hash: "a6073ef4"
translator: agent
reviewed_by: ""
---

In S3 hai trovato $3 \times 40$: è $3 \times 4 = 12$ decine, cioè 120. In questa sezione tutti e due i numeri terminano con zeri, come in $30 \times 400$.

## Blocchi di mille

Guarda la @fig:tens4-array. Mostra un rettangolo lungo 400 e alto 30, come in S3, Capitolo 9. Dividi 400 in 4 parti da 100, e 30 in 3 parti da 10. Ottieni 3 righe di 4 blocchi.

::: figure fig:tens4-array {fig=s4-tens4-array width=0.85}
Un rettangolo lungo 400 e alto 30, diviso in 3 righe e 4 colonne di blocchi. Ogni blocco è 10 per 100, quindi vale 1000. Ci sono $3 \times 4 = 12$ blocchi: $12\,000$.
:::

Ogni blocco è 10 per 100, quindi vale $10 \times 100 = 1000$. Ci sono $3 \times 4 = 12$ blocchi. Quindi il rettangolo vale 12 migliaia: $30 \times 400 = 12\,000$.

::: proposition prop:tens4-multiples (Prima le cifre, poi gli zeri)
Per moltiplicare due numeri che terminano con zeri, come $30 \times 400$, moltiplica i numeri davanti agli zeri: $3 \times 4 = 12$. Poi moltiplica per 10 una volta per ogni 0 in fondo ai due numeri. Qui ci sono tre zeri: $12 \times 1000 = 12\,000$.
:::

::: proof (Perché funziona)
30 è 3 decine e 400 è 4 centinaia. Nella @fig:tens4-array, le 3 decine dividono il rettangolo in 3 righe, e le 4 centinaia lo dividono in 4 colonne. Quindi ci sono $3 \times 4$ blocchi, e ogni blocco è $10 \times 100 = 1000$. I tre zeri di 10 e 100 sono i tre zeri di 30 e 400.
:::

::: example ex:tens4-multiples (Decine per centinaia)
Calcola (a) $20 \times 300$, (b) $60 \times 700$ e (c) $200 \times 3000$.

*Risposta.* (a) $2 \times 3 = 6$, e tre zeri: 6000. (b) $6 \times 7 = 42$, e tre zeri: $42\,000$. (c) $2 \times 3 = 6$, e cinque zeri: $600\,000$.
:::

::: pitfall pit:tens4-table-zero (Lo zero che viene dalla tabellina)
Ben scrive $50 \times 40 = 200$. Ha trovato $5 \times 4 = 20$ e ha messo uno 0 dopo. Ma 50 e 40 hanno due zeri, quindi a 20 ne servono altri due: $50 \times 40 = 2000$. Lo 0 di 20 viene dalla tabellina, non è uno dei due zeri.
:::

## Gioco: Le carte dello zero

Giocatori: 2 o più. Vi servono carte con le cifre da 1 a 9, e per ogni giocatore una carta «0» e una carta «00». L'obiettivo è $10\,000$.

1. Ogni giocatore prende tre carte cifra.
2. Scegli due delle tue carte cifra. Metti la carta 0 dopo una e la carta 00 dopo l'altra. Ottieni due numeri, come 30 e 400.
3. Moltiplica i tuoi due numeri e di' il prodotto.
4. Vince il turno chi ha il prodotto più vicino a $10\,000$.
5. Rimettete a posto le carte cifra, mescolatele e giocate di nuovo.

La @fig:tens4-game mostra un turno del gioco.

::: figure fig:tens4-game {fig=s4-tens4-game width=0.95}
(a) Ben ha scelto le carte 3 e 4: $30 \times 400 = 12\,000$, che è 2000 in più dell'obiettivo. (b) Kim ha scelto le carte 2 e 5: $20 \times 500 = 10\,000$, proprio l'obiettivo.
:::

In questo turno, Ben aveva le carte 3, 4 e 7. Ha scelto 3 e 4, perché $3 \times 4 = 12$ è vicino a 10. Kim aveva 2, 5 e 8, e $2 \times 5 = 10$. Kim vince questo turno.

Parlatene. Conta a quale cifra dai la carta 00? Prova $30 \times 400$ e $300 \times 40$. Quali due cifre conviene scegliere per arrivare vicino a $10\,000$?

::: check chk:tens4-tens-and-hundreds
1. Calcola $40 \times 200$ e $90 \times 300$.
2. Calcola $50 \times 60$ e $500 \times 60$.
3. Nel gioco, Lan ha le carte 3, 6 e 9. Quali due carte le conviene scegliere?
:::
