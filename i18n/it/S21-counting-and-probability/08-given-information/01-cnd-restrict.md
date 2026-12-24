---
title: "Restringere lo spazio campionario"
source: content/S21-counting-and-probability/08-given-information/01-cnd-restrict.md
source_hash: "01c626c6"
translator: agent
reviewed_by: ""
---

Si lancia un dado dietro uno schermo. La probabilità di un sei è $\frac{1}{6}$. Poi un amico guarda e dice: «Il numero è pari.» Ora sono possibili solo 2, 4 e 6, e sono ancora equiprobabili. Quindi la probabilità di un sei ora è $\frac{1}{3}$. La notizia non ha cambiato il dado. Ha cambiato quello che sappiamo, e la probabilità misura quello che sappiamo.

## Il nuovo spazio campionario

Quando veniamo a sapere che un evento $B$ si è verificato, gli esiti fuori da $B$ non sono più possibili. Gli esiti in $B$ restano, e niente nella notizia rende uno di loro più probabile di un altro. Quindi se gli esiti di $\Omega$ sono equiprobabili, anche gli esiti di $B$ sono equiprobabili, e $B$ diventa il nuovo spazio campionario.

Un evento $A$ ora si verifica quando l'esito appartiene ad $A$ e a $B$. Questo dà una regola per gli esiti equiprobabili:
$$ P(A \text{ dato } B) = \frac{|A \cap B|}{|B|}. $$
Dividiamo per $|B|$ e non per $|\Omega|$, perché $B$ è il nuovo spazio campionario.

::: example ex:cnd-dice (Un doppio, quando la somma è 8)
Si lanciano due dadi e si viene a sapere che la somma è 8. Qual è la probabilità che sia uscito un doppio?

Nella @sec:eql-space l'evento «la somma è 8» era $B = \{(2, 6), (3, 5), (4, 4), (5, 3), (6, 2)\}$, con 5 esiti. L'evento «un doppio» ha 6 esiti, e solo $(4, 4)$ appartiene a $B$. Quindi la probabilità di un doppio, dato che la somma è 8, è $\frac{1}{5}$. Prima della notizia era $\frac{6}{36} = \frac{1}{6}$. La @fig:cnd-restrict mostra il conteggio.
:::

::: figure fig:cnd-restrict {fig=s21-cnd-restrict width=0.6}
La notizia «la somma è 8» lascia 5 dei 36 esiti dei due dadi; gli altri sono in grigio. Tra le 5 celle che restano, una è un doppio. Quindi la probabilità di un doppio diventa $\frac{1}{5}$.
:::

Il resto della tabella non conta più. Contano solo le 5 celle di $B$, e una appartiene all'evento.

La domanda iniziale è dello stesso tipo di conteggio. Lo spazio campionario è $\{\mathrm{MM}, \mathrm{MF}, \mathrm{FM}, \mathrm{FF}\}$, con il figlio maggiore per primo, M per maschio e F per femmina. Supponiamo che le quattro famiglie siano equiprobabili. La notizia è $B = \{\mathrm{MF}, \mathrm{FM}, \mathrm{FF}\}$, e l'evento «due figlie» è $\{\mathrm{FF}\}$. L'intersezione ha un esito, quindi la probabilità è $\frac{1}{3}$.

::: example ex:cnd-face (Un re tra le figure)
Si pesca una carta da un mazzo di 52. Si viene a sapere che è una figura: un fante, una donna o un re. Qual è la probabilità che sia un re?

Ci sono 12 figure, e 4 sono re. La probabilità è $\frac{4}{12} = \frac{1}{3}$. Prima della notizia era $\frac{4}{52} = \frac{1}{13}$. Ora capovolgi la domanda: si viene a sapere che la carta è un re. Qual è la probabilità che sia una figura? Ogni re è una figura, quindi la probabilità è 1.
:::

L'ultimo esempio mostra che l'ordine conta. «Un re, dato che è una figura» e «una figura, dato che è un re» sono domande diverse, con risposte diverse. La @sec:cnd-reverse torna su questo.

## Tabelle di frequenze

La stessa regola funziona per una tabella che conta persone. Quando si sceglie a caso una persona in un gruppo, le persone sono esiti equiprobabili. Una riga o una colonna della tabella è allora un evento, e la notizia «la persona è in questa riga» fa della riga il nuovo spazio campionario.

::: example ex:cnd-revision (Ripasso e verifica)
Una scuola ha offerto un corso di ripasso prima di una verifica. Dei 200 studenti che hanno sostenuto la verifica, 80 hanno frequentato il corso. La tabella mostra i risultati.

| | Corso | Nessun corso | Totale |
|---|---:|---:|---:|
| Promossi | 72 | 48 | 120 |
| Bocciati | 8 | 72 | 80 |
| Totale | 80 | 120 | 200 |

Si sceglie uno studente a caso. La probabilità che lo studente abbia superato l'esame è $\frac{120}{200} = 0.6$. Se sappiamo che lo studente ha seguito il corso, conta solo la colonna degli 80 studenti del corso, e 72 di loro sono promossi. Quindi la probabilità è $\frac{72}{80} = 0.9$. Se sappiamo che lo studente non ha seguito il corso, la probabilità è $\frac{48}{120} = 0.4$.
:::

La tabella non dimostra che gli studenti siano stati promossi grazie al corso. Forse gli studenti che hanno scelto il corso si sono impegnati di più in tutte le materie. Una tabella di frequenze mostra che due eventi vanno insieme. Non mostra quale causa l'altro.

::: pitfall pit:cnd-older (La notizia e come è arrivata)
La risposta $\frac{1}{3}$ dell'esempio iniziale dipende dalla notizia esatta. Supponiamo che la notizia sia invece «il figlio maggiore è una femmina». Allora il nuovo spazio campionario è $\{\mathrm{FM}, \mathrm{FF}\}$, e la probabilità di due figlie è $\frac{1}{2}$. La notizia «almeno uno è una femmina» lascia tre famiglie. La notizia «il maggiore è una femmina» ne lascia solo due. Scrivi ogni volta il nuovo spazio campionario, e non tirare a indovinare dalle parole.
:::

::: check chk:cnd-restrict
1. Si lancia un dado e si viene a sapere che il numero è almeno 3. Trova la probabilità che sia pari.
2. Si lanciano due monete e si viene a sapere che almeno una mostra testa. Trova la probabilità che tutte e due mostrino testa.
3. Nell'@ex:cnd-revision, si sceglie a caso uno studente promosso. Trova la probabilità che questo studente abbia frequentato il corso.
4. Si lanciano due dadi e si viene a sapere che il dado rosso mostra 6. Trova la probabilità che la somma sia almeno 10.
:::
