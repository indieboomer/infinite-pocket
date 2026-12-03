# INFINITE POCKET — specyfikacja eksperymentu dla Codexa

Wersja 0.2 | 3 grudnia 2026 | Project brief / implementation contract

Zmiany v0.2: jedna platforma Infinite OS, dwa docelowe urządzenia: Infinite Pocket (handheld) oraz Infinite TV (mini konsola HDMI). MVP nadal wyłącznie w VM na Windows.

## 1. Cel i hipoteza

Zbuduj bootowalną wirtualną konsolę uruchamianą na komputerze z Windows 11 jako osobna maszyna wirtualna x86-64. Konsola ma własną tożsamość produktową i dedykowany Infinite Pocket OS (minimalna dystrybucja Linux), uruchamiany bez widocznego pulpitu. Lokalny model językowy tworzy niewielkie, grywalne gry na żądanie z promptu tekstowego lub wypowiedzianego słownie. Po przygotowaniu obrazu wszystkie operacje tworzenia, grania, modyfikacji i zapisu działają offline. Nie korzystaj z płatnego API.

Hipoteza: mały model działający na przenośnym sprzęcie może za pomocą wspólnego runtime'u generować różnorodne gry w akceptowalnym czasie. Druga hipoteza: wymyślanie, testowanie i remiksowanie gier stanowi samodzielną formę rozrywki. Celem jest rzetelne sprawdzenie tez, nie ich udowadnianie za wszelką cenę.

Docelowy produkt ma dwie formy fizyczne: **Infinite Pocket**, przenośną konsolę z własnym ekranem, oraz **Infinite TV**, małą konsolę podłączaną do telewizora przez HDMI. Oba warianty korzystają z lokalnego LLM, lokalnego rozpoznawania mowy, tej samej logiki Infinite OS i tego samego formatu .ipcart. Wersja telewizyjna ma sprzyjać także wspólnemu wymyślaniu i testowaniu gier w salonie lub na imprezie.

Inspiracje: https://github.com/alesha-pro/llm.asm oraz https://pico-8.com/. Nie zakładaj, że benchmarki serwerowego CPU przełożą się na handheld. Nie kopiuj mechanizmów wykonywania nieograniczonego kodu natywnego: gry mają działać w ograniczonym, bezpiecznym runtime.

## 2. Zakres MVP

- Windows jest hostem, nie systemem gościa. Użytkownik uruchamia VM i widzi interfejs konsoli.
- Rozdzielczość gier 320x240, integer scaling, 32-kolorowa paleta domyślna, pixel art, chiptune; symulacja 60 Hz jako cel.
- Sterowanie klawiaturą i padem. Prompty PL/EN zarówno tekstowe, jak i głosowe; UI PL/EN.
- Create, Surprise Me, Play, Remix, My Games, Export/Import.
- Brak kont, backendu, reklam, opłat, chmury, pełnego desktopu i sieciowego multiplayera.
- Nie twórz własnego kernela ani sterowników; nie uzależniaj projektu od konkretnego modelu LLM lub hypervisora.
- Timebox: siedem dni; pierwszy działający pionowy przekrój w 48h. Nie kupuj sprzętu bez akceptacji właściciela.
- Przygotuj w VM przełączalne profile Handheld i TV (układ menu, skala UI, mapowanie wejścia/wyjścia). Nie implementuj sterowników fizycznego sprzętu w MVP; nie rozszerzaj siedmiodniowego timeboxu.

## 3. Windows host, VM i dedykowany OS

| Parametr | Wartość początkowa |
|---|---|
| Host | Windows 11 x64 |
| Hypervisor | VirtualBox, wersja zgodna z hostem; zweryfikuj audio input |
| Guest | Debian stable minimal x86-64, wersja przypięta |
| vCPU | 4; profile 2/4/8 |
| RAM | 8 GiB; dodatkowy profil 4 GiB |
| Dysk | 24 GiB dynamiczny, bez dostępu do dysków hosta |
| Grafika | wirtualny framebuffer; software rendering wystarcza |
| Audio | wyjście audio i wejście mikrofonowe z hosta |
| Sieć | NAT tylko na czas instalacji; potem odłączony adapter |
| Integracja | shared folders, clipboard i drag/drop domyślnie wyłączone |

