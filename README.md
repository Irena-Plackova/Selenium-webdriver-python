# Selenium WebDriver – Python

Sbírka výukových scénářů automatizovaného webového testování pomocí Selenium WebDriver a Pythonu. Obsahuje samostatná cvičení a postupně rozpracované ukázky.

> **Kde začít**  
> [Spuštění prohlížeče](examples/basics/browser_start.py) → [navigace](examples/basics/browser_navigation.py). Projdi příkazy v pořadí, v jakém je prohlížeč provede.

## Přehled testovaných oblastí

| Oblast | Co obsahují původní scénáře |
| --- | --- |
| Navigace prohlížeče | Otevření stránky, kontrola titulku a URL, přechod zpět a vpřed, obnovení stránky. |
| Lokátory | Práce s XPath, CSS selektory, ID, názvem prvku a textem odkazu. |
| Formuláře | Vyplnění polí, checkboxy, výběr hodnoty v seznamu, odeslání a kontrola potvrzovací hlášky. |
| Přihlašovací formulář | Interakce s přihlašovacími poli, volbou uživatelského režimu a výběrovým seznamem. |
| Obnova hesla | Ukázka práce s formulářem pro obnovu hesla, bez uložených přístupových údajů. |
| Ovládací prvky | Výběr checkboxu a ověření jeho stavu. |
| Čekání | Implicitní a explicitní čekání na prvky a zobrazení výsledné hlášky. |
| Nákupní košík | Vyhledání položek, ověření jejich počtu, přidání do košíku a práce se slevovým kódem. |

## Uspořádání projektu

- [examples/basics](examples/basics/) – základy WebDriveru a navigace
- [examples/locators](examples/locators/) – lokátory a ovládací prvky
- [examples/forms](examples/forms/) – formuláře a přihlášení
- [examples/waits](examples/waits/) – čekání a interakce s košíkem
- [examples/drafts](examples/drafts/) – nedokončené ukázky akcí, oken a rámců
- [assets](assets/) – původní screenshot

## Technologie

Python · Selenium WebDriver · XPath · CSS selektory

## Stav

Jde o archiv vlastních praktických cvičení. Všechny původní scénáře včetně nedokončených ukázek jsou zachovány. Projekt nemá nastavené automatické spouštění testů. Přihlašovací údaje nejsou součástí aktuálních skriptů.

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
