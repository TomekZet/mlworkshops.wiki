# https://github.com/TomekZet/mlworkshops/wiki
# Warsztaty z uczenia maszynowego C, cześć 1
#### Kod przedmiotu: 06-DWUCUI0
### WMI UAM 2020
### Tomasz Ziętkiewicz 
#### Samsung R&D Poland
#### Kontakt:
 * tomasz.zietkiewicz @ amu.edu.pl
 * Konsultacje: MS Teams (proszę o umówienie się mailowo)

#### Terminy:
   1. (03-04-2020) Część 1. Ciągła ewaluacja, konteneryzacja (Tomasz Ziętkiewicz)
   2. (24-04-2020) Część 2. Cloud computing (Jakub Pokrywka)
   3. (indywidualnie) Zajęcia podsumowujące, prezentacja przygotowanych projektów

#### Forma:
Ze względu na wprowadzenie na UAM i WMI kształcenia zdalnego warsztaty będą prowadzone w formie zdalnej, przy pomocy progamu MS Teams: [link do grupy](https://teams.microsoft.com/l/channel/19%3a35da189f7ded434d9761d92a5af9c1f0%40thread.skype/General?groupId=d1084c22-489d-4cbe-adef-dedda97fbbfa&tenantId=73689ee1-b42f-4e25-a5f6-66d1f29bc092)


Zasady zaliczenia
=================
- Części 1. i 2. zaliczane oddzielnie
- Należy uzyskać zaliczenie z obu części, żeby otrzymać zaliczenie przedmiotu
- warsztat 1.:
   * zadanie 1. 3 pkt
   * zadanie 2. 1 pkt
   * zadanie 3. 2 pkt
   * zadanie 4. 3 pkt
   * zadanie 5. 1 pkt 

   |Punkty|Ocena|
   |------|-----|
   |9 pkt |  5  |
   |8 pkt | 4,5 |
   |7 pkt |  4  |
   |6 pkt | 3,5 |
   |5 pkt |  3  |

- Ocena za przedmiot: średnia arytmetyczna ocen z obu części (przy czym obie części muszą być zaliczone na co najmniej 3)

 - [Tabelka z punktami i ocenami](https://docs.google.com/spreadsheets/d/1ZL8rTIZE_zlsO6l_PyxaTZYjGu0MR5kjMvaCZ6UkpbM/edit?usp=sharing)

 - Deadline: do zajęć podsumowujących


    
Cel warsztatów 1.
================
Celem pierwszego spotkania z serii warsztatów jest zapoznanie uczestników z narzędziami ciągłej integracji (Continous Integration, CI).
Jednym z potencjalnych zastosowań tych narzędzi jest automatyzacja trenowania i ewaluacji systemów uczenia maszynowego.

W ramach warsztatów uczestnicy przygotują:
1. Projekt w systemie ciągłej integracji Jenkins służący do obliczania metryk za pomocą skryptu z punktu 3. [[idz]](1.-Jenkins)
2. Skrypt budujący obraz Dockera, stanowiący środowisko do wywoływania skryptu z pkt. 3. [[idz]](2.-Docker)
3. Skrypt obliczający metryki mierzące jakość systemu rozpoznawania mowy [[idz]](3.-Metryki)
4. Projekt Jenkins generujący wykresy na podstawie skumulowanych metryk obliczonych w punkcie 3. [[idz]](4.-Wykresy)
5. Projekt Jenkins wysyłający email o sparametryzowanej treści [[idz]](5.-Parametry-i-powiadomienia)

