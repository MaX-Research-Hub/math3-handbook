---
title: Quantificatori annidati e il loro ordine
source: content/F1-proofs/02-quantifiers/04-nested-quantifiers.md
source_hash: "bc030b9f"
translator: agent
reviewed_by: ""
---

Le carte e le porte dell'apertura del capitolo avevano due quantificatori di seguito. Sia $P(c, d)$ il predicato «la carta $c$ apre la porta $d$». Il direttore diceva $\forall d \, \exists c \, P(c, d)$: per ogni porta c'è una carta che la apre. L'addetto alle pulizie diceva $\exists c \, \forall d \, P(c, d)$: c'è una carta che apre ogni porta. In questa sezione impari a leggere enunciati del genere, a decidere la loro verità e a capire perché l'ordine conta.

## Leggere da sinistra

Leggi un enunciato con quantificatori annidati da sinistra a destra, un quantificatore alla volta. Ogni quantificatore fa un'affermazione sul predicato alla sua destra, che contiene ancora le lettere dei quantificatori più a destra.

::: example ex:quant-order-integers (Due ordini sui numeri interi)
Sia $P(x, y)$ la frase «$x < y$» su coppie di interi.

1. $\forall x \in \mathbb{Z}, \; \exists y \in \mathbb{Z}, \; x < y$. Per ogni intero $x$, l'enunciato $\exists y, \; x < y$ è vero, con testimone $y = x + 1$. Quindi l'intero enunciato è vero: per ogni intero ce n'è uno più grande.
2. $\exists y \in \mathbb{Z}, \; \forall x \in \mathbb{Z}, \; x < y$. Questo afferma che un certo intero $y$ è più grande di ogni intero. È falso. Per ogni $y$, l'enunciato $\forall x, \; x < y$ non è vero, con controesempio $x = y$.
:::

I due enunciati hanno gli stessi quantificatori e lo stesso predicato. Cambia solo l'ordine, e uno è vero mentre l'altro è falso. Nel punto 1 il testimone $y = x + 1$ dipende da $x$: ogni $x$ ha il suo $y$. Nel punto 2 un solo $y$ deve valere per tutti gli $x$ insieme. Ecco la differenza tra il direttore e l'addetto alle pulizie.

## Un'immagine su una griglia

Su un dominio piccolo puoi vedere la differenza. Fai variare entrambe le lettere tra i numeri da 1 a 5 e metti un punto nella casella $(x, y)$ della griglia quando $P(x, y)$ è vero. Allora $\forall x \, \exists y \, P(x, y)$ afferma che ogni colonna ha almeno un punto. L'enunciato $\exists y \, \forall x \, P(x, y)$ afferma che qualche riga è tutta piena di punti. La @fig:quant-quantifier-grid mostra i due schemi.

::: figure fig:quant-quantifier-grid {fig=f1-quantifier-grid width=0.9}
Due predicati sulle coppie di numeri da 1 a 5, con un punto dove il predicato è vero. (a) Per $x + y = 6$ ogni colonna ha un punto, quindi $\forall x \, \exists y$ vale, ma nessuna riga è tutta piena, quindi $\exists y \, \forall x$ non vale. (b) Per $x \le y$ la riga superiore è tutta piena, quindi $\exists y \, \forall x$ vale, con testimone $y = 5$, e allora ogni colonna ha un punto.
:::

Una riga piena dà un punto in ogni colonna. Quindi «c'è una riga tutta piena» implica «ogni colonna ha un punto». Questo vale per ogni predicato, non solo su una griglia.

::: proposition prop:exists-forall-implies-forall-exists ($\exists\forall$ implica $\forall\exists$)
Sia $P(x, y)$ un predicato di due lettere. Se $\exists y \, \forall x \, P(x, y)$ è vero, allora $\forall x \, \exists y \, P(x, y)$ è vero.
:::

::: proof
Supponiamo che $\exists y \, \forall x \, P(x, y)$ sia vero. Allora esiste un oggetto $b$ tale che $P(x, b)$ è vero per ogni $x$. Ora sia $a$ un oggetto arbitrario del dominio di $x$. Allora $P(a, b)$ è vero, quindi $b$ è un testimone per $\exists y \, P(a, y)$. Poiché $a$ era arbitrario, $\forall x \, \exists y \, P(x, y)$ è vero.
:::

