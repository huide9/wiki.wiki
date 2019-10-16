[installation](installation)

# installation
error:  `wget -q -O - https://pkg.jenkins.io/debian/jenkins-ci.org.key | sudo apt-key    add -`
or get key from google:

'''gpg: no valid OpenPGP data found'''

Can be separated into:
```
wget -q -O - https://pkg.jenkins.io/debian/jenkins-ci.org.key
sudo apt-key add jenkins-ci.org.key
```