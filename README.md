<div align="center">

# Lost & Found · Spolszczenie 🇵🇱

**Lost & Found – A This Bed We Made Story**  
Nieoficjalna polska wersja tekstowa • Unofficial Polish translation

![Platforma Windows x64](https://img.shields.io/badge/Windows-x64-31547D?style=flat-square)
![Paczka 0.2.0](https://img.shields.io/badge/Paczka-0.2.0-8A4935?style=flat-square)
![Wersja testowa](https://img.shields.io/badge/Status-wersja_testowa-A36B24?style=flat-square)

[![Pobierz spolszczenie ZIP](https://img.shields.io/badge/POBIERZ_SPOLSZCZENIE-ZIP-216454?style=for-the-badge)](https://github.com/Neonrust1/Lost-Found-A-bed-we-made-story/raw/refs/heads/main/LostAndFound-PL-v0.2.0.zip)

[Instalacja](#instalacja) · [Pytania i odpowiedzi](#pytania-i-odpowiedzi) · [Zgłoś błąd](https://github.com/Neonrust1/Lost-Found-A-bed-we-made-story/issues) · [English](#english)

</div>

---

W **Lost & Found** warto czytać między wierszami. Po polsku przeczytasz zarówno to, co mówią bohaterowie, jak i to, co po sobie zostawili. Przekład obejmuje dialogi i ich warianty fabularne, dokumenty, wpisy w dzienniku oraz podpowiedzi podczas oględzin.

> [!IMPORTANT]
> Spolszczenie jest przeznaczone do **samodzielnej gry Lost & Found** na Windows x64. Nie instaluj go w podstawowej grze *This Bed We Made*. Po instalacji wybierz **English** jako język tekstów.

## Co znajdziesz w przekładzie?

| Obszar | Zakres |
| --- | --- |
| Rozmowy | Napisy dialogowe, wybory gracza i warianty zależne od przebiegu historii |
| Oględziny | Podpowiedzi interakcji, transkrypcje dokumentów i dziennik |
| Interfejs | Menu główne, ustawienia i dodatkowe pola interfejsu |
| Zakończenie | Napisy końcowe |
| Polskie litery | Krój Lato zastępuje Futurę, aby wyświetlać polskie znaki |

**W liczbach** · Przetłumaczono 1 786 z 2 034 wpisów angielskiej tabeli oraz 5 dodatkowych pól interfejsu. Wśród 248 wyjątków są nazwiska, liczby, oznaczenia, identyfikatory i teksty techniczne.

Nagrania głosowe i grafiki pozostały oryginalne. Jeśli podczas oględzin widzisz dokument po angielsku, otwórz jego **transkrypcję**.

## Instalacja

1. Zamknij grę. Pobierz [LostAndFound-PL-v0.2.0.zip](https://github.com/Neonrust1/Lost-Found-A-bed-we-made-story/raw/refs/heads/main/LostAndFound-PL-v0.2.0.zip) i wypakuj archiwum do pustego folderu.
2. W katalogu gry otwórz `LostAndFound\Content\Paks`. Jeśli widzisz tam `LostAndFound-Windows.pak`, jesteś we właściwym miejscu.
3. Skopiuj do tego folderu cztery pliki spolszczenia pokazane poniżej. Zachowaj też dołączoną licencję `OFL-Lato.txt`.
4. Uruchom grę, ustaw język tekstów na **English**, zatwierdź i uruchom grę ponownie.
5. Sprawdź menu główne. Powinny pojawić się przyciski **Nowa gra** i **Ustawienia**.

```text
LostAndFound/
└── Content/
    └── Paks/
        ├── LostAndFound-Windows.pak    ← oryginalny plik gry
        ├── LostAndFound-PL_P.pak
        ├── LostAndFound-PLUI_P.pak
        ├── LostAndFound-PLUI_P.utoc
        └── LostAndFound-PLUI_P.ucas
```

> [!WARNING]
> Nie nadpisuj ani nie usuwaj oryginalnych plików `LostAndFound-Windows*` i `global*`. Jeśli masz starsze spolszczenie, usuń wyłącznie pliki poprzedniej nakładki przed skopiowaniem nowej wersji.

## Zgodność i stan testów

Paczka **0.2.0** powstała dla wydania z angielską tabelą tekstów z **3 sierpnia 2026 r.** i zasobami interfejsu z **4 sierpnia 2026 r.** Numer kompilacji Steam nie został potwierdzony. Zgodność z innymi wydaniami pozostaje niezweryfikowana.

Nie przetestowano jeszcze wszystkich ścieżek fabularnych. Możesz natrafić na ucięte napisy, błędy odmiany lub pojedyncze teksty generowane w trakcie gry, które pozostały po angielsku.

## Pytania i odpowiedzi

<details>
<summary><strong>Dlaczego na liście języków nadal widzę English?</strong></summary>

Spolszczenie korzysta z miejsca angielskiej wersji tekstowej. Nazwa języka może pozostać angielska nawet wtedy, gdy menu i dialogi są już po polsku.

</details>

<details>
<summary><strong>Co zrobić, jeśli po aktualizacji gry menu przestało działać?</strong></summary>

Zamknij grę i przenieś poza folder `Paks` wszystkie trzy pliki zaczynające się od `LostAndFound-PLUI_P`. Zostaw `LostAndFound-PL_P.pak` i ponownie uruchom grę. W tym wariancie część interfejsu może wrócić do angielskiego.

</details>

<details>
<summary><strong>Czy mogę korzystać z innych modów?</strong></summary>

Unikaj łączenia spolszczenia z modami zmieniającymi angielski plik `Game.locres`, fonty Futura, zaawansowane ustawienia obrazu, przyciski ustawień lub podpowiedzi interakcji. Zmiany kroju pisma i elementów interfejsu mogą być widoczne również w innych językach.

</details>

<details>
<summary><strong>Czy paczka zawiera poprawkę ultrawide?</strong></summary>

Nie. Poprawka ultrawide jest oddzielna. Do instalacji spolszczenia nie trzeba zmieniać ustawień obrazu.

</details>

<details>
<summary><strong>Jak przywrócić oryginalne teksty?</strong></summary>

Zamknij grę, usuń z folderu `Paks` plik `LostAndFound-PL_P.pak` i trzy pliki `LostAndFound-PLUI_P` wymienione w instrukcji. Uruchom grę ponownie. Zachowaj swoje zapisy.

</details>

## Zgłaszanie błędów

[Otwórz zgłoszenie w Issues](https://github.com/Neonrust1/Lost-Found-A-bed-we-made-story/issues). Jeśli opis zdradza fabułę, dodaj **[SPOILER]** na początku tytułu.

- Podaj wersję gry i spolszczenia oraz miejsce, w którym pojawił się błąd.
- Przy dialogach wskaż rozmówcę i wcześniejszy wybór, który prowadzi do danej kwestii.
- Przy uciętych napisach podaj rozdzielczość i rozmiar napisów.
- Dołącz widoczny tekst lub zrzut ekranu bez danych osobowych. Propozycje lepszego brzmienia są mile widziane!

## English

**Unofficial Polish text translation for the standalone Windows x64 game Lost & Found – A This Bed We Made Story.** Includes menus, interactions, document transcripts, journal entries, dialogue branches and credits. Voice recordings are unchanged.

Extract the ZIP and copy the four translation files listed above into `LostAndFound\Content\Paks`. Select **English** for text and restart the game. To uninstall, remove only those four files. The patch targets the August 3, 2026 English localization data and August 4 UI assets. Other builds and a full playthrough remain unverified.

---

**Opieka nad projektem** · [Neonrust1](https://github.com/Neonrust1)  
**Gra i oryginalne teksty** · Lowbirth Games  
**Przekład, redakcja i skrypty** · Codex (OpenAI), z wykorzystaniem generatywnej AI  
**Krój pisma** · Lato, Łukasz Dziedzic · [SIL Open Font License 1.1](OFL-Lato.txt)

Projekt fanowski. Prawa do gry i jej oryginalnych zasobów należą do ich właścicieli.

<div align="center">

**Dziękuję za każde zgłoszenie i każdą poprawkę.**  
Jeśli spolszczenie Ci się przydało, zostaw ⭐ w repozytorium.

</div>