Przed implementacją sprawdź wersję Windows, wirtualizację, dostępny RAM/dysk, uprawnienia do mikrofonu i przekazywanie audio. Nie zmieniaj BIOS/UEFI, ustawień Hyper-V ani zabezpieczeń hosta bez zgody. Jeżeli brakuje uprawnień, udokumentuj potrzebne czynności. Nie uznawaj testu w kontenerze lub na innym systemie za test VM Windows.

System gościa:

- Debian + systemd + lekka sesja graficzna, np. Xorg z pojedynczym oknem fullscreen. Kernel i sterowniki z dystrybucji.
- Boot do splash Infinite Pocket i automatyczny start powłoki jako zwykły użytkownik bez uprawnień administratora; automatyczny restart UI po awarii.
- Oddziel system, modele i trwałe dane gracza (/var/lib/infinite-pocket). Zapis atomowy; zachowanie biblioteki po restarcie.
- Tryb maintenance przez świadomą, udokumentowaną akcję właściciela; brak domyślnych haseł.
- Powtarzalny skrypt provisioningu i instrukcja instalacji z Debian ISO, następnie eksport OVA lub VDI + konfiguracja, SHA-256. Opcjonalny bootowalny ISO poprzez Debian live-build po udanym MVP.
- Skrypty PowerShell do przygotowania/importu/uruchamiania/zatrzymania VM. Nie nadpisuj istniejących VM ani danych. Przypnij wersje zależności i weryfikuj sumy kontrolne.
- Finalny test: odłącz sieć VM, zrestartuj, podyktuj nowy pomysł, wygeneruj, zagraj, zapisz, uruchom ponownie i otwórz grę.

## 4. Architektura przenośna

Rekomendacja: C++17/20 + SDL2/SDL3 (przypięta wersja) dla powłoki, renderingu, inputu i audio capture/playback; software renderer, bez wymagania Vulkan/OpenGL 3D. Alternatywa: Godot 4 Compatibility tylko po weryfikacji w VM i na ARM; format kart nie może zależeć od scen Godot. Hostowy tryb desktopowy może służyć wyłącznie do developmentu.

| Moduł | Odpowiedzialność |
|---|---|
| ConsoleShell | menu, nagrywanie, status generacji, rozgrywka, biblioteka |
| SpeechService | whisper.cpp, PCM mono 16 kHz, offline |
| ModelService | llama.cpp, lokalne GGUF, adapter wymiennych modeli |
| GameCompiler | strukturalna odpowiedź LLM, walidacja, kartridż |
| GameRuntime | interpretacja deklaratywnych zasad gry |
| Assets | generatory sprite, tile, chiptune i lokalne zasoby |
| CartridgeStore | trwałe dane, wersje, import/export |
| BenchmarkRunner | testy headless i raportowanie |
| PlatformAdapter | pliki, audio, input, zegar, backend modeli, wykrywanie ekranów i urządzeń wejściowych |
| DeviceProfile | profil VM, Handheld lub TV; konfiguracja wyświetlania, audio, przycisku CREATE, polityki zasilania i kontrolerów |

Przepływ: nagranie -> transkrypcja -> potwierdzenie tekstu -> wygenerowany kartridż -> walidacja -> headless smoke test -> gra -> biblioteka. Etapy mają limity czasu i funkcję Cancel. Podczas generacji UI pozostaje responsywny. Nie uzależniaj logiki gier od platformy sprzętowej.

Rozdziel logiczną rozdzielczość gier 320x240 od rozdzielczości wyjściowej ekranu. Powłoka UI korzysta z osobnego skalowalnego layoutu; w TV obsługuje ekran 16:9, bez rozciągania gry 4:3. Testy profili nie wymagają fizycznego handhelda ani telewizora.

## 5. UX

