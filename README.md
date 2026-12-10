# Static Website on AWS S3 with GitHub Actions

A static website hosted on Amazon S3 that deploys itself automatically. Every push to the `main` branch triggers a GitHub Actions workflow that syncs the `site/` folder to an S3 bucket.

> The live site is not publicly shared. The focus of this project is the deployment pipeline. Run the site locally using the steps below.

## How it works

```
Edit in VS Code
      ↓ git push
GitHub repository (main)
      ↓ triggers
GitHub Actions workflow
      ↓ authenticates with GitHub Secrets
Amazon S3 bucket (static website hosting)
```

## Project structure

```
.
├── .github/
│   └── workflows/
│       └── deploy.yml    # CI/CD pipeline
├── site/
│   ├── index.html        # Home page
│   ├── 404.html          # Custom error page
│   └── styles.css        # Styling (light and dark mode)
└── README.md
```

## Tech used

| Tool | Purpose |
|---|---|
| Amazon S3 | Stores the files and serves them as a static website |
| AWS IAM | A deploy user limited to one bucket (least privilege) |
| GitHub Actions | Runs the deployment on every push to `main` |
| GitHub Secrets | Stores the AWS credentials so they never appear in the code |

## How the deployment works

The workflow in `.github/workflows/deploy.yml`:

1. Checks out the repository
2. Authenticates to AWS using credentials stored in GitHub Secrets
3. Runs `aws s3 sync ./site s3://<bucket> --delete` to upload changes

Repository secrets required:

- `AWS_ACCESS_KEY_ID`
- `AWS_SECRET_ACCESS_KEY`
- `S3_BUCKET`

## Run locally

No build step is needed. Either:

- Open `site/index.html` directly in your browser, or
- Use the **Live Server** extension in VS Code, or
- Run a local server from the `site/` folder:
  ```bash
  cd site
  python -m http.server 8000
  ```
  Then open `http://localhost:8000`.

## What I learned

- Hosting a static website on S3 (bucket policies, public access, website hosting)
- Writing least-privilege IAM policies and creating a limited deploy user
- Storing credentials safely with GitHub Secrets
- Building a CI/CD pipeline with GitHub Actions
- Debugging real issues: YAML indentation errors, browser caching, and CSS dark-mode overrides

## Limitations

- S3 website endpoints serve **HTTP only** (no HTTPS).
- The deploy user uses a long-lived access key. OIDC with an IAM role would be more secure but required an account upgrade.
- No CDN or custom domain.

## Planned next steps

- [ ] Add CloudFront for HTTPS and faster delivery
- [ ] Register a custom domain and manage DNS with Route 53
- [ ] Switch GitHub Actions authentication from access keys to OIDC
- [ ] Add cache invalidation to the workflow

## Cleanup

To avoid leaving resources exposed when the project is finished:

1. Empty and delete the S3 bucket
2. Delete the `github-deployer` IAM user and its access key
3. Delete any unused CLI access keys