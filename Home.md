Welcome to the FinanceBot wiki!

**Intents** :
 Identifies what actions you want your bot to take
 Utilizes Active Learning to improve over time
 None is the Default Intent
**Prebuilt Intents**
 Calender, Notes, Utilities, Communications, Places, Weather, HomeAutomation, RestaurantReservation, Web, Email, Todo

**Entities**:
 Identifies what things your bot is taking action on 
 Helps to enhance your intents
Entity Types 
 Simple, Composite, List, Pattern.Any, Regex, Prebuilt

ML model score is not going to be 1 (100%) . It's going to be a very close guess which a computer always has a margin of error .
LUIS is a NLP datamodel, So more examples you give it , the better it is at guessing.
LUIS might not correct always , Some time we have to update manually called  "AI Care and Feeding"

LUIS with Spellcheck
https://docs.microsoft.com/en-us/azure/cognitive-services/luis/luis-tutorial-bing-spellcheck


&spellCheck=true&bing-spell-check-subscription-key=004cc46f52234abea3b7ed76ea9325aa&q=
Endpoint: https://api.cognitive.microsoft.com/bing/v7.0/spellcheck

Key 1: 004cc46f52234abea3b7ed76ea9325aa

Key 2: cdf0ee515dad44a98ecf71b33a32cf0d

&spellCheck=true&q=fundz
