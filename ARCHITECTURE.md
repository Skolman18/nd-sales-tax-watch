# Architecture

| File | What it does |
| --- | --- |
| `index.html` | The page and the five guides |
| `data.js` | Every rate, code, tax cap, date and source |
| `app.js` | Changes list, filters, countdown, rate search |
| `styles.css`, `fonts/` | The look |
| `CNAME` | The web address |

The page switches to the next quarter's rates by itself on the day they start. The Sales Tax Ledger and the site's Tax Check keep their own copies of the rates, so a change here doesn't reach them.