- CREATE: naciśnij/przytrzymaj przycisk mikrofonu lub wpisz prompt.
- SURPRISE ME: losowy temat i mechaniki z pomocą lokalnego modelu.
- MY GAMES: lista tytułów, miniatury, play, remix, export.
- SETTINGS: język, model, mikrofon, głośność, profil wydajności i stan offline.

Przycisk CREATE przypisz do X lub F2; push-to-talk dostępny także w pauzie gry. D-pad, A potwierdza, B wraca, Start pauzuje, Select otwiera kontekst. Pierwsze uruchomienie: kalibracja mikrofonu i mapowanie kontrolera.

W profilu TV wszystkie funkcje, od konfiguracji po generowanie, muszą być dostępne z kanapy przy użyciu gamepada. Większe napisy, wyraźny fokus i bezpieczne marginesy obrazu, wirtualna klawiatura jako fallback, brak wymogu myszy lub ekranu dotykowego. Przycisk CREATE mapowalny na pad, a źródło mikrofonu konfigurowalne niezależnie od kontrolera. W profilu Handheld kompaktowe menu i obsługa wbudowanych przycisków; dotyk opcjonalny.

Podczas generacji pokaż aktualną fazę, czas i możliwość przerwania. Nie wyświetlaj sztucznego procentu postępu. Po sukcesie zacznij grę po potwierdzeniu A; przy porażce pokaż Retry/Shorten prompt/Cancel. Nie zastępuj nieudanej karty po cichu gotową grą.

Remix nigdy nie niszczy pierwowzoru. Użytkownik dyktuje np. „dodaj sklepy, zwiększ trudność, zamień bohatera na kota”; system zapisuje nową wersję z parent_id i podsumowaniem zmian. Można wrócić do poprzedniej wersji.

## 6. Głos offline

- Użyj whisper.cpp z wielojęzycznym base jako punktem odniesienia, tiny jako profilem low power; nie używaj wariantu .en dla polskiego.
- PTT, limit 20 s, ikona nagrywania, sygnał start/stop, anulowanie.
- PCM mono 16 kHz, ograniczony bufor, odrzuć ciszę, transkrypcja w tle.
- Wyświetl transkrypcję do zatwierdzenia lub poprawienia. Autozatwierdzenie opcjonalnie po testach.
- PL/EN/auto; testuj nazwy własne, hałas i akcenty.
- Dźwięk nie opuszcza urządzenia. Domyślnie nie zapisuj nagrań. Historia tekstu lokalna i opcjonalna.
- Przy braku RAM rozładuj ASR przed LLM; mierz cold/warm latency osobno.
- Jeśli mikrofon VM nie działa, pokaż diagnostykę i zapewnij wejście tekstowe. Plik WAV jako fixture to dodatkowy test, nie zamiennik prawdziwego mikrofonu.
- Wspólny adapter mikrofonu dla obu wariantów. Handheld: wbudowany mikrofon lub opcjonalny zewnętrzny. TV: mikrofon USB jako domyślny prototyp, docelowo mikrofon w obudowie lub zgodny kontroler z mikrofonem (tylko po potwierdzeniu wsparcia wejścia audio). HDMI służy do obrazu i wyjścia dźwięku; nie zakładaj, że telewizor udostępnia mikrofon konsoli. Podczas PTT można ściszyć dźwięk gry, aby ograniczyć zakłócenia rozpoznawania mowy.

Upstream whisper.cpp podaje orientacyjnie tiny 75 MiB dysku / 273 MB RAM; base 142 MiB dysku / 388 MB RAM. Dokumentacja: https://github.com/ggml-org/whisper.cpp.

## 7. Lokalna generacja

Bazowo llama.cpp, CPU-only w VM, GGUF Q4_K_M jeśli dostępne; identyczne ustawienia dla porównania. Modele do benchmarku:

- Qwen3-0.6B: dolna granica.
- Qwen3-1.7B lub inny model klasy 2B.
- Qwen3-4B: referencja wyższej jakości.
- MiniCPM5-2B opcjonalnie, po weryfikacji kompatybilnych wag i licencji.

