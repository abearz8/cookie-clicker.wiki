# Domain Analysis

### Software domain and target audience of project:
* This app falls into the game domain and idle clicker subdomain because it is a game in which users are playing in a loop of purchasing items to be able to make more currency to purchase more items. It is targeted at browser users across devices and children or young adults who are casual gamers and developers who want to study and improve their skill in game design.

### What is known about the domain?
* Idle games are addicting because of constant progress and unlockables that keep the player engaged
* Players chase short term and long term rewards
* Simplicity is essential and the game needs to be able to be left running in the background

### Common problems and solutions encountered in domain
**Problem 1:** Confusing AI as the number of CPS agents increases it becomes more overwhelming

**Solution 1:** Group assets together and copy the existing proven UI from Cookie Clicker

**Problem 2:** No offline storage or saving which doesn't allow for idle money making

**Solution 2:** Program will use standardized time and logs of play to decided awards for time passed

**Problem 3:** Lack of goal or motivation in continuing the game

**Solution 3:** Base game off proven Cookie Clicker app, and included items that are hard out of reach unless users play enough to incentive play

### How can understanding this domain improve or accelerate development? 
Understanding proven mechanisms and potential issues helps ensure an engaging game is made, and code is modularized as to add more mechanics as the app grows more like the original Cookie Clicker. 


# Non Functional Requirements

* Project should load fast and not be noticeably slow or laggy
* UI should be intuitive 
* Project should be deployable on any browser and of any sized screen
* System should be scalable and modular enough to easily add new features (other cps agents) 
* The game should automatically save progress at regular intervals
* If browser is reloaded game should continue without major data loss
* Code should use logical names and be well documented


# Functional Requirements

### Click Cookie to Increase Score


### Display Current Cookie Count


### Buy Automatic Clicking Upgrades


### Purchase Click Upgrades


### Scale Cost of Upgrades With Quantity Owned


### Persistent Save of Game Data


### Load Previous Game Data on Startup


### Offline Progress Calculation