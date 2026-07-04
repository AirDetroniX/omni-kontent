# omni-kontent
# Content Pipeline — automatyzacja 2 kanałów shorts

Szkielet automatyzacji produkcji krótkich filmów (YouTube Shorts / TikTok /
Reels) dla dwóch niezależnych kanałów jednocześnie. Zbudowany na wnioskach
z analizy dwóch nagrań o mechanice hooków (Bitton) i systemizacji
kanałów bez twarzy (Tran).

**To jest działający szkielet, nie gotowy produkt.** Wszystkie moduły
przechodzą testy jednostkowe logiki (patrz sekcja "Co przetestowano"), ale
pełny przebieg end-to-end wymaga Twoich kluczy API i lokalnych modeli TTS —
tego nie da się przetestować bez Twojego środowiska.

## Architektura

```
   discover_niche.py  (AI proponuje nisze + sprawdza realny popyt wyszukiwania)
           │  Ty zatwierdzasz JEDNĄ nisze
           ▼
   config/channels.yaml   (kolejka kanałów, rollout_order)
           │
           ▼
   graduation.py + rollout_state.py
   "czy aktywny kanał dojrzał? jesli tak -> odblokuj kolejny w kolejce"
           │
  ┌────────┴─────────┐
  ▼ (active)          ▼ (locked - czeka)
┌──────────────┐   ┌──────────────┐
│  Kanał A      │   │  Kanał B      │  <- odblokuje się automatycznie
└──────┬───────┘   └──────────────┘      gdy A osiągnie próg jakości
       │  (ta sama pętla, dla każdego AKTYWNEGO kanału)
       ▼
  trends.py          -> surowe tematy (Reddit / backlog)
  novelty_check.py    -> odrzuca tematy zbyt podobne do już zrobionych
  script_gen.py        -> N wariantów scriptu (OpenRouter)
  retention_score.py  -> wybór najlepszego wariantu (heurystyka)
       │
       ▼ (tylko jeśli --dry-run NIE jest ustawiony)
  tts.py (Piper / edge-tts)       -> audio per segment
  visuals.py (Pexels)             -> obraz per segment
  assemble.py (ffmpeg)            -> finalny .mp4
  metadata_gen.py (SEO)           -> tytuł/opis/tagi pod algorytm
       │
       ▼
  memory_store.py  -> log produkcji (JSONL) -> karmi graduation.py
  webhook -> Make.com -> upload na YouTube (private/scheduled)
                      -> (później) pobranie realnej retencji z powrotem
```

## Etapowe odblokowywanie kanałów — "trenuj jednego, potem odpal kolejny"

