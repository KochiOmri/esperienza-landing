# Esperienza — Free Version

Single-page landing page for Italian experiences, using **Web3Forms** for contact handling.  
Total cost: **€0/month**.

## Stack

| Layer        | Tool                          | Cost  |
|------------- |-------------------------------|-------|
| Hosting      | Netlify Free / GitHub Pages   | Free  |
| Forms        | Web3Forms                     | Free  |
| Domain (opt) | Any registrar                 | ~€12/yr |

## Setup

### 1. Get a Web3Forms access key

1. Go to [web3forms.com](https://web3forms.com)
2. Enter the email address that should receive inquiries
3. You'll get an **access key** (a UUID string)
4. Open `index.html` and replace `YOUR_ACCESS_KEY` with your key:
   ```html
   <input type="hidden" name="access_key" value="paste-your-key-here">
   ```

### 2. Deploy to Netlify (recommended)

1. Push this folder to a GitHub/GitLab repo, or drag-and-drop it at [app.netlify.com/drop](https://app.netlify.com/drop)
2. Netlify auto-detects it as a static site — no build step needed
3. Your site is live at `your-site.netlify.app`

### 3. Custom domain (optional)

1. In Netlify dashboard → **Domain settings** → **Add custom domain**
2. Point your domain's DNS to Netlify (they provide the records)
3. SSL is provisioned automatically

## Customization

- **Experiences**: edit the cards in `index.html` and the `<select>` options in the form
- **Hero image**: replace the Unsplash URL in `.hero` background (CSS) or host your own
- **Colors**: all colors are CSS variables at the top of `style.css`
- **Fonts**: swap the Google Fonts link in `<head>` and update `--font-display` / `--font-body`

## Files

```
experiences-free/
├── index.html    ← single-page site + form + inline JS
├── style.css     ← all styles
└── README.md
```
