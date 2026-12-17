# Kako Pandocom pretvoriti Markdown datoteku u HTML.

## Cilj
Pretvoriti bilo koju Markdown datoteku u HTML oblik.

## Preduvjeti
- Preuzet Visual Studio Code
- Preuzeta valjana verzija Pandoca
- Odabran Git Bash kao standardni terminal
 
## Koraci
1. Otvori Visual Studio Code
 
2. U gornjem lijevom kutu klikni na Terminal

3. U padajućem izborniku odaberi New Terminal
   
4. U terminalu upišite naredbu:

    ```bash
    pandoc ime-datoteke.md -o ime-nove-datoteke.html
    ```

5. Provjeri je li se u radnoj mapi stvorila nova datoteka sa nastavkom html
   
## Očekivani rezultat
Stvorena nova datoteka sa nastavkom html, sa istim sadržajem kao u Markdown datoteci samo u html obliku.