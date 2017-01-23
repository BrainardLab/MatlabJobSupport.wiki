Here are some instructions for how to mount an S3 bucket on a Mac workstation.  This should be a good way to access renderings and other results from jobs that we run on AWS.

When it works, the S3 bucket will look like it's part of the local file system.  You'll be able to browse the files and open them in the Finder or Matlab.  The data will only be transferred when you actually open a file, so it's OK if you can't fit the whole bucket on your local drive.

# Install Python and AWS Command Line Interface
You'll need the [AWS Command Line Interface](http://docs.aws.amazon.com/cli/latest/userguide/installing.html#install-with-pip).  If you have [pip](https://en.wikipedia.org/wiki/Pip_(package_manager)) installed, then it should be easy:
```
sudo pip install awscli
```

OS X comes with Python, but on my El Capitan install pip was missing.  So I used [Homebrew](http://brew.sh/) to install a regular version of Python that comes with pip:
```
brew install python
```

Then the pip command worked as above.

# Configure AWS Command Line Interface
You also need to configure the AWS Command Line Interface to work with our AWS account:
```
aws configure
```

It will prompt you for some information:
```
AWS Access Key ID: ??? 
AWS Secret Access Key: ??? 
Default region name: us-east-1 
Default output format: json
```

The first two you have to get from the lab's AWS account administrator.  The admin should make you an [IAM](http://docs.aws.amazon.com/IAM/latest/UserGuide/introduction.html) user account and grant you the permission of [AmazonS3FullAccess](http://docs.aws.amazon.com/directoryservice/latest/admin-guide/role_s3_full_access.html).

The default region should be `us-east-1`, and the default output format should be `json`.

# Install osxfuse
You need to have [osxfuse](https://osxfuse.github.io/) installed.  This allows you to mount things on the local file system, without getting involved with the kernel.

Go to the [releases page](https://github.com/osxfuse/osxfuse/releases), download the .dmg, and run the installer.

# Install yas3fs
Now you can install "Yet Another S3 File System", aka [yas3fs](https://github.com/danilop/yas3fs).  It should be easy with pip:
```
sudo pip install yas3fs
```

# Mount an S3 Bucket
Finally, you should be able to mount an S3 bucket.  You need the name of the bucket, for example `render-toolbox-test`.  You also need to pick a local folder where the bucket will show up, for example `~/Desktop/render-toolbox-test`.  You can change either value as needed.
```
yas3fs s3://render-toolbox-test ~/Desktop/render-toolbox-test --mkdir
```

You should see the volume in the Finder, and you should be able to browse and open files.  Browsing might be a little slow and you might have to wait several seconds for all of the files in a folder to appear.  This is expected because S3 is not really a file system and not optimized for browsing folders.

# Unmount an S3 Bucket
When done, you can unmount the bucket:
```
umount  ~/Desktop/render-toolbox-test
rmdir ~/Desktop/render-toolbox-test
```