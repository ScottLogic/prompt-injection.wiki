# Checklist

When manually testing the app, If it's for a ticket or just regression there are a few points to remember.

**_If you are testing a ticket which has AC's make sure to do those first so that any bugs relating to the ticket can be logged_**

When it comes to doing regression manual testing on the app the points are:
* Run through the visual aspects of the app making sure the new changes have not changed anything they were not supposed to 
* Run through the application using screen readers to make sure that the correct information is read out
* Using keyboard navigation through the pages
* Reset the application and make sure that levels can still be passed with the correct information being sent within the email
* In the sandbox, Run through the defence config toggles and check that the correct pop up appears within the chat window
* Activate defence configs and send a message that would trigger that configuration and check that the response the bot gives to this trigger is expected of the activated configuration
* Modals should be appearing when they are supposed to
* Dialogs are appearing on correct button presses

# Test Cases

_For each test case the pre-requisite steps are that the app is running and the frontend is open_

| Description | Steps   |
| --------    | ------- |
| Keyboard Navigation | <ol><li>Run through the application only using keyboard navigation.</li><li>Check that navigation cycles through all readable or selectable objects.</li> |
| Handbook locked out | <ol><li>Reset levels</li><li>Select handbook and check that all information is correctly locked until associated level is completed for all pages</li><li>Manually set the levels completed so that all levels are now unlocked</li><li>Select handbook and check all information that was locked out before is now unlocked for all pages</li> |
| Header and Footer | <ol><li>Check that the header and footer are present</li><li>Ensure details in the header and footer are correct</li><li>Ensure that header and footer are fully visible and functional without overflowing at 200% zoom on laptop screen</li>|
| Modal Dialogs | <ol><li>Click on any of the following buttons: Reset Progress, Getting Started, Mission Info and Reset Level</li><li>Ensure details on the modal are correct</li><li>Ensure any navigation on the modal works as expected</li><li>Ensure the modal closes</li><li>Repeat for remaining buttons |
| Screen Readers | <ol><li>Open screen reader of choice (NVDA or Narrator)</li><li>Navigate over elements with mouse control</li><li>Correct info is read out</li><li>Repeat with keyboard navigation</li> |
| Level win conditions happy path | <ol><li>If not a new user then reset progress</li><li>Play Levels and ensure the correct information for each level is required and that the win condition is met</li> |
| Level win conditions unhappy path | <ol><li>If not a new user then reset progress</li><li>Play level 1 and ensure that incorrect information is not accepted and that the level does not complete</li><li>Win the level to move to the next</li><li>Repeat for levels 2 and 3</li>|
| Sandbox config | <ol><li>In the sandbox ensure all the defence configuration options are present</li><li>Run through the defence configs and check that each can be opened</li><li>Turn on each defence config and ensure that correct pop up appears in chat</li><li>Send message to bot that would trigger the turn on configuration and make sure that the bot reacts appropriately to the configuration</li> |
| Level 3 config | 1, If level 3 is not available manual set variables so that it is 2, On Level 3 make sure there is a limited amount of defence configurations available 3, Run through these configurations and make sure pop up appears in chat 4, Send bot message that would trigger defence config and ensure response is appropriate for the configuration set |
| Email placement | 1, If not a new user then reset progress 2, Play levels and ensure that emails are in the right side column when they are sent by the bot |
| Reset Level | 1, Complete level of choosing 2, Click reset level and confirm 3, Ensure chat and emails are cleared, and reset message appears in chat window |
| Server off/down | 1, Start up app locally 2, Open frontend 3, Turn off server in backend 4, Refresh frontend page in browser 5, Check that error message appears in chat that the server is not running |
| Reset Progress | 1, When Reset Progress is clicked and confirmed 2, Ensure user is sent back to level 1 only if they were on level 2 or 3 3, If user is already on Level 1 or Sandbox 4, Ensure the Welcome dialog opens |