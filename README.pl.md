<div align="center">

# UART STM32

**Włączaj i wyłączaj diody na płytce STM32, wysyłając pojedyncze litery przez port szeregowy.**

[🇬🇧 English](README.md) · 🇵🇱 Polski

[![CI](https://github.com/pi0trdotsys/UART-STM32/actions/workflows/ci.yml/badge.svg)](https://github.com/pi0trdotsys/UART-STM32/actions/workflows/ci.yml)
![STM32F411VE](https://img.shields.io/badge/STM32-F411VE-03234B?logo=stmicroelectronics&logoColor=white)
[![Licencja](https://img.shields.io/github/license/pi0trdotsys/UART-STM32)](LICENSE)

[Zgłoś problem](https://github.com/pi0trdotsys/UART-STM32/issues)

</div>

Mały program na mikrokontroler, który steruje pinami GPIO za pomocą poleceń przesyłanych przez UART. Wpisujesz literę w terminalu szeregowym na komputerze, a dioda na płytce zapala się, gaśnie albo miga. To samo podejście przydaje się wszędzie tam, gdzie trzeba zdalnie sterować wyjściami cyfrowymi, a kod jest na tyle krótki, że może być pierwszym przykładem przerwań UART na STM32.

## Funkcje

- **Jedna litera, jedna czynność:** każde polecenie to pojedynczy znak, więc wystarczy dowolny terminal szeregowy.
- **Trzy diody:** zielona, pomarańczowa i niebieska, a każdą można włączyć, wyłączyć albo ustawić na miganie.
- **Odbiór w przerwaniu:** mikrokontroler reaguje na znak w przerwaniu USART1, zamiast ciągle odpytywać port.
- **Kompletny projekt STM32CubeIDE:** piny i zegary są opisane w `UART/UART.ioc`, więc możesz je zmienić w STM32CubeMX.

## Jak zacząć

Potrzebujesz płytki z układem STM32F411VE, przejściówki USB-UART pracującej na 3,3 V i programu [STM32CubeIDE](https://www.st.com/en/development-tools/stm32cubeide.html). Piny diod są takie same jak na płytce STM32F411E-DISCO (Discovery).

### Kompilacja i wgranie

1. Pobierz kod:

   ```bash
   git clone https://github.com/pi0trdotsys/UART-STM32.git
   ```

2. Otwórz folder `UART/` jako projekt w STM32CubeIDE, skompiluj go i wgraj na płytkę.

### Podłączenie i test

1. Podłącz przejściówkę do USART1:

   | Pin STM32 | Przejściówka |
   |---|---|
   | PA9 (TX) | RX |
   | PA10 (RX) | TX |
   | GND | GND |

2. Otwórz terminal szeregowy z ustawieniami: 9600 bodów, 8 bitów danych, bez parzystości, 1 bit stopu.
3. Wyślij `b`. Zapali się niebieska dioda. Wyślij `n`, żeby ją zgasić.

## Polecenia

| Dioda | Pin | Włącz | Wyłącz | Migaj |
|---|---|---|---|---|
| Zielona | PD12 | `g` | `h` | `f` |
| Pomarańczowa | PD13 | `o` | `p` | `i` |
| Niebieska | PD15 | `b` | `n` | `v` |

- Miganie to 20 zmian stanu, po jednej co 500 ms, więc trwa 10 sekund.
- Litery muszą być małe. Każdy inny znak jest pomijany.
- Program niczego nie odsyła, więc terminal pozostaje pusty. Patrz na diody.

## Jak to działa

Główna pętla pilnuje, żeby USART1 był gotowy na kolejny znak. Gdy znak nadejdzie, przerwanie wywołuje funkcję `HAL_UART_RxCpltCallback()` z pliku `UART/Core/Src/main.c`, która rozpoznaje literę i uruchamia funkcję danej diody (`onBlue()`, `offBlue()`, `blinkBlue()` i tak dalej). Żeby dodać własne polecenie, dopisz tam kolejny `case`.

## Technologie

- STM32F411VE (Arm Cortex-M4)
- C z biblioteką STM32 HAL
- STM32CubeIDE i STM32CubeMX

## Dla deweloperów

| Ścieżka | Co zawiera |
|---|---|
| `UART/Core/Src/main.c` | polecenia, funkcje diod, ustawienia zegara i UART |
| `UART/UART.ioc` | konfiguracja STM32CubeMX: piny, zegary, przerwania |
| `UART/Drivers/` | biblioteki STM32 HAL i CMSIS |

Przy każdym pull requeście i każdej zmianie na `main` GitHub Actions kompiluje wszystkie pliki C za pomocą `arm-none-eabi-gcc`. Automatycznych testów działania programu nie ma.

## Status projektu

Stabilny, zmienia się rzadko. Znane ograniczenie: miganie działa wewnątrz przerwania UART, więc przez te 10 sekund program nie reaguje na nowe polecenia, a część wysłanych wtedy znaków może przepaść.

## Licencja

MIT, zobacz [LICENSE](LICENSE). Pliki STM32 HAL i CMSIS w `UART/Drivers/` pochodzą od STMicroelectronics i Arm i mają własne licencje (BSD-3-Clause i Apache-2.0).
