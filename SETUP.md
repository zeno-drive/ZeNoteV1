# Set up ZeNote
1. Create a Google Sheet. Open Extensions → Apps Script, replace the code with `Code.gs`, and save.
2. Project Settings → Script Properties: add `KEY` with a long random value.
3. Deploy → New deployment → Web app. Execute as **Me**, access **Anyone**. Approve, then copy the `/exec` URL.
4. On GitHub, create a public repository and upload every file in this folder except `Code.gs`. Settings → Pages → Deploy from a branch → `main`.
5. Open the site, go to Settings, enter the URL and key, and press **Save settings**. Press it once more to write your starting targets to the sheet.
6. Phone: open the site, do step 5, then "Add to Home screen".

After editing `Code.gs` later: Deploy → Manage deployments → edit → New version.
