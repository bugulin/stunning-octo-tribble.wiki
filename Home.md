Vítejte v dokumentaci k programu *stunning-octo-tribble*!

Takto vypadá hlavní okno aplikace:
[[images/application.png]]

V horní liště se nacházejí čtyři tlačítka:
- **(1)** slouží na přepínání viditelnosti levého panelu,
- pomocí **(2)** lze vybrat měsíc,
- **(3)** uloží data do databáze (pokud není co uložit, tlačítko znecitliví),
- tlačítkem **(4)** lze rozkliknout [*Menu*](#menu).

Pomocí levého panelu **(5)** se spravují "pracovníci". Tento panel lze skrýt tlačítkem (1). V hlavní části okna se nachází pracovní plocha **(6)**, kde lze po vybrání nějakého pracovníka upravovat jeho docházku. Přitom se v pracovní ploše zobrazuje horní pruh s jménem pracovníka a vybraným měsícem a levý pruh s čísly a jmény dnů. Pro lepší orientaci je měsíc rozdělen vodorovnými čarami na dny a svislými tečkovanými čarami na hodiny.

Níže se dočtete o používání aplikace *stunning-octo-tribble*. Po dokončení práce v aplikaci prosím nezapomeňte data **uložit**, zavřením okna byste jinak vše ztratili.


## Pracovníci

Pracovníci se zobrazují v seznamu v levém panelu. Seznam lze lexikograficky seřadit kliknutím na hlavičku sloupce s nápisem *Seznam pracovníků*. Kliknutím na položku v seznamu se daný pracovník vybere a na hlavní pracovní ploše se zobrazí jeho docházka. Vybraného pracovníka lze upravit či smazat v dolní liště levého panelu pod seznamem pracovníků. Tam se také dá vytvořit nový pracovník kliknutím na tlačítko `+`.

Zrušit výběr pracovníka lze kliknutím na daný záznam při držení klávesy *Control*.


## Události

Docházka pracovníků je tvořena jednotlivými událostmi. Každá událost probíhá v jednom dni měsíce a je nějakého ze 3 typů: *Práce*, *Dovolená*, nebo *Nemoc*.

Události lze upravovat v hlavní pracovní ploše (musí být vybrán nějaký pracovník). Při kliknutí do volného času se zobrazí okénko, kde můžete zadat údaje pro vytvoření nové události. Při kliknutí na již existující událost se otevře okénko pro upravení nebo smazání dané události. Pozice kliknutí se vždy zaokrouhlí na střed dané hodiny. Zadané údaje se uloží pouze při kliknutí na tlačítko *Uložit*. Pokud změny uložit nechcete, můžete okénko zavřít klávesou *Escape* nebo kliknutím mimo pracovní plochu.

Pokud tlačítko *Uložit* v okénku události znecitliví, pak nejsou zadané časy validní: Buď je nastaven začátek události později než její konec, událost se překrývá s jinou, nebo je událost příliš krátká (minimální doba je 10 minut).

Pro rychlejší změnu času můžete buď přímo napsat číslo do některého ze vstupů, nebo použít klávesy *Page Up* a *Page Down* pro posun po 6 hodinách, resp. 15 minutách.


## Menu

V menu v horní liště můžete uskutečnit doplňující akce, např. [*Export*](Export) nebo *Zahodit změny*. Po kliknutí na tlačítko *Zahodit změny* se načtou data z databáze a neuložené úpravy z aplikace se nadobro vymažou.
