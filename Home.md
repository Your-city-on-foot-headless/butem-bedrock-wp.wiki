# A backend for Butem po mieście project, built with:  
- [**Wordpress on Bedrock**](https://roots.io/bedrock/),  
- [**DDEV**](https://ddev.readthedocs.io/en/latest/).

## Prerequisites
- min. Windows 10 with [WSL](https://learn.microsoft.com/pl-pl/windows/wsl/install),
- local environment (if you haven't already):
  - [VS Code](https://code.visualstudio.com/) with extensions (in your IDE go to Extensions tab and enable those plugins (links are just for exact plugin's name reference, it's recommended to install those plugins via VS Code Extensions tab)):  
    - [WSL](https://code.visualstudio.com/docs/remote/wsl-tutorial),  
    - [Remote SSH]([https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-ssh](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-ssh)),  
    - [DDEV]([https://marketplace.visualstudio.com/items?itemName=SimonSiefke.ddev](https://marketplace.visualstudio.com/items?itemName=SimonSiefke.ddev))
  - [Git Bash](https://gitforwindows.org/)  
- both projects ([butem-bedrock-wp](https://github.com/Your-city-on-foot-headless/butem-bedrock-wp) and [butem-nuxt](https://github.com/Your-city-on-foot-headless/butem-nuxt)) are in the same location ( __headless-nuxt-wp__ directory ) on Ubuntu:
  - go to Windows Explorer -> Ubuntu:  
  
    ![image](https://github.com/Your-city-on-foot-headless/butem-nuxt/assets/22479664/e1e6283e-6330-4114-9b8b-32ba5de566f9)  
  
  - create directories _projects/headless-nuxt-wp_ in _home/[your_user]_, ie.: `home/[your_user]/projects/headless-nuxt-wp`,
  - enter the `projects/headless-nuxt-wp` directory and from a context menu (right-click mouse button) choose _Git Bash Here_,
  - ensure that your current path starts with `://wsl.localhost/...` and ends with `.../headless-nuxt-wp`,
  - clone both repos (paste those exact commands in order to create the same directories):  
`git clone https://github.com/Your-city-on-foot-headless/butem-nuxt.git butem-nuxt`  
`git clone https://github.com/Your-city-on-foot-headless/butem-bedrock-wp.git butem-bedrock-wp`

## **Installation of DDEV**

Follow the installation instructions from DDEV site. If you're on Windows system, you may start [here](https://ddev.readthedocs.io/en/latest/users/install/ddev-installation/#windows).

## Setup
- open your VS Code, go to bottom left corner and enable WSL Remote, then open the *butem-nuxt* directory:  
![Recording 2024-03-23 at 13 25 04](https://github.com/Your-city-on-foot-headless/butem-nuxt/assets/22479664/91e2e2cc-9e5a-4e78-8dd1-30f5592c68ee)  

- open an integrated terminal in VS Code (marked beneath on a top right side), type in `git status` - you should see info that you are on branch *main*,  
- checkout to branch *dev*: `git checkout dev` - this is a branch for development, you should create all your working branches from this one,
    - in a project's root find a _.env.example_ file, copy, paste and rename it to .env and adjust some variables as follows:
        ```
           DB_NAME='db'
           DB_USER='db'
           DB_PASSWORD='db'
           DB_HOST='db'

           WP_HOME="${DDEV_PRIMARY_URL}"
        ```

4. In Terminal type in ```ddev composer install```
5. Install LTS version of a nodejs (currently 20.11.0 LTS):<br>
    ```ddev nvm install --lts``` <br>
    ```ddev nvm use --lts```
6. Import a database: ```ddev import-db --file=.tarballs/db.sql.gz```
7. Run ```ddev poweroff```
8. Now fire ```ddev start``` - it should build and print url path for your local development.
9. Visit your local site.