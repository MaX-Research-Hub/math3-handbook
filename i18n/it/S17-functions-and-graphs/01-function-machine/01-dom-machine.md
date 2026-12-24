---
title: "Una funzione è una macchina"
source: content/S17-functions-and-graphs/01-function-machine/01-dom-machine.md
source_hash: "2c6a8536"
translator: agent
reviewed_by: ""
---

Una macchina prende un numero, lo raddoppia e aggiunge 3. Se inserisci 5, esce 13. Se inserisci $-2$, esce $-1$. La macchina non esita mai: per ogni numero che entra, esce esattamente un numero. In questa sezione rendiamo precisa questa idea.

## Ingressi e uscite

Una regola di questo genere compare in molti contesti. Un negozio vende penne a 2 l'una, quindi a ogni quantità di penne corrisponde un solo prezzo. Un termometro alla finestra dà una sola temperatura a ogni ora. Un elenco di una classe assegna a ogni studente un solo mese di nascita. In ogni caso c'è un insieme di ingressi e a ogni ingresso corrisponde esattamente un'uscita. Regole di questo genere sono le **funzioni**.

::: definition def:dom-function (Funzione)
Siano $A$ e $B$ due insiemi. Una funzione $f$ da $A$ a $B$ è una regola che assegna a ogni elemento $x$ di $A$ esattamente un elemento di $B$. Questo elemento è l'uscita di $f$ in $x$, e lo scriviamo $f(x)$. Scriviamo $f \colon A \to B$ per dire «$f$ è una funzione da $A$ a $B$».
:::

L'insieme $A$ è il **dominio** di $f$: l'insieme degli ingressi permessi. L'insieme $B$ è il **codominio** di $f$: l'insieme in cui devono stare le uscite. Le uscite non devono necessariamente riempire $B$. L'insieme delle uscite che effettivamente compaiono ha un nome proprio.

::: definition def:dom-range (Immagine)
Sia $f \colon A \to B$ una funzione. L'**immagine** di $f$ è l'insieme di tutte le uscite $f(x)$ con $x$ in $A$. Quindi un numero $y$ sta nell'immagine quando $y = f(x)$ per almeno un $x$ del dominio.
:::

Ogni uscita sta nel codominio, quindi l'immagine è una parte del codominio. Può essere tutto il codominio, oppure un insieme più piccolo.

::: example ex:dom-temperature
Uno studente legge un termometro in cinque ore di una giornata.

| ora | 6 | 9 | 12 | 15 | 18 |
|---|---|---|---|---|---|
| temperatura (°C) | 14 | 19 | 25 | 24 | 18 |

La tabella è una funzione $T$. Il suo dominio è l'insieme $\{6, 9, 12, 15, 18\}$, e $T(12) = 25$. Come codominio possiamo prendere tutti i numeri reali, perché una temperatura è un numero reale. L'immagine è l'insieme $\{14, 18, 19, 24, 25\}$ delle cinque temperature della tabella. La @fig:dom-temperature mostra la funzione come cinque punti.
:::

::: figure fig:dom-temperature {fig=s17-dom-temperature width=0.8}
La funzione $T$ dell'@ex:dom-temperature come cinque punti (ora, temperatura). I segni sull'asse verticale mostrano l'immagine: le cinque temperature che compaiono.
:::

La regola di una funzione può essere una formula, una tabella, un grafico o una frase. Ciò che conta è la condizione della definizione: un'uscita per ogni ingresso. La macchina all'inizio della sezione è la funzione $f$ con dominio e codominio tutti i numeri reali e regola $f(x) = 2x + 3$. Quindi $f(5) = 13$ e $f(-2) = -1$.

## Molti ingressi verso un'uscita

Una funzione può dare la stessa uscita a due ingressi diversi. La definizione non lo vieta. Vieta invece due uscite per un ingresso, e un ingresso senza uscita.

