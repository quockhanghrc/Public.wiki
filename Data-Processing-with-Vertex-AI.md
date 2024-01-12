# Introduction   
Basic components to deploy Custom Prediction Routine - Vertex AI

For intrusction, please visit [Google Cloud Platform - Custom Prediction Routine](https://cloud.google.com/vertex-ai/docs/predictions/custom-prediction-routines)

For official guidance, please visit [Custom Prediction Routine tutorial](https://github.com/GoogleCloudPlatform/vertex-ai-samples/blob/main/notebooks/community/prediction/custom_prediction_routines/SDK_Custom_Predict_SDK_Integration.ipynb)

Deployment using Jupiter Notebook workbench, hosted on Vertex AI

# 1. Approach

Custom Prediction Routine helps user to deploy with wide range customization in data preprocessing, prediction, post-processing, ...
 
![image](https://github.com/quockhanghrc/Public/assets/39180985/e1fbec23-c706-488e-a179-69fa4ff022ac)

The package hierarchy should be described as below:   

├── code/   
│   ├── preprocessing.py   
│   ├── postprocessing.py   
│   ├── predictor.py    
│   └── main.py [*]  - contains Predictor class - describe data pipeline    
├── model/   
│   ├── model.joblib   
│   └── preprocessing.pkl   
│   ├── postprocessing.pkl      
├── Dockerfile [*]   
├── requirements.txt  [*] - contains required packages   
└── README.md       

3 [*] are the most crucial components to model deployment. Others are optional.  

# 2. Inputs

Set inputs by your desire:

    PROJECT_ID = "GCP Project ID" # @param {type:"string"}    
    REGION = "REGION"    
    MODEL_ARTIFACT_DIR = "Name of Artifact Directory"  # @param {type:"string"}    
    REPOSITORY = "Name of Artifact REPOSITORY "  # @param {type:"string"}   
    IMAGE = "Name of Image "  # @param {type:"string"}   
    MODEL_DISPLAY_NAME = "Name of Model"  # @param {type:"string"}   
    BUCKET_NAME = "Name of GCS bucket to store the script"  # @param {type:"string"}   
    BUCKET_URI = f"gs://{BUCKET_NAME}"   
    USER_SRC_DIR = "Working folder to store script"  # @param {type:"string"}   
    LOCAL_MODEL_ARTIFACTS_DIR = "Working folder to store model artifacts"  # @param {type:"string"}   

# 3. Implementation
## 3.1 Requirement files

Use below as sample code:  


    %%writefile requirements.txt
    fastapi
    uvicorn==0.17.6
    joblib~=1.0
    numpy~=1.20
    scikit-learn~=1.3
    google-cloud-storage>=1.26.0,<2.0.0dev
    google-cloud-aiplatform[prediction]>=1.16.0


Please note that scikit-learn version should be matched with version deploy on Vertex AI ( >=1.3 is prefer )    

## 3.2 Model pickle files - Optional:

Use below as sample code: 

Create local directories on Jupyter Notebook

    %mkdir $USER_SRC_DIR $LOCAL_MODEL_ARTIFACTS_DIR  
    !cp requirements.txt $USER_SRC_DIR/requirements.txt


Create preprocessing pipeline

    %%writefile $USER_SRC_DIR/preprocess.py     
    import numpy as np    
    class MySimpleScaler(object):    
       def __init__(self):      
           self._means = None   
           self._stds = None   
       def preprocess(self, data):   
           if self._means is None:  # during training only   
             self._means = np.mean(data, axis=0)   
           if self._stds is None:  # during training only   
             self._stds = np.std(data, axis=0)   
             if not self._stds.all():   `
                 raise ValueError("At least one column has standard deviation of 0.")   
           return (data - self._means) / self._stds   

Train and package model

    %cd $USER_SRC_DIR/

    import pickle

    import joblib
    from preprocess import MySimpleScaler
    from sklearn.datasets import load_iris
    from sklearn.ensemble import RandomForestClassifier
    from sklearn.preprocessing import FunctionTransformer
    from sklearn.base import BaseEstimator, TransformerMixin
    import numpy as np

    iris = load_iris()
    scaler = MySimpleScaler()

    X = scaler.preprocess(iris.data)
    y = iris.target

    model = RandomForestClassifier()
    model.fit(X, y)

    joblib.dump(model, f"../{LOCAL_MODEL_ARTIFACTS_DIR}/model.joblib")
    with open(f"../{LOCAL_MODEL_ARTIFACTS_DIR}/preprocessor.pkl", "wb") as f:
       pickle.dump(scaler, f)


Copy extracted model artifacts to GCS

    %cd 
    !gsutil cp {LOCAL_MODEL_ARTIFACTS_DIR}/* {BUCKET_URI}/{MODEL_ARTIFACT_DIR}/
    !gsutil ls {BUCKET_URI}/{MODEL_ARTIFACT_DIR}/


## 3.3. Create Predictor Class:

The description of Predictor Class is mentioned at top of the page. This is to import model artifacts and control prediction pipeline.   
Remember to avoid np array datatype. Json serializer doesn't support much on this type.   
At this case, I only do basic data processing as baseline requirement at predict part.    

    %%writefile $USER_SRC_DIR/predictor.py

    import joblib
    import numpy as np
    import pickle

    from google.cloud.aiplatform.prediction.sklearn.predictor import SklearnPredictor
    from google.cloud.aiplatform.utils import prediction_utils
    from google.cloud.aiplatform.prediction.handler import PredictionHandler
    from google.cloud.aiplatform.prediction.handler import Handler
    from google.cloud.aiplatform.prediction.predictor import Predictor
    from google.cloud.aiplatform.prediction.serializer import DefaultSerializer

    from sklearn.datasets import load_iris


    class CprPredictor(Predictor):
    
        def __init__(self):
            return
    
        def load(self, artifacts_uri: str):
            """Loads the preprocessor and model artifacts."""
            #prediction_utils.download_model_artifacts(artifacts_uri)

            #with open("preprocessor.pkl", "rb") as f:
            #    preprocessor = pickle.load(f)

            #self._class_names = load_iris().target_names
            #self._model = joblib.load("model.joblib")
            #self._preprocessor = preprocessor

        #def preprocess(self,instances):
        #    instances = instances["instances"]
        #    inputs = np.asarray(instances)
        #    preprocessed_inputs = self._preprocessor.preprocess(inputs)
        
        #    return inputs
    
        def predict(self, instances):
            """Performs prediction."""
            instances = instances["instances"]
            inputs=instances
            #preprocessed_inputs = self._preprocessor.preprocess(inputs)
            preprocessed_inputs=inputs
            #outputs = self._model.predict(preprocessed_inputs)

            return {"predictions": [[item[0],sum(item),np.mean(item)] for item in preprocessed_inputs]}



## 3.4. Create Model:

### 3.4.1. Create LocalModel:
    import os

    from google.cloud.aiplatform.prediction import LocalModel
    from [$USER_SRC_DIR].predictor import CprPredictor  -  manually update USER_SRC_DIR folder
    from google.cloud.aiplatform.prediction.handler import PredictionHandler
    # Update this path as the variable $USER_SRC_DIR to import the custom predictor.

    local_model = LocalModel.build_cpr_model(
        USER_SRC_DIR,
        f"{REGION}-docker.pkg.dev/{PROJECT_ID}/{REPOSITORY}/{IMAGE}",
        base_image= "python:3.10",
        predictor=CprPredictor,
        requirements_path=os.path.join(USER_SRC_DIR, "requirements.txt"),
    )

    local_model.get_serving_container_spec()

### 3.4.2 Create and push image of Model Artifact:

    !gcloud artifacts repositories create {REPOSITORY} \
        --repository-format=docker \
        --location=$REGION
    !gcloud auth configure-docker {REGION}-docker.pkg.dev --quiet
    local_model.push_image()

### 3.4.3 Create Custom Model on Vertex AI:

    from google.cloud import aiplatform
    aiplatform.init(project=PROJECT_ID, location=REGION)

    model = aiplatform.Model.upload(
        local_model=local_model,
        display_name=MODEL_DISPLAY_NAME,
        #artifact_uri=f"{BUCKET_URI}/{MODEL_ARTIFACT_DIR}", # If your model only includes predictor.py, comment this. Only use when having model joblib files
    )

By this step, you can either do **batch prediction on Vertex AI Interface** or **Endpoint Deployment** at below

### 3.4.4 Endpoint deployment:   

    endpoint = model.deploy(machine_type="n1-standard-2")

























































































































































































