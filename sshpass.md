```bash
$ brew install https://raw.githubusercontent.com/kadwanev/bigboybrew/master/Library/Formula/sshpass.rb
$ vi .bashrc

alias tz00g0001="sshpass -p {password} ssh -o StrictHostKeyChecking=no {id}@tz00g0001"

$ source .bashrc
```