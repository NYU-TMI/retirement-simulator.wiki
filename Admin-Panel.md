# Admin Panel


## Navigations
links | description 
----|------
Download CSV file | ...
Download CSV file with basic fields | ...
View CSV as HTML table | ...
Questionnaire answers | ...
Download average fund percentages CSV file | ...
Bonus workers not already bonused | ...
Fix MTurk Worker IDs | ...  


## Table Key

column | description 
----|------
usercode | system create user code
mtwid | MTurkID
groupid | number of the condition the user is in
ipaddress | IP Adress
location | City, State
totalvalue | value of user's account at the end of the study
diff | difference between user's account balance and savings goal?
within10 | reached savings goal within 10 years?
age | user's age
gender | user's gender
experience | user's level of investing experience 
hasretire | does the user have a retirement savings plan
novice | notes if user has less than Intermediate experience
created | date and time study was started
completed | date and time study was completed
minutes | minutes spent on the study
fee | the % the user allocated towards low-fee funds. Higher is better and means the user is allocating more towards low fee funds.
answer1 | "I made informed decisions when selecting funds for my retirement portfolio."
answer2 | "I made the right decision for me."
answer3 | "I understood the material presented and have no additional questions."
answer4 | "I used the [insert design intervention]." 
answer5 | "The [insert design intervention] influenced my decisions."
answer6 | "The [insert design intervention] helped me make my decision."
answer7 | "How did the [insert design intervention] affect your decisions?"
answer8 | "Are there any additional thoughts you would like to share with us about the process of making decisions for selecting funds?"
comments | Any additional comments the user has about the study

### Experience Key

value | meaning
----|------
1 | None/No experience  
2 | Novice 
3 | Intermediate 
4 | Expert 
5 | Not sure

### Retirement Plan Key

value | meaning
----|------
0 | No 
1 | Yes

### Survey Answer Key

value | meaning
----|------
1 | Strongly Agree 
2 | Agree
3 | Neutral
4 | Disagree
5 | Strongly Disagree