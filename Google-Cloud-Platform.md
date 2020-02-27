# There Is No Cloud, It's Just Someone Else's Computer
_By: Colin Roos_

The "Cloud" is often portrayed as some mystical entity in far-off space, and while the cloud as we know it might not be situated in the room right next door, it's definitely not very mystical. Google Cloud's offerings are some of the most affordable and robust ones out there. They have a ton of options for computing power and storage. Let's get started with the basics:
## Getting an Account
Google Cloud Platform (GCP) has a ton of services available at the [Always Free Tier](https://cloud.google.com/free/docs/gcp-free-tier) in addition to a pretty good free trial. Signing up under your usual Google account and starting a free trial will get you 12 months to spend US$300 in credits.

Go to [console.cloud.google.com](https://console.cloud.google.com/) to set up an account and get going.

## To Compute or Not to Compute
There are several compute offerings on GCP. The most simple is the [Compute Engine](https://cloud.google.com/compute). If you're looking to upgrade from your Google Colab notebooks or your Macbook simply can't train your models fast enough, this is your best bet (at the time of writing).

To provision a new machine, go to the `Navigation Pane` and select `Compute Engine` then `VM Instances`.

Select `Create`. From here, you will have the option to either set up a Virtual Machine (VM) using custom settings, or provision one from the templates available in the Marketplace. Note that some VM  images in the Marketplace cost more than just the underlying hardware, they can also include specialty software licenses. The VM images in the Marketplace provide estimates of their monthly costs but note they are just estimates.

For an ML project, you can provision a blank Linux Debian machine. If I feel inclined, I might add some details for a startup script to install pip, git and other python packages at a later date.

Once you click create, it will take a few moments for the machine to be provisioned and startup, you'll get a notification in the top right bar once it's done.

Once your new VM is provisioned, you will now have the option to open an SSH (Secure Shell?) connection to it and run some scripts. 

The first thing you'll want to do is get git installed. To do so, run these commands:
```
sudo apt update
sudo apt upgrade
sudo apt install git
```
If you're not familiar with git and GitHub, head over to the [Getting Started](https://github.com/MMAI2020/BestPractices/wiki/Git-and-VCS) page for that.

You can then pull your project from GitHub and run your experiments.
```
git clone https://www.github.com/path-to-project/
```
Then run your script as you would on a local machine.
```
python /project/my_great_script.py
```
## But Where's the Data?
We haven't yet talked about where to store things when computing experiments on the cloud. One option, though not a recommended one, is to upload your data directly to the scratch drive of the VM. Alternatively, if your database is small enough, you could store it on GitHub so that it all comes together with the `git clone` operation. But if you can't train this model on your laptop, then chances are you've got a fair bit of data, so enter the next solution, [Cloud Storage Buckets](https://cloud.google.com/storage/docs/creating-buckets).

A great workflow is to store your data in a Storage Bucket, provision a VM, pull your code from GitHub, run the experiments, store the results in your Storage Bucket and delete the VM. This way you're not paying for the cost of holding the disk space that's set aside for the VM. Storage Buckets cost about US$0.03/GB/month, depending on the location that it's provisioned in.

A storage bucket is provisioned pretty much the same as the VM. Use the `Navigation Pane` to find `Storage` then `Browser`. This page will show all your buckets when you have them provisioned.

To create a new bucket, click the `Create Bucket` button at the top of the screen. 

