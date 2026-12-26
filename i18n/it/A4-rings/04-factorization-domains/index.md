---
title: Domini euclidei, domini a ideali principali e domini a fattorizzazione unica
source: content/A4-rings/04-factorization-domains/index.md
source_hash: "0ba70cdb"
translator: agent
reviewed_by: ""
---

Negli interi, $6 = 2 \cdot 3$, e non esiste altra scomposizione in primi. Ora lavoriamo nell'anello $\mathbb{Z}[\sqrt{-5}]$ dei numeri $a + b\sqrt{-5}$ con $a$ e $b$ interi. Lì $6$ ha una seconda scomposizione,
$$ 6 = 2 \cdot 3 = (1 + \sqrt{-5})(1 - \sqrt{-5}) . $$
Nessuno dei quattro fattori si spezza ulteriormente, e nessun fattore a sinistra è un elemento invertibile moltiplicato per un fattore a destra (@fig:ufd-opening). Quindi la scomposizione in fattori irriducibili non è unica in questo anello.

::: figure fig:ufd-opening {fig=a4-ufd-opening width=0.9}
I due alberi di scomposizione di $6$ in $\mathbb{Z}[\sqrt{-5}]$. A sinistra: $6 = 2 \cdot 3$. A destra: $6 = (1 + \sqrt{-5})(1 - \sqrt{-5})$. Sotto ogni foglia è indicata la sua norma $a^2 + 5b^2$. Le norme sono 4, 9, 6 e 6, e nessun elemento dell'anello ha norma 2 o 3, quindi nessuna foglia si spezza.
:::

In questo capitolo ci si chiede quali domini si comportino come $\mathbb{Z}$. Anzitutto si separano due proprietà che coincidono in $\mathbb{Z}$: un elemento irriducibile non può essere spezzato, e un elemento primo divide uno dei fattori di ogni prodotto che divide. Poi si costruisce una catena di condizioni, ciascuna più debole della precedente. Un dominio euclideo ammette la divisione con resto. Un dominio a ideali principali ha solo ideali principali. Un dominio a fattorizzazione unica ha fattorizzazione unica in elementi irriducibili. Ciascuna condizione implica la successiva, e le dimostrazioni sono le dimostrazioni di F1 per gli interi, scritte in termini di ideali.

Gli interi gaussiani $\mathbb{Z}[i]$ sono l'esempio principale. Essi ammettono la divisione con resto, quindi hanno fattorizzazione unica. I primi di $\mathbb{Z}[i]$ rispondono a un'antica domanda: quali primi sono somma di due quadrati? Un pacchetto Go calcola i MCD e le scomposizioni in $\mathbb{Z}[i]$. Il capitolo si conclude con anelli in cui la fattorizzazione unica non vale, e con gli ideali che Kummer e Dedekind inventarono per rimediare.

## Obiettivi

Dopo questo capitolo saprai:

- tradurre la divisibilità in un'inclusione di ideali principali, e stabilire quando due elementi sono associati;
- distinguere gli elementi irriducibili dagli elementi primi, e dimostrare che 2 è irriducibile ma non primo in $\mathbb{Z}[\sqrt{-5}]$;
- eseguire la divisione con resto in $\mathbb{Z}[i]$, e applicare l'algoritmo di Euclide esteso in quell'anello;
- dimostrare che un dominio euclideo è un dominio a ideali principali, e che un dominio a ideali principali è un dominio a fattorizzazione unica;
- trovare i primi di $\mathbb{Z}[i]$, scomporre un intero gaussiano, e stabilire quali primi sono somma di due quadrati;
- dimostrare che la fattorizzazione unica non vale in $\mathbb{Z}[\sqrt{-5}]$, $\mathbb{Z}[\sqrt{-3}]$ e nell'anello dei polinomi privi del termine in $x$.

## Prerequisiti

Dal Capitolo 3 servono i [[integral-domain|domini]], gli [[quadratic-integer-ring|anelli quadratici]] $\mathbb{Z}[\sqrt d]$ e la loro [[ring-norm|norma]]. Dai Capitoli 1 e 2 servono gli [[ring-unit|elementi invertibili]], gli [[ideal|ideali]], gli [[principal-ideal|ideali principali]], gli [[prime-ideal|ideali primi]] e gli [[maximal-ideal|ideali massimali]]. Da F1 servono la [[divides|divisibilità]], il [[greatest-common-divisor|massimo comune divisore]], l'[[euclidean-algorithm|algoritmo di Euclide]], l'[[bezout-identity|identità di Bézout]], il [[euclid-lemma|lemma di Euclide]] e la [[prime-factorization|scomposizione in primi]] (Capitoli 8 e 9). Da A2, Capitolo 5 servono i [[irreducible-polynomial|polinomi irriducibili]] e la fattorizzazione unica in $F[x]$.
