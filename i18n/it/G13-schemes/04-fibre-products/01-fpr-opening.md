---
title: Una circonferenza sopra tre anelli
source: content/G13-schemes/04-fibre-products/01-fpr-opening.md
source_hash: "08647433"
translator: agent
reviewed_by: ""
---

## Soluzioni modulo m

Sia $C = \operatorname{Spec}\mathbb{Z}[x, y]/(x^2 + y^2 - 1)$. Per un anello $A$, l'insieme $C(A)$ dei punti a valori in $A$ è l'insieme delle soluzioni in $A$ (@ex:schm-solutions). Quindi $C(\mathbb{R})$ è la circonferenza unitaria, e $C(\mathbb{Z}/m)$ è un insieme finito. Un programma conta i suoi elementi.

| $m$ | $2$ | $3$ | $4$ | $5$ | $6$ | $7$ | $8$ | $9$ | $10$ | $11$ | $12$ | $13$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| soluzioni modulo $m$ | $2$ | $4$ | $8$ | $4$ | $8$ | $8$ | $16$ | $12$ | $8$ | $12$ | $32$ | $12$ |

Per un primo dispari $p$ il numero è $p - 1$ oppure $p + 1$. Per vederlo, prendi le rette per il punto $(-1, 0)$. La retta $y = t(x + 1)$ incontra la circonferenza in un altro punto, con
$$ x = \frac{1 - t^2}{1 + t^2} , \qquad y = \frac{2t}{1 + t^2} , $$ {#eq:fpr-circle-lines}
se $1 + t^2 \ne 0$. Per $t = 0$ ottieni $(1, 0)$. Se $1 + t^2 = 0$, non esiste un secondo punto. Ogni soluzione con $x \ne -1$ sta su esattamente una di queste rette. Per $x = -1$ si ha $y = 0$. Quindi il numero delle soluzioni è $p + 1$ meno il numero dei $t \in \mathbb{F}_p$ con $t^2 = -1$. Questo numero è $2$ se $p \equiv 1$ modulo $4$ e $0$ se $p \equiv 3$ modulo $4$.

## Uno schema, molte curve

Per un anello $A$ sia $C_A = \operatorname{Spec} A[x, y]/(x^2 + y^2 - 1)$. L'anello di $C_A$ è il prodotto tensoriale di $A$ con l'anello di $C$ su $\mathbb{Z}$. Che cosa possiamo dire dello schema $C_A$ senza l'equazione? Per il @thm:tnsm-algebra un omomorfismo da questo prodotto tensoriale in un anello $B$ è una coppia di omomorfismi, uno da ciascun fattore. Quindi un punto a valori in $B$ di $C_A$ è una coppia: un punto a valori in $B$ di $C$, e un morfismo $\operatorname{Spec} B \to \operatorname{Spec} A$. Questa proprietà descrive $C_A$ a meno di isomorfismo. Usa solo gli schemi $C$, $\operatorname{Spec} A$ e $\operatorname{Spec}\mathbb{Z}$, e ha senso anche per schemi che non sono affini. Nella sezione seguente diventa la definizione.

I tre anelli $A = \mathbb{R}$, $\mathbb{F}_7$ e $\mathbb{F}_2$ mostrano tre tipi di comportamento.

::: example ex:fpr-three-circles (La circonferenza sopra tre campi)
1. *Sopra $\mathbb{R}$.* Lo schema $C_{\mathbb{R}}$ ha i punti della circonferenza, con campo residuo $\mathbb{R}$. Ha anche punti chiusi con campo residuo $\mathbb{C}$. Uno di essi è $(x - 2, y^2 + 3)$, che corrisponde alla coppia di soluzioni $(2, \pm i\sqrt{3})$. E ha un punto generico.
2. *Sopra $\mathbb{F}_7$.* Lo schema $C_{\mathbb{F}_7}$ ha $8$ punti con campo residuo $\mathbb{F}_7$. Gli altri punti chiusi hanno campi residui più grandi.
3. *Sopra $\mathbb{F}_2$.* Modulo $2$ si ha
$$ x^2 + y^2 - 1 = (x + y + 1)^2 . $$ {#eq:fpr-circle-two}
Quindi $C_{\mathbb{F}_2}$ ha i punti della retta $x + y + 1 = 0$. La funzione $x + y + 1$ non è $0$, ma il suo quadrato è $0$. La curva è una retta ispessita in ogni punto, come nell'@ex:aff-embedded.
:::

## Un punto di una fibra e una soluzione modulo m

L'anello $\mathbb{Z}/4$ non è un campo. Quindi le $8$ soluzioni modulo $4$ non sono $8$ punti di uno schema su un campo. Sono $8$ morfismi $\operatorname{Spec}\mathbb{Z}/4 \to C$. Lo schema $\operatorname{Spec}\mathbb{Z}/4$ ha un solo punto, che va in un punto sopra $2$ con campo residuo $\mathbb{F}_2$. Esistono solo due punti di questo tipo: $(1, 0)$ e $(0, 1)$. Ciascuno di essi è l'immagine di $4$ morfismi. Per $(1, 0)$ si tratta delle soluzioni con $x$ dispari e $y$ pari, perché $x^2 = 1$ e $y^2 = 0$ in $\mathbb{Z}/4$ per tutti questi $x$ e $y$.

::: pitfall pit:fpr-solutions-points (Le soluzioni modulo m non sono punti sopra m)
Le fibre di $C \to \operatorname{Spec}\mathbb{Z}$ corrispondono ai numeri primi e a $(0)$. Per un primo $p$ le soluzioni modulo $p$ sono i punti della fibra sopra $p$ con campo residuo $\mathbb{F}_p$. Per $m = 4$ oppure $m = 6$ non esiste una fibra sopra $m$. Esiste solo l'insieme $C(\mathbb{Z}/m)$ dei punti a valori in un anello.
:::

Per $p$ dispari ogni soluzione modulo $p$ proviene da esattamente $p$ soluzioni modulo $p^2$. La tabella mostra questo caso per $p = 3$, con $12 = 3 \cdot 4$. Per $p = 2$ abbiamo trovato $8 = 4 \cdot 2$ invece di $2 \cdot 2$. La funzione nilpotente nell'@eq:fpr-circle-two è un segno di questa differenza. Il Capitolo 10 lo spiega con i morfismi lisci.

::: check chk:fpr-opening
1. Elenca le soluzioni di $x^2 + y^2 = 1$ modulo $5$ e modulo $3$. Come si ottengono le $4 \cdot 4$ soluzioni modulo $15$?
2. Quali soluzioni modulo $8$ vanno nel punto $(1, 0)$ della fibra sopra $2$?
3. Quante soluzioni ci sono modulo $17$ e modulo $19$?
4. Scrivi un morfismo $\operatorname{Spec}\mathbb{Z} \to C$ come coppia di interi. Quanti ce ne sono? Quanti sono i morfismi $\operatorname{Spec}\mathbb{Q} \to C$?
:::