To bezpośrednia odpowiedź na pomysł: zamiast odpalać wszystkie kanały
naraz od zera (rozmywa uwagę + zwiększa ryzyko wykrycia jako "masowo
produkowany content"), system **sam pilnuje kolejności**:

1. Kanał o najniższym `rollout_order` startuje jako jedyny aktywny.
2. `python main.py` (uruchamiany np. przez cron codziennie) po każdym
   cyklu sprawdza: czy ten kanał ma już >= 20 wyprodukowanych filmów
   ORAZ średni `predicted_score` >= 65?
3. Jeśli tak — **kolejny kanał w kolejce odblokowuje się automatycznie**,
   od następnego uruchomienia. Poprzedni kanał NIE wyłącza się — to jest
   mnożenie, nie zastępowanie.
4. Gdy zaczną spływać realne dane retencji z Make.com (scenariusz 2 w
   `make_com_integration.md`), próg automatycznie zaczyna uwzględniać
   też prawdziwą retencję, nie tylko heurystykę sprzed renderu.

Progi są w `pipeline/graduation.py` (`DEFAULT_CRITERIA`) — zmień je, jeśli
chcesz szybciej/wolniej skalować. Chcesz ręcznie przyspieszyć mimo
niespełnionego progu? `python main.py --force-unlock <channel_id>` —
Twoja decyzja zawsze ma pierwszeństwo nad automatyczną bramką.

## Odkrywanie nisz z AI (nie tylko Ty szukasz tematu)

```bash
python discover_niche.py
```

Podajesz swoje realne kompetencje/zainteresowania, a `pipeline/niche_discovery.py`:
1. Prosi LLM o kandydatów na nisze wg zasady "błękitnego oceanu"
   (świadomie unikając nakładania się z kanałami, które już masz).
2. Sprawdza KAŻDEGO kandydata przez `pipeline/seo.py` — realny sygnał
   autocomplete + (opcjonalnie, z YOUTUBE_API_KEY) analizę konkurencji.
3. Pokazuje Ci ranking z uzasadnieniem — Ty podejmujesz jedną decyzję
   (który kandydat, albo żaden), reszta (wpis do `channels.yaml`,
   pozycja w kolejce rollout) dzieje się automatycznie.

## Dlaczego 2 kanały skonfigurowane od startu, a nie 1+1 później

Bo cała "trudna" infrastruktura (config loader, novelty check, scoring,
render pipeline, bramka rollout) jest kanało-agnostyczna — różnica między
kanałami to tylko wpis w `channels.yaml`. Dodanie trzeciego kanału to
`python discover_niche.py` + zatwierdzenie. Cała "droga" to jednorazowy
koszt budowy pipeline'u, nie koszt per-kanał — ale **produkują sekwencyjnie**,
nie wszystkie naraz od dnia pierwszego (patrz sekcja wyżej).

## Setup (Termux / proot-Ubuntu)

```bash
# Systemowe zależności
pkg install ffmpeg python fonts-dejavu-core   # lub apt install w proot-Ubuntu

# Zależności pythonowe
pip install -r requirements.txt --break-system-packages

# Konfiguracja
cp .env.example .env               # uzupełnij OPENROUTER_API_KEY, PEXELS_API_KEY
cp config/channels.example.yaml config/channels.yaml   # dostosuj nisze

# Modele Piper TTS - pobierz recznie z:
# https://github.com/rhasspy/piper/blob/master/VOICES.md
# i wrzuc .onnx + .onnx.json do ./tts_models/
```

## Szybki start (bez ryzyka, bez kosztów)

```bash
python main.py --dry-run
```

To wygeneruje i oceni scripty (koszt: kilka wywołań darmowego modelu
OpenRouter), ale NIE zejdzie na TTS/Pexels/render. Dobre miejsce, żeby
przez pierwsze kilka dni tylko patrzeć na `predicted_score` i czytać
wygenerowane hooki, zanim zaufasz systemowi na pełnym przebiegu.

## Pełny przebieg (jeden kanał, żeby oszczędzić limity na start)

```bash
python main.py --channel crypto_psychology
```

## Dodanie kolejnego kanału (gdy jesteś gotów, albo gdy system Cię o to poprosi)

```bash
python discover_niche.py
```

Nie musisz czekać na automatyczne odblokowanie, żeby to uruchomić —
możesz zbudować kolejkę kandydatów wcześniej, zanim jeszcze pierwszy
kanał dojrzeje. Nowy kanał i tak wystartuje jako `locked`, dopóki nie
przyjdzie jego kolej (albo nie użyjesz `--force-unlock`).

## Co przetestowano (a co wymaga Twojego środowiska)

| Moduł | Status |
|---|---|
| `config.py` — ładowanie YAML | ✅ przetestowane |
| `retention_score.py` — scoring | ✅ przetestowane na realistycznych przykładach |
| `novelty_check.py` — tryb fallback (bez ChromaDB) | ✅ przetestowane |
| `novelty_check.py` — tryb ChromaDB | ⚠️ wymaga instalacji chromadb w Twoim env |
| `script_gen.py` — wywołanie OpenRouter | ⚠️ wymaga Twojego klucza API |
| `tts.py` — Piper | ⚠️ wymaga pobrania modeli głosowych |
| `visuals.py` — Pexels | ⚠️ wymaga Twojego klucza API |
| `assemble.py` — ffmpeg render | ⚠️ wymaga zainstalowanego ffmpeg w Twoim env |
| `rollout_state.py` — kolejka odblokowywania | ✅ przetestowane |
| `graduation.py` — próg dojrzałości (oba scenariusze: spełniony/niespełniony) | ✅ przetestowane na symulowanych danych |
| `discover_niche.py` — dopisywanie kanału do YAML | ✅ przetestowane |
| `niche_discovery.py` — brainstorm LLM + sprawdzanie popytu | ⚠️ wymaga Twojego klucza API |
| `seo.py` — autocomplete / analiza konkurencji | ⚠️ wymaga sieci spoza mojego środowiska (niedostępne w moim sandboxie) |
| `metadata_gen.py` — tytuł/opis/tagi | ⚠️ wymaga Twojego klucza API |

## Uczciwe zastrzeżenia

1. **`retention_score.py` to heurystyka, nie model ML.** Działa sensownie
   (patrz testy), ale na starcie nie ma na czym trenować prawdziwego
   modelu. Zamień ją na regresję po zebraniu ~30-50 realnych wyników —
   instrukcja w `make_com_integration.md`.
2. **Upload nie jest w pełni automatyczny.** OAuth do YouTube wymaga
   jednorazowej ręcznej autoryzacji — najmniej oporu daje natywny moduł
   YouTube w Make.com.
3. **Nie ustawiaj publikacji jako w pełni automatycznej "Public".**
   Ustaw "Private"/"Scheduled" i przeglądaj 15 min dziennie przed
   publikacją. YouTube coraz mocniej penalizuje masowo generowany,
   niekontrolowany content ("AI slop") — ludzki gatekeeping na końcu
   pipeline'u to nie przesada, tylko ochrona kanału.
4. **Reddit jako źródło trendów jest publiczne, ale kruche** — może
   zwrócić 429 przy zbyt częstym odpytywaniu. Stąd fallback do backlogu.
5. **Ten kod nie generuje Ci pieniędzy sam z siebie.** Skraca dystans
   między pomysłem a gotowym filmem. Wolumen, konsystencja i to, czy
   nisza faktycznie trafia w odbiorcę, zależą od Ciebie — dokładnie tak
   jak w analizowanych nagraniach.
6. **Autocomplete w `seo.py` to nieoficjalny, niedokumentowany endpoint
   Google.** Działa w chwili pisania tego kodu, ale może przestać w
   dowolnym momencie bez ostrzeżenia — traktuj go jako jeden z kilku
   sygnałów, nie jako wyrocznię. Jeśli przestanie działać, `niche_discovery.py`
   nadal zadziała (dostaniesz mniej danych o popycie, nie błąd).
7. **"Nieskończone mnożenie kanałów" nie jest tu celowo zaimplementowane.**
   System skaluje sekwencyjnie i wymaga jednego zatwierdzenia niszy przez
   Ciebie na kanał — świadomie, bo w pełni bezobsługowe tworzenie NOWYCH
   tożsamości kanałów (bez żadnej ludzkiej oceny trafności niszy) prowadzi
   szybciej do wielu słabych kanałów niż do wielu dobrych.
