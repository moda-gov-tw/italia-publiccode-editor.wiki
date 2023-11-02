本次專案建立翻譯流程與測試網站，使用 Weblate 與 Github 搭建翻譯平台，協助譯者與校閱者在翻譯、校閱過程中的溝通與作業。

## 工作平台簡介

### Weblate

Weblate 主要是整合版本控制（如：git）在網頁介面上編輯的翻譯工具且支援多格式的輸出，並可共用字彙庫，方便譯者達成翻譯一致信。

Weblate 使用 GNU GPLv3+ 方式授權釋出，本次專案使用「自行架設」方案建構翻譯平台。https://weblate.org/zh-hant/hosting/

目前主要開源軟體在地化使用 weblate 為翻譯平台：openSUSE, Mattermost, F-Droid, Tor Project … 與約 900 開源專案使用。https://hosted.weblate.org/projects/

### Github

GitHub 是一個線上軟體原始碼代管服務平台，使用 Git 作為版本控制軟體並支援建立私有倉庫。


## 翻譯平台建構

本次專案使用 Weblate (docker-compose) 版本建立，並依軟體基本需求，在 AWS EC2 建立一個 t4g.medium instance、Ubuntu 22.04.1 LTS（20 GB），並全程連線使用 TLS1.3（憑證發行商 Let's Encrypt）確保資料傳遞安全與避免網絡連線被攔截和竄改。

* AWS EC2：t4g.medium
* OS/Arch: Ubuntu 22.04.1 LTS, linux/arm64
* Docker Engine - Community: 20.10.21
* Weblate (docker-compose): 4.14.2 https://github.com/WeblateOrg/docker-compose

### Weblate 下載

本次專案使用 weblate (docker compose) 版本，可直接使用 git 將此版本下載。

```bash
git clone https://github.com/WeblateOrg/docker-compose.git
cd docker-compose
```

### Weblate 設定檔

調整以下設定檔至合適的資訊：

```yaml
version: '3'
services:
  weblate:
  image: weblate/weblate:latest
  ports:
    - 127.0.0.1:8787:8080
  environment:
    WEBLATE_DEBUG: 0
    WEBLATE_ADMIN_EMAIL: {admin mail}
    WEBLATE_ADMIN_PASSWORD: {admin password}
    WEBLATE_SERVER_EMAIL: {server admin mail}
    WEBLATE_DEFAULT_FROM_EMAIL: {sender mail}
    WEBLATE_EMAIL_HOST: email-smtp.us-east-1.amazonaws.com
    WEBLATE_EMAIL_HOST_USER: {AWS SES API Token}
    WEBLATE_EMAIL_HOST_PASSWORD: {AWS SES API Key}
    WEBLATE_TIME_ZONE: "Asia/Taipei"
    WEBLATE_SITE_DOMAIN: {website domain}
    WEBLATE_ENABLE_HTTPS: 1
    WEBLATE_REGISTRATION_OPEN: 0
    WEBLATE_WORKERS: 1
    CELERY_MAIN_OPTIONS: --concurrency=1
    CELERY_NOTIFY_OPTIONS: --concurrency=1
    CELERY_TRANSLATE_OPTIONS: --concurrency=1
```

### Weblate 啟動

設定檔完成後可以在 weblate 資料夾建立與啟動。

```bash
docker compose up –build
```

第一次執行需要等待些許時間初始化。

## Publiccode Editor

系統需要先安裝部分套件

```bash
apt-get install python3.10 make g++ curl git
```

下載專案原始碼

```bash
git clone git@github.com:italia/publiccode-editor.git
cd publiccode-editor
```

由於此專案使用 yarn 作為 Javascript 套件管理工具，因此需要先安裝相關的套件工具。

安裝的過程

```mermaid
graph LR;
nvm --> node;
node --> npm;
npm --> yarn;
```

裝 nvm

```bash
curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.3/install.sh | bash
```

安裝 nvm 後需要在 ~/.bash_profile 或 ~/.zshrc 或 ~/.profile 或 ~/.bashrc 加入以下設定。（這個步驟在 ubuntu 環境下安裝完會自動帶入，不需再手動增修，只需重新 source 環境設定檔）

```bash
export NVM_DIR="$([ -z "${XDG_CONFIG_HOME-}" ] && printf %s "${HOME}/.nvm" || printf %s "${XDG_CONFIG_HOME}/nvm")"
[ -s "$NVM_DIR/nvm.sh" ] && \. "$NVM_DIR/nvm.sh" # This loads nvm
```

使用 node 19 版本

```bash
nvm install 18
nvm use node 18
```

使用 npm 8.19.3 版本

```bash
npm install npm@8.19.3 -g
```

設定 Python 執行位置

```bash
npm config set python /usr/bin/python3.10
```

透過 npm 安裝 yarn

```bash
npm install --global yarn
```

回到專案，開始使用 yarn 安裝專案所需的套件

```bash
yarn install
```

套件安裝完後就可以啟用專案，專案啟動後會開啟 http://localhost:3000/ 的網站連線，直接透過瀏覽器連線就可以看到專案網站內容。

```bash
yarn dev
```

### 語系設定

在專案的設定檔案中可以修正預設的語系。

開啟設定檔案

```bash
vim ./src/app/contents/constants.js
```

修改設定

```plain
# 第 7 行
"it" 改成 "zh_hant"
# 第 18 行
"it" 改成 "zh_hant"
```

重新啟動測試網站

```bash
ctrl + c
yarn dev
```