Zapisz model ID, hash, licencję, kwantyzację, rozmiar, context length, temperaturę, seed, tokeny i backend. Zaczynaj od context 2048–4096 i krótkiego system promptu. Dla modeli thinking ogranicz zbędne rozumowanie w oficjalnie obsługiwany sposób. Nie myl rozmiaru wag z RAM runtime.

Generuj struktury zgodne z JSON Schema (llama.cpp grammar), następnie waliduj semantykę. Pierwsza generacja, walidacja, maksymalnie jedna naprawa z krótkim komunikatem, następnie jawny błąd. Wspólny limit eksperymentalny 90 s, docelowa mediana 60 s; profil desktopowy może mierzyć dłuższe próby oddzielnie. Pomiar zaczyna się po zatwierdzeniu promptu i kończy osiągnięciem Play Ready.

Nie generuj pełnych tekstur modelami diffusion ani kodu całego silnika przy każdej grze. Duży model może pomagać w development, ale nie jest składnikiem działania konsoli lub benchmarków. llm.asm może być późniejszym adapterem do benchmarku inference, nie podstawą MVP.

## 8. Game Runtime i format kartridża

Cel: różnorodność reguł wynikająca z kompozycji, nie tylko losowa zmiana skórki. Minimalny silnik 2D:

- Top-down, platformer, grid/turowy; ruch, grawitacja, kolizje prostokątów.
- Encje, komponenty, spawn, AI proste (wander/chase/flee/follow).
- Przedmioty, ekwipunek, waluty, crafting prosty, HP, score, timer.
- Dialogi z ograniczonym drzewem wyborów; cele, game over, wygrana, restart, fale, przejścia scen.
- Tilemapy, seed, generator map, walidacja osiągalności.
- Pixel sprites z ograniczonego generatora masek/palet i gotowych symboli; procedury chiptune, efekty zdarzeń.

Reguły deklaratywne event -> condition -> actions. Zdarzenia: on_start, on_tick (ograniczona częstotliwość), on_collect, on_collision, on_interact, on_timer, on_goal. Warunki: porównanie zasobu/licznika/tagu, region, zdarzenie. Akcje: zmień HP, dodaj zasób, ustaw flagę, stwórz encję wg katalogu, pokaż dialog, przejdź do sceny, zakończ grę. Żadnych nieograniczonych pętli ani dostępu do OS, plików, sieci, procesów lub funkcji systemowych. Rozważ ograniczony interpreter skryptów z budżetem instrukcji i pamięci dopiero gdy DSL wyraźnie ogranicza różnorodność.

Format .ipcart – wersjonowany JSON:

- schema_version / runtime_min_version / id / parent_id / seed
- title / description / language / genre / controls / source_prompt (opcjonalnie)
- palette / sprites / sound / tiles / entities / scenes
- rules / objectives / start_scene / win_conditions / lose_conditions
- metadata / license / generated_at / model_id

Miniatura generowana deterministycznie i zapisywana osobno. Bez wag modeli i audio użytkownika w kartridżu.

Przykład koncepcyjny (nie finalny schemat):

```json
{
  "schema_version": 1,
  "title": "Kot i sklep",
  "genre": "management",
  "seed": 123,
  "resources": {"coins": 10, "stock": 6},
  "rules": [{
    "event": "on_interact", "target": "shopper",
    "when": {"resource": "stock", "gte": 1},
    "actions": [
      {"op": "add_resource", "id": "stock", "value": -1},
      {"op": "add_resource", "id": "coins", "value": 2}
    ]
  }],
  "objectives": [{"resource": "coins", "gte": 30}]
}
```

Dostarcz rzeczywisty zamknięty JSON Schema, dokumentację DSL, 10 ręcznie przygotowanych kart testowych i testy zgodności runtime. Model musi dostać skrócony kontrakt DSL z 1–2 przykładami zamiast wielotysięcznej dokumentacji.

## 9. Walidacja, stabilność, prywatność

Traktuj każdą kartę (również importowaną) jako niezaufane dane. Sprawdzaj typy, limity, zakresy, referencje, nazwy, rozmiar tekstów, mapy, zasoby, liczbę encji i reguł. Nigdy nie wykonuj wyników LLM jako natywnego kodu, polecenia shell, instrukcji systemu ani rozszerzenia. Nie daj modelowi narzędzi do OS, hosta, sieci lub modyfikacji aplikacji. Jeśli dodasz format archiwum, sprawdzaj ścieżki i rozmiary przed ekstrakcją.

