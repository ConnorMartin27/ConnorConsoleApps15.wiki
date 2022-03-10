# App02: Body Mass Index Calculator
## Description
Your BMI, or Body Mass Index, is a measure of your weight compared to your height. Accurate assessments of obesity are important, as being overweight or obese significantly increases your risk of a variety of medical conditions including type 2 diabetes, heart disease and cancer.

For most adults, BMI gives a good estimate of your weight-related health risks. If your BMI is over 35, your weight is definitely putting your health at risk, regardless of the factors below. However, there are some situations where BMI may underestimate or overestimate these risks in the 25-35 BMI range. The main ones are:

*  Children
*  Pregnant women.
*  Muscle Builders
*  BAME: Black, Asian and other minority ethnic groups.

## User Requirements 

*  Output a heading and a introduction explaining the application
*  Prompts the use to enter their weight and height.
*  Calculates and displays their BMI value.
*  BMI = (weight in kg) / (height in metres)2
*  Outputs the WHO (World Health Organisation) weight status as illustrated below

## Advanced Features

1.  Allows users a choice of imperial units or metric units
2.  Imperial Units: weight in stones and pounds, height in feet and inches
3.  Metric Units: weight in Kilograms, height in metres
4.  Calculates and displays their BMI value in imperial or metric.

       BMI = (weight in kg) / (height in metres)2

       BMI = (weight in pounds) x 703 / (height in inches)2

5.  Add code to your project so that the use can choose between App01 and App02
6.  Displays a message explaining to BAME groups their extra risks.
7.  Outputs error message when an invalid number is entered
8.  Outputs an error message when an invalid choice is entered

## Outstanding Features

*  A Mobile Phone App version of the calculator or
*  Adding adjustments for BAME, and Children

## Testing
![](https://github.com/ConnorMartin27/ConnorConsoleApps15/blob/master/ConsoleAppProject/App02/screenshot1.PNG)

## Evaluation
The student should add five limitations or useful extensions that could be added to the application

1.  Imperial or metric should be interchangeable (so height in feet inches and weight in kg)
2.  Repetition in code needs to be fixed (variables won't exit the if scope for some reason)
3.  Any invalid input should reprompt rather than simply give an error which it doesn't at the moment
4.  BMI doesn't account for different types like bodybuilders or children, giving an incorrect impression 
5.  Could account for other factors potentially like waist size (to account for fat)
6.  User input for double inputs might confuse people in a CLI (user might put 5 5 instead of 5 enter then 5 again)

