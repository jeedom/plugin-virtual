# Virtual Plugin

The **Virtuel** plugin allows you to create virtual devices and virtual commands.

In this documentation, we will refer to a device created by this plugin as a **virtual device**.

A virtual device can be useful for the following purposes:

- consolidate the information and/or actions of multiple physical/virtual devices into a single device,
- Create a device powered by an external power source in Jeedom *(Zibase, IPX800, etc.)*,
- duplicate a device to split it into two, for example,
- Perform a calculation based on multiple device values,
- Perform multiple actions *(macro)*.

>**IMPORTANT**
>
>You should not overuse virtual machines, as they lead to overall overconsumption *(CPU/memory/swap/disk)*, longer latency, wear and tear on the SD card, etc. Therefore, under NO CIRCUMSTANCES should you duplicate (all) devices as virtual machines unless absolutely necessary! Virtual machines are tools to be used sparingly, only when necessary.

# Setup

## Plugin Configuration

This plugin does not require any special configuration and simply needs to be activated after installation.

## Create/Update Jeedom Monitor

Button to create a Jeedom internet device that will provide you with internal information about Jeedom:

- For each plugin that has a daemon, a command to check the daemon's status
- For each plugin that has a daemon, a command to start the daemon
- For each plugin that has a daemon, there is a command to stop the daemon
- Number of available updates
- number of messages in the message center
- Jeedom version
- make a backup
- Start the Jeedom (and plugin) update


## Device Setup

Virtual devices can be accessed from the **Plugins → Programming → Virtual** menu.

Click on a virtual device to access its configuration page:

- **Virtual Device Name**: the name of your virtual device.
- **Parent object**: specifies the parent object to which the device belongs,
- **Category**: the equipment's categories *(it may belong to multiple categories)*,
- **Activate**: turns the device active,
- **Visible**: Makes the device visible on the dashboard.
- **Auto-refresh**: Frequency of updates for info commands *(via cron—a wizard is available by clicking the question mark at the end of the line)*.
- **Return URL**: It is possible to change the value of a virtual piece of information via the API (``http://#IP_JEEDOM#/core/api/jeeApi.php?apikey=#APIKEY_VIRTUEL#&plugin=virtual&type=event&id=#CMD_ID#&value=#VALUE#``)
- **Virtual Device Description**: Allows you to describe the virtual device.

>**TIP**
>
>Regarding the **redirect URL**, be sure to add ``/jeedom`` after ``#IP_JEEDOM#`` if necessary.

In the upper-right corner, you'll find three buttons in addition to those shared by all plugins:

- **Expression**: Opens the expression tester to facilitate the setup of certain virtuals.
- **Template**: Allows you to create a virtual device very quickly by selecting a template.
- **Import Device**: Allows you to automatically duplicate an existing device as a virtual device *(to save time when splitting a device into two, for example)*.

# Commands

When you click the **Commands** tab, you'll see a list of virtual commands:

- **ID**: the command identification number.
- **Name**:
    - **Command Name**: The name displayed on the dashboard.
    - **Icon**: if applicable, the icon representing the command.
    - **Related Info Command** *(actions)*: Allows you to enter the status info command associated with the action command.
- **Type**: the type and subtype,
- **Value**: allows you to set the value of a command based on another command, a key *(when creating a virtual switch)*, a calculation, etc.
- **Settings**:
    - **Status Return Value** & **Time Before Status Return** *(info)*: specifies that the value must return to ``Y``, ``X minutes`` after a change. For example, in the case of a motion detector that only transmits a signal when motion is detected, it is useful to set ``0`` highlighted and ``4`` set so that 4 minutes after motion is detected, the command value returns to ``0`` *(if there have been no other detections since then)*.
    - **Info to update** & **value of the info** *(actions)*: Allows you to specify an info command to update when the command is executed and the value to assign to it.
- **Options**:
  - **Display**: Displays the command on the dashboard.
  - **Log**: Allows you to log the command.
  - **Invert**: Inverts the command value *(info/binary only)*.
  - **Min/Max**: the range of values for the command *(may be left blank—default min: 0, max: 100)*.
  - **Unit**: unit of the command value *(may be empty)*.
  - **List of values**: List of ``valeur|texte`` separated by a ``; (point-virgule)`` *(action/list only)*.
- **Actions**:
    - **Advanced Settings** *(gear icon)*: displays the command's advanced settings *(logging method, widget, etc.)*.
    - **Test**: Allows you to test the command.
    - **Delete** *(minus sign)*: Deletes the command.

>**INFORMATION**
>
>Each virtual device has a **Refresh** command that forces all status information to be updated.

# Examples of virtual devices

## Virtual Switch

To create a virtual switch, you need to add two virtual actions like this:

![virtual5](../images/virtual5.png)

Then you save, and Jeedom will automatically add the virtual information command:

![virtual6](../images/virtual6.png)

Add "action" to the commands ``On`` and ``Off``, command ``Etat`` (this allows Jeedom to link to the status command).

To create a nice-looking widget, you need to hide the status command:

![virtual7](../images/virtual7.png)

Assign a widget that handles status feedback to the two action commands—for example, the “light” widget here. To do this, click the small gear icon next to the command ``On`` and in the second tab, select ``light`` as a widget:

![virtual8](../images/virtual8.png)

Save and do the same for the command ``Off``. And you'll get a nice widget that changes its state when you click it:

![virtual9](../images/virtual9.png)

## Virtual slider

To create a virtual slider, you need to add a virtual action like this:

![virtual12](../images/virtual12.png)

Just like earlier after saving, Jeedom will automatically create the "info" command:

![virtual13](../images/virtual13.png)

And as mentioned earlier, it is recommended to link the action to the status command and hide the status command.

## Toggle switch type

Here's how to create a toggle switch (or push button). To do this, you need to create a virtual action of this type:

![virtual14](../images/virtual14.png)

Then save to see the status command appear:

![virtual15](../images/virtual15.png)

Here, you need to enter the following in the "action" command value: ``not(#[...][...][Etat]#)`` *(replace with your own command)* and link the status to the action command (note: do not hide the status command this time). You must also set the info command to binary type.

## Multiple commands

It's very easy to perform a calculation across multiple commands! Just create a virtual command of type ``info/Numérique`` and enter your calculations in the "Value" field. The expression tester can help you validate your calculations at this step. For example, to calculate the average of two temperatures:

![virtual10](../images/virtual10.png)

There are several steps that need to be done correctly:

- Choose the correct subtype based on the type of information (in this case, calculating the average, so it’s a number),
- Using parentheses in calculations ensures that the result of the operation is correct,
- Properly install the unit,
- Check the box to log the data if necessary.

Here, we'll see how to create a command that turns off two lights. It couldn't be simpler—just create a virtual command of the type ``action/Défaut`` and to separate the two commands with a ``&&`` :

![virtual11](../images/virtual11.png)

It is essential that the command's subtype match the subtypes of the controlled commands. Therefore, all commands in the value field must have the same subtype *(all "other," all "slider," all "color," etc.)*.

## Virtual status feedback

When using a device that does not provide status feedback, and if that device is commanded solely by Jeedom, it is possible to set up virtual status feedback. To do this, you must create a virtual device that includes the action commands (e.g., On & Off) for the device and has an info command (the status). You must then fill in the Parameter column for each action command by selecting the name of the info command (status) and specifying the value it should take.

We can also imagine a virtual device that performs actions on several lights (actions separated by &&) and thus provides a status for this general command.
