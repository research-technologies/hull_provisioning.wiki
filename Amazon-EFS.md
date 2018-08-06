## Provisioning an Amazon Elastic File System (EFS) with an EC2 instance

### Reference
 * https://docs.aws.amazon.com/efs/latest/ug/getting-started.html    
 * https://aws.amazon.com/efs/faq/#filesync    
 * https://docs.aws.amazon.com/efs/latest/ug/using-amazon-efs-utils.html    
 * https://docs.aws.amazon.com/efs/latest/ug/mounting-fs.html#mounting-fs-mount-helper-ec2    
 * https://docs.aws.amazon.com/efs/latest/ug/gs-step-three-connect-to-ec2-instance.html    
 * https://docs.aws.amazon.com/efs/latest/ug/accessing-fs-create-security-groups.html
 * https://docs.aws.amazon.com/efs/latest/ug/mount-fs-auto-mount-onreboot.html#mount-fs-auto-mount-update-fstab

### Steps
 1. [Create an EC2 instance](https://docs.aws.amazon.com/efs/latest/ug/gs-step-one-create-ec2-resources.html)

 2. [Create an EFS file system](https://docs.aws.amazon.com/efs/latest/ug/gs-step-two-create-efs-resources.html)
    * Did not choose _Enable encryption of data at rest_
    > You have created a file system. You can mount your file system from an EC2 instance with an NFSv4.1 client installed. You can also mount your file system from an on-premises server over an AWS Direct Connect connection. Click [here](https://eu-west-1.console.aws.amazon.com/efs/home?region=eu-west-1) for EC2 mount instructions, and [here](https://eu-west-1.console.aws.amazon.com/efs/home?region=eu-west-1) for on-premises mount instructions.

3. Ensure the EFS and EC2 are in the same security group. If not add the EFS security group to the EC2 instance
    > EC2 security groups: _launch-wizard-1, default_    
    > EFS security groups: All the mount targets belong to the security group _sg-6567441f - default_

4. Install the amazon-efs-utils package, which has the Amazon EFS mount helper in the EC2 instance <br/>
    a. Install on Ubuntu    
    ```
    cd ~
    git clone https://github.com/aws/efs-utils
    make --help #to test make is available
    sudo apt-get -y install binutils
    cd efs-utils/
    ls -l
    ./build-deb.sh
    ls -l build # Ensure deb package is available
    sudo apt-get -y install ./build/amazon-efs-utils*deb
    ```
    b. Install on Centos 7 or greater
    ```
    sudo yum install -y amazon-efs-utils
    ```
    Upgrade Stunnel on Centos 
    ```
    sudo yum install -y gcc openssl-devel tcp_wrappers-devel
    curl -o stunnel-5.48.tar.gz https://www.stunnel.org/downloads/stunnel-5.48.tar.gz
    tar xvfz stunnel-5.48.tar.gz
    cd stunnel-5.48/
    sudo ./configure
    sudo make
    sudo rm /bin/stunnel
    sudo make install
    sudo ln -s /usr/local/bin/stunnel /bin/stunnel
    ```

5. Mount the EFS filesystem       
    ```
    sudo mkdir /mnt/efs
    sudo chown -R ubuntu:ubuntu /mnt/efs
    sudo mount -t efs fs-8506984c:/ /mnt/efs/
    ```
    If the mount is working, unmount it and try with secure tunnel for encryption during transit
    ```
    sudo umount /mnt/efs
    sudo mount -t efs -o tls fs-8506984c:/ /mnt/efs/
    ```

6. Update fstab to mount EFS automatically
    Open the file /etc/fstab file in an editor
    ```
    sudo vim /etc/fstab
    ```
    Add the following line to the /etc/fstab file
    > fs-8506984c:/ /mnt/efs efs tls,_netdev 0 0

    Save the changes to the file.

## To unmount EFS
### Reference
 * https://docs.aws.amazon.com/efs/latest/ug/gs-step-four-cleanup.html
```
$ sudo umount /mnt/efs
```