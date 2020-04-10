`Version: 1.0`

## Design

Intuitive interface to allow the users to upload the input data and output data for the network models.

## Features

### Phase 1

1. Read the data and return the suggested network model.
2. Add extra specification options in the first phase to specify the data type and input type. Ex. images and/or historical time-series data.

### Phase 2

1. Run the suggested model and print logs.
2. Identify callback functions and their checkpoints.
3. Remove extra specifications from front-end.

### Phase 3

1. Integrate tensorflow serving for distributed learning for the model.
2. Create a training and deployment pipeline.
3. Identify caching and rotation of logs - both system and model.
4. Host CI service for training models in isolated containers.