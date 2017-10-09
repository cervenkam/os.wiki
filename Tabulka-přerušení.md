## Tabulka přerušení

Stejně jako v MS-DOS budeme používat SW přerušení INT 0x21 jako víceúčelové přerušení známé též jako "DOS API", pro volání základní služeb našeho OS. Obsluha tohoto přerušení bude umístěna na statickém místě v paměti. Do registru EA se poté umístí číslo služby, která se má vykonat (klávesnice, výpis, práce s FS atd.).

`
<table>
<tr>
<td><h3>id</h3></td><h3>popis</h3><td>je</td>

</tr>
</table>
`