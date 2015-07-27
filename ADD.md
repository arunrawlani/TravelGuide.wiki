Welcome to the TravelGuide wiki!

# TravelGuide

##Objective:
TravelGuide is a platform to help tourists avoid the problem of paying for unreasonably expensive guide tours by connecting them with locals who can  provide comprehensive tours around city’s biggest attractions in the tourist’s preferred language of communication.
 
## Audience: 

<b>Targeted Audience</b><br>
The app targets young travellers or tourists from middle-class who prefer not to spend exorbitant amount on guided-tours and instead plan to venture out on their own, just to realize that they do not know enough about the new city to explore all the attractions and mix in with the local culture.TravelGuide fills in the gap by providing affordable tours with locals who have been a part of the city's culture for a long time. These guides will know all the details about the city's most enjoyable destinations and can connect you with other people which will give you a better experience of the culture in there.
Moreover, this app would also allow people travelling alone to have a buddy who can guide them at every step and warn them of areas to stay away from in the new city. Its like meeting a new buddy anywhere in the world at the tap of a button. 

<b>Time and Disposable Income</b><br>
Also planning to have a Mandarin translation of the app to cater to the Chinese middle class tourists who make up the third largest market in overseas tourism, with a total of $73 billion spend on travelling abroad. (_According to the Economist, Sept 1st, 2012_)
The purchasing power—disposable income minus savings—of China’s middle class is also growing. In 2006, around 39 percent of urban households were middle class (see Figure 2). By 2016, that percentage will likely rise to 60 percent. At present, the middle class accounts for 27 percent of China’s total urban disposable income. By 2015, that percentage is expected to rise to more than 40 percent (see Figure 3). Considering its swelling numbers, purchasing power, and trajectory, China’s middle class presents marketing opportunities that companies cannot afford to miss. _(China business review, 2009)_

Monitor Group found three distinct segments of Chinese tourists: business, leisure, and backpacking travelers. Business travelers have fairly stable travel schedules throughout the year. They are reimbursed for some expenses and tend to spend more than leisure travelers. Leisure travelers enjoy sightseeing and recreational activities and tend to be more cost-conscious and self-organized. Chinese backpackers are willing to spend more and care most about uniqueness and experience. They want more personalized services, such as global positioning systems and specially trained tour guides. Unlike US backpackers, they have money and time and backpack mainly to be fashionable and gain new experiences. This app would basically target the latter 2 segments of the society.

##Experience: 
Once the user account is set up, the user lands on the main page with 2 tabs: DashBoard and Destination Tab. Dashboard has all the info about the tours that have taken or are going to take place. Destination has the cities listed. Clicking on a city takes to tours page. The ser selects his own tour depending on preferred language and suitable price and is taken to the specific tour page view.
Tour page has a basic description about tourist guide and the description with pictures. The user can then proceed to pay through apple pay or credit card. The users is guided back to dashboard once this is done and waits for an approval from the guide before the transaction is done.

Once a user selects a tour it appears on dashboard of both user and tour guide once the guide approves it. (check how this works)

##Technical:

### External Services
Stripe (with Apple Pay and with ordinary credit/debit card) <br>
Parse<br>
Facebook<br>
AirBnB<br>
Google Maps (tentative)<br>
Realm (tentative) (Discuss) <br> 

### Screens
1. SignUp View<br>
⇒ <br>
2. Login View <br>
⇒ <br>
3. Home Screen with current cities in table view <br>
⇒ (Clicking on a city) <br>
4. Tours with a table view of tours. Each cell having a cover picture, tour guide picture, price, tour name, languages. <br>
⇒ Clicking on a tour cell <br>
5.Tour page with cover photo, the profile picture, price, tour guide name, reviews and a basic description of the tour. <br>
⇒ Press on Proceed <br> OR <br> ⇒ Contact tour guide <br>
6. Itinerary deciding page with preferred date and time of the tour.<br>
⇒Proceed with a form of payment (first time users are asked to set up credit card info or activate Apple Pay)<br>
⇒ After payment<br>
7. Dashboard <br>
8. Create tour page with cover picture, tour name, city, detailed description and contact info. <br>
⇒ Adding it to City specific tour page <br>
Returning to Dashboard <br>

### View/View Controllers/Classes: 
TourTableViewCell, TourConfirmationTableViewCell, ErrorHandling, ParseLoginHelper, Dashboard View Controller, City View Controller, Tour View Controller, TourPageVC, ParseHelper, TourTableViewCell

### Data Models:
-User (Guide and Tourist should be the same?)
-TourPost
-Confirmation

##MVP Milestones:
<b>Friday of Week 3: </b><br> 
-Paper prototyping and implementing in Sketch (ask). 
-Sending a Google questionnaire after prototype used by 10 users and note the changes that are asked for. 

<b> Wednesday of Week 4:</b><br>
-Start with City View Controller, then TourVC, Tour Page
-Check if a cover photo and dp can be used by a test user using fb credentials 
-Questioning other students at MakeSchool about how to tweak features that can make it more rewarding.

<b> Monday of Week 5: </b><br> 
-Setting up Payment System
-Delegating requests cells to dashboard
-Updating UI once the request is approved

<b> Saturday of Week 5:</b> <br>
-Add SignUp Screen
-Add Login Screen
-Fixing Any Existing Problems
-Testing the working of the app with 30 users
-Putting it up for beta testing

Citations:
User by Wilson Joseph from the Noun Project
