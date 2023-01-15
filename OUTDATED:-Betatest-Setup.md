**THIS PAGE IS OUTDATED**

## Prerequisites
You should have at least the project running and the "Einrichtung" should appear:
![firefox_Qv5qjletxK](https://user-images.githubusercontent.com/11078891/69906317-0663ac00-13c2-11ea-9943-60606549bdbb.png)

If not check please out:
* [[Setup on Raspberry]]
* [[Setup on Windows]]

## Initial Setup - Einrichtung
1. Enter an E-Mail Address of your choice. NOTE: Currently no E-Mails are sent to this E-Mail Address it just serves as a username. So you could enter a fake address. The only thing is that you should remember it 😉
2. Hit Start
3. Now the database and all neccesary stuff is created
4. Now you have to login. NOTE: Currently the password is harcoded to "root".
5. After the Login you have access to the admin configuration

## New Project Version
Currently the project is under development and thus the database can change from time to time. So the best practice if you want to test a new version would be to drop the database and make a new initial setup. NOTE: All the data you eneterd so far will be deleted.

To drop the database perform the following steps:
1. Open the repository directory in windows explorer
2. Go to the scripts directory
3. Run "runLocalDevelopment.bat"
4. Go to the project URL in your browser
5. On the left menu there should be a menu "Dev"
6. Click on "Drop Database"
7. Click the OK button on the right top to delete all data and start from scratch