::: example ex:dom-arrows
Sia $A = \{1, 2, 3, 4\}$ e $B = \{0, 1, 2, 3\}$. Per $x$ in $A$, sia $f(x)$ il resto della divisione di $x^2$ per 4. I quadrati sono 1, 4, 9 e 16, quindi
$$ f(1) = 1, \quad f(2) = 0, \quad f(3) = 1, \quad f(4) = 0. $$
Ogni ingresso ha esattamente un'uscita, quindi $f$ è una funzione. Due ingressi danno 1 e due danno 0. L'immagine è $\{0, 1\}$, un insieme più piccolo del codominio $B$. Il pannello (a) della @fig:dom-arrows disegna $f$ con delle frecce.
:::

::: figure fig:dom-arrows {fig=s17-dom-arrows width=1}
Diagrammi a frecce da $A = \{1, 2, 3, 4\}$ a $B = \{0, 1, 2, 3\}$. (a) La funzione dell'@ex:dom-arrows: da ogni elemento di $A$ esce una sola freccia, e le frecce arrivano a 0 e a 1. (b) Dall'elemento 3 escono due frecce: questa non è una funzione. (c) Dall'elemento 4 non esce nessuna freccia: questa non è una funzione da $A$ a $B$.
:::

In un diagramma a frecce il criterio è facile da vedere. La regola è una funzione da $A$ a $B$ esattamente quando da ogni elemento di $A$ esce una freccia, e una sola. In un elemento di $B$ può arrivare un numero qualsiasi di frecce, anche nessuna.

::: example ex:dom-not-function
(a) A ogni numero $x \ge 0$ facciamo corrispondere «un numero il cui quadrato è $x$». Questa non è una funzione. L'ingresso 4 ha due numeri così, $2$ e $-2$, e la regola non dice quale prendere. Se prendiamo sempre quello non negativo, otteniamo la funzione $x \mapsto \sqrt{x}$, con $\sqrt{4} = 2$.

(b) A ogni mese dell'anno facciamo corrispondere «uno studente della classe nato in quel mese». Neanche questa è una funzione. In un mese può non essere nato nessuno studente, e in un altro possono esserne nati tre.

(c) A ogni studente della classe facciamo corrispondere il mese di nascita. Questa è una funzione dall'insieme degli studenti all'insieme dei dodici mesi. Molti studenti possono condividere lo stesso mese.
:::

La freccia $x \mapsto \sqrt{x}$ nel punto (a) è un modo breve di indicare una funzione con la sua regola: «$x$ va a $\sqrt{x}$». Quindi $f \colon \mathbb{R} \to \mathbb{R}$, $x \mapsto 2x + 3$ è la macchina dell'inizio. Qui $\mathbb{R}$ è l'insieme di tutti i numeri reali.

