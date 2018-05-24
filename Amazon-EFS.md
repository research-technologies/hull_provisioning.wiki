## Provisioning an Amazon Elastic File System (EFS) with an EC2 instance

### Reference
 * [https://docs.aws.amazon.com/efs/latest/ug/getting-started.html](https://docs.aws.amazon.com/efs/latest/ug/getting-started.html)
 * [https://aws.amazon.com/efs/faq/#filesync](https://aws.amazon.com/efs/faq/#filesync)

### Steps
 1. [Create an EC2 instance](https://docs.aws.amazon.com/efs/latest/ug/gs-step-one-create-ec2-resources.html)

 2. [Create an EFS file system](https://docs.aws.amazon.com/efs/latest/ug/gs-step-two-create-efs-resources.html)
    * Did not choose _Enable encryption of data at rest_
    > You have created a file system. You can mount your file system from an EC2 instance with an NFSv4.1 client installed. You can also mount your file system from an on-premises server over an AWS Direct Connect connection. Click [here](https://eu-west-1.console.aws.amazon.com/efs/home?region=eu-west-1) for EC2 mount instructions, and [here](https://eu-west-1.console.aws.amazon.com/efs/home?region=eu-west-1) for on-premises mount instructions.

3. Ensure the EFS and EC2 are in the same security group. If not add the EFS security group to the EC2 instance
    > EC2 security groups: _launch-wizard-1, default_    
    > EFS security groups: All the mount targets belong to the security group _sg-6567441f - default_

4. Install the amazon-efs-utils package, which has the Amazon EFS mount helper    
    Reference: [https://docs.aws.amazon.com/efs/latest/ug/using-amazon-efs-utils.html](https://docs.aws.amazon.com/efs/latest/ug/using-amazon-efs-utils.html)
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
5. Mount the EFS filesystem    
    Reference:    
    [https://docs.aws.amazon.com/efs/latest/ug/mounting-fs.html#mounting-fs-mount-helper-ec2](https://docs.aws.amazon.com/efs/latest/ug/mounting-fs.html#mounting-fs-mount-helper-ec2)    
    [https://docs.aws.amazon.com/efs/latest/ug/gs-step-three-connect-to-ec2-instance.html](https://docs.aws.amazon.com/efs/latest/ug/gs-step-three-connect-to-ec2-instance.html)    
    [https://docs.aws.amazon.com/efs/latest/ug/accessing-fs-create-security-groups.html](https://docs.aws.amazon.com/efs/latest/ug/accessing-fs-create-security-groups.html)    
    ```
    sudo mkdir /mnt/efs
    sudo chown -R ubuntu:ubuntu /mnt/efs
    sudo mount -t efs fs-8506984c:/ /mnt/efs/
    ```

## Get Hull Sync running on the ec2 instance
1. Install [node.js using the ppa](https://www.digitalocean.com/community/tutorials/how-to-install-node-js-on-ubuntu-16-04#how-to-install-using-a-ppa)
    This is needed for runtime of app    
    > `$ nodejs -v` v8.11.2    
    > `$ npm -v` 5.6.0

2. [Install Ruby on Rails with rbenv](https://www.digitalocean.com/community/tutorials/how-to-install-ruby-on-rails-with-rbenv-on-ubuntu-16-04)
   * Installed Ruby 2.4.2 ```rbenv install 2.4.2```
   * Rails 5.0.0.1 (Did not run ```echo "gem: --no-document" > ~/.gemrc``` as I didn't want to skip the docs)