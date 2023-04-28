One of the scenarios customers look for is how does an user receive an incoming call while utilize ACS UI Calling SDK. Push notifications allow you to send information from your application to users' mobile devices. You can utilize push notification to notify user a call has been initiated. Azure Communication Services provides integrations with Azure Event Grid and Azure Notification Hubs that enable you to add push notifications to your apps.

![image](https://user-images.githubusercontent.com/31945079/235088355-67ac4d48-75cf-45c8-b161-7075a8813c90.png)

## High Level Components:
* Event Grid: a cloud-based eventing service which allows you to subscribe to events for [communication service events](https://learn.microsoft.com/en-us/azure/event-grid/event-schema-communication-services), and trigger an event to view the result.
* Push Notification Service: a Contoso owned backend service which will hook up to the Event Grid and Notification Hub. The service can also help manage the device id to Calling Id mapping.
* Notification hub: an easy-to-use and scaled-out push engine that enables you to send notifications to any platform (iOS, Android, Windows, etc.) from any back-end (cloud or on-premises). Notification hub holds device registrations and tags that they subscribe for notification.

From a high level, these are the high-level steps required to have Push Notification working end-to-end.

## On Azure Subscription, you need to:
1. Setup Event Grid in ACS and ensure [Call Started event](https://learn.microsoft.com/en-us/azure/communication-services/quickstarts/voice-video-calling/handle-calling-events#triggering-voice-and-video-calling-events) is generated.
2. Setup Notification Hub. Ensure Notification Hub is created within the same Azure subscription.
* [Instructions on how to setup Notification Hub for Android](https://learn.microsoft.com/en-us/azure/notification-hubs/notification-hubs-android-push-notification-google-fcm-get-started)
* [Instructions on how to setup Notification Hub on iOS](https://learn.microsoft.com/en-us/azure/notification-hubs/ios-sdk-get-started)
3. Create Push Notification Service (Azure Functions/Cloud Service) to subscribe to Event Grid [Call Started event](https://learn.microsoft.com/en-us/azure/communication-services/quickstarts/voice-video-calling/handle-calling-events#triggering-voice-and-video-calling-events)
4. In Push Notification Service, identify the Call Id from [Call Started event](https://learn.microsoft.com/en-us/azure/communication-services/quickstarts/voice-video-calling/handle-calling-events#triggering-voice-and-video-calling-events). Broadcast to Azure Notification Hub with the corresponding Call Id Registration tag. Any devices that’s registered with the Registration tag will receive a notification. The notification payload should contain the Call Id, and any other ACS Calling data that’s required.
5. Mobile devices registered with the Call Id Registration Tag will receive a push notification with Call Id as part of the payload.

## On Mobile application initial setup, you need to:
1. Enable Push notification capabilities.
* iOS: Enable Push Notifications capability in your Xcode project
* Android: Declare the receiver in the Android Manifest
2. Mobile application is launched once.
3. User accepts the permission to allow Push Notification for the mobile application.
4. Once permission is granted, the mobile application can request for the push notification device token.
5. Mobile application registers the push notification device token with the Contoso Push Notification Service with their user id added as part of the registration tag. 
6. Registration tag (comma delimited values) is often registered alongside with the device token in Azure Notification Hub and is used as a filter when Azure Notification is broadcasting notifications. Mobile application can add/update/remove registration tags depending on the various calling setup.

## On Mobile application, you want to start a 1:1 call:
1. On Mobile application, if you have the user id of the user you want to dial, you can create a group call id (GUID) for your 1:1 call.
2. On Mobile application, send a request to Push Notification Service with the following payload
* Group call id (GUID)
* User id of the user you want to call
* Caller’s user information
3. Push Notification Service will broadcast a push notification for device with a registered tag that matches the user id.

## On Mobile application, you want to start a group call:
1. On Mobile application, you need to create a group which will contain a group of users and their corresponding user ids.
2. On Mobile application, when one of the users in this group initiates the call, send a request to Push Notification Service with the following payload
* Group call id (GUID)
* List of User ids associated with the group
* Group information
3. Push Notification Service will broadcast a push notifications for device with a registered tag that matches each of the user id in the list of user ids.

## On Mobile application, once you receive a push notification:
1. Grab the Call Id from the Push Notification Payload.
2. Generate an ACS token.
3. Launch into the Calling UI SDK with following payload:
* Display name
* ACS token
* Call Id (Group Call Id or a Team Meeting Url)
4. (Optional) Configure whether to use skip the Setup Screen 
5. You should now be connected to a call via ACS UI Calling SDK.

## Upcoming Exciting Explorations
* Integrating Calling SDK Push Notification APIs (Roadmap for 2023 Q3)
* [Enable Push Notification for Android](https://learn.microsoft.com/en-us/azure/communication-services/how-tos/calling-sdk/push-notifications?pivots=platform-android)
* [Enable Push Notification for iOS](https://learn.microsoft.com/en-us/azure/communication-services/how-tos/calling-sdk/push-notifications?pivots=platform-ios)
* Mimicking a Phone Call Notification

## Reference
* [Quickstart - Handle voice and video calling events - An Azure Communication Services quickstart | Microsoft Learn](https://learn.microsoft.com/en-us/azure/communication-services/quickstarts/voice-video-calling/handle-calling-events) 
* [Notifications in Azure Communication Services - An Azure Communication Services concept document | Microsoft Learn](https://learn.microsoft.com/en-us/azure/communication-services/concepts/notifications)