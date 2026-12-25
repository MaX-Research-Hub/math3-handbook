---
title: Confrontare e ordinare numeri grandi
source: content/S4-big-numbers/02-reading-big-numbers/05-grp-compare.md
source_hash: "28013b6d"
translator: agent
reviewed_by: ""
---

Per confrontare numeri grandi usiamo di nuovo le posizioni.

## Più cifre, numero maggiore

Qual è maggiore, $98\,765$ o $102\,345$? Il primo numero ha cifre grandi, ma ha solo cinque cifre. Il secondo numero ha sei cifre. Guarda i due numeri sulla linea dei numeri nella @fig:s4-grp-more-digits.

::: figure fig:s4-grp-more-digits {fig=s4-grp-more-digits width=1}
Una linea dei numeri da 0 a $200\,000$. Tutti i numeri di cinque cifre sono minori di $100\,000$. I numeri di sei cifre partono da $100\,000$. Quindi $98\,765$ è a sinistra di $102\,345$.
:::

::: proposition prop:grp-more-digits (Più cifre, numero maggiore)
Prendi due numeri naturali che non iniziano con 0. Se un numero ha più cifre dell'altro, allora è il numero maggiore.
:::

::: proof (Perché funziona)
Ogni numero di cinque cifre è al massimo $99\,999$, quindi è minore di $100\,000$. Ogni numero di sei cifre è almeno $100\,000$. Quindi ogni numero di sei cifre è a destra di ogni numero di cinque cifre sulla linea dei numeri, come nella @fig:s4-grp-more-digits. Lo stesso vale per due lunghezze qualsiasi: un numero con più cifre ha una cifra in una posizione che il numero più corto non ha.
:::

::: pitfall pit:grp-first-digit (Conta prima le cifre)
Kim confronta $98\,765$ e $102\,345$. Guarda le prime cifre, 9 e 1, e dice che $98\,765$ è maggiore. Ma le prime cifre non sono nella stessa posizione. Il 9 vale $90\,000$ e l'1 vale $100\,000$. Conta prima le cifre, oppure allinea i numeri a destra.
:::

## Stesso numero di cifre: confronta da sinistra

Lan e Ben contano i passi durante una lunga camminata. Lan ha fatto $346\,012$ passi e Ben $345\,678$ passi. Entrambi i numeri hanno sei cifre. Mettili in colonna, uno sotto l'altro, come nella @fig:s4-grp-compare.

::: figure fig:s4-grp-compare {fig=s4-grp-compare width=1}
$346\,012$, i passi di Lan, sopra $345\,678$, i passi di Ben. Da sinistra, le centinaia di migliaia sono uguali e le decine di migliaia sono uguali. La prima posizione diversa è quella delle migliaia: 6 è maggiore di 5.
:::

Parti da sinistra, dalla posizione più grande. Le centinaia di migliaia sono 3 e 3: uguali. Le decine di migliaia sono 4 e 4: uguali. Le migliaia sono 6 e 5. Qui i numeri non sono uguali, e $6 > 5$. Quindi $346\,012 > 345\,678$ e Lan ha fatto più passi.

Perché le altre posizioni non contano? Lan ha almeno $346\,000$ passi. Ben ne ha meno di $346\,000$, perché le sue prime tre cifre sono 345. Tutte le posizioni a destra, insieme, valgono meno di mille.

::: example ex:grp-compare (Qual è maggiore?)
Metti $>$ o $<$ tra $5\,090\,300$ e $5\,089\,999$.

*Risposta.* Entrambi hanno sette cifre. I milioni sono 5 e 5, uguali. Le centinaia di migliaia sono 0 e 0, uguali. Le decine di migliaia sono 9 e 8, e $9 > 8$. Quindi $5\,090\,300 > 5\,089\,999$. I molti 9 a destra non contano.
:::

## Mettere in ordine numeri grandi

Per ordinare più numeri, confrontali a due alla volta. La @fig:s4-grp-order mostra quattro città su una linea dei numeri. La città A ha $45\,230$ abitanti, la città B ne ha $54\,320$, la città C $45\,032$ e la città D $50\,400$.

::: figure fig:s4-grp-order {fig=s4-grp-order width=1}
Quattro città su una linea dei numeri da $40\,000$ a $60\,000$. Da sinistra: C ($45\,032$), A ($45\,230$), D ($50\,400$), B ($54\,320$).
:::

::: example ex:grp-order (Ordina le città)
Metti le quattro città in ordine, dalla più piccola alla più grande.

*Risposta.* Tutti e quattro i numeri hanno cinque cifre, quindi guarda le decine di migliaia. A e C hanno 4 decine di migliaia, e B e D ne hanno 5. Quindi A e C sono le due più piccole. Per A e C, le migliaia sono 5 e 5, uguali, e le centinaia sono 2 e 0. Quindi C è minore di A. Per B e D, le migliaia sono 4 e 0, quindi D è minore di B. L'ordine è C, A, D, B, come sulla linea.
:::

## Gioco: Il numero più grande

Un gioco per due o tre giocatori. Vi servono dieci carte con le cifre da 0 a 9 e, per ogni giocatore, una scheda con sei caselle, come nella @fig:s4-grp-game.

1. Mescolate le carte e mettetele coperte.
2. A turno, uno gira una carta. Tutti scrivono quella cifra in una casella libera della propria scheda. Poi la cifra non si può più spostare.
3. Rimettete la carta nel mazzo e mescolate di nuovo. Continuate finché tutte e sei le caselle sono piene.
4. Ogni giocatore legge il numero ad alta voce. Il numero più grande vince il turno.

::: figure fig:s4-grp-game {fig=s4-grp-game width=0.9}
(a) Le sei cifre uscite in un turno. (b) Il numero più grande che si può formare, $975\,310$: le cifre dalla più grande alla più piccola.
:::

Un 9 va nella prima casella a sinistra, perché quella posizione vale di più, e uno 0 va nell'ultima a destra. Ma un 6 è abbastanza grande per stare al primo posto? In una nuova partita, provate a formare il numero più piccolo. Lo 0 non può stare al primo posto.

::: check chk:grp-compare
1. Qual è maggiore, $99\,999$ o $100\,001$? Perché?
2. Metti $>$ o $<$ tra $703\,519$ e $730\,159$.
3. Ordina dal più piccolo: $62\,500$, $26\,500$, $65\,200$, $56\,200$.
:::
