---
title: Passi che perdono o aggiungono radici
source: content/S15-polynomials-and-quadratic-equations/06-zero-product/03-zp-pitfalls.md
source_hash: "b046a76d"
translator: agent
reviewed_by: ""
---

Quando risolviamo un'equazione, la trasformiamo passo dopo passo in equazioni più semplici. In S11 abbiamo chiamato due equazioni equivalenti quando hanno le stesse soluzioni, e abbiamo visto che alcuni passi conservano le soluzioni e altri no (@sec:steps-that-change-solutions). Aggiungere lo stesso numero a entrambi i membri è sicuro. Moltiplicare entrambi i membri per lo stesso numero è sicuro quando il numero non è 0. Con le equazioni di secondo grado ci sono altri tre passi che sembrano comodi, e ciascuno può cambiare le soluzioni. Questa sezione li esamina uno per uno e indica un passo sicuro da usare al loro posto.

## Dividere per un'espressione

Guarda l'equazione $x^2 = 3x$. Uno studente frettoloso divide entrambi i membri per $x$ e ottiene $x = 3$. Il numero 3 è una radice, infatti $9 = 9$. Ma anche il numero 0 è una radice, infatti $0 = 0$, e lo studente frettoloso l'ha persa.

L'errore sta nella divisione. Possiamo dividere entrambi i membri per $x$ solo quando $x \ne 0$, e lo studente non sapeva se $x$ fosse 0. Il metodo sicuro porta tutti i termini da una parte e scompone:
$$ x^2 - 3x = 0, \qquad x(x - 3) = 0, \qquad x = 0 \ \text{oppure} \ x = 3. $$
La @fig:zp-lost-root mostra le due radici come i due punti in cui i grafici di $y = x^2$ e $y = 3x$ si intersecano.

::: figure fig:zp-lost-root {fig=s15-zp-lost-root width=0.5}
La parabola $y = x^2$ e la retta $y = 3x$ si intersecano in due punti, a $x = 0$ e a $x = 3$. Dividendo per $x$ si trova solo il punto $(3, 9)$.
:::

