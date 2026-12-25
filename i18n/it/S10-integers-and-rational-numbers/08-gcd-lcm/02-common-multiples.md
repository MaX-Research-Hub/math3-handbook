---
title: Multipli comuni
source: content/S10-integers-and-rational-numbers/08-gcd-lcm/02-common-multiples.md
source_hash: "0d6e52a4"
translator: agent
reviewed_by: ""
---

Torna agli autobus della pagina iniziale. L'autobus A parte ogni 4 minuti e l'autobus B ogni 6 minuti. Le partenze dell'autobus A sono i multipli di 4 e quelle dell'autobus B sono i multipli di 6. La @fig:gcl-buses le mostra tutte e due su una linea dei minuti. I tempi presenti in entrambi gli elenchi sono 12, 24, 36 e così via. Questi sono i multipli comuni di 4 e 6, e il più piccolo è 12.

::: figure fig:gcl-buses {fig=s10-gcl-buses width=0.85}
Salti di 4 sopra la linea e salti di 6 sotto. Si incontrano a 12, 24 e 36, i multipli comuni di 4 e 6.
:::

::: definition def:gcl-lcm (Minimo comune multiplo) {lean="none: the school definition as the smallest common multiple; Mathlib defines Nat.lcm a b as a * b / Nat.gcd a b and proves Nat.lcm_dvd"}
Un multiplo comune di due numeri è un numero divisibile per entrambi. Il **minimo comune multiplo**, in breve mcm, di due numeri $a$ e $b$ è il più piccolo dei loro multipli comuni maggiore di 0. Lo scriviamo $\operatorname{lcm}(a, b)$.
:::

Quindi $\operatorname{lcm}(4, 6) = 12$. Il prodotto $a \times b$ è sempre un multiplo comune, quindi il minimo comune multiplo non è mai maggiore di $a \times b$. Ma può essere più piccolo: $4 \times 6 = 24$, e $\operatorname{lcm}(4, 6) = 12$.

Nella @fig:gcl-buses, tutti i multipli comuni 12, 24 e 36 sono multipli di 12. Non è un caso.

::: proposition prop:gcl-multiples-of-lcm (Ogni multiplo comune è un multiplo del mcm)
Sia $L = \operatorname{lcm}(a, b)$. Ogni multiplo comune di $a$ e $b$ è un multiplo di $L$.
:::

::: proof
Sia $m$ un multiplo comune di $a$ e $b$. Dividiamo $m$ per $L$ con resto: $m = q \times L + r$, dove il resto $r$ è minore di $L$. Sia $m$ sia $q \times L$ sono multipli di $a$, quindi anche la loro differenza $r$ è un multiplo di $a$. Allo stesso modo, $r$ è un multiplo di $b$. Se $r$ fosse maggiore di 0, sarebbe un multiplo comune più piccolo di $L$. È impossibile. Quindi $r = 0$, e $m = q \times L$ è un multiplo di $L$.
:::

::: example ex:gcl-lcm (Minimi comuni multipli)
1. $\operatorname{lcm}(4, 6) = 12$.
2. $\operatorname{lcm}(12, 18) = 36$: i multipli di 18 sono 18, 36, 54, ..., e 36 è il primo divisibile per 12.
3. $\operatorname{lcm}(5, 7) = 35$. Per numeri primi tra loro, il minimo comune multiplo è il prodotto.
4. $\operatorname{lcm}(6, 18) = 18$, perché 6 divide 18.
5. $\operatorname{lcm}(8, 12) = 24$.
:::

::: example ex:gcl-lcm-non (Un controesempio)
Mia dice che il minimo comune multiplo di 12 e 18 è $12 \times 18 = 216$. È vero che 216 è un multiplo comune. Ma 36 è più piccolo, quindi 216 non è il minimo. Il prodotto è il minimo comune multiplo solo quando i due numeri sono primi tra loro.
:::

## Denominatori comuni

Per sommare $\tfrac{1}{4} + \tfrac{1}{6}$, scrivi entrambe le frazioni con uno stesso denominatore. Va bene qualsiasi multiplo comune di 4 e 6, ma il più piccolo, 12, mantiene i numeri piccoli: $\tfrac{1}{4} + \tfrac{1}{6} = \tfrac{3}{12} + \tfrac{2}{12} = \tfrac{5}{12}$.

::: example ex:gcl-method-denominator (Somma con il minimo comune denominatore)
Calcola $\tfrac{5}{12} + \tfrac{7}{18}$.

Passo 1. Calcola $\operatorname{lcm}(12, 18)$. I multipli di 18 sono 18, 36, ..., e 12 divide 36. Quindi il denominatore comune è 36.

Passo 2. Scrivi ogni frazione con denominatore 36: $\tfrac{5}{12} = \tfrac{15}{36}$, perché $36 \div 12 = 3$. E $\tfrac{7}{18} = \tfrac{14}{36}$, perché $36 \div 18 = 2$.

Passo 3. Somma i numeratori: $\tfrac{15}{36} + \tfrac{14}{36} = \tfrac{29}{36}$.

Passo 4. Controlla se si può ridurre: 29 è primo e non divide 36, quindi $\tfrac{29}{36}$ è già ai minimi termini.
:::

::: pitfall pit:gcl-mix-up (Divisore o multiplo?)
Il massimo comune divisore non è mai maggiore del numero più piccolo. Il minimo comune multiplo non è mai minore del numero più grande. Per 12 e 18, $\gcd = 6$ e $\operatorname{lcm} = 36$. Se il tuo risultato non rispetta queste regole, hai confuso le due idee. Piastrelle che stanno esattamente in due lati: serve un divisore. Tempi che si incontrano: serve un multiplo.
:::

::: check chk:gcl-common-multiples
1. Elenca i primi tre multipli comuni di 6 e 8, e calcola $\operatorname{lcm}(6, 8)$.
2. Calcola $\operatorname{lcm}(9, 12)$ e $\operatorname{lcm}(7, 9)$.
3. Calcola $\tfrac{3}{8} + \tfrac{5}{12}$ con il minimo comune denominatore.
4. Una luce lampeggia ogni 10 secondi e un'altra ogni 15 secondi. Ora lampeggiano insieme. Quando lampeggeranno di nuovo insieme?
:::
