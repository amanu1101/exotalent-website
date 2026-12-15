# exotalent-website

Source for [www.exotalentafrica.com](https://www.exotalentafrica.com), hosted on cPanel.

## Structure

```
public_html/        Everything in here is copied to the live site
  index.html
  assets/css/
  assets/js/
  assets/images/
.cpanel.yml         Deploy instructions for cPanel Git Version Control
```

## Deploying (manual)

1. Push changes to `main` on GitHub.
2. In cPanel, open **Git Version Control**, choose this repository, then **Manage → Pull or Deploy**.
3. Click **Update from Remote**, then **Deploy HEAD Commit**.

cPanel runs `.cpanel.yml`, which copies `public_html/` into the account's live `public_html` folder.
Before the first deploy, set `CPANEL_USER` in `.cpanel.yml` to your cPanel username.
