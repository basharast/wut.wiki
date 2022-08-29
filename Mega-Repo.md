# Secure Repo
This feature made to help content creators to protect their own files and share it with limited users

## Try it first

<a href="https://github.com/basharast/wut/blob/main/app/Authentication Repo.wut">Download this test repo</a>

- **User:** test
- **Key:** 111


Repo owner will be able to create custom authentication service using simple `php` file

<a href="https://github.com/basharast/wut/blob/main/app/auth.7z">Click here to download the file</a>

**NOTE:** Repos with authentication supported only in 1.4.6+

## Setup API

After downloading the `php` file, you will find `array` at the top

there is demo user added below the `$users` array.

```
<?php
$users = [];

//$users[username] = key
$users["9F86D081884C...."] = "F6E0A1E21945A9...";

//The demo values are: user->test, key->111

?>
```

as you can see you have to encode your users data with sha256 

there are a lot of tools online to do that like <a href="https://coding.tools/sha256">this</a>

use the same method to add more users


```
$users["new user sha256"] = "new key 256";
$users["new user sha256"] = "new key 256";
```

after you prepared your file, upload it to your website or anywhere you can access to it via link

and **BE SURE** the hosting server must support `php` otherwise it will not work

**NOTE:** you can make your own way to deal with this process I just made simple file for anyone to use

In general WUT will hash256 the `user` and `key` and send them as **POST** request to the `php` file

- `$_POST['zKu']`: hashed username
- `$_POST['xRa']`: hashed key


<br/>

## Generate
1- Generate new repo from **Utilities**

![GenerateRepo](https://user-images.githubusercontent.com/3244951/187123790-6476ec52-35e5-4515-afef-e46c3ecd6bc5.png)



2- from generate dialog activate **Authentication** option


![GenerateDialog](https://user-images.githubusercontent.com/3244951/187123833-85b86242-d6b6-486b-9dbe-1fd1bff24ec2.png)

- In **API Link** add the full link of your `php` file
- In **Register Link** (Optional) add your custom link like contact page or register form.

3- fill the required fields then click on **Generate**


## Usage

Once the user loaded your repo, he needs to enter the authentication data to view the content

![LoginDialog](https://user-images.githubusercontent.com/3244951/187124080-9fbbe50d-e2ba-46c3-998f-142d1dc3179b.png)


the login will be save for future access but there will be a check each startup in case the access revoked by the owner