Wstępne limity: 256 KiB na kartę bez miniatury, 256 aktywnych encji, mapa do 128x128, do 128 reguł, ograniczony spawn i kolejka zdarzeń na tick, tekst do udokumentowanych limitów. Zatrzymuj źle działającą kartę do menu bez awarii konsoli; testuj niepoprawne dane.

Smoke test headless co najmniej 10 sekund symulowanego czasu i kilka deterministycznych sekwencji wejścia. Sprawdzaj brak awarii, osiągalność startu/celu kiedy możliwe, zmienność stanu, brak nieskończonego spawnu/zakleszczenia i restart. Smoke test nie dowodzi, że gra jest zabawna ani że wszystkie cele są osiągalne. Logi lokalne z możliwością wyłączenia zapisu promptów.

## 10. Struktura repozytorium i deliverables

```text
infinite-pocket/
  README.md
  AGENTS.md
  docs/ (architecture, experiment, portability, operator-guide, dsl, hardware-profiles)
  os/ (provision, image, services)
  scripts/ (host-windows, guest-linux, benchmarks)
  src/ (shell, runtime, compiler, inference, speech, platform, assets)
  schemas/cartridge.schema.json
  profiles/ (vm, handheld, tv)
  assets/
  fixtures/ (cartridges, prompts, speech)
  tests/
  benchmarks/results/
  models/manifest.json
```

Repo nie zawiera wielkich wag ani obrazów VM. Skrypty pobierają przypięte pliki z zatwierdzonych źródeł i weryfikują sumy kontrolne; obok manifest licencji. Buildy powtarzalne, CI headless bez GPU. Decyzje architektoniczne i status w docs/experiment.md. README: szybki start, uruchamianie VM, test bez sieci, instalacja modeli i diagnostyka.

Artefakty końcowe: działająca VM, źródła i automatyzacja build/deploy, instrukcja po polsku, manifest modeli/licencji, testowe kartridże, surowe CSV/JSON pomiarów, opcjonalne demo wideo, raport GO/ITERATE/STOP i propozycja sprzętu. Nie publikuj niczego automatycznie.

## 11. Przebieg eksperymentu

| Dzień | Cel |
|---|---|
| 1 | Boot guest OS, autostart shell, grafika, klawiatura/pad, mikrofon; ręczna karta Pong-like i test audio |
| 2 | Pierwszy pionowy przekrój: lokalny LLM -> karta -> test -> granie; rozpoznanie PL/EN promptu. Checkpoint VM |
| 3 | DSL, walidator, minimum trzy rodziny mechanik i ręcznie przygotowane wzorce |
| 4 | PTT, transkrypcja, remix, biblioteka, eksport; profile UI Handheld/TV w VM |
| 5 | Testy headless, obsługa błędów, pomiary RAM/CPU/tokenów, ograniczenia i testy offline/reboot |
| 6 | Benchmarki i mała grupa użytkowników |
| 7 | Raport, obraz, instrukcja, decyzja o przeniesieniu |

Pracuj samodzielnie po przydzieleniu repozytorium i hosta. Zgłaszaj blokady wymagające fizycznej obecności, uprawnień, zakupu lub wyboru właściciela. Nie deklaruj pomiarów bez rzeczywistego uruchomienia.

## 12. Protokół badawczy

Przygotuj 100 zróżnicowanych promptów (50 PL/50 EN): arcade, platformer, top-down adventure, puzzler, racing, management, RPG, hybrid, nietypowe wyzwania, remiksy. Zachowaj seed i treść. Dla każdej klasy modelu ta sama pula na 4 vCPU/8 GiB; jeżeli brakuje czasu, pierwsze porównanie 30 identycznych promptów na model, potem 100 na zwycięzcy. Na 4 GiB minimum 20 reprezentatywnych przypadków. Testuj bez sieci, cold/warm osobno. Nie odrzucaj nieudanych kart z mianownika.

