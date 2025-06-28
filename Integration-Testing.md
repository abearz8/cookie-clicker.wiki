Making sure each part of the software works together coherently as expected. This includes saving the game, loading the game, the cookie component, upgrades, dev and reset. Will be using full integration from the start, because system is small enough to not need to do modular integration.

| **Test 1** | **Play the game! ie., Make 20 cookies, purchase auto clicker, see increase, save and load game and then test dev and reset** |
|--------|------|
| **Test Case Description:** | Ensure that all features work and communicate to each other producing the desired game result as an integrated whole|
| **Test Steps:** | Open browser, click cookie 20 times, purchase auto clicker, see cookies increase for a few seconds, note value and then close browser tab and open new one in 5 seconds ensuring that popup emerges with 5 cookies earned, and then purchase a clicker upgrade and note cookies before and after click ensuring value now increases by 2 cookies. Finally enter and exit dev mode, and make sure save still remains, and click reset and cookie amount and upgrades should return to zero |
| **Pre-Requisites:** | pulled latest version of repository and navigate to directory in shell, and run "npm run dev" then open localhost |
| **Expected Results:** | Application is fully operational and complete without integration bugs |
| **Automation:** | Not automated, manually run by human |
| **Date Run:** | June 27, 2025 |
| **Pass/Fail:** | Pass |
| **Test Results:** | All functions in application worked properly and in an expected manner. Game is complete and is awesome |
| **Remarks:** | Test passed with no issues |