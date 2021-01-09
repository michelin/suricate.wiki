In this tutorial, we describe how to start your local Suricate application.

## 👨‍🚒 Step 1: Start the Back-End

Start the Back-End direclty from your IDE or by running the command : 

```bash
cd suricate/target
java -jar suricate.war
```

## 👩‍💼 Step 2: Start the Front-End

Start the Front-End direclty from your IDE or by running the command : 

```bash
cd suricate
ng serve
```

The application is accessible on <http://localhost:4200/>

## ✔ Step 3 : Authentication 

If the authentication mode selected during the configuration step is :
* _ldap_ : you can immediately sign in with your ldap credentials.
* _database_ : you have to sign up before sign in.

## 💾 Step 4 : Repositories configuration

When you start the application for the first time, you need to configure a repository of widgets. 

From the _repositories_ tab, add a new repository. It is possible to add a local repository or a remote repository (GitLab, GitHub).

If you have no repository yet, feel free to create your own widgets repository by following [the widgets wiki](https://github.com/suricate-io/widgets/wiki) or use [the official Open Source widgets GitHub repository](https://github.com/suricate-io/widgets). Here is the configuration to set in Suricate : 

```
Name: Whatever name you want
URL : https://github.com/suricate-io/widgets.git
branch: master
login: your GitHub login
password: your GitHub password
```
