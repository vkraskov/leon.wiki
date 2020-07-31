```
In order to make this demo work a DBA would need to:
1/ have a server (or some machine) with ansible-playbook installed on it ("controller host"). This controller has to have: 
               - ssh access over network to the remote linux servers where oracle needs to be deployed on 
               - oracle rpm package (e.g. oracle-database-ee-19c-1.0-1.x86_64.rpm) downloaded on to controller from oracle site 
                (https://www.oracle.com/database/technologies/oracle19c-linux-downloads.html)
               - downloaded  deployment demo repository from github (https://github.com/vkraskov/leon.git) onto controller   
3/ put a list of remote hosts on which Oracle needs to be installed on into ora_hosts file (there is an example in my repo) 
4/ configure ssh key-based authentication for these remote hosts for a user named "linux" 
               - create "linux" technical account (user) on remote hosts (this account Ansible will uses to access the hosts) 
               - temporarily enable sudo su for "linux" w/o password (/etc/sudoers: "user linux  ALL=(ALL) NOPASSWD: ALL") 
               - create rsa keys (ssh-keygen -t rsa) and put public key under under user "linux" account( ~/.ssh/authorized_keys) 
               - test ssh access from "controller" host to remote hosts w/o passdword (e.g. "ssh linux@zh_ship_ora1 -p 22") 
5/ configure oracle-related  parameters in  vars/default.yml configuration file (example provided in my repo) 
   (in order to set sid, listener port, db charset, db files location & etc) 
6/ checkout the demo video & ask any questions if something not clear ( vkraskov@gmail.com ) 
7/ finally - run "bash deploy_ora19c", which will deploy oracle binaries on to the remote servers and create databases on them 
```