::: lean prop:exists-forall-implies-forall-exists
:::

Il viceversa è falso. Il predicato $x + y = 6$ della @fig:quant-quantifier-grid è un controesempio, così come $x < y$ su $\mathbb{Z}$ nell'@ex:quant-order-integers. Un albergo può avere una carta per ogni porta e nessuna carta maestra.

::: remark rem:quant-same-kind (Due quantificatori dello stesso tipo)
Due quantificatori dello stesso tipo possono scambiarsi di posto. Gli enunciati $\forall x \, \forall y \, P(x, y)$ e $\forall y \, \forall x \, P(x, y)$ dicono entrambi che $P(a, b)$ è vero per tutte le coppie, quindi hanno lo stesso valore di verità. Allo stesso modo $\exists x \, \exists y \, P(x, y)$ e $\exists y \, \exists x \, P(x, y)$ dicono entrambi che $P(a, b)$ è vero per almeno una coppia. Solo un $\forall$ e un $\exists$ affiancati devono mantenere il loro ordine. Scriviamo $\forall x, y$ per $\forall x \, \forall y$ ed $\exists x, y$ per $\exists x \, \exists y$.
:::

## Gli enunciati come giochi

C'è un modo di decidere la verità di un enunciato annidato che funziona bene anche con tre o più quantificatori. Pensa all'enunciato come a un gioco a due giocatori. Il Sostenitore vuole mostrare che l'enunciato è vero e lo Scettico vuole mostrare che è falso. Leggono i quantificatori da sinistra a destra. A ogni $\exists$ il Sostenitore sceglie un valore per la lettera. A ogni $\forall$ lo Scettico sceglie un valore. Ogni giocatore vede le scelte precedenti. Alla fine il predicato diventa un'enunciato, e il Sostenitore vince quando è vero. L'enunciato è vero esattamente quando il Sostenitore ha un modo di vincere contro ogni mossa dello Scettico.

::: example ex:quant-game-integers (Un gioco sugli interi)
Prendi $\forall x \in \mathbb{Z}, \; \exists y \in \mathbb{Z}, \; x + y = 0$. Lo Scettico muove per primo e sceglie $x$, diciamo $x = 17$. Il Sostenitore sceglie allora $y = -17$, e $17 + (-17) = 0$ è vero. Il Sostenitore ha una regola che vince sempre: rispondere $y = -x$. Quindi l'enunciato è vero.

Ora cambia l'ordine: $\exists y \in \mathbb{Z}, \; \forall x \in \mathbb{Z}, \; x + y = 0$. Il Sostenitore muove per primo e sceglie $y$, diciamo $y = 5$. Lo Scettico lo vede e sceglie $x = 0$, e $0 + 5 = 0$ è falso. Per ogni $y$ lo Scettico ha la risposta $x = 1 - y$, che dà $x + y = 1$. Quindi l'enunciato è falso.
:::

L'ordine delle mosse è l'ordine dei quantificatori. Il giocatore che muove dopo vede di più e ha quindi un vantaggio. In $\forall x \, \exists y$ il Sostenitore vede $x$ prima di scegliere $y$. In $\exists y \, \forall x$ il Sostenitore deve scegliere $y$ alla cieca. Ecco il motivo dietro la @prop:exists-forall-implies-forall-exists. La @fig:quant-quantifier-game disegna i due giochi.

::: figure fig:quant-quantifier-game {fig=f1-quantifier-game width=1}
Gli enunciati $\forall x \, \exists y, \; x + y = 0$ e $\exists y \, \forall x, \; x + y = 0$ su $\mathbb{Z}$ come giochi. Lo Scettico sceglie nei $\forall$ e il Sostenitore nei $\exists$. (a) Il Sostenitore vede $x$ e risponde $-x$, e vince. (b) Il Sostenitore deve scegliere prima $y$, e lo Scettico risponde con un $x$ che rende la somma uguale a 1.
:::

Il gioco dà anche la negazione. La negazione di un enunciato è lo stesso gioco con i ruoli dei giocatori scambiati. Questa è la regola di scambio della @sec:negating-quantifiers: ogni $\forall$ diventa un $\exists$ e ogni $\exists$ un $\forall$.

## Un'anteprima dei limiti

