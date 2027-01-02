# Kody błędów GlukoKalk

[English version](errors_en.md) · [Strona główna](README.md)

Kody są w aplikacji od wersji 1.0.13. W zgłoszeniu wystarczy podać cały kod, np. **Error47.7**.

```
Error47.7: Nie udało się usunąć wniosku. Serwer odmówił dostępu.
```

- **47** wskazuje miejsce w aplikacji.
- **7** to powód podany przez serwer. Nie każdy błąd go ma.

Podpowiedzi o źle wypełnionych polach nie mają kodu, bo nie są błędami aplikacji.

## Powody

| Końcówka | Znaczenie |
|---|---|
| brak | Serwer nie podał powodu albo błąd powstał na telefonie |
| .2 | Nieznany błąd serwera |
| .5 | Nie znaleziono danych |
| .7 | Brak uprawnień |
| .8 | Wyczerpany limit serwera, spróbuj później |
| .9 | Operacji nie można wykonać w obecnym stanie danych |
| .14 | Brak połączenia z serwerem |
| .16 | Sesja wygasła, zaloguj się ponownie |
| .403 | GitHub ogranicza liczbę zapytań, spróbuj później |
| .404 | Nie znaleziono pliku na GitHubie |

Kody Error27, Error28 i Error111-Error115 są od wersji 1.0.14, a Error116-Error119 od 1.0.15. Error32 pojawia się tylko w wersjach do 1.0.14.

## Konto i nazwa

| Kod | Treść |
|---|---|
| Error11 | Nie udało się zapisać nazwy. |
| Error12 | Nie udało się usunąć konta do końca. Sprawdź internet i spróbuj ponownie na tym samym koncie Google. |
| Error13 | Nie można uruchomić logowania bez kontekstu aktywności. |
| Error14 | Brak konfiguracji Google Sign-In (default_web_client_id). |
| Error15 | Nieoczekiwany typ poświadczenia logowania. |
| Error16 | Logowanie przez Google nie powiodło się. |

## Dane na telefonie

| Kod | Treść |
|---|---|
| Error21 | Nie udało się odczytać danych zapisanych na telefonie. |
| Error22 | Nie udało się zmienić ulubionych. |
| Error23 | Nie udało się zapisać jednostki. |
| Error24 | Błąd zapisu ustawień. |
| Error25 | Nie udało się zapisać posiłku. |
| Error26 | Nie udało się usunąć posiłku. |
| Error27 | Nie udało się zapisać dania. |
| Error28 | Nie udało się usunąć dania. |

## Produkty i kody EAN

| Kod | Treść |
|---|---|
| Error30 | Brak połączenia z bazą Open Food Facts. Możesz dodać produkt ręcznie. |
| Error31 | Nie udało się zsynchronizować wspólnej bazy. |
| Error32 | Nie udało się pobrać nowych produktów. |
| Error33 | Błąd kolejki weryfikacji EAN. |
| Error34 | Błąd podczas zapisu produktu. |
| Error35 | Nie udało się wysłać produktu do weryfikacji EAN. |
| Error36 | Nie udało się dodać produktu do wspólnej bazy. |
| Error37 | Nie udało się odrzucić produktu. |
| Error38 | Nie udało się usunąć produktu. *(własny produkt)* |
| Error39 | Nie udało się usunąć produktu. *(wspólna baza)* |
| Error40 | Nie udało się zmienić widoczności produktu. |
| Error41 | Nie udało się zatwierdzić wariantu. |
| Error42 | Nie udało się odrzucić zgłoszenia. |

## Kuratorzy, wnioski i zgłoszenia produktów

