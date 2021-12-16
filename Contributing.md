## Mac OS X

### Dependencies

#### Git

Install git simply by typing `git` in a Terminal window. If you have it, you will run it. If you don't, OS X will prompt you to install Xcode, which includes git.

#### Homebrew

```
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

#### Nodejs & yarn

```
brew install node@14 yarn
brew link --overwrite node@14
```

#### Docker

```
brew install --cask docker
```

#### Utilities

```
brew install md5sha1sum jq
```