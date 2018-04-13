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
    Deleted the ssh config for 127.0.0.1 from my ~/.ssh/config file    
    Deleted the .vagrant file in ~/Documents/src/REFERENCE/deploy-pub/playbooks/archivematica    
    Retried creation and setup of VM
    ```
    $ vagrant up
    ```
    Got the following output
    ```
    Bringing machine 'am-local' up with 'virtualbox' provider...
    ==> am-local: Importing base box 'ubuntu/trusty64'...
    ==> am-local: Matching MAC address for NAT networking...
    ==> am-local: Checking if box 'ubuntu/trusty64' is up to date...
    ==> am-local: Setting the name of the VM: archivematica_am-local_1523600760264_9140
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
    ok: [am-local]

    TASK [include_vars] ************************************************************
    ok: [am-local]

    TASK [Install packages for development convenience] ****************************
    changed: [am-local] => (item=[u'fish'])

    TASK [artefactual.elasticsearch : Install python-software-properties] **********
    changed: [am-local]

    TASK [artefactual.elasticsearch : Update repositories] *************************

    TASK [artefactual.elasticsearch : Install dependencies] ************************
    changed: [am-local]

    TASK [artefactual.elasticsearch : Install dependencies] ************************

    TASK [artefactual.elasticsearch : Configuring user and group] ******************
    changed: [am-local]

    TASK [artefactual.elasticsearch : user] ****************************************
    changed: [am-local]

    TASK [artefactual.elasticsearch : command] *************************************
    changed: [am-local]

    TASK [artefactual.elasticsearch : Download Elasticsearch deb] ******************
    changed: [am-local]

    TASK [artefactual.elasticsearch : Uninstalling previous version if applicable] *
    changed: [am-local]

    TASK [artefactual.elasticsearch : file] ****************************************
    ok: [am-local]

    TASK [artefactual.elasticsearch : Install Elasticsearch deb] *******************
    changed: [am-local]

    TASK [artefactual.elasticsearch : file] ****************************************
    changed: [am-local]

    TASK [artefactual.elasticsearch : Configuring directories] *********************
    ok: [am-local]

    TASK [artefactual.elasticsearch : file] ****************************************
    ok: [am-local]

    TASK [artefactual.elasticsearch : file] ****************************************
    ok: [am-local]

    TASK [artefactual.elasticsearch : file] ****************************************
    changed: [am-local]

    TASK [artefactual.elasticsearch : file] ****************************************
    changed: [am-local]

    TASK [artefactual.elasticsearch : file] ****************************************
    changed: [am-local]

    TASK [artefactual.elasticsearch : Configuring open file limits] ****************
    changed: [am-local]

    TASK [artefactual.elasticsearch : lineinfile] **********************************
    changed: [am-local]

    TASK [artefactual.elasticsearch : lineinfile] **********************************
    skipping: [am-local]

    TASK [artefactual.elasticsearch : lineinfile] **********************************
    changed: [am-local]

    TASK [artefactual.elasticsearch : lineinfile] **********************************
    changed: [am-local]

    TASK [artefactual.elasticsearch : lineinfile] **********************************
    changed: [am-local]

    TASK [artefactual.elasticsearch : lineinfile] **********************************
    changed: [am-local]

    TASK [artefactual.elasticsearch : lineinfile] **********************************
    changed: [am-local]

    TASK [artefactual.elasticsearch : include] *************************************
    skipping: [am-local]

    TASK [artefactual.elasticsearch : include] *************************************
    skipping: [am-local]

    TASK [artefactual.elasticsearch : include] *************************************
    skipping: [am-local]

    TASK [artefactual.elasticsearch : include] *************************************
    skipping: [am-local]

    TASK [artefactual.elasticsearch : Configuring Elasticsearch Node] **************
    changed: [am-local]

    TASK [artefactual.elasticsearch : template] ************************************
    changed: [am-local]

    TASK [artefactual.elasticsearch : Ensure Elasticsearch is started on boot] *****
    changed: [am-local]

    TASK [artefactual.percona : include] *******************************************
    included: /home/anusha/Documents/src/REFERENCE/deploy-pub/playbooks/archivematica/roles/artefactual.percona/tasks/install.yml for am-local

    TASK [artefactual.percona : Obtaining percona public key] **********************
    changed: [am-local]

    TASK [artefactual.percona : Adding percona repository] *************************
    changed: [am-local]

    TASK [artefactual.percona : Adding percona repository (use wily packages as xenial package N/A yet)] ***
    skipping: [am-local]

    TASK [artefactual.percona : Update apt cache] **********************************
    ok: [am-local]

    TASK [artefactual.percona : Install percona database server] *******************
    changed: [am-local] => (item=[u'percona-server-server-5.5', u'percona-server-client-5.5', u'percona-toolkit', u'percona-xtrabackup', u'python-mysqldb'])

    TASK [artefactual.percona : Adjust permissions of datadir] *********************
    ok: [am-local]

    TASK [artefactual.percona : Ensure that percona is running] ********************
    ok: [am-local]

    TASK [artefactual.percona : Ensure that percona is enabled] ********************
    ok: [am-local]

    TASK [artefactual.percona : include] *******************************************
    included: /home/anusha/Documents/src/REFERENCE/deploy-pub/playbooks/archivematica/roles/artefactual.percona/tasks/configure.yml for am-local

    TASK [artefactual.percona : Update the my.cnf] *********************************
    changed: [am-local]

    TASK [artefactual.percona : include] *******************************************
    included: /home/anusha/Documents/src/REFERENCE/deploy-pub/playbooks/archivematica/roles/artefactual.percona/tasks/secure.yml for am-local

    TASK [artefactual.percona : Set the root password] *****************************
    changed: [am-local] => (item=am-local)
    changed: [am-local] => (item=127.0.0.1)
    changed: [am-local] => (item=::1)
    changed: [am-local] => (item=localhost)

    TASK [artefactual.percona : Set the root password] *****************************
    skipping: [am-local] => (item=127.0.0.1) 
    skipping: [am-local] => (item=::1) 
    skipping: [am-local] => (item=localhost) 

    TASK [artefactual.percona : Copy .my.cnf file into the root home folder] *******
    changed: [am-local]

    TASK [artefactual.percona : Ensure anonymous users are not in the database] ****
    changed: [am-local] => (item=am-local)
    changed: [am-local] => (item=localhost)

    TASK [artefactual.percona : Remove the test database] **************************
    changed: [am-local]

    TASK [artefactual.percona : include] *******************************************
    included: /home/anusha/Documents/src/REFERENCE/deploy-pub/playbooks/archivematica/roles/artefactual.percona/tasks/databases.yml for am-local

    TASK [artefactual.percona : Make sure the MySQL databases are present] *********
    changed: [am-local] => (item={u'collation': u'utf8_general_ci', u'name': u'MCP', u'encoding': u'utf8'})

    TASK [artefactual.percona : include] *******************************************
    included: /home/anusha/Documents/src/REFERENCE/deploy-pub/playbooks/archivematica/roles/artefactual.percona/tasks/users.yml for am-local

    TASK [artefactual.percona : Make sure the MySQL users are present] *************
    changed: [am-local] => (item={u'host': u'localhost', u'pass': u'demo', u'name': u'archivematica', u'priv': u'MCP.*:ALL,GRANT'})

    TASK [artefactual.gearman : Install gearman packages] **************************
    changed: [am-local] => (item=[u'gearman-job-server', u'gearman-tools'])

    TASK [artefactual.gearman : Populate gearman defaults] *************************
    changed: [am-local]

    TASK [artefactual.gearman : Install upstart service] ***************************
    changed: [am-local]

    TASK [artefactual.gearman : Ensure that gearman is enabled and running] ********
    ok: [am-local]

    RUNNING HANDLER [artefactual.elasticsearch : Restart Elasticsearch] ************
    changed: [am-local]

    RUNNING HANDLER [artefactual.percona : Restart percona] ************************
    changed: [am-local]

    RUNNING HANDLER [artefactual.gearman : Restart gearman] ************************
    changed: [am-local]

    TASK [artefactual.clamav : Install packages required by role (Ubuntu)] *********
    changed: [am-local] => (item=[u'git'])

    TASK [artefactual.clamav : Install clamav packages (Ubuntu)] *******************
    changed: [am-local] => (item=[u'clamav', u'clamav-daemon'])

    TASK [artefactual.clamav : Configure clamav MaxFileSize] ***********************
    fatal: [am-local]: FAILED! => {"changed": false, "failed": true, "msg": "unsupported parameter for module: path"}
      to retry, use: --limit @./singlenode.retry

    PLAY RECAP *********************************************************************
    am-local                   : ok=57   changed=41   unreachable=0    failed=1   

    Vagrant can't use the requested machine because it is locked! This
    means that another Vagrant process is currently reading or modifying
    the machine. Please wait for that Vagrant process to end and try
    again. Details about the machine are shown below:

    Name: am-local
    Provider: virtualbox
    ```
    Ran the clam-av tasks manually 
        From https://github.com/artefactual-labs/ansible-clamav/blob/master/tasks/ubuntu.yml and https://github.com/artefactual-labs/ansible-clamav/blob/master/tasks/download-sigs.yml
    ```
    vagrant ssh
    ls -l /etc/clamav/clamd.conf
    cat /etc/clamav/clamd.conf
    # Need to moidfy values for MaxFileSize, StreamMaxLength and MaxScanSize with values in 
    # https://github.com/artefactual-labs/ansible-clamav/blob/master/defaults/main.yml
    sudo vim /etc/clamav/clamd.conf
    # chnage the values and save file

    # Check the following files exist in /var/lib/clamav/
    #     /var/lib/clamav/bytecode.cvd or /var/lib/clamav/bytecode.cld
    #     /var/lib/clamav/daily.cvd or /var/lib/clamav/daily.cld
    #     /var/lib/clamav/main.cvd or /var/lib/clamav/main.cld

    # If any one of the three files don't exist, clone the artefactual clamav files
    # https://github.com/artefactual-labs/clamav-files.git
    cd /tmp
    git clone https://github.com/artefactual-labs/clamav-files.git
    sudo cp /tmp/clamav-files/bytecode.cvd /var/lib/clamav/
    sudo cp /tmp/clamav-files/daily.cvd /var/lib/clamav/
    sudo cp /tmp/clamav-files/main.cvd /var/lib/clamav/

    # Check the ownership of the files in /var/lib/clamav. 
    # They should be owned by owner: clamav and group: clamav
    ls -l /var/lib/clamav/
    # if not chown -R clamav:clamav /var/lib/clamav

    # Start the clamav deamon
    sudo /etc/init.d/clamav-daemon status
    sudo /etc/init.d/clamav-daemon start

    # Exit from ssh
    exit
    ```
    I commented out clamav from roles in singlenode.yml and re-ran vagrant
    ```
    $ vagrant reload --provision 
    ==> am-local: Attempting graceful shutdown of VM...
    ==> am-local: Checking if box 'ubuntu/trusty64' is up to date...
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
    ok: [am-local]

    TASK [include_vars] ************************************************************
    ok: [am-local]

    TASK [Install packages for development convenience] ****************************
    ok: [am-local] => (item=[u'fish'])

    TASK [artefactual.elasticsearch : Install python-software-properties] **********
    ok: [am-local]

    TASK [artefactual.elasticsearch : Update repositories] *************************

    TASK [artefactual.elasticsearch : Install dependencies] ************************
    ok: [am-local]

    TASK [artefactual.elasticsearch : Install dependencies] ************************

    TASK [artefactual.elasticsearch : Configuring user and group] ******************
    ok: [am-local]

    TASK [artefactual.elasticsearch : user] ****************************************
    ok: [am-local]

    TASK [artefactual.elasticsearch : command] *************************************
    changed: [am-local]

    TASK [artefactual.elasticsearch : Download Elasticsearch deb] ******************
    skipping: [am-local]

    TASK [artefactual.elasticsearch : Uninstalling previous version if applicable] *
    skipping: [am-local]

    TASK [artefactual.elasticsearch : file] ****************************************
    skipping: [am-local]

    TASK [artefactual.elasticsearch : Install Elasticsearch deb] *******************
    skipping: [am-local]

    TASK [artefactual.elasticsearch : file] ****************************************
    ok: [am-local]

    TASK [artefactual.elasticsearch : Configuring directories] *********************
    ok: [am-local]

    TASK [artefactual.elasticsearch : file] ****************************************
    ok: [am-local]

    TASK [artefactual.elasticsearch : file] ****************************************
    ok: [am-local]

    TASK [artefactual.elasticsearch : file] ****************************************
    ok: [am-local]

    TASK [artefactual.elasticsearch : file] ****************************************
    changed: [am-local]

    TASK [artefactual.elasticsearch : file] ****************************************
    changed: [am-local]

    TASK [artefactual.elasticsearch : Configuring open file limits] ****************
    changed: [am-local]

    TASK [artefactual.elasticsearch : lineinfile] **********************************
    ok: [am-local]

    TASK [artefactual.elasticsearch : lineinfile] **********************************
    skipping: [am-local]

    TASK [artefactual.elasticsearch : lineinfile] **********************************
    ok: [am-local]

    TASK [artefactual.elasticsearch : lineinfile] **********************************
    ok: [am-local]

    TASK [artefactual.elasticsearch : lineinfile] **********************************
    ok: [am-local]

    TASK [artefactual.elasticsearch : lineinfile] **********************************
    ok: [am-local]

    TASK [artefactual.elasticsearch : lineinfile] **********************************
    ok: [am-local]

    TASK [artefactual.elasticsearch : include] *************************************
    skipping: [am-local]

    TASK [artefactual.elasticsearch : include] *************************************
    skipping: [am-local]

    TASK [artefactual.elasticsearch : include] *************************************
    skipping: [am-local]

    TASK [artefactual.elasticsearch : include] *************************************
    skipping: [am-local]

    TASK [artefactual.elasticsearch : Configuring Elasticsearch Node] **************
    ok: [am-local]

    TASK [artefactual.elasticsearch : template] ************************************
    ok: [am-local]

    TASK [artefactual.elasticsearch : Ensure Elasticsearch is started on boot] *****
    ok: [am-local]

    TASK [artefactual.percona : include] *******************************************
    included: /home/anusha/Documents/src/REFERENCE/deploy-pub/playbooks/archivematica/roles/artefactual.percona/tasks/install.yml for am-local

    TASK [artefactual.percona : Obtaining percona public key] **********************
    ok: [am-local]

    TASK [artefactual.percona : Adding percona repository] *************************
    ok: [am-local]

    TASK [artefactual.percona : Adding percona repository (use wily packages as xenial package N/A yet)] ***
    skipping: [am-local]

    TASK [artefactual.percona : Update apt cache] **********************************
    ok: [am-local]

    TASK [artefactual.percona : Install percona database server] *******************
    ok: [am-local] => (item=[u'percona-server-server-5.5', u'percona-server-client-5.5', u'percona-toolkit', u'percona-xtrabackup', u'python-mysqldb'])

    TASK [artefactual.percona : Adjust permissions of datadir] *********************
    ok: [am-local]

    TASK [artefactual.percona : Ensure that percona is running] ********************
    ok: [am-local]

    TASK [artefactual.percona : Ensure that percona is enabled] ********************
    ok: [am-local]

    TASK [artefactual.percona : include] *******************************************
    included: /home/anusha/Documents/src/REFERENCE/deploy-pub/playbooks/archivematica/roles/artefactual.percona/tasks/configure.yml for am-local

    TASK [artefactual.percona : Update the my.cnf] *********************************
    ok: [am-local]

    TASK [artefactual.percona : include] *******************************************
    included: /home/anusha/Documents/src/REFERENCE/deploy-pub/playbooks/archivematica/roles/artefactual.percona/tasks/secure.yml for am-local

    TASK [artefactual.percona : Set the root password] *****************************
    ok: [am-local] => (item=am-local)
    ok: [am-local] => (item=127.0.0.1)
    ok: [am-local] => (item=::1)
    ok: [am-local] => (item=localhost)

    TASK [artefactual.percona : Set the root password] *****************************
    skipping: [am-local] => (item=127.0.0.1) 
    skipping: [am-local] => (item=::1) 
    skipping: [am-local] => (item=localhost) 

    TASK [artefactual.percona : Copy .my.cnf file into the root home folder] *******
    ok: [am-local]

    TASK [artefactual.percona : Ensure anonymous users are not in the database] ****
    ok: [am-local] => (item=am-local)
    ok: [am-local] => (item=localhost)

    TASK [artefactual.percona : Remove the test database] **************************
    ok: [am-local]

    TASK [artefactual.percona : include] *******************************************
    included: /home/anusha/Documents/src/REFERENCE/deploy-pub/playbooks/archivematica/roles/artefactual.percona/tasks/databases.yml for am-local

    TASK [artefactual.percona : Make sure the MySQL databases are present] *********
    ok: [am-local] => (item={u'collation': u'utf8_general_ci', u'name': u'MCP', u'encoding': u'utf8'})

    TASK [artefactual.percona : include] *******************************************
    included: /home/anusha/Documents/src/REFERENCE/deploy-pub/playbooks/archivematica/roles/artefactual.percona/tasks/users.yml for am-local

    TASK [artefactual.percona : Make sure the MySQL users are present] *************
    ok: [am-local] => (item={u'host': u'localhost', u'pass': u'demo', u'name': u'archivematica', u'priv': u'MCP.*:ALL,GRANT'})

    TASK [artefactual.gearman : Install gearman packages] **************************
    ok: [am-local] => (item=[u'gearman-job-server', u'gearman-tools'])

    TASK [artefactual.gearman : Populate gearman defaults] *************************
    ok: [am-local]

    TASK [artefactual.gearman : Install upstart service] ***************************
    ok: [am-local]

    TASK [artefactual.gearman : Ensure that gearman is enabled and running] ********
    ok: [am-local]

    TASK [geerlingguy.nodejs : include] ********************************************
    skipping: [am-local]

    TASK [geerlingguy.nodejs : include] ********************************************
    included: /home/anusha/Documents/src/REFERENCE/deploy-pub/playbooks/archivematica/roles/geerlingguy.nodejs/tasks/setup-Debian.yml for am-local

    TASK [geerlingguy.nodejs : Ensure apt-transport-https is installed.] ***********
    ok: [am-local]

    TASK [geerlingguy.nodejs : Add Nodesource apt key.] ****************************
    ok: [am-local]

    TASK [geerlingguy.nodejs : Add NodeSource repositories for Node.js.] ***********
    ok: [am-local] => (item=deb https://deb.nodesource.com/node_8.x trusty main)
    ok: [am-local] => (item=deb-src https://deb.nodesource.com/node_8.x trusty main)

    TASK [geerlingguy.nodejs : Update apt cache if repo was added.] ****************
    skipping: [am-local]

    TASK [geerlingguy.nodejs : Ensure Node.js and npm are installed.] **************
    ok: [am-local]

    TASK [geerlingguy.nodejs : Define nodejs_install_npm_user] *********************
    ok: [am-local]

    TASK [geerlingguy.nodejs : Create npm global directory] ************************
    ok: [am-local]

    TASK [geerlingguy.nodejs : Add npm_config_prefix bin directory to global $PATH.] ***
    ok: [am-local]

    TASK [geerlingguy.nodejs : Ensure npm global packages are installed.] **********

    TASK [geerlingguy.nodejs : Install packages defined in a given package.json.] **
    skipping: [am-local]

    TASK [artefactual.archivematica-src : Load OS-specific vars] *******************
    ok: [am-local]

    TASK [artefactual.archivematica-src : Set fact: type of environment] ***********
    ok: [am-local]

    TASK [artefactual.archivematica-src : Install necessary packages required by this role] ***
    ok: [am-local] => (item=[u'python-pycurl', u'git', u'python-mysqldb'])

    TASK [artefactual.archivematica-src : Include common.yml common tasks for all components] ***
    included: /home/anusha/Documents/src/REFERENCE/deploy-pub/playbooks/archivematica/roles/artefactual.archivematica-src/tasks/common.yml for am-local

    TASK [artefactual.archivematica-src : Ensure pip is not installed from packages] ***
    ok: [am-local] => (item=[u'python-pip', u'python2-pip'])

    TASK [artefactual.archivematica-src : Download get-pip.py] *********************
    ok: [am-local]

    TASK [artefactual.archivematica-src : Install pip with get-pip.py] *************
    changed: [am-local]

    TASK [artefactual.archivematica-src : Install virtualenv with pip] *************
    ok: [am-local] => (item=virtualenv)

    TASK [artefactual.archivematica-src : Create user archivematica] ***************
    ok: [am-local]

    TASK [artefactual.archivematica-src : Add archivematica user permissions in visudo file] ***
    ok: [am-local]

    TASK [artefactual.archivematica-src : Expand archivematica_src_dir] ************
    ok: [am-local]

    TASK [artefactual.archivematica-src : Create archivematica_src_dir] ************
    ok: [am-local]

    TASK [artefactual.archivematica-src : set_fact] ********************************
    ok: [am-local]

    TASK [artefactual.archivematica-src : set_fact] ********************************
    skipping: [am-local]

    TASK [artefactual.archivematica-src : include] *********************************
    included: /home/anusha/Documents/src/REFERENCE/deploy-pub/playbooks/archivematica/roles/artefactual.archivematica-src/tasks/ss-main.yml for am-local

    TASK [artefactual.archivematica-src : Checkout archivematica-storage-service code] ***
    ok: [am-local]

    TASK [artefactual.archivematica-src : Ensure the source code is readable by all] ***
    ok: [am-local]

    TASK [artefactual.archivematica-src : include ss-osdeps.yml] *******************
    included: /home/anusha/Documents/src/REFERENCE/deploy-pub/playbooks/archivematica/roles/artefactual.archivematica-src/tasks/ss-osdeps.yml for am-local

    TASK [artefactual.archivematica-src : set_fact] ********************************
    ok: [am-local]

    TASK [artefactual.archivematica-src : create temp directory in local machine to store osdeps files] ***
    changed: [am-local -> 127.0.0.1]

    TASK [artefactual.archivematica-src : stat for osdeps file] ********************
    ok: [am-local]

    TASK [artefactual.archivematica-src : set_fact osdeps] *************************
    ok: [am-local]

    TASK [artefactual.archivematica-src : fetch dependencies files from source code repository to local machine] ***
    changed: [am-local]

    TASK [artefactual.archivematica-src : include variables from retrieved dependencies files in namespace storage_service] ***
    An exception occurred during task execution. To see the full traceback, use -vvv. The error was: AttributeError: 'NoneType' object has no attribute 'startswith'
    fatal: [am-local]: FAILED! => {"failed": true, "msg": "Unexpected failure during module execution.", "stdout": ""}
        to retry, use: --limit @./singlenode.retry

    PLAY RECAP *********************************************************************
    am-local                   : ok=78   changed=7    unreachable=0    failed=1   

    Ansible failed to complete successfully. Any error output should be
    visible above. Please fix these errors and try again.
    ```

5. SSH into vagrant machine
```
$ vagrant ssh
```



