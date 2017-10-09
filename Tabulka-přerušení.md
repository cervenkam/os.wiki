## Tabulka přerušení

Stejně jako v MS-DOS budeme používat SW přerušení INT 0x21 jako víceúčelové přerušení známé též jako "DOS API", pro volání základní služeb našeho OS. Obsluha tohoto přerušení bude umístěna na statickém místě v paměti. Do registru EA se poté umístí číslo služby, která se má vykonat (klávesnice, výpis, práce s FS atd.).

`
<table>
<tr>
<td><h3>id</h3></td><td><h3>popis</h3></td>
<td>01</td><td>Vstup znaku z klávesnice</td>
<td>02</td><td>Výpis znaku</td>
<td>03</td><td>Získání sys. času</td>
<td>04</td><td>Volný prostor na disku</td>
<td>05</td><td>Vytvoření složky</td>
<td>06</td><td>Smazání složky</td>
<td>07</td><td>Vytvořit soubor</td>
<td>08</td><td>Smazat soubor</td>
<td>08</td><td>Získání aktuální pozice v adresáři (pwd)</td>


</tr>
</table>
`