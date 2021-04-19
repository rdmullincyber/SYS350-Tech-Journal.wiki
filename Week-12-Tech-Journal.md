# ADDS LAB

There is no video this lab this week! I beleive most of this was quite easy to show my progress and completion via photos, so I will be using them today!

# 04/18/21
## Creating ADFS and repurposing my AD box into DC01
* To start this lab, I needed to create two new windows server, that being DC01 to be my main Domain Controller, while ADFS would be used for a secondary DC if the first one goes down and would be used for other services. However, out of interest for time, I still had my box that I called AD from a while ago. This was used so I could use DNS across my boxes, so I simply renamed the computer to be DC01 and took a snip of my DNS. I did this because when I promote this to a DC, it isn't going to be using the same DNS I have been using all of this time. So with both of these taken care of, I went ahead and went into the server manager and went into the add roles and features. Under the features section is what I was looking for, the Active Directory Domain Services feature. I clicked on it and then proceeded to go through the installation of it.

* Once the installation was done, I had to create my new Domain. I proceeded to click on create a new forest and named it mullin.local. I then simply went through the rest of the wizard, set up a recovery password, specify functional level, specify netBIOS, the usual stuff when promoting something into a DC. Anyways, once that was done, I let the computer reset itself in order to apply my changes, and once done, I logged back in and proceeded to recreate my DNS records under my new domain.

* With my primary DC all set up, I went ahead and created the ADFS VM. To do this, I just went into my ESXi and then clicked on create new VM. I gave it the same Specs as my DC01 box, and made sure to attach the windows server ISO to the CD so when I boot this up, I can go through the windows installation process. This has been covered on my page before, so I will not cover it here, the only thing you need to know is it did take a while to go through as windows normally does, and once done, I logged in as usual!

* Much like with my DC box, I went through the process of renaming my box to be ADFS and then went into the windows server manager to add the AD DS role again. However this time, when going through the process of setting up the AD DS, I made ADFS join an existing domain, my Mullin.Local that I just got done creating! I went through most of the same process as above and once finished, I went to the Active Directory Users and Computers to verify that they were both under Domain Controllers, and they were! Now I can start on the next part of the lab!

![](https://github.com/rdmullincyber/SYS350-Tech-Journal/blob/main/DC/DC-1.PNG)

## Creating new Users and Groups

* The first thing I need to do is create two new users. One which would be an domain admin user and one that would be just a normal domain user. Since I am still under the AD Users and Computers, I just went down to the users section and then right clicked on the empty space to create a new user! I named the first one ryan.mullin-adm and the second one ryan.mullin. After creating them and giving them proper passwords, I right clicked on each user to go to properties. Under properties, I went to the "Member Of" section to add them to the proper groups, that being domain user and domain admin. It looked like this below once I was done.

![](https://github.com/rdmullincyber/SYS350-Tech-Journal/blob/main/DC/DC-2.PNG)

![](https://github.com/rdmullincyber/SYS350-Tech-Journal/blob/main/DC/DC-3.PNG)

* With this done, I can now create two new groups which I will be needing to have for later in this lab, that being a vCenter-admin and a vCenter-readonly. This will be used for my VCSA box for both of my new users, with ryan.mullin-adm being under vCenter admin and ryan.mullin being under vCenter readonly. To create a new group, it is much like the process of creating new users, but this time just choosing group, making sure it is a security group and then giving them proper names. After this was done, I went to the properties section again of both users to add them under the correct groups!

![](https://github.com/rdmullincyber/SYS350-Tech-Journal/blob/main/DC/DC-4.PNG)

![](https://github.com/rdmullincyber/SYS350-Tech-Journal/blob/main/DC/DC-5.PNG)

## Changing FSMO
* By default, all of the FSMO rules are under my main DC, DC01, however we are going to change this so ADFS takes over some of the other roles. The two roles ADFS will be inheriting is Domain naming master and Infrastructure master.

* To change the Naming Master, we must go under AD Domain and Trusts, and once under there right click on where it lists the domain. From there, we can click on change active directory domain controller and choose our ADFS DC! From there, we go under Operations Master by right clicking on our domain again and then press change to make sure it changes from DC to ADFS.

* To change Infrastructure, we follow most of the same instructions as above, but this time we go to AD Users and Computers. Right click on the domain, change it to ADFS and then confirm under operations master!

* To see if the changes fully went through, open up powershell and then run the command **netdom query fsmo**. Once you run this you should see both Domain naming and Infastructure has changed to ADFS!

![](https://github.com/rdmullincyber/SYS350-Tech-Journal/blob/main/DC/DC-6.PNG)

## Adding our Domain to VCSA
* Now this process ended up taking a bit longer due to me making a small mistake I didn't realize until much later, but overall this process is not that difficult. To start, on my MGMT box I went ahead and logged into my VCSA. Once inside, I logged in and clicked on the menu. Once I clicked on it I went under administration and went to configuration. In this menu, there is an option called Active Directory Domain, here is where we can Join the AD by typing in the domain name, and choosing a proper domain user to allow the join to happen. Once done, make sure to go under **IDENTITY SOURCES**. This is the problem that ended up taking me forever to find out. You need to add your domain here by clicking on Add Identity Source and choosing your new Domain. Without this, you can't go to Global Permissions and add the new permissions to allow our ryan.mullin and ryan.mullin-adm account to login to the VCSA. But before this, we need to restart our VCSA VM!

*Once done resetting, go udner Global Permissions, also under the administration section and then add 2 new permissions. The first one being for the vCenter-admin and make sure to give it the Administrator Role. The second one being the vCenter-readonly and again, make sure it has the Read-Only role. With this done, we can go ahead and log into both of the users that we just created! You can see below that they have different permissions just like we specified. And with that, this lab is done!

![](https://github.com/rdmullincyber/SYS350-Tech-Journal/blob/main/DC/DC-9.PNG)

![](https://github.com/rdmullincyber/SYS350-Tech-Journal/blob/main/DC/DC-10.PNG)

![](https://github.com/rdmullincyber/SYS350-Tech-Journal/blob/main/DC/DC-11.PNG)

![](https://github.com/rdmullincyber/SYS350-Tech-Journal/blob/main/DC/DC-7.PNG)

![](https://github.com/rdmullincyber/SYS350-Tech-Journal/blob/main/DC/DC-8.PNG)


