# Punkt Weterynaryjny

Aplikacja ASP.NET Core MVC (SQLite, Identity) dla punktu weterynaryjnego: wizyty, plany leczenia, sklep i zamówienia.

## Uruchomienie lokalne

```bash
export SEED_EMPLOYEE_PASSWORD='<haslo-pracownika>'
export SEED_OWNER_PASSWORD='<haslo-wlasciciela>'
dotnet ef database update   # tworzy lokalną bazę SQLite (plik *.db nie jest w repozytorium)
dotnet run
```

Konta startowe (`pracownik@…`, `wlasciciel@…`) są tworzone tylko wtedy, gdy ustawione są powyższe zmienne środowiskowe.
