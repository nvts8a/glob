# glob

Static event website. There is no backend: it is information and graphics only.

## Hosting

The site is served from an AWS S3 bucket with static website hosting enabled.
`index.html` is the entry point, and it references the other site assets
(CSS, JS, images) by relative path.

## Deploy

```sh
aws s3 sync . s3://<bucket-name> --exclude ".git/*" --exclude "README.md" --exclude ".gitignore"
```
