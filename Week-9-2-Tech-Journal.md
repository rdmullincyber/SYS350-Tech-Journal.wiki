[![](http://img.youtube.com/vi/kaAyfXS9mq0/0.jpg)](http://www.youtube.com/watch?v=kaAyfXS9mq0 "")

Above is the link to my video going over my deliverables that I needed to do in order to complete the lab. This video goes the process of trying to decommission my TrueNAS setup

# 04/04/21
## TrueNAS Decommission
* To start this lab, on my MGMT box, I went to the Web GUI for each of my ESXI hosts. Once I arrived there, I needed to navigate to my Storage Tab. Inside of there, I am at the Datastore by default which is perfect for what I need to do.

* The firs thing I did, was I unmounted all of my ISCSI datastores, to do this I right clicked where it said NFS and I then clicked on Unmount, a pretty simple task.

* I was going to do the same with my NFS datastores, however that option was not given to me, since we could unmount or delete them, I ended up deleting them since I did not need them anymore.

* I now need to remove the ISCSI Configuration and the Software Adapters. I once again stay in each of my Nested-ESXI web GUIs and I stayed under the Storage tab. Within there, I went into the Adapters tab and found my vmhba65 adapter and at the top of the screen, configure ISCSI was highlighted at the top. I clicked on that and I was given the option to disable ISCSI, which I proceeded to do for each of my hosts. At this point, I refreshed the storage Adapters and Devices.

* Removing the vSAN VMK adapter was pretty simple as well. I went back to my VCSA GUI and I went to each host's Configure tab. Under here is where the VMKernel adapters section, and under there was the vSAN adapter. All I had to do for this was to click on them and then click on Remove. Once this was done, I am almost finished.

*  The last part of this lab is me needing to get rid of my TrueNAS VM. Under my VCSA console, I turned off the TrueNAS VM, and once I made sure it was turned off, I right clicked on the VM and choose Delete from Disk, completing the lab.