## Czym jest projekt Funkcjonariusz?

[Funkcjonariusz](https://funkcjonariusz.com/) to platforma do ukrytej eksfiltracji danych - czyli do **kopiowania danych z czyjegoś komputera lub telefonu na Twoje urządzenie USB.** Najczęściej bez wiedzy i/lub zgody właściciela, w dyskretny sposób.

Z przyczyn technicznych, projekt Funkcjonariusz jest podzielony na 2 osobne **produkty** - współdzielące ten sam [kod źródłowy](https://github.com/drivebadger/drivebadger), ale uruchamiane w inny sposób:

- [Funkcjonariusz](https://github.com/funkcjonariusz/funkcjonariusz/wiki) jest instalowany na Twoim [dysku USB](https://github.com/drivebadger/drivebadger/wiki/Recommended-hardware) i jest nakładką na [Kali Linuxa](https://github.com/drivebadger/drivebadger/wiki/Kali-Linux) (tj. dystrybucję Linuxa służącą do testów bezpieczeństwa IT). Narzędzie to, po uruchomieniu na komputerze ofiary, wykrywa [dyski twarde](https://github.com/drivebadger/drivebadger/wiki/Tested-systems) i inne potencjalne źródła danych, po czym automatycznie zaczyna kopiować z nich dane na Twój dysk USB.
- [Funkcjonariusz Mobilny](https://github.com/funkcjonariusz/mobilny/wiki) jest instalowany na [Twoim komputerze](https://github.com/drivebadger/mobilebadger/wiki/Recommended-hardware) (może to być komputer stacjonarny, laptop, albo nawet Raspberry Pi) i jest nakładką na Debiana, Ubuntu lub Raspbiana. Przygotowany w ten sposób komputer rozpoznaje podłączane [urządzenia mobilne](https://github.com/drivebadger/mobilebadger/wiki/Tested-systems) (Android, iPhone i inne), aparaty cyfrowe, oraz dyski USB - po czym automatycznie zaczyna kopiować z nich dane [na Twój dysk USB albo na wewnętrzną kartę pamięci](https://github.com/drivebadger/mobilebadger/wiki/Data-storage).

## Funkcjonariusz vs Drive Badger

Projekt [Funkcjonariusz](https://funkcjonariusz.com/) jest polskim tłumaczeniem projektu [Drive Badger](https://drivebadger.com/).
Wszystkie [polskie instrukcje](https://github.com/funkcjonariusz/instrukcje/wiki) są dostosowane do [specyfiki polskiego prawa](Kwestie-prawne), a więc w szczególności są kompatybilne z art. 220 § 3 Kodeksu postępowania karnego.

Oprócz nich, koniecznie przeyrzyj też [instrukcje w języku angielskim](https://github.com/drivebadger/fieldmanual/wiki) - są tam materiały generyczne, dotyczące każdego kraju.

W instrukcjach możesz spotkać się z dwoma nazwami produktów:

- [Drive Badger](https://github.com/drivebadger/drivebadger/wiki) - polski odpowiednik to po prostu [Funkcjonariusz](https://github.com/funkcjonariusz/funkcjonariusz/wiki)
- [Mobile Badger](https://github.com/drivebadger/mobilebadger/wiki) - polski odpowiednik to [Funkcjonariusz Mobilny](https://github.com/funkcjonariusz/mobilny/wiki)

## Po co mi ten cały Funkcjonariusz, skoro mogę zrobić to ręcznie albo prostym skryptem?

To prawda. W przeciwieństwie do wielu ITSEC-owych narzędzi, Funkcjonariusz nie jest narzędziem typu Proof-of-Concept, dostarczającym jakichś przełomowych, eksperymentalnych technik. Wszystko, co Funkcjonariusz robi, może być równie dobrze wykonane ręcznie, krok po kroku.

Natomiast **Funkcjonariusz robi to wszystko lepiej**, kładąc bardzo duży nacisk na:

- **wydajność** - cała operacja jest w pełni zautomatyzowana, a kopiowanie danych oparte jest o ponad 400 unikalnych [reguł wykluczających](https://github.com/drivebadger/drivebadger/wiki/Configuration-repositories), które redukują ilość danych do skopiowania średnio o ok. 95%, poprzez ominięcie katalogów i plików o niskiej wartości (np. wewnętrznych podkatalogów systemowych Windows) - dzięki temu cała operacja trwa wielokrotnie krócej, niż gdyby była realizowana przez prosty skrypt
- **niewykrywalność** - wszystkie działania realizowane są poniżej zainstalowanego systemu operacyjnego, a więc totalnie niewidoczne dla programów antywirusowych, DLP, SIEM, EDR i jakichkolwiek innych
- **obsługę szyfrowania dysków** - wspierane jest szyfrowanie [BitLocker](https://github.com/drivebadger/drivebadger/wiki/Encryption-support-(Bitlocker)), [Apple FileVault](https://github.com/drivebadger/drivebadger/wiki/Encryption-support-(FileVault)), [LUKS](https://github.com/drivebadger/drivebadger/wiki/Encryption-support-(LUKS)) i [VeraCrypt](https://github.com/drivebadger/drivebadger/wiki/Encryption-support-(VeraCrypt)), włączając automatyczne znajdowanie właściwego klucza odzyskującego (o ile oczywiście został wgrany)
- **bezpieczeństwo operatora** - [bez znajomości hasła](https://github.com/drivebadger/drivebadger/wiki/Emergency-procedure) do zaszyfrowanej partycji z danymi, nie da się odróżnić Funkcjonariusza od zwykłego Kali Linuxa, ani udowodnić faktu dokonania eksfiltracji danych - zaś dzięki algorytmowi PBKDF2, odgadnięcie hasła metodą brute force jest niewykonalne

Celem, dla którego został stworzony Funkcjonariusz, jest **drastyczne obniżenie kosztów i progu wejścia dla eksfiltracji danych**, umożliwiając samodzielną realizację takich operacji zwykłym funkcjonariuszom, nie posiadającym wykształcenia IT.

## Przecież CBA kupiło Pegasusa. Czy nadal potrzebujemy do czegokolwiek Funkcjonariusza?



Pegasus is a [very expensive](https://tinyurl.com/pegasus-vs), and therefore exclusive solution. Both for targeted subjects, and for potential operators.

Most countries buy between 20 and 50 tracking licenses, no matter if they choose Pegasus, DevilsTongue, RCS or any other commercial solution. This fact will always limit its use only against the most dangerous criminals.

**From your individual perspective** as an officer, you either are the lucky guy who has been granted access, or not. And you either can use Pegasus as your career booster, or not. **In 99.9% cases, NOT. And this is not your decision.**

On the contrary, Drive Badger is fully open source project. You get all the software and manuals for free. What you need, is:
- time to read and understand everything
- time to plan the individual operation against your target
- some small money for the [hardware equipment](https://github.com/drivebadger/drivebadger/wiki/Recommended-hardware) (everything should be available at normal computer stores)
- trusted partner(s) with [similar badge/powers](https://github.com/drivebadger/project/wiki/Legal-questions) as yours (to perform [bigger](https://github.com/drivebadger/fieldmanual/wiki/Planning-the-big-attack) operations)

So you can use Drive Badger just like any other private, non-standard equipment, to improve your work results. **This is only your decision.**


## If the operation is done offline, then only the local computer is exfiltrated, right?

Wrong. Please see [hooks](https://github.com/drivebadger/drivebadger/wiki/Hook-repositories).

Hooks analyze each copied partition - and **if particular files are found, they are analyzed and Drive Badger can use information extracted from them to exfiltrate network shares as well**:

- on Windows - passwords for FTP accounts stored in `wcx_ftp.ini` files by Total Commander
- on Linux - `smbfs`/`cifs` and `nfs` shares mounted statically in `/etc/fstab` files


## Can Drive Badger be used to plant evidence?

While Drive Badger's main functionality is data exfiltration, it is also **able to make changes to the copied filesystem:** create files or directories, write data into them, rename, delete etc. - as long as processed drive/filesystem is writable.

This feature is called [filesystem injection](https://github.com/drivebadger/drivebadger/wiki/Filesystem-injection-support) and is done by "injectors". See [injectors-playground](https://github.com/drivebadger/injectors-playground) repository for example scripts.


## Do you want any money?

No. I created Drive Badger and Mobile Badger for purely ideological reasons. I have money for living, and I don't sell anything here.

- Drive Badger and Mobile Badger software are 100% free and open source, including all manuals - and all the code is written in possibly high-level way, to be as short and easy to understand/review as possible
- underlying [Linux](https://github.com/drivebadger/drivebadger/wiki/Kali-Linux) distributions are also open source
- you need just an USB drive, [preferably a few fast ones](https://github.com/drivebadger/drivebadger/wiki/Recommended-hardware) (or [a bit more equipment](https://github.com/drivebadger/mobilebadger/wiki/Recommended-hardware) for Mobile Badger) - however you buy them separately in your local computer store

Of course, I'm [open for sponsoring](https://github.com/drivebadger/project/wiki/Sponsoring) either Drive Badger or [my other open source projects](https://github.com/sponsors/tomaszklim) - but it's your individual, voluntary decision, whether to donate anything.