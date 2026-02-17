# WAZUH INSTALLATION

## steps

```
curl -sO https://packages.wazuh.com/4.3/wazuh-install.sh
sudo bash ./wazuh-install.sh -a -i
```
after this runs it will give you the user and the pas

---
after setting up the group and you start setting up agent you will need to run these commands 

```
sudo yum install chkconfig
sudo WAZUH_MANAGER='172.16.200.10' \
WAZUH_AGENT_GROUP='linux' \
yum install https://packages.wazuh.com/4.x/yum/wazuh-agent-4.3.11-1.x86_64.rpm
sudo systemctl daemon-reload
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent
```
then we tested it out by trying to ssh with a fake user and saw the security event pop up