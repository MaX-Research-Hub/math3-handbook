---
title: Contare in avanti per sottrarre
source: content/S2-adding-and-subtracting/05-break-a-ten/04-count-up-to-subtract.md
source_hash: "a7eb13b4"
translator: agent
reviewed_by: ""
---

Ben legge un libro di 62 pagine. Ha già letto 38 pagine. Quante pagine restano? Puoi trovare $62 - 38$ con un cambio: 62 è 5 decine e 12 unità, quindi $12 - 8 = 4$ e $5 - 3 = 2$. La risposta è 24. Ecco un secondo modo, senza nessun cambio.

Pensa alla domanda in un altro modo: quanto manca da 38 a 62? Disegna una linea senza numeri e metti 38 vicino all'estremità sinistra. Poi salta in avanti fino a 62 con passi facili, come nella @fig:break-count-up.

::: figure fig:break-count-up {fig=s2-break-count-up width=0.85}
$62 - 38$ contando in avanti su una linea dei numeri vuota: 2 da 38 a 40, 20 da 40 a 60, e 2 da 60 a 62.
:::

Prima salta da 38 alla decina successiva, 40: è un salto di 2. Poi salta per decine da 40 a 60: è un salto di 20. Infine salta da 60 a 62: è un salto di 2. Somma i salti: $2 + 20 + 2 = 24$. Quindi $62 - 38 = 24$, e a Ben restano 24 pagine. Entrambi i modi danno 24.

::: proposition prop:brk-count-up (Contare in avanti per sottrarre)
Per togliere un numero più piccolo da uno più grande, conta in avanti, a salti, dal numero più piccolo al numero più grande. Somma i salti. Il totale è la differenza.
:::

::: proof (Perché funziona)
Guarda $62 - 38$. I salti ti portano da 38 a 62, quindi $38 + 24 = 62$. In una famiglia di operazioni, un'addizione dà anche una sottrazione: se $38 + 24 = 62$, allora $62 - 24 = 38$ e $62 - 38 = 24$. Una differenza dice quanto sono distanti due numeri (@sec:how-many-more).
:::

Contare in avanti è un buon modo quando i due numeri sono vicini. Guarda $503 - 497$. Con il cambio c'è di mezzo uno zero, e come si fa lo vedi nel Capitolo 6. Contare in avanti è veloce: da 497 a 500 sono 3, e da 500 a 503 sono altri 3, come nella @fig:break-count-up-close. Quindi $503 - 497 = 6$.

::: figure fig:break-count-up-close {fig=s2-break-count-up-close width=0.55}
$503 - 497$ contando in avanti: 3 per arrivare a 500, poi altri 3 per arrivare a 503.
:::

::: example ex:brk-sticker-book (Un album di adesivi)
L'album di adesivi di Lan ha posto per 75 adesivi. Lei ne ha già 48. Quanti adesivi in più può metterci? Conta in avanti da 48: 2 per arrivare a 50, poi 20 per arrivare a 70, poi 5 per arrivare a 75. Questo fa $2 + 20 + 5 = 27$. Lan può mettere altri 27 adesivi.
:::

Quale modo è migliore? Dipende dai numeri. Se togli un numero piccolo, come in $91 - 6$, scomponi una decina. Se i due numeri sono vicini, come in $81 - 79$, conta in avanti. Provali tutti e due: con il secondo controlli la risposta del primo.

## Gioco: Scomponi e togli

Vi servono i blocchi in base dieci, oppure mazzi da dieci bastoncini e bastoncini sciolti, e un dado. Giocate in due o tre. Ogni giocatore inizia con 5 barre, cioè 50. Giocate a turno.

Al tuo turno, lancia il dado e togli tanti cubetti piccoli quanti ne indica il dado. Se non hai abbastanza cubetti piccoli, prima cambia una barra con dieci cubetti piccoli. Poi di' ad alta voce il tuo nuovo numero. Gli altri giocatori lo controllano. Se il dado mostra un numero più grande di quello che ti resta, salti il turno. Vince chi resta per primo senza niente. La @fig:break-game mostra un turno.

::: figure fig:break-game {fig=s2-break-game width=0.85}
Un turno del gioco. (a) Kim ha 4 barre e 3 cubetti piccoli, e il dado mostra 5. (b) Cambia una barra con dieci cubetti piccoli (bianchi) e toglie 5 cubetti piccoli.
:::

Nella @fig:break-game (a), Kim ha 43, e il dado mostra 5. Ha solo 3 cubetti piccoli. Quindi cambia una barra, e ora ha 3 barre e 13 cubetti piccoli. Toglie 5 cubetti piccoli, come nella @fig:break-game (b). Dice «38». Gli altri controllano: $43 - 5 = 38$.

::: check chk:brk-count-up
1. Trova $71 - 46$ contando in avanti. Disegna i salti.
2. Trova $302 - 296$ contando in avanti.
3. Trova $81 - 79$. Quale modo è più veloce per te, il cambio o contare in avanti?
:::
