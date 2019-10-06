Przed pierwszym użyciem Apflow.

# Struktura katalogów
Struktura katalogu aplikacji:

    app
    ├── __autoload              # Autoload class
    ├── __bootstap              # Component support (Simpler\Bootstrap class, Function: using(), import(), report())
    ├── __components            
    │   └── facades             # Simpler\Components\Facades\File
    │   └── http                # Simpler\Components\Http\Cookie|CookieStorage|Session
    │   └── randval             # Simpler\Components\Randval\Randval
    │   └── reports             # Simpler\Components\Reports\Reportable|CustomReportMessage
    │   └── safety              # Simpler\Components\Safety\Valid|XSSClean
    │   └── user                # Simpler\Components\User\User
    │
    ├── __config                # Class configuration files
    ├── __extensions            # Your own functions and class
    ├── __log                   # Log file of the Simpler\Components\Reports\Reportable class
    ├── __storage               # Cookies saved in the storage
    │   └── visitors            # Data of saved cookies

Struktura katalogu projektu:

    project
    ├── __autoload              # Autoload class
    ├── __bootstap              # Component support (Simpler\Bootstrap class, Function: using(), import(), report())
    ├── __components            
    │   └── facades             # Simpler\Components\Facades\File
    │   └── http                # Simpler\Components\Http\Cookie|CookieStorage|Session
    │   └── randval             # Simpler\Components\Randval\Randval
    │   └── reports             # Simpler\Components\Reports\Reportable|CustomReportMessage
    │   └── safety              # Simpler\Components\Safety\Valid|XSSClean
    │   └── user                # Simpler\Components\User\User
    │
    ├── __config                # Class configuration files
    ├── __extensions            # Your own functions and class
    ├── __log                   # Log file of the Simpler\Components\Reports\Reportable class
    ├── __storage               # Cookies saved in the storage
    │   └── visitors            # Data of saved cookies