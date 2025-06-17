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

## Actor Diagrams

| Actor: | User |
|--------|------|
| **Description:** | the user is the person who plays the game in their browser and has to adhere by all the game rules, with the goal of obtaining as many cookies as humanly possible |
| **Aliases:** | gamer |
| **Inherits:** | none |
| **Actor Type:** | person, end user |
| **Active/Passive:** | active |

| Actor: | Developer |
|--------|------|
| **Description:** | this actor codes the game and has to make sure that the game and its features work correctly, and thereby they have access to a preset amount of cookies  |
| **Aliases:** | dev |
| **Inherits:** | none |
| **Actor Type:** | person, game developer |
| **Active/Passive:** | passive |

## Use Cases
### Click Cookie to Increase Score
| **Category** | **Description** |
|--------|------|
| **Primary Actor:** | User |
| **Secondary Actor:** | Dev |
| **Goal in Context:** | When the cookie in the middle of the screen is clicked increase the score by however much the multiplier is at currently |
| **Preconditions:** | Nothing |
| **Trigger:** | Clicking cookie image |
| **Scenario:** | User is on the main screen with a cookie in the middle > user clicks cookie > score increases |
| **Exceptions:** | Errors could arrive but will be caught. Cookie is always clickable |
| **Priority:** | 10 - Highest |
| **Activity Diagram:** |  |

### Display Current Cookie Count
| **Category** | **Description** |
|--------|------|
| **Primary Actor:** | User |
| **Secondary Actor:** | Dev |
| **Goal in Context:** |  |
| **Preconditions:** | Nothing |
| **Trigger:** |  |
| **Scenario:** |  |
| **Exceptions:** |  |
| **Priority:** |  |
| **Activity Diagram:** |  |

### Buy Automatic Clicking Upgrades
| **Category** | **Description** |
|--------|------|
| **Primary Actor:** | User |
| **Secondary Actor:** | Dev |
| **Goal in Context:** |  |
| **Preconditions:** | Nothing |
| **Trigger:** |  |
| **Scenario:** |  |
| **Exceptions:** |  |
| **Priority:** |  |
| **Activity Diagram:** |  |

### Purchase Click Upgrades
| **Category** | **Description** |
|--------|------|
| **Primary Actor:** | User |
| **Secondary Actor:** | Dev |
| **Goal in Context:** |  |
| **Preconditions:** | Nothing |
| **Trigger:** |  |
| **Scenario:** |  |
| **Exceptions:** |  |
| **Priority:** |  |
| **Activity Diagram:** |  |

### Scale Cost of Upgrades With Quantity Owned
| **Category** | **Description** |
|--------|------|
| **Primary Actor:** | User |
| **Secondary Actor:** | Dev |
| **Goal in Context:** |  |
| **Preconditions:** | Nothing |
| **Trigger:** |  |
| **Scenario:** |  |
| **Exceptions:** |  |
| **Priority:** |  |
| **Activity Diagram:** |  |

### Persistent Save of Game Data
| **Category** | **Description** |
|--------|------|
| **Primary Actor:** | User |
| **Secondary Actor:** | Dev |
| **Goal in Context:** |  |
| **Preconditions:** | Nothing |
| **Trigger:** |  |
| **Scenario:** |  |
| **Exceptions:** |  |
| **Priority:** |  |
| **Activity Diagram:** |  |

### Load Previous Game Data on Startup
| **Category** | **Description** |
|--------|------|
| **Primary Actor:** | User |
| **Secondary Actor:** | Dev |
| **Goal in Context:** |  |
| **Preconditions:** | Nothing |
| **Trigger:** |  |
| **Scenario:** |  |
| **Exceptions:** |  |
| **Priority:** |  |
| **Activity Diagram:** |  |

### Offline Progress Calculation
| **Category** | **Description** |
|--------|------|
| **Primary Actor:** | User |
| **Secondary Actor:** | Dev |
| **Goal in Context:** |  |
| **Preconditions:** | Nothing |
| **Trigger:** |  |
| **Scenario:** |  |
| **Exceptions:** |  |
| **Priority:** |  |
| **Activity Diagram:** |  |

### Developer Controls
| **Category** | **Description** |
|--------|------|
| **Primary Actor:** | User |
| **Secondary Actor:** | Dev |
| **Goal in Context:** |  |
| **Preconditions:** | Nothing |
| **Trigger:** |  |
| **Scenario:** |  |
| **Exceptions:** |  |
| **Priority:** |  |
| **Activity Diagram:** |  |

## Use Case Diagram
