---
title: Incollare spazi, incollare gruppi
source: content/G5-algebraic-topology/03-van-kampen/01-svk-examples.md
source_hash: "5ed9f2eb"
translator: agent
reviewed_by: ""
---

Sia $X = S^1 \vee S^1$ la figura a otto, con il punto comune $x_0$ delle due circonferenze come punto base. Sia $a$ il laccio in $x_0$ che percorre una volta la circonferenza di sinistra, e $b$ il laccio che percorre una volta quella di destra, come nella @fig:svk-opening. La domanda di questa sezione è semplice da enunciare. Le classi $[a]$ e $[b]$ commutano in $\pi_1(X, x_0)$? Cioè, il laccio $a \cdot b$ è omotopo al laccio $b \cdot a$ con gli estremi fissi?

## Che cosa dà il Capitolo 2

Il Capitolo 2 dà una parte della risposta. Il gruppo fondamentale della circonferenza è $\mathbb{Z}$, generato dal laccio che la percorre una volta (@thm:fgrp-circle). Sia $r_a \colon X \to S^1$ l'applicazione che è l'identità sulla circonferenza di sinistra e manda la circonferenza di destra nel punto $x_0$. È continua per il lemma di incollaggio (@thm:tmap-pasting), poiché le due circonferenze sono chiuse in $X$ e le due applicazioni coincidono in $x_0$. L'omomorfismo indotto (@def:fgrp-induced) manda $[a]$ nel generatore $1$ di $\mathbb{Z}$ e $[b]$ in $0$. L'applicazione $r_b$ che contrae la circonferenza di sinistra fa l'opposto. Così la coppia $(r_a, r_b)$ dà un omomorfismo
$$ \pi_1(X, x_0) \to \mathbb{Z}^2, \quad [a] \mapsto (1, 0), \quad [b] \mapsto (0, 1). $$
È suriettivo. Quindi $[a] \neq 1$, $[b] \neq 1$ e $[a] \neq [b]$, e di più: le classi $[a]^m [b]^n$ per $(m, n) \in \mathbb{Z}^2$ sono tutte distinte.

Ma questo omomorfismo non può rispondere alla domanda. Il suo codominio è abeliano, quindi manda $[a][b]$ e $[b][a]$ nello stesso elemento $(1, 1)$. Ogni omomorfismo in un gruppo abeliano fa lo stesso. Per separare $[a][b]$ da $[b][a]$ serve un omomorfismo da $\pi_1(X, x_0)$ a un gruppo che non sia abeliano, e il Capitolo 2 non ne fornisce uno. Gli unici gruppi calcolati nel Capitolo 2 sono $\mathbb{Z}$, i prodotti $\mathbb{Z}^n$ e il gruppo banale, e tutti sono abeliani.

Il toro mostra che la domanda ha senso. Il bordo del quadrato del toro diventa una copia di $X$ in $T^2$, con $a$ e $b$ come immagini dei lati. In $T^2$ i due lacci commutano: $\pi_1(T^2) \cong \mathbb{Z}^2$ (@prop:fgrp-product), e il quadrato stesso dà un'omotopia da $a \cdot b$ a $b \cdot a$, nel riquadro (c) della @fig:svk-opening. Quindi la risposta dipende dallo spazio attorno ai lacci. In $X$ non c'è un quadrato su cui scorrere, e vedremo che $a \cdot b$ e $b \cdot a$ non sono omotopi in $X$. La dimostrazione richiede un modo di calcolare il gruppo di uno spazio a partire dai gruppi delle sue parti.

## Parole e relazioni

