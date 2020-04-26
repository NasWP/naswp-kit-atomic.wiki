Kit je složen z několika částí. Tou nejzásadnější je Child Theme z vybrané šablony.

## Struktura Child Theme

* 📄 functions.php - načtení základních tříd a funkcí
* 📄 style.css - styl pro konkrétní web
* 📄 settings.php - třída NasWP_Settings, definice složitějších proměnných
* 📁 assets - zdroje: styly, skripty, fonty
* 📁 classess - hlavní třídy Kitu a helperů
* 📁 inc - soubory s pomocnými funkcemi
* 📁 templates - rozšiřující page taemplates

### functions.php
Tento soubor je zodpovědný za načtení všech potřebných částí kitu. Snažíme se, aby byl poměrně krátký a přehledný.

Příklady:

```
/* Načtení úprav pro šablonu Atomic blocks */
require_once "classes/class-naswp-kit-atomic.php";
$kit = new NasWP_Kit_Atomic();
```

Načítá třídu zodpovědnou za úpravy konkrétní šablony. V jejím konstruktoru se typicky řeší načtení stylu z rodičovské šablony a registrace/deregistrace dalších stylů a skriptů pro doladění šablony.

```
/* Načtení obecných funkcí kitu a specifických pro šablonu */
require_once "inc/naswp-utils.php";
require_once "inc/naswp-atomic-custom.php";
```
Načte soubory s prefixovanými pomocnými funkcemi pro použití v dalších částech webu. Načítá jak obecné soubory Kitu, tak funkce vytvořené přímo pro konkrétní Kit.

```
/* Načtení proměnných nastavení */
require_once "settings.php";
$settings = new NasWP_Settings();
```
Načtení složitějších proměnných pro konkrétní web.

```
/* Načtení dostupných helperů pro konkrétní kit */
require_once "classes/class-naswp-helpers-atomic.php";
$helpers = new NasWP_Helpers();
```
Načtení třídy, která se stará o načtení jednotlivých helperů a jejich inicializaci abstrahuje do jednoduchého volání funkce.

```
/* Příklady použití helperů */
$helpers->localization($settings->languages ,$settings->menus, $settings->sidebars);
$helpers->seo();
$helpers->sitemap();
$helpers->ga('UA-0');
$helpers->colors($settings->colors, true, $settings->gradients, true);
$helpers->lightbox();
```
Aktivace jednotlivých helperů - jednoduché proměnné se mohou předávat přímo jako parametry, pro strukturované proměnné (nebo pro sdílen nastavení na více částech webu) je lepší využít jejich definici v settings.php.

