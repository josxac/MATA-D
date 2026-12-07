# MATA-D
CMPU-250 Data and its Discontents Group #2

## Motivation
Human factors is the interdisciplinary study of aligning designs with human capabilities and limitations to learn how people interact with systems, environments, and technology to optimize safety, efficiency, and usability. Human factors research has been a crucial part of reducing accidents in high pressure and high stakes environments. From aviation to nuclear plants, understanding when things go wrong and why informs researchers on how to find preventative measures. In class, one of our discussions argued that technology and data are not neutral and are filled with biases of the people collecting, analyzing, and interpreting data. With one of our group members hoping to enter this field for their academic career, studying this dataset would be greatly beneficial to understand current data collection methods and presentation. In a field that relies heavily on objectivity for human factors analysis, the inability to have neutral data can influence how human factors researchers interpret previous accidents and implement solutions.

## Description
This project analyzes the Multi-attribute Technological Accidents Dataset (MATA-D), a well-known dataset in Human Factors, for biases in error categorization. Our research questions are (a) Does this dataset put blame on the people instead of the system more than it should, (b) how has the assigned categorization of errors changed over time, and (c) how does the industry affect how errors are made and categorized.

## Processing & Methods
Blame Classification: Blame was categorized as low (1), medium (2), high (3), or not applicable (0) based on the degree of human blame in the qualititave data of MATA-D.
For our first research question, we performed one-vs-rest logistic regression for each blame level, a Gaussian Naive Bayes classification across all three blame levels with equal priors, and evaluated both models using accuracy and confusion matrices.
For our second research question, we ploted the relationship between year and human error proportion.
For our third research question, we grouped the dataset by industry.

## Results and Discussion
We found that our dataset-trained model misidentified incidents that put blame on humans, there was no correlation between blame categorization and time, and that public-facing industries such as aviation may be more heavily scrutinized for accidents caused by human error.

## Data Source
The Multi-attribute Technological Accidents Dataset (MATA-D) website and article are linked here:
Website: https://datacat.liverpool.ac.uk/1018/
Article: Moura, R., Beer, M., Patelli, E., Lewis, J., and Knoll, F. (2016) Learning from major accidents to improve system design. Safety Science, 84, 37–45. doi: 10.1016/j.ssci.2015.11.022

## Authors and acknowledgment
The contributors of this project are Joselyn Xa-Chin, Nidhi Pandruvada, and Neal Cusumano.
Acknowledgements to Professor Logan Stapleton for her instructional support.

## Project status
Project and materials are completed.


