---
title: Quando le unità non bastano
source: content/S2-adding-and-subtracting/05-break-a-ten/02-not-enough-ones.md
source_hash: "75339426"
translator: agent
reviewed_by: ""
---

Ora trova $52 - 17$, come ha fatto Lan con i suoi bastoncini. Costruisci 52 con 5 barre e 2 cubetti piccoli, come nella @fig:break-ten-steps (a). Devi togliere 1 barra e 7 cubetti piccoli. La barra è facile. Ma ci sono solo 2 cubetti piccoli, e te ne servono 7.

::: figure fig:break-ten-steps {fig=s2-break-ten-steps width=1}
$52 - 17$ con i blocchi. (a) 52 come 5 barre e 2 cubetti piccoli. (b) Una barra ora è dieci cubetti piccoli (bianchi): 4 barre e 12 cubetti piccoli. (c) Togli 1 barra e 7 cubetti piccoli.
:::

Quindi scambia una barra con dieci cubetti piccoli. Nella @fig:break-ten-steps (b) i dieci cubetti nuovi sono bianchi. Ora ci sono 4 barre e 12 cubetti piccoli. È sempre 52, perché una barra vale dieci cubetti piccoli (@prop:break-a-hundred). Diciamo che abbiamo scomposto una decina.

Ora le unità bastano. Togli 7 cubetti piccoli e 1 barra, come nella @fig:break-ten-steps (c). Restano 3 barre e 5 cubetti piccoli. Quindi $52 - 17 = 35$.

Quando scomponi una decina del numero di sopra in dieci unità per poter sottrarre, fai un **prestito**. Questa parola è antica, e molti adulti la usano. Ma fai attenzione: dopo non si restituisce niente. Fare un prestito vuol dire scomporre una decina. La decina resta nel numero come dieci unità, quindi il numero non cambia.

::: proposition prop:brk-break-ten-to-subtract (Scomporre una decina per sottrarre)
Se il numero di sopra ha meno unità del numero che togli, scomponi una decina del numero di sopra in dieci unità. Il numero di sopra resta lo stesso. Ha una decina in meno e dieci unità in più, e ora le unità bastano.
:::

::: proof (Perché funziona)
Una decina è dieci unità, quindi lo scambio non cambia il numero di sopra (@prop:break-a-hundred). E dopo lo scambio le unità bastano sempre. Il numero di sopra ora ha almeno 10 unità. Il numero che togli ha al massimo 9 unità, perché una cifra non è mai più di 9.
:::

## Scrivere il cambio

Non devi disegnare i blocchi ogni volta. La @fig:break-written (a) mostra 52 dopo il cambio, in una tabella del valore posizionale: 4 decine e 12 unità. Nella @fig:break-written (b) scriviamo lo stesso cambio in colonna. Cancella il 5 delle decine e scrivici sopra 4. Cancella il 2 delle unità e scrivici sopra 12. Poi sottrai: unità $12 - 7 = 5$, decine $4 - 1 = 3$.

::: figure fig:break-written {fig=s2-break-written width=0.9}
52 dopo il cambio. (a) In una tabella del valore posizionale: 4 decine e 12 unità. (b) In colonna: il 5 è cancellato e diventa 4, il 2 è cancellato e diventa 12, e la risposta è 35.
:::

I numerini in alto mostrano il numero di sopra dopo il cambio. Guarda sempre prima le unità. Se le unità bastano, non serve nessun cambio. Se le unità non bastano, scomponi una decina.

::: example ex:brk-ninety-one (Novantuno meno quarantasei)
Quanto fa $91 - 46$? C'è 1 unità, e te ne servono 6. Quindi scomponi una decina: 91 è 8 decine e 11 unità. Unità: $11 - 6 = 5$. Decine: $8 - 4 = 4$. Quindi $91 - 46 = 45$. Controlla: $45 + 46 = 91$.
:::

::: example ex:brk-seventy (Uno zero al posto delle unità)
Quanto fa $70 - 28$? Ci sono 0 unità, e te ne servono 8. Scomponi una decina: 70 è 6 decine e 10 unità. Unità: $10 - 8 = 2$. Decine: $6 - 2 = 4$. Quindi $70 - 28 = 42$.
:::

::: pitfall pit:brk-smaller-from-larger (Non togliere la cifra più piccola da quella più grande)
Ben scrive $52 - 17 = 45$, come nella @fig:break-pitfall (a). Nella colonna delle unità vede 2 e 7. Non può togliere 7 da 2, quindi toglie 2 da 7 e scrive 5. Ma 52 ha 2 unità, e devi togliere 7 unità da quelle, non 2 unità da 7. Controlla la risposta di Ben con un'addizione, come nella @fig:break-pitfall (b): $45 + 17 = 62$, non 52. Quindi 45 è sbagliato. Togli sempre la cifra di sotto dalla cifra di sopra. Se la cifra di sopra è troppo piccola, scomponi una decina.
:::

::: figure fig:break-pitfall {fig=s2-break-pitfall width=0.8}
(a) La risposta sbagliata di Ben: nelle unità ha tolto 2 da 7. (b) Il controllo: $45 + 17 = 62$, e 62 non è 52.
:::

::: check chk:brk-not-enough
1. Trova $43 - 18$.
2. Trova $80 - 34$.
3. Devi scomporre una decina per $65 - 32$? Per $65 - 38$? Trova entrambi i risultati.
:::
