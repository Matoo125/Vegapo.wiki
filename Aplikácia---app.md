v ďalšej časti sa budeme venovať iba súborom v zložke `app`. Nachádza sa tu celá logika aplikácie. Najprv si predstavíme jednotlivé zložky a následne vysvetlíme jednotlivé funkcionality.

Takmer všetky súbory sú triedy načítavané pomocou composer autoloraderu (psr-4). Nachádza sa tu aj zopár výnimiek, ako 
- `init.php`
- `core/Config.php`
- `core/Functions.php`
- `string/lang.php` 

## Predstavenie zložiek

- `cache` sklad pre twig cache súbory, obsah treba vymazat pre vytvorenie novych po zmenach v kóde
- `controllers` obsahuje zložky pre _admin_, _api _a _web _časti. Viac o kontroleroch tu.
- `core` Jadro aplikácie, niektoré triedy rozširujú triedy z frameworku. Viac tu.
- `helper` Pomocné triedy.
- `model` Model súbory.
- `string` Jazykové a url súbory.
- `view` View zložky rozdelené do _admin_ a _web_