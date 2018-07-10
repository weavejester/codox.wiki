The [Github Pages](http://pages.github.com/) feature is an excellent way to share codox documentation with your users. 

1. Set the [`:output-path`](https://github.com/weavejester/codox#output-files) in your project file to `"codox"`
2. Add `/codox` to your project's `.gitignore` file.
3. Inside your project directory, run the following commands:

```bash
rm -rf codox && mkdir codox
git clone git@github.com:<user-name>/<project-name>.git codox
cd codox
git symbolic-ref HEAD refs/heads/gh-pages
rm .git/index
git clean -fdx
cd ../..
```

4. Build your documentation with `lein codox`.
5. To publish your docs to Github Pages, run the following commands:

```bash
cd codox
git checkout gh-pages # To be sure you're on the right branch
git add .
git commit -am "new documentation push."
git push -u origin gh-pages
cd ../..
```

That's it! Your documentation should appear within minutes at `http://<user-name>.github.io/<project-name>`.