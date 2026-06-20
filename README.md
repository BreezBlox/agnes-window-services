# Agnes Window Services

Static landing page for `agneswindowservices.com`. There is no build step and no package manager.

## Required details before launch

Confirm these with the business owner and update `index.html`:

- Exact public business name
- Phone number and business email
- Confirmed service area
- Confirmed services (including whether screens, tracks, hard-water removal, high windows, or commercial work are offered)
- Whether the business is insured, only if that claim will appear on the site
- Privacy/contact-form wording required by the owner

The current service cards are draft scope, not a promise that every listed service is offered.

## Recommended ownership setup

The business owner should create and control:

1. A GitHub account and a private or public repository for this site
2. A Netlify account connected to that repository
3. The domain registrar account for `agneswindowservices.com`
4. The email address that receives form notifications

Rob can be added as a collaborator after those accounts exist. This keeps the site separate and transferable.

## Deploy to Netlify

1. Push this folder to the owner's GitHub repository.
2. In Netlify, choose **Add new project → Import an existing project**.
3. Select the repository. Netlify should detect the included `netlify.toml`.
4. Deploy with the publish directory set to `.` and no build command.
5. Add `agneswindowservices.com` under **Domain management** and follow Netlify's DNS instructions.
6. In **Forms**, confirm that the `quote-request` form is detected and set notification emails for the owner.
7. Submit a real test request after DNS is live and confirm it reaches the owner.

## Local preview

From this directory:

```powershell
python -m http.server 4173
```

Then open `http://localhost:4173`.
