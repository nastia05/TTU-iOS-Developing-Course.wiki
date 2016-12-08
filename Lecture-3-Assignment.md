## Captcha application
Write a simple Captcha application to check if user is suitable of performing arithmetical operations. 

Required:
- UILabel with an expression to compute (like 99 - 20, 104 + 25)
- UITextField for user to enter his answer
- UIButton to check the correctness with title Check

Make sure to implement user scenarios:
- button is disabled when textfield is empty
- user enters correct answer -> button changes title to Correct and becomes disabled 
- user enters wrong answer -> button changes title to Wrong and becomes disabled
- when user starts typing again, button changes back to Check (enabled)

Optional:
- add button to regenerate the expression