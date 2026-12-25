---
title: Quale figura copre di più?
source: content/S3-multiplying-and-dividing/09-counting-squares/01-which-covers-more.md
source_hash: "8a9cef0f"
translator: agent
reviewed_by: ""
---

Kim costruisce due figure con tessere quadrate della stessa grandezza, come nella @fig:csq-cover. La figura (a) è lunga e la figura (b) fa angolo. Quale figura copre di più il tavolo? Per scoprirlo, conta le tessere. La figura (a) ha 9 tessere e la figura (b) ne ha 10. Quindi la figura (b) copre di più.

::: figure fig:csq-cover {fig=s3-csq-cover width=0.9}
Due figure fatte con tessere della stessa grandezza: (a) 9 tessere; (b) 10 tessere.
:::

Non sempre puoi sovrapporre una figura all'altra per confrontarle. Però puoi coprire ogni figura con quadratini della stessa grandezza e contarli.

::: proposition prop:csq-compare (Conta i quadratini della stessa grandezza)
Per confrontare due figure, copri ciascuna con quadratini della stessa grandezza, senza spazi vuoti e senza sovrapposizioni. La figura che ha bisogno di più quadratini copre di più.
:::

::: proof (Perché funziona)
Ogni quadratino copre la stessa quantità di tavolo. Una figura con più quadratini ha più di queste quantità uguali, quindi copre di più. Uno spazio vuoto lascerebbe fuori una parte della figura dal conteggio, e con una sovrapposizione conteresti una parte due volte.
:::

::: example ex:csq-floors (Due pavimenti)
Il pavimento della cucina ha 30 tessere quadrate e il pavimento del bagno ha 24 tessere della stessa grandezza. Il pavimento della cucina è più grande, perché ha 6 tessere in più.
:::

::: pitfall pit:csq-two-sizes (Quadratini di due grandezze diverse)
Ben copre un libro con quadratini grandi e un altro libro con quadratini piccoli. Conta 8 quadratini grandi e 20 quadratini piccoli e dice che il secondo libro è più grande. Quindi il confronto non vale. Un quadratino piccolo copre meno di uno grande. Usa quadratini della stessa grandezza per entrambi i libri.
:::

::: check chk:csq-cover
1. Una figura ha 12 quadratini e un'altra 15 quadratini della stessa grandezza. Quale figura copre di più?
2. Disegna due figure diverse di 5 quadratini sulla carta a quadretti. Una copre più dell'altra?
3. Perché i quadratini non devono lasciare spazi vuoti tra loro?
:::
