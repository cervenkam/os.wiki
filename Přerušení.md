## Přerušení
￼

+-------------------+      +--------------+       +----------+
|                   | IRQ  |     PIC      |       |          |
|     keyboard      | +--> |              | <---+ |   CPU    |
|                   |      | IRQs + INTs  |       |          |
+-------------------+      +--------------+       +----------+
                           | 1    |  0x10 |
                           | 2    |  0x20 |
                           | 3    |  0x30 |
                           +--------------+

Stejně jako v MS-DOS budeme používat SW přerušení INT 0x21 jako víceúčelové přerušení známé též jako "DOS API", pro volání základní služeb našeho OS. Obsluha tohoto přerušení bude umístěna na statickém místě v paměti. Do registru AX se poté umístí číslo služby, která se má vykonat (klávesnice, výpis, práce s FS atd.) a do dalších registrů se umístí parametry služby např. řetězce, je potřeba dospecifikovat při implementaci služeb.
`<table>
<tr><td><h4>číslo sys. služby</h4></td><td><h4>popis</h4></td></tr>
<tr><<td>01</td><td>Vstup znaku z klávesnice</td></tr>
<tr><<td>02</td><td>Výpis znaku</td></tr>
<tr><<td>03</td><td>Získání sys. času</td></tr>
<tr><<td>04</td><td>Volný prostor na disku</td></tr>
<tr><<td>05</td><td>Vytvoření složky</td></tr>
<tr><<td>06</td><td>Smazání složky</td></tr>
<tr><<td>07</td><td>Vytvořit soubor</td></tr>
<tr><<td>08</td><td>Smazat soubor</td></tr>
<tr><<td>08</td><td>Získání aktuální pozice v adresáři (pwd)</td></tr>
</table>`