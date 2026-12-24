---
title: '$\sin^2 x + \cos^2 x = 1$ e altre identità'
source: content/S19-trigonometry/08-identities/index.md
source_hash: "8be3b092"
translator: agent
reviewed_by: ""
---

Prendi un qualsiasi numero reale $t$, per esempio $t = 2.4$. Una calcolatrice dà $\sin 2.4 \approx 0.6755$ e $\cos 2.4 \approx -0.7374$. I quadrati valgono circa $0.4563$ e $0.5437$ e la loro somma è 1. Prova con $t = 100$ oppure $t = -7.3$ e la somma dei quadrati è di nuovo 1. La @fig:idn-opening mostra il perché. Il punto $P(t) = (\cos t, \sin t)$ sta sulla circonferenza goniometrica, quindi la sua distanza dall'origine è 1.

::: figure fig:idn-opening {fig=s19-idn-opening width=0.45}
Il punto $P(t)$ sulla circonferenza goniometrica e il triangolo rettangolo con cateti $|\cos t|$ e $|\sin t|$ e ipotenusa 1.
:::

Nel Capitolo 1 abbiamo dimostrato che $\sin^2 A + \cos^2 A = 1$ per angoli acuti, usando il teorema di Pitagora. In questo capitolo lo dimostriamo per ogni numero reale e lo usiamo. Da uno dei valori $\sin t$, $\cos t$ e $\tan t$ e dal quadrante troviamo gli altri due. Impariamo che cos'è un'identità, come si dimostra e come basti un solo valore per mostrare che un'equazione non è un'identità. Poi semplifichiamo espressioni, troviamo l'immagine di $\sin^4 x + \cos^4 x$ ed eliminiamo il parametro da una curva.

::: note {for=teachers}
La Sezione 1 dimostra l'identità fondamentale a partire dalla formula della distanza e ricava $1 + \tan^2 t = \frac{1}{\cos^2 t}$. La Sezione 2 trova gli altri valori a partire da un valore e dal quadrante. La Sezione 3 definisce un'identità goniometrica con il suo dominio e contrappone una dimostrazione a una verifica con dei valori. La Sezione 4 usa le identità per semplificare, per trovare l'immagine di una funzione e per eliminare un parametro. L'errore più comune è partire dall'equazione da dimostrare e arrivare a un'affermazione vera. Chiedi agli studenti di scrivere ogni dimostrazione come una catena di espressioni uguali, da un membro all'altro.
:::

## Obiettivi

Dopo questo capitolo saprai:

1. dimostrare che $\sin^2 t + \cos^2 t = 1$ e che $1 + \tan^2 t = \frac{1}{\cos^2 t}$ per tutti i numeri reali $t$ per cui i due membri sono definiti;
2. trovare $\cos t$ e $\tan t$ a partire da $\sin t$ e dal quadrante di $t$, e fare lo stesso a partire da uno qualsiasi dei tre valori;
3. spiegare che cos'è un'identità goniometrica, incluso il suo dominio;
4. dimostrare un'identità con una catena di espressioni uguali e confutare un'equazione con un solo valore;
5. semplificare espressioni goniometriche ed eliminare il parametro $t$ da $x = a\cos t$, $y = b\sin t$.

## Che cosa ti serve

Dal Capitolo 6 ti servono il seno, il coseno e la tangente di un numero reale (@def:rad-trig) e le regole di simmetria della @prop:rad-symmetry. Dal Capitolo 5 ti servono i segni del seno e del coseno nei quattro quadranti. Dal Capitolo 7 ti servono i grafici del seno e del coseno. Dal Capitolo 1 ti serve la convenzione $\sin^2 t = (\sin t)^2$. Da S16 ti serve la formula della distanza @eq:pyt-distance e da S11 il significato di un'[[identity|identità]] (@def:how-identity).
