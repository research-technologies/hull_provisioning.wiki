Reference: https://github.com/artefactual/deploy-pub/tree/master/playbooks/archivematica

1. Clone the deploy-pub repo
    ```
    git clone https://github.com/artefactual/deploy-pub.git
    ```
2. Install requirements
    * Vagrant 1.7 or newer
        * This was installed in my machine
        ```
        $ vagrant version
        > Installed Version: 1.8.1
        ```
    * Ansible 2.1.2 or newer
        * [Steps to install Ansible](https://ansible-tips-and-tricks.readthedocs.io/en/latest/ansible/install/)
        ```
        cd ~
        pip install --upgrade pip virtualenv virtualenvwrapper
        virtualenv ansible2.1
        source ansible2.1/bin/activate
        pip install ansible==2.1
        pip install redis
        deactivate
        ```
3. Download the Ansible roles for Archivematica
    ```
    cd ~
    source ansible2.1/bin/activate
    ansible --version
    cd ~/Documents/src/REFERENCE/deploy-pub/playbooks/archivematica
    ansible-galaxy install -f -p roles/ -r requirements.yml
    ```
    Got the following output
    ```
    - extracting artefactual.elasticsearch to roles/artefactual.elasticsearch
    - artefactual.elasticsearch was installed successfully
    - extracting artefactual.percona to roles/artefactual.percona
    - artefactual.percona was installed successfully
    - extracting artefactual.gearman to roles/artefactual.gearman
    - artefactual.gearman was installed successfully
    - extracting artefactual.nginx to roles/artefactual.nginx
    - artefactual.nginx was installed successfully
    - extracting artefactual.archivematica-src to roles/artefactual.archivematica-src
    - artefactual.archivematica-src was installed successfully
    [DEPRECATION WARNING]: The comma separated role spec format, use the yaml/explicit format instead..
    This feature will be removed in a future release. Deprecation warnings can be
     disabled by setting deprecation_warnings=False in ansible.cfg.
    - adding dependency: geerlingguy.nodejs
    - extracting artefactual.clamav to roles/artefactual.clamav
    - artefactual.clamav was installed successfully
    - downloading role 'nodejs', owned by geerlingguy
    - downloading role from https://github.com/geerlingguy/ansible-role-nodejs/archive/4.1.2.tar.gz
    - extracting geerlingguy.nodejs to roles/geerlingguy.nodejs
    - geerlingguy.nodejs was installed successfully
    ```
4. Create the virtual machine and provision it
    ```
    (ansible2.1) $ vagrant up
    ```
    Got the following output
    ```
    Bringing machine 'am-local' up with 'virtualbox' provider...
    ==> am-local: Box 'ubuntu/trusty64' could not be found. Attempting to find and install...
        am-local: Box Provider: virtualbox
        am-local: Box Version: >= 0
    ==> am-local: Loading metadata for box 'ubuntu/trusty64'
        am-local: URL: https://vagrantcloud.com/ubuntu/trusty64
    ==> am-local: Adding box 'ubuntu/trusty64' (v20180409.0.0) for provider: virtualbox
        am-local: Downloading: https://vagrantcloud.com/ubuntu/boxes/trusty64/versions/20180409.0.0/providers/virtualbox.box
    ==> am-local: Successfully added box 'ubuntu/trusty64' (v20180409.0.0) for 'virtualbox'!
    ==> am-local: Importing base box 'ubuntu/trusty64'...
    ==> am-local: Matching MAC address for NAT networking...
    ==> am-local: Checking if box 'ubuntu/trusty64' is up to date...
    ==> am-local: Setting the name of the VM: archivematica_am-local_1523553644681_60277
    ==> am-local: Clearing any previously set forwarded ports...
    ==> am-local: Clearing any previously set network interfaces...
    ==> am-local: Preparing network interfaces based on configuration...
        am-local: Adapter 1: nat
        am-local: Adapter 2: hostonly
    ==> am-local: Forwarding ports...
        am-local: 22 (guest) => 2222 (host) (adapter 1)
    ==> am-local: Running 'pre-boot' VM customizations...
    ==> am-local: Booting VM...
    ==> am-local: Waiting for machine to boot. This may take a few minutes...
        am-local: SSH address: 127.0.0.1:2222
        am-local: SSH username: vagrant
        am-local: SSH auth method: private key
        am-local: 
        am-local: Vagrant insecure key detected. Vagrant will automatically replace
        am-local: this with a newly generated keypair for better security.
        am-local: 
        am-local: Inserting generated public key within guest...
        am-local: Removing insecure key from the guest if it's present...
        am-local: Key inserted! Disconnecting and reconnecting using new SSH key...
    ==> am-local: Machine booted and ready!
    ==> am-local: Checking for guest additions in VM...
        am-local: The guest additions on this VM do not match the installed version of
        am-local: VirtualBox! In most cases this is fine, but in rare cases it can
        am-local: prevent things such as shared folders from working properly. If you see
        am-local: shared folder errors, please make sure the guest additions within the
        am-local: virtual machine match the version of VirtualBox you have installed on
        am-local: your host and reload your VM.
        am-local: 
        am-local: Guest Additions Version: 4.3.36
        am-local: VirtualBox Version: 5.0
    ==> am-local: Setting hostname...
    ==> am-local: Configuring and enabling network interfaces...
    ==> am-local: Mounting shared folders...
        am-local: /vagrant => /home/anusha/Documents/src/REFERENCE/deploy-pub/playbooks/archivematica
    ==> am-local: Running provisioner: ansible...
        am-local: Running ansible-playbook...
    
    PLAY [am-local] ****************************************************************
    
    TASK [setup] *******************************************************************
    fatal: [am-local]: UNREACHABLE! => {"changed": false, "msg": "Failed to connect to the host via ssh.", "unreachable": true}
    	to retry, use: --limit @./singlenode.retry
    
    PLAY RECAP *********************************************************************
    am-local                   : ok=0    changed=0    unreachable=1    failed=0   
    
    Ansible failed to complete successfully. Any error output should be
    visible above. Please fix these errors and try again.
    ```
    Retried as suggested by ansible
    ```
    $ ansible-playbook singlenode.yml --limit @./singlenode.retry
    ```
    Got the following output
    ```
     [WARNING]: provided hosts list is empty, only localhost is available
    
    
    PLAY [am-local] ****************************************************************
    skipping: no hosts matched
    
    PLAY RECAP *********************************************************************
    ```
    
5. SSH into vagrant machine
```
$ vagrant ssh
```



