# GTA 6 xVI

Paczka `xVI-port-VILauncher.zip` zawiera źródła portu. W VILauncherze wybierz **Dodaj kompilację** i wskaż ZIP. Nazwij kompilację **xVI**. Do uruchomienia wskaż własne pliki gry.

## Grafika i ekran pod F1

**F1** otwiera podstawowy ekran. Szczegółowe opcje otwiera **More Settings**. Po wybraniu gotowego profilu użyj **Save and Restart Now**. Profile ustawiają Series S z obrazem 1920×1080, limit renderowania 30 FPS, generowanie klatek 2× wybierane według karty i wyłączone śledzenie promieni. Przy 30 renderowanych FPS celem jest 60 FPS z generowaniem.

| Profil | Skalowanie | Tekstury |
| --- | --- | --- |
| Low | DLSS Performance z 540p | Do 2048 pikseli na bok |
| Medium | DLSS Balanced z 626p | Pełna rozdzielczość |
| High | DLSS Quality z 720p | Pełna rozdzielczość |

**Medium** to punkt wyjścia do porównania jakości i płynności na RTX 4080. **Display Mode** pozwala wybrać okno, pełny ekran bez ramek i pełny ekran z rozciąganiem. Tryb ekranu oraz **Terrain Textures** zachowują swoje wartości przy zmianie profilu. Możesz też ręcznie zmienić DLSS lub limit FPS. Po ręcznej zmianie ustawień profilu menu wyświetli **Custom**.

## Zmiany i weryfikacja

- xVI przekazuje do fizyki dane o nurcie i falach, które GPU zapisuje do wybranych tekstur. Test D3D12 potwierdza, że zapisana przez GPU wartość dla spokojnej wody trafia do pamięci gry. [Poprawka rzek i basenów](https://git.gtahub.st/github/trustno1-coder--VIctory-NVIDIA/pulls/4675)
- Poprawka czarnego podłoża obejmuje dwa shadery warstw terenu blisko gracza, widoczne w logach tej instalacji. Zachowuje znak nieskończoności przy zapisie koloru, dzięki czemu wynik może się nasycić tak jak na konsoli. Pozostałe shadery zachowują dotychczasowe przetwarzanie. Zmiana odświeża pamięć shaderów, więc podczas pierwszego przejazdu gra może mieć więcej przycięć. [Opis naprawy czarnej nawierzchni](https://github.com/SmXme/Victory-NVIDIA#black-sand-near-the-player-solved-2026-11-29-runs-o51-o91).
- **Terrain Textures → Compatibility** pozwala wcześniej tworzyć więcej tekstur zapisywanych przez shadery. To dodatkowa opcja na wypadek brakujących fragmentów podłoża. Może zwiększyć użycie VRAM. **Standard** używa domyślnego progu. [Opis testu tekstur terenu](https://github.com/SmXme/Victory-NVIDIA#what-is-improved-here).
- Na Ryzen 9 7950X3D standardowe uruchamianie xVI zaczyna z czterema wątkami translacji. Domyślny limit to 30 renderowanych FPS, a adaptacyjne wygładzanie klatek jest wyłączone. Poprzedni test tej opcji obniżał liczbę klatek w ciężkich scenach.
- xVI nadal pomija shader atlasu światła cząsteczek `2561af9577c47289`, który powodował poważny spadek FPS w sklepach. F1 → **Particle Light Atlas → ON** przywraca shader po ponownym uruchomieniu. Wyłączenie może zmienić wygląd dymu i kurzu. [Zgłoszenie VIctory-Neo](https://github.com/KyleS98/VIctory-Neo/issues/25).
- W logu sprzed aktualizacji przy czarnej nawierzchni gra renderowała około 22 FPS. W lżejszej scenie dochodziła do 30 FPS. Nie ma jeszcze pomiaru po tej zmianie ani potwierdzenia poprawki na tym torze.

xVI powstał na podstawie VIctory-Neo (`35de989`). Informacje o autorach i licencji są w `README.md` oraz `LICENSE`.
