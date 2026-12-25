---
title: Le parti e l'intero
source: content/S9-ratio-and-rate/01-ratio/02-part-and-whole-ratios.md
source_hash: "918677b8"
translator: agent
reviewed_by: ""
---

Mai mescola vernice verde per un muro. Usa 2 lattine di vernice blu per ogni 3 lattine di vernice gialla. Il rapporto tra blu e giallo è $2 : 3$. Ma che frazione della vernice verde è blu? La @fig:rat-paint mostra la miscela in due modi.

::: figure fig:rat-paint {fig=s9-rat-paint width=1}
Vernice verde fatta con blu e giallo nel rapporto $2 : 3$. (a) Le barre: 2 caselle blu e 3 caselle gialle formano 5 caselle di vernice verde. (b) Le stesse 5 caselle in una striscia: 2 delle 5 parti uguali sono blu.
:::

Le due barre del pannello (a) formano in tutto 5 caselle uguali. Mettili in una sola striscia, come nel pannello (b), e la striscia è l'intera lattina di vernice verde. Due delle sue 5 parti uguali sono blu. Quindi la vernice blu è i $\tfrac{2}{5}$ della vernice verde, e la vernice gialla è i $\tfrac{3}{5}$.

## Due tipi di rapporto

Il rapporto $2 : 3$ confronta una parte della miscela con l'altra parte. Il rapporto $2 : 5$ confronta una parte con la miscela intera. Entrambi sono rapporti ed entrambi sono utili, ma dicono cose diverse.

::: definition def:rat-part-ratios (Rapporti tra parti e tra parte e intero) {lean="none: names for two uses of a ratio in a story, not statements"}
Un intero è formato da due o più parti. Un **rapporto tra parti** confronta una parte con un'altra parte. Un **rapporto tra parte e intero** confronta una parte con l'intero.
:::

Un rapporto tra parti non contiene l'intero. Un rapporto tra parte e intero ha sempre l'intero come secondo termine. Nella vernice, $2 : 3$ è un rapporto tra parti, mentre $2 : 5$ e $3 : 5$ sono rapporti tra parte e intero.

::: example ex:rat-class-ratios (Un gruppo di studenti)
Un gruppo di 28 studenti ha 12 ragazze e 16 ragazzi, come nella @fig:rat-class.

- Il rapporto tra ragazze e ragazzi è $12 : 16$. È un rapporto tra parti.
- Il rapporto tra ragazzi e ragazze è $16 : 12$. Anche questo è un rapporto tra parti, nell'ordine opposto.
- Il rapporto tra ragazze e gruppo intero è $12 : 28$. È un rapporto tra parte e intero.
- Il rapporto tra ragazzi e gruppo intero è $16 : 28$. Anche questo è un rapporto tra parte e intero.
:::

::: figure fig:rat-class {fig=s9-rat-class width=0.8}
Un gruppo di 28 studenti: 12 ragazze (gettoni scuri) e 16 ragazzi (cerchi). Puoi leggere dalla figura rapporti tra parti come $12 : 16$ e rapporti tra parte e intero come $12 : 28$.
:::

## Da un rapporto a una frazione

Un rapporto tra parte e intero è come una frazione. Le ragazze sono 12 su 28 studenti, quindi sono i $\tfrac{12}{28}$ del gruppo. In S5 hai imparato a scrivere $\tfrac{12}{28}$ come $\tfrac{3}{7}$: dividi numeratore e denominatore per 4. Quindi le ragazze sono i $\tfrac{3}{7}$ del gruppo.

Un rapporto tra parti non è una frazione dell'intero. Il rapporto tra ragazze e ragazzi è $12 : 16$, ma le ragazze non sono i $\tfrac{12}{16}$ del gruppo. Sono i $\tfrac{12}{16}$ del numero dei ragazzi, che è un confronto diverso. Per ottenere una frazione dell'intero da un rapporto tra parti, prima somma i termini per trovare l'intero.

