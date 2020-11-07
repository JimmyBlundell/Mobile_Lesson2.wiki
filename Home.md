Welcome to the Mobile_Lesson2 wiki!

In this lesson, we were responsible for creating a Pizza Ordering app which took in a user's input for various pizza toppings, created a summary message, and allowed users to "submit" their order which sent an email containing their order summary to their desired email location.

I'll be showing the necessary screenshots now.
First, here is all my code within the main activity: ![1](https://github.com/JimmyBlundell/Mobile_Lesson2/blob/master/MyOrder/screenshots/code-1.png) 
![2](https://github.com/JimmyBlundell/Mobile_Lesson2/blob/master/MyOrder/screenshots/code-2.png) 
![3](https://github.com/JimmyBlundell/Mobile_Lesson2/blob/master/MyOrder/screenshots/code-3.png) 
![4](https://github.com/JimmyBlundell/Mobile_Lesson2/blob/master/MyOrder/screenshots/code-4.png) 
![5](https://github.com/JimmyBlundell/Mobile_Lesson2/blob/master/MyOrder/screenshots/code-5.png)<br><br>
Next, my code for the summary activity: ![summary](https://github.com/JimmyBlundell/Mobile_Lesson2/blob/master/MyOrder/screenshots/summary-code.png)<br><br>
Going from here, I will exclude the layout files, as they are fairly simple and a bit redundant (and you can always check my repo if you really need to see them. They're simple, so I figure the UI is pretty self-explanatory itself.<br><br>
For starters, here is my home page (filled out with customer name and toppings):<br>
![](https://github.com/JimmyBlundell/Mobile_Lesson2/blob/master/MyOrder/screenshots/main-activity.png)<br><br>
Next, when clicking "summary", the user is brought to this page which contains the order summary:<br>
![](https://github.com/JimmyBlundell/Mobile_Lesson2/blob/master/MyOrder/screenshots/summary-activity.png)<br>
As you can see, the summary is in appropriate format and matches my inputs from the previous page.<br><br>
Now, if we go back to the home page, we can click submit order. This generates an order summary and gives the user the option to share the order summary:<br>
![](https://github.com/JimmyBlundell/Mobile_Lesson2/blob/master/MyOrder/screenshots/share-email.png)<br>
We want to share via email as specified in the ICP. When clicking on the gmail icon, we are brought to an email page that contains the order summary as well as the email specified from earlier on, like so:<br>
![](https://github.com/JimmyBlundell/Mobile_Lesson2/blob/master/MyOrder/screenshots/share-option.png)<br><br>
And, of course, if we click the send button, the email will be sent to the appropriate email address, as noted in my video.<br><br>
Speaking of such, here is the relevant video for my code:
[Mobile_Lesson2](https://youtu.be/aOQ_CRWeyTA)<br>
As noted in the video, I am working on making the data persistent when the user switches from the main activity to the summary, then back. I will update the ICP as soon as that is complete, as that is likely a straightforward fix.