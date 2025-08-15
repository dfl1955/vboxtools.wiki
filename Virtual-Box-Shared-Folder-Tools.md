There a series of tools collected in this repo for managing shared folders in virtual box. 

I have been careless with version control

mountcommon & vbshares.service are related, but am unsure if they are needed any more. Changing the permissions on the mount points seems to be sufficient, provided the code in add2vboxsfgroup is run i.e. the permissions for the mountpoint work for the development user.

mountvbshares was the original lsb compliant service daemon. Probably should be deprecated

Dave 15 Aug 2025