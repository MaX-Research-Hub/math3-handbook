---
title: La caratteristica
source: content/A4-rings/03-domains-fractions/03-idom-characteristic.md
source_hash: "1a6e8ebe"
translator: agent
reviewed_by: ""
---

A2 ha definito la [[characteristic|caratteristica]] di un campo come il minimo intero positivo $m$ tale che $m \cdot 1 = 0$, oppure $0$ se un tale $m$ non esiste (@def:fld-characteristic). Ha dimostrato che questo numero è $0$ o un numero primo (@prop:fld-char-prime). La stessa definizione funziona per ogni anello. Questa sezione la esamina attraverso l'omomorfismo da $\mathbb{Z}$ e mostra che i domini si comportano come i campi in questo contesto.

## L'omomorfismo da Z

Sia $R$ un anello. Per la @prop:rng-from-z esiste esattamente un omomorfismo di anelli $\chi : \mathbb{Z} \to R$, che manda $m$ in $m \cdot 1$. Il suo nucleo è un ideale di $\mathbb{Z}$, quindi è $n\mathbb{Z}$ per un unico intero $n \geq 0$, per il @thm:rng-ideals-of-z. Per $n > 0$, $n$ è il minimo intero positivo tale che $n \cdot 1 = 0$. Per $n = 0$, nessun multiplo positivo di $1$ è $0$. Quindi $n$ è la caratteristica di $R$, e scriviamo $n = \operatorname{char} R$:
$$ \ker(\chi : \mathbb{Z} \to R) = (\operatorname{char} R) . $$
Per il primo teorema di isomorfismo (@thm:rquo-first-isomorphism), l'immagine di $\chi$ è un sottoanello di $R$ isomorfo a $\mathbb{Z}/n$. Per $n = 0$ si tratta di una copia di $\mathbb{Z}$. Ogni sottoanello di $R$ contiene $1$, e quindi tutti i multipli $m \cdot 1$. Perciò l'immagine di $\chi$ è il più piccolo sottoanello di $R$.

Se $\operatorname{char} R = n$, allora $n \cdot a = 0$ per ogni $a$ in $R$, poiché $n \cdot a = (n \cdot 1)a = 0 \cdot a = 0$.

::: example ex:idom-characteristics (Caratteristiche)
1. $\operatorname{char} \mathbb{Z}/n = n$ per $n \geq 2$, e l'immagine di $\mathbb{Z}$ è l'intero anello.
2. $\operatorname{char} \mathbb{Z} = \operatorname{char} \mathbb{Q} = \operatorname{char} \mathbb{R} = \operatorname{char} \mathbb{C} = 0$, e $\operatorname{char} \mathbb{Z}[\sqrt d] = 0$.
3. $\operatorname{char} \mathbb{F}_p[x] = p$, benché $\mathbb{F}_p[x]$ sia infinito. L'immagine di $\mathbb{Z}$ è l'insieme dei polinomi costanti.
4. $\operatorname{char} \mathbb{F}_9 = 3$, poiché $3 \cdot 1 = 0$ in $\mathbb{F}_3$, e $\mathbb{F}_9 = \mathbb{F}_3[x]/(x^2 + 1)$ contiene $\mathbb{F}_3$.
5. L'anello nullo ha caratteristica $1$.
6. $\operatorname{char} M_n(\mathbb{Z}/6) = 6$, e $\operatorname{char}(\mathbb{Z} \times \mathbb{Z}/2) = 0$.
:::

La @fig:idom-characteristic mostra i multipli di $1$ in tre anelli. In $\mathbb{Z}/6$ tornano a $0$ dopo sei passi, in $\mathbb{F}_7$ dopo sette, e in $\mathbb{Q}$ non tornano mai.

::: figure fig:idom-characteristic {fig=a4-idom-characteristic width=0.9}
I multipli $m \cdot 1$ per $m = 0, 1, 2, \dots$, ogni freccia un passo $+1$. A sinistra: in $\mathbb{Z}/6$ si chiudono dopo sei passi. I due punti vuoti sono $2 \cdot 1$ e $3 \cdot 1$, con prodotto $6 \cdot 1 = 0$. Al centro: in $\mathbb{F}_7$ si chiudono dopo sette passi. A destra: in $\mathbb{Q}$ non si chiudono mai.
:::

## La caratteristica di un dominio

Il pannello sinistro della @fig:idom-characteristic mostra perché $6$ non può essere la caratteristica di un dominio. Gli elementi $2 \cdot 1$ e $3 \cdot 1$ sono non nulli, ma il loro prodotto è $6 \cdot 1 = 0$.

