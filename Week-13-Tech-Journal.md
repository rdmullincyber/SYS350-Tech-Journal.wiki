# ADCS/ADFS/Sites and Services LAB

There is no video this lab this week! I believe most of this was quite easy to show my progress and completion via photos, so I will be using them today! This Tech journal is also combining two labs, as I believe this would be the easiest way to show everything I had to do this week.

# 04/26/21
## Sites and Services
* To start off, we need to configure sites and services on our main DC. To do this we need to open the Sites and Services MMC on the DC, you can access this by going into the search bar and then type in **sites & services** and the MMC should pop up for you to click on.

* Once inside of this MMC, we need to create a couple of sites. We were provided a topology to base this off of, but in essence, we need to create 7 different websites, that being Vermont, UK, Asia, Texas, Alaska, South America and Australia. All we need to do to create these is navigate on the right side of the MMC and find the **sites** folder. Once you find that, right click on it and you can proceed to go through the process of entering in the names of the new site and then click ok when you are done!

* Now that we have created the sites, we need to create subnets to go alongside of them. To do this, we need to right click on the **subnets** folder, hover over new and then click on **subnet**. This is going to be a much longer process, as some of these sites require two subnets, these are the subnets that we needed to fill out and the associated site below:

```
Vermont: 172.16.1.0/24
UK: 172.17.1.0/24, 172.17.2.0/24
Texas: 192.168.10.0/24, 192.168.11.0/24
Alaska: 192.168.20/24
South America: 10.1.1.0/24, 10.1.2.0/24
Asia: 10.2.1.0/24, 10.2.2.0/24
Australia: 172.20.1.0/24
```

* Despite taking a bit of time, it ended up being quite easy to set up. For reference, here is the first screenshot needed for this assignment, this will show you all of the websites that I have created, the subnets created and you can see that they are correctly assigned to the right website:

![](https://github.com/rdmullincyber/SYS350-Tech-Journal/blob/main/ADFS/5.PNG)

* We are almost done with the sites and services, the only thing we need to do now is to create connections between all of them. To do this, we need to create site links and site bridges. Site links are for sites directly connected with each other, and bridges are used to connect sites that are not directly connected to each other, or in easier terms, they may have another site between each other, resulting in a bridge needed. To create them, we need to go the inter-site transport folder and then go and right click on **IP**. Once we have done this, we are given the option to create Site-Links and Site-Bridges. We are going to need to create two Site-Links. The first one being all of the ones that the Vermont website can directly connect to, that being Texas, UK, Asia, South America and Australia. Because Vermont does not have a direct connection to Alaska, it can not be put here. For this, we need to create the other Site-Link, that being one for Texas and Alaska, as they have a direct connection to each other, and thus can be used to create the Site-Bridge between the two Site-Links we have made. Overall, this was pretty simple, and you can see all of the Links and Bridges I made below. With that, I am done with this lab and time to move onto the next one.

![](https://github.com/rdmullincyber/SYS350-Tech-Journal/blob/main/ADFS/6.PNG)

## ADCS/ADFS
* This lab is one that would be quite foolish of me to go ahead and repeat all of my steps to be fair, as we were given documentation to explicitly follow throughout the whole time. For this reason, I will be linking the documents I followed below, and then commenting on when I had issues as it would be the easiest to write about.

* To create ADCS, I followed this link: https://www.virtuallyboring.com/setup-microsoft-active-directory-certificate-services-ad-cs/

* Overall, the ADCS part was quite easy, I was able to follow all of the directions quite easily and was able to grab a screen shot of my new CA template and the Issued Certificates for my two DC's. I will show that at the end however, to keep deliverables and writing seperatley.

* To create ADFS, I followed these links:
https://www.virtuallyboring.com/how-to-setup-microsoft-active-directory-federation-services-adfs/
https://nolabnoparty.com/en/adfs-3-0-ssl-certificate-signing-request-pt-2/
http://www.the-teqnician.nl/wp/2017/01/adfs-on-w2016-idpinitiatedsignon-aspx-page-is-by-default-disabled/

* The first link took me throughout the whole process, while the second link was to create my signed certificate, and the last was to enable the login page. Following the first link, the installation went quite well, but when I needed to make my Cert, that is when I had some issues. I could make the Cert request just fine, but I had issues following the instructions above when it came to self signing the cert. It took a while, but after some time, I just simply moved on and began to export my Cert by following the export instructions down further on the second link. From there, I had some more issues following the post installation of ADFS. First, the wizard had a hard time creating a service account and then using it to deploy the ADFS, so I had to go ahead and create one manually to then select for the wizard to use. After that, I had issues connecting to my web page, it wasn't until me realizing that I had to reset the DC that it actually worked. However, I never got the login page, until I realized I skipped over the third link, I then typed in the PowerShell command and was able to login just fine! Anyway, here are my deliverables, a Successful Sign On, My new CA template and my SA!

![](https://github.com/rdmullincyber/SYS350-Tech-Journal/blob/main/ADFS/1.PNG)
![](https://github.com/rdmullincyber/SYS350-Tech-Journal/blob/main/ADFS/2.PNG)
![](https://github.com/rdmullincyber/SYS350-Tech-Journal/blob/main/ADFS/3.PNG)
![](https://github.com/rdmullincyber/SYS350-Tech-Journal/blob/main/ADFS/4.PNG)

## ADCS/ADFS Questions
* What else is installed and configured when setting up ADFS? How do you think this is leveraged?: When you install ADFS, there are four main components. The AD, which provides information to be used throughout the entire Domain. The Federation Server, which contains the tools needed to manage federated trusts between partners. It processes request from external users and hosts a security token that issues them based on verification of credentials. The Federation Server Proxy is deployed on the external parts of the organization and acts as a man in the middle where users will request tokens. Last there if the ADFS web server where the users log in from.

* What is the purpose of Device Registration? When you go through Device Registration with ADFS, it is so you can utilize Workplace Join, which can make it so users that register their devices so that they can be created and known within your DC/Domain.

* What is the KDC Root Key and how is it leveraged in ADFS?: KDC is the Key Distribution Center, it can create and manage passwords for the gMSA and it shares secrets with other KDS instances inside of the current domain. The values also can change from time to time within the ADFS for increased security, and this help let the other instances know about it.

* Why would you use a service account for ADFS and ADCS? Service Accounts provide more security than regular accounts that you would use to sign in and access the DC with. They are used by services to make changes to the OS, server or other services. This makes it easier for the admins as there is less that they would directly need to do.

