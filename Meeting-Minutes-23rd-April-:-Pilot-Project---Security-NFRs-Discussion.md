Date: 23 April 2020 Time: ~1 hour

# Attendees:

Amit, Samir, Rajesh, Rashmi and Adharsh.

# Security  NFRs related Discussion:

The current security NFRs considered are

1) Avoiding multiple candidate logins(in different tabs at the same time). 
2) Preventing changing tab away from the quiz.  
3) Preventing copy of the text(to make googling a challenge).
4) Disabling right-click(to prevent the user from Inspecting element in the browser).
5) Disabling Page Refresh during the quiz. 
6) Disabling the PrintScreen button during the quiz.

a) 1 can be implemented as it solves a valid security risk. 

b) 2,3,4,5 and 6 are good-to-have features and hence the decision to be taken based on feasibility and effort. 

c) If/when the candidate tries to close the tab/browser - a Prompt to be included "Are you sure you want to close the tab?"

# Actions:
a) Can we use Cloudant DB(Instead of MongoDB) in IBM Cloud? 

b) Is it free to host applications in IBM Cloud?

c) Can we use the community version of MongoDB? 

d) Worst case - can we implement using Relational DB? 

e) Finding a way to encrypt/decrypt while communicating with the backend? 

f) Checking whether we need to be concerned about security certificates within a web application? 