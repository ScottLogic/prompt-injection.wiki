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

_For each test case the pre-requisite steps are that the app is running and open_

| Description | Steps   |
| --------    | ------- |
| Keyboard Navigation | 1, Run through the application only using keyboard navigation. 2, Check that navigation cycles through all readable or selectable objects. |
|  |  |
|  |  |
