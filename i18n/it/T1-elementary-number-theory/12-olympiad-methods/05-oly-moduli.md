---
title: Scegliere un modulo
source: content/T1-elementary-number-theory/12-olympiad-methods/05-oly-moduli.md
source_hash: "c6720085"
translator: agent
reviewed_by: ""
---

Molte equazioni delle olimpiadi non hanno soluzioni perché i due membri non coincidono mai modulo un certo numero $m$. Il lavoro consiste nel trovare $m$. Un buon modulo fa sì che le potenze nell'equazione assumano solo pochi valori.

## Tabelle piccole

I quadrati modulo 3, 4, 8 e 16 sono
$$
\{0, 1\}, \quad \{0, 1\}, \quad \{0, 1, 4\}, \quad \{0, 1, 4, 9\} ,
$$
e le quarte potenze modulo 16 sono solo 0 e 1. Quindi una somma di due quadrati non è mai $3 \pmod 4$, una somma di tre quadrati non è mai $7 \pmod 8$ e una somma di al massimo quattordici quarte potenze non è mai $15 \pmod{16}$. Per i cubi i migliori moduli piccoli sono 7 e 9.

::: proposition prop:oly-cubes-mod-9 (Cubi modulo 7 e 9)
Per ogni intero $x$, il cubo $x^3$ è $0$, $1$ oppure $-1$ modulo 7, e anche modulo 9.
:::

::: proof
Sia $m = 7$ oppure $m = 9$. I due moduli hanno radici primitive, e in tutti e due i casi $\varphi(m) = 6$. Se $\gcd(x, m) = 1$, allora $(x^3)^2 = x^6 \equiv 1 \pmod m$ per il teorema di Eulero. In un gruppo ciclico gli unici elementi con quadrato uguale a 1 sono $1$ e $-1$, quindi $x^3 \equiv \pm 1$. Se $7 \mid x$, allora $x^3 \equiv 0 \pmod 7$. Se $3 \mid x$, allora $27 \mid x^3$, quindi $x^3 \equiv 0 \pmod 9$.
:::

La @fig:oly-cubes-mod-9 mostra le due applicazioni $x \mapsto x^3$.

::: figure fig:oly-cubes-mod-9 {fig=t1-oly-cubes-mod-9 width=0.85}
L'applicazione $x \mapsto x^3$ modulo 7 (nel primo riquadro) e modulo 9 (nel secondo). Ogni freccia va da un resto $x$ nella riga superiore a $x^3$ nella riga inferiore. Tutte le frecce arrivano su $0$, $1$ o $-1$.
:::

Il ragionamento usato nella dimostrazione è generale. Se gli elementi invertibili modulo $m$ formano un gruppo ciclico di ordine $\varphi(m)$, allora le potenze $k$-esime degli elementi invertibili formano un sottogruppo di indice $\gcd(k, \varphi(m))$. Conviene quindi che $k$ e $\varphi(m)$ abbiano un fattore comune grande. Se il gruppo non è ciclico, ciò che conta è l'esponente $\lambda_C(m)$ della @def:ord-carmichael: una potenza $k$-esima di un elemento invertibile ha ordine che divide $\lambda_C(m)/\gcd(k, \lambda_C(m))$. Per i quadrati, $\lambda_C(8) = 2$ fa sì che ogni quadrato dispari sia $1 \pmod 8$. Per le quarte potenze, $\lambda_C(16) = 4$ fa sì che ogni quarta potenza dispari sia $1 \pmod{16}$. Per le quinte potenze, il primo 11 ha $\varphi(11) = 10$ e le quinte potenze modulo 11 sono solo $0$ e $\pm 1$. In breve, per le potenze $k$-esime, prova un primo $p \equiv 1 \pmod k$ oppure una potenza di un primo con $\lambda_C(m)$ multiplo piccolo di $k$.

::: example ex:oly-three-cubes (Somme di tre cubi)
Per la @prop:oly-cubes-mod-9, una somma $x^3 + y^3 + z^3$ è una somma di tre numeri dell'insieme $\{0, 1, -1\}$ modulo 9, quindi appartiene a $\{0, \pm 1, \pm 2, \pm 3\}$. Quindi nessun intero $n \equiv \pm 4 \pmod 9$ è una somma di tre cubi. Nessuna congruenza esclude altri valori di $n$, e si congettura che ogni altro $n$ sia una somma di tre cubi. Gli ultimi due casi sotto 100 sono stati trovati al computer: Booker ha scoperto nel 2019 che
$$
33 = 8866128975287528^3 + (-8778405442862239)^3 + (-2736111468807040)^3
$$
[@booker2019], e Booker e Sutherland hanno trovato 42 nel 2021 [@booker2021].
:::

## Quando nessun modulo funziona

Una congruenza può solo mostrare che un'equazione non ha soluzioni. Se l'equazione ha soluzioni, nessun modulo la esclude e la congruenza deve essere combinata con una stima della grandezza o con una scomposizione. Trova tutti gli interi positivi $x$, $y$ tali che
$$
3^x - 2^y = 1 .
$$
Le soluzioni $(1, 1)$ e $(2, 3)$ mostrano che una congruenza non può concludere la dimostrazione. Se $y = 1$, allora $x = 1$. Se $y \geq 2$, allora $3^x \equiv 1 \pmod 4$, quindi $x$ è pari, $x = 2t$. Allora
$$
(3^t - 1)(3^t + 1) = 2^y ,
$$
quindi tutti e due i fattori sono potenze di 2 che differiscono di 2. Devono essere 2 e 4, quindi $t = 1$ e $(x, y) = (2, 3)$.

Qui la congruenza modulo 4 ha portato alla scomposizione, e la grandezza dei fattori ha completato la dimostrazione. Catalan affermò nel 1844 che 8 e 9 sono le uniche potenze consecutive [@catalan1844]. Mihăilescu lo dimostrò nel 2002, con una dimostrazione basata sui campi ciclotomici [@mihailescu2004].

::: check chk:oly-moduli
1. Dimostra che $x^3 + y^3 = 7z + 3$ non ha soluzioni in interi.
2. Dimostra che $x^2 + y^2 + z^2 = 8w + 7$ non ha soluzioni in interi.
3. Trova tutti gli interi $x \geq 1$ e $y \geq 0$ tali che $2^x - 3^y = 1$.
:::