::: proposition prop:rat-part-to-whole (Dalle parti alle frazioni dell'intero)
Due parti di un intero sono nel rapporto $a : b$. Allora la prima parte è $\tfrac{a}{a + b}$ dell'intero, e la seconda parte è $\tfrac{b}{a + b}$ dell'intero.
:::

::: proof
Disegniamo la prima parte come $a$ caselle uguali e la seconda come $b$ caselle della stessa grandezza. Le due parti insieme formano l'intero, quindi l'intero è $a + b$ caselle uguali. La prima parte è $a$ di queste $a + b$ caselle uguali, cioè la frazione $\tfrac{a}{a + b}$ dell'intero. Allo stesso modo, la seconda parte è $b$ delle $a + b$ caselle, cioè $\tfrac{b}{a + b}$ dell'intero.
:::

Le due frazioni sommate danno 1, perché $\tfrac{a}{a + b} + \tfrac{b}{a + b} = \tfrac{a + b}{a + b} = 1$. Le due parti insieme sono l'intero.

::: example ex:rat-fruit-drink (Una bibita alla frutta)
Una bibita ha succo d'arancia e succo di mango nel rapporto $3 : 5$. Quale frazione della bibita è succo di mango? Quanto succo di mango c'è in 2 litri di bibita?

Passo 1. Trova il numero di caselle nell'intero. Le parti sono 3 caselle e 5 caselle, quindi l'intero è $3 + 5 = 8$ caselle.

Passo 2. Scrivi la frazione. Il succo di mango è 5 delle 8 caselle, quindi è i $\tfrac{5}{8}$ della bibita.

Passo 3. Trova la frazione della quantità. 2 litri sono 2000 mL, e $\tfrac{1}{8}$ di 2000 mL è 250 mL. Quindi i $\tfrac{5}{8}$ di 2000 mL sono $5 \times 250 = 1250$ mL.

Passo 4. Rispondi e controlla. Ci sono 1250 mL di succo di mango, cioè 1.25 litri. Il succo d'arancia è $3 \times 250 = 750$ mL, e $1250 + 750 = 2000$ mL.
:::

## L'altro modo: dall'intero alle parti

Puoi tornare da un rapporto tra parte e intero a un rapporto tra parti. In una scatola di 20 penne, 15 penne sono blu e le altre sono rosse. Il rapporto tra penne blu e totale è $15 : 20$. Le penne rosse sono $20 - 15 = 5$, quindi il rapporto tra blu e rosse è $15 : 5$, che è lo stesso confronto di $3 : 1$. La seconda parte è l'intero meno la prima parte.

::: example ex:rat-from-whole (Semi che germogliano)
Leo pianta 40 semi e 30 germogliano. Scrivi il rapporto tra semi che germogliano e semi che non germogliano.

Passo 1. Trova l'altra parte. L'intero è 40 semi e una parte è 30, quindi $40 - 30 = 10$ semi non germogliano.

Passo 2. Scrivi il rapporto tra parti nell'ordine della domanda: $30 : 10$, che è lo stesso di $3 : 1$.

Passo 3. Rispondi a parole. Per ogni 3 semi che germogliano, 1 seme non germoglia.
:::

::: pitfall pit:rat-part-as-fraction (Un rapporto tra parti non è una frazione dell'intero)
La vernice ha blu e giallo nel rapporto $2 : 3$. Leo dice: «Quindi i $\tfrac{2}{3}$ della vernice sono blu.» È sbagliato. Il blu è 2 caselle su 5, non su 3, quindi è i $\tfrac{2}{5}$ della vernice. Mettiamo alla prova la frase di Leo: se il blu fosse i $\tfrac{2}{3}$ della vernice, il giallo sarebbe l'altro $\tfrac{1}{3}$, e ci sarebbe il doppio di blu che di giallo. Ma il rapporto $2 : 3$ dice che il blu è meno del giallo. Prima di scrivere una frazione, chiediti: qual è l'intero e quante caselle ha?
:::

::: check chk:rat-part-whole
1. Un sacchetto ha 5 dolcetti rossi e 7 dolcetti verdi. Scrivi il rapporto tra rossi e verdi, tra rossi e totale e tra verdi e totale.
2. Una miscela di frutta secca ha mandorle e arachidi nel rapporto $1 : 4$. Quale frazione della miscela è fatta di mandorle?
3. In una classe, i $\tfrac{3}{5}$ degli studenti vanno a scuola a piedi e gli altri prendono l'autobus. Scrivi il rapporto tra chi va a piedi e chi prende l'autobus.
:::
