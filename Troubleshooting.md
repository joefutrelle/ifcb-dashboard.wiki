## Cannot mount data directories or instrument data share

If you used the share configuration tool described in [[Interactive backend tools]] to configure data directories or the instrument data share on your virtual machine, but are still not seeing the files, there could be several reasons:

1. The share is not up
1. There is a mistake in the share configuration

### Make sure your share is up

To test if the share is up, try connecting to it from another Windows machine using Windows Explorer. If you can do that, the share is up and should be able to be mounted on the virtual machine. If not, you will need to work on bringing the share up and making sure it is accessible to your Windows host.

### Make sure you can connect to your share

To see if you can connect to your share, re-run the share configuration tool and re-enter your information. The tool should attempt to connect and list available shares, and allow you to select the correct one.
