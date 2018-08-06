[Filezilla](https://filezilla-project.org/) is used to transfer files from your machine to a remote location

## Steps to transfer files from your local machine to the remote machine

### Add a new site in site manager

1. Click on Site manager in File menu <br> [<img src="https://user-images.githubusercontent.com/305777/43722531-5e80632a-998d-11e8-9513-fd9dfba02e2d.png" alt="Site manager in file menu" height="200">](https://user-images.githubusercontent.com/305777/43722531-5e80632a-998d-11e8-9513-fd9dfba02e2d.png)

2. Click on New site in the site manager dialog box <br> [<img src="https://user-images.githubusercontent.com/305777/43722532-60424340-998d-11e8-8dc1-2e24dd710bd2.png" alt="New site" height="200">](https://user-images.githubusercontent.com/305777/43722532-60424340-998d-11e8-8dc1-2e24dd710bd2.png)

3. Enter a name for the new site in the site manager dialog box. For example _Hull city of culture AWS EFS_ <br> [<img src="https://user-images.githubusercontent.com/305777/43722534-620c295c-998d-11e8-88f7-439e2f009a5a.png" height="100">](https://user-images.githubusercontent.com/305777/43722534-620c295c-998d-11e8-88f7-439e2f009a5a.png)

4. Enter the following settings for the new site in the site manager dialog box <br/>
    _General tab_
    ```
    Host: 34.247.206.13
    Protocol: SFTP SSH file transfer protocol
    Port: 22 (default) <br>
    Logon Type: Key file
    User: centos
    Key file: HullCityCultureStorage_id_rsa  
    ```
    To select the key file, browse to the file. You may have to select all files in the browse dialog box to see this file <br/>[<img src="https://user-images.githubusercontent.com/305777/43722546-67a02a9e-998d-11e8-8231-16711ed7c45a.png" height="100">](https://user-images.githubusercontent.com/305777/43722546-67a02a9e-998d-11e8-8231-16711ed7c45a.png)<br/> [<img rc="https://user-images.githubusercontent.com/305777/43722549-6908492a-998d-11e8-8747-bc69b315255c.png" height="100">](https://user-images.githubusercontent.com/305777/43722549-6908492a-998d-11e8-8747-bc69b315255c.png) <br><br/>
    _Advanced tab_
    ```
    Default remote directory: /data/efs
    ```
    [<img src="https://user-images.githubusercontent.com/305777/43722553-6aec5772-998d-11e8-8db3-c031e496dbee.png" height="100">](https://user-images.githubusercontent.com/305777/43722553-6aec5772-998d-11e8-8db3-c031e496dbee.png) <br/> _Note_: We are connecting to an EC2 instance called hullsync centos 

5. Click on OK in the site manager dialog box <br/> [<img src="https://user-images.githubusercontent.com/305777/43722555-6bad3f5a-998d-11e8-950b-fdb1cc272290.png" height="100">](https://user-images.githubusercontent.com/305777/43722555-6bad3f5a-998d-11e8-950b-fdb1cc272290.png)

### Connect to the site

1. Click on Site manager in File menu

2. If you have multiple sites, select the _Hull city of culture AWS EFS_ site from the sites

3. Click on connect in the site manager dialog box <br/> [<img src="https://user-images.githubusercontent.com/305777/43722558-6d15f030-998d-11e8-99df-9c04cbb26651.png" height="100">](https://user-images.githubusercontent.com/305777/43722558-6d15f030-998d-11e8-99df-9c04cbb26651.png)

4. You may have to tick 'Accept the host' and click on OK in the warning dialog box <br/> [<img src="https://user-images.githubusercontent.com/305777/43722560-6e176496-998d-11e8-9b91-a239988a32d7.png" height="100">](https://user-images.githubusercontent.com/305777/43722560-6e176496-998d-11e8-9b91-a239988a32d7.png)

5. Once successful, you should see the successful message on top and the remote directories on the left window <br/> [<img src="https://user-images.githubusercontent.com/305777/43722564-70ddd20a-998d-11e8-93d6-25704b9682d5.png" height="100">](https://user-images.githubusercontent.com/305777/43722564-70ddd20a-998d-11e8-93d6-25704b9682d5.png)

_Note_: To quick connect, from the connect icon, select the site and click on it <br/> [<img src="https://user-images.githubusercontent.com/305777/43722566-71fd9508-998d-11e8-89a3-c6ecef693237.png" height="100">](https://user-images.githubusercontent.com/305777/43722566-71fd9508-998d-11e8-89a3-c6ecef693237.png)

### To add files and directories

 * You can create new directories by right clicking on the left area <br/> [<img src="https://user-images.githubusercontent.com/305777/43722569-7323380c-998d-11e8-84d7-b851676206d9.png" height="100">](https://user-images.githubusercontent.com/305777/43722569-7323380c-998d-11e8-84d7-b851676206d9.png)
 * You can select the file or folder you wouldlike to transfer in the right and drag it to the left

### Disconnect
Once done you can disconnect by clicking on the disconnect icon on the top <br/> [<img src="https://user-images.githubusercontent.com/305777/43722571-743c6632-998d-11e8-99f9-7b2098ab6443.png" height="100">](https://user-images.githubusercontent.com/305777/43722571-743c6632-998d-11e8-99f9-7b2098ab6443.png)
