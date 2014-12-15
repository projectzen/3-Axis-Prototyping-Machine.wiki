# SSH

## Accessing the Beaglebone Black

The Beaglebone Black is accessible both internally to its environment and externally. The process for connecting to it is similar for both environments but differs because of the port that you access it on.

The default, general access user is `machinekit` and should be used for most purposes until individual accounts are created. It will be referred to as `$MACHINE_KIT_USER` in these notes for generalization purposes.

Access is restricted to authorized keys only and public keys must be added before you may connect from a machine.

### External Access

To access the machine from a machine outside of its local network, run

````bash
ssh -p 10001 $MACHINE_KIT_USER@home.nwolff.net
````

### Internal Access

To access the machine from inside of its local network run

````bash
ssh $MACHINE_KIT_USER@192.168.159.55
````

### Adding a new authorized key

Once you are logged into the system, if you desire, you may add a new authorized key for your user. To do this run

````bash
vim ~/.ssh/authorized_keys
````

And add the public key that you wish to use to log into that user.

## Creating new SSH users

To create a new ssh user you must go through the normal procedures of creating a user on the machine. You must ensure that the user is part of the machinekit group. To do this run

````bash
sudo usermod -aG machinekit $NEW_USER
````

Furthermore, as this machine only allows ssh connections with ssh keys, you must add at least one ssh key to the new user's authorized key file. To edit this file run

```bash
vim ~$NEW_USER/.ssh/authorized_keys
```

Add the key to the file and then ensure that that user owns that file by running

````bash
sudo chown $NEW_USER:$NEW_USER ~$NEW_USER/.ssh/authorized_keys
````