# Advanced PowerCLI Script

For my final project, I decided to look into creating a large PowerCLI script, to accomplish some remote tasks for your vSphere server! Overall, the script is pretty long, but if you have a knowledge within the field of Enterprise Virtualization, this shouldn't be that bad at all for someone to understand!

# Where would you use this script?

Overall, I designed this script to be used on any device! So you can go ahead and put this inside of your own environment right now if you want and give it a run! All you need in order to run my script is an end device and a vSphere server. As long as you have both of these devices, and that they can both communicate with each other, you should be able to run this script! For the sake of clarity, I will show you a diagram for my environment. I remote into the Champlain network using viewportal.champlain.edu. From there, I connect to my ESXi Server, 192.168.3.22, this is part of my Mullin.Local environment and part of the foster environment. Once I connected to the ESXi Server, I connected to my MGMT box, where I run all of my Scripts from that affect the VCSA box, which manages my entire mullin.local network.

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


