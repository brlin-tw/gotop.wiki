Dear maintainer(s), 

[Snaps are universal Linux packages](https://snapcraft.io) that can be installed and run on many GNU+Linux distributions with ease.  I've been following the [Snapcrafters](https://forum.snapcraft.io/t/join-snapcrafters/1325) instructions and [have built a working snap on the Snap Store](https://snapcraft.io/gotop-brlin), you may try it by running the following commands after [installing snapd](https://docs.snapcraft.io/installing-snapd/6735):

    # Install the snap
    sudo snap install --channel=edge gotop-brlin

    # Connect to the required confinement interfaces
    ## Required by "Temperatures" widget
    sudo snap connect gotop-brlin:hardware-observe

    ## Required by "Disk Usage" widget
    sudo snap connect gotop-brlin:mount-observe

    ## Required by "Processes" widget
    sudo snap connect gotop-brlin:system-observe
    
    # Launch the application
    gotop-brlin

I'm also looking forward to working with you to make the packaging work upstream (if you're interested).  You may want to check out the current [packaging recipe](https://github.com/Lin-Buo-Ren/gotop), the [documentation](https://docs.snapcraft.io), registering a developer account on the [Snap Store](https://snapcraft.io/store), and [get in touch with us](https://forum.snapcraft.io) to transfer the work under your control.

Thanks for your time and attention.