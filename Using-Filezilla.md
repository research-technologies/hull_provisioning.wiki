[Filezilla](https://filezilla-project.org/) is used to transfer files from your machine to a remote location

## Steps to transfer files from your local machine to the remote machine

### Add a new site in site manager

1. Click on Site manager in File menu <br> <a href="https://user-images.githubusercontent.com/305777/43722531-5e80632a-998d-11e8-9513-fd9dfba02e2d.png" target="_blank"><img src="https://user-images.githubusercontent.com/305777/43722531-5e80632a-998d-11e8-9513-fd9dfba02e2d.png" alt="Site manager in file menu" height="200"></a>

2. Click on New site in the site manager dialog box <br> [<img src="https://user-images.githubusercontent.com/305777/43722532-60424340-998d-11e8-8dc1-2e24dd710bd2.png" alt="New site" height="200">](https://user-images.githubusercontent.com/305777/43722532-60424340-998d-11e8-8dc1-2e24dd710bd2.png)

3. Enter a name for the new site in the site manager dialog box. For example _Hull city of culture AWS EFS_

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
    To select the key file, browse to the file. You may have to select all files in the browse dialog box to see this file <br/><br/>
    _Advanced tab_
    ```
    Default remote directory: /data/efs
    ```
    _Note_: We are connecting to an EC2 instance called hullsync centos 

5. Click on OK in the site manager dialog box

### Connect to the site

1. Click on Site manager in File menu

2. If you have multiple sites, select the Hull city of culture AWS EFS from the sites

3. Click on connect in the site manager dialog box

4. You may have to tick 'Accept the host' and click on OK

5. Once successful, you should see the successful message on top and the remote directories on the left window

_Note_: To quick connect, from the connect icon, select the site and click on it

### To add files and directories

 * You can create new directories by right clicking on the left area. 
 * You can select the file or folder you wouldlike to transfer in the right and drag it to the left

### Disconnect
Once done you can disconnect by clicking on the disconnect icon on the top
