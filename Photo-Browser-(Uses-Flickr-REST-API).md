This repository contains an iOS app that uses the Flickr API.  I wrote this application to share with prospective employees since I can share code from my previous employees or from apps that I am currently selling on the app store.  Here are few things to take note of when viewing the application.

![](https://mcertain.github.io/web/images/PhotoBrowser/P1.PNG)
![](https://mcertain.github.io/web/images/PhotoBrowser/P2.PNG)
![](https://mcertain.github.io/web/images/PhotoBrowser/P3.PNG)

1. The app uses the Flickr API to download a list of photos based on the search string entered by the user in a text field (uses the UISearchController) at the top of the table view.  
2. The results are retrieved based on relevance which is an optional sort parameter that can be provided to the Flickr API for more meaningful results.  
3. A table view listing of the photos is shown with a small preview image, title of the image, date it was uploaded, and the number views each photo has received.  
4. The data from data from the Flickr API is retrieved in pages of data where each page only has 50 entries. As the user scrolls, pages are downloaded and cached using the prefetching mechanism for table views.
5. Once the page listings are cached, then the images are downloaded asynchronously in the background and cached. The cached image is then used to update small thumbnail view preview as images are downloaded.
6. When the user taps on a photo in the table, then a detailed view of the photo appears where you can see a larger version of the photo.
7. The detailed view allows the user the ability to add the photos to a favorites list.  The favorites list is then saved when the app goes into the background so that it can be loaded the next time the app opens if necessary. The save format is the same type of JSON objects received from the server. 
8. The app also has the ability to detect when the network is available and an act accordingly when the network connectivity changes.  For example, if the network returns and the photo image is missing because it couldn’t be downloaded before the network disappeared then it can be downloaded and cached when the network returns. Since Favorites List data is cached, the app should still have functionality when offline.  When the network disappears, the user will get a notification popup informing them
9. Also included with the app code is the unit test code written in XCTest. The unit test code tests the data model classes using test vectors that were captured from actual JSON data returned by the Flickr API.  Also included is the ability to mock and replace the Flickr REST API calls with JSON and image files loaded locally from vector files instead of remotely from the Flickr servers.