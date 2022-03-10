# App01: Distance Converter

## Description
This App allows the user to convert distances measured in one unit of distance into another unit of distance, for example it will convert a distance measured in miles into the same distance measured in feet.

## User Requirements
### Basic Features (45%)

The application should:-

1.  Output a heading with the name of the application and the name of the programmer.
2.  Input any valid distance measured in miles
3.  Convert that distance into feet
4.  Output the equivalent distance in feet
5.  Input a distance in feet and convert it to miles
6.  Input a distance in miles and convert it to metres

The input and output should accept numbers that include the decimal point.
This app can use the fact that 1.0 miles is exactly 5280 feet.
This app can use the fact that 1.0 miles contains 1609.34 metres

### Advanced Features (75%)

To develop these advanced features the whole application needs to be refactored and needs to make use of a static library class in order to avoid a serious amount of code duplication.

The Application should:

1. Prompt the user to select which unit to convert from (Miles, Feet or Metres)
2. Prompt the user to select which unit to convert to (Miles, feet or Metres)
3. Convert the from distance entered into the to distance using the selected units.
4. Output the distance in the to distance units.
5. Output an error message when an invalid distance is entered
6. Output an error message when an invalid unit choice is entered

### Outstanding Features (>=85%)
Only one of the the following features is required to achieve an outstanding application

1. A Mobile Phone App version of the distance converter or
2. A console version that offers a choice of at least 6 different units of length (See Unit Converters)

## UML Design

## Required Screen Shots
![](https://github.com/ConnorMartin27/ConnorConsoleApps15/blob/master/ConsoleAppProject/App01/screenshot1.PNG)
![](https://github.com/ConnorMartin27/ConnorConsoleApps15/blob/master/ConsoleAppProject/App01/screenshot3.PNG)
![](https://github.com/ConnorMartin27/ConnorConsoleApps15/blob/master/ConsoleAppProject/App01/screenshot2.PNG)
## Feature Testing
### Unit Testing (50% of Testing)
### Evaluation
_The student should add five limitations or useful extensions that could be added to the application_

    1. Prompting and restarting instead of just outputting "invalid unit"
    2. More unit conversions, making use of the enum to centralise selection and variables like the conversion sum.
    3. Better display (eg you converted 200 miles to x feet")
    4. Selection should accommodate the number or the english word (eg accept 1 or "miles" to select miles)

