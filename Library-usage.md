## Prerequisites
* The app must be able to provide a user identifier and a context or use case identifier.
* The minimum android version is 9 (Pie)
* The app must grant the `android.permission.INTERNET` permission.
## Integration
To use the Rewarding SDK, you need to copy the `.aar` file into your app's library directory. Just like this:  
![image](https://user-images.githubusercontent.com/5517483/87533374-cae9c980-c694-11ea-9762-294925955756.png)  
Then, you need to add the following dependency to your app's gradle build file:
```gradle
dependencies {
    implementation(name: 'helios-rewarding-sdk-debug', ext: 'aar')
}
```
Also, the app needs to apply some extra dependencies the SDK needs:  
```gradle
apply from: 'helios_rewarding_sdk.gradle'
```
This `helios_rewarding_sdk.gradle` is a file that needs to be placed into your app's gradle files, like this:  
![image](https://user-images.githubusercontent.com/5517483/87533436-e523a780-c694-11ea-9fbb-301712d0aa70.png)  
The file contains the following code:  
```gradle
dependencies {
    def ktor_version = '1.3.1'
    def multiplatform_settings_version = "0.5"
    implementation "com.russhwolf:multiplatform-settings:$multiplatform_settings_version"
    implementation "io.ktor:ktor-client-android:$ktor_version"
    implementation "io.ktor:ktor-client-gson:$ktor_version"
    implementation "io.ktor:ktor-client-auth-jvm:$ktor_version"
    implementation "io.ktor:ktor-client-logging-jvm:$ktor_version"
}
```
## Usage
The Rewarding SDK has seven methods to interact with: 
```kotlin
interface RewardingSdk {
    fun registerUser(userID: String, heliosContext: String, callback: RegisterUserCallback)
    fun getToken(callback: GetTokenCallback)
    fun removeToken(callback: RemoveTokenCallback)
    fun recordRewardableActivity(rewardableActivities: List<RewardableActivity>, callback: RecordRewardableActivityCallback)
    fun getCards(callback: GetCardsCallback)
    fun redeemCard(cardId: String, callback: RedeemCardCallback)
    fun cancel()
}
```
*  The `registerUser` method is the one that calls the `/auth/networkUser/register` Rewarding Module API method. It registers a user to the Rewarding Module using an identifyer an some context/use case identifyer. The response of the API method is an access token that the Rewarding SDK stores into the Sharedpreferences settings.
*  The `getToken` method reads the access token stored into the Sharedpreferences, if any.
*  The `removeToken` method removes the access token stored into the Sharedpreferences, if any.
*  The `recordRewardableActivity` method calls the `/activities/record` API method. It registers the activity of the user accepting a list of RewardableActivity objects.
*  The `getCards` method is used to call the `/cards` API method. It returns a list of available prepaid cards for the user.
* The `redeemCard` method calls the `/cards/redeemedCard` API method. It removes an existing prepaid card by the giving `cardId`.
*  The `cancel` method allows the app to stop any other running SDK process.  

Each one of this methods receive a callback object that needs to be implemented in order to manage the server response. Each callback is called by the `onSuccess` method when everything is OK and by the `onError` method when something go wrong.  
```kotlin
interface RegisterUserCallback {
    fun onError()
    fun onSuccess()
}
```
> The `registerUser` does not return any data, because it stores the access token automatically.
```kotlin
interface GetTokenCallback {
    fun onError()
    fun onSuccess(token: String)
}
```
> The `getToken` returns the access token as a String.
```kotlin
interface RemoveTokenCallback {
    fun onError()
    fun onSuccess()
}
```
> The `removeToken` does not return any data.
```kotlin
interface RecordRewardableActivityCallback {
    fun onError()
    fun onSuccess()
}
```
> The `recordRewardableActivity`does not return any data.
```kotlin
interface GetCardsCallback {
    fun onError()
    fun onSuccess(cards: List<Card>)
}
```
> The `getCards` returns a collection of cards mapped by Card objects.
```kotlin
interface RedeemCardCallback {
    fun onError()
    fun onSuccess()
}
```
> The `redeemCard` does not return any data.