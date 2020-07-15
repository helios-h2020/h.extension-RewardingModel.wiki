## Register user
| SDK method |
| ---------- |
| `com.wordline.helios.rewarding.sdk.RewardingSdk.registerUser` |

| API method |
| ---------- |
| `/hrm-api/auth/networkUser/register` |

| SDK callback |
| ------------ |
| `com.wordline.helios.rewarding.sdk.RegisterUserCallback` |

| Model |
| ----- |
| None |

This method registers a user to the Rewarding Module using an identifyer an some context/use case identifyer. The response of the API method is an access token that the Rewarding SDK stores into the Sharedpreferences settings.

### Example of use
```kotlin
    fun registerUser(userID: String, context: String) {
        rewardingSdk.registerUser(userID, context, object: RegisterUserCallback {
            override fun onError() {
                view.showError("error")
            }

            override fun onSuccess() {
                view.showSuccess()
            }
        })
    }
```

## Record activity
| SDK method |
| ---------- |
| `com.wordline.helios.rewarding.sdk.RewardingSdk.recordRewardableActivity` |

| API method |
| ---------- |
| `/hrm-api/activities/record` |

| SDK callback |
| ------------ |
| `com.wordline.helios.rewarding.sdk.RecordRewardableActivityCallback` |

| Model |
| ----- |
| `com.wordline.helios.rewarding.sdk.domain.model.RewardableActivity` |
| `com.wordline.helios.rewarding.sdk.domain.Action` |

This method registers the activity of the user accepting a list of RewardableActivity objects.

### Example of use
```kotlin
    fun registerActivity(actions: List<Action>, date: String) {
        val rewardableActivities: MutableList<RewardableActivity> = mutableListOf()
        for (action in actions) {
            rewardableActivities.add(RewardableActivity(action = action.value, date = date))
        }
        rewardingSdk.recordRewardableActivity(rewardableActivities, object: RecordRewardableActivityCallback {
            override fun onError() {
                view.showError("error")
            }
            override fun onSuccess() {
                view.showSuccess()
            }
        })
    }
```
The `List<Action>` named `actions` is a collection of enumerable values of the `enum Action`. The `RewardableActivity` has two attributes: `action` and `date`. So you need to send to the API a list of predefined actions, each one with a date related to it.  
The list of available actions:  
```kotlin
enum class Action(val value: String) {
    ACTIVE_AD_HOC_NETWORK("actions_active-ad-hoc-network"),
    BROADCASTING("actions_broadcasting"),
    CODING("actions_coding"),
    COMMUNITY_INCREASES("actions_community-increases"),
    CONNECTION_ACCEPTED("actions_connection-accepted"),
    CONTENT_SHARING("actions_content-sharing"),
    DATA_FEED("actions_data-feed"),
    EARLY_ADOPTERS("actions_early-adopters"),
    HELIOS_ACTIVATION("actions_helios-activation"),
    HELIOS_LEARNING("actions_helios-learning"),
    HELIOS_TRACKING("actions_helios-tracking"),
    MEDIA_ARCHIVE_UPLOADING("actions_media-archive-uploading"),
    MEET_UP_EVENT("actions_meet-up-event"),
    NEW_FEATURE("actions_new-feature"),
    PERSONAL_PROFILE("actions_personal-profile"),
    PLATFORM_FEEDBACK("actions_platform-feedback"),
    PUBLIC_CHAT_FORUM("actions_public-chat-forum")
}
```

## Get cards
| SDK method |
| ---------- |
| `com.wordline.helios.rewarding.sdk.RewardingSdk.getCards` |

| API method |
| ---------- |
| `/hrm-api/cards` |

| SDK callback |
| ------------ |
| `com.wordline.helios.rewarding.sdk.GetCardsCallback` |

| Model |
| ----- |
| `com.wordline.helios.rewarding.sdk.domain.model.Card` |

This method returns a list of available prepaid cards for the user.

### Example of use
```kotlin
    fun getCards() {
        rewardingSdk.getCards(object: GetCardsCallback {
            override fun onError() {
                view.showError("error")
            }

            override fun onSuccess(cards: List<Card>) {
                view.showList(cards)
            }

        })
    }
```
The `onSuccess` callback method has a collection of Card objects as a parameter. Each `Card` has two attributes: `id` (the card identifyer) and `tokens` (the number of HLO of the reward).

## Redeem card
| SDK method |
| ---------- |
| `com.wordline.helios.rewarding.sdk.RewardingSdk.redeemCard` |

| API method |
| ---------- |
| `/hrm-api/cards/redeemedCard` |

| SDK callback |
| ------------ |
| `com.wordline.helios.rewarding.sdk.RedeemCardCallback` |

| Model |
| ----- |
| None |

This method removes an existing prepaid card from the database.

### Example of use
```kotlin
    fun redeemCard(cardId: String) {
        rewardingSdk.redeemCard(cardId, object: RedeemCardCallback {
            override fun onError() {
                view.showError("error")
            }

            override fun onSuccess() {
                getCards()
            }

        })
    }
```
In this example, the `onSuccess` callback method is used to refresh the list of available cards in the view.