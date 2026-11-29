# Our semester project

Classifier and target: [OUR CLASSIFIER AND TARGET]
Test inputs and units: [OUR FEATURES AND UNITS]
Test data: [NUMBER OF ROWS; REAL PERMITTED OR SYNTHETIC]
Class meanings: [OUR CLASS LABELS AND MEANINGS]

Expected confusion matrix (rows actual, columns predicted):
[PASTE THE LABELLED LOCAL TABLE HERE]

Start Docker Desktop. Inside docker_project run:

    docker build -t semester-project .
    docker run --rm semester-project

The program prints the confusion matrix and exits.
Rebuild after changing the files. Only load trusted model files.
