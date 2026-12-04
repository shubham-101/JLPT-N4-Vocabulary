# Deploying to Vercel

The folder is ready as a static Vercel site: `index.html`, `vercel.json`, all HTML pages and the audio folders are included. All asset paths are relative.

## Current temporary deployment

- URL: https://flying-orion-u6otr29.tmp.now
- Expires in 60 minutes.
- Claim it to keep it: https://vercel.com/claim-deployment?code=a00c8c9b-de11-461d-9a4f-fce6c80610cc

## Make it permanent

1. Log in once:

   ```
   vercel login
   ```

2. Deploy from this folder:

   ```
   cd "S:\Things that I try to make money\Adhoc"
   vercel deploy --prod
   ```

   Or connect the folder to a GitHub repository and import it in the Vercel dashboard for automatic redeploys.

## Notes

- `vercel.json` enables clean URLs (`/quiz` instead of `/quiz.html`) and long-term caching for the MP3 files.
- The site is about 48 MB (916 files), mostly the 891 example-sentence audio files in `quiz_audio/`.
- Browser localStorage (excluded words, favourites, SRS, progress) works properly over https; it was unreliable only when opening the files directly with `file://`.
