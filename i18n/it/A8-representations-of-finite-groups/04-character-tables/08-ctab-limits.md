---
title: Ciò che sa la tabella
source: content/A8-representations-of-finite-groups/04-character-tables/08-ctab-limits.md
source_hash: "c5cfa038"
translator: agent
reviewed_by: ""
---

## Ciò che dà la tabella

Ora possiamo elencare ciò che ci dice la tabella dei caratteri di $G$, con le dimensioni delle classi ricavate dalle colonne.

- L'ordine $|G| = \sum_\chi \chi(1)^2$, il numero di classi e la dimensione di ciascuna classe (@thm:ctab-column-orthogonality).
- Ogni sottogruppo normale, il suo ordine e quali sottogruppi normali contengono quali (@thm:ctab-normal-subgroups).
- La tabella di ogni quoziente $G/N$ per un sottogruppo normale (@prop:ctab-lift).
- Il centro (@prop:ctab-centre) e il sottogruppo derivato con il suo indice (@prop:ctab-derived).
- Le costanti di classe e il numero di coppie che commutano (@thm:ctab-class-constants, @prop:ctab-commuting-pairs).
- Se $G$ è abeliano, semplice o risolubile.

L'abelianizzazione $G/G'$ è determinata a meno di isomorfismo, non solo nel suo ordine. I caratteri lineari formano un gruppo rispetto al prodotto delle funzioni, e la tabella mostra quale riga è il prodotto di due righe. Questo gruppo è il gruppo degli omomorfismi $G/G' \to \mathbb{C}^\times$. Per un gruppo ciclico $C_m$ questo gruppo di omomorfismi è di nuovo ciclico di ordine $m$, e un gruppo abeliano finito è un prodotto di gruppi ciclici. Quindi il gruppo dei caratteri lineari è isomorfo a $G/G'$.

La risolubilità richiede un ragionamento. Chiamiamo catena a potenze di primi una catena $1 = N_0 \subset N_1 \subset \dots \subset N_m = G$ di sottogruppi normali di $G$ se ogni $|N_{t}/N_{t-1}|$ è una potenza di un primo. La tabella mostra se una tale catena esiste, poiché essa dà tutti i sottogruppi normali e i loro ordini. Affermiamo che $G$ è risolubile esattamente quando una tale catena esiste. Se esiste, ogni fattore è un gruppo di ordine potenza di un primo, e un tale gruppo è risolubile. Le estensioni di gruppi risolubili sono risolubili, quindi $G$ è risolubile.

Viceversa, sia $G$ risolubile. Scegliamo una catena di sottogruppi normali di $G$ che non può essere raffinata da un altro sottogruppo normale di $G$. Ciascun fattore $M = N_t/N_{t-1}$ è allora un sottogruppo normale minimale del gruppo risolubile $G/N_{t-1}$. Il suo sottogruppo derivato $M'$ è normale in $G/N_{t-1}$ e più piccolo di $M$, quindi $M' = 1$ e $M$ è abeliano. Per un primo $q$ che divide $|M|$, gli elementi di $M$ con $x^q = 1$ formano un sottogruppo normale diverso da $1$, per il teorema di Cauchy. Quindi è tutto $M$, e $|M|$ è una potenza di $q$.

Per $S_4$ la catena $1 \subset V_4 \subset A_4 \subset S_4$ ha i fattori di ordini $4$, $3$ e $2$. Per $A_5$ non esiste alcuna catena, poiché gli unici sottogruppi normali sono $1$ e $A_5$.

## Ciò che la tabella non dà

La tabella non determina il gruppo. Per la @prop:ctab-d4-q8, $D_4$ e $Q_8$ hanno la stessa tabella. Nella corrispondenza delle classi, la riflessione $s$ di ordine $2$ si trova nella stessa colonna di $j$ di ordine $4$. Quindi la tabella non dà gli ordini degli elementi. Non dà il numero di elementi di ordine $2$, e non dà i sottogruppi che non sono normali.

Ciò che manca è l'applicazione delle potenze, l'applicazione che manda la classe di $g$ nella classe di $g^l$. In $D_4$ il quadrato di ogni riflessione è $1$, e in $Q_8$ il quadrato di $j$ è $-1$. Le due applicazioni delle potenze sono diverse, quindi le tabelle insieme alle loro applicazioni delle potenze distinguono $D_4$ da $Q_8$. Le tabelle stampate di gruppi grandi, come l'Atlante dei gruppi finiti, registrano le applicazioni delle potenze insieme alla tabella. L'algoritmo della Sezione 4.7 le calcola al passo 1.

## Due gruppi di matrici

I gruppi $\mathrm{SL}_2(\mathbb{F}_3)$ e $\mathrm{GL}_2(\mathbb{F}_3)$ mostrano fino a dove arriva la tabella. Il gruppo $\mathrm{GL}_2(\mathbb{F}_3)$ ha ordine $48$ e $8$ classi. Il suo centro è $\{\pm I\}$, e $\mathrm{GL}_2(\mathbb{F}_3)/\{\pm I\} \cong S_4$ tramite l'azione sulle quattro rette di $\mathbb{F}_3^2$. Il programma della Sezione 4.7 dà i gradi $1, 1, 2, 2, 2, 3, 3, 4$. Cinque righe hanno $-I$ nel loro nucleo, e sono i sollevamenti delle cinque righe di $S_4$. Le altre tre, di gradi $2$, $2$ e $4$, sono fedeli, e $4 + 4 + 16 = 48 - 24$. Due delle righe fedeli assumono i valori $\pm i\sqrt{2}$ negli elementi di ordine $8$, quindi questa tabella ha elementi che non sono reali.

Il sottogruppo $\mathrm{SL}_2(\mathbb{F}_3)$ ha ordine $24$ e $7$ classi, e il suo quoziente per $\{\pm I\}$ è $A_4$. L'@exr:ctab-sl2f3 trova i suoi gradi $1, 1, 1, 2, 2, 2, 3$ da questi fatti. Ha lo stesso ordine di $S_4$, e un numero diverso di classi. Quindi basta la prima colonna a distinguere i due gruppi.

::: check chk:ctab-limits
1. Quanti caratteri lineari ha $\mathrm{GL}_2(\mathbb{F}_3)$, e qual è l'ordine del suo sottogruppo derivato?
2. Trova una catena a potenze di primi per $A_4$.
3. Il numero di elementi di ordine $4$ in un gruppo di ordine $8$ si legge dalla tabella?
:::
