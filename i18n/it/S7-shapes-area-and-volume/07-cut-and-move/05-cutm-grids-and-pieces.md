---
title: Figure su carta quadrettata e figure fatte di pezzi
source: content/S7-shapes-area-and-volume/07-cut-and-move/05-cutm-grids-and-pieces.md
source_hash: "f42eff00"
translator: agent
reviewed_by: ""
---

Ora hai le regole per quattro figure: il rettangolo, il parallelogramma, il triangolo e il trapezio. In questa sezione le usi per altre figure. Tagli una figura in pezzi le cui aree conosci, oppure ci metti intorno un rettangolo e togli dei pezzi.

## Metti un rettangolo intorno

Sulla carta quadrettata, una figura con i vertici negli incroci della griglia è facile da misurare, se i suoi lati seguono le linee. Ma il triangolo nella @fig:cutm-grid-surround (a) non ha alcun lato lungo le linee, quindi la sua base e la sua altezza sono difficili da misurare. Ecco un trucco. Disegna il rettangolo più piccolo intorno alla figura, con i lati lungo le linee. Qui è un quadrato 4 per 4, quindi ha 16 quadratini.

::: figure fig:cutm-grid-surround {fig=s7-cutm-grid-surround width=0.9}
Metti un rettangolo intorno alla figura e togli gli angoli. (a) Un triangolo: $16 - 2 - 2 - 4.5 = 7.5$ quadratini. (b) Un quadrilatero: $20 - 2 - 1.5 - 2 - 1.5 = 13$ quadratini.
:::

Fra il triangolo e il quadrato ci sono tre triangoli rettangoli chiari. I loro lati seguono le linee, quindi le loro basi e altezze sono facili da contare. Quello in basso ha base 4 e altezza 1, quindi vale $4 \times 1 \div 2 = 2$ quadratini. Quello a destra vale $1 \times 4 \div 2 = 2$ quadratini, e quello in alto a sinistra vale $3 \times 3 \div 2 = 4.5$ quadratini. Insieme fanno 8.5 quadratini. Quindi il triangolo vale $16 - 8.5 = 7.5$ quadratini.

In (b), il rettangolo intorno alla figura è 5 per 4, quindi 20 quadratini. I quattro triangoli degli angoli valgono 2, 1.5, 2 e 1.5 quadratini, quindi insieme fanno 7 quadratini. La figura vale $20 - 7 = 13$ quadratini.

::: example ex:cutm-grid-check (Verifica con una regola)
In (b), ogni lato della figura va di 4 quadratini in orizzontale e 1 in verticale, oppure di 1 in orizzontale e 3 in verticale. È un parallelogramma, perché i lati opposti vanno nella stessa direzione (Capitolo 1). Ma la sua base e la sua altezza non seguono le linee, quindi la regola base per altezza è difficile da usare. Il rettangolo intorno dà l'area senza misurare nulla.
:::

## Tagliala in pezzi

Molte figure sono formate da rettangoli, triangoli e trapezi. Trova l'area di ogni pezzo e sommale, come hai fatto per i rettangoli nel Capitolo 6. Guarda la @fig:cutm-composite (a). Mostra la parete di un capanno. È un rettangolo largo 6 m e alto 3 m, con un triangolo sopra alto 2 m. C'è una porta larga 1 m e alta 2 m.

::: figure fig:cutm-composite {fig=s7-cutm-composite width=0.95}
(a) La parete di un capanno, con una porta. (b) Un campo ABCD, tagliato dal sentiero AC in due triangoli.
:::

::: example ex:cutm-wall (Dipingi la parete)
Il rettangolo vale $6 \times 3 = 18\ \text{m}^2$. Il triangolo ha base 6 m e altezza 2 m, quindi vale $6 \times 2 \div 2 = 6\ \text{m}^2$. La parete intera vale $18 + 6 = 24\ \text{m}^2$. Non dipingiamo la porta, quindi toglila: $24 - 1 \times 2 = 22\ \text{m}^2$. Una latta di vernice copre $5\ \text{m}^2$, quindi servono 5 latte: 4 latte coprono solo $20\ \text{m}^2$.
:::

Un campo con quattro lati diritti spesso non è un parallelogramma né un trapezio. Allora taglialo lungo una diagonale in due triangoli. Nella @fig:cutm-composite (b), un sentiero AC attraversa il campo ABCD. È lungo 10 m. L'altezza da B al sentiero è 4 m, e l'altezza da D al sentiero è 3 m. Entrambi i triangoli hanno AC come base. Quindi il campo vale $10 \times 4 \div 2 + 10 \times 3 \div 2 = 20 + 15 = 35\ \text{m}^2$. I geometri misurano i terreni in questo modo: li dividono in triangoli e misurano una base e un'altezza per ciascuno.

::: pitfall pit:cutm-pieces (I pezzi devono combaciare senza spazi e senza sovrapposizioni)
Quando tagli una figura in pezzi, i pezzi devono coprire tutta la figura. Due pezzi non possono sovrapporsi. Segna i tagli sul disegno e colora ogni pezzo una volta sola. Se una parte è colorata due volte, ne conti l'area due volte.
:::

## Gioco: sei quadratini

Un gioco per due giocatori, con carta a punti e una matita per ogni giocatore. Si gioca a turno. A ogni turno, un giocatore disegna una figura con area esattamente 6 quadratini, con i vertici sui punti. L'altro giocatore controlla l'area. Una figura conta solo se è nuova: non vale se combacia con una figura già fatta, anche girata o ribaltata. Un giocatore che non riesce a disegnare una figura nuova, o che disegna un'area sbagliata, perde. La @fig:cutm-game mostra i primi quattro turni di una partita tra Lan e Ben.

::: figure fig:cutm-game {fig=s7-cutm-game width=0.95}
I primi quattro turni del gioco: un rettangolo, un parallelogramma, un triangolo e un trapezio, ciascuno con area 6 quadratini.
:::

Dopo qualche partita, parlatene. Quanti rettangoli con area 6 riesci a disegnare? Quanti triangoli con base 4 e area 6? Quale tipo di figura finisce prima?

::: check chk:cutm-grids
1. Disegna su carta quadrettata il triangolo con vertici (0, 0), (5, 1) e (2, 4). Metti un rettangolo intorno e trova la sua area.
2. Una figura è un quadrato 4 m per 4 m con un triangolo sopra. Il triangolo ha base 4 m e altezza 3 m. Trova l'area della figura.
3. Nella @fig:cutm-composite (b), il contadino mette una recinzione lungo il sentiero AC. Da una parte della recinzione semina erba, dall'altra grano. Da quale parte l'area è maggiore, e di quanto?
:::
