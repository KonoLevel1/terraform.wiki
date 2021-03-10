## tfenvをインストールしようとした際

`Your Command Line Tools (CLT) does not support macOS 11.`

### 下記コマンドを試す

`softwareupdate --all --install --force`

`sudo rm -rf /Library/Developer/CommandLineTools`

`sudo xcode-select --install`
