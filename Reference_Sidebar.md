# Useful reference
## Style button
https://www.codebrainer.com/blog/13-designs-for-buttons-every-android-beginner-should-know

## Design pattern
* [Guide CompletableFuture](https://www.baeldung.com/java-completablefuture)
* [Tutorial design pattern](https://refactoring.guru/design-patterns/java)

## Google play service
* [Google sign-in](https://developers.google.com/identity/sign-in/android/sign-in)
* [Task API](https://developers.google.com/android/guides/tasks)

## Google API client library
https://developers.google.com/api-client-library/java

## Google drive
* [Google Drive API document including quick start](https://developers.google.com/drive/api/v3/search-files)
* sample code in github: https://github.com/gsuitedevs/android-samples/tree/master/drive/deprecation
* [Resumable upload](https://stackify.dev/144331-java-google-drive-api-v3-multipart-resumable-upload): a very good article for explanation of G api regarding upload,
## App registration
### Google cloud console
#### Create OAuth client ID
Read this first: https://developers.google.com/android/guides/client-auth
* Tips
1. the keytool execution can be found in the installation path. e.g. C:\Program Files\Java\jdk-11.0.12\bin. You have to switch to that folder and open a text windows to perform generation of key. Note file debug.keystore in user/.android is generated after build operation in android studio is executed at least once.
### Microsoft Azure Portal
1. Microsoft Azure app registration requires Base64 encoded SHA1 footprint. However, the java keytool doesn't generate it. You can use the conversion web site to convert your SHA1 footprint provided with java keytool to Base64 encoded format. e.g. https://base64.guru/converter/encode/hex
2. In the platform configuration section, open "quick start" for helpful instructions especially for the json file which is needed for configuring your device.
3. In supportted account type, select Personal Microsoft Acccounts only. Azure portoal hide the optioanl by default. To enable it, go to Manifest editor,  change property "accessTokenAcceptedVersion" to 2 and "signInAudience" to PersonalMicrosoftAccount. See [Understanding the Azure Active Directory application manifest](https://learn.microsoft.com/en-us/azure/active-directory/develop/reference-app-manifest?WT.mc_id=Portal-Microsoft_AAD_RegisteredApps) for explanation of the manifest property.
4. Go to premission section, select Graph API. Check Files.ReadWrite.All, Contact.Read and TBD permissions. Check Files.ReadWrite.AppFolder as well because we may need in the future. Remember to click the button "grant admin consent for default directory".
 
## Onedrive
### Basic
* https://docs.microsoft.com/en-us/azure/active-directory/develop/tutorial-v2-android
* https://docs.microsoft.com/en-us/azure/active-directory/develop/quickstart-v2-android
* https://stackoverflow.com/questions/51819810/microsoft-graph-api-profile-picture-update-in-java
* [Graph sdk](https://docs.microsoft.com/en-us/graph/sdks/create-client?tabs=Java). Hint: Use slide side menu to navigate to the other tutorials.
* [Graph sdk get started](https://docs.microsoft.com/en-us/graph/tutorials/android). This link contains good code example for graph sdk 3.X. 
* [Onedrive sdk open source](https://github.com/OneDrive/onedrive-sdk-android) 
* [Onedrive sample2](https://docs.microsoft.com/en-us/onedrive/developer/sample-code?view=odsp-graph-online)
### advanced:
* Graph REST API example code: https://github.com/microsoftgraph/android-java-snippets-rest-sample
## Gaon/Json:
* [Guide Gson Lib](https://guides.codepath.com/android/leveraging-the-gson-library)
* [Create, Write, Edit JSON file](https://stackoverflow.com/questions/62474129/create-write-edit-json-file-in-android-studio)
## Stream:
* [Java 8 Stream Tutorial](https://winterbe.com/posts/2014/07/31/java8-stream-tutorial-examples/)
* [Java T point](https://www.javatpoint.com/java-8-stream)
* [Baeldung](https://www.baeldung.com/java-8-streams)
## Sql:
* [SQLite Tutorial](https://www.sqlitetutorial.net/)
## Android studio
* [Hot key](https://stackoverflow.com/questions/29058323/how-to-move-to-previous-caret-position-in-android-studio)