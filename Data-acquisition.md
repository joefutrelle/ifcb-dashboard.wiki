The IFCB dashboard can copy data from your instrument to your specified data directories (see [[Installation]] for details about how to set up time series and data directories). You can configure the dashboard to periodically check for new data on your IFCB and copy it to the appropriate location for your time series.

> Note: the IFCB dashboard will never delete data from your IFCB. To free up space on your IFCB's hard drive, you will need log into your IFCB and manually delete data that you have already copied off of it.

### Set up access to your IFCB's data directory

To connect to your IFCB's data directory, use the share configuration tool described in [[Interactive backend tools]]. On the screen where you can select "Computer" or "IFCB", select "IFCB".

By default, the share configuration tool makes and IFCB's data directory available at `/mnt/ifcb` on your virtual machine. There's usually no reason to change this.

Once you've completed the configuration, check to make sure that it worked by running the command below, which should show you a list of data files (if your IFCB has collected any data):

```
ls /mnt/ifcb
```

If this does not work, there are two possible problems:

1. The IFCB is not accessible over the network
1. The share configuration on the dashboard is incorrect

To check that your IFCB's share is accessible over the network, try connecting to it using Windows Explorer on your computer; if that works, that is not the problem.

To make sure your configuration is correct, re-run the share configuration tool, select "IFCB" again, and re-enter your share information.

### Configure the dashboard for your instrument

In the dashboard, open the administration interface (as described in [[Installation]]), navigate to "Instruments", and click on "Add New Instrument". Give it a short name with no spaces or unusual characters, and enter the pathname of the IFCB's data directory mount point that you set up above (which defaults to `/mnt/ifcb`). Finally, select the time series that you want to add your IFCB's data to, and click "Save".

![add_instrument](https://cloud.githubusercontent.com/assets/2365298/10107610/3c9a8db2-638a-11e5-9397-5b876472c98f.png)

Now, test the acquisition process using the command line on your virtual machine. For example, if you called your instrument "myifcb", run the following command:

```
curl http://localhost:9270/workflow/api/v1/wakeup/ifcb:acq:myifcb > /dev/null
```

If you return to your dashboard, you should see data from the instrument in your time series. If you don't see it immediately, wait a few seconds and reload the dashboard in your browser. If you reload repeatedly for a while and data does not show up, there may be a variety of problems. For example, your data share (not the instrument's data directory, but the one associated with your time series) may not allow you to write data because of permissions.

If you do see new data as a result of this process, you are ready to set up a schedule for automatic acquisition. Decide on how often to check for new data. It is generally not necessary to check more often than once every 20 minutes. To set up this schedule, run the following command on your virtual machine (remember, this is an example, use whatever you called your instrument in place of 'myifcb'):

```
{ crontab -l; echo '*/20 * * * * /usr/bin/curl http://localhost:9270/workflow/api/v1/wakeup/ifcb:acq:myifcb > /dev/null'; } | crontab -
```

> If you want to check more often, substitute a smaller number of minutes in place of '20', for example '*/8' to check every 8 minutes.

To verify this is working, make sure your IFCB is creating new files, wait at least 20 minutes, reload your dashboard, and confirm that newly-collected data is showing up.

Your dashboard will now acquire data from your instrument whenever the virtual machine and dashboard are running, and there is new data to acquire. You will not have to manually copy data from your instrument when the dashboard is acquiring it.