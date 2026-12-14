# People-Mint Invoice Generator — Company Handover Guide

## A. Project overview

This is the existing People-Mint invoice website. It runs as a static website: a web browser opens the HTML, CSS and JavaScript files directly. There is no application server, database, sign-in or installation/build step for routine use.

The website lets an employee enter customer and service details, preview an invoice, save up to 50 invoices in that browser, and use the browser's print dialog to save the invoice as a PDF. Saved invoices stay in that browser on that computer; they do not sync to other employees.

Invoice numbers are generated in the browser, not by a shared company counter. The starter number can repeat when the page is opened again, and the suggested number for a new invoice is not guaranteed unique across employees. Confirm the company's numbering process before issuing invoices; a repeated number can replace a saved invoice with the same number in that browser.

The website does not calculate GST or add tax. GST fields are displayed as information only. Confirm invoice wording and tax treatment with the company's accountant.

## B. Important files and folders

| File or folder | What it is for |
| --- | --- |
| `config.js` | The one file for routine company name, contact, address, registration, signatory, bank and image-path changes. |
| `index.html` | The page structure and the invoice fields. Do not edit it for ordinary company-detail changes. |
| `styles.css` | Website appearance, mobile layout and print/PDF layout. |
| `script.js` | Invoice dates, numbering, preview, amount totals, browser saving and print button. Do not edit it for ordinary changes. |
| `assets/people-mint-logo.png.jpeg` | The current company logo. Keep this exact file name and extension when replacing it. |
| `README.md` | This handover guide. |
| `.github/workflows/pages.yml` | A GitHub Pages deployment workflow. It is separate from Vercel; do not edit it for company-detail changes. |
| `.gitignore` | Local ignore rules. It currently exists in the working folder but is not yet tracked in GitHub; see the one-time setup note below. |
| `.vercelignore` and `.vercel/` | Local Vercel-related files. `.vercel/` contains project-link metadata; do not upload its contents or edit it for routine changes. |
| `dist/`, `supabase/` | Untracked generated/leftover files from a separate employee-login app experiment. The built `dist/` bundle includes Supabase auth code and a publishable client key; it is not loaded by the current root `index.html`. Do not upload, deploy, edit or delete these files without the project owner's approval and a separate review. |
| `node_modules/` | Locally installed development packages. The current static website does not need these to run. Do not upload this folder. |
| `.env.local` | A local Vercel token file. Never upload, publish or paste this file or its contents. |

There is no `package.json` or build command in the active static website. For ordinary changes, edit `config.js` and let the existing deployment setup publish the files.

## C. How to make a routine company information change

Use these steps for an approved routine text change. Company details are in **`config.js`** in the top level of the repository (the same folder as `index.html`).

1. Open the company's existing GitHub repository in a web browser. Confirm that it is the correct repository and use the production branch confirmed by the project owner.
2. Select `config.js`, then select the pencil (**Edit this file**) button.
3. Find the numbered section for the detail you need to change.
4. Replace only the text between the double quotation marks. Do not change the property name, quotation marks, commas, or any other setting. The comments beside each setting explain what it changes.
5. Review the changes shown by GitHub. Select **Commit changes...**.
6. Enter a short description in the commit message box, such as `Update company contact details`. Confirm the correct branch is selected. If the repository requires review or a pull request, follow that process rather than bypassing it.
7. Select **Commit changes** to save. If this is the production branch, the commit may start a deployment. Follow the post-update testing checklist in section F.

The sections in `config.js` are:

1. **Company name and contact details** — `name`, `legalName`, `tagline`, `phone`, `email`.
2. **Company address** — `address`, `city`.
3. **GST and other registration details** — `gstin`, `pan`, `msme`, `stateCode`, `lut`.
4. **Authorised signatory** — `signatoryName`, `signatoryDesignation`.
5. **Bank and payment details** — `beneficiaryName`, `bankName`, `bankBranch`, `bankAccount`, `bankIfsc`.
6. **Replaceable images** — `logoPath`, `stampImage`.

For example, to change the contact email, find the `email` line and replace only its quoted text with the verified company email. Do not copy example details from another document. Keep existing details unless the company has confirmed the replacement. The company display name (`name`) and the legal invoice name (`legalName`) can be different; confirm which one should appear in each place.

The signatory name is currently the existing displayed placeholder. Enter the approved person's name in `signatoryName`; enter their role in `signatoryDesignation`. The role line is hidden if it is blank.

Blank registration fields appear as a dash on the invoice. Do not guess GST, PAN, state-code, LUT or payment details.

## D. Replace the logo or add an image

### Replace the current logo

1. Prepare the approved company logo as a JPEG image.
2. In GitHub, open the `assets` folder and upload the new image using the exact existing name: **`people-mint-logo.png.jpeg`**.
3. Keep the file name and extension exactly the same. The name is unusual, but changing it without also changing `logoPath` in `config.js` will make the logo disappear.
4. Commit the image change. After deployment, check the website and an invoice preview.

If you prefer a different file name, upload the image into `assets/` and change `logoPath` in `config.js` to match the exact folder and file name, including its extension. Make sure the file's actual image format matches its extension.

### Optional stamp or signature image

Upload the approved image into `assets/`, then enter its path in `stampImage` in `config.js` (for example, `assets/company-stamp.png`). Leave `stampImage` blank if no stamp/signature image should appear. Keep image files in `assets/` and verify the invoice preview after changing the path.

## E. Update the existing live website through GitHub and Vercel

This procedure keeps the existing website address; it does not create or change a domain.

### One-time check by the project owner

