## 설치

```bash
$ brew install https://raw.githubusercontent.com/kadwanev/bigboybrew/master/Library/Formula/sshpass.rb
```

## 환경변수 앨리어스

```bash
$ vi .bashrc
alias alias_name="sshpass -p {password} ssh -o StrictHostKeyChecking=no {id}@{hostname}"

$ source .bashrc
```

## 명령어 실행

```bash
sshpass -p '패스워드' ssh -o StrictHostKeyChecking=no 아이디@호스트주소 명령어
```

## 파일 보내기

```bash
sshpass -p '패스워드' scp -o StrictHostKeyChecking=no 로컬파일 아이디@호스트주소:/폴더/파일명
```

