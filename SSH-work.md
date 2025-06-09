## SSH Work

1. Enable PubkeyAuthentication in ssh config

```
sed -i 's/#PubkeyAuthentication yes/PubkeyAuthentication yes' /etc/ssh/sshd_config
```

```
cat /etc/ssh/sshd_config | grep -i pub
```

```
systemctl stop sshd
```

```
systemctl start sshd
```

```
systemctl status sshd
```


2. Generate key

```
ssh-keygen -t rsa -b 1024
```
3. Save keys

```
cp -vf /bitroidapps/.ssh/id_rsa.pub /vagrant/uat1_id_rsa.pub
```

```
cp -vf /bitroidapps/.ssh/id_rsa.pub /vagrant/uat2_id_rsa.pub
```

```
cp -vf /bitroidapps/.ssh/id_rsa.pub /vagrant/uat3_id_rsa.pub
```
4. Exchange keys

```
touch ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys
```

```
[uat1]
cat /vagrant/uat2_id_rsa.pub > ~/.ssh/authorized_keys
cat /vagrant/uat3_id_rsa.pub >> ~/.ssh/authorized_keys
[uat2]
cat /vagrant/uat1_id_rsa.pub > ~/.ssh/authorized_keys
cat /vagrant/uat3_id_rsa.pub >> ~/.ssh/authorized_keys
[uat3]
cat /vagrant/uat1_id_rsa.pub > ~/.ssh/authorized_keys
cat /vagrant/uat2_id_rsa.pub >> ~/.ssh/authorized_keys
```

5. remove ssh keys

```
rm -v ~/.ssh/id_rsa ~/.ssh/id_rsa.pub
```

```
cat /dev/null > ~/.ssh/authorized_keys
```