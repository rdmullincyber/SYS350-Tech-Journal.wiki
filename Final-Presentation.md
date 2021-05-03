# Advanced PowerCLI Script

For my final project, I decided to look into creating a large PowerCLI script, to accomplish some remote tasks for your vSphere server! Overall, the script is pretty long, but if you have a knowledge within the field of Enterprise Virtualization, this shouldn't be that bad at all for someone to understand!

# Where would you use this script?

Overall, I designed this script to be used on any device! So you can go ahead and put this inside of your own environment right now if you want and give it a run! All you need in order to run my script is an end device and a vSphere server. As long as you have both of these devices, and that they can both communicate with each other, you should be able to run this script! For the sake of clarity, I will show you a diagram for my environment. I remote into the Champlain network using viewportal.champlain.edu. From there, I connect to my ESXi Server, 192.168.3.22, this is part of my Mullin.Local environment and part of the foster environment. Once I connected to the ESXi Server, I connected to my MGMT box, where I run all of my Scripts from that affect the VCSA box, which manages my entire mullin.local network.

![](https://github.com/rdmullincyber/SYS350-Tech-Journal/blob/main/Final/Screenshot%20%231.PNG)

# What does the Script do?

When you boot up the script, it first asks you whether or not you are already connected to your VI server, in this case, the VCSA server. I made a dialogue box for it, as long as giving you a yes or no question. If you say yes, that means you have connected to the VI server before, and you do not need to connect to it in order to run the rest of the script. If you say no, it runs the **connect-VIServer** PowerCLI command, which you will need to input the VI server FQDN, the username and the Password. Once you do that, it connects you and then brings you the main menu of the script.

```Powershell
#General Prompt
read-host -Prompt "Welcome to my PowerCLI Script, upon pressing enter we will progress to the rest of the script"

#Connecting to VI server
$title = "Connect to VI server"
$message = "Have you connected to your VI via PowerCLI?"

$yes = New-Object System.Management.Automation.Host.ChoiceDescription "&Yes", `
    "Proceeds to the Main Menu of the Script."

$no = New-Object System.Management.Automation.Host.ChoiceDescription "&No", `
    "Makes you input your VI server and Credentials."

$options = [System.Management.Automation.Host.ChoiceDescription[]]($yes, $no)

$result = $host.ui.PromptForChoice($title, $message, $options, 0) 

switch ($result)
    {
        0 {read-host -Prompt "You selected Yes. We will Proceed to the Main Menu of the Script now."}
        1 {Connect-VIServer}
```

Once you have done that, you are brought to my main menu of the script, I used a function for this called mainMenu, as my script has multiple different menus to go through, and I figured the easiest way to get back to the main menu is to just call it as a function. Here we have 5 options, each I will go into on there own. First, we have the option to grab all of the information of the VMs in our environment, second we have an option to go into the Snapshot menu, which manages information in regards to different snapshots you made of your VMs, next we the Data Store information menu, where you can also manage information about your datastore on your environment. Lastly, we have the Deploy OVA and the Full/Linked Clone option, where we can deploy either of these as VMs in our environment.

```Powershell
function mainMenu {
    # Clear the screen
    clear
    # Create our menus
    write-host "Welcome! Please choose what you would like to do with your VI server below:"
    write-host "1. Grab all of the current VMs within the Environment."
    write-host "2. Go into the Snapshot Menu."
    write-host "3. Get Data Store Information."
    write-host "4. Deploy OVA."
    write-host "5. Full/Linked Clones."
    write-host "[E]xit"
    
    # Prompt the user for a selection
    $user_select = read-host -Prompt "Please select one of the menu options above"
    # Process the user response
```

Let us look at the first option. By pressing one, it will bring us to an if statment that will run the Get-VM command. After this, we are given another dialog box choice, asking us if we want to export this data a CSV or not. This is just a simple yes or no question that gets passed through a switch. You can see if we say yes, it asks where we want to save the CSV file and we can see that it grabs the Name, Powerstate, NumCpu and much more for us to look at in the future if we feel like it. Pretty simple overall.

```Powershell
if ($user_select -eq 1) {
        Get-VM
    $title = "Export your running VMs"
    $message = "Do you want to export your VMs in your environment to a CVS file?"

    $yes = New-Object System.Management.Automation.Host.ChoiceDescription "&Yes", `
        "Proceeds to export your data into a CSV"

    $no = New-Object System.Management.Automation.Host.ChoiceDescription "&No", `
        "Brings you back to Main Menu"

    $options = [System.Management.Automation.Host.ChoiceDescription[]]($yes, $no)

    $result = $host.ui.PromptForChoice($title, $message, $options, 0) 

    switch ($result){
                0 {    $Path = Read-Host -prompt "What and where do you want to put the CSV file, Example: /home/ryan/Desktop/test.csv!"
                write-host "Creating with all settings of your VMs"
                Get-VM | Select Name, PowerState, NumCpu, MemoryGB, Id, Uid, NetworkAdapters, UsedSpaceGB, ProvisionedSpaceGB | Export-Csv -path $Path -NoTypeInformation
                mainMenu
            }
                1 {mainMenu}
            }

        }
```

For our second option, it uses a function that I made called snapShot to take us to the Snapshot menu!

```Powershell
if ($user_select -eq 2) {
    snapShot
        }
```

The snapShot menu lets you create, delete and list out your snapshots. I find this to be quite easy to use as it is much faster than pulling up the GUI to do any of this in my opinion. The first option lets you create a snapshot by asking you for what VM to use, what you want to name it, and then it creates the snapshot asynchronously as it can sometimes take a while to create. The second option, lists out all of the snapshots associated with a specific VM. All you do is give a name and it searches for you. The last option deletes the VM, and it is quite simmilar to how the first option is. Give a VM and a Snapshot name and it deletes it in the background for you. Lastly, there is an option, E, that gives you the choice to go back to the main menu.

```Powershell
#Snapshot Capabilites 
function snapShot {
    # Clear the screen
    clear
    # Create our menus
    write-host "What do you want to do with Snapshots?"
    write-host "1. Create a New Snapshot"
    write-host "2. List Snapshots"
    write-host "3. Delete a Snapshot"
    write-host "[E]xit to Main Menu"
    
    # Prompt the user for a selection
    $user_select = read-host -Prompt "Please select one of the menu options above"
    # Process the user response
    if ($user_select -eq 1) {
        $vm = Read-Host -prompt "What VM do you want to use?"
    $name = Read-Host -prompt "What do you want to name your Snapshot?"
    New-Snapshot -vm $vm -name $name -confirm:$false -runasync:$true
    Read-Host -prompt "Your snapshot is being created asynchronously! Press enter to return to main menu"
    snapShot
        }
    
if ($user_select -eq 2) {
        $vm = Read-Host -prompt "What VM do you want to use?"
    $name = Read-Host -prompt "What Snapshot do you want to view?"
    Get-Snapshot -vm $vm -name $name | select *
    Read-Host -prompt "Here is your information! Press enter to return to main menu"
    snapShot
        }
if ($user_select -eq 3) {
        $vm = Read-Host -prompt "What VM do you want to use?"
    $name = Read-Host -prompt "What Snapshot do you want to delete?"
    Get-Snapshot -vm $vm -name $name | remove-snapshot -confirm:$false -runasync:$true
    Read-Host -prompt "Your snapshot is being deleted asynchronously! Press enter to return to main menu"
    snapShot
        }
    if ($user_select -eq "E") {
        mainMenu
        }
}
```

The third option, back at the main menu, points us to another function I made, called Datastore, which takes us to the Datastore menu!

```Powershell
if ($user_select -eq 3) {
    dataStore
        }
```

The datastore menu gives you a couple of options, such as listing your data stores, list how much space VMs are taking up on a specific datastore, and an option to export Datastore VM information to a CSV. Originally, I was going to have an option to create a Datastore here, but I could not figure it out in the time that I had, so I didn't add it. I technically could add it, but for a demonstration, I really couldn't show it off that well. Anyway, the first option is just a Get-Datastore command which gives you a list of datatstores. The second option allows you to type in a specific datastore, for it to tell you what VM's are on that datatsore as well as the space they take up. The last option, allows you to export that information from choice 2 as a CSV, all you have to do is list what Datastore you want and where to save the file.

```Powershell
#Datastore Capabilites 
function dataStore {
    # Clear the screen
    clear
    # Create our menus
    write-host "What do you want to do with Datastores?"
    write-host "1. List all Datastores"
    write-host "2. List how much space VM's are taking up on a Specific Datastore"
    write-host "3. Export Datastore VM information"
    write-host "[E]xit to Main Menu"
    
    # Prompt the user for a selection
    $user_select = read-host -Prompt "Please select one of the menu options above"
    # Process the user response
    if ($user_select -eq 1) {
        Get-Datastore
	read-host -prompt "Press enter to return to Datastore Menu"
	dataStore
        }
    
if ($user_select -eq 2) {
    $Datastore = Read-Host -prompt "What Datastore do you want to use?"
    Get-Datastore -Name $Datastore | get-vm | select name,usedspacegb
    read-host -prompt "Press enter to return to Datastore Menu"
    dataStore
        }
if ($user_select -eq 3) {
        $Datastore = Read-Host -prompt "What Datastore do you want to use?"
    $Path = Read-Host -prompt "What and where do you want to put the CSV file, Example: /home/ryan/Desktop/test.csv!"
    write-host "Creating with all settings of your VMs"
    Get-Datastore -Name $Datastore | get-vm | Export-csv -path $Path -NoTypeInformation
    read-host -prompt "Press enter to return to Datastore Menu"
    dataStore
        }
    if ($user_select -eq "E") {
        mainMenu
        }
}
```

This brings us to our last two options back at the main menu, that being Deploy OVA and Full/Linked Clone. For Deploy OVA, this took a bit as I tried to put it inside of a Cluster one of my Nested-Esxi's inside of a cluster in VCSA, but that couldn't work because of restrictions they had in regards to **import-vApp**, the command used to deploy an OVA via PowerCLI. So instead, I had to change it to create the OVA on my 192.168.3.22 ESXi Server, which is fine as it still shows up in VCSA, just not under my nested cluster I had made for the class. Anyway, this choice starts off with Asking for a file path to the OVA, which after that asks for you Vhost name, which would be my 192.168.3.22 ESXi Server. Then it asks what datastore to use after printing out a Get-datastore to show you how much space are on them. From there, it asks what VM folder to be put in on VCSA, you need to create a VM folder for this in order for this part of the script to work. After that, it asks what you want to name your OVA VM, and then it takes all of your information and creates the OVA VM for you!

```Powershell
if ($user_select -eq 4) {
    $ova = Read-Host -prompt "File path to OVA. Example /home/ryan/Downloads/Test.ova" 
    $vmhostq = Read-Host -Prompt 'What is your VMhost name'
    $vmhost = Get-VMHost -Name "$vmhostq"
    Get-Datastore
    $datastore = read-host -prompt "What datastore do you want to use"
    $folderq = Read-Host -Prompt 'What is your folder name'
    $folder = Get-Folder -Name "$folderq"
    $name = read-host -prompt "What do you want to name your VM"
    $vmhost | Import-vApp –Source $ova -Datastore $datastore -Name $name -Force
    Read-Host -prompt "Your OVA is being deployer! Press enter to return to main menu"
    mainMenu
        }
```

For the last option, in the main menu, we have Full/Linked Clone which deploys a Full or Linked Snapshot Clone of a VM for you. A full clone is completely independent from the parent VM, while a linked clone still shares information with it such as virtual disks. Going into the actual part of the script though, it first asks what VM you would like to use, and then the Snapshot name you want. From this, it asks you for the Vmhost name, datasotre, Folder to put it into and then it asks for you to create a Full or Linked Clone. If you choose the Linked Clone, it will just create the New-Vm for you using the **new-vm** command, however if you do full, it is a bit different. When you make a VM from a snapshot, it always actually does a linked clone, so you need to anticipate this. The first New-VM line in the full part of the script create the vm, but gives it a .tmp name at the end, as this is only temporary. We can then use this .tmp vm to create a full clone from it, and once that is done, we can delete the .tmp since we have no use for it. With this, that is all of the script.

```Powershell
if ($user_select -eq 5) {
    Get-VM -Server $connection| Select-Object -Property Name,Notes,VMHost,Guest
    $basevmq = Read-Host -Prompt 'Which VM would you like to use'
    $basevm = Get-VM -Name "$basevmq"
    get-snapshot -vm $basevm
    $snapshotq = Read-Host -Prompt 'Which snapshot would you like to use'
    $snapshot = Get-Snapshot -VM $basevm -Name "$snapshotq"
    $vmhostq = Read-Host -Prompt 'What is your VMhost name'
    $vmhost = Get-VMHost -Name "$vmhostq"
    $dstoreq = Read-Host -Prompt 'What is your dstore name'
    $dstore = Get-Datastore -Name "$dstoreq"
    $folderq = Read-Host -Prompt 'What is your folder name'
    $folder = Get-Folder -Name "$folderq"
    $question = Read-Host -Prompt "Would you like to create a Full or Linked Clone? (F or L)"
    if ($question -eq 'L'){
    $newvmq = Read-Host -Prompt 'what do you want to name your new vm'
    $newvm = New-VM -Name "$newvmq" -VM $basevm -LinkedClone -ReferenceSnapshot $snapshot -VMHost $vmhost -Datastore $dstore -Location $folder
    read-host -prompt "Complete"
    }
    if ($question -eq 'F'){
    $newvmq = Read-Host -Prompt 'what do you want to name your new vm'
    $newvm = New-VM -Name "$newvmq.tmp" -VM $basevm -LinkedClone -ReferenceSnapshot $snapshot -VMHost $vmhost -Datastore $dstore -Location $folder
    New-VM -Name "$newvmq" -VM $newvm -VMHost $vmhost -Datastore $dstore -Location $folder
    Remove-VM -VM "$newvmq.tmp" -DeletePermanently
    read-host -prompt "Complete"
    }
```

# Is it practical?

Yes, I think PowerCLI is very practical, and I think parts of this script are too. Being able to create a VM pretty quickly is super nice, and you don't need to go to the GUI every time you want to. However, there are some things that are still better to have a GUI in my opinion, but this goes with everything with automation. You never know if something happened with the script, or you messed up with it, so you need to go in manually and fix something. I had to do it a lot when working with this script actually. Additionally, scripts are only what you can make with it, so you may not know how to do everything with an PowerCLI script just yet. For example, I wanted to add creating vSwitches to this script, but because I couldn't figure it out, I had to scrap that idea. Same with datastores as mentioned earlier. You need to put in a lot of effort to get these scripts to be just as good as accessing it manually, but once you do, I think they easily outclass doing the work yourself. As long as you know what to type in, you are golden.

Here is a link to the script in full: https://github.com/rdmullincyber/SYS350-Tech-Journal/blob/main/Final/test.ps1