| Kod | Treść |
|---|---|
| Error43 | Błąd listy kuratorów. |
| Error44 | Nie udało się pobrać zgłoszonych produktów. |
| Error45 | Błąd listy wniosków. |
| Error46 | Nie udało się rozpatrzyć wniosku. Sprawdź uprawnienia i połączenie. |
| Error47 | Nie udało się usunąć wniosku. |
| Error48 | Nie udało się wysłać wniosku. |
| Error49 | Nie udało się zaktualizować kuratora. |
| Error50 | Nie udało się usunąć statusu kuratora. |
| Error51 | Nie udało się zmienić licencji kuratora. |
| Error52 | Nie udało się przedłużyć statusu. |
| Error53 | Nie udało się wysłać zgłoszenia. *(wniosek kuratora)* |
| Error54 | Nie udało się wysłać zgłoszenia. *(zgłoszenie produktu)* |
| Error55 | Błąd listy zgłoszeń. |
| Error56 | Błąd aktualizacji zgłoszenia. |
| Error57 | Nie udało się usunąć zgłoszenia. |

## Tickety i odwołania

| Kod | Treść |
|---|---|
| Error61 | Błąd ticketów. *(moje zgłoszenia)* |
| Error62 | Błąd ticketów. *(Panel)* |
| Error63 | Błąd odwołań. *(moje odwołania)* |
| Error64 | Błąd odwołań. *(Panel)* |
| Error65 | Nie udało się utworzyć ticketu. |
| Error66 | Nie udało się wysłać wiadomości. |
| Error67 | Nie udało się zamknąć ticketu. |
| Error68 | Nie udało się wysłać odwołania. |
| Error69 | Nie udało się zapisać decyzji. |
| Error70 | Nie udało się zapisać rozmowy. |

## Ogłoszenia i ankiety

| Kod | Treść |
|---|---|
| Error71 | Nie udało się pobrać ogłoszeń. |
| Error72 | Nie udało się wysłać ogłoszenia. |
| Error73 | Nie udało się zapisać zmian. |
| Error74 | Nie udało się oddać głosu. Ankieta mogła się zakończyć. |
| Error75 | Nie udało się zmienić widoczności ogłoszenia. |
| Error76 | Nie udało się usunąć ogłoszenia. |

## Panel administratora

| Kod | Treść |
|---|---|
| Error81 | Nie udało się zapisać danych kontaktowych. |
| Error82 | Nie udało się zmienić ustawienia. |
| Error83 | Błąd listy administratorów. |
| Error84 | Nie udało się nadać uprawnień. |
| Error85 | Nie udało się pobrać listy użytkowników. |
| Error86 | Nie udało się dokończyć zmiany. Sprawdź uprawnienia i połączenie. |
| Error87 | Tylko główny administrator może zmieniać to uprawnienie. *(duplikaty EAN)* |
| Error88 | Tylko główny administrator może zmieniać to uprawnienie. *(wpisy historii)* |
| Error89 | Tylko główny administrator może usuwać administratorów. |

## Dziennik zdrowia, raporty i kopia danych

| Kod | Treść |
|---|---|
| Error91 | Nie udało się odczytać dziennika zdrowia. Dane pozostają na urządzeniu. |
| Error92 | Nie udało się zapisać zmian w dzienniku zdrowia. |
| Error93 | Nie udało się zapisać pliku CSV. |
| Error94 | Nie udało się zapisać raportu PDF. |
| Error95 | Nie udało się przygotować raportu. |
| Error96 | Nie udało się zapisać kopii. |
| Error97 | Nie udało się odczytać kopii. |

## Aktualizacje

| Kod | Treść |
|---|---|
| Error101 | Nie udało się pobrać listy zmian. Sprawdź połączenie z internetem. |
| Error102 | Nie udało się sprawdzić aktualizacji. Sprawdź połączenie z internetem. |
| Error103 | Nie udało się pobrać aktualizacji. Sprawdź połączenie i wolne miejsce. |

## Wiki i zasady w Panelu

| Kod | Treść |
|---|---|
| Error111 | Nie udało się pobrać stron Wiki. |
| Error112 | Nie udało się zapisać strony. |
| Error113 | Nie udało się usunąć strony. |
| Error114 | Nie udało się zapisać terminów usuwania. |
| Error115 | Nie udało się pobrać listy kodów błędów. |
| Error116 | Nie udało się zapisać zasad programu kuratorów. |
| Error117 | Nie udało się odblokować wniosków. |
| Error118 | Nie udało się sprawdzić, co można usunąć. |
| Error119 | Nie udało się usunąć części spraw. |