::: pitfall pit:dom-one-output (Un'uscita, non un ingresso)
Alcuni studenti pensano che una funzione debba dare uscite diverse a ingressi diversi. Non è così. La regola $x \mapsto x^2$ dà l'uscita 9 sia a 3 sia a $-3$, ed è comunque una funzione. La condizione riguarda gli ingressi: ogni ingresso ha esattamente un'uscita. Il Capitolo 6 studia le funzioni che danno anche uscite diverse a ingressi diversi.
:::

## L'immagine può essere più piccola del codominio

Il codominio è una scelta che facciamo quando indichiamo la funzione. L'immagine è un fatto che riguarda la funzione. Dobbiamo trovarla.

::: example ex:dom-range-squares
Sia $g$ la funzione dai numeri interi ai numeri interi con $g(n) = n^2$. Il codominio è l'insieme di tutti i numeri interi. L'immagine è l'insieme $\{0, 1, 4, 9, 16, \dots\}$ dei quadrati perfetti. Il numero 2 sta nel codominio ma non nell'immagine, perché nessun numero intero ha quadrato 2.
:::

Per la macchina $f(x) = 2x + 3$, l'immagine è tutto il codominio.

::: proposition prop:dom-linear-range (L'immagine di una regola lineare)
Siano $m \ne 0$ e $c$ due numeri, e sia $f \colon \mathbb{R} \to \mathbb{R}$ la funzione $f(x) = mx + c$. Allora l'immagine di $f$ è l'insieme $\mathbb{R}$ di tutti i numeri reali.
:::

::: proof
L'immagine è una parte del codominio $\mathbb{R}$. Dobbiamo quindi dimostrare che ogni numero reale $y$ sta nell'immagine. Sia $y$ un numero reale. Cerchiamo un ingresso $x$ con $mx + c = y$. Poiché $m \ne 0$, il numero $x = \frac{y - c}{m}$ esiste, e
$$ f(x) = m \cdot \frac{y - c}{m} + c = (y - c) + c = y. $$
Quindi $y$ è un'uscita di $f$, e $y$ sta nell'immagine.
:::

La dimostrazione mostra un metodo che useremo in tutto questo capitolo. Per decidere se $y$ sta nell'immagine, risolvi l'equazione $f(x) = y$ rispetto a $x$. Se una soluzione sta nel dominio, allora $y$ sta nell'immagine. La Sezione 5 usa questo metodo per regole più difficili.

::: pitfall pit:dom-range-codomain (Immagine e codominio)
Non prendere il codominio per l'immagine. Per $g(n) = n^2$ sugli interi, sia $2$ sia $-1$ stanno nel codominio, e nessuno dei due è un'uscita. L'immagine è l'insieme delle uscite che compaiono.
:::

## Quando due funzioni sono uguali?

Due macchine possono essere costruite in modi diversi e fare comunque lo stesso lavoro.

::: definition def:dom-equal (Funzioni uguali)
Due funzioni $f$ e $g$ sono uguali quando hanno lo stesso dominio e lo stesso codominio, e $f(x) = g(x)$ per ogni $x$ del dominio.
:::

::: example ex:dom-equal
(a) Siano $f(x) = (x + 1)^2 - x^2$ e $g(x) = 2x + 1$, entrambe da $\mathbb{R}$ a $\mathbb{R}$. Le regole sembrano diverse. Ma $(x + 1)^2 - x^2 = x^2 + 2x + 1 - x^2 = 2x + 1$ per ogni $x$. Quindi $f = g$.

(b) Sia $f(x) = x$ per ogni $x$ reale, e sia $h(x) = x$ per i numeri reali $x \ge 0$. Le regole sono uguali, ma i domini no. Quindi $f$ e $h$ sono funzioni diverse. Per esempio, $f(-1) = -1$, mentre $h(-1)$ non esiste.
:::

Quindi una funzione è più della sua formula. È la formula insieme al suo dominio. Questo conta nella Sezione 4, dove alcune formule ammettono solo alcuni ingressi, e nel Capitolo 6, dove restringiamo un dominio apposta.

::: check chk:dom-machine
1. Una macchina prende un numero, gli sottrae 4 e moltiplica il risultato per 3. Scrivi la sua regola come formula. Trova le uscite per 0 e per $-1$, e l'ingresso che dà 0.
2. Quali diagrammi a frecce da $A = \{1, 2, 3\}$ a $B = \{1, 2\}$ rappresentano funzioni? (a) $1 \to 1$, $2 \to 1$, $3 \to 1$ (b) $1 \to 1$, $1 \to 2$, $2 \to 2$, $3 \to 1$ (c) $1 \to 2$, $3 \to 1$.
3. Per $f \colon \mathbb{R} \to \mathbb{R}$, $f(x) = 5 - 2x$, trova l'ingresso con uscita 11. Perché ogni numero reale sta nell'immagine?
4. Sono $f(x) = (x - 1)(x + 1) + 1$ e $g(x) = x^2$, entrambe da $\mathbb{R}$ a $\mathbb{R}$, funzioni uguali?
:::
