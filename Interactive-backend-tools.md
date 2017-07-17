The following videos show how to use interactive tools to perform backend maintenance that cannot be done using the dashboard web interface. These operations include restarting the dashboard, resetting the administrator password, and configuring data shares.

To view a video, click on the image.

## Share configuration: how to connect to shares or reconfigure existing shares (e.g., if your share's password changes)

To configure shares, log into the dashboard virtual machine (using "`vagrant ssh`") and run `ifcb-share-config`.

> Note: when you enter the server name, username and password, do not use the example ones from the video; use the name of your computer that the share is on, and the username and password required to connect to it.

To indicate that you want to access a share on another computer (such as the one that the virtual machine is running on), select "Computer". If you are trying to mount an IFCB's data drive (not recommended unless you know how to configure acquisition code), select "IFCB".

[![IFCB dashboard share configuration](https://img.youtube.com/vi/zhzmcZonu5A/0.jpg)](https://www.youtube.com/watch?v=zhzmcZonu5A)

## Share configuration: if you had set up shares before the share configuration tool was released

This is what `ifcb-share-config` will do if you had set up shares previously without using the tool. You can keep your old share configurations and then use the config tool later to modify them.

[![IFCB dashboard share configuration existing shares](https://img.youtube.com/vi/L8bC08DtJ8I/0.jpg)](https://www.youtube.com/watch?v=L8bC08DtJ8I)

## Password reset tool

Log into the dashboard virtual machine and run `ifcb-reset-password`.

[![IFCB dashboard password reset tool](https://img.youtube.com/vi/rmCRmXSHaCE/0.jpg)](https://www.youtube.com/watch?v=rmCRmXSHaCE)

## Dashboard restart tool

Log into the dashboard virtual machine and run `ifcb-dashboard-restart`.

[![IFCB dashboard restart tool](https://img.youtube.com/vi/KPnwv579fd8/0.jpg)](https://www.youtube.com/watch?v=KPnwv579fd8)

