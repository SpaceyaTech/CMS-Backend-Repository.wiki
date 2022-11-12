# Introduction
This segment describes the technical aspects of the Open-Source Content Management System that SpaceYaTech is attempting to create.
# High-Level Description Of Product
The SpaceYaTech Content Management system is an open-application that lets users to quickly publish content and share it with easy to their audience. Inspired by existing CMSes like [Hashnode](www.hashnode.com), [Wordpress](www.wordpress.com), [DEV](www.dev.to) and [Joomla](wwww.joomla.com), we felt the need to create an African CMS created by young Africans looking to learn by contributing to Open Source. 
SpaceYaTech opted for a CMS as the debut open source project because of the technicalities involved in creating, maintaining and scaling a CMS. A CMS poses great technical challenges and a great learning opportunity for those looking to grow their tech skills. 
# MVP Minimum Requirements
Before rolling out the first edition of the CMS, the backend team should develop a system that at the bare minimum should: 
* Let Users Create Multiple Accounts Using Their Email Addresses
* Let Users Sign In Into Their Accounts Using Their Email Addresses and Third-Party Authentication Services
* Let Users Customize Their Profiles/Accounts i.e Change Avatars and Bio-Data
* Let Users Create And Persist Content Containing Different Media 
* Users To Edit Previously Published Content To Add Updates
* Let Users Delete Content They Don't Want To Appear On Their Accounts
* Let Users Post Comments On Posts They Find Useful 
* Let Users React On Posts And Comments That They Find Useful 
* Let Users Own A Domain Prefixed By Their Username e.g username.spaceyatech.com
# High-Level Architecture Diagram
On the high level, our application should be able to receive requests from client applications (user-facing applications like web browsers, mobile applications and third-party applications) and serve appropriate responses back to them.
![SpaceYaTech CMS Architecture](https://user-images.githubusercontent.com/67594454/201496749-ed4c6262-3403-4044-ad01-119a8dbd1ad5.png)

# Core Application Models
The following are the core Models in the application and their attributes:
1. User. 
2. Account   
3. Role    
4. BlogPost.  
5. BlogComment  
6. Blog Reaction.  
7. Blog Image
8. Blog Category.  

The models are represented using the ERD diagram below
![SpaceYaTechERD](https://user-images.githubusercontent.com/67594454/201497679-6333b828-c54e-4af0-b749-1850c28a2b22.jpeg)
# Key Components And Services 
## Authentication Service