**The production deployment settings have not yet been verified.** The local folder has Vercel project metadata, but that alone does **not** prove which GitHub repository, production branch, or domain is connected to the live website. Before relying on automatic updates, the project owner should:

1. Sign in to the company's Vercel account and open the existing People-Mint project.
2. In **Settings → Git**, confirm that it is connected to this GitHub repository and that the production branch is the branch the company uses (the current working copy is on `main`).
3. In **Deployments**, confirm that automatic production deployments from that branch are enabled.
4. Confirm the existing production domain is listed for this project. Do not change domain settings during a routine update.
5. Ask the repository owner whether GitHub Pages is also enabled. This repository contains a separate Pages workflow; do not change it as part of ordinary invoice updates.

If any of these settings are unclear, ask the company's GitHub/Vercel administrator before committing to the production branch. Do not create a new Vercel project or change the domain to make a routine update.

**GitHub Pages and Vercel are separate deployment systems.** A successful deployment on one does not confirm that the other is configured or up to date. If both are enabled, check each one separately.

### Routine update using GitHub's website

1. Open the confirmed repository on GitHub and select the production branch shown in Vercel.
2. Edit `config.js` or upload the approved replacement image as described above.
3. Review the change. Do not upload `.env.local`, `.vercel/`, `node_modules/`, `dist/` or `supabase/`.
4. Commit the change to the confirmed production branch only when it is ready to go live. A commit to that branch should start the existing Vercel deployment if automatic deployments are configured.
5. Open the Vercel project's **Deployments** page. Wait for the new deployment to show **Ready**. If it says **Error**, open the deployment log and ask the project owner or administrator for help; do not change build settings at random.
6. Use the existing production domain shown in Vercel. Do not use a preview deployment link as the company's permanent website address.

### One-time Git ignore setup

The current working folder contains a `.gitignore`, but Git reports it as untracked. It therefore is not yet protecting the GitHub repository. The repository owner should create/commit a `.gitignore` in the repository root with these entries before uploading files from a computer:

```text
.env*
.vercel
.git
dist
node_modules
supabase
```

This does not make frontend company details private. It prevents local token/configuration files and generated folders from being added accidentally.

## F. Post-update testing checklist

1. Check the deployment service the company uses: in Vercel, confirm the latest production deployment says **Ready**; for GitHub Pages, confirm its workflow completed successfully. If both are enabled, check both.
2. Open the company's existing website address (for example, use the saved company bookmark). Do not replace it with a preview URL.
3. Refresh the page. If you still see old details, do a hard refresh: **Ctrl+Shift+R** on Windows.
4. Check the company name, contact details, registration fields, signatory and payment details in the invoice preview.
5. Check that the logo loads. If a stamp image was configured, check that too.
6. Enter test customer/service details and verify the invoice preview. Use test information, not a real customer's personal information.
7. Check the total: it should remain the service amount plus other charges. No GST is calculated or added.
8. Select **Download PDF**, then choose **Save as PDF** in the browser's print dialog. Confirm the invoice looks right and fits the intended page. Turn off browser headers/footers if they are unwanted.

Do not issue an invoice until the company has verified the legal, registration and payment details.

## G. Troubleshooting

- **The old details still appear:** confirm the edit was committed to the production branch, the Vercel deployment completed successfully, then hard-refresh the existing website. Check the deployed `config.js` for the expected values.
- **Vercel shows a failed deployment:** open that deployment's log and share the error with the project owner/Vercel administrator. Confirm the existing project and Git connection; do not create a new project or change the website domain.
- **The logo or stamp is missing:** check the file is in `assets/`, its spelling/capitalisation and extension match `logoPath`/`stampImage`, and the image upload was committed.
- **The page looks wrong after a change:** review the changed lines in `config.js`. A missing quote or comma can stop JavaScript from loading. Restore the last correct value through GitHub's file history or ask the repository owner for help.
- **A PDF is split or cut off:** check the print preview, paper size, scaling and margins in the browser. Ask the project owner before changing `styles.css`.
- **Saved invoices are missing on another computer:** this is expected. Saved invoices are kept only in the browser where they were created; there is no shared storage or backup.

## H. Privacy and important warnings

- This is a static website with no sign-in or access control. Do not rely on a private GitHub repository to keep a deployed static website private.
- Anything in `config.js`, HTML, JavaScript, CSS, or an image delivered to the browser can be inspected by website visitors. That includes company contact details, registration details, bank/payment information, the logo and any stamp/signature image. The values currently in the working copy will be visible if that version is deployed. The exact values on the live website have not been verified here.
- The project owner should get company approval before publishing bank details or a signature/stamp. If they must not be public, remove them from the public invoice configuration and arrange an approved private invoicing process instead. Do not try to hide them with front-end JavaScript.
- The local `.env.local` file contains a Vercel token. Never add it to GitHub or share its contents. If it was ever committed or shared, ask the Vercel administrator to revoke/rotate it.
- The unused `dist/` bundle contains a Supabase publishable key, which is intended for browser use rather than being a service-role secret. It still requires correct Supabase access policies. Keep this unused app out of the invoice website deployment unless the project owner separately approves and reviews it.
- Customer invoice information saved in browser storage stays on that computer/browser. It is not a secure company archive and is not shared with colleagues.
- For routine company edits, use `config.js` and the approved image file only. Do not edit `script.js`, `index.html`, `styles.css`, deployment workflows, Vercel project files, or generated folders unless the project owner/developer asks you to.
- Do not delete `dist/`, `supabase/`, `.vercel/`, `node_modules/` or workflow files as part of the handover. Their ownership/use should be confirmed by the project owner first.
