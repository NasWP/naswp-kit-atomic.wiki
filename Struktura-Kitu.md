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
Aktivace jednotlivých helperů - jednoduché proměnné se mohou předávat přímo jako parametry, pro strukturované proměnné (nebo pro sdílení nastavení na více částech webu) je lepší využít jejich definici v settings.php.

### settings.php
Tento soubor slouží pro definici složitějších struktur a jejich případné sdílení na dalších částech webu. To se hodí například pro definici jazyků pro lokalizační helper, jehož nastavení sdílí pomocný MU plugin. Dalším důvodem pro používání tohoto souboru je, aby se zbytečně nenatahoval functions.php.

Proměnné jsou schované ve třídě NasWP_Settings a pro jejich použití je nejprve třídu inicializovat následně k nim přistupovat přes ní (např. `$settings->languages`). Díky tomu můžeme používat jednoduché názvy proměnných bez obavy z kolize jmen v jiných částech webu. Při práci s vývojářským editorem se zároveň budou dobře doplňovat.
```
public $menus = array(
			'en' => array(
				'primary' => 4,
			),
			'de' => array(
				'primary' => 5,
			),
		);
```
Ukázka definice složitější proměnné pro náhrady menu dle jazyka.

## Třídy
Ve složce classes jsou umístěny jednotlivé třídy, které kit využívá. Ty přímo z Kitu poznáte podle prefixu naswp (např. class-**naswp**-lightbox.php). Třídy Kitu specifické pro danou šablonu mají navíc suffix se jmnénem Kitu - ty se typicka načítají již z functions.php (např. class-naswp-helpers-**atomic**.php).


### class-naswp-kit-_<kit>_.php
Tato třída je zodpovědná za načtení stylů a modifikací původní šablony. Narozdíl od dalších tříd se zde nastavují hooky v přímo konstruktoru. Typicky ji voláme přímo z functions.php.

_TODO: zamyslet se, zda nebude lepší její funkcionalitu přenést do init() třídy helperů pro zachování stejného přístupu_

```
class NasWP_Kit_Atomic
	{

		public function __construct()
		{
			//načtení skriptů a stylů + čištění
			add_action('wp_enqueue_scripts', array($this, 'script_css_loader'), 20);
		}

		public function script_css_loader()
		{
                    ...
		}
	}
```

### class-naswp-helpers-_<kit>_.php
Tato třída zajišťuje "překlad" inicializace jednotlivých tříd helperů (rozšiřujících funkcí) na jednoduchá volání funkcí. Typicky ji voláme přímo z functions.php.

```
class NasWP_Helpers
	{
		public function ga($id)
		{
			require_once "class-naswp-ga.php";
			$ga = new NasWP_GA($id);
			$ga->init();
		}
        }
```
Ukázka inicializace helperu - zavolání jeho konstruktoru s parametru a zavolání metody init(). Ze strany uživatele je potřeba jen zavolat danou funkci a ta na pozadí zařídí inicializaci.

### class-naswp-_<helper>_.php
Třídy jednotlivých helperů - rozšiřujících funkcionalit.

```
	class NasWP_GA
	{
		public $id;

		public function __construct($id)
		{
			$this->id = $id;
		}

		public function init()
		{
			add_action('wp_head', array($this, 'ga_code'));
		}

		public function ga_code()
		{
		...
                }

	}
```
Konstruktor třídy je pasivní - pouze nastavuje proměnné, nepouštíme v něm hooky. Jejich volání pak se pak děje v metodě init(). Je to proto, abychom mohli používat funkce z helperu bez znovuspuštění hooků. Lze to řešit například singletonem, ale takto je to dostatečně jednoduché a funkční.