::: theorem thm:idom-characteristic (La caratteristica di un dominio)
La caratteristica di un dominio d'integrità è $0$ o un numero primo.
:::

::: proof
Sia $R$ un dominio con $n = \operatorname{char} R > 0$. Allora $n \neq 1$, poiché $1 \neq 0$ in $R$. Sia $n = ab$ con interi $1 \leq a, b \leq n$. Allora $(a \cdot 1)(b \cdot 1) = (ab) \cdot 1 = 0$, quindi $a \cdot 1 = 0$ oppure $b \cdot 1 = 0$. Per la scelta di $n$, ciò dà $a = n$ oppure $b = n$. Quindi $n$ non ha altri divisori oltre a $1$ e $n$, e $n$ è primo.
:::

::: lean thm:idom-characteristic
:::

Una seconda dimostrazione usa l'immagine di $\chi$. È un sottoanello del dominio $R$, quindi è un dominio, ed è isomorfo a $\mathbb{Z}/n$. Per il @thm:rquo-prime-maximal, $(n)$ è allora un ideale primo di $\mathbb{Z}$, quindi $n = 0$ oppure $n$ è primo. La dimostrazione per i campi in A2 è la prima delle due. Usa gli inversi solo per mostrare che un campo non ha divisori dello zero.

Il teorema non vale per anelli con divisori dello zero, come mostra $\mathbb{Z}/6$. Anche il suo inverso non vale: $\mathbb{Z}/5 \times \mathbb{Z}/5$ ha caratteristica prima $5$, ma $(1, 0)(0, 1) = (0, 0)$.

::: pitfall pit:idom-char-not-size (La caratteristica non conta gli elementi)
Un dominio di caratteristica $p$ può non essere finito, come mostra $\mathbb{F}_p[x]$. Un anello finito ha invece caratteristica positiva: l'applicazione $\chi$ dall'anello infinito $\mathbb{Z}$ a un anello finito non può essere iniettiva.
:::

## Il sottocampo primo

Sia $R$ un dominio di caratteristica $p > 0$. L'immagine di $\chi$ è una copia di $\mathbb{Z}/p = \mathbb{F}_p$ dentro $R$, ed è un campo. Quindi ogni dominio di caratteristica $p$ contiene il campo $\mathbb{F}_p$. Ogni elemento $a$ di $R$ soddisfa $p \cdot a = 0$, e $R$ è uno spazio vettoriale su $\mathbb{F}_p$, con il prodotto $(m \cdot 1)a$ come moltiplicazione per uno scalare. È così che A2 conta gli elementi di un campo finito (@prop:fld-finite-field-size).

::: corollary cor:idom-finite-domain-size (La cardinalità di un dominio finito)
Un dominio d'integrità finito $R$ è un campo di caratteristica $p$ per un certo primo $p$, e $\lvert R \rvert = p^k$ per un certo $k \geq 1$.
:::

::: proof
$R$ è un campo per il @thm:idom-finite-domain-field. La sua caratteristica è positiva per il @pit:idom-char-not-size, quindi è un primo $p$ per il @thm:idom-characteristic. Come spazio vettoriale su $\mathbb{F}_p$ di dimensione $k$, $R$ ha $p^k$ elementi.
:::

::: lean cor:idom-finite-domain-size
:::

Quindi non esiste un dominio con $6$ o $10$ elementi. Per un campo $F$, A2 chiama il più piccolo sottocampo di $F$ il [[prime-field|campo primo]] (@def:fld-prime-field). È $\mathbb{F}_p$ in caratteristica $p$, e $\mathbb{Q}$ in caratteristica $0$. Un dominio $R$ di caratteristica $0$ contiene una copia di $\mathbb{Z}$, ma non necessariamente contiene $\mathbb{Q}$: $\mathbb{Z}$ è un esempio. La @sec:idom-universal mostra che il campo delle frazioni di un tale $R$ contiene $\mathbb{Q}$.

::: check chk:idom-characteristic
1. Trova la caratteristica di $\mathbb{Z}/3 \times \mathbb{Z}/3$, di $\mathbb{Z}/2 \times \mathbb{Z}/3$ e di $\mathbb{Z}[i]/(3)$.
2. Sia $R$ un anello di caratteristica $10$. $R$ è un dominio? Quanto vale $25 \cdot a$ per $a$ in $R$?
3. Esiste un dominio con $15$ elementi? Con $49$ elementi?
:::
