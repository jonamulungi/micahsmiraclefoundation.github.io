# Micah's Miracle Foundation website

A static website: no build step and no database.

## Files

- `index.html`: the page that loads the site
- `assets/site.js`: page content and behaviour (compiled)
- `assets/site.css`: styles
- `img/`: logo, photos and team portraits

## View it on a computer

From this folder, run `python3 -m http.server 8000`, then open http://localhost:8000

Opening `index.html` by double-clicking will not work, because browsers block the script when it is not served.

## Put it on hosting

Upload everything in this repository except `README.md` to the hosting's web folder (`public_html` on cPanel).

## Not connected yet

The donation, contact, volunteer and job application forms do not send or charge anything. They ask visitors to email info@micahsmiraclefoundation.org or call the foundation.
