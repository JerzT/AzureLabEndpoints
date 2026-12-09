## Wymagania
1. Windows server 2019+
2. Zainstalowane ADDS
3. Serwer powinien być kontrolerem domeny
4. Jedna jednostka organizacyjna (OU)

## Instalacja

### Aktualizacja LAPS

1. W PowerShell uruchom:

    ` Update-LapsADSchema`

2. Potem zgódź się na wszystko

### Nadanie komputerom uprawnień do zapisu haseł
1. W PowerShell uruchom

    `Set-LapsADComputerSelfPermission -Identity "OU={nazwa OU},DC={domena cz1},DC={domena cz2}"`

2. Następnie warto zsynchronizować zmiany

    `repadmin /syncall /AdeP`

### Konfiguracja obiektu zasad grupy (GPO)

1. Uruchom gpmc.msc

2. Po lewej rozwijamy las, potem Domains i naszą domenę. Potem dla naszego OU klikamy prawym przycieksiem myszy tworzymy nowa GPO i wpisujemy nazwę.

3. Klikamy na nowe GOP i wybieramy edytuj

4. Po lewej stonie przechodzimy 
Konfiguracja komputera -> Zasady -> Szablony administracyjne -> System -> LAPS.

5. Klikamy dwukrotnie Konfiguruj katalog kopii zapasowych haseł. Wybieramy Włączone. W polu Katalog kopii zapasowych haseł wybieramy Active Directory i klikamy OK.
8. Klikamy dwa razy na Ustawienia hasła. Włączamy i ustawiamy wymagania co do haseł
9. Klikamy dwa razy na  Włącz szyfrowanie haseł. Włączamy je i kliamy OK.

W tym miejscu możemy też ustawic pewnie kilka inny opcji, ale to do uzgodnienia.

## Wynik

Teraz gdy dodamy do domeny nową maszynę, przypiszemy do OU i zaktalizujemy GPO, to będziemy mogli pobrać wygenerowane hasło

`Get-LapsADPassword -Identity "PC01" -AsPlainText`