::: pitfall pit:zp-divide (Non dividere per l'incognita)
Non dividere entrambi i membri di un'equazione per un'espressione che contiene l'incognita. Se l'espressione può valere 0, la divisione perde le radici che la annullano. Porta tutti i termini da una parte e raccogli l'espressione a fattor comune.
:::

La proposizione seguente dice esattamente che cosa succede quando i due membri hanno un fattore comune.

::: proposition prop:zp-cancel (Semplificare un fattore comune)
Siano $A$, $B$ e $C$ numeri reali. Allora $AC = BC$ esattamente quando $A = B$ oppure $C = 0$.
:::

::: proof
Scriviamo l'equazione in una forma diversa e usiamo la legge di annullamento del prodotto.

| Passo | Motivo |
|---|---|
| $AC = BC$ è vera esattamente quando $AC - BC = 0$ | sottrai $BC$ da entrambi i membri, oppure aggiungilo |
| $AC - BC = (A - B)C$ | proprietà distributiva |
| $(A - B)C = 0$ esattamente quando $A - B = 0$ oppure $C = 0$ | @thm:zp-zero-product |
| $A - B = 0$ esattamente quando $A = B$ | aggiungi $B$ a entrambi i membri, oppure sottrailo |

Le quattro righe insieme danno: $AC = BC$ esattamente quando $A = B$ oppure $C = 0$.
:::

Quindi quando semplifichiamo $C$, conserviamo le soluzioni di $A = B$, ma dobbiamo aggiungere a mano le soluzioni di $C = 0$.

::: example ex:zp-cancel-1
Risolvi $x(x - 5) = 2(x - 5)$.

Il fattore comune è $C = x - 5$. Per la @prop:zp-cancel, $x = 2$ oppure $x - 5 = 0$. Quindi le radici sono 2 e 5. Verifica: $2 \cdot (-3) = 2 \cdot (-3)$, e $5 \cdot 0 = 2 \cdot 0$.

Lo studente frettoloso che divide per $x - 5$ trova solo 2.
:::

::: example ex:zp-cancel-2
Risolvi $(x + 1)^2 = 4(x + 1)$.

Scrivi il membro di sinistra come $(x + 1)(x + 1)$. Per la @prop:zp-cancel, $x + 1 = 4$ oppure $x + 1 = 0$. Quindi $x = 3$ oppure $x = -1$. Verifica: $16 = 4 \cdot 4$, e $0 = 4 \cdot 0$.
:::

## Trattare un prodotto diverso da 0 come se fosse 0

La legge di annullamento del prodotto riguarda solo il numero 0. Guarda l'equazione
$$ (x - 2)(x + 3) = 6. $$
Uno studente che copia il metodo della Sezione 1 scrive «$x - 2 = 6$ oppure $x + 3 = 6$» e ottiene 8 e 3. Verifichiamole. Per $x = 8$, il prodotto è $6 \cdot 11 = 66$, non 6. Per $x = 3$, il prodotto è $1 \cdot 6 = 6$, quindi 3 è una radice. Ma questo è solo caso, non logica: un prodotto uguale a 6 non ci dice che un fattore è 6. Può essere $2 \cdot 3$, oppure $12 \cdot \frac{1}{2}$, oppure $(-1) \cdot (-6)$, e così via.

Il metodo sicuro prima porta il membro di destra a 0:
$$ x^2 + x - 6 = 6, \qquad x^2 + x - 12 = 0, \qquad (x + 4)(x - 3) = 0. $$
Quindi $x = -4$ oppure $x = 3$. Verifica con $x = -4$: $(-6) \cdot (-1) = 6$. Lo studente che ha scritto 8 e 3 ha perso la radice $-4$ e ha aggiunto la radice falsa 8.

La @fig:zp-product-six mostra le radici come i punti in cui il grafico di $y = (x - 2)(x + 3)$ interseca la retta $y = 6$.

::: figure fig:zp-product-six {fig=s15-zp-product-six width=0.5}
Il grafico di $y = (x - 2)(x + 3)$ interseca la retta $y = 6$ a $x = -4$ e a $x = 3$. Il numero 8, ottenuto con il metodo sbagliato, non c'è.
:::

::: pitfall pit:zp-not-zero (Solo un prodotto nullo si spezza)
Da $PQ = 6$ non puoi dire «$P = 6$ oppure $Q = 6$». La legge di annullamento del prodotto spezza un prodotto solo quando è uguale a 0. Prima porta tutti i termini da una parte in modo che dall'altra parte resti 0, poi sviluppa e scomponi di nuovo.
:::

## Elevare al quadrato entrambi i membri

Il terzo passo va nella direzione opposta: non perde radici, ma può aggiungerne. Se $A = B$, allora $A^2 = B^2$. Ma $A^2 = B^2$ non dà $A = B$: per esempio $3^2 = (-3)^2$. La proposizione seguente dice esattamente che cosa dà $A^2 = B^2$.

::: proposition prop:zp-squaring (Quadrati uguali)
Siano $A$ e $B$ numeri reali. Allora $A^2 = B^2$ esattamente quando $A = B$ oppure $A = -B$.
:::

::: proof
| Passo | Motivo |
|---|---|
| $A^2 = B^2$ è vera esattamente quando $A^2 - B^2 = 0$ | sottrai $B^2$ da entrambi i membri, oppure aggiungilo |
| $A^2 - B^2 = (A - B)(A + B)$ | differenza di due quadrati (Capitolo 4) |
| $(A - B)(A + B) = 0$ esattamente quando $A - B = 0$ oppure $A + B = 0$ | @thm:zp-zero-product |
| $A - B = 0$ esattamente quando $A = B$, e $A + B = 0$ esattamente quando $A = -B$ | aggiungi $B$, oppure sottrai $B$, da entrambi i membri |

Quindi $A^2 = B^2$ esattamente quando $A = B$ oppure $A = -B$.
:::

Quindi quando eleviamo al quadrato entrambi i membri di $A = B$, otteniamo le soluzioni di $A = B$ e anche le soluzioni di $A = -B$. Queste soluzioni aggiuntive non sono soluzioni della prima equazione.

::: example ex:zp-squaring
Risolvi $x = \sqrt{2x + 3}$.

Eleva al quadrato entrambi i membri: $x^2 = 2x + 3$, quindi $x^2 - 2x - 3 = 0$ e $(x - 3)(x + 1) = 0$. Questo dà $x = 3$ oppure $x = -1$.

Ora dobbiamo verificare, perché elevare al quadrato può aggiungere radici. Per $x = 3$: $\sqrt{9} = 3$, quindi 3 è una radice. Per $x = -1$: $\sqrt{1} = 1$, che non è $-1$. Quindi $-1$ non è una radice. È una radice di $x = -\sqrt{2x + 3}$, l'equazione $A = -B$ della @prop:zp-squaring. L'unica radice è 3.
:::

La @fig:zp-extra-root mostra perché. La retta $y = x$ interseca la curva piena $y = \sqrt{2x + 3}$ una sola volta. Elevando al quadrato compare anche la curva tratteggiata $y = -\sqrt{2x + 3}$, e la retta interseca quella curva nella radice falsa.

::: figure fig:zp-extra-root {fig=s15-zp-extra-root width=0.5}
La retta $y = x$ interseca $y = \sqrt{2x + 3}$ (piena) in $(3, 3)$. Il punto $(-1, -1)$ (vuoto) sta sulla curva tratteggiata $y = -\sqrt{2x + 3}$, quindi $-1$ è una radice in più, introdotta dall'elevamento al quadrato.
:::

::: pitfall pit:zp-check-squares (Verifica dopo aver elevato al quadrato)
Dopo aver elevato al quadrato entrambi i membri, la verifica del Passo 5 non è facoltativa. Ogni numero che trovi deve tornare nella prima equazione, e devi eliminare i numeri che non funzionano.
:::

## Una tabella dei passi

La tabella raccoglie i passi di questa sezione e di S11.

| Passo su entrambi i membri | Effetto sulle soluzioni |
|---|---|
| aggiungere o sottrarre la stessa espressione | nessun cambiamento |
| moltiplicare o dividere per un numero non nullo | nessun cambiamento |
| dividere per un'espressione con l'incognita | può perdere le radici che la annullano |
| spezzare $PQ = k$ con $k \ne 0$ in $P = k$ oppure $Q = k$ | sbagliato: può perdere radici e aggiungerne di false |
| elevare al quadrato entrambi i membri | può aggiungere radici di $A = -B$ |

Le prime due righe sono passi sicuri. Dopo un passo delle ultime tre righe, fermati a controllare: trova le radici perse con la @prop:zp-cancel, oppure verifica ogni radice nella prima equazione.

::: check chk:zp-pitfalls
1. Uno studente risolve $x^2 = 5x$ e ottiene solo $x = 5$. Quale radice manca, e perché?
2. Risolvi $x(x + 4) = 3(x + 4)$.
3. Risolvi $(x - 1)(x + 2) = 4$.
4. Risolvi $x = \sqrt{x + 6}$. Quale numero non supera la verifica?
:::
