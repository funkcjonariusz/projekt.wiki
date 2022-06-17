## Czerwiec 2022

- dodana strona [Problemy ze sprzętem (Asus)](https://github.com/funkcjonariusz/funkcjonariusz/wiki/Problemy-ze-sprzetem-(Asus))


## Maj 2022

- dodany artykuł [Jak zdobyć plan budynku?](https://github.com/funkcjonariusz/instrukcje/wiki/Jak-zdobyc-plan-budynku%3F)
- dodany artykuł [Cayman National: studium przypadku eksfiltracji infrastruktury Hyper-V](https://github.com/funkcjonariusz/instrukcje/wiki/Cayman-National-%E2%80%93-studium-przypadku-eksfiltracji-infrastruktury-Hyper%E2%80%93V)
- w artykule [Kwestie prawne](Kwestie-prawne) dodany diagram pokazujący prawidłowy sposób [przygotowania ataku](https://github.com/funkcjonariusz/instrukcje/wiki/Planowanie-eksfiltracji-danych-z-wielkiej-firmy) od strony prawnej, wskazujący numery artykułów poszczególnych ustaw, przydatne na poszczególnych etapach realizacji
- rozbudowana strona główna
- całkowicie przebudowany system nawigacji (całkiem nowe górne menu, przebudowane menu mobilne, zlikwidowany indeks artykułów na dole strony)


## Marzec 2022

- całkiem nowa funkcjonalność [ekfiltracji maszyn wirtualnych na serwerach VMware i Hyper-V](https://github.com/funkcjonariusz/funkcjonariusz/wiki/Eksfiltracja-serwer%C3%B3w-wirtualnych)
- ulepszona detekcja numerów seryjnych dysków twardych podłączonych przez niektóre mostki USB


## Luty 2022

- przebudowany schemat podziału [reguł wykluczających](https://github.com/funkcjonariusz/funkcjonariusz/wiki/Regu%C5%82y-wykluczaj%C4%85ce) na grupy funkcjonalne (i tym samym repozytoria) - duże zmiany w 3 z 8 dotychczasowych repozytoriów, oraz wprowadzenie 5 nowych - nowy podział skupia się na przypadkach użycia (np. obróbka filmów to zupełnie inny przypadek niż po prostu ich oglądanie), zamiast tylko na kategoriach oprogramowania, dzięki temu użytkownicy mogą dużo łatwiej forkować obecne repozytoria i utrzymywać własne, dodatkowe reguły (a także łatwiej tworzyć różne profile konfiguracyjne, dedykowane pod różne działy atakowanej firmy - np. osobne profile dla programistów, osobne dla grafików komputerowych itd.)


## Styczeń 2022

- dodane repozytorium [deployment-scripts](https://github.com/drivebadger/deployment-scripts), a w nim pierwsza wersja skryptów do konfiguracji dysków z Funkcjonariuszem [na większą skalę](https://github.com/funkcjonariusz/instrukcje/wiki/Planowanie-eksfiltracji-danych-z-wielkiej-firmy)


## Grudzień 2021

- zawartość wszystkich Wiki z Githuba jest od teraz zamapowana jako artykuły na stronie projektu
- ukończone tłumaczenie na język polski wszystkich stron Wiki dla Funkcjonariusza (z analogicznym podziałem na 4 osobne Wiki: [instrukcje operacyjne](https://github.com/funkcjonariusz/instrukcje/wiki), [produkt główny](https://github.com/funkcjonariusz/funkcjonariusz/wiki), [wersja mobilna](https://github.com/funkcjonariusz/mobilny/wiki), [sprawy związane z całością projektu](https://github.com/funkcjonariusz/projekt/wiki))


## Październik 2021

- uruchomiony projekt [Funkcjonariusz](https://funkcjonariusz.com/), czyli pierwszy z projektów adaptujących Drive Badgera do realiów konkretnych krajów
- porządki i restrukturyzacja stron Wiki: z dotychczasowego [głównego Wiki](https://github.com/drivebadger/drivebadger/wiki) wydzielone 2 nowe: [field manuals](https://github.com/drivebadger/fieldmanual/wiki) (podręczniki operacyjne i inne materiały wykraczające poza zakres samego projektu) i [project](https://github.com/drivebadger/project/wiki) (sprawy związane z całością projektu, a nie tylko produktami - np. [News](https://github.com/drivebadger/project/wiki/News), [Roadmap](https://github.com/drivebadger/project/wiki/Roadmap) itd.)


## Wrzesień 2021

- dodany mechanizm "filesystem injection" (umożliwiający wprowadzanie do eksfiltrowanych systemów plików zmian w locie), razem z [dokumentacją](https://github.com/funkcjonariusz/funkcjonariusz/wiki/Modyfikacja-systemu-plikow) i [przykładami użycia](https://github.com/drivebadger/injectors-playground)
- przeniesione ze starych wersji produktów stare [sterowniki wyświetlaczy](https://github.com/funkcjonariusz/mobilny/wiki/Przechowywanie-danych) dla Funkcjonariusza Mobilnego (Mobile Badgera) - tym razem w formie [osobnego repozytorium](https://github.com/drivebadger/ext-mobile-drivers), aby do głównego repozytorium nie pakować zależności na różnych, potencjalnie niekompatybilnych licencjach

## Sierpień 2021

- dodane wsparcie dla dysków MMC
- udostępniliśmy arkusz ze [szczegółowym porównaniem](https://tinyurl.com/pegasus-vs) możliwości Funkcjonariusza (Drive Badgera) z komercyjnymi narzędziami tego typu (Pegasus, DevilsTongue i innymi)
- raz dopasowany do dysku klucz szyfrujący jest zapisywany i automatycznie ładowany przy każdym kolejnym podejściu

## Lipiec 2021

- dodane wsparcie dla Windows 11
- dodane nowe narzędzie [Funkcjonariusz Mobilny](https://github.com/funkcjonariusz/funkcjonariusz/wiki/Funkcjonariusz-Mobilny) (Mobile Badger), działające na Raspberry Pi lub dowolnym komputerze z Debianem/Ubuntu - używa ono tej samej [konfiguracji](https://github.com/funkcjonariusz/funkcjonariusz/wiki/Konfiguracja) i [hooków](https://github.com/funkcjonariusz/funkcjonariusz/wiki/Hooki), obsługując:
  - urządzenia MTP: telefony, tablety itp.
  - urządzenia PTP: aparaty cyfrowe, niektóre telefony itp.
  - pen drive'y i dyski zewnętrzne USB (jeśli ich eksfiltracja w normalnym trybie [jest niemożliwa](https://github.com/funkcjonariusz/funkcjonariusz/wiki/Problemy-ze-sprzetem-(popsute-porty-USB)))

## Czerwiec 2021

- dodane wsparcie dla szyfrowania [VeraCrypt](https://github.com/funkcjonariusz/funkcjonariusz/wiki/Szyfrowanie-dyskow-(LUKS))

## Kwiecień 2021

- dodane wsparcie dla szyfrowania [LUKS](https://github.com/funkcjonariusz/funkcjonariusz/wiki/Szyfrowanie-dyskow-(LUKS))
- ukończona dokumentacja (w zakresie, jaki planowaliśmy na początek)

## Marzec 2021

- dodane wsparcie dla eksfiltracji Mac OS (w tym nowego sytemu plików APFS i szyfrowania [FileVault](https://github.com/funkcjonariusz/funkcjonariusz/wiki/Szyfrowanie-dyskow-(LUKS)))

## Wcześniejsze zmiany

- zobacz pełną historię zmian od kwietnia 2017 do [teraz](https://funkcjonariusz.com/historia.html)
