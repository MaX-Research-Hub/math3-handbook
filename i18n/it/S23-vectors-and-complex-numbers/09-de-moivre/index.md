---
title: "La formula di De Moivre"
source: content/S23-vectors-and-complex-numbers/09-de-moivre/index.md
source_hash: "8a1387f0"
translator: agent
reviewed_by: ""
---

Quanto vale $(1 + i)^{20}$? Venti moltiplicazioni a mano richiedono molto tempo, e un solo errore rovina il risultato. Il Capitolo 8 offre una strada più breve. Ogni fattore $1 + i$ ruota il piano di $\pi/4$ e lo dilata di $\sqrt{2}$. Quindi le potenze di $1 + i$ si dispongono su una spirale (@fig:moivre-opening), e la ventesima potenza ha modulo $(\sqrt{2})^{20} = 1024$ e argomento $20 \cdot \pi/4 = 5\pi$. L'angolo $5\pi$ punta nella direzione di $\pi$, quindi $(1 + i)^{20} = -1024$.

::: figure fig:moivre-opening {fig=s23-moivre-opening width=0.75}
Le potenze $(1 + i)^n$ per $n = 0, 1, \dots, 8$. Ogni passo ruota di $\pi/4$ e dilata di $\sqrt{2}$, così i punti stanno su una spirale. Dopo otto passi la rotazione è $2\pi$, e $(1 + i)^8 = 16$.
:::

Questa regola per le potenze è la formula di De Moivre. In questo capitolo la dimostriamo, e la usiamo per trovare formule per $\cos n\theta$ e $\sin n\theta$ e per sommare molti coseni insieme. Alla fine scriviamo $\cos\theta + i\sin\theta$ come $e^{i\theta}$, e le regole del capitolo diventano le regole delle potenze.

## Obiettivi

Dopo questo capitolo saprai:

1. calcolare potenze di un numero complesso con la formula di De Moivre, anche con esponenti negativi;
2. trovare formule per $\cos n\theta$ e $\sin n\theta$, e scrivere potenze di $\cos\theta$ con i coseni dei multipli di $\theta$;
3. sommare espressioni come $\cos\theta + \cos 2\theta + \dots + \cos n\theta$ in forma chiusa;
4. scrivere un numero complesso in forma esponenziale $re^{i\theta}$ e calcolare con questa forma;
5. spiegare perché la formula vale solo per esponenti interi, e perché $e^{i\alpha} = e^{i\beta}$ non dà $\alpha = \beta$.

## Che cosa ti serve

Serve il Capitolo 8: la forma trigonometrica, la regola del prodotto (@thm:polar-product) e la regola del quoziente (@prop:polar-quotient). Dai volumi precedenti servono le dimostrazioni per induzione, gli sviluppi di $(a + b)^n$ per $n$ piccolo e la somma di una serie geometrica. Nella Sezione 4 un'osservazione usa le derivate di $\sin$ e $\cos$.

::: note {for=teachers}
La Sezione 1 dimostra la formula per induzione per $n \ge 0$, e poi per $n$ negativo con la regola del quoziente. Molti studenti cercano di usare la formula per $n = 1/2$, perciò il @pit:moivre-integer-only mostra i due valori di una radice quadrata, e il Capitolo 10 tratta le radici in modo completo. Le Sezioni 2 e 3 sono esercizi di algebra, e la classe può farne anche una sola. La Sezione 4 introduce $e^{i\theta}$ per definizione, e lo dice chiaramente. Il limite di $(1 + i\pi/n)^n$ e la velocità di $e^{it}$ sono motivi per la notazione, non dimostrazioni.
:::
