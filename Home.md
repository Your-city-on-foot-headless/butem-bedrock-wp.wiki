## A backend for Butem po mieście project, build with:  
- [**Wordpress on Bedrock**](https://roots.io/bedrock/),  
- [**DDEV**](https://ddev.readthedocs.io/en/latest/).

### **Installation**:

1. Follow the installation instructions from DDEV site. If you're on Windows system, [here](https://ddev.readthedocs.io/en/latest/users/install/ddev-installation/#windows) is step by step instruction.
Also, instruction for installing WSL -> https://learn.microsoft.com/pl-pl/windows/wsl/install

2. Configure [VS Code](https://code.visualstudio.com/) for using WSL and DDEV - in your IDE go to Extensions tab and enable those plugins (links are just for exact plugin's name reference, it's recommended to install those plugins via VS Code Extensions tab):<br>
    - WSL ([https://code.visualstudio.com/docs/remote/wsl-tutorial](https://code.visualstudio.com/docs/remote/wsl-tutorial))<br>
    - DDEV ([https://marketplace.visualstudio.com/items?itemName=SimonSiefke.ddev](https://marketplace.visualstudio.com/items?itemName=SimonSiefke.ddev))<br>
    - Remote SSH ([https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-ssh](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-ssh))

3. Go to Windows Explorer -> Ubuntu:<br>

    ![image](https://github.com/Your-city-on-foot/bedrock-wp-app/assets/22479664/ffbce3eb-3f85-4d1a-96fa-927ac6bc32bd) <br>

    - create a directory _projects_ in _home/[your_user]_, ie.: _home/[your_user]/projects_, 
    - enter the _projects_ directory and from a context menu (right-click mouse button) choose _Git Bash Here_,
    - ensure that your current path starts with _://wsl.localhost/..._ - because you want to create a project on Linux part, not on Windows,
    - clone a repo:
    ```git clone [path_to_github_repo] bedrock-wp-app```
    - enter to your new directory: ```cd bedrock-wp-app```
    - type in ```code .``` - it should open your VS Code in a _bedrock-wp-app_ directory
    - in your IDE on a bottom left corner click a tile for opening remote WSL, choose "Otwórz folder w podsystemie WSL..." and open Terminal (marked beneath on a top right side) - you should see info that you are on branch **main**:<br>

        ![image](https://github.com/Your-city-on-foot/bedrock-wp-app/assets/22479664/8c86d72b-84d5-4efc-86e8-707e7e12ed32)

    - checkout to branch **dev**: `git checkout dev`
    - double check you are on a branch **dev**: `git status`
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