La risposta è un gruppo dato da generatori e relazioni, quindi richiamiamo il linguaggio di A3. Sia $S$ un insieme. Una parola in $S$ è una successione finita di lettere $s$ e $s^{-1}$ con $s \in S$, ed è ridotta quando nessuna lettera è adiacente alla sua inversa. Il [[free-group|gruppo libero]] $F(S)$ è l'insieme delle parole ridotte, con prodotto «composizione e riduzione» (@def:pres-free-group). Ogni parola ha esattamente una forma ridotta (@thm:pres-reduced-unique). Ogni applicazione $f$ da $S$ a un gruppo $G$ si estende a un unico omomorfismo $F(S) \to G$ (@thm:pres-universal).

Sia $R \subseteq F(S)$. Il gruppo con la [[group-presentation|presentazione]] $\langle S \mid R \rangle$ è $F(S) / \langle\langle R \rangle\rangle$, il quoziente per la chiusura normale di $R$, cioè il più piccolo sottogruppo normale che contiene $R$ (@def:pres-presentation). Un omomorfismo uscente da $\langle S \mid R \rangle$ è un'applicazione su $S$ la cui estensione a $F(S)$ annulla ogni elemento di $R$. Questo è il teorema di von Dyck (@thm:pres-dyck). Ogni gruppo ammette una presentazione, poiché ogni gruppo è un quoziente di un gruppo libero (@prop:pres-every-group).

Tre presentazioni ricorrono più volte in questo capitolo:
$$ \langle a \mid \varnothing \rangle \cong \mathbb{Z}, \qquad \langle a \mid a^n \rangle \cong \mathbb{Z}/n, \qquad \langle a, b \mid a b a^{-1} b^{-1} \rangle \cong \mathbb{Z}^2 . $$
L'ultima è la @prop:pres-z2. Il gruppo libero su due lettere è $F_2 = \langle a, b \mid \varnothing \rangle$, e qui le parole ridotte $a b$ e $b a$ sono distinte, quindi $F_2$ non è abeliano.

## La risposta e il programma

La Sezione 3.3 dimostra che $\pi_1(X, x_0)$ è il gruppo libero su $[a]$ e $[b]$ (@ex:svk-figure-eight). Quindi $[a][b] \neq [b][a]$, e la figura a otto non ha il tipo omotopico del toro né della circonferenza. Lo strumento è il teorema di Seifert e van Kampen. Sia uno spazio l'unione di due insiemi aperti $U$ e $V$, con $U$, $V$ e $U \cap V$ connessi per archi. Il teorema afferma che il gruppo di $U \cup V$ è costruito a partire dai gruppi di $U$ e $V$, con una regola che dipende solo dagli omomorfismi dal gruppo di $U \cap V$.

La Sezione 3.2 costruisce i gruppi di cui la regola ha bisogno: il prodotto libero e il prodotto libero amalgamato. La Sezione 3.3 dimostra il teorema. Le Sezioni da 3.4 a 3.6 lo applicano ai grafi, agli spazi con celle attaccate, alle superfici e a due nodi nello spazio. La Sezione 3.7 spiega la regola come pushout nel linguaggio di F6.

Il toro suggerisce già la risposta per i complessi di celle. Il toro è la figura a otto con un disco attaccato lungo il laccio $a b a^{-1} b^{-1}$. Il suo gruppo $\langle a, b \mid a b a^{-1} b^{-1} \rangle$ è il gruppo della figura a otto con una relazione aggiunta, la parola del disco. La Sezione 3.5 dimostra che questo succede per ogni disco.

::: check chk:svk-examples
1. Sia $r_a \colon X \to S^1$ l'applicazione di sopra. Trova l'immagine secondo $(r_a)_*$ della classe del laccio $a \cdot b \cdot a^{-1} \cdot a \cdot a$.
2. In $F_2 = F(\{ a, b \})$, trova le forme ridotte di $a b b^{-1} a^{-1} b$ e di $a^{-1} b a b^{-1} b a^{-1}$.
3. Perché ogni omomorfismo da un gruppo $G$ a un gruppo abeliano manda $g h g^{-1} h^{-1}$ nell'identità, per ogni $g, h \in G$?
:::
