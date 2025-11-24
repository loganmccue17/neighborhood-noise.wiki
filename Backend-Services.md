## Purpose
This document details Authentication, Database Security, Cloud Functions, Metric Analysis and Remote Config for our app. Furthermore this document is for how our backend is organized and how it works. 

## Authentication
Manages the authentication of users for our app like google and normal email authentication

### Usage
Used to verify a users credentials when they are logging in or creating an account. 

### Methods
 - Email/Password is the primary use of authentication in our app, In the future we are looking to implement google account authentication as well. 

## Cloud Functions

No cloud functions were used in our app, we did attempt to implement a cloud function to measure some metrics however it did not work and was unnecessary

## Database Security

Security Rules are set in Flutterflow and Firebase

**Rules**
- Read/Write access
- Create/Delete Document access

## Metrics/Analysis
Metric 1: Net Promoter Score - In-app survey connected to google analytics

Metric 2: Daily Active Users - Viewable in Firebase/google analytics

Metric 3: Click Through Rate - Viewable in google analytics along side custom events 

Metric 4: Time from Last Login - Firebase measures this automatically



**Custom Events** do not work with Flutterflow so we were unable to measure most metrics


## Remote Config 

We did not use remote config in our app as of the current version