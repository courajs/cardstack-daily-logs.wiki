There's some weirdness of the docker image build, because he's doing stuff with a git submodule in the app repo.
- Crashes when trying to resolve devDependencies of sub-packages. Either let devDeps fail, or only crawl them at top level.

- Fix failing test & merge PR
