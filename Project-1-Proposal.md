
# Healthy Eating Analysis using Google Vision API

## Summary:

In this project, we create a social application that monitors the eating habits of the user on Facebook. 

### The workflow of the Project :

1. The initial page of the application starts with a Facebook login where the user gives permission to access their photos of their daily food consumption which posted on the timeline.
2. The following page will display the retrieved photos from the user account where user can select the photos of their own choice for analysis.
3. In this step, we verify whether the selected photos are already present in the Google datastore, if not the photo will be sent to Google Cloudvision API.
4. The processed image will be stored as a hash data structure in Google Datastore.
5. We will retrieve the hash data which includes the respective labels of the image from the Datastore.
6. In the user resulting page with the help of the labels, we provide the Analysis report which displays the amount of junk food consumed by the user in his diet.
7. The outcome of the application will identify whether the user is having a healthy diet or not based on cloud vision Api Data.

**Analysis of the sample pictures:**

1.The percentage of Junk food and fast food proves that a person is having an unhealthy diet.

<img width="859" alt="Image (57)" src="https://user-images.githubusercontent.com/71798208/97659896-5feab580-1a2d-11eb-9181-5bf8b650be5e.png">

2.The percentage of Natural Food, Salad, Fruits is high hence it proves that a person is having a healthy diet.

<img width="917" alt="Image (58)" src="https://user-images.githubusercontent.com/71798208/97660561-32067080-1a2f-11eb-9536-eedcb1b49024.png">

## App Mockup:

<img width="917" alt="Image (58)" src="https://github.com/rojabalakrishnan/SocialNetworkAppOnFacebook/blob/main/WhatsApp%20Image%202020-11-03%20at%2011.30.28%20AM.jpeg">

## Login page


<img width="917" alt="Image (58)" src="https://github.com/rojabalakrishnan/SocialNetworkAppOnFacebook/blob/main/Screen%20Shot%202020-11-03%20at%2012.06.32%20PM.png">