Ecco il più importante enunciato con tre quantificatori di questo libro. Guarda i numeri $a_n = \tfrac1n$ per $n = 1, 2, 3, \dots$, cioè $1, \tfrac12, \tfrac13, \tfrac14, \dots$. Si avvicinano sempre più a 0. Per dirlo con precisione, diciamo che per ogni errore ammissibile $\varepsilon > 0$, da un certo indice $N$ in poi, ogni $a_n$ è entro $\varepsilon$ da 0:
$$ \forall \varepsilon > 0, \; \exists N \in \mathbb{N}, \; \forall n \ge N, \; |a_n - 0| < \varepsilon . $$
Questa è la definizione di «$a_n$ tende a 0» che N1 darà per esteso. Come gioco ha tre mosse. Lo Scettico sceglie un errore $\varepsilon > 0$, piccolo quanto vuole. Il Sostenitore sceglie un indice $N$. Poi lo Scettico sceglie un qualsiasi $n \ge N$, e il Sostenitore vince quando $|a_n| < \varepsilon$.

::: example ex:quant-limit-game (Il Sostenitore vince per $1/n$)
Supponiamo che lo Scettico scelga $\varepsilon = \tfrac{1}{100}$. Il Sostenitore sceglie $N = 101$. Per ogni $n \ge 101$ si ha $\tfrac1n \le \tfrac{1}{101} < \tfrac{1}{100}$, quindi il Sostenitore vince. Per un $\varepsilon > 0$ arbitrario il Sostenitore sceglie un numero naturale $N > \tfrac1\varepsilon$. Allora per ogni $n \ge N$ si ha $n > \tfrac1\varepsilon$, quindi $\tfrac1n < \varepsilon$. Il Sostenitore ha una regola che vince contro ogni mossa, e quindi l'enunciato è vero.
:::

Nel gioco l'indice $N$ dipende da $\varepsilon$: un errore più piccolo richiede un indice più grande. La @fig:quant-limit-preview mostra la fascia di ampiezza $\varepsilon$ attorno a 0 e l'indice $N$ dopo il quale tutti i punti restano nella fascia.

::: figure fig:quant-limit-preview {fig=f1-limit-preview width=0.9}
I numeri $a_n = 1/n$ come punti per $n = 1, 2, \dots, 20$. La fascia colorata contiene i numeri entro $\varepsilon = 0.15$ da 0. Dall'indice $N = 7$ in poi, ogni punto si trova nella fascia. Un $\varepsilon$ più piccolo richiede un $N$ più grande.
:::

Ora la regola di scambio ti dice che cosa significa che i numeri $b_n$ non tendono a 0:
$$ \exists \varepsilon > 0, \; \forall N \in \mathbb{N}, \; \exists n \ge N, \; |b_n| \ge \varepsilon . $$
C'è un errore $\varepsilon$ tale che, per quanto tardi tu cominci, qualche termine successivo dista da 0 almeno $\varepsilon$. Per $b_n = (-1)^n$ va bene l'errore $\varepsilon = \tfrac12$: ogni termine ha $|b_n| = 1 \ge \tfrac12$.

::: pitfall pit:quant-order-limit (Scambiare l'ordine in una definizione)
Scambia i primi due quantificatori nella definizione di limite e ottieni $\exists N, \; \forall \varepsilon > 0, \; \forall n \ge N, \; |a_n| < \varepsilon$. Questo afferma che un solo indice $N$ vale per tutti gli errori insieme, quindi $|a_n| < \varepsilon$ per ogni $\varepsilon > 0$, e quindi $a_n = 0$ per ogni $n \ge N$. I numeri $\tfrac1n$ non hanno questa proprietà. Non cambiare mai l'ordine di un $\forall$ e di un $\exists$ in una definizione.
:::

::: check chk:quant-nested
1. Dai il valore di verità di ciascun enunciato su $\mathbb{N}$. (a) $\exists x \, \forall y, \; x \le y$. (b) $\forall y \, \exists x, \; x < y$. (c) $\forall x \, \exists y, \; y = x^2$. (d) $\exists y \, \forall x, \; y = x^2$.
2. Nel gioco del limite per $a_n = \tfrac1n$, lo Scettico sceglie $\varepsilon = 0.003$. Dai un indice $N$ che faccia vincere il Sostenitore.
3. Nega $\forall x \in \mathbb{R}, \; \exists y \in \mathbb{R}, \; y^2 = x$. Quale dei due è vero, l'enunciato o la sua negazione?
:::
