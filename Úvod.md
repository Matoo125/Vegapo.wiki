Vítajte vo Vegapo wiki. Nachádza sa tu (bude sa tu nachádzať) detailná technická dokumentácia aplikácie. Pre stručné predstavenie aplikácie a návod inštalácie, prosím pozrite si [README](https://github.com/Matoo125/Vegapo/blob/master/README.md).

Vegapo je PHP aplikácia s MySQL databázov. Jej základ tvorí v zadnej časti [M4 MVC Framework](https://github.com/Matoo125/m4mvc) a v prednej [Bootstrap 4 Framework](https://getbootstrap.com/).

## Predstavenie súborov v root zložke

+ `index.php` funguje ako [Front Controller](https://en.wikipedia.org/wiki/Front_controller), obsahuje nastavenie frameworku.
+ `.htaccess` presmeruje všetky parametre po `/` do `index.php?url=`, teda sú prístupné, ako `$_GET['url']`
+ `.htaccessWithHttps` ešte navyše presmeruje všetky requesty na https (použité v produkčnom prostredí)
+ `composer.json` sa stará o PHP knižnice a autoloading (vrátane Vegapo tried cez [psr-4](http://www.php-fig.org/psr/psr-4/))
+ `bower.json` sťahuje CSS a JavaScript knižnice
+ `changelog.md` ukazuje čo je nové (aj keď už používame issues)

## Predstavenie zložiek v root zložke

+ `__install` obsahuje sql štruktúru, demo dáta a update queries
+ `app` v podstate celá logika sa nachádza tu
+ `css` štýli pre admin aj public témy
+ `images` obrázky k témam
+ `js` JavaScript k témam
+ `pages` podstránky v Markdown formáte
+ `uploads` sem sa nahrávajú obrázky

