Program umožňuje export dat do souboru. V současné době podporuje pouze formát [CSV](https://tools.ietf.org/html/rfc4180).

Pro zobrazení dialogového okna umožňující export dat klikněte na *Menu v horní liště ➜ Export dat*. Poté v daném okně můžete navolit formát a soubor, do kterého chcete exportovat.

Po navolení potřebných informací se rozsvítí tlačítko *Exportovat*. Stav exportu můžete sledovat v oblasti nad tlačítky. Průběh je vyznačen ve vertikálním sloupci, u něj se také zobrazují informace o dokončení exportu nebo chybová hláška v případě nezdaru.


## Export do CSV

Jako formát vyberte v prvním řádku `csv`. Struktura vytvořeného souboru bude následující:

První řádek souboru obsahuje neměnná data `Datum,Čas,Délka,Typ`. Následující řádky obsahují 4 hodnoty oddělené čárkou:

1. Datum události v ISO formátu `YYYY-MM-DD`.
2. Čas ve formátu `HH:MM`, který udává, kdy daná událost začala.
3. Délka události ve formátu `HH:MM`.
4. Typ události: `1` - Práce, `2` - Dovolená, `3` - Nemoc

Každý řádek představuje jeden záznam. Záznamy jsou uspořádány podle prvních dvou sloupců vzestupně (tzn. na posledním řádku je nejnovější záznam).
