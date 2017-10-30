##Grafické Funkce - Přerušení 0x22

AH - 0x00 = přepnutí do video modu
AH - 0x01 = výpis řetězce, bx - pozice osa x, ds:cx - adresa zpravy

# Přepnutí do video Režimu
 - číslo služby: AH = 00h
 - parametry:
 - návratové hodnoty:
 - poznámky:

# Výpis řetězce
 - číslo služby: AH = 01h
 - parametry: 
   - BX - počet pixelů nad textem + osa x
   - DS:CX - adresa řetězce
 - návratové hodnoty:
 - poznámky:

