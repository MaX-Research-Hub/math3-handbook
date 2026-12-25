---
title: Confronto tra buoni ordinamenti
source: content/F3-set-theory/03-well-orders-ordinals/03-wo-comparison.md
source_hash: "a01bf404"
translator: agent
reviewed_by: ""
---

Due insiemi finiti si possono confrontare per grandezza: si accoppiano i loro elementi uno a uno e si vede quale insieme finisce prima. Per due buoni ordinamenti vale la stessa idea, senza contare. Si accoppia l'elemento minimo di uno con l'elemento minimo dell'altro, poi il successivo con il successivo, e si continua. In un punto senza successore immediato, come $\infty$ in $\mathbb{N} \cup \{\infty\}$, quel punto si accoppia con l'elemento minimo non ancora usato dell'altro ordinamento. Il teorema di questa sezione dice che il processo è ben definito e che termina in uno di tre modi.

## Il teorema di confronto

::: theorem thm:wo-comparison (Confronto tra buoni ordinamenti)
Siano $A$ e $B$ due insiemi ben ordinati. Vale esattamente una di queste condizioni:

1. $A \cong B$;
2. $A \cong B_b$ per un certo $b \in B$;
3. $A_a \cong B$ per un certo $a \in A$.

In ogni caso l'isomorfismo è unico e, nel caso 2 o 3, il punto $b$ o $a$ è unico.
:::

La dimostrazione non costruisce l'accoppiamento passo per passo. Scrive subito l'accoppiamento completo, come insieme di coppie. Un punto $a$ va a un punto $b$ quando la parte di $A$ sotto $a$ ha la stessa forma della parte di $B$ sotto $b$. Poi si verifica che questo insieme di coppie è un isomorfismo tra segmenti iniziali e che uno dei due segmenti è l'intero ordinamento.

::: proof
Sia
$$ f = \{(a, b) \in A \times B : A_a \cong B_b\} . $$ {#eq:wo-matching}
*Passo 1: $f$ è una funzione iniettiva.* Se $(a, b)$ e $(a, b')$ stanno in $f$, allora $B_b \cong A_a \cong B_{b'}$, quindi $b = b'$ per la @prop:wo-segments-distinct. Allo stesso modo, $(a, b)$ e $(a', b)$ in $f$ danno $a = a'$. Sia $D \subseteq A$ il dominio di $f$ e $R \subseteq B$ la sua immagine.

