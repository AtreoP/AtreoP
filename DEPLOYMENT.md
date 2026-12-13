# Deploying the portfolio

This is a plain HTML, CSS, and JavaScript site. There is no package install or build step: the deployable files are `index.html`, `styles.css`, `script.js`, and `favicon.svg`.

## Preview locally

From the repository root, run:

```sh
python -m http.server 8000
```

Then open `http://localhost:8000`.

## Host it anywhere

- **GitHub Pages:** After merging the site files, open the repository's **Settings → Pages**, choose **Deploy from a branch**, then select `main` and `/(root)`.
- **Netlify or Vercel:** Import the repository and use the repository root as the static output. Leave the build command empty.
- **AWS (S3 + CloudFront):** Use an S3 bucket as a private origin, keep S3 Block Public Access enabled, and give CloudFront access through Origin Access Control (OAC). Set CloudFront's default root object to `index.html` and redirect viewers to HTTPS. Upload the site files to the bucket root. For example, from the repository root:

  ```sh
  aws s3 sync . s3://YOUR_BUCKET_NAME --exclude ".git/*" --exclude ".github/*" --exclude "*.md"
  ```

  The command updates uploaded files without deleting other objects in the bucket. Use a dedicated bucket for the site. AWS recommends CloudFront with OAC for a secure S3 static site; S3 website endpoints do not serve HTTPS directly. See [AWS's secure static website guide](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/getting-started-secure-static-website-cloudformation-template.html) and [S3 website hosting documentation](https://docs.aws.amazon.com/AmazonS3/latest/userguide/WebsiteHosting.html).

For GitHub Pages branch publishing, see [GitHub's publishing-source guide](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site).

## Updating content

Edit the project cards and experience in `index.html`; adjust colors, spacing, and responsive layouts in `styles.css`. The small `script.js` file only handles the mobile menu, reveal-on-scroll effects, and current year.
