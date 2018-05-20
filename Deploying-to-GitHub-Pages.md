The [Github Pages](http://pages.github.com/) feature is an excellent way to share codox documentation with your users. 

The following assumes that your [`:output-path`](https://github.com/weavejester/codox#output-files) is the default `target/doc`.

1. Add `target/doc` to your project's `.gitignore` file.
  - `/target` should be there by default in a `lein` project 
2. Inside your project directory, run the following commands:

```bash
rm -rf target/doc && mkdir target/doc
git clone git@github.com:<user-name>/<project-name>.git target/doc
cd target/doc
git symbolic-ref HEAD refs/heads/gh-pages
rm .git/index
git clean -fdx
cd ../..
```

3. Build your documentation with `lein codox`.
4. To publish your docs to Github Pages, run the following commands:

```bash
cd target/doc
git checkout gh-pages # To be sure you're on the right branch
git add .
git commit -am "new documentation push."
git push -f -u origin gh-pages
cd ../..
```

That's it! Your documentation should appear within minutes at `http://<user-name>.github.io/<project-name>`.