Przykłady promptów:

- „Kot prowadzi sklep podczas apokalipsy, klientom nie może zabraknąć mleka”.
- „Make a turn-based puzzle in which pushing a box changes the room's colors”.
- „Platformówka, w której postać może poruszać się tylko podczas deszczu”.
- „Gra o pilotowaniu statku, który nie strzela, tylko zbiera energię i omija przeszkody”.
- „Zmień poprzednią grę tak, żeby można było kupować ulepszenia”.

Głos: minimum 40 rzeczywistych nagrań (20 PL/20 EN), kilka osób, różne tempo, cisza i umiarkowany hałas; sprawdź zgodność transkrypcji i intencji, nie tylko WER. Nagrania testowe za zgodą, wyłącznie lokalnie.

Test jakości: przynajmniej 5 chętnych użytkowników po 15–30 min, bez instruktażu poza podstawami CREATE. Randomizuj zestaw gier. Oddziel ocenę wcześniej nieznanych kart od efektu nowości. Jeśli biorą udział dzieci, bez nagrywania danych osobowych i za zgodą opiekuna.

Log per trial: trial_id, model, config, prompt/lang, input_type, ASR latency/quality, tokens_in/out, tok/s, generation latency, repair count, schema_valid, semantic_valid, smoke_pass, play_ready, peak RAM, CPU, rating, user play time, failure reason. Osobno boot latency i test 30-minutowy stabilności.

| Metryka | Cel GO (hipoteza, nie gwarancja) |
|---|---|
| Cold boot do menu | <= 30 s |
| Zgodność intencji mowy PL/EN | >= 90% w każdym języku |
| Mediana transkrypcji po zwolnieniu przycisku | <= 5 s |
| Play-ready / wszystkie próby | >= 90% |
| Dopasowanie do promptu wg oceniających | >= 80% |
| Mediana generacji + testów | <= 60 s |
| P90 generacji | <= 90 s |
| Gry warte co najmniej 5 minut | >= 20% |
| Działanie offline po restarcie | 100% scenariuszy akceptacyjnych |
| Crash konsoli podczas testów | 0 |

Najważniejsze: rzeczywisty odsetek kart dających nowe mechaniki i chęć powrotu użytkownika następnego dnia. Mierz różnorodność strukturalną (signature mechanik i reguł), nie liczbę seedów. Porównaj z prostym baseline bez LLM (losowe składanie mechanik), aby ustalić czy LLM dostarcza wartość.

GO: podstawowe cele techniczne oraz dowód zainteresowania zabawą; ITERATE: sensowna grywalność i konkretne wąskie gardła; STOP: brak wartości względem generatora proceduralnego albo koszt rozwoju niewspółmierny do efektu.

## 13. Migracja na fizyczne konsole

Nie kupuj urządzenia do checkpointu. Porównaj faktyczne zużycie RAM, CPU, tempo tokenów i zużycie energii (na sprzęcie, nie szacowane na podstawie VM). VM nie odtwarza ARM, throttlingu ani baterii.

### 13.1. Dwa warianty jednej platformy

| Cecha | Infinite Pocket | Infinite TV |
|---|---|---|
| Forma | Handheld z ekranem i baterią | Mała obudowa typu mini console, podłączana do TV |
| Wyświetlanie | Zintegrowany ekran, profil kompaktowy | HDMI, docelowo 720p/1080p 60 Hz, profil 16:9 |
| Sterowanie | Wbudowany D-pad i przyciski | Gamepad USB/Bluetooth, opcjonalnie drugi pad |
| Głos | Wbudowany mikrofon | Mikrofon USB lub kompatybilny mikrofon wbudowany/kontroler |
| Zasilanie | Akumulator | Zewnętrzny zasilacz odpowiedni dla wybranego SBC |
| System | Infinite OS / profil Handheld | Infinite OS / profil TV |
| Modele | Lokalne, dobór do RAM i baterii | Lokalne, dobór do RAM i ograniczeń termicznych |
| Gry | .ipcart | Identyczny .ipcart |

