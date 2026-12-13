# Screenshot Guide

Create a folder inside `screenshots/` for each challenge. Name the folder after the challenge. Name each file with a number and short description.

## Example

```
screenshots/
  sql-injection/
    01-login-page.png
    02-payload-sent.png
    03-admin-dashboard.png
    04-flag-found.png
  xss-reflected/
    01-input-field.png
    02-alert-popup.png
```

## Referencing in write-ups

```markdown
![Login page](../screenshots/sql-injection/01-login-page.png)
![Flag found](../screenshots/sql-injection/04-flag-found.png)
```

## Tips

Capture the full browser or terminal window. Partial crops lose context. Include the URL bar for web challenges. Include timestamps in terminal captures. Take a before and after for every exploit. Save as PNG, not JPEG.
