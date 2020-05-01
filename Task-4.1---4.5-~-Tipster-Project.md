# Task 4.1 - 4.5 ~ Tipster Project

## Program Implementation
![image](https://user-images.githubusercontent.com/60743070/80793555-59b77180-8b8f-11ea-8886-680c5281227c.png)
![image](https://user-images.githubusercontent.com/60743070/80793571-676cf700-8b8f-11ea-8314-be38dbd94d63.png)
![image](https://user-images.githubusercontent.com/60743070/80793610-8075a800-8b8f-11ea-830c-08526674edb3.png)

## Software Testing
| Test           | Data                                | Expected                                                                                  | Actual                                                     | Comment           |
|----------------|-------------------------------------|-------------------------------------------------------------------------------------------|------------------------------------------------------------|-------------------|
| Normal Tip     | Bill - 5 Tip - normal People - 3    | The amount that would be split should come to £1.83                                       | The amount each person would pay came to £1.83             | Works as expected |
| No Tip         | Bill - 10 Tip - none People - 4     | The amount split should come to £2.50                                                     | The amount split came to £2.50                             | Works as expected |
| Generous Tip   | Bill - 15 Tip - Generous People - 5 | The amount split should come to £3.45                                                     | The amount split came to £3.45                             | Works as expected |
| Mad Tip        | Bill - 20 Tip - Mad People - 10     | The amount split should come to £2.40                                                     | The amount split came to £2.40                             | Works as expected |
| Error Checking | Bill - error                        | When the user enters text into the bill text  box it should bring up an error message box | By putting text in the bill text box it brings up an error | Works as expected |