# Selenium WebDriver – Python

Výukové příklady automatizace webového prohlížeče v Pythonu s knihovnou Selenium. Projekt zachovává původní praktická cvičení z webového testování a poznámky z učení.

## Struktura

| Složka | Obsah |
| --- | --- |
| [examples/basics](examples/basics/) | Spuštění a navigace prohlížeče, základní metody WebDriveru. |
| [examples/locators](examples/locators/) | CSS selektory, XPath, formuláře, checkboxy a ovládací prvky. |
| [examples/forms](examples/forms/) | Přihlášení, výběr v dropdownu a cvičení obnovy hesla. |
| [examples/waits](examples/waits/) | Čekání, explicitní a implicitní wait, košík v tréninkové aplikaci. |
| [examples/drafts](examples/drafts/) | Původní nedokončené příklady akcí, oken a rámců. |
| [assets](assets/) | Původní screenshot. |

## Příprava prostředí

Vyžaduje Python 3, nainstalovaný Chrome a kompatibilní WebDriver.

```bash
python -m venv .venv
python -m pip install -r requirements.txt
```

Příkazy spouštějte z kořenové složky repozitáře po aktivaci virtuálního prostředí (`.venv`).

```bash
python examples/basics/browser_navigation.py
python examples/locators/ui_controls.py
```

Jednotlivé příklady jsou samostatné skripty, nikoli ucelený pytest framework. Některé původní lekce zůstávají rozpracované, včetně prázdného souboru s příkladem rámců.

## Testovací účty

Přihlašovací příklady používají lokální proměnné prostředí:

| Proměnná | Význam |
| --- | --- |
| `SELENIUM_DEMO_USERNAME` | Vyhrazené přihlašovací jméno pro výukový formulář. |
| `SELENIUM_DEMO_PASSWORD` | Heslo vyhrazeného testovacího účtu. |
| `SELENIUM_RESET_EMAIL` | E-mail vlastního testovacího účtu pro obnovu hesla. |
| `SELENIUM_RESET_PASSWORD` | Testovací nové heslo zadané při obnově hesla. |

Tyto proměnné nastavte pouze lokálně. Obnovu hesla spusťte výhradně v odděleném testovacím prostředí, kde máte oprávnění změnit daný účet. Necommitujte přístupové údaje do Gitu.

## Kontrola projektu

GitHub Actions provádí pouze kontrolu syntaxe Pythonu; neotevírá webový prohlížeč a neprovádí přihlášení ani změny účtů. Živé scénáře mohou záviset na změnách výukové aplikace a zde nebyly spuštěny.

## Zachované původní soubory

| Původní název | Nová cesta |
| --- | --- |
| `Spuštění testů v prohlížečích on basic Webdriver methodsGit.py` | `examples/basics/browser_navigation.py` |
| `demoBrowser1Git.py` | `examples/basics/browser_start.py` |
| `MiscellanousGit.py` | `examples/basics/browser_miscellaneous.py` |
| `CSS Selektor a lokátorů jmenGit .py` | `examples/locators/css_selectors_and_form.py` |
| `UIcontrolGit.py` | `examples/locators/ui_controls.py` |
| `exercise2Git.py` | `examples/forms/login_and_dropdown.py` |
| `extrahování textu z webové stránky,change pasword.Git.py` | `examples/forms/password_reset.py` |
| `waitDemo22Git.py` | `examples/waits/shopping_cart.py` |
| `waitDemo implicitly_waitGit.py` | `examples/waits/implicit_wait.py` |
| `EplicitWaitDemoGit.py` | `examples/waits/explicit_wait.py` |
| `actionsDemo2Git.py` | `examples/drafts/actions_demo.py` |
| `childWindowGit.py` | `examples/drafts/child_window.py` |
| `frames demo, rámeček Git.py` | `examples/drafts/frames_demo.py` |
| `screen.png` | `assets/screen.png` |

Pokud byly dříve zveřejněny skutečné přístupové údaje, změňte nebo zneplatněte je. Původní historie Git zůstává zachována.
