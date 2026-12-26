---
title: La condizione della catena discendente
source: content/A4-rings/11-noetherian-rings/08-noeth-artinian.md
source_hash: "a9a206ce"
translator: agent
reviewed_by: ""
---

## Anelli artiniani

Ora capovolgiamo la condizione della catena.

::: definition def:noeth-artinian (Anello artiniano)
Un anello $R$ è un **anello artiniano** se ogni catena discendente di ideali $I_1 \supseteq I_2 \supseteq I_3 \supseteq \cdots$ si ferma: esiste un $n$ tale che $I_m = I_n$ per ogni $m \geq n$. Un modulo è *artiniano* se ogni catena discendente di sottomoduli si ferma.
:::

::: lean def:noeth-artinian
:::

Gli interi sono noetheriani, ma non sono artiniani. La catena
$$ 2\mathbb{Z} \supsetneq 4\mathbb{Z} \supsetneq 8\mathbb{Z} \supsetneq 16\mathbb{Z} \supsetneq \cdots $$
non si ferma mai, come mostra la @fig:noeth-artinian. Ogni ideale in essa ha indice $2$ rispetto al precedente. Ogni primo $p$ dà una catena simile con $p^k \mathbb{Z}$.

::: figure fig:noeth-artinian {fig=a4-noeth-artinian width=0.85}
La catena discendente $2\mathbb{Z} \supsetneq 4\mathbb{Z} \supsetneq 8\mathbb{Z} \supsetneq 16\mathbb{Z}$ in $\mathbb{Z}$, con gli interi da $0$ a $32$ su ogni riga. La riga $k$ contrassegna i multipli di $2^k$, cioè metà dei numeri contrassegnati nella riga sopra. La catena prosegue con $32\mathbb{Z}$, $64\mathbb{Z}$ e così via, e non si ferma mai.
:::

Lo stesso ragionamento funziona in ogni dominio che non è un campo.

::: proposition prop:noeth-artinian-domain (Un dominio artiniano è un campo)
Sia $R$ un dominio artiniano. Allora $R$ è un campo.
:::

::: proof
Sia $a \in R$ non nullo. La catena $(a) \supseteq (a^2) \supseteq (a^3) \supseteq \cdots$ si ferma, quindi $(a^n) = (a^{n+1})$ per un certo $n$. Allora $a^n = r a^{n+1}$ per un certo $r \in R$, e $a^n (1 - ra) = 0$. Poiché $R$ è un dominio e $a^n \neq 0$, si ha $ra = 1$. Quindi $a$ è un elemento invertibile.
:::

::: lean prop:noeth-artinian-domain
:::

Un quoziente $R/I$ di un anello artiniano è artiniano, per la corrispondenza del @thm:rquo-correspondence, come nella @prop:noeth-quotient. Se $P$ è un ideale primo di un anello artiniano $R$, allora $R/P$ è un dominio artiniano, e quindi un campo. Quindi in un anello artiniano ogni ideale primo è massimale.

## Esempi

::: proposition prop:noeth-artinian-examples (Anelli finiti e di dimensione finita)
1. Ogni anello finito è artiniano e noetheriano.
2. Sia $F$ un campo e $R$ un anello che contiene $F$ come sottocampo e ha dimensione finita come spazio vettoriale su $F$. Allora $R$ è artiniano e noetheriano. In particolare $F[x]/(f)$ è artiniano e noetheriano per ogni $f \in F[x]$ non nullo.
:::

::: proof
1. In una catena stretta di ideali di un anello finito, il numero di elementi cambia a ogni passo. Quindi una catena stretta in qualsiasi direzione ha meno di $|R|$ passi.
2. Ogni ideale di $R$ è un sottospazio su $F$, poiché è chiuso per moltiplicazione per gli elementi di $F \subseteq R$. Un'inclusione stretta di sottospazi cambia la dimensione. Quindi una catena stretta in qualsiasi direzione ha al più $\dim_F R$ passi. L'anello $F[x]/(f)$ ha dimensione $\deg f$ su $F$.
:::

::: lean prop:noeth-artinian-examples
:::

Quindi $\mathbb{Z}/n$ per $n \geq 1$, i campi, $F[x]/(x^2)$ e $\mathbb{C}[x, y]/(x^2, y^3)$ sono artiniani. L'anello $F[x]$ non lo è, poiché $(x) \supsetneq (x^2) \supsetneq \cdots$ non si ferma mai.

In ogni esempio l'anello artiniano è anche noetheriano. Questo è un teorema: un anello artiniano, commutativo con $1$ come in questo capitolo, è noetheriano. A7 lo dimostra, insieme a una descrizione di questi anelli come prodotti finiti di anelli artiniani con un solo ideale primo ciascuno.

::: pitfall pit:noeth-pruefer (I moduli artiniani non sono necessariamente noetheriani)
Il teorema riguarda gli anelli, e non vale per i moduli. Sia $p$ un primo e sia $M$ il $\mathbb{Z}$-modulo $\mathbb{Z}[\tfrac1p]/\mathbb{Z}$. I suoi elementi sono le classi delle frazioni $a/p^k$. Sia $M_k$ il sottomodulo delle classi dei multipli di $1/p^k$, un gruppo ciclico di ordine $p^k$. Se un sottomodulo $N$ contiene la classe di $a/p^k$ con $p \nmid a$, scegliamo $u$ tale che $ua \equiv 1 \pmod{p^k}$. Allora $u \cdot a/p^k$ è $1/p^k$ più un intero, quindi $N \supseteq M_k$. Se gli esponenti $k$ degli elementi di $N$ non hanno una limitazione superiore, allora $N = M$. Altrimenti $N = M_k$ per il più grande $k$. Quindi i sottomoduli di $M$ sono $M$ e gli $M_k$:
$$ 0 = M_0 \subsetneq M_1 \subsetneq M_2 \subsetneq \cdots \subsetneq M . $$
Una catena discendente di questi deve fermarsi, mentre la catena ascendente degli $M_k$ non si ferma. Quindi $M$ è artiniano ma non noetheriano.
:::

::: check chk:noeth-artinian
1. Trova una catena stretta di ideali di $\mathbb{Z}/12$ più lunga possibile.
2. Quali tra $\mathbb{Q}$, $\mathbb{Z}[x]$, $\mathbb{Z}/8 \times \mathbb{Z}/9$ e $\mathbb{Q}[x]/(x^3)$ sono artiniani?
3. Trova gli ideali primi di $\mathbb{Q}[x]/(x^2(x - 1))$ e verifica che sono massimali.
:::
