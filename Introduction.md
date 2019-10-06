Przed pierwszym użyciem Apflow.

# Struktura katalogów
Struktura katalogu aplikacji:

    app
    ├── __autoload              # Autloader wszystkich komponentów
    ├── __bootstap              # apflow\Bootstrap
    ├── __components            
    |   └── api                 # apflow\Components\API
    |   └── extensions          # apflow\Components\Extensions
    │   └── facades             # apflow\Components\Facades
    │   └── http                # apflow\Components\Http
    │   └── mailer              # apflow\Components\Mailer
    │   └── requests            # apflow\Components\Requests
    │   └── security            # apflow\Components\Security
    │
    ├── __composer              # Komponenty ładowane przez Composer PHP
    ├── __config                # Pliki konfiguracyjne
    ├── __errors                # Szablony błędów HTTP
    ├── __funcs                 # Statyczne funkcje
    ├── __log                   # Raport o błędach
    ├── __storage               
    │   └── cookie              # Przechowuje dane CookieStorage
    ├── __templates             
    │   └── PHPMailer           # Szablony mejlowe
    │   └── Slack               # Szablony Webhook dla Slacka
    ├── __tools                 # Zbiór dodatkowych klas

Struktura katalogu projektu:

    project
    ├── ajax        # Obsługa AJAX-a + TOKENY - ODBIÓR
    ├── assets      # Wszystkie zasoby projektu (CSS/JS/IMG/PLUGINY)
    ├── languages   # Tłumaczenia treści
    ├── theme            
    │   └── MVC           
    │         └── ajax    # Obsługa AJAX-a - WYSŁANIE
    │         └── models  # Modele MVC
    │         └── views   # Widoki MVC