# Sudan Summative Quarto Website

This is a Quarto website project for a Sudan Summative assignment. It is ready to publish with GitHub Pages using GitHub Actions.

## How to use

1. Create a new GitHub repository.
2. Upload all files and folders from this project into the repository.
3. In GitHub, go to **Settings → Pages**.
4. Under **Build and deployment**, choose **GitHub Actions**.
5. Push or upload the files.
6. GitHub Actions will automatically render the Quarto website and publish it.

## Optional local preview

If Quarto is installed on your computer, run:

```bash
quarto preview
```

To render the site locally:

```bash
quarto render
```

## Important edit

In `_quarto.yml`, replace:

```yaml
site-url: "https://YOUR-USERNAME.github.io/YOUR-REPOSITORY/"
```

with your real GitHub Pages URL after you create the repository.