Wspólny runtime, schemat kart, modele i backendy, reguły gry, biblioteka zasobów, ustawienia oraz proces testowania. Różnice sprzętowe zamknięte w adapterach i profilach; żadnego osobnego forka silnika. Tożsamość platformy wspólna (Infinite OS), nazwy urządzeń są robocze.

### 13.2. Infinite Pocket — kandydaci

1. Najtańszy test: posiadany lub używany Android ARM64, 8 GB RAM, wbudowany mikrofon + kontroler USB-C (orientacyjnie 100–250 PLN za kontroler). Preferuj mocny CPU, sprawdź Android NDK, RAM dostępny aplikacji, wsparcie gamepada. Port SDL + llama.cpp/whisper.cpp przez NDK, APK fullscreen; testuj offline.
2. Anbernic RG556, Android 13 / 8 GB RAM / Unisoc T820, cena producenta w momencie rozeznania ok. 180 USD; przed zakupem zweryfikuj mikrofon, USB audio i rzeczywiste parametry. https://anbernic.com/a/shop/products/rg556
3. Retroid Pocket 6, 8/12 GB RAM, Android; lepszy kandydat do większego modelu, sprawdź cenę i mikrofon. https://www.goretroid.com/products/retroid-pocket-6-handheld
4. Jeśli priorytetem jest własny bootowalny OS: otwarta platforma Raspberry Pi/CM z 8 GB + ekran, mikrofon, kontroler i bateria w gotowej obudowie; dobierz udokumentowane wsparcie sterowników. x86 handheld (np. używany Steam Deck 16 GB) jako łatwiejszy port Linux, ale droższy i większy.

Android APK nie jest własnym systemem bare-metal; zachowuje interfejs i funkcje, ale ma bazowy Android. Dla ARM Linux kompiluj natywnie warstwę przenośną i przygotuj obraz z właściwym BSP/bootloaderem; nie wgrywaj x86 na ARM. Nie flashuj urządzenia bez oficjalnej metody odtworzenia systemu i jawnej zgody. Zachowaj kompatybilność .ipcart i testy golden między architekturami.

### 13.3. Infinite TV — mini konsola HDMI

Pierwszy prototyp: Raspberry Pi 5 lub inny dobrze wspierany Linux SBC ARM64 z 8 GB RAM, obudowa z odpowiednim chłodzeniem, pamięć microSD/SSD, wyjście HDMI, zasilacz zgodny z urządzeniem, gamepad USB lub Bluetooth oraz mikrofon USB. Alternatywa: mały komputer x86-64 z HDMI i 8–16 GB RAM, jeśli pomiary wykażą potrzebę większej mocy lub łatwiejszego portu. Nie zakładaj wsparcia w typowych zamkniętych donglach streamingowych.

- Start po włączeniu zasilania bez pulpitu; sygnał HDMI z dźwiękiem i automatyczne wykrywanie obsługiwanej rozdzielczości. Wyjście 720p lub 1080p przy 60 Hz jest celem początkowym; 4K nie jest potrzebne. Zachowuj proporcje gier, stosuj letterboxing i odpowiednie skalowanie pikseli.
- Obsługa telewizora bez myszy, klawiatury i ekranu dotykowego. Parowanie pada w UI, automatyczne ponowne połączenie, czytelna obsługa rozłączenia. Opcjonalny kontroler przewodowy jako awaryjny.
- Wybór źródła mikrofonu, test poziomu dźwięku, widoczne PTT i możliwość edycji transkrypcji z kanapy. Brak ciągłego nasłuchiwania. Nie wymagaj mikrofonu w samym telewizorze.
- Obsługa utraty/ponownego podłączenia HDMI bez utraty zapisów. Bezpieczne wyłączenie z menu i odporność zapisu biblioteki na nagłe odłączenie zasilania.
- HDMI-CEC, miniaturowa konstrukcja typu stick, dedykowany pilot z mikrofonem i seryjna produkcja są opcjonalnymi tematami późniejszymi, poza pierwszym portem.
- Tryb społeczny: kolejno dyktowane pomysły, wspólne oglądanie generacji i remiksowanie. Lokalny tryb 2–4 graczy jest możliwym rozszerzeniem DSL, ale nie warunkiem MVP ani pierwszego portu HDMI.