*Passo 2: $f$ è crescente.* Sia $(a, b) \in f$ e $a' < a$. Sia $g : A_a \to B_b$ l'isomorfismo. Manda il segmento $A_{a'}$ di $A_a$ sul segmento di $B_b$ sotto $g(a')$, quindi $A_{a'} \cong B_{g(a')}$. Quindi $a' \in D$ e $f(a') = g(a') < b = f(a)$. Questo mostra due cose: $D$ è un segmento iniziale di $A$ e $f$ è crescente. Lo stesso ragionamento con i ruoli di $A$ e $B$ scambiati mostra che $R$ è un segmento iniziale di $B$. Quindi $f$ è un isomorfismo di $D$ su $R$.

*Passo 3: $D = A$ oppure $R = B$.* Supponi il contrario. Allora $D = A_a$ e $R = B_b$ per certi $a$ e $b$, per la @prop:wo-segments-are-wa. Ora $f$ è un isomorfismo di $A_a$ su $B_b$, quindi $(a, b) \in f$ e $a \in D = A_a$. Questo è falso.

*Passo 4: i tre casi.* Se $D = A$ e $R = B$, allora $A \cong B$. Se $D = A$ e $R \ne B$, allora $R = B_b$ per un certo $b$, e $A \cong B_b$. Se $D \ne A$, allora $R = B$, e $A_a \cong B$.

*Passo 5: vale un solo caso.* Se $A \cong B$ e $A \cong B_b$, allora $B \cong B_b$, contro la @prop:wo-no-segment-iso. Se $A_a \cong B$ e $A \cong B_b$, sia $g : A \to B_b$ un isomorfismo. Manda $A_a$ su $B_{g(a)}$, un segmento di $B_b$, quindi $B \cong A_a \cong B_{g(a)}$, di nuovo contro la @prop:wo-no-segment-iso. Il caso $A \cong B$ e $A_a \cong B$ è il primo caso con i ruoli scambiati. L'unicità dell'isomorfismo è la @prop:wo-iso-unique e l'unicità di $a$ o $b$ è la @prop:wo-segments-distinct.
:::

::: lean thm:wo-comparison
:::

L'insieme $f$ dell'@eq:wo-matching è un insieme per separazione (@def:zfc-separation), come sottoinsieme di $A \times B$. La dimostrazione non sceglie nulla: ogni coppia sta in $f$ oppure no, per una proprietà che non dipende da alcuna scelta. Il Capitolo 4 costruisce applicazioni di questo tipo per ricorsione transfinita, e la dimostrazione qui sopra è un caso anticipato di quel metodo.

La @fig:wo-comparison mostra il caso 2. L'accoppiamento manda ogni numero naturale in sé stesso, il primo punto dopo la copia di $\mathbb{N}$ in $A$ nel primo punto dopo di esso in $B$, e il secondo nel secondo. Poi $A$ finisce e $B$ continua.

::: figure fig:wo-comparison {fig=f3-wo-comparison width=0.85}
Due buoni ordinamenti accoppiati dal basso. L'ordinamento $A$ è una copia di $\mathbb{N}$ con due punti in più, e $B$ è una copia di $\mathbb{N}$ con cinque punti in più. L'accoppiamento unisce ogni punto di $A$ con il punto di $B$ che gli corrisponde. I punti di $B$ dopo l'ultimo punto accoppiato sono colorati: $A$ è isomorfo al segmento di $B$ sotto il terzo punto aggiuntivo di $B$.
:::

## Un preordinamento tra buoni ordinamenti

Scrivi $A \preceq B$ quando $A$ è isomorfo a $B$ o a un segmento iniziale $B_b$. Il teorema di confronto dice che $A \preceq B$ oppure $B \preceq A$ per due buoni ordinamenti qualsiasi. Dice anche che $A \preceq B$ e $B \preceq A$ insieme danno $A \cong B$: altrimenti due dei tre casi varrebbero insieme. Quindi i buoni ordinamenti, a meno di isomorfismo, formano un ordinamento lineare. Le sezioni seguenti trasformano le classi di questo ordinamento in insiemi, gli ordinali.

::: pitfall
L'ordinamento $\preceq$ richiede un isomorfismo su un segmento iniziale, non su un sottoinsieme qualsiasi. L'ordinamento $\mathbb{N}$ è isomorfo al sottoinsieme $\{0\} \times \mathbb{N}$ di $\{0, 1\} \times \mathbb{N}$, che è un segmento iniziale. È anche isomorfo al sottoinsieme $\{1\} \times \mathbb{N}$, che non lo è. Per i buoni ordinamenti le due nozioni alla fine coincidono: se $A$ è isomorfo a un sottoinsieme di $B$, allora $A \preceq B$ (@exr:wo-order-preserving-type).
:::

## Confronto tra buoni ordinamenti finiti

Per buoni ordinamenti finiti l'accoppiamento dell'@eq:wo-matching è l'elenco dell'@alg:wo-check, letto in parallelo. L'elemento $k$-esimo di $A$ ha $k$ elementi sotto di sé, quindi il suo segmento è isomorfo al segmento dell'elemento $k$-esimo di $B$.

::: algorithm alg:wo-compare (Confronta due buoni ordinamenti finiti)
1. elenca $A$ e $B$ in ordine crescente con l'@alg:wo-check, come $a_0 < a_1 < \dots < a_{m-1}$ e $b_0 < b_1 < \dots < b_{n-1}$
2. per $i = 0, 1, \dots, \min(m, n) - 1$
3. | poni $f(a_i) = b_i$
4. se $m = n$: restituisci $f$ e "$A \cong B$"
5. se $m < n$: restituisci $f$ e "$A \cong B_{b_m}$"
6. restituisci $f$ e "$A_{a_n} \cong B$", con $f$ l'isomorfismo di $A_{a_n}$ su $B$
:::

La funzione Go `Compare` del pacchetto `examples/F3/wellorder` fa lo stesso. Restituisce l'accoppiamento come map e il caso come $0$, $-1$ o $+1$:

```go file=examples/F3/wellorder/wellorder.go region=compare
f := map[int]int{}
i := 0
for i < len(la) && i < len(lb) {
    f[la[i]] = lb[i] // the least element not yet matched goes to the least element not yet used
    i++
}
switch {
case i == len(la) && i == len(lb):
    return f, 0, true
case i == len(la):
    return f, -1, true // a runs out first: f maps a onto the segment of b below lb[i]
default:
    return f, +1, true // b runs out first
}
```

Il test del pacchetto costruisce coppie casuali di buoni ordinamenti finiti e verifica che il caso coincida con le grandezze: $0$ quando $m = n$, $-1$ quando $m < n$ e $+1$ quando $m > n$. Per ordinamenti finiti il teorema di confronto non dice nulla di nuovo. Il suo contenuto sta nel caso infinito, dove le grandezze non decidono la questione, come mostra l'@ex:wo-isomorphisms.

::: check chk:wo-comparison
1. Quale caso del @thm:wo-comparison vale per $A = \mathbb{N} \cup \{\infty\}$ e $B = \{0, 1\} \times \mathbb{N}$? Indica il punto $b$ o $a$.
2. Nella dimostrazione, perché il dominio $D$ di $f$ è un segmento iniziale di $A$?
3. Esegui l'@alg:wo-compare su $A$: $2 < 0 < 1$ e $B$: $1 < 3 < 0 < 2$.
:::
