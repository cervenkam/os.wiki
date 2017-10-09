## Architektura FailOS

Tento minimalistický operační systém se snaží držet monolitické architektury. Implementace souborového systému bude tedy provedena v jaderném paměťovém prostoru a bude mít kritický dopad na stabilitu celého OS. Programy jako Fshell a Flik by měli běžet v režimu uživatelském a pro svůj chod by měli využívat služeb skrz SW přerušení. 

Operační systém bude sdílet pouze jeden zásobník (jednoduchost) i když to není z pohledu jádra bezpečné. Úlohy budou zpracovávány dávkově bez možnosti multitaskingu.