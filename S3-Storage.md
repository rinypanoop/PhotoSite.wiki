# Introduction

Amazon Simple Storage Service(S3) is a storage for the Internet. Using the web services interface provided, we can store and retrieve any amount of data, at any time, from anywhere on the web. You need to create a bucket in S3 to store data like photos, videos, documents etc. You can create more than one bucket to organize your data.

This document describes how to create a bucket and upload data(photos for Photosite)into S3.

# Upload to S3

Photosite project required to store images in S3 and use those images in the Photosite web application. Following steps shows, how to upload images to S3.


## STEP 1: 
Open Amazon S3 web interface to create buckets. This can be accessed/navigated from Services in AWS console.


![https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/s3/S3-1.png](https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/s3/S3-1.png)



## STEP2: 
Create a bucket for your data by providing a name for the bucket.


![https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/s3/S3-2.png](https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/s3/S3-2.png)



## STEP 3: 
Customize the bucket configuration details as needed.


![https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/s3/S3-3.png](https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/s3/S3-3.png)



## STEP 4: 
Create a folder within bucket for better organization of images.


![https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/s3/S3-4.png](https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/s3/S3-4.png)



## STEP 5: 
Upload images to S2 bucket from local computer.


![https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/s3/S3-5.png](https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/s3/S3-5.png)



## STEP 6: 
Make the images public to access them without authentication.


![https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/s3/S3-6.png](https://raw.githubusercontent.com/rinypanoop/PhotoSite/master/screenshots/s3/S3-6.png)



# Access Images

S3 provides a URL to every image and that can be used within application to access the image.

Eg: [https://s3.amazonaws.com/csueb.fall.2020/PhotoSite/bieber1.jpg](https://s3.amazonaws.com/csueb.fall.2020/PhotoSite/bieber1.jpg)

