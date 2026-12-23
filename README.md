# Python mini projects

Small Python scripts I wrote while learning the language: terminal games, web scraping and
file handling. Each one runs on its own.

## Games and terminal programs

These need nothing but Python.

| Folder | What it does |
| --- | --- |
| [`BlackJack`](BlackJack/) | Blackjack against the computer |
| [`calculator`](calculator/) | A calculator that can carry on from the last answer |
| [`coffee_machine_program_requirements`](coffee_machine_program_requirements/) | A coffee machine that takes coins and runs out of ingredients |
| [`higher_or_lower`](higher_or_lower/) | Guess which account has more followers |
| [`number_guess_game`](number_guess_game/) | Guess a number from 1 to 100. It prints the answer at the start |

Run a script from inside its own folder:

```bash
cd BlackJack
python BlackJack.py
```

## Automation

These are in [`automation_folder`](automation_folder/).

| Script | What it does | Needs |
| --- | --- | --- |
| `Browser_Automation_and_Web_Scraping/Scapre_Currency.py` | Reads an exchange rate from a web page | `requests`, `beautifulsoup4` |
| `Browser_Automation_and_Web_Scraping/Flask_Own_API.py` | Serves those exchange rates as a small API | `flask`, `requests`, `beautifulsoup4` |
| `Browser_Automation_and_Web_Scraping/Scape_Simple_Text.py` | Saves a changing number from a web page every few seconds | `selenium`, Chrome, Python 3.12+ |
| `Browser_Automation_and_Web_Scraping/api.py` | Saves a weather forecast to a file | `requests`, and your own OpenWeather key in place of `'api_key'` on line 3 |
| `Browser_Automation_and_Web_Scraping/main.py` | Checks a sentence with the LanguageTool API | `requests` |
| `Right_Move_Scraper/app.py` | Opens Rightmove and searches a location | `selenium`, Chrome |
| `Computer_Files_and_Folders/main.py` | Finds files with a word in their name | Nothing |
| `Computer_Files_and_Folders/Destroy_Files_Forever.py` | Empties, then deletes, every `.txt` file in a folder called `destination`, inside the folder you run it from | Nothing |

Install what the scraping scripts use:

```bash
pip install requests beautifulsoup4 selenium flask
```

The scrapers depend on how each website looked in August and September 2025, so some have
stopped working. When last checked in December 2026, `Scape_Simple_Text.py` and
`Right_Move_Scraper/app.py` both failed.
