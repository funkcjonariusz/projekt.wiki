## Październik 2021

- started first Drive Badger national branding project: [Funkcjonariusz](https://funkcjonariusz.com/) for Poland
- started restructuring [main Wiki](https://github.com/drivebadger/drivebadger/wiki) into 2 new ones: [field manuals](https://github.com/drivebadger/fieldmanual/wiki) (operational manuals and various other content outside products scope) and [project](https://github.com/drivebadger/project/wiki) (pages related to the overall project, not just the product - News, [Roadmap](Roadmap) etc.)


## Wrzesień 2021

- added support for filesystem injection (making changes to exfiltrated partitions), along with [documentation](https://github.com/drivebadger/drivebadger/wiki/Filesystem-injection-support) and [a few examples](https://github.com/drivebadger/injectors-playground)
- reimplemented old hardware drivers for Mobile Badger (now available in a [separate repository](https://github.com/drivebadger/ext-mobile-drivers) to avoid possible copyright problems with future drivers), see the [new Wiki page](https://github.com/drivebadger/mobilebadger/wiki/Events-display)


## Sierpień 2021

- added support for MMC drives
- added [detailed comparison](https://tinyurl.com/pegasus-vs) between Drive Badger and competitive tools for lawful interception
- finally implemented proper loading of drive encryption keys previously matched to current drive


## Lipiec 2021

- dodane wsparcie dla Windows 11
- dodane nowe narzędzie Funkcjonariusz Mobilny (Mobile Badger), działające na Raspberry Pi lub dowolnym komputerze z Debianem/Ubuntu - używa ono tej samej [konfiguracji](https://github.com/drivebadger/drivebadger/wiki/Configuration-repositories) i [hooków](https://github.com/drivebadger/drivebadger/wiki/Hook-repositories), obsługując:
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
