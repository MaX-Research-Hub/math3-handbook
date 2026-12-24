---
title: "Funzioni inverse: far funzionare una macchina al contrario"
source: content/S17-functions-and-graphs/06-inverse/index.md
source_hash: "cb3bb81b"
translator: agent
reviewed_by: ""
---

Un serbatoio contiene 200 litri d'acqua e una pompa aggiunge 15 litri ogni minuto. Dopo $t$ minuti il serbatoio contiene $V = 200 + 15t$ litri. Questa è una macchina: un tempo entra e un volume esce. Spesso ci serve la direzione opposta. Quando il serbatoio contiene 500 litri? Risolviamo $200 + 15t = 500$ e otteniamo $t = 20$. In generale, $t = \frac{V - 200}{15}$. È la stessa macchina fatta funzionare al contrario: un volume entra e un tempo esce. La @fig:finv-opening mostra la macchina e la sua versione inversa.

::: figure fig:finv-opening {fig=s17-finv-opening width=1}
La macchina $f$ prende un tempo $t$ in minuti e produce il volume $200 + 15t$ in litri. La macchina inversa $f^{-1}$ prende un volume $V$ e produce il tempo $\frac{V - 200}{15}$. Il tempo 20 porta a 500, e 500 riporta a 20.
:::

Non tutte le macchine possono funzionare al contrario. La macchina «eleva al quadrato» manda sia 3 sia $-3$ a 9. Dall'uscita 9 non possiamo sapere quale ingresso è entrato. In questo capitolo determiniamo esattamente quali funzioni hanno una macchina inversa, la funzione inversa. Ne troviamo la formula e vediamo che il suo grafico è il simmetrico del grafico originale rispetto alla retta $y = x$. Quando una funzione non ha inversa, spesso possiamo ridurne il dominio in modo che la parte rimanente ne abbia una. È così che la radice quadrata nasce dal quadrato.

::: note {for=teachers}
La Sezione 1 definisce le funzioni iniettive, dimostra il criterio della retta orizzontale e mostra che le funzioni crescenti e decrescenti sono iniettive. La Sezione 2 definisce l'inversa con il suo dominio e la sua immagine, dimostra le due regole di annullamento e trova formule risolvendo $y = f(x)$ rispetto a $x$. La Sezione 3 dimostra che i grafici di $f$ e $f^{-1}$ sono simmetrici rispetto a $y = x$; l'insidia sul punto di incontro dei due grafici merita una discussione in classe. La Sezione 4 restringe le funzioni di secondo grado a un lato del vertice, il che dà la radice quadrata e le sue parenti. La Sezione 5 dimostra le regole per l'inversa dell'inversa e per l'inversa di una composizione, e studia le funzioni che sono la propria inversa. La notazione $f^{-1}$ non significa mai $\frac1f$: ripetilo spesso.
:::

## Obiettivi

Dopo questo capitolo saprai:

1. stabilire se una funzione è iniettiva, con l'algebra e con il criterio della retta orizzontale;
2. trovare l'inversa di una funzione, con il suo dominio e la sua immagine, e verificarla con la composizione;
3. disegnare il grafico di $f^{-1}$ a partire dal grafico di $f$ tramite la simmetria rispetto alla retta $y = x$;
4. restringere una funzione che non è iniettiva, come una funzione di secondo grado, e trovare l'inversa della restrizione;
5. usare le regole $(f^{-1})^{-1} = f$ e $(g \circ f)^{-1} = f^{-1} \circ g^{-1}$.

## Che cosa ti serve

Dal Capitolo 1 servono i domini e le immagini (@def:dom-function, @def:dom-range) e il criterio della retta verticale (@thm:dom-vertical-line). Dal Capitolo 5 servono la composizione e l'identità (@def:fcomp-composition, @thm:fcomp-assoc). Da S15 serve la forma canonica di un polinomio di secondo grado (@def:par-vertex-form) e la radice di un quadrato (@prop:surd-sqrt-square). Da S14 e dal Capitolo 5 serve che due rette con pendenze $m_1$ e $m_2$ sono perpendicolari quando $m_1 m_2 = -1$.
