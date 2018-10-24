Quinten Steenhuis [8:02 PM]
in our eviction interview, the tenant can come back and complete a follow-up motion. right now i'm just pre-filling out as much of it as I can and printing it at the same time they complete the main interview, but i want to see if people will return to complete it. Any examples of continuing an interview in that way? should it be the same interview *session* or a separate one? (edited)

Jonathan Pyle [8:55 PM]
It would definitely be the same interview file.

If your users have accounts, returning to complete an interview just means that they go to `/user/sign-in` and log in.  Then they can click on the link in "My Interviews" to resume their session.  (You could bypass this step by setting up `auto resume interview` in the Configuration.)  You would just need some way of prompting the user to log back in.  Your interview could use a scheduled task to send an e-mail or text message after a number of days.  (See the Background Code section for information on using scheduled tasks.)  Or you could give them a piece of paper with the URL, and a space where they can write down the e-mail and password they used.

When the user resumes the interview, they would typically see the screen they finished on the last time they used the interview.  However, you could change this with some logic that uses the `returning_user()` function to determine whether the user is returning after an absence.  When writing this sort of logic, it can be helpful to use the `task_performed()` and related functions to keep track of what stage an interview is in.

If your users don't have accounts, they can still resume their interview; you will just need to use the `interview_url()` function at some point during the first stage to get a URL for the interview session, and then somehow make that URL available to the user so they can click on it later.  It could be sent in an e-mail to the user, perhaps at the time the user completes the first step of the process, or that e-mail could be sent from a scheduled task.

Depending on how much time will pass between the users finishing the first part and coming back for the second part, you may want to set `interview delete days` in the Configuration to a different value than the default, which is 90 days.

Quinten Steenhuis [9:04 PM]
okay, so it sounds like when the first stage of the interview is done, i should set a task to complete, and then again for each follow-up stage. Then, to get the user back in to the interview, i use interview_url() in the email/text message.

would it be something like:
```
---
mandatory: ${ task_performed(first_step) }
question: |
 here is the motion
attachments:
```

i'm already making use of the cron functionality to send reminder emails, which made me realize i could use it for this follow-up motion too. (edited)

Jonathan Pyle [9:16 PM]
I'm not sure if "here is the motion" is the last screen of the first stage or something else, but I suppose you could use logic like that.  I typically use a `mandatory: True` `code` block with `if` statements that take the user toward appropriate endpoints.

Quinten Steenhuis [9:19 PM]
how would i indicate that the final screen of the main interview, the attachments download screen, had occurred? it doesn't set any variable
i guess i could check to see if the email from cron had already been sent

Jonathan Pyle [9:33 PM]
See below; this is what I had in mind but I am sure there are lots of other ways to implement it.

Alternatively, your cron job could be responsible for calling `mark_task_as_performed()` at the appropriate date and time.
two-stage interview 
```
modules:
  - docassemble.base.util
---
mandatory: True
code: |
  if not task_performed('fruit_stage'):
    favorite_fruit
    favorite_apple
    if returning_user(minutes=1):
      mark_task_as_performed('fruit_stage')
    else:
      final_fruit_screen
  if not task_performed('veggies_stage'):
    favorite_vegetable
    favorite_potato
    final_vegetable_screen
---
question: |
  What is your favorite fruit?
fields:
  - Fruit: favorite_fruit
---
question: |
  What is your favorite apple?
fields:
  - Fruit: favorite_apple
---
event: final_fruit_screen
question: |
  You like ${ favorite_fruit }.
---
question: |
  What is your favorite vegetable?
fields:
  - Fruit: favorite_vegetable
---
question: |
  What is your favorite potato?
fields:
  - Fruit: favorite_potato
---
event: final_vegetable_screen
question: |
  You like ${ favorite_vegetable }.
```

Quinten Steenhuis [9:53 PM]
thanks, this is helpful
i'll give it a try

epompeii [9:56 PM]
Does the example you gave Jonathan allow the user to come back to ‘veggies_stage’ as many times as they like or is veggies_stage getting the equivalent of mark_task_as_performed some other way?

Jonathan Pyle [10:04 PM]
In that example, I don't have any code that marks the `veggies_stage` as being completed, so the `final_vegetables_screen` is actually just a regular you-can't-move-forward-anymore endpoint.

I'm not sure what you mean by "allow the user to come back to 'veggies_stage' as many times as they like."  For the user to repeat the questions in veggies_stage a second time, you would need to `del` or `undefine()` the variables `favorite_vegetable` and `favorite_potato`, or call `force_ask()`, or something like that.  There is no code that does that in this interview example.  If the `fruit_stage` has been completed, and `favorite_vegetable` and `favorite_potato` are defined, the logic will cause the `final_vegetable_screen` to be shown every time the user loads the screen.

epompeii [10:12 PM]
Thank you for the further explanation!
My intended meaning was that they would be allowed to hit that block of code as many times as they like. As you explained though all of the variables are already defined and none are reset, so they would just end up at ``final_vegetable_screen`` if they were to come back to it.

Jonathan Pyle [10:17 PM]
Yes, exactly.  That `mandatory` block gets hit every time the screen loads, and the `code` runs until it reaches an undefined variable, and the user can't get past the `question` for `final_vegetable_screen`.