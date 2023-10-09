pyenv is a wonderful tool for managing and switching between multiple Python versions.

### Install dependencies
```
sudo apt-get install -y make build-essential libssl-dev zlib1g-dev \
libbz2-dev libreadline-dev libsqlite3-dev wget curl llvm libncurses5-dev \
libncursesw5-dev xz-utils tk-dev libffi-dev liblzma-dev python-openssl
```
### Install pyenv
```
curl https://pyenv.run | bash
```
then you will get a message like this:
```
WARNING: seems you still have not added 'pyenv' to the load path.
Load pyenv automatically by adding the following to ~/.bashrc:
export PATH="$HOME/.pyenv/bin:$PATH"
eval "$(pyenv init -)"
eval "$(pyenv virtualenv-init -)"
```
### Check
```
pyenv install --list | grep " 3\.[678]"
```
```
pyenv versions
```
```
python -m test
```
### Install version
```
pyenv install 3.7.2
```
### Remove
```
pyenv uninstall 2.7.15
```
### Switch python
```
pyenv global 2.7.15
```
```
pyenv local 2.7.15
```
```
pyenv shell 3.8-dev
```
reference: [link](https://realpython.com/intro-to-pyenv/)