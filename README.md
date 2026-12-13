# TrellisLDP.org website

A website for [www.trellisldp.org](https://www.trellisldp.org), using [Jekyll](https://jekyllrb.com/docs/home/) as a static site generator.

The Ruby version is set in `.ruby-version`. Install the dependencies with:

    bundle install

While developing the site, this command is useful:

    bundle exec jekyll serve --livereload

To build the site, use this command:

    bundle exec jekyll build

which places all of the site content in the `_site` directory. To check the generated site for broken links:

    bundle exec htmlproofer ./_site

Pushes to `main` are built, tested and deployed to S3 by GitHub Actions.
