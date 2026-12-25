---
title: Congruenze
source: content/F1-proofs/09-primes-congruences/04-congruences.md
source_hash: "5d10a9de"
translator: agent
reviewed_by: ""
---

Oggi è martedì. Che giorno della settimana sarà tra 100 giorni? Non ti serve un calendario. Ogni 7 giorni si torna al martedì, e $100 = 14 \cdot 7 + 2$, quindi tra 100 giorni sarà 2 giorni dopo martedì, cioè giovedì. Conta solo il resto di 100 nella divisione per 7. Il Capitolo 6 ha dato un nome a questa idea, congruenza modulo $n$, e ha mostrato che è una relazione di equivalenza (@ex:rel-congruence). Questa sezione la trasforma in uno strumento di calcolo.

## Congruenza e resti

::: definition def:congruence (Congruenza modulo n)
Sia $n \geq 1$. Due interi $a$ e $b$ sono **congrui** modulo $n$ se $n \mid a - b$. Si scrive $a \equiv b \pmod{n}$.
:::

Quindi $100 \equiv 2 \pmod{7}$, poiché $100 - 2 = 98 = 7 \cdot 14$. Inoltre $-1 \equiv 6 \pmod{7}$ e $10 \equiv 1 \pmod{9}$. Ogni intero è congruo a ogni altro modulo 1. Due numeri sono congrui modulo 2 quando entrambi sono pari o entrambi sono dispari. La proposizione seguente dice che essere congrui significa avere lo «stesso resto», che è il modo in cui hai ragionato per i giorni della settimana.

::: proposition prop:pc-same-remainder (Congrui significa con lo stesso resto)
Sia $n \geq 1$. Allora $a \equiv b \pmod{n}$ se e solo se $a \bmod n = b \bmod n$. In particolare, ogni intero è congruo a esattamente uno tra $0, 1, \dots, n - 1$, cioè al proprio resto.
:::

::: proof
Scriviamo $a = qn + r$ e $b = q'n + r'$ con $0 \leq r, r' < n$ (@thm:division-algorithm). Allora $a - b = (q - q')n + (r - r')$. Se $r = r'$, allora $n \mid a - b$. Viceversa, se $n \mid a - b$, allora $n \mid r - r'$. Ma $-n < r - r' < n$ e l'unico multiplo di $n$ in questo intervallo è 0, quindi $r = r'$.
:::

::: lean prop:pc-same-remainder
:::

::: definition def:residue-class (Classi di resto)
Sia $n \geq 1$. La **classe di resto** di un intero $a$ modulo $n$ è l'insieme
$$ [a] = \{ b \in \mathbb{Z} : b \equiv a \pmod{n} \} = \{ \dots, a - 2n, a - n, a, a + n, a + 2n, \dots \} . $$
:::

Le classi di resto sono le classi di equivalenza della congruenza modulo $n$ (@def:equivalence-class). Per la @prop:pc-same-remainder ce ne sono esattamente $n$, cioè $[0], [1], \dots, [n - 1]$, e formano l'insieme $\mathbb{Z}_n$ dell'@ex:rel-integers-mod-n. Modulo 7 la classe $[2]$ è $\{\dots, -12, -5, 2, 9, 16, \dots\}$: tutti i giorni che cadono di giovedì quando il giorno 0 è un martedì.

## Aritmetica delle congruenze

Puoi sostituire un numero con uno congruo in somme, prodotti e potenze. Il Capitolo 6 ha verificato questo per somme e prodotti (@ex:rel-addition-mod-n). Qui aggiungiamo le potenze.

::: proposition prop:pc-congruence-arithmetic (Regole delle congruenze)
Siano $a \equiv a' \pmod{n}$ e $b \equiv b' \pmod{n}$. Allora

1. $a + b \equiv a' + b' \pmod{n}$;
2. $ab \equiv a'b' \pmod{n}$;
3. $a^k \equiv a'^k \pmod{n}$ per ogni $k \in \mathbb{N}$.
:::

::: proof
Scriviamo $a - a' = ns$ e $b - b' = nt$.

1. $(a + b) - (a' + b') = n(s + t)$.
2. $ab - a'b' = a(b - b') + (a - a')b' = n(at + sb')$.
3. Per induzione su $k$. Per $k = 0$ entrambi i membri valgono 1. Se $a^k \equiv a'^k$, allora il punto 2, applicato a questa congruenza e a $a \equiv a'$, dà $a^{k+1} \equiv a'^{k+1}$.
:::

