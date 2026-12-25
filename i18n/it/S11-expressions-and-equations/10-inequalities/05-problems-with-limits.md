---
title: Problemi con i limiti
source: content/S11-expressions-and-equations/10-inequalities/05-problems-with-limits.md
source_hash: "5fd77702"
translator: agent
reviewed_by: ""
---

Hai $50$ euro e un biglietto per un concerto costa $7$ euro. Quanti biglietti puoi comprare? Per $n$ biglietti paghi $7n$ euro, e non puoi pagare più di quanto hai. Quindi $7n \le 50$. Dividi per $7$: $n \le \frac{50}{7}$, che è circa $7.14$. Ma non puoi comprare $7.14$ biglietti. Il numero dei biglietti è un numero intero, quindi la risposta è $7$ biglietti. La @fig:ine-tickets mostra perché $8$ biglietti sono troppi.

::: figure fig:ine-tickets {fig=s11-ine-tickets width=0.8}
Sette biglietti costano $49$ euro, e $49 \le 50$. Otto biglietti costano $56$ euro, e $56 > 50$. L'ottavo biglietto supera il limite dei $50$ euro.
:::

## Parole per i limiti

Un limite espresso in parole diventa un segno in simboli. Leggi ogni frase con attenzione.

| Parole | Segno | Esempio | Simboli |
| --- | --- | --- | --- |
| al massimo | $\le$ | al massimo $8$ persone | $p \le 8$ |
| non più di | $\le$ | non più di $20$ chilogrammi | $m \le 20$ |
| almeno | $\ge$ | almeno $18$ anni | $a \ge 18$ |
| meno di | $<$ | meno di $5$ euro | $c < 5$ |
| più di | $>$ | più di $100$ punti | $s > 100$ |

Un problema con un limite segue i passi di un [[model|modello]]. Dai un nome all'incognita, scrivi la disequazione, risolvila e poi rileggi la risposta nella storia.

::: example ex:ine-lift (Un ascensore)
Un ascensore può portare al massimo $600$ chilogrammi. Un operaio di $80$ chilogrammi deve trasportare scatole da $25$ chilogrammi ciascuna. Quante scatole può portare con sé in un viaggio?

Passo 1. Dai un nome all'incognita. Sia $b$ il numero di scatole.

Passo 2. Scrivi la disequazione. La massa è $80 + 25b$, ed è al massimo $600$: $80 + 25b \le 600$.

Passo 3. Risolvi. Togli $80$: $25b \le 520$. Dividi per $25$: $b \le 20.8$.

Passo 4. Rileggi la risposta nella storia. Il numero di scatole è un numero intero, quindi l'operaio può portare al massimo $20$ scatole. Verifica: $80 + 25 \cdot 20 = 580 \le 600$, e $80 + 25 \cdot 21 = 605 > 600$.
:::

La @fig:ine-lift mostra le soluzioni intere come punti sulla retta dei numeri. La risposta non è una semiretta, perché un pezzo di scatola non ha senso nella storia.

::: figure fig:ine-lift {fig=s11-ine-lift width=0.85}
I numeri interi $b$ con $b \le 20.8$. I punti pieni da $0$ a $20$ sono soluzioni. I punti vuoti da $21$ in poi non lo sono. Il limite $20.8$ non è un numero intero.
:::

::: example ex:ine-phone (Due piani telefonici)
Il Piano A costa $20$ euro al mese. Il Piano B costa $12$ euro al mese, più $0.10$ euro per ogni minuto di chiamate. Per quali numeri di minuti il Piano B conviene?

Passo 1. Sia $m$ il numero di minuti in un mese.

Passo 2. Il Piano B conviene quando $12 + 0.1m < 20$.

Passo 3. Togli $12$: $0.1m < 8$. Moltiplica per $10$: $m < 80$.

Passo 4. Il Piano B conviene per meno di $80$ minuti al mese. Con $80$ minuti i due piani costano lo stesso.
:::

::: example ex:ine-test (Punti in una verifica)
Sam ha $38$ punti. Ogni risposta corretta nell'ultima parte vale $4$ punti. Per superare la verifica servono almeno $60$ punti. Quante risposte corrette gli servono?

Passo 1. Sia $k$ il numero di risposte corrette.

Passo 2. Scrivi la disequazione: $38 + 4k \ge 60$.

Passo 3. Togli $38$: $4k \ge 22$. Dividi per $4$: $k \ge 5.5$.

Passo 4. Il numero $k$ è un numero intero e deve essere almeno $5.5$. Il più piccolo numero intero di questo tipo è $6$. Sam ha bisogno di almeno $6$ risposte corrette.
:::

Non tutte le storie danno una disequazione. «I biglietti costano $7$ euro e tu paghi $35$ euro: quanti biglietti compri?» ha una sola risposta esatta. Dà l'equazione $7n = 35$, con soluzione $n = 5$.

::: pitfall pit:ine-round (Arrotondare dalla parte sbagliata)
Uno studente arrotonda $b \le 20.8$ a $21$ scatole, perché $20.8$ è vicino a $21$. Ma $21$ scatole sono troppo pesanti. Per «al massimo», arrotonda per difetto al numero intero sotto il limite. Per «almeno», come in $k \ge 5.5$, arrotonda per eccesso. Controlla il numero intero che scegli nella disequazione iniziale.
:::

::: check chk:ine-limits
1. Scrivi in simboli: «la borsa pesa non più di $23$ chilogrammi».
2. Le penne costano $3$ euro ciascuna. Quante penne puoi comprare con $20$ euro?
3. A un club servono almeno $45$ iscritti. Ne ha $29$ e ogni settimana se ne aggiungono $3$. Dopo quante settimane ne ha abbastanza?
:::
