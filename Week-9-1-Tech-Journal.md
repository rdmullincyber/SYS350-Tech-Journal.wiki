[![](http://img.youtube.com/vi/kaAyfXS9mq0/0.jpg)](http://www.youtube.com/watch?v=kaAyfXS9mq0 "")

Above is the link to my video going over my deliverables that I needed to do in order to complete the lab. This video goes the process of trying to get my vCenter and my nested ESXI's fully upgraded.

# 04/04/21
## Nested-ESXi Upgrade
* I first needed to navigate over to vSphere Client interface under my VCSA, pretty simple overall, and once I did so, I went to the Update Manager section. So far so good!

* After I have done this, I went ahead and clicked onto the Baselines, and then created a new Baseline Update for the entire cluster to use in order to update the proper version that I am after, which is 6.7!

* Before getting to this though, I needed to make my Baseline correctly, I needed to make sure my Patch Vendor was VMWare, my Product was embeddedEsx 6.7, the Severity was Critical and the Category was Any. Once this was done, I skipped over manual patch options and clicked on Finish once I was done.

* It is now time to update my Nested-ESXi hosts, to do this I went under the Updates tab of my cluster and then clicked on Attached Baselines. Here is where I was able to Attach the new Baseline patch I just named and then once I did that, I should be able to click on the baseline after it gets attached and begin the remediate process! However, this did not work as planned.

* Every time I tried to run through this remediate process, I kept on getting an error that it could not fully download the updates that it needed to. To fix this, I went ahead and SSH'd into my ESXI01 box from MGMT. Here is where I then attempted to ping my other boxes using my FQDN, however when I did, I came up empty handed. This is when I realized, that I must have not assigned my DNS correctly when setting up these boxes!

*  So I went into each of my ESXI boxes, and I changed the DNS to be the correct IP of 10.0.17.4. Once I did this, I SSH'd back into ESXI01 to see if I can ping any of my DNS names, and once I confirmed that, I think I am back on the right track.

* I went ahead and clicked on the remediate button again and once I did that I was able to go through the entire remediation process! Once I did this, I went ahead and clicked on Check Compliance to verify the installation, and once I did that, this part of the Lab was complete.

## vCenter Upgrade
* In order to upgrade my vCenter, I need to navigate to a specific port on my VCSA box, that being port 5480. So ultimately, I went to https://vcenter01.ryan.local:5480 and once I did that I was able to navigate to the Update tab at the bottom.

* Once I did that, I needed to wait for a bit for the rest of the page to populate, and once it id, I was able to find version 6.7.0.47 for my update to choose. Once I clicked on it and choose Stage and Install I went through a small menu. I accepted the EULA, joined the CEIP and clicked on the box that says I backed up my vCenter Server and Databases, even though I did not.

* The installation started, and once I did, I just left my computer for a bit. When I returned, the installation was successful, and to make sure it was, I went to the summary tab where I was able to see that the update was successful! With that, this lab is done.