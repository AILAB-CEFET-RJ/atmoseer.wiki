```mermaid
---
title: Forecasters and Learners organization ("Bridge pattern")
---
classDiagram
    BaseForecaster <|-- BaseClassifier
    BaseForecaster <|-- BaseRegressor
    BaseClassifier <|-- BinaryClassifier
    BaseClassifier <|-- OrdinalClassifier
    BaseLearner <|-- BaseNeuralNet
    BaseNeuralNet <|-- LstmNeuralNet
    BaseNeuralNet <|-- Conv1DNeuralNet
    BaseForecaster --> "1" BaseLearner 
```