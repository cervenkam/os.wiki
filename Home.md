## Tabulka přerušení

Stejně jako v MS-DOS budeme používat INT 0x21 jako víceúčelové přerušení známé též jako "DOS API", pro volání základní služeb našeho OS. Do registru EA se poté umístí číslo obslužné rutiny, která se má vykonat (klávesnice, výpis, práce s 