### 13.4. Kolejność portowania i osobne testy sprzętu

Po GO w VM przetestuj oba warianty na gotowym sprzęcie (kolejność zależy od dostępności i wyników). Infinite TV może być prostszym pierwszym prototypem ze względu na brak własnego ekranu i akumulatora. Zmierz koszty kompletnego zestawu, nie tylko płytki: pamięć, zasilacz, chłodzenie, obudowa, pad, mikrofon, kabel HDMI lub ekran/bateria. Nie kupuj bez zgody.

W VM przetestuj już teraz oba profile na identycznych kartach: 4:3 i pełnoekranowe 16:9 z zachowaniem proporcji, różne rozdzielczości okna, pełna nawigacja padem, wejście mikrofonowe i tekstowe. Te testy nie zastępują fizycznego HDMI ani Bluetooth. Po przeniesieniu sprawdź co najmniej 3 telewizory/monitory o różnych rozdzielczościach, 2 różne pady, głośność audio i rozpoznawanie głosu w typowej odległości od mikrofonu. Wspólne karty muszą działać identycznie na obu urządzeniach.

Na sprzęcie dodatkowe metryki: czas generacji 20 kolejnych kart, temperatura z bezpiecznego odczytu, spadki wydajności i ergonomia PTT. Handheld: czas pracy na baterii, masa, czytelność małego ekranu. TV: pobór mocy, stabilność HDMI/audio, opóźnienie wejścia, działanie i ponowne połączenie bezprzewodowego pada, czytelność z kanapy oraz skuteczność ASR przy dźwięku z głośników. Oceniaj oba profile osobno; osiągnięcie celów w jednym nie jest automatycznie dowodem wykonalności drugiego.

## 14. Możliwości rozszerzenia — poza MVP

- Replayed.games: opcjonalny import kartridża do webowego runtime'u; share/remix i dystrybucja gier jako małych artefaktów. Otwarty wersjonowany format, bez implementacji serwera na tym etapie.
- Model wyspecjalizowany w DSL po zgromadzeniu rzetelnych danych o jakości.
- Generowanie gier w tle z inicjatywy użytkownika i limitem energii/miejsca.
- Brak automatycznej publikacji kart.
- Własny handheld i mini konsola TV z dedykowanym przyciskiem CREATE. W obu wariantach docelowo dostęp do mikrofonu i lokalne rozpoznawanie mowy, ale wprowadzanie tekstu zawsze pozostaje alternatywą.

## 15. Źródła techniczne i instrukcja startowa

- https://github.com/alesha-pro/llm.asm
- https://github.com/ggml-org/llama.cpp oraz https://github.com/ggml-org/llama.cpp/tree/master/grammars
- https://github.com/ggml-org/whisper.cpp
- https://live-team.pages.debian.net/live-manual/html/live-manual.en.html
- https://pico-8.com/

**Instrukcja dla agenta:** ustal repozytorium, wersję hosta, zasoby, hypervisor i działanie mikrofonu. Wybierz stabilne przypięte wersje zależności po sprawdzeniu dokumentacji i licencji. Następnie realizuj pionowy przekrój, a nie komplet wszystkich subsystemów osobno. Pierwsze demo: boot VM, prompt głosowy po polsku, lokalne wygenerowanie gry, granie i trwały zapis. Jeżeli zmieniasz technologię, opisz powód i zachowaj wymagania funkcjonalne. Priorytet: wiarygodny eksperyment, nie liczba linii kodu.

**Definicja done:** właściciel uruchamia niezależną VM na Windows, odłącza sieć, mówi do mikrofonu, dostaje nową grę i może ją grać, remiksować i zapisywać; przełącza profile Handheld/TV i korzysta z tej samej biblioteki gier. Otrzymuje mierzalne wyniki, dokumentację obu wariantów oraz przenośną bazę do późniejszych testów na fizycznych konsolach. Fizyczny port nie jest warunkiem ukończenia siedmiodniowego eksperymentu.
