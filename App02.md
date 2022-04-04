# App02: Body Mass Index Calculator
## Description
Your BMI, or Body Mass Index, is a measure of your weight compared to your height. Accurate assessments of obesity are important, as being overweight or obese significantly increases your risk of a variety of medical conditions including type 2 diabetes, heart disease and cancer.

For most adults, BMI gives a good estimate of your weight-related health risks. If your BMI is over 35, your weight is definitely putting your health at risk, regardless of the factors below. However, there are some situations where BMI may underestimate or overestimate these risks in the 25-35 BMI range. The main ones are:
1. Children
2. Pregnant women.
3. Muscle Builders
4. BAME: Black, Asian and other minority ethnic groups.

## Basic Features (aprox. 45%)
1. Output a heading and a introduction explaining the application
2. Prompts the use to enter their weight and height.
3. Calculates and displays their BMI value.
    * BMI = (weight in kg) / (height in metres)<sup>2</sup>
6. Outputs the WHO (World Health Organisation) weight status as illustrated below

| WHO Weight Status | BMI kg/m<sup>2</sup> |
| ----- | ------- |
| Underweight | < 18.50 |
| Normal      | 18.5 - 24.9 |
| Overweight  | 25.0 - 29.9 |
| Obese Class I | 30.0 - 34.9 |
| Obese Class II | 35.0 - 39.9 |
| Obese Class III | >= 40.0 |

## Advanced Features (75%)
4. Allows users a choice of imperial units or metric units        
**Imperial Units:** weight in stones and pounds, height in feet and inches    
**Metric Units:** weight in Kilograms, height in metres
5. Calculates and displays their BMI value in imperial or metric.
    * BMI = (weight in kg) / (height in metres)<sup>2</sup>
    * BMI = (weight in pounds) x 703 / (height in inches)<sup>2</sup>
7. Add code to your project so that the use can choose between App01 and App02
8. Displays a message explaining to BAME groups their extra risks.
9. Outputs error message when an invalid number is entered
10. Outputs an error message when an invalid choice is entered

![Imperial BMI Units](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMI%20Classification%20Imperial.png)

## Outstanding Features (85%)
11. A Mobile Phone App version of the calculator or
12. Adding adjustments for BAME, and Children

## Design
### UML Activity Diagram
*The student should add an activity diagram here summarising the program activities*
### UML Class Diagram (10 Marks)
*The student should add a full class diagram here*
## Testing
### Console Screen Shots
*The student should add one or more example screen shot(s) here which shows the application from start to finish*
1. Starting the Application
2. Inputting values
3. Outputting results
4. Displaying a message to BAME groups    

*Please replace this example console screen shot*    

![BMI Calculator](https://github.com/JamesPayne24/ConsoleApps/blob/master/ConsoleAppProject/Images/Test%201.png)    
![BMI Calculator](https://github.com/JamesPayne24/ConsoleApps/blob/master/ConsoleAppProject/Images/test%202.png)
![BMI Calculator](https://github.com/JamesPayne24/ConsoleApps/blob/master/ConsoleAppProject/Images/test%203.png)
    
### BMI Chart Used

![BMI Chart](https://github.com/BNU-CO453/ConsoleApps15/blob/master/ConsoleAppProject/Images/BMI_Chart.jpg)

### Black Box **OR** Unit Tests 
| Test No | Proposed Test | Data Entered | Expected Result | Actual Result | Comments |
|:---:|-----|------|------|------|------|
| 01 | Underweight min | height = 160 , weight = 45.5 | BMI = 17 | BMI = 17 | Calculation Successful |
| 02 | Underweight max | height = 160 , weight = 47.1| BMI = 18 | BMI = 18 | Calculation Successful |
| 03 | Underweight min | height = 160 , weight = 50 | BMI = 19 | BMI = 19 | Calculation Successful |
| 04 | Underweight max | height = 160 , weight = 52.3 | BMI = 20 | BMI = 20 | Calculation Successful |
| 05 | Underweight min | height = 160 , weight = 54.5| BMI = 21 | BMI = 21 | Calculation Successful |
| 06 | Underweight max | height = 160 , weight = 56.8 | BMI = 22 | BMI = 22 | Calculation Successful |
| 07 | Underweight min | height = 160 , weight = 59.1 | BMI = 23 | BMI = 23 | Calculation Successful |
| 08 | Underweight max | height = 160 , weight = 61.4 | BMI = 24 | BMI = 24 | Calculation Successful |
| 09 | Underweight min | height = 160 , weight = 65.9 | BMI = 25 | BMI = 25 | Calculation Successful |
| 10 | Underweight max | height = 160 , weight = 68.2 | BMI = 26 | BMI = 26 | Calculation Successful |
| 11 | Underweight min | height = 160 , weight = 70.5 | BMI = 27 | BMI = 27 | Calculation Successful |
| 12 | Underweight max | height = 160 , weight = 72.7 | BMI = 28 | BMI = 28 | Calculation Successful |
| 13 | Underweight min | height = 160 , weight = 75 | BMI = 29 | BMI = 29 | Calculation Successful |
| 14 | Underweight max | height = 160 , weight = 77.3 | BMI = 30 | BMI = 30 | Calculation Successful |
| 15 | Underweight min | height = 160 , weight = 79.5 | BMI = 31 | BMI = 31 | Calculation Successful |
| 16 | Underweight max | height = 160 , weight = 81.8 | BMI = 32 | BMI = 32 | Calculation Successful |
| 17 | Underweight min | height = 160 , weight = 86.4 | BMI = 33 | BMI = 33 | Calculation Successful |
| 18 | Underweight max | height = 160 , weight = 88.6 | BMI = 34 | BMI = 34 | Calculation Successful |
| 19 | Underweight min | height = 160 , weight = 90.9 | BMI = 35 | BMI = 35 | Calculation Successful |
| 20 | Underweight max | height = 160 , weight = 93.2 | BMI = 36 | BMI = 36 | Calculation Successful |
| 21 | Underweight min | height = 160 , weight = 95.5 | BMI = 37 | BMI = 37 | Calculation Successful |
| 22 | Underweight max | height = 160 , weight = 97.7 | BMI = 38 | BMI = 38 | Calculation Successful |
| 23 | Underweight min | height = 152.4 , weight = 90.9| BMI = 39 | BMI = 39 | Calculation Successful |
| 24 | Underweight max | height = 152.4 , weight = 93.2 | BMI = 40 | BMI = 40 | Calculation Successful |



*The student should either create a table of Black Box tests which tests the lowest and highest values for each health category and for each unit system (Metric and Imperial) (24 tests) OR should create 24 Unit tests*     
*Alternatively one unit system could be tested using Black Box tests and the other using Unit Tests.  This must be shared if working as pair programmers*

## Evaluation
*The student should add five limitations or useful extensions that could be added to the application*
1. One improvement would be to Display the calculation
2. One improvement would be to add a GUI
3. One limitation is the lack of forms.
4. One extension would be to add more formats.
5. One improvement would be to add an option to retry if given an incorrect output.