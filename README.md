# Cole Group website

Source for https://cole-group.github.io. GitHub rebuilds the site a minute or two
after each change to the `main` branch. You can edit files in the browser: open the
file on GitHub, click the pencil, then commit.

| To change | Edit |
|---|---|
| News | `_data/news.yml` |
| Publications | `_data/publications.yml` |
| Current members | `_data/people.yml`, photo in `assets/img/people/` (square) |
| Daniel's CV | replace `assets/CV-cole-2page.pdf`, keeping the same file name |
| Alumni | `_data/alumni.yml` |
| Software | `_data/software.yml` |
| Vacancies and banner | `_data/vacancies.yml` |
| Research text and funding | `research.html` |
| Movies | add `name.mp4` and a still `name.jpg` to `assets/movies/`, then put `{% include movie.html file="name" alt="What it shows" %}` in the page. Keep each under about 5 MB |
| A longer post | add a file to `_posts/` (copy an existing one) |

The notes at the top of each `_data` file explain its fields. Spacing matters in
these files: copy an existing entry and change the text. Put text containing a colon
in quotes.

Colours and layout are in `assets/css/style.css`.
