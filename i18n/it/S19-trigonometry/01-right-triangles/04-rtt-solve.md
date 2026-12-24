---
title: "Risolvere un triangolo rettangolo"
source: content/S19-trigonometry/01-right-triangles/04-rtt-solve.md
source_hash: "3f1c91cf"
translator: agent
reviewed_by: ""
---

Ora possiamo rispondere alla domanda sulla scala. La scala è l'ipotenusa, lunga 5 m, e l'altezza sulla parete è il cateto opposto all'angolo di $70^\circ$. Quindi l'altezza è $5 \sin 70^\circ$. In questa sezione troviamo tutti gli elementi di un triangolo rettangolo in questo modo, e procediamo anche al contrario: dai lati agli angoli.

## Che cosa significa risolvere un triangolo

Un triangolo ha sei elementi: tre lati e tre angoli. **Risolvere un triangolo** significa trovare tutti e sei gli elementi a partire da quelli assegnati. Per un triangolo rettangolo, un angolo è di $90^\circ$. Altri due elementi fissano il triangolo se almeno uno di essi è un lato:

1. un lato e un angolo acuto, oppure
2. due lati.

Due angoli acuti non fissano un triangolo rettangolo. Tutti i triangoli rettangoli con gli angoli di $40^\circ$ e $50^\circ$ sono simili, ma possono avere dimensioni qualsiasi.

## Un lato e un angolo

Quando è assegnato un angolo acuto $A$, l'altro angolo acuto è $90^\circ - A$. Per i lati usiamo le regole della Sezione 2: il cateto opposto è $c \sin A$, il cateto adiacente è $c \cos A$, e il cateto opposto è il cateto adiacente moltiplicato per $\tan A$.

::: example ex:rtt-ladder (La scala)
Una scala lunga 5 m forma un angolo di $70^\circ$ con il suolo, come nella @fig:rtt-opening. L'ipotenusa è $c = 5$. L'altezza sulla parete è il cateto opposto a $70^\circ$, e la distanza dal muro al piede della scala è il cateto adiacente:
$$ h = 5 \sin 70^\circ \approx 5 \cdot 0.9397 \approx 4.70 \text{ m}, \qquad d = 5 \cos 70^\circ \approx 1.71 \text{ m} . $$
L'angolo in cima alla scala è $90^\circ - 70^\circ = 20^\circ$. Verifica con il teorema di Pitagora: $4.698^2 + 1.710^2 \approx 22.07 + 2.92 = 24.99 \approx 25 = 5^2$.
:::

Scegli il rapporto che contiene il lato che conosci e il lato che vuoi. Se conosci il cateto adiacente e vuoi il cateto opposto, usa la tangente. Se conosci l'ipotenusa, usa il seno o il coseno.

::: example ex:rtt-roof (Un tetto)
Un tetto sale con un angolo di $32^\circ$ e la sua semilarghezza orizzontale è di 4.5 m. A che altezza sta il colmo sopra la sommità delle pareti e quanto è lunga una falda?

La semilarghezza è il cateto adiacente a $32^\circ$. L'altezza è opposta, quindi $h = 4.5 \tan 32^\circ \approx 4.5 \cdot 0.6249 \approx 2.81$ m. La falda è l'ipotenusa $c$, con $4.5 = c \cos 32^\circ$, quindi $c = \frac{4.5}{\cos 32^\circ} \approx \frac{4.5}{0.8480} \approx 5.31$ m.
:::

## Due lati: trovare un angolo

Quando sono assegnati due lati, il terzo lato si ricava dal teorema di Pitagora, e un rapporto tra due lati dà il seno, il coseno o la tangente di un angolo. A questo punto serve l'angolo stesso. Per il @cor:rtt-one-angle esiste esattamente un angolo acuto con un dato seno tra 0 e 1, quindi la domanda ha una sola risposta.

La calcolatrice trova questo angolo con la seconda funzione del tasto del seno. Allo stesso modo, le seconde funzioni dei tasti del coseno e della tangente danno l'angolo acuto con un dato coseno o tangente. Le etichette su questi tasti usano una notazione che il Capitolo 11 spiega. Qui usiamo i tasti solo per passare da un rapporto a un angolo.

::: example ex:rtt-ramp (Una rampa)
Una rampa per sedie a rotelle sale di 0.5 m su uno sviluppo orizzontale di 6 m, come nella @fig:rtt-ramp. Trova il suo angolo e la sua lunghezza.

Il dislivello è opposto all'angolo $A$ della rampa, e lo sviluppo è adiacente. Quindi $\tan A = \frac{0.5}{6} \approx 0.08333$. La seconda funzione della tangente dà $A \approx 4.76^\circ$. La lunghezza è $\sqrt{6^2 + 0.5^2} = \sqrt{36.25} \approx 6.02$ m. Molte norme edilizie richiedono una pendenza di al massimo 1 su 12, e questa rampa ha esattamente questa pendenza: $\frac{0.5}{6} = \frac{1}{12}$.
:::

::: figure fig:rtt-ramp {fig=s19-rtt-ramp width=0.9}
Una rampa sale di 0.5 m su uno sviluppo orizzontale di 6 m. Il suo angolo $A$ ha $\tan A = \frac{1}{12}$, quindi $A \approx 4.76^\circ$. La scala verticale è la stessa della scala orizzontale.
:::

::: example ex:rtt-isosceles (Gli angoli di un triangolo isoscele)
Un triangolo ha per lati 10, 10 e 12. Trova i suoi angoli e la sua area.

L'altezza dal vertice compreso tra i due lati uguali divide il triangolo in due triangoli rettangoli con ipotenusa 10 e un cateto di 6. L'angolo alla base $A$ ha cateto adiacente 6, quindi $\cos A = \frac{6}{10} = 0.6$ e $A \approx 53.13^\circ$. L'angolo al vertice è $180^\circ - 2A \approx 73.74^\circ$. L'altezza è $\sqrt{100 - 36} = 8$, quindi l'area è $\frac12 \cdot 12 \cdot 8 = 48$.
:::

## Due insidie della calcolatrice

::: pitfall pit:rtt-mode (Gradi o radianti)
Una calcolatrice misura gli angoli in gradi o in radianti, un'unità del Capitolo 6. In modalità radianti, premendo il tasto del seno e poi 70 si ottiene circa 0.774, non 0.940. La calcolatrice non dà alcun avviso. Prima di ogni calcolo, controlla la modalità con un valore che conosci: in modalità gradi, $\sin 30^\circ = 0.5$.
:::

::: pitfall pit:rtt-rounding (Arrotonda alla fine)
Mantieni il valore completo nella calcolatrice fino all'ultimo passaggio e arrotonda solo la risposta. Nell'@ex:rtt-ramp, l'angolo arrotondato a $4.8^\circ$ restituisce il dislivello $6 \tan 4.8^\circ \approx 0.504$ m, non 0.5 m. Un piccolo errore in un angolo può produrre un grande errore in un lato lungo.
:::

::: check chk:rtt-solve
1. Un triangolo rettangolo ha ipotenusa 20 e un angolo acuto di $35^\circ$. Trova i suoi cateti.
2. Un triangolo rettangolo ha cateti 7 e 9. Trova i suoi angoli acuti.
3. Un aquilone vola su un filo teso lungo 60 m, con un angolo di $50^\circ$ rispetto al suolo. La mano che tiene il filo è a 1.5 m dal suolo. Quanto è alto l'aquilone?
:::
