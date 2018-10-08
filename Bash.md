## .bash_profile
```bash
# Get the aliases and functions
if [ -f ~/.bashrc ]; then
        . ~/.bashrc
fi
# User specific environment and startup programs
```
```
# .bash_profile

# Get the aliases and functions
if [ -f ~/.bashrc ]; then
. ~/.bashrc
fi

# User specific environment and startup programs
alias ll="ls -al"
#alias ls="ls -altrh"
alias ls='ls -FG'

export PS1="\[\e[36;1m\]\u@\[\e[32;1m\]\h:\[\e[31;1m\]\W:> \[\e[0m\]"
export TERM=linux
#export LC_MESSAGES=en_US


export PYENV_ROOT="$HOME/.pyenv"
eval "$(pyenv init -)"

export PATH="$PYENV_ROOT/bin:$PATH"
```
