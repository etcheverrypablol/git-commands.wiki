
In our git bash console (Windows) or our console (Linux) we move to home, because the keys can be for all the projects we work on.

Then we generate the keys with ssh-keygen followed by the parameters: 

* -t here we put the encryption algorithm we want in this case we will use the most common one which is RSA. 
* -b here we are going to specify how complex the key is.  
* - C here we are going to put the email to which the key is going to be configured.

```
ssh-keygen -t rsa -b 4096 -C “your_email@gmail.com”
```
![Screenshot_2022-02-13_16-51-00](https://user-images.githubusercontent.com/15850143/153772178-5a4a7095-2967-446b-947f-b7d899b00d7e.png)

Then it asks us for a password with spaces (it is recommended to put it)
![Screenshot_2022-02-13_16-52-41](https://user-images.githubusercontent.com/15850143/153772267-01b9cfb9-d957-4c49-a5de-7f38d8980486.png)

