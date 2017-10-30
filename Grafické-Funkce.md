##Grafické Funkce - Přerušení 0x22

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
 - poznámky: defaultné se volí font s číslem 0

# Přepnutí fontu
 - číslo služby: AH = 02h
 - parametry:
   - BX - číslo font (3 možnosti)
 - návratové hodnoty:
 - poznámky:
