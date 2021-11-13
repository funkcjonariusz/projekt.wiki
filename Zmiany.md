## Październik 2021

- started first Drive Badger national branding project: [Funkcjonariusz](https://funkcjonariusz.com/) for Poland
- started restructuring [main Wiki](https://github.com/drivebadger/drivebadger/wiki) into 2 new ones: [field manuals](https://github.com/drivebadger/fieldmanual/wiki) (operational manuals and various other content outside products scope) and [project](https://github.com/drivebadger/project/wiki) (pages related to the overall project, not just the product - News, [Roadmap](Roadmap) etc.)


## Wrzesień 2021

- dodany mechanizm "filesystem injection" (umożliwiający wprowadzanie do eksfiltrowanych systemów plików zmian w locie), razem z [dokumentacją](https://github.com/drivebadger/drivebadger/wiki/Filesystem-injection-support) i [przykładami użycia](https://github.com/drivebadger/injectors-playground)
- dodane stare [sterowniki wyświetlaczy](https://github.com/drivebadger/mobilebadger/wiki/Events-display) dla Funkcjonariusza Mobilnego (Mobile Badgera) - tym razem w formie [osobnego repozytorium](https://github.com/drivebadger/ext-mobile-drivers), aby do głównego repozytorium nie pakować zależności na różnych, potencjalnie niekompatybilnych licencjach

## Sierpień 2021

- dodane wsparcie dla dysków MMC
- udostępniliśmy arkusz ze [szczegółowym porównaniem](https://tinyurl.com/pegasus-vs) możliwości Funkcjonariusza (Drive Badgera) z komercyjnymi narzędziami tego typu (Pegasus, DevilsTongue i innymi)
- raz dopasowany do dysku klucz szyfrujący jest zapisywany i automatycznie ładowany przy każdym kolejnym podejściu

## Lipiec 2021

- dodane wsparcie dla Windows 11
- dodane nowe narzędzie [Funkcjonariusz Mobilny](https://github.com/funkcjonariusz/mobilny/wiki) (Mobile Badger), działające na Raspberry Pi lub dowolnym komputerze z Debianem/Ubuntu - używa ono tej samej [konfiguracji](https://github.com/drivebadger/drivebadger/wiki/Configuration-repositories) i [hooków](https://github.com/drivebadger/drivebadger/wiki/Hook-repositories), obsługując:
  - urządzenia MTP: telefony, tablety itp.
  - urządzenia PTP: aparaty cyfrowe, niektóre telefony itp.
  - pen drive'y i dyski zewnętrzne USB (jeśli ich eksfiltracja w normalnym trybie [jest niemożliwa](https://github.com/drivebadger/drivebadger/wiki/Hardware-problems-(damaged-USB-ports)))

## Czerwiec 2021

- dodane wsparcie dla szyfrowania [VeraCrypt](https://github.com/drivebadger/drivebadger/wiki/Encryption-support-(VeraCrypt))

## Kwiecień 2021

- dodane wsparcie dla szyfrowania [LUKS](https://github.com/drivebadger/drivebadger/wiki/Encryption-support-(LUKS))
- ukończona dokumentacja (w zakresie, jaki planowaliśmy na początek)

## Marzec 2021

- dodane wsparcie dla eksfiltracji Mac OS (w tym nowego sytemu plików APFS i szyfrowania [FileVault](https://github.com/drivebadger/drivebadger/wiki/Encryption-support-(FileVault)))

## Wcześniejsze zmiany

- zobacz pełną historię zmian od kwietnia 2017 do [teraz](https://funkcjonariusz.com/historia.html)
