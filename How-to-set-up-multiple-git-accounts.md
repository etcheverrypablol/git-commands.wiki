
1. In our git bash console (Windows) or our console (Linux) we move to home, because the keys can be for all the projects we work on. Run the next command:
    ```
    ssh-keygen -t rsa -b 4096 -C “your_email@gmail.com”
    ```

   Where:

    *    -t here we put the encryption algorithm we want in this case we will use the most common one which is RSA. 
    *    -b here we are going to specify how complex the key is.  
    *    -C here we are going to put the email to which the key is going to be configured.

    ![Screenshot_2022-02-27_16-06-33](https://user-images.githubusercontent.com/15850143/155896165-dcb501e2-6afb-4dc2-a2c2-054f4d1f3974.png)

    You can choise a different path:
    
    ![Screenshot_2022-02-27_16-08-59](https://user-images.githubusercontent.com/15850143/155896249-537ad4c9-142f-4763-b0f8-f80a211fc5b8.png)

    Then it asks us for a password with spaces (it is recommended to put it):

    > ![Screenshot_2022-02-27_16-10-25](https://user-images.githubusercontent.com/15850143/155896304-5a54cc94-2b12-4c1e-b0fa-0373049fe72f.png)

    
2. A file with the extension .pub will be generated. We copy the content of that file. We can use the cat command: cat id_rsa_test.pub

3. We go to GitHub, add a new SSH Key and paste the content.

4. Create a config document and write the next:

    ```
    #Default GitHub
    Host github.com
        HostName github.com
        User git
        IdentityFile ~/.ssh/id_rsa_test
    ```

5. If you have more than one account, repeat the steps but keeping in mind that the second account must be added to the config file, differentiating it from the other accounts already configured. The file will look something similar to this:

    ```
    #Default GitHub
    Host github.com
        HostName github.com
        User git
        IdentityFile ~/.ssh/id_rsa

     #Default GitHub
     Host github-test
        HostName github.com
        User git
        IdentityFile ~/.ssh/id_rsa_test
    ```
   If a second account has been added, then the SSH link provided by github must be modified. For example, for the file in point 6, if we want to clone a repository we must change the part that says github.com to github-test:
    `git@github-test:etcheverrypablol/git-commands.git`
    
For more information you can see this [tutorial](https://platzi.com/tutoriales/1557-git-github/4067-configurar-llaves-ssh-en-git-y-github/)
 or [this one](https://www.damianculotta.com.ar/control-de-versiones/usando-multiples-cuentas-en-github/).