Con queste regole puoi ridurre a ogni passo e tenere i numeri piccoli.

::: example ex:pc-last-digit (La cifra delle unità)
Qual è la cifra delle unità di $7^{100}$? La cifra delle unità è il resto modulo 10. Calcola le potenze di 7 modulo 10: $7^1 \equiv 7$, $7^2 = 49 \equiv 9$, $7^3 \equiv 9 \cdot 7 = 63 \equiv 3$ e $7^4 \equiv 3 \cdot 7 = 21 \equiv 1$. Quindi $7^{100} = (7^4)^{25} \equiv 1^{25} = 1 \pmod{10}$ e la cifra delle unità è 1. Il numero $7^{100}$ ha 85 cifre, e non l'abbiamo mai scritto per intero.
:::

::: example ex:pc-powers-of-three (Potenze di 3 modulo 7)
Le potenze di 3 modulo 7 sono $1, 3, 2, 6, 4, 5$, e poi $3^6 \equiv 1$, quindi si ripetono. La @fig:clock-mod-7 le disegna su un orologio con 7 ore. Poiché $100 = 16 \cdot 6 + 4$, si ottiene $3^{100} = (3^6)^{16} \cdot 3^4 \equiv 3^4 \equiv 4 \pmod{7}$.
:::

::: figure fig:clock-mod-7 {fig=f1-clock-mod-7 width=0.45}
Gli interi modulo 7 su un orologio. Le frecce uniscono le potenze $3^0, 3^1, \dots, 3^5$, che sono 1, 3, 2, 6, 4 e 5. Il passo successivo riporta il percorso a 1, poiché $3^6 \equiv 1 \pmod{7}$. Il percorso passa per tutte le ore diverse da 0.
:::

::: example ex:pc-casting-out-nines (Il criterio del 9)
Poiché $10 \equiv 1 \pmod{9}$, vale anche $10^k \equiv 1 \pmod{9}$ per ogni $k$. Quindi un numero con cifre decimali $d_k \dots d_0$ (@def:base-representation) soddisfa
$$ d_k 10^k + \dots + d_1 10 + d_0 \equiv d_k + \dots + d_1 + d_0 \pmod{9} . $$
Un numero è congruo alla somma delle sue cifre modulo 9. Per esempio $2026 \equiv 2 + 0 + 2 + 6 = 10 \equiv 1 \pmod{9}$, e infatti $2026 = 9 \cdot 225 + 1$. In particolare, $9 \mid n$ esattamente quando 9 divide la somma delle cifre di $n$.
:::

::: pitfall pit:pc-no-division
Le congruenze si possono sommare e moltiplicare, ma non dividere. Da $2 \cdot 3 \equiv 2 \cdot 0 \pmod{6}$ non puoi cancellare il 2: $3 \not\equiv 0 \pmod{6}$. La @sec:fermat-euler mostra che puoi cancellare un fattore coprimo con $n$. Nemmeno gli esponenti si possono ridurre modulo $n$: $2^{10} = 1024 \equiv 2 \pmod{7}$, ma $2^{3} = 8 \equiv 1 \pmod{7}$, benché $10 \equiv 3 \pmod{7}$. Gli esponenti modulo 7 si riducono modulo 6, come spiega la @sec:fermat-euler.
:::

::: check chk:pc-congruences
1. Quali di queste sono vere: $39 \equiv 4 \pmod{7}$, $-3 \equiv 11 \pmod{7}$, $100 \equiv 1 \pmod{11}$?
2. Trova il resto di $2^{20}$ nella divisione per 7.
3. Trova la cifra delle unità di $3^{2026}$.
4. Dimostra che $n^2 \equiv 0$ oppure $n^2 \equiv 1 \pmod{4}$ per ogni intero $n$.
:::
