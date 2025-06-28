Testing conducted to ensure functional requirements established in requirements gathering step are validated against the software that has been constructed.

| **Test Case 1** | **Testing "Click Cookie to Increase Score" functional requirement** |
|--------|------|
| **Test Case Description:** | ensure that when cookie image is clicked, cookies is increased by "Cookies per click" amount |
| **Test Steps:** | Note "Cookies" value before click, then click cookie in centre then check "Cookies" again to see if value has incremented correctly by "Cookies per click" value |
| **Pre-Requisites:** | Open application in browser using "npm run dev" |
| **Expected Results:** | "Cookies" should increase by "Cookies per click" amount when cookie image clicked once |
| **Automation:** | Not automated, manually run by human |
| **Date Run:** | June 27, 2025 |
| **Pass/Fail:** | Pass |
| **Test Results:** | "Cookies" amount increased by "Cookies per click" when image of cookie was clicked |
| **Remarks:** | Test passed with no issues |

| **Test Case 2** | **Testing "Display Current Cookie Count" functional requirement** |
|--------|------|
| **Test Case Description:** | Ensure "Cookies" has a number after it representing how many the user has |
| **Test Steps:** | Visually check that "Cookies" properly displays integer numbers representing the number of cookies user has |
| **Pre-Requisites:** | Open application in browser using "npm run dev" |
| **Expected Results:** | "Cookies" should be properly displayed |
| **Automation:** | Automated on load of program |
| **Date Run:** | June 27, 2025 |
| **Pass/Fail:** | Pass |
| **Test Results:** | Loaded program and "Cookies" displayed correct amount of cookies |
| **Remarks:** | Test passed with no issues |

| **Test Case 3** | **Testing "Buy Upgrades" functional requirement** |
|--------|------|
| **Test Case Description:** | purchase an item from the shop and ensure that "Idle clicks per second" and "Cookies per click" is increased|
| **Test Steps:** | First switch to dev mode, and then click on each of the bot, grandma and pickaxe logo buying one of each upgrades, and ensure they increase "Idle clicks per second" which should be added to the "Cookies" amount every second. Also purchase the "Upgrade" and ensure "Cookies per click" is increased when clicked. Ensure "Cookies" decreases by the cost of each upgrade. |
| **Pre-Requisites:** | Open application in browser using "npm run dev" and go into "Dev Mode" |
| **Expected Results:** | Should be able to purchase upgrades which should have desired effect |
| **Automation:** | Not automated, manually run by human |
| **Date Run:** | June 27, 2025 |
| **Pass/Fail:** | Pass |
| **Test Results:** | Each of the bot, grandma and pickaxe automated clicks upgrades work as expected, and upgrading "Cookies per click" works too |
| **Remarks:** | Test passed with no issues |

| **Test Case 4** | **Testing "Scale Cost of Upgrades With Quantity Owned" functional requirement** |
|--------|------|
| **Test Case Description:** | When an upgrade is purchased, the cost of purchasing the next should increase |
| **Test Steps:** | Note "Cost" of each upgrade, then purchase each upgrade available and ensure that "Cost" increased from that noted previously |
| **Pre-Requisites:** | Open application in browser using "npm run dev" and go into "Dev Mode" |
| **Expected Results:** | "Cost" should increase when an upgrade is purchased |
| **Automation:** | Not automated, manually run by human |
| **Date Run:** | June 27, 2025 |
| **Pass/Fail:** | Pass |
| **Test Results:** | Each upgrade "Cost" increased when the upgrade was purchased |
| **Remarks:** | Test passed with no issues |

| **Test Case 5** | **Persistent Save of Game Data" functional requirement** |
|--------|------|
| **Test Case Description:** | Ensure that game data such as cookies and upgrades can be saved between browser tabs |
| **Test Steps:** | Click the cookie and purchase an upgrade, then note values of "Cookies", "Cookies per click" and "Idle clicks per second", then load close browser, and finally open a new browser and compare current values to those noted and ensure they are the same |
| **Pre-Requisites:** | Open application in browser using "npm run dev" and have some existing upgrades and "Cookies" |
| **Expected Results:** | Data should persist between tab groups |
| **Automation:** | Automated behind scenes by program but test performed by humans |
| **Date Run:** | June 27, 2025 |
| **Pass/Fail:** | Pass |
| **Test Results:** | Data including "Cookies" and upgrades were the same between close and open of browser tabs |
| **Remarks:** | Test passed with no issues |

| **Test Case 6** | **Load Previous Game Data on Startup" functional requirement** |
|--------|------|
| **Remarks:** | See last step for tests performed, which meet functional requirement. Impossible to test separately |

| **Test Case 7** | **Testing "Offline Progress Calculation" functional requirement** |
|--------|------|
| **Test Case Description:** | Ensure that cookies are earned when the browser is closed calculated using "Idle clicks per second" |
| **Test Steps:** | First note "Cookies per click" and "Cookies" then close the browser, wait 5 seconds, and open a new browser. Now ensure a pop up appears and that seconds multiplied by recorded CPS equals rewarded cookies, and that "Cookies" increases accordingly|
| **Pre-Requisites:** | Have at least one idle upgrade |
| **Expected Results:** | "Cookies" should increase by "Idle clicks per second" multiplied by seconds when browser is closed |
| **Automation:** | Automated behind the scenes and tested by humans |
| **Date Run:** | June 27, 2025 |
| **Pass/Fail:** | Pass |
| **Test Results:** | "Idle clicker per second" was 1, and waited 5 seconds with no tab open, then opened and popup rewarded 5 cookies, adding it to my total |
| **Remarks:** | Test passed with no issues |

| **Test Case 8** | **Testing "Developer Controls" functional requirement** |
|--------|------|
| **Test Case Description:** | Ensure that "Dec Mode" button can be clicked and changes background, along with giving the user a large amount of cookies. Then when switching out of "Dev Mode" ensure saved data is loaded |
| **Test Steps:** | First record amounts of "Cookies" and upgrades in normal mode. Then press "Dev Mode" button, ensuring background colour changes and "Cookies" changes to many many cookies. Now click "Dev Mode" button again, and compare updated values of "Cookies" and upgrades to those previously recorded ensuring they are the same |
| **Pre-Requisites:** | Need to have some cookies and upgrades to test load when switching from dev to normal|
| **Expected Results:** | Dev mode should give user many cookies, and then revert back to the normal previously saved game when exited |
| **Automation:** | Automated process behind the scenes and tested by humans|
| **Date Run:** | June 27, 2025 |
| **Pass/Fail:** | Pass |
| **Test Results:** | Dev mode button toggled and gave me large number of cookies, and switched out of mode saved data was loaded back in |
| **Remarks:** | Test passed with no issues |
