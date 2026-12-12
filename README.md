# My Cookbook

A simple recipe site powered by Jekyll + GitHub Pages. Each recipe is a Markdown file in `_recipes/`.

## Put it online (one time)

1. Create a new GitHub repo (e.g. `cookbook`). Name it `<your-username>.github.io` if you want the site at the root of that address.
2. Upload everything in this folder to the repo (or `git push` it).
3. If the repo is NOT named `<username>.github.io`, open `_config.yml` and set `baseurl: "/cookbook"` (your repo name).
4. On GitHub: **Settings -> Pages -> Build and deployment -> Deploy from a branch**, choose `main` and `/ (root)`, then Save.
5. After a minute or two the site is live at `https://<username>.github.io/<repo>/`.

## Add a recipe

1. Copy `_recipes/_template.md.txt` to `_recipes/my-recipe-name.md` (the filename becomes the URL).
2. Fill in the title, serves, time, tags and steps.
3. Commit and push. The site rebuilds automatically.

## Preview locally (optional)

```
bundle install
bundle exec jekyll serve
```
Then